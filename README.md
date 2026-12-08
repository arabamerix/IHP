# IHP
### Self-hosted hiring software by arabamerix

A mobile-first candidate application and a desktop workspace for hiring teams. Free to download and use. Application source code is not published.

## Download
Get the Windows x64 installation package from [Releases](https://github.com/arabamerix/IHP/releases).

## Features
- One organization per installation; organization branding and privacy settings.
- Mobile candidate forms, education, work history, requested salary and optional resume/photo uploads.
- Editable job questions and rubrics; configurable question counts, default three per section.
- Admin/HR access, manual evaluation, candidate comparison and private attachments.
- Phone notes, interview scheduling, attendance, outcomes and audit history.
- English default, Persian RTL support, five calendar systems and editable interface wording.
- No paid AI API dependency. Reasoning and workplace exercises are separately reported; they are not standardized IQ/EQ tests.

## Installation
Windows x64, IIS, ASP.NET Core Hosting Bundle 10 and a valid TLS certificate are required. Runtime/certificate are separate prerequisites. Extract the package and follow [Installation](docs/INSTALL.en.md). Fresh login: `admin` / `admin`, followed by mandatory password replacement.

[User guide](docs/PROGRAM-README.en.md) · [Backup and restore](docs/UPGRADE-RESTORE.en.md) · [Troubleshooting](docs/TROUBLESHOOTING.en.md) · [Feature brochure](docs/IHP-Features.en.pdf)

## Release status
Version 0.2.4 build 1 is an early release. Generic clean Windows installation and independent full restore have not been tested end-to-end. Use a separate test environment before accepting real applications. Localization beyond English/Persian is partial. No SMS/email automation, MFA, resume extraction or malware scanning is included.

## Feedback
Use GitHub Issues for reproducible bugs. Never post candidate data, passwords, databases, session cookies or private backups.

## License
Freeware; proprietary application. See [LICENSE](LICENSE). Third-party notices are included in the download. Public availability does not grant application source-code or resale rights.
