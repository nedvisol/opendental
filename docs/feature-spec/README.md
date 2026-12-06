# Open Dental feature-parity specification (v24.3)

Purpose: describe what Open Dental does today (actors, flows, key entities) so a replacement dental practice system can be scoped for feature parity and the existing data migrated.

Source of truth: the C# code in this repo (`OpenDentBusiness/TableTypes`, `Data Interface`, `OpenDental/Forms`, `Main Modules`). The public online manual could not be fetched from this environment (host not allow-listed), so file `00` is a general-knowledge draft and must be verified.

## How to read this

| File | Domain | Status |
|---|---|---|
| `00-online-manual-overview.md` | Manual TOC, workflows, roles, feature ratings | **Draft, unverified** (no web access) |
| `01-patients-insurance.md` | Patient, family, referral, carrier, plan, subscriber, benefits, discount plans | Code-derived |
| `02-scheduling-recall.md` | Appointments, operatories, schedules, recall, reminders, Web Sched | Code-derived |
| `03-clinical.md` | Procedures, chart, tooth chart, treatment plans, perio, medical, ortho, imaging, forms | Code-derived |
| `04-financial-claims.md` | Payments, claims, **insurance estimate engine**, ERA/EDI, statements, aging, payment plans, GL | Code-derived |
| `05-admin-platform-integrations.md` | Security, reports, tasks, setup prefs, bridges, HL7, API, architecture, NFRs | Code-derived |

Each domain file has: purpose, features, actors, key flows, entities (columns, enums, FKs), integrations, rebuild priority, and open questions.

## Actors

| Actor | Main modules | Typical work |
|---|---|---|
| Front desk / receptionist | Appointments, Family, Account | Schedule, confirm, check in, collect payment, update demographics and insurance |
| Dentist (provider) | Chart, Treatment Plan, Images | Exam, chart, diagnose, treatment plan, complete and sign procedures |
| Hygienist | Chart (perio), Appointments, Recall | Perio charting, prophy, recall visits |
| Dental assistant | Chart, Images, Appointments | Room patients, take images, chart under supervision |
| Insurance / billing coordinator | Account, Manage (claims), Family (insurance) | Verify benefits, send claims, post insurance payments and ERAs, work aging |
| Office manager | Manage, Reports, Setup | Statements, reports, security, fee schedules, deposits |
| Admin / IT | Setup, Security, DB maintenance | Users, permissions, backups, upgrades, bridges |
| Patient | Web Sched, Patient Portal, eClipboard, eForms, text/email | Self-schedule, fill forms, pay online, receive reminders |
| External systems | Clearinghouse, payers, card processors, labs, imaging, eRx, phone | EDI 837/835/270/271, payments, bridges |

## Core end-to-end flows

1. **New patient**: create Patient (guarantor = self or existing family) → add insurance (Carrier → InsPlan → InsSub → PatPlan, benefits) → intake forms (Sheet/EForm) → schedule appointment.
2. **Scheduling**: pick operatory/provider/time in the calendar → Appointment (pattern in 5-min slots, procedures attached) → conflict checks (overlap, blockouts, AppointmentRule) → confirmation/reminder → check-in.
3. **Treatment**: chart procedures as TP → treatment plan → schedule (Planned Appt) → complete (status C; fee locked in, estimates recomputed, claim/ledger effects) → clinical note and signature.
4. **Checkout and billing**: completed procedures → patient payment (Payment + PaySplits) and/or claim creation (Claim + ClaimProcs) → set next recall/planned appt.
5. **Insurance claim to cash**: create claim → send (837D via clearinghouse or paper form) → track (Etrans, ClaimTracking) → receive payment (manual or 835 ERA) → ClaimPayment/deposit → write-offs/adjustments → bill remaining patient portion → statement.
6. **Recall**: Recall due dates derived from procedure types → recall list → contact (text, email, postcard, Commlog) → schedule hygiene visit.
7. **Month end**: aging → statements/dunning → collections; production and income reports; deposits.

## Key entity map (see domain files for columns and enums)

- **People/groups**: `patient` (family = shared `Guarantor`; no family table), `guardian`, `employer`, `referral`/`refattach`, `patientlink`.
- **Insurance**: `carrier` → `insplan` ← `inssub` (subscriber) → `patplan` (patient's ordinal coverage); `benefit`, `covcat`/`covspan`, `feesched`/`fee`.
- **Scheduling**: `appointment`, `operatory`, `schedule`/`scheduleop`, `recall`/`recalltype`, `plannedappt`, `apptview`.
- **Clinical**: `procedurelog` (status lifecycle TP/C/EC/EO/R/D/Cn/TPi), `procedurecode`, `proctp`/`treatplan`, `toothinitial`, `perioexam`/`periomeasure`, `disease`, `allergy`, `medicationpat`, `document`/`mount`, `sheet`/`eform`.
- **Money**: `claim`, `claimproc` (the estimate/payment record per procedure per plan), `claimpayment`, `payment`/`paysplit`, `adjustment`, `payplan`/`payplancharge`, `statement`, `etrans`/`etrans835`, `deposit`.
- **Platform**: `userod`/`usergroup`/`grouppermission`, `securitylog`, `pref`, `definition` (`Def`), `task`, `commlog`, `program`/`programproperty`, `signalod`.

## Highest-risk areas to rebuild

1. **Insurance estimate engine** (`ClaimProcs.ComputeBaseEst` + `Benefits`): deductibles, annual max, frequency/waiting limits, COB, substitutions, write-offs. Specified in `04` §5 and `01` §9. Plan a golden-test suite from real data.
2. **Balances and aging**: stored on the guarantor row, credits applied oldest-first, payment plan interplay (`04` §11).
3. **`Procedures.Update` side effects** and procedure status transitions (`03` §1).
4. **The `-1` sentinel** on ClaimProc money/percent fields (`04` §20): `-1` means blank, `0` is a real value.
5. **Appointment pattern encoding** and double-booking rules (`02` §1).
6. **EDI**: 837D out, 835 in, 270/271 eligibility (`04` §7).
7. **Data migration**: schema is a single MySQL/MariaDB database with ~420 tables and hundreds of `Pref` and `Def` rows driving behavior.

## Suggested phasing (details per file)

- **MVP (single-office general dentistry)**: patients/families, insurance plans and benefits, appointments with operatories and schedules, chart with procedures and tooth chart, treatment plans, payments and adjustments, claims with estimate engine and 837D, statements, basic recall, security/audit, core reports, document/image storage.
- **Phase 2**: 835 ERA, eligibility 270/271, payment plans, perio, medical and Rx, eForms, reminders and Web Sched, tasks, email/SMS, card processing integration, multi-clinic, fee schedule groups, more reports.
- **Later / niche**: ortho, lab cases, dental school, EHR/MU and HL7/FHIR, Canadian and international claims, GL accounting, Central Manager, bridges for third-party hardware, wiki, supplies.

## Known gaps in this spec

- Online manual not verified (`00`).
- Enum values not listed: `SubstitutionCondition`, `TreatmentArea`, `EraAutomationMode`.
- eConnector (background service) and Open Dental HQ-hosted services (SMS, web hosting, eServices) are not in this repo, so their behavior is inferred from data models.
- Suspected 24.3 bug noted in `02` (`TryAdjustAppointment` passes `appointment.Op`, not `opNum`). Do not replicate.
- REST API, EHR, WebApps and some bridge projects are in `OpenDental.sln` but not in this repo. Report formulas and bridge behavior in `05` are inferred from names, not fully traced.
- Architecture risks to avoid copying (`05`): reflection-based `Meth` middle tier that resends the password per call; inconsistent `FKey` meaning across permissions; `ClinicNum` 0 meaning different things by context; ~200 DBM integrity checks that exist because the schema has few foreign keys.
- Not yet specified: report SQL semantics beyond the catalog, UI layouts/screens, data volumes and a column-by-column migration mapping.
