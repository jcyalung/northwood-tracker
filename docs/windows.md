# Running on Windows 11

How to set up Northwood Tracker on a Windows 11 PC so it works like the
Raspberry Pi: it starts when the PC turns on (nobody has to sign in), saves
the day at 7 PM, backs up every night, and other devices on the center's
network can open it.

- [Overview](#overview)
- [1. Prepare the PC](#1-prepare-the-pc)
- [2. Install the tools](#2-install-the-tools)
- [3. Install MongoDB](#3-install-mongodb)
- [4. Get the code](#4-get-the-code)
- [5. Configure, install and build](#5-configure-install-and-build)
- [6. Run the app as a Windows service](#6-run-the-app-as-a-windows-service)
- [7. Let other devices reach it](#7-let-other-devices-reach-it)
- [8. Daily jobs](#8-daily-jobs)
- [9. Google Drive backups (optional)](#9-google-drive-backups-optional)
- [10. Move the data from the Pi](#10-move-the-data-from-the-pi)
- [11. Check everything](#11-check-everything)
- [Day-to-day](#day-to-day)
- [Troubleshooting](#troubleshooting)
- [Appendix: MongoDB in Docker Desktop instead](#appendix-mongodb-in-docker-desktop-instead)

All commands are for **PowerShell run as administrator** (Start → type
*PowerShell* → *Run as administrator*) unless a step says otherwise.

---

## Overview

| Piece | On the Pi | On Windows (this guide) |
|---|---|---|
| Database | MongoDB in Docker | **MongoDB Community Server**, installed as a Windows service |
| The app | systemd `northwood.service` | Windows service **Northwood**, created with NSSM |
| Port 80 | nginx | The app listens on port 80 itself (Windows needs no proxy for that) |
| Name | `northwood.local` via avahi | The PC's name, e.g. `northwood` (see [step 7](#7-let-other-devices-reach-it)) |
| Save Day, backups | systemd timers | **Task Scheduler** tasks |
| Logs | `journalctl` | Text files in `C:\northwood-tracker\logs\` |

Why MongoDB is installed directly instead of in Docker: Docker Desktop only
starts after someone **signs in** to Windows, so after a power cut or a
Windows Update restart the app would be up but the database wouldn't. The
MongoDB Windows service starts at boot like everything else. (If you'd rather
use Docker, see the [appendix](#appendix-mongodb-in-docker-desktop-instead).)

This guide installs to **`C:\northwood-tracker`**. Don't put it in
*Documents* or *Desktop*: those are often synced by OneDrive, which fights
with `node_modules` and the database backups. If you use a different folder,
change the paths in every command.

---

## 1. Prepare the PC

The PC has to stay on and awake during center hours and at 7 PM.

**Never sleep** (plugged in):

```powershell
powercfg /change standby-timeout-ac 0
powercfg /change hibernate-timeout-ac 0
```

On a laptop, also set *Settings → System → Power → Lid close action* (or
Control Panel → Power Options → *Choose what closing the lid does*) to
**Do nothing** when plugged in.

**Time zone** Pacific (the scheduled tasks use the PC's clock):

```powershell
tzutil /s "Pacific Standard Time"
```

**Fixed IP address**: in the router, reserve an IP for this PC so devices can
always find it.

**Network type Private**: *Settings → Network & internet → Wi-Fi (or
Ethernet) → your network → Network profile type → Private*. The firewall
rule in step 7 only applies to private networks.

**Computer name** (optional, for a friendly address): *Settings → System →
About → Rename this PC* → `northwood`, then restart.

**Windows Update**: *Settings → Windows Update → Advanced options → Active
hours* → cover center hours, so it doesn't restart mid-class. A restart
outside those hours is fine; everything comes back by itself.

---

## 2. Install the tools

Install each with its default options:

- **Node.js 24 LTS**, the same major version as the Pi:
  https://nodejs.org/en/download (Windows Installer `.msi`). A newer LTS
  should also work.
- **Git for Windows**: https://git-scm.com/download/win
- **NSSM** (turns the app into a Windows service): download
  `nssm 2.24-101` (the prerelease build, which works better on Windows 10/11)
  from https://nssm.cc/download, open the zip, and copy `win64\nssm.exe` to
  `C:\Windows\System32\`.

Close and reopen PowerShell (as administrator), then check:

```powershell
node --version     # v24.x
git --version
nssm version
```

---

## 3. Install MongoDB

Download and install these three from MongoDB:

- **MongoDB Community Server** (`.msi`):
  https://www.mongodb.com/try/download/community
  - Choose **Complete**.
  - Keep **Install MongoD as a Service** checked, *Run service as Network
    Service user*.
  - MongoDB Compass is optional; untick it if you don't want it.
- **MongoDB Shell (mongosh)** (`.msi`): https://www.mongodb.com/try/download/shell
- **MongoDB Database Tools** (`.msi`, for moving the data):
  https://www.mongodb.com/try/download/database-tools

Reopen PowerShell, then create the admin user. Pick a strong password and
keep it somewhere safe:

```powershell
mongosh --quiet --eval "db.getSiblingDB('admin').createUser({ user: 'admin', pwd: passwordPrompt(), roles: ['root'] })"
```

Then turn on sign-in. Open the config file (the version folder may differ,
e.g. `8.2`):

```powershell
notepad "C:\Program Files\MongoDB\Server\8.2\bin\mongod.cfg"
```

Check `net:` has `bindIp: 127.0.0.1` (it does by default, which keeps the
database private to this PC), and add at the end:

```yaml
security:
  authorization: enabled
```

Save, then restart MongoDB and check the login works:

```powershell
Restart-Service MongoDB
mongosh -u admin -p --authenticationDatabase admin --quiet --eval "db.runCommand({ ping: 1 })"
# expect: { ok: 1 }
```

The service is set to start automatically at boot. Its data lives in
`C:\Program Files\MongoDB\Server\8.2\data\`.

---

## 4. Get the code

```powershell
cd C:\
git clone https://github.com/jcyalung/northwood-tracker.git
mkdir C:\northwood-tracker\logs
```

The **icons** aren't in git. Copy `northwood-tracker/public/icons/` from the
Pi into `C:\northwood-tracker\northwood-tracker\public\icons\`, either with a
USB drive or over the network (Windows 11 has `scp` built in):

```powershell
scp -r jcyal@northwood.local:Documents/northwood-tracker/northwood-tracker/public/icons C:\northwood-tracker\northwood-tracker\public\
```

---

## 5. Configure, install and build

```powershell
cd C:\northwood-tracker\northwood-tracker
copy .env.example .env
notepad .env
```

The easiest is to copy the values from the Pi's
`northwood-tracker/.env`, changing only `MONGODB_CONN`:

| Variable | Value |
|---|---|
| `MONGODB_CONN` | `mongodb://admin:<the password from step 3>@127.0.0.1:27017/?authSource=admin` |
| `MONGODB_DB` | Same as the Pi (it's currently `northwood_example`) |
| `AUTH_SECRET` | Same as the Pi, or a new one from `npx auth secret` (a new one signs everyone out once) |
| `AUTH_TRUST_HOST` | `true` (so sign-in works at both the name and the IP) |
| `MANAGER_EMAIL`, `CENTRAL_EMAIL`, `STARS_PASSWORD` | Same as the Pi |
| `BACKUP_RCLONE_REMOTE` | Leave out for now; see [step 9](#9-google-drive-backups-optional) |

If the password has special characters (`@ : / ? # %`), percent-encode them
in `MONGODB_CONN` (for example `@` becomes `%40`).

Install and build:

```powershell
npm ci
npm run build
```

Try it (Ctrl+C to stop once it works):

```powershell
npm start          # open http://localhost:3000
```

The page will load but there's no data yet; that comes in
[step 10](#10-move-the-data-from-the-pi).

The repo-root `.env` (`MONGO_ROOT_USERNAME`/`MONGO_ROOT_PASSWORD`) is only for
Docker; you don't need it with this setup.

---

## 6. Run the app as a Windows service

This runs the app the same way as the Pi's `northwood.service`: Node runs
Next.js directly, on port 80, restarting if it stops.

```powershell
$app = "C:\northwood-tracker\northwood-tracker"
nssm install Northwood "C:\Program Files\nodejs\node.exe" "node_modules\next\dist\bin\next start -H 0.0.0.0 -p 80"
nssm set Northwood AppDirectory $app
nssm set Northwood AppEnvironmentExtra NODE_ENV=production
nssm set Northwood DisplayName "Northwood Tracker"
nssm set Northwood Description "Northwood Tracker web app (Next.js)"
nssm set Northwood Start SERVICE_DELAYED_AUTO_START
nssm set Northwood DependOnService MongoDB
nssm set Northwood AppStdout C:\northwood-tracker\logs\app.log
nssm set Northwood AppStderr C:\northwood-tracker\logs\app.log
nssm set Northwood AppRotateFiles 1
nssm set Northwood AppRotateOnline 1
nssm set Northwood AppRotateBytes 10485760
nssm set Northwood AppRestartDelay 5000
nssm start Northwood
```

What these do:

- `AppDirectory` is where `.env` and `scripts\` are. The app reads `.env`
  from here, and starts its after-Save-Day backup from here.
- `-H 0.0.0.0 -p 80`: other devices can reach it at `http://<PC>` with no
  `:3000`. (Port 80 must be free; if something else uses it, see
  [Troubleshooting](#port-80-is-already-in-use).)
- `DependOnService MongoDB`: starts after the database.
- Delayed start: waits until the network is up after boot.
- Logs go to `C:\northwood-tracker\logs\app.log`, rotated at 10 MB.
- The service runs as *Local System*, so nobody needs to be signed in.
- With no nginx in front, failed sign-ins in Dashboard → Logs don't show
  the device's IP address. Everything else works the same.

Check: `Get-Service Northwood` says **Running**, and
http://localhost opens the sign-in page.

To change a setting later: `nssm edit Northwood` (opens a window).

---

## 7. Let other devices reach it

Allow port 80 through the firewall (private networks only):

```powershell
New-NetFirewallRule -DisplayName "Northwood Tracker" -Direction Inbound -Protocol TCP -LocalPort 80 -Action Allow -Profile Private
```

Then from a phone or another computer on the same network:

- **By IP** (always works): `http://<the PC's IP>`. Find the IP with
  `ipconfig` (the *IPv4 Address* of the Wi-Fi or Ethernet adapter).
- **By name**: if you renamed the PC `northwood`, try
  `http://northwood.local`. Windows 11 answers these names on private
  networks, but some devices or routers don't pass them along. Other Windows
  PCs can also use `http://northwood`. If a name doesn't work on a device,
  use the IP and bookmark it.

---

## 8. Daily jobs

These replace the Pi's systemd timers. Each task runs as *SYSTEM* (no
sign-in needed), catches up if the PC was off at the scheduled time, and
appends its output to a log in `C:\northwood-tracker\logs\`.

Paste this whole block into PowerShell (as administrator):

```powershell
$app = "C:\northwood-tracker\northwood-tracker"
$principal = New-ScheduledTaskPrincipal -UserId "SYSTEM" -LogonType ServiceAccount -RunLevel Highest
$settings = New-ScheduledTaskSettingsSet -StartWhenAvailable -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -ExecutionTimeLimit (New-TimeSpan -Hours 1)

function Add-NorthwoodTask($name, $trigger, $script, $log) {
  $action = New-ScheduledTaskAction -Execute "cmd.exe" -WorkingDirectory $app `
    -Argument "/c `"`"C:\Program Files\nodejs\node.exe`" --env-file=.env $script >> C:\northwood-tracker\logs\$log 2>&1`""
  Register-ScheduledTask -TaskName $name -TaskPath "\Northwood\" -Action $action `
    -Trigger $trigger -Principal $principal -Settings $settings -Force | Out-Null
}

Add-NorthwoodTask "Save Day" (New-ScheduledTaskTrigger -Daily -At 7:00PM) "scripts\save-day.mjs" "save-day.log"
Add-NorthwoodTask "Backup" (New-ScheduledTaskTrigger -Daily -At 7:30PM) "scripts\backup.mjs" "backup.log"
Add-NorthwoodTask "Database Backup" (New-ScheduledTaskTrigger -Weekly -DaysOfWeek Sunday -At 7:45PM) "scripts\backup.mjs --database" "database-backup.log"

Get-ScheduledTask -TaskPath "\Northwood\"
```

| Task | When | Does |
|---|---|---|
| Northwood\Save Day | Daily 7:00 PM | Same as the Save Day button ([details](raspberry-pi.md#save-day-7-pm-pacific)) |
| Northwood\Backup | Daily 7:30 PM | Attendance CSVs to `C:\northwood-tracker\data-backup\` |
| Northwood\Database Backup | Sundays 7:45 PM | Whole database to `data-backup\database-backups\` |

The app also starts an attendance backup after every Save Day click, as on
the Pi.

They're in Task Scheduler under **Task Scheduler Library → Northwood**. To
run one now: right-click → **Run**, or

```powershell
Start-ScheduledTask -TaskPath "\Northwood\" -TaskName "Backup"
Get-Content C:\northwood-tracker\logs\backup.log -Tail 20
```

If the PC was off at 7 PM, the missed Save Day runs shortly after it starts
again, and (as on the Pi) saves the previous day if it's before 7 PM.

---

## 9. Google Drive backups (optional)

1. Download rclone for Windows (*Intel/AMD 64 Bit*) from
   https://rclone.org/downloads/. Create `C:\Program Files\rclone\` and copy
   `rclone.exe` from the zip into it.
2. Add it to the system PATH, so the service and the tasks find it:
   ```powershell
   $p = [Environment]::GetEnvironmentVariable("Path", "Machine")
   [Environment]::SetEnvironmentVariable("Path", "$p;C:\Program Files\rclone", "Machine")
   ```
   Reopen PowerShell.
3. Set up the Google Drive remote, saving its config next to the app so the
   SYSTEM account can use it:
   ```powershell
   $env:RCLONE_CONFIG = "C:\northwood-tracker\rclone.conf"
   rclone config
   ```
   Answer the questions as in [Backups → Google Drive](backups.md#google-drive)
   (remote name **`gdrive`**, storage **`drive`**, scope **`drive.file`**,
   sign in with the browser). Then check: `rclone lsd gdrive:` runs without
   an error.
4. Add two lines to `C:\northwood-tracker\northwood-tracker\.env`:
   ```sh
   BACKUP_RCLONE_REMOTE="gdrive:Northwood Backups"
   RCLONE_CONFIG=C:\northwood-tracker\rclone.conf
   ```
5. `Restart-Service Northwood`, then run the Backup task by hand (step 8)
   and check the **Northwood Backups** folder appears in Drive.

`rclone.conf` holds the Google sign-in. It's outside the git-tracked folder
on purpose; don't share it. If the sign-in expires, run step 3's
`$env:RCLONE_CONFIG = ...` line, then `rclone config reconnect gdrive:`.

---

## 10. Move the data from the Pi

A full MongoDB dump copies everything, including account passwords.

1. Have senseis save their cards, and click **Save Day** on the Pi.
2. On the Pi (SSH in, or its terminal), make the dump:
   ```sh
   cd ~
   docker exec mongodb mongodump -u <MONGO_ROOT_USERNAME> -p <MONGO_ROOT_PASSWORD> \
     --authenticationDatabase admin --db northwood --archive --gzip > northwood.archive.gz
   ```
   (Use the Pi's `MONGODB_DB` instead of `northwood` if it's different.)
3. Copy it to the Windows PC (USB drive, or from PowerShell on Windows):
   ```powershell
   scp jcyal@northwood.local:northwood.archive.gz C:\northwood-tracker\
   ```
4. On Windows, restore it:
   ```powershell
   cd C:\northwood-tracker
   mongorestore -u admin --authenticationDatabase admin --archive=northwood.archive.gz --gzip --drop
   ```
   It asks for the admin password. `--drop` replaces anything already in
   those collections.
5. Restart the app: `Restart-Service Northwood`.
6. Delete `northwood.archive.gz` on **both** machines; it has student data
   and password hashes.
7. Optionally copy the Pi's `data-backup/` folder to
   `C:\northwood-tracker\data-backup\` to keep the backup history.

Without the Pi (e.g. it died), restore from a backup instead; see
[Backups → Restoring](backups.md#restoring). The commands are the same on
Windows except: use `Restart-Service Northwood` instead of
`systemctl restart`, and for the multi-line `node -e` example, save the
script to a file `combine.js` and run `node combine.js <folder>`.

---

## 11. Check everything

```powershell
Get-Service MongoDB, Northwood                     # both Running
(Invoke-WebRequest http://localhost/login -UseBasicParsing).StatusCode   # 200
Get-ScheduledTask -TaskPath "\Northwood\" | Get-ScheduledTaskInfo | Select TaskName, NextRunTime, LastTaskResult
```

Then:

- Sign in with both accounts; check Students Today, All Students and the
  Dashboard. **Dashboard → Logs** should show the Database as **Connected**.
- Open it from a phone or tablet on the center's Wi-Fi.
- **Restart the PC and don't sign in.** After a couple of minutes it should
  still open from another device. This proves it starts on its own.
- Shut the Pi down (`sudo poweroff`) so nobody keeps saving to it, and update
  bookmarks and the router's reserved IP.

---

## Day-to-day

### Deploying updates

Stop the app first: Windows won't let `npm ci` replace files the running app
has open.

```powershell
cd C:\northwood-tracker
git pull
cd northwood-tracker
Stop-Service Northwood
npm ci
npm run build
Start-Service Northwood
```

The app is offline for about a minute, so do it outside class hours. Anyone
with a page open should reload. After changing **only** `.env`:
`Restart-Service Northwood`.

### Logs

| What | Where |
|---|---|
| App activity | **Dashboard → Logs** (since the last restart) |
| App, full history | `C:\northwood-tracker\logs\app.log` |
| App, live | `Get-Content C:\northwood-tracker\logs\app.log -Wait -Tail 20` |
| Just problems | `Select-String -Path C:\northwood-tracker\logs\app.log -Pattern "\[(warn\|error)\]"` |
| Save Day, backups | `save-day.log`, `backup.log`, `database-backup.log` in the same folder |
| MongoDB | `C:\Program Files\MongoDB\Server\8.2\log\mongod.log` |
| Service start/stop | Event Viewer → Windows Logs → Application, source *nssm* |

### Shutting down and restarting

Use the normal **Start → Power → Shut down** or **Restart**. Windows stops
the app and MongoDB cleanly. Click **Save Day** first if it's before 7 PM.
Everything starts by itself at power-on; nobody needs to sign in.

### Resetting a forgotten account password

```powershell
mongosh -u admin -p --authenticationDatabase admin
```

```js
use northwood_example     // the MONGODB_DB name
db.accounts.deleteOne({ email: "<the account email>" })
```

That account creates a new password at its next sign-in.

### Upgrading Node

Install the new version from nodejs.org (same path,
`C:\Program Files\nodejs\`), then do a [deploy](#deploying-updates)
(`npm ci`, `npm run build`, restart).

---

## Troubleshooting

### Other devices can't open it

- Does `http://localhost` work on the PC itself? If not, see the next
  sections.
- Use the IP, not the name, to rule out name lookup.
- Check the network is **Private** (step 1) and the firewall rule exists:
  `Get-NetFirewallRule -DisplayName "Northwood Tracker"`.
- The device must be on the same network. Guest Wi-Fi often blocks devices
  from reaching each other.

### The page says something went wrong, or the Database tile says Unreachable

```powershell
Get-Service MongoDB              # Running?
Start-Service MongoDB
Restart-Service Northwood
```

If MongoDB won't start, read the end of `mongod.log` (see Logs). A typo in
`mongod.cfg` is the usual cause (YAML needs spaces, not tabs).

### The app won't start

```powershell
Get-Content C:\northwood-tracker\logs\app.log -Tail 50
```

- *Could not find a production build*: run `npm run build` again and read
  its error.
- Authentication failed: the `MONGODB_CONN` user/password doesn't match
  step 3.

### Port 80 is already in use

The app log shows `EADDRINUSE`. Find what's using it:

```powershell
Get-NetTCPConnection -LocalPort 80 -State Listen | Select OwningProcess
Get-Process -Id <that number>
```

Usually IIS ("World Wide Web Publishing Service") or Skype; turn it off. Or
use another port: `nssm edit Northwood`, change `-p 80` to `-p 3000`, add a
firewall rule for 3000, and use `http://<PC>:3000`.

### A daily job didn't run or failed

Task Scheduler → Northwood → the task → **History** tab, and its log file.
`LastTaskResult` of `0` means it worked. If Save Day logged a connection
error right after boot, run it again by hand once MongoDB is up.

### "rclone isn't installed" in backup.log

`rclone.exe` isn't on the **system** PATH (step 9.2). After fixing it,
restart the PC (or at least `Restart-Service Northwood`) so the service
sees the new PATH.

---

## Appendix: MongoDB in Docker Desktop instead

Same as the Pi's setup, but with the catch that the database only starts
after someone signs in.

1. Install **Docker Desktop** (https://www.docker.com/products/docker-desktop)
   and turn on *Settings → General → Start Docker Desktop when you sign in*.
2. Make Windows sign in by itself at boot: download **Autologon** from
   Microsoft Sysinternals (https://learn.microsoft.com/sysinternals/downloads/autologon)
   and enter the account's password. (This means anyone who turns the PC on
   is signed in; lock the screen with Win+L if that matters.)
3. In `C:\northwood-tracker`, create `.env` with `MONGO_ROOT_USERNAME=` and
   `MONGO_ROOT_PASSWORD=`, then `docker compose up -d`.
4. Skip [step 3](#3-install-mongodb) (still install the MongoDB Database
   Tools if you want `mongorestore` on Windows), and in step 6 leave out
   `nssm set Northwood DependOnService MongoDB`.
5. Restoring a dump: copy it into the container and restore there:
   ```powershell
   docker cp northwood.archive.gz mongodb:/tmp/
   docker exec mongodb mongorestore -u <user> -p <password> --authenticationDatabase admin --archive=/tmp/northwood.archive.gz --gzip --drop
   docker exec mongodb rm /tmp/northwood.archive.gz
   ```
