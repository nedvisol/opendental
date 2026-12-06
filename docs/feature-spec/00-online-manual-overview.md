# Open Dental - Online Manual and Product Overview

## 0. Provenance and honesty statement (read first)

- Direct fetching of the public manual FAILED. Every WebFetch to `www.opendental.com` and `opendental.com`
  returned `getaddrinfo ENOTFOUND` (host outside the session's allowed network domains). No manual page body
  was read in this session.
- One WebSearch ("Open Dental manual table of contents") succeeded. It returned only result titles/URLs and a
  short summary, confirming that these entry points exist (see section 6) and that parts of the documentation
  are restricted to customers (full Help is inside the program under Main Menu > Help).
- Everything below is therefore written from general, pre-existing knowledge of Open Dental's manual structure
  and typical dental-office workflow. Treat it as a DRAFT, medium confidence. It should be cross-checked against
  the source code (menus, forms, enums in /home/user/opendental) and against the live manual once
  `www.opendental.com` is added to the network allow-list.
- Items marked "(verify)" are the ones I am least sure of. Nothing here is verbatim from the manual.
- To redo with real data: allow `www.opendental.com`, then fetch `/manual/manual.html`, `/manual/alphabetical.html`,
  `/site/quickmanual.html`, and the `/site/` feature pages.

---

## 1. Manual table of contents, organized by module

The manual is organized mostly around the main-menu toolbar of the program plus a Setup area and a set of
service/integration topics. The program's main module buttons (left-hand module bar) are: Appts, Family, Account,
Treat' Plan, Chart, Images, Manage. Menus across the top: File, Setup, Lists, Reports, Tools, eServices, Help,
plus Clinic and Alerts items in multi-clinic setups.

### 1.1 Appointments module (Appts)
- Appointment book / daily view: Day, Week, work-week views; operatory columns; provider columns; time bar.
- Creating an appointment: from a patient, from a planned/unscheduled treatment, from the ASAP list or Pinboard.
- Pinboard: temporary holding area to drag appointments between days.
- Appointment types and colors: user-defined categories shown on the appointment bubble.
- Appointment status: Scheduled, Complete, Unscheduled (Unsched) list, Broken (missed), Planned appointment.
- Confirmation: confirmation status, confirmation request via text/email, Confirmation list.
- ASAP list / Web Sched ASAP: patients who want an earlier opening.
- Recall list, Recall scheduling: see section 1.9.
- Unscheduled list and Planned appointment tracker: procedures planned but not yet scheduled.
- Waiting room: patients who have arrived (status "arrived" / "in operatory"), time since arrival.
- Blockouts: non-appointment time (lunch, hygiene-only, emergency) with colors and rules.
- Operatories, provider schedules and employee schedules (overlay on the book).
- Appointment search: find an open slot by provider/time/day-of-week.
- Appointment rules / double-booking prevention, "Appointment Procedure Checking" (verify).
- Appointment printing: day sheets, route sheets, labels.
- Appointment views: saved layouts selecting which operatories/providers/columns display.
- Appointment Edit window: procedures attached, notes, lab case, confirmation, time pattern.
- Time pattern: the "X / /" slot pattern showing assistant (X) versus provider (/) time.
- Lab cases: tracking dental lab work tied to appointments.
- Appointment reminders and "Eclipboard / Web Sched" bookings.

### 1.2 Family module
- Patient selection / search: name, birthdate, phone, chart number, SSN, email, etc.
- Patient Edit: demographics, contact, guarantor, family members, "Super Family".
- Family members list, guarantor concept (the financial head), adding family, moving members between families.
- Insurance plans on file: subscriber, relationship, ordinal (primary/secondary), coverage dates, benefits.
- Referrals: referred in/out, referral source tracking.
- Patient fields (custom), patient notes (family, medical summary, service notes), patient status (Patient, NonPatient,
  Inactive, Archived, Deceased, Prospective).
- Recall (per patient): recall types, due dates, disable recall.
- Patient Portal login, texting opt-in, email opt-in, communication preferences.
- Merge patients, Patient Select window options, duplicate detection.
- Pharmacy and prescriber links; Employer; Medicaid / state ID; Chart number.
- Entering new patients; Add Family Member; "Add Patient" shortcut.
- Medical history and allergies summary (also available in Chart).
- Insurance verification fields and "Insurance Verify" list.
- Quick Add, Super family, Patient photo, Guarantor payment plans (cross-linked).

### 1.3 Account module
- Account view: ledger of procedures, adjustments, payments, claims, payment plans, statements, for the family.
- Charging procedures from completed work (the Chart completion posts to Account).
- Payments: patient payments, split payments across family members/providers, insurance payments from claims,
  prepayments (unearned income), refunds.
- Adjustments: write-offs, discounts, finance charges, late fees, adjustment types.
- Insurance claims: creating, editing (Claim Edit), attaching procedures, supplementals, preauthorizations, predeterminations.
- Claim statuses: Unsent, Hold for primary, Waiting to Send, Sent, Received, Rejected, Denied (verify).
- Claim payment (Enter Payment / Batch Insurance Payment): per-procedure payment, deductible, write-off,
  allowed amount, remarks, check number, deposit linking.
- Payment plans: installment plans with APR, due dates, automatic charges, dynamic payment plans (verify).
- Statements: patient statements (paper, electronic), account aging, statement mode (mail, electronic, email, in-office).
- Collections tools: Aging (0-30, 31-60, 61-90, 90+), Billing list, Collections mode.
- Insurance estimates: how the program computes expected insurance portion and patient portion per procedure,
  Insurance Plan benefits, deductibles, annual max, frequency limits, downgrades, fee schedules per plan.
- Credit card processing: PayConnect (integrated), Xcharge, Paysimple (verify), Pay Online via Patient Portal, QR / link pay.
- Receipts and Payment Notes, account Procedure Adj, Insurance Payment Plan (insurance pays in installments).
- Family balance vs patient balance, insurance estimates, "Treatment finished" posted, Tax adjustments.
- Repeating charges (monthly recurring), including card-on-file billing.
- Quickbooks / accounting export (verify).

### 1.4 Treatment Plan module (Treat' Plan)
- Treatment plans: Active, Inactive, Saved (signed) plans, Presented versus Accepted.
- Adding procedures to a plan from the Chart; priorities (e.g., 1, 2, 3, urgent, elective).
- Showing insurance estimate and patient portion per procedure; fees by fee schedule; discounts.
- Treatment plan printing, presentation, patient signature (topaz pad / e-sign), EClipboard treatment signing.
- Treatment plan statuses and "TP Tracker" (Treatment plan follow-up).
- Procedure group: Show Maximum, Show Subtotals, Show Totals, Sort by priority/tooth.
- Treatment finder / Procedures Not Billed, planned appointments creation.
- Sorting and filtering of Treatment plan list; Presenting multi-option plans (Option A/B).

### 1.5 Chart module
- Tooth chart: graphical odontogram (permanent/primary teeth, missing, implants, etc.), Perio chart.
- Procedure entry: ADA / CDT codes (D0120, D1110, D2391, etc.), tooth number/surface/range, status (TP, C, EC, EO, R, Cn).
- Progress notes (clinical notes with signatures / sealing), Commlog (communications log), Chart Views.
- Medical: medical history, allergies, problems, medications (Rx, eRx via NewCrop), vitals (verify).
- Perio exam: probe depths, bleeding, suppuration, mobility, furcation, with voice entry in some versions (verify).
- Prescriptions: Rx list, controlled substance logs, electronic prescribing (EHR modules).
- Procedure notes, Auto notes, Quick Paste notes, Canned text.
- Task/Tasklist related to patient; Treatment Area, Chart Procedures statuses.
- Sheet forms: medical history questionnaires, consent forms, referral letters (Sheets).
- Lab results, Tooth-based charting of existing and referring (EO, EC), Proc buttons (quick procedure buttons).
- Ortho chart (Ortho module): bracket placement, ortho auto-codes (verify).
- Orthodontic Banding / Retainers and contract tracking; Ortho Setup.
- Clinical decision support, CDS, Patient Education resources; Dental school: Instructors, student grading (niche).

### 1.6 Images module
- Image library: folder-structure of images per patient (radiographs, intraoral photos, scanned docs, PDFs).
- Mounts (layouts such as FMX and BWX), importing, scan, capture from sensors (bridge to Dexis, Schick, Carestream etc.).
- Image tools: crop, rotate, brightness/contrast, color, zoom, measurement.
- Image categories (Statements, Radiographs, Photos, Patient Information, Tooth Charts, etc.).
- Document storage: AtoZ folder (file system) versus database storage (cloud images).
- Sensor/camera bridges ("Programlinks"): Dexis, Schick, Planmeca, Apteryx XrayVision, Vistascan, etc.
- Sign documents, print, email images, Image Import, Export.
- Cloud Storage: Dropbox / Open Dental Cloud Images option (verify).

### 1.7 Manage module
- Manage module houses practice-wide tools: Billing, Statements, Insurance, deposits, tasks etc.
- Daily: Billing list, Deposits (batch of payments to bank), Daily Payments report link, Reports shortcut.
- Insurance sub-panels: Claims awaiting Send, Outstanding Claims, Claim reports.
- Unfinished/Unreconciled items (Procedures not billed, Insurance payments unreceived).
- Task list module (Tasks): inter-staff messaging with tasks lists, subscription, reminders.
- Appointments and Recalls extras: Reactivation, Recall list, Text messaging list.
- Claim Payments (EOB), ERA / 835 receipt processing, EFT.
- Time clock: employee clock in/out; Payroll Summary (Reports).
- Employees, Referral management and Web Forms (verify exact placement).

### 1.8 Setup (menu)
- Practice / Defs: practice information, Definitions (user-customizable categories like adjustment types,
  appointment colors, payment types, claim status).
- Fee schedules: standard, insurance, copay, allowed; fee schedule groups; fee override by clinic/provider.
- Procedure codes: code list, categories, treatment area, time pattern, auto codes, proc buttons.
- Insurance: carriers, plans, benefits, plan notes, claim forms, ClearingHouses, X12 / ERA settings.
- Providers, Employees, Clinics, Operatories, Schedules (provider/staff), Blockouts types.
- Appointments setup: views, appointment type, confirmations, ASAP.
- Account setup: auto-posting, Payment types, Finance charges, Statement settings, Billing defaults.
- Chart setup: chart views, auto notes, progress note settings, Medical (Eligibility), problems, allergies.
- Imaging setup: paths, sensors, categories, mount definitions.
- Letter and Sheet setup: Sheet Defs (forms), Letter merge, Email templates, Message templates.
- Messaging: text setup, email address setup, Webmail, Automated messages (reminders, recalls, confirmations).
- Security setup: user groups, users, permissions (see section 1.12), Passwords, Lock/timeouts, Audit.
- Data Paths, Network settings, Computers, Printers, Updates, Register Key, DatabaseMaintenance.
- Language and Region: Country (US, Canada) specific settings; Dentalcode, ICD/SNOMED lists.
- Programlinks: Bridges to third-party tools (imaging, payments, insurance, accounting, clinical, communication).
- Reporting: Report setup, Custom reports, Dashboard widgets, Queries.

### 1.9 Recall and Reactivation
- Recall types (prophy, perio maintenance, exam, bitewing, etc.), intervals (months/days) and triggers.
- Recall list: patients due, contacted status, mailing, emailing, texting, "Reminder" postcard.
- Reactivation list: patients lapsed over a long period.
- Recall scheduling: scheduling next visit from checkout/recall list; Planned appointment for next recall.
- Web Sched Recall: patient self-schedules a recall appointment online.

### 1.10 Reports (menu)
- Standard reports: Daily Payments, Daily Procedures, Day sheet, Production and Income (Daily/Monthly/Provider),
  Aging, Net Production by provider, Adjustments, Treatment Finder, Insurance Aging (verify), Outstanding Insurance Claims,
  Unfinished Treatment Plans, Procedures Not Billed, New Patients, Referral Analysis, Appointments, Broken Appointments,
  Cancellations, Capitation Utilization, Procedure Codes list, X-Ray lists, Birthday lists, Patients by Zip.
- Dashboard: Production, Collections, AR, New patients (customizable).
- Custom Reports: SQL query tool (User Query) and saved reports; Custom Report Writer (Report Setup).
- Statistics: Arbitrary reports from Reports menu and the Reports > Statistics category.
- Exports/Export: Billing, Insurance and accounting exports, MIPS/Quality measures (EHR), Public Health reports.
- Audit trail reports: Security, Permission usage, Patient views.

### 1.11 eServices (menu)
- Setup: Patient Portal, Web Sched (New patient, Recall, ASAP), eClipboard, Text Messaging, Email,
  Mobile (eConfirm), eReminders, Hosted Statements (eStatements), Pay Online, Reputation management.
- Listings, Signup portal, Billing for eServices, Reports for Messaging usage.
- Integrated Texting (SMS): two-way, group, scheduled; Short Codes (verify).
- Web Forms (new patient forms, intake): online sheet forms filled by patients.
- Patient Facing Kiosk, Digital check-in, eClipboard on tablet or phone.
- Appointment Scheduler: Web Sched Reply, Short Url, QR code.
- Reputation: review request via text/email (verify).
- eAssist, Chat / "Hosted Texting", Lead Management (marketing, verify).
- OpenDentalPhone: VoIP integration via Open Dental / Asterisk (verify), Call lists, Caller ID popup.

### 1.12 Security and Administration
- User groups and permissions: dozens of granular permissions (view chart, edit claims, adjust fees, void payments...).
- Users, passwords, auto-logoff, Lock mode, Clinic-based access restrictions.
- Audit Trail: every security-relevant action logged; Patient record viewing trail.
- Backups: Database backup/restore, Offsite backup, Cloud backup; Backup tool (verify).
- Database maintenance (DBM), Replication, Update Server / versions, Multi-computer setup.
- Cloud-hosted and thin-client (Open Dental Cloud, Citrix/RDP) usage.
- HIPAA: risk assessment, encryption, Business Associate Agreements, Security Log.
- Anti-virus / OS recommendations; Data conversion from other software.

### 1.13 Integrations, interfaces and developer
- Open Dental API (REST), Key / Dev Key, "API Reference" for third-party services (Query, Patients, Procedures, Appointments).
- FHIR interface (reading/writing patient resources).
- HL7 interface (ADT, SIU, DFT, etc.) for medical-dental integration.
- Bridges: Clearinghouses (DentalXChange, EDI Health Group, Claimstream, Tesia, etc.), Image sensors,
  Practice-management accessories (Dental Intel, Podium, Weave (verify), Pearl AI, Overjet AI, CareCredit).
- Insurance eligibility (270/271), Real-time claims status (276/277), Electronic attachments.
- ERA/EOB (835), Electronic funds, Statement vendors.
- Third-party Practice Reports (Dental Intel) and call/vendor tools.

### 1.14 Special editions / specialty topics
- Multi-clinic (Clinics): clinic tabs, per-clinic fees, claim forms, reports, user restrictions, Clinic list.
- Dental schools: students, instructors, requirements, grading, Dental School Setup, Evaluations.
- Orthodontics: Ortho Chart, Ortho banding, treatment length, auto ortho claims, Ortho charting codes.
- Canadian: CDA codes, CDANet insurance (claims, EOBs, eligibility), Provincial fee schedules, GST/PST, Canadian ICD (verify).
- EHR: Meaningful Use, quality measures, patient engagement, ePrescribing, Direct messaging (some legacy).
- Capitation / Medicaid: capitation plans, Medicaid ID, Dental Public Health.
- Other languages: Spanish forms and eServices (verify).
- Veterinarian: not supported.

### 1.15 Other manual topics (Quick Manual / Overviews / alphabetical index)
- Quick Manual: public condensed manual for prospects, arranged by category.
- Overviews: high-level feature summaries per module, with "highlights".
- Alphabetical index: A-Z list of all topics (the manual is meant to track the current Beta).
- Troubleshooting, Release notes ("What's new" by version), Tips and Tricks, Video library (verify).

---

## 2. End-to-end "day in the life" workflows

These are the conventional workflows as generally taught for Open Dental (paraphrased from general knowledge).

### 2.1 New patient intake
1. Patient calls or books through Web Sched New Patient; a "Prospective" or new patient record is created.
2. Front desk searches (Select Patient) to avoid duplicates; if none, Add Family / Add Patient in Family module.
3. Enter demographics: name, birthdate, address, phones, email, gender, guarantor, preferred contact method.
4. Enter insurance: choose or add carrier, plan (employer, group number, benefits), subscriber and subscriber ID.
5. Optional: run eligibility (270/271) to read benefits and verify coverage.
6. Send or collect intake forms: Web Forms / eClipboard / printed Sheets (medical history, consent, HIPAA, financial policy).
7. Imported form data populates patient record (medical history, allergies, insurance) and is reviewed by staff.
8. Schedule new patient exam, X-rays and cleaning in the Appts module; apply appropriate appointment type and time pattern.
9. Send confirmation by text/email; mark appointment confirmation status.

### 2.2 Scheduling
1. In Appts, pick operatory/provider column and time slot; click to create an appointment for the selected patient.
2. Attach procedures (from existing treatment plan or new), so the length and provider derive from the codes.
3. Set appointment note, type/color, confirmation status; optional lab case.
4. If no time fits, place on Pinboard, ASAP list or Unscheduled list; use appointment search to find openings.
5. Break appointment when patient cancels/no-shows (Broken or Cancel); optionally charge a missed-appointment fee and flag for follow up.
6. Rescheduling: move appointment by drag-and-drop; status is preserved.
7. Reminders and confirmations are sent automatically (eReminders / eConfirmations).

### 2.3 Check-in (arrival)
1. Patient arrives; front desk or eClipboard marks "Arrived"; patient enters the waiting room list.
2. Patient fills/updates forms on eClipboard tablet or kiosk (medical history, signature, address change).
3. Front desk verifies insurance and any outstanding balance/copay; may collect payment in advance.
4. Assistant seats patient: appointment status changes to "In operatory" / "Ready".
5. Clinical staff open the Chart module for the patient.

### 2.4 Charting (clinical)
1. Review medical history, allergies, premedication alerts and patient alerts in Chart.
2. Take radiographs and import to Images module (via sensor bridge); review images.
3. Perform exam; chart existing conditions, missing teeth, caries, perio findings; use the Perio chart where applicable.
4. Add treatment-planned procedures (TP) with codes, teeth and surfaces; they flow to the Treatment Plan module.
5. Complete procedures performed today: set status to Complete (C); fees and insurance estimates are calculated.
6. Write progress note (or auto note), sign/seal the note; create prescriptions where needed.
7. Set appointment complete; schedule next visit and recall.

### 2.5 Treatment planning and presentation
1. In Treatment Plan module, review procedures and fees with insurance estimates and patient portion.
2. Sort by priority, choose options, apply discounts; print or present on screen.
3. Obtain signature (saved TP) and acceptance; create planned appointments.
4. Track follow-up through the Unscheduled / Planned list and TP follow-up tasks.

### 2.6 Checkout
1. Front desk opens Account module (or Checkout window) for the family.
2. Review completed procedures posted today, insurance estimates and the patient portion.
3. Create the insurance claim(s) (primary, then secondary) automatically at completion or manually; attach attachments if needed.
4. Collect patient payment (cash, check, card via integrated processing); allocate to providers/procedures; print receipt.
5. Apply adjustments or discounts per office policy (permission controlled).
6. Schedule next appointment (from Planned appointments) and next recall; give patient a printed treatment summary if needed.
7. Payment appears on the Daily Payments report and deposit slip list.

### 2.7 Insurance claim to payment
1. Procedures are completed and a claim is created (Account module); claim holds provider, patient, plan, procedures, fees.
2. Review claim, add x-ray/narrative attachments, set claim type (primary, secondary, preauth); status Unsent / Waiting to Send.
3. Batch send claims via a clearinghouse (X12 837D) from Manage > Send Claims; status becomes Sent; clearinghouse reports (acknowledgments, rejections) are received.
4. Fix rejected claims and resend; follow up on outstanding claims (Outstanding Claims report), use real-time claim status (276/277) where supported.
5. Payer pays: receive EOB/ERA (835) electronically or paper check; enter claim payment (batch insurance payment) with check/EFT reference.
6. Allocate payment per procedure (insurance paid, deductible, write-off, patient responsibility); claim becomes Received.
7. If a secondary plan exists, create/send secondary claim with primary payment details.
8. Remaining patient balance is billed on statement; insurance write-offs are posted per contract.
9. Reconcile checks into a bank deposit (see 2.9).

### 2.8 Recall
1. Recall rows are generated when patients complete a recall procedure (e.g., prophylaxis), calculated by interval.
2. Staff open the Recall list, filter by date range, status and provider.
3. Contact patients by text/email/postcard/phone; log outcome (Commlog, recall status).
4. Patient books by phone, Web Sched Recall, or reply; schedule in Appts; recall status updates.
5. Unresponsive patients move to Reactivation after a long lapse.
6. Review of recall effectiveness via reports (Recall, Broken Appointments, Reactivation).

### 2.9 Daily deposit and closeout
1. Run end-of-day Daily Payments report (by clinic/provider/date) and compare with cash/check/card batches.
2. Reconcile card terminal batch with card payments posted.
3. Create deposit slip in Manage (Deposit): select un-deposited checks/cash, group, print slip; deposit links payments.
4. Review Daily Procedures / Day sheet; review unscheduled treatment and tasks left for tomorrow.
5. Check claims created but not sent, balances of the day, and open tasks (Task list).
6. Back up database (automatic/offsite) and lock or log off workstations.

### 2.10 Month-end billing and closeout
1. Resolve outstanding claims: run Outstanding Claims / Insurance Aging; contact payers; resend or write off.
2. Post remaining payments, adjustments, finance charges; verify Procedures Not Billed.
3. Run Billing list (Manage > Billing): filter by aging and balance; generate statements (mail, electronic, hosted).
4. Send statements (Print, eBill via statement vendor, Email); review collections tasks.
5. Run monthly reports: Production and Income, Aging, Net Production by provider, Adjustments, New Patients, Referrals.
6. Reconcile ledger totals; lock the date range (Security: "Lock Date") to prevent backdated edits.
7. Review payroll summary / time clock; export accounting data if needed.
8. Review insurance estimates, fee schedules, and update year-start insurance benefits when a new year begins.

### 2.11 Other recurring routines (brief)
- Morning huddle: print schedule, review medical alerts, confirm unconfirmed patients, review ASAP list, unfilled hours.
- Insurance verification for next-day appointments.
- Treatment follow-up calls from the planned/unscheduled list.
- Lab case tracking, inventory ordering (outside core), referral letters.

---

## 3. Actors / roles and the modules they use

| Role | Primary responsibilities | Modules/menus mainly used |
|---|---|---|
| Front desk / receptionist | Scheduling, check-in/out, collecting payment, new patient entry, confirmations, phones | Appts, Family, Account (payments), Manage (Tasks), eServices (texting) |
| Dentist (provider) | Exam, diagnosis, treatment planning, procedures, notes, Rx | Chart, Treat' Plan, Images, Appts (view), Perio |
| Hygienist | Prophy, perio therapy, perio charting, radiographs, recall findings | Chart (Perio), Images, Appts, Recall |
| Dental assistant | Room set-up, X-rays, assisting, charting entry, lab cases | Chart, Images, Appts (status), Tasks |
| Office manager / practice owner | Staff and schedules, reports, security, fee schedules, accounting | Setup, Reports, Manage, Security, Account (adjustments) |
| Billing / insurance coordinator | Claims, EOBs, ERA posting, follow-up, collections, statements, verification | Account, Manage (Billing, Claims), Family (Insurance), Reports (Aging) |
| Treatment coordinator | Presenting plans, financial arrangements, follow-up | Treat' Plan, Account (payment plans), Appts (planned) |
| Patient | Fills forms, books online, pays, reads statements, signs consents | Patient Portal, Web Sched, eClipboard, Pay Online, Web Forms |
| Guarantor | Financially responsible party for family | Account, statements |
| Insurance carrier / payer | Adjudicates claims, issues EOB/ERA, eligibility | Claims (X12), ERA, eligibility |
| Clearinghouse | Routes claims, eligibility, status, ERAs between office and payers | Setup > Clearinghouses, Send Claims |
| Payment processor / bank | Card processing, deposits | Account, Deposits |
| Dental lab / specialist | Receives cases/referrals | Lab Cases, Referrals |
| Statement / messaging vendors | Print/mail statements, SMS provider | eServices, Billing |
| IT / system administrator | Install, backup, network, DB maintenance, updates, API keys | Setup (Data paths), Security, DBM, API |
| Developer / third-party integrator | Builds apps against API/FHIR/HL7 | Open Dental API, FHIR, HL7 |
| Dental student/instructor (dental school only) | Requirements, grading, approvals | School modules (niche) |
| Auditor/compliance officer | HIPAA review, audit trail | Security, Audit Trail |

---

## 4. Notable marketed/documented features and essentiality for a typical small general-dentistry practice

Rating legend: Essential = a practice cannot run without it or will lose core function; Common = most
practices use it; Niche = specialized, optional.

| Feature | Short description | Rating |
|---|---|---|
| Appointment book (Appts) | Scheduling, operatories, blockouts, pinboard | Essential |
| Patient/Family records | Demographics, guarantor, family linkage | Essential |
| Charting (tooth chart, progress notes) | Procedure entry, notes, status | Essential |
| Account ledger and payments | Charges, payments, adjustments, balances | Essential |
| Insurance claims and benefits | Plans, estimates, claims, payments | Essential |
| Fee schedules and CDT codes | Procedure fees per plan/provider | Essential |
| Treatment planning | Phased plans with estimates | Essential |
| Reports (production, aging, daily) | Standard financial and operational reports | Essential |
| Security / user permissions / audit trail | Role-based access, logs | Essential |
| Backups and database maintenance | Data protection | Essential |
| Clearinghouse e-claims (837D) | Electronic submission | Essential |
| Recall system | Recall list, intervals, reactivation | Essential |
| Images module and sensor bridges | X-ray storage and acquisition | Essential |
| Perio charting | Probing/exam records | Common (essential for hygiene) |
| ERA/835 and EFT | Electronic remittance posting | Common |
| Eligibility 270/271 | Real-time benefit checks | Common |
| Statements / Billing list | Patient statements, aging collections | Common |
| Payment plans | Installments, recurring charges | Common |
| Integrated card processing (PayConnect etc.) | Card payments in the account | Common |
| Text messaging (integrated SMS) | Reminders, confirmations, 2-way texting | Common |
| Email | Reminders, statements, templates | Common |
| Web Sched (recall, new patient, ASAP) | Online self-scheduling | Common |
| Patient Portal | Patient online access to records/forms/pay | Common |
| eClipboard | Tablet/phone check-in and forms | Common |
| Web Forms / Sheets | Digital intake and consent forms | Common |
| eReminders / eConfirmations | Automated appointment messaging | Common |
| Hosted statements / eBills | Electronic statement delivery | Common |
| Task lists | Internal messaging/work queue | Common |
| Tasks, Commlog | Communication tracking | Common |
| Prescriptions / eRx | Writing and e-prescribing | Common |
| Referral tracking | Source and outbound referrals | Common |
| Lab cases | Lab tracking | Common |
| Pay Online / QR payments | Patient paying from link | Common |
| Time clock / payroll summary | Employee hours | Niche-Common |
| Open Dental API | REST access for third-party apps | Common (via vendors), Niche for in-house |
| Third-party bridges (Dental Intel, Pearl, Overjet, Podium, CareCredit) | Analytics/AI/marketing/financing | Niche-Common |
| Phone integration (VoIP) | Caller ID popup, call logs | Niche-Common |
| Multi-clinic | Several locations, per-clinic data/permissions | Niche (essential if DSO) |
| Cloud hosting / remote access | Open Dental Cloud / RDP | Common (deployment choice) |
| FHIR | Standards-based data exchange | Niche |
| HL7 | Medical-dental message interface | Niche |
| Ortho module | Ortho charting, banding, contracts, auto claims | Niche (essential for ortho) |
| Dental school module | Students, instructors, requirements | Niche |
| Canadian version (CDA codes, CDANet) | Canada-specific claims and codes | Niche (essential in Canada) |
| US-specific (CDT, X12 837D/835, HIPAA) | Standard for US practices | Essential in US |
| EHR (MU/quality measures) | Certification-related reports | Niche |
| Capitation / Medicaid | Capitated plans, Medicaid IDs | Niche |
| Reputation management / reviews | Review requests | Niche |
| Lead / marketing tools | Campaigns, mass messaging | Niche |
| Custom queries (SQL) and report writer | Ad hoc data analysis | Common for managers |
| Data conversion tools | Import from other PMS | Niche (one-time) |
| Sheets / custom forms designer | Build own forms | Common |
| Super family | Multi-household financial linking | Niche |
| Insurance verification workflow | Tracking verification status | Common |

Observations for rebuild priority:
- Tier 1 (MVP): patients/families, appointments, chart, procedures and fees, account ledger, payments, claims
  with insurance estimates, treatment plans, security with audit, daily/monthly reports, recall, images.
- Tier 2: clearinghouse X12 (837D/835/270-271), statements/billing, payment plans, card processing, forms/sheets,
  messaging (SMS/email), task lists, Rx, perio, referrals, lab cases.
- Tier 3: Patient Portal, Web Sched, eClipboard, API, multi-clinic, ortho, integrations.
- Tier 4: dental school, Canadian, FHIR, HL7, EHR quality measures, capitation.

---

## 5. Open questions to verify against the source and the live manual

1. Exact module-bar order and the main-menu structure (File/Setup/Lists/Reports/Tools/eServices/Help/Clinics).
2. Actual claim status values and the exact ordering of the claim lifecycle.
3. Which functions sit in "Manage" versus "Account" in the current version (Billing, Deposits, Send Claims placement).
4. Whether features flagged "(verify)" (Weave, reputation, lead management, dynamic payment plans, Lock Date naming) exist as stated.
5. The permission list (enum Permissions) and the definition categories (enum DefCat) in the codebase; these are the authoritative lists.
6. Version-specific features: manual describes only the newest Beta, so feature availability by version is unknown.

---

## 6. URLs

### 6.1 Attempted and FAILED to fetch (DNS/network allow-list: ENOTFOUND)
- https://www.opendental.com/manual/manual.html
- https://www.opendental.com/site/features.html
- https://opendental.com/manual/manual.html

### 6.2 Appeared in the WebSearch result list (titles/URLs only; page bodies NOT read)
- https://opendental.com/site/quickmanual.html (Quick Manual, public condensed manual)
- https://opendental.com/Manual/manual.html (manual index)
- https://www.opendental.com/manual/manual.html
- https://opendental.com/help254/overview.html (Table of Contents for a versioned help set, v25.4)
- https://www.opendental.com/manual/alphabetical.html (alphabetical index)
- https://opendental.com/manual243/manual.html (versioned manual 24.3)
- https://opendental.com/manual/mainmenu.html and https://opendental.com/Manual/mainmenu.html (main menu topic)
- https://opendental.com/site/documentation.html
- https://www.opendental.com/manual/aaprototype.html
- https://opendental.com/manual/dentalintel.html (Dental Intel bridge)
- https://www.opendental.com/manual/podiumod.html (Podium bridge)
- https://opendental.com/site/usingodblank.html

### 6.3 Content basis
Sections 1-4 derive from general knowledge, not from these pages. No claim here should be attributed to the
live manual until the pages are actually fetched.
