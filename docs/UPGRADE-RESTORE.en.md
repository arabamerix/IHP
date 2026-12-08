# Backup, Upgrade and Restore

## Backup
From the extracted package, run elevated PowerShell:
```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\installer\Backup-IHP.ps1 -SiteName IHP
```
The script temporarily stops the dedicated IHP site/pool and restores its running state afterward. Do not share that pool with another application. The backup includes app files, web.config, SQLite data and sidecar files, uploads, session keys, wording overrides and site metadata. Protected copies use Windows backup mode.

The default private destination is C:\ProgramData\IHP\PrivateBackups with Administrator/SYSTEM access. Record the printed ZIP path and SHA-256. A report is also written under App_Data\Deployment. Keep a separate encrypted copy. Never place private backups in a public release, repository or web-download folder. TLS private keys, ACME accounts, global IIS configuration and unrelated sites are not included. Do not copy a live SQLite database without stopping the application or using a consistent SQLite backup method.

## Upgrade
1. Create and verify a full backup; retain the previous release.
2. Extract the new release separately and inspect version.json and manifest.json.
3. Run Install-IHP.ps1 with -Upgrade and the exact existing site/data paths. The installer backs up the existing installation before replacement.
4. Check /health, /version, login, a candidate and an attachment.
5. Preserve data, session keys and locales. Upgrades do not reset existing users.

If startup or migration fails, treat the upgrade as failed. Replacing DLLs alone after a schema change is not a guaranteed rollback.

## Restore
```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\installer\Restore-IHP.ps1 -BackupZip 'D:\Backups\IHP-private-backup-YYYYMMDD-HHMMSS.zip' -ExpectedSha256 'SHA256-RECORDED-WHEN-BACKUP-WAS-CREATED' -SiteName IHP -ConfirmRestore
```
Restore replaces active data with the backup state. It first backs up the current installation and retains existing folders with timestamped suffixes. ZIP and contained-file hashes are checked. Automated restore targets the original site name and paths. Check actual login, records and attachments afterward.

For a different server, prepare prerequisites, a dedicated site and TLS certificate; restore compatible app/data together, align IHP_DATA, and grant Modify to that site's app-pool identity on its private data folder. TLS keys are separate. A generic clean Windows install and independent full restore have not been tested end-to-end for this delivery; perform a separate restoration drill before relying on recovery.

## Retention
Backups may retain information deleted from the live database. Define separate backup expiration and removal rules. Remove failed staging folders only after confirming a valid backup exists.
