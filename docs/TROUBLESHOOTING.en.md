# Troubleshooting

## Startup failure / HTTP 500.30
Confirm ASP.NET Core Hosting Bundle 10 x64 is installed, restart IIS after installing it, and check Windows Application events for ASP.NET Core and .NET Runtime. Review the actual startup exception. Do not expose detailed errors publicly. If temporarily enabling stdout logs, keep them private and disable logging afterward.

## SQLite error 14 / access denied
Confirm IHP_DATA points to an existing private directory outside the web root. The dedicated app-pool identity needs Modify access to the data directory and SQLite sidecar files. Do not grant Everyone access. Stop the application before copying database files.

## TLS certificate not found
Install a valid certificate for the exact hostname, including its private key, in LocalMachine/My or LocalMachine/WebHosting. Use the installer certificate parameter when required. Configure DNS before installation. Certificate issuance and renewal tooling are separate prerequisites.

## Manifest mismatch
Extract a clean copy of the complete archive. Do not mix builds or edit app files in a signed-off package. Verify the archive checksum before installation.

## Login and password
Fresh installations use admin/admin and force a new password of at least eight characters. Existing installations retain their users; an upgrade does not reset credentials.

## Missing photo or attachment
Confirm the candidate uploaded a file and that private storage survived deployment. Check authorized staff access and data-path permissions. Never make the upload folder publicly browsable.

## Question changes appear unchanged
Question counts and pools are captured at application start. Test with a new application. Check the correct vacancy, current question activation and bank coverage. A newly copied template does not inherit edits from another vacancy.

## Deletion unavailable
Permanent bulk deletion is Admin-only. HR cannot perform it. Archive when you need reversible removal. Backups have an independent retention lifecycle.

## Support report
Provide the app version, browser, timestamp, affected action and sanitized exception. Exclude passwords, session cookies, database files and candidate personal information from public reports.
