# IHP Application Guide
Version 0.2.4 build 1

## First setup
Sign in at /Login with admin / admin on a fresh installation. Replace the password before continuing. In Settings, enter your organization name, logo, country, time zone, calendar, privacy notice and home-page headline. English is the default language. Persian RTL and editable wording are supported; other selectable locales have partial coverage.

## Users and permissions
Admin manages settings and staff accounts. Admin and HR work with vacancies, candidates, evaluations and interviews. Only Admin can permanently delete selected candidate records. Select records using their checkboxes and confirm deletion. Related answers, appointments and uploaded files are removed; the action is audited. Archive is the reversible alternative.

## Vacancies and questions
The 25 seeded roles are question templates, not open vacancies. Create a vacancy, enter its city and description, choose a template, review every question and rubric, and publish when ready. Edit or remove questions through the vacancy's question editor. Removal deactivates questions for future selection while preserving captured responses.

Set counts independently for each vacancy: specialist 1–18, reasoning 1–6, workplace scenarios 1–6. The default is three in each section. The specialist bank must contain enough eligible questions. Existing applications retain the counts and question pool captured when they started. Changing one vacancy does not automatically update the default template or a different vacancy. New applications use the vacancy's current settings.

## Candidate journey
Candidates select a vacancy and complete local phone and identity details, neighborhood, education, up to three languages, work history, requested monthly salary, availability and optional resume/photo uploads. Currency follows the configured country. Persian and Arabic digits are normalized for storage. Education fields support custom entries. The flow includes job questions, reasoning/workplace exercises, review and submission. No candidate score is disclosed.

## Evaluation
Open a candidate profile to read answers, record manual scores and optional comments, and review the weighted job-evidence chart. Recorded rubric versions and weights preserve evaluation context. Personal traits and photographs are excluded from scoring. Reasoning and workplace results are reported separately; they are original screening exercises, not standardized IQ/EQ tests or automated hiring decisions. Timing telemetry has named stages and does not impose speed penalties.

## Interviews
Record phone contact outcomes, optional scores and notes. Schedule an interview from the candidate profile using a date, time and duration; the default duration is 30 minutes. Edit appointments in the calendar, record attendance, lateness, cancellation and interview outcomes. Changes are logged. A scheduled interview appears prominently on the profile. Review the current status after workflow actions and use the explicit status control when a human decision is required.

## Profiles and exports
Uploaded photos appear in lists and profiles and can be enlarged. Resume and photo access requires staff authorization. Compare up to four candidates; use filters by vacancy, status and identity. The profile includes A4 printing/browser PDF saving. Data and calendar outputs include XLSX, CSV and ICS where available. Print options depend on the browser.

## Privacy and maintenance
Edit the privacy notice and retention period in Settings before collecting applications. Set a separate backup retention policy. Restrict staff access and keep backups outside the website. Review audit records for administrative actions. Retention and deletion should be tested against your organization's policy.

## Scope
One organization and one application instance per SQLite data store. Gregorian, Jalali, calculated Hijri, Buddhist and Hebrew calendars are supported. Implemented phone formats are IR, KR, TR, AE and US; format checks do not prove ownership. No paid AI service is required. SMS/email automation, MFA/SSO, malware scanning, resume extraction and two-way calendar synchronization are not included.
