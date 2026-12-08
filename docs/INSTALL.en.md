# Installation — IHP 0.2.4 build 1

Requirements: Windows x64, IIS and WebAdministration, administrator privileges, ASP.NET Core Hosting Bundle 10 x64, DNS pointing to the server and a valid TLS certificate with its private key in LocalMachine/My or LocalMachine/WebHosting. Runtime and certificate are not included. SQLite is included; no external database server is required.

Extract the complete archive. Run Install.cmd and enter the hostname only. Defaults are C:\IHP (app), C:\ProgramData\IHP\Data (private data), IHP (dedicated site/pool). The installer validates hashes, the runtime and certificate and checks conflicts.

Advanced installation, from an elevated PowerShell in the extracted folder:
```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\installer\Install-IHP.ps1 -Domain careers.example.com -InstallPath C:\IHP -DataPath C:\ProgramData\IHP\Data -SiteName IHP
```
Keep DataPath outside InstallPath. Use an empty folder for a fresh installation. Do not reuse another application's site, pool, hostname or folders.

Verify /health and /version over HTTPS. First login at /Login is admin / admin. Replace this password with a new one of at least eight characters before using administration. Configure the organization, country, locale, time zone, calendar and privacy notice before accepting applications. Templates are not published vacancies.

For an existing installation, take a private backup, read UPGRADE-RESTORE.en.md and use -Upgrade with the exact existing site/data paths. Upgrades do not reset existing users or organization data. Migrations run at startup.

The packaged runtime is framework-dependent Windows x64. This distribution does not include application source code. For local evaluation only, set ASPNETCORE_ENVIRONMENT=Development and IHP_DATA to a new private test folder, then run dotnet NovaHire.dll --urls http://localhost:5188 from app/.

A clean Windows installation using the generic installer and a full restore on a separate server have not been tested end-to-end in this delivery. Perform them as acceptance checks before commercial release. Do not use production candidate data for these tests.
