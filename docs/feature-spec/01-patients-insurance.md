# 01 - Patients, Families & Insurance (Open Dental 24.3)

Sources read: `OpenDentBusiness/TableTypes/*.cs`, `OpenDentBusiness/Data Interface/{Patients,InsPlans,InsSubs,PatPlans,Benefits,Carriers,CovCats,CovSpans,DiscountPlans,DiscountPlanSubs,Guardians,Popups,PatientLinks,Referrals,InsVerifies,InsBlueBooks,PatientNotes,...}.cs`, `OpenDentBusiness/Logic/BenefitLogic.cs`, `OpenDentBusiness/Db Multi Table/{Family,Ledgers}.cs`, `OpenDentBusiness/Data Interface/ClaimProcs.cs` (ComputeBaseEst), `OpenDental/Main Modules/ControlFamily.cs`, `OpenDental/Forms/{FormPatientEdit,FormInsPlan,FormPatientMerge,...}.cs`, `OpenDentBusiness/Db/Enumerations.cs`.
All enum integers below are the stored DB values (enums are stored as ints; strings noted otherwise).

---

## 0. Domain summary

This domain is the "who" and "who pays" core of the product.

* **Patient** is a single wide table (`patient`, ~100 columns). There is NO separate `family` table: a family is the set of patients sharing the same `patient.Guarantor` (= the PatNum of the guarantor, who has `Guarantor==PatNum`). A "SuperFamily" is a second grouping level (`patient.SuperFamily` = PatNum of the super-family head, who must be a guarantor). Aging/balances are stored denormalized on the guarantor row only (`Bal_0_30..BalOver90, BalTotal, InsEst, PayPlanDue`).
* **Patient deletion is soft**: `PatStatus=Deleted(4)`; `Archived(3)` is used for merged-from patients. Real DELETE of patient rows only happens for abandoned/temp inserts (`GetPatNumsForDeletion`).
* **Insurance is a 4-layer model**: `Carrier` (company) -> `InsPlan` (employer/group plan definition with fee schedules, plan type, benefits) -> `InsSub` (a subscriber's enrollment in a plan: subscriber PatNum, subscriber ID, effective/term dates, assignment of benefits) -> `PatPlan` (a covered *patient's* link to an InsSub with ordinal = priority 1/2/3.., relationship to subscriber, patient-specific ID). `Benefit` rows hang off either an InsPlan (`PlanNum`, normal) or a PatPlan (`PatPlanNum`, per-patient override). Benefits are modelled on X12 271 EB segments (type, coverage level, category, time period, qualifier/quantity, code/code group).
* Insurance **estimates** (claimproc rows) are computed by `ClaimProcs.ComputeBaseEst` using `Benefits.GetPercent/GetDeductibleByCode/GetLimitationByCode/IsExcluded`, fee schedules (`InsPlans.GetAllowed/GetCopay`) and COB rules (`InsPlan.CobRule`). The claim/claimproc/fee-schedule tables themselves belong to other agents; the *benefit lookup and estimate math* is documented here.
* Adjacent features: Guardians (many-to-many patient relationships), Popups (alert messages at patient/family/superfamily level, archived on edit), PatField (user-defined custom fields), Referrals (referred-to/from), Employer, ZipCode/County, Language (UI translation + per-patient preferred language), Patient merge/clone links, Discount plans (non-insurance fee-schedule discount subscriptions; mutually exclusive with insurance), InsVerify (insurance verification worklist), Blue Book (allowed-fee estimation for out-of-network category-percentage plans), PatRestriction (block scheduling).
* Heavy audit/security: `SecurityLog` entries for create/edit/merge/SSN view etc., `InsEditLog` (plan/carrier/benefit/employer field-level history), `InsEditPatLog` (patplan/inssub history), `Patient.SecurityHash` (tamper detection of PatNum).
* Everything is also exposed through the Open Dental REST API (`...ForApi` methods) and HL7/834/CCD; cached "short" lists (`Carriers`, `CovCats`, `CovSpans`, `Employers`, `PatFieldDefs`, `Referrals`, `ZipCodes`, `InsFilingCodes`) are client caches refreshed via Signalod.

---

## 1. Patient (core demographics & status)

### 1.1 Purpose
Master record for every person the practice tracks: patients, prospects, non-patients (e.g., referral sources, insurance subscribers who are not treated), deceased/inactive/archived people. All other modules key off `PatNum`.

### 1.2 Features / capabilities
* Create/edit patient with name parts (LName, FName, MiddleI, Preferred, Title, Salutation), gender (+ optional preferred pronoun override in `patientnote.Pronoun`), marital/family `Position`, birthdate, SSN (US format ###-##-####, stored without dashes), address (2 lines, city, state, zip, country, county), 3 phones (Hm/Wk/Wireless), email, contact preferences (confirm/contact/recall/confidential contact method), texting consent (`TxtMsgOk` YN, `ShortCodeOptIn`), preferred language, preferred scheduling window (SchedBeforeTime/SchedAfterTime/SchedDayOfWeek), "ask to arrive early" minutes.
* Primary & secondary provider, fee schedule override, billing type (Definition), clinic, site, chart number (unique unless pref `OmhNy`), student status/school name, grade level & treatment urgency (public health), ward/admit date (hospital), premed flag, planned-appointment-is-done flag, date of first visit, date/time deceased, Medicaid ID, responsible party (another patient), employer + employment note, credit type, EMR fields (ICE name/phone, race/ethnicity CDCREC codes, sexual orientation/gender identity via `EhrPatient`).
* Notes: address note (`AddrNote`), family financial urgent note (`FamFinUrgNote`, guarantor-level), medical urgent note (`MedUrgNote`), appointment modification note (`ApptModNote`), and big text notes in `patientnote` (Medical, Service, MedicalComp, Treatment, FamFinancial).
* Status management with side effects (see 1.5): recalls auto-disabled for non-active statuses; deceased flow offers to delete future appointments; "Patient Status Setter" tool bulk-moves patients (e.g., Patient -> Inactive) by date of last proc/appointment and clinic (`Patients.GetPatsToChangeStatus`).
* "Same for whole family" propagation checkboxes on save: address (family or superfamily), billing provider (PriProv), notes, email/phone, arrive-early. Only affects archived members if user has `ArchivedPatientEdit`.
* Patient search (`Patients.GetPtDataTable(PtTableSearchParams)`): last/first name (prefix LIKE), phone (digit-stripped REGEXP or `phonenumber` table), address (punctuation -> wildcard), city, state, SSN, birthdate, chart number, PatNum, billing type, subscriber ID, email, country, registration key, invoice number, clinic(s), site, guarantor-only, hide inactive, show archived, show merged, specialty and next/last visit columns, exact-match ranking, paging. Also `GetPatientsByNameAndBirthday`, `GetSimilarList`, `GetPatientsByPartialName`, duplicate checks on name+birthdate(+email+phone).
* Masking of SSN & DOB (`PatientSSNMasked`, perms `PatientSSNView`, `PatientDOBView`); unmask logged.
* Radiology/PHI helpers: `IsFieldPHI`, `GetPatientsForPhi` (patient + guardian dependents for portal).
* Patient "clones" (see section 11) and "merge" (section 10).
* Pictures: Family module shows patient photo (image category flagged "Patient Picture").
* Auto-formatting of phones (`TelephoneNumbers.AutoFormat`), name capitalization on new-patient quick-add (`CreateNewPatientNameHelper`), zip -> city/state auto-fill from `zipcode` table, USPS address verification (optional, pref + support), county from list, state autocomplete.
* Required-field engine (`RequiredField` rules with conditions) - warns but lets user override with log entry `RequiredFields`.
* ADT HL7 outbound (A04 on new, A08 on edit) and HIE queue entries on patient save when those integrations are enabled.

### 1.3 Actors
Front desk (add/edit, search, family), billing office (guarantor, billing type, balances), clinical staff (medical notes, premed), office manager (merge, status tool, required fields), patient (portal / eClipboard / web forms write back to patient), API/integrations (HL7, REST, Mobile).

### 1.4 Key flows

**A. Add new patient (new family)**
1. Main menu "Add Patient" (or quick-add from Appointments/Search) -> `Patients.CreateNewPatient(...)`: names normalised (first letter upper), `PatStatus=Patient`, `Gender=Unknown`, `BillingType=ClinicPrefs.PracticeDefaultBillType`, PriProv, ClinicNum, phones formatted; row inserted; `Guarantor=PatNum` set immediately (own family).
2. SecurityLog `PatientCreate`; an internal-only `custreference` row is inserted.
3. User fills `FormPatientEdit` (`IsNew=true`). Validation: LName required; PriProv required; chart number unique; county must exist in `county`; warn on possible duplicate (same name AND (same birthdate OR either birthdate blank)); SSN regex warn; grade level must be valid when Public Health enabled; US SSN format; required-field rules (soft).
4. Save (`Patients.SavePatientEdit`) runs: update patient; upsert `patientnote`; update `ehrpatient`; reconcile `patientrace` rows; upsert `commoptout`; PatRestriction ApptSchedule upsert/remove (+ log); apply "same" checkboxes; sync linked `referral` row if patient is a referral source; `UpdateRecalls` (see 1.5); HL7/HIE; specialty `DefLink` upsert; security logs (address, billing type, PriProv changes); fires `ODEvent.Patient`.
5. Recall rows are created by Recalls.Synch (scheduling agent).

**B. Add family member (Family module "Add")**
1. Requires `PatientEdit`. A *temporary* patient is inserted with `PatStatus=Deleted` (so a crash leaves an invisible row) and copies from the currently selected patient: LName, address 1/2, city, state, zip, phones, email, TxtMsgOk/ShortCodeOptIn, CreditType, PriProv (unless pref `PriProvDefaultToSelectProv`), SecProv, FeeSched, BillingType, AddrNote, ClinicNum.
2. `FormPatientEdit(IsNew)` opens. If user cancels, temp row stays Deleted and is later purgeable. If OK, row's `Guarantor` set to the current family's guarantor, and `SuperFamily` copied if the guarantor's family is in a superfamily; status from the form.
3. `Position`/relationship defaults: `Patients.SetDefaultRelationships` can auto-create Guardian rows (oldest male/female adult in family -> Father/Mother, etc.; requires at least one adult and one child; skipped if the family already has guardians).

**C. Move family member / split family (Family module "Move")**
1. If the patient is the guarantor: not allowed if head of superfamily with other members; if other members exist and none are merged-from, blocked ("make another member guarantor first").
2. Non-guarantor: warn "financial notes will not be transferred, popups will be copied". Option 1 "new family": `Popups.CopyForMovingFamilyMember` (family-level popups copied to the leaver and from leaver to old guarantor), set `Guarantor=PatNum`, keep SuperFamily; if pref `SuperFamNewPatAddIns` and in a superfamily, add superfamily guarantor's primary insurance to the new family. Option 2 "existing family": pick any member of target via patient select; copy family popups; if superfamily differs, `Popups.CopyForMovingSuperFamily`; set Guarantor and SuperFamily to target's. Log `PatientEdit`.
3. Guarantor TSI (collections) check: cannot move if the guarantor is in Transworld collections (`IsGuarantorTSI`).

**D. Change guarantor** (`Patients.ChangeGuarantorToCur`): moves `FamFinUrgNote` and `patientnote.FamFinancial` from old guarantor to the new one, then updates `Guarantor` on every family member (rehash). If old guarantor headed a superfamily the superfamily head is moved too (`MoveSuperFamily`).

**E. Delete patient (soft)** (Family module "Delete", requires `PatientEdit`): blocked if ANY of: procedures, appointments, claims, adjustments, paysplits, claimprocs, commlogs, payment plans, ins plans (patplan or subscriber), referrals attached, medications, superfamily head, sheets, repeat charges, credit cards, registration keys, perio exam, clones, discount plan, allergies, problems. Guarantor can be deleted only if sole member. Result: `PatStatus=Deleted, ChartNumber="", ClinicNum=0, FeeSched=0, SuperFamily=0, Guarantor=PatNum`; family/superfamily popups moved to guarantor/superfamily head (`Popups.MoveForDeletePat`); recalls disabled (`IsDisabled=true, DateDue=min`); log "Patient deleted". Notes/plans are not deleted.

**F. Set deceased**: choosing `Deceased` status when future scheduled appts exist prompts to delete them (cancel keeps old status); recalls disabled.

**G. Change status elsewhere**: Patient Status Setter tool; merge sets `Archived`; `Archived` -> other status blocked if `PatientLinks.WasPatientMerged`.

### 1.5 Key data entities

**Table `patient`** (PK `PatNum` bigint; `[CrudTable IsLargeTable, IsSecurityStamped]`)

| Column | Type / enum | Notes |
|---|---|---|
| LName, FName, MiddleI, Preferred, Title, Salutation | string | `Salutation` blank -> derived from Preferred/FName (`GetSalutation`) |
| PatStatus | enum PatientStatus | 0 Patient, 1 NonPatient ("Non-patient"), 2 Inactive, 3 Archived, 4 Deleted, 5 Deceased, 6 Prospective. `Deleted` only offered in UI if already Deleted. |
| Gender | enum PatientGender | 0 Male, 1 Female, 2 Unknown, 3 Other |
| Position | enum PatientPosition | 0 Single, 1 Married, 2 Child, 3 Widowed, 4 Divorced |
| Birthdate | date (min = unknown, year<1880) | `Age` is computed, not stored (`Patients.DateToAge`) |
| SSN | string | digits only in US |
| Address, Address2 (CleanText), City, State, Zip, Country, County | string | County must exist in `county` if non-blank |
| HmPhone, WkPhone, WirelessPhone, Email | string | also mirrored to `phonenumber` table for search |
| Guarantor | FK patient.PatNum | **family key**. Guarantor row has Guarantor==PatNum |
| SuperFamily | FK patient.PatNum | head of superfamily (must be a guarantor); 0 none. Synched across entire family |
| HasSuperBilling | bool | superfamily billing: statements roll up to superfamily head |
| ResponsParty | FK patient.PatNum | person responsible for finances (nursing homes) |
| PriProv / SecProv | FK provider.ProvNum | PriProv never 0 (set to practice default); `GetProvNum` falls back to practice default then first non-hidden |
| FeeSched | FK feesched | used only if patient has no insurance; insurance plan fee sched wins |
| BillingType | FK definition (DefCat BillingTypes) | `IsBillingTypeInUse` blocks def deletion |
| ClinicNum, SiteNum | FKs | clinics feature |
| ChartNumber | string | unique check `ChartNumUsedBy`; `GetNextChartNum` helper |
| EstBalance, Bal_0_30, Bal_31_60, Bal_61_90, BalOver90, InsEst, BalTotal, PayPlanDue | double | **only maintained on the guarantor row**; non-guarantors always 0 (see 1.6) |
| HasIns | string "I" or "" | maintained by `Patients.SetHasIns` (any patplan exists) |
| EmployerNum, EmploymentNote | FK employer / string | |
| AddrNote, FamFinUrgNote (guarantor-level), MedUrgNote, ApptModNote | strings | FamFinUrgNote moves with guarantor |
| StudentStatus ("N"/"F"/"P"), SchoolName, GradeLevel (enum PatientGrade 0 Unknown,1..12 First..Twelfth,13 PrenatalWIC,14 PreK,15 Kindergarten,16 Other), Urgency (enum TreatmentUrgency 0 Unknown,1 NoProblems,2 NeedsCare,3 Urgent) | | public health |
| DateFirstVisit, AdmitDate, DateTimeDeceased | dates | |
| PreferConfirmMethod / PreferContactMethod / PreferRecallMethod / PreferContactConfidential | enum ContactMethod | 0 None,1 DoNotCall,2 HmPhone,3 WkPhone,4 WirelessPh,5 Email,6 SeeNotes,7 Mail,8 TextMessage |
| TxtMsgOk, ShortCodeOptIn | enum YN | 0 Unknown,1 Yes,2 No |
| SchedBeforeTime/SchedAfterTime (TimeSpan), SchedDayOfWeek (byte), AskToArriveEarly (int min) | | |
| Language | string | 3-letter ISO (eng, spa) or custom name; choices from pref `LanguagesUsedByPatients`; special value "Declined to Specify" |
| Premed, PlannedIsDone, HasSignedTil | bool | |
| MedicaidID, CanadianEligibilityCode (byte 1..4) | | Canada: FT student with school required if 18+ |
| CreditType, Ward, TrophyFolder, ImageFolder | string | ImageFolder = per-patient image directory name |
| BillingCycleDay | int default 1 | repeating-charge billing day |
| DiscountPlanNum | FK discountplan | legacy/denormalized; actual subscription in `discountplansub` |
| PatNumCloneFrom | FK patient | explicit clone flag |
| SmokingSnoMed | string | EHR |
| SecUserNumEntry, SecDateEntry, DateTStamp | audit | |
| SecurityHash | string | salted hash of PatNum (`Patients.HashFields`); invalid hash shows warning triangle |

**Table `patientnote`** (PK = FK `PatNum`, 1:1, lazily created): FamFinancial (guarantor's value overrides for all family members), Medical, Service, MedicalComp, Treatment, ICEName, ICEPhone, OrthoMonthsTreatOverride (-1 default), DateOrthoPlacementOverride, Consent (flags; 1=ShareMedicationHistoryErx), UserNumOrthoLocked (soft lock), Pronoun (enum PronounPreferred 0 None/use gender,1 HeHim,2 SheHer,3 TheyThem).

**Table `patientrace`**: PatientRaceNum, PatNum, Race (deprecated enum, -1 NotSet), CdcrecCode (FK cdcrec; e.g. 2054-5; special "ASKU-RACE","ASKU-ETHNICITY","MULTI-RACE"). Multiple rows per patient; `Reconcile` diffs on save; ethnicity = HierarchicalCode starts with "E". Not copied on merge (avoid duplicates).

**Table `patrestriction`**: PatRestrictionNum, PatNum, PatRestrictType (enum PatRestrict 0 None, 1 ApptSchedule). ApptSchedule blocks creating/moving/editing appointments (checked in scheduling code; perm `PatientApptRestrict`).

**Table `patfield` / `patfielddef` / `patfieldpickitem`** (custom fields):
* patfielddef: PatFieldDefNum, FieldName (treated as natural key; renames cascade via `PatFields.UpdateFieldName`), FieldType (enum PatFieldType 0 Text,1 PickList,2 Date,3 Checkbox,4 Currency,5 InCaseOfEmergency(deprecated),6 CareCreditStatus,7 CareCreditPreApprovalAmt,8 CareCreditAvailableCredit), PickList (deprecated), ItemOrder, IsHidden (hidden unless a patient already has a value).
* patfieldpickitem: PatFieldPickItemNum, PatFieldDefNum, Name, Abbreviation (used in SuperFamily grid), IsHidden, ItemOrder.
* patfield: PatFieldNum, PatNum, FieldName, FieldValue (text; date stored as user-typed string; Checkbox = "1" or row deleted; currency culture-neutral), SecUserNumEntry/SecDateEntry/SecDateTEdit. Permission `PatientFieldEdit`; edit/delete logged. Fields can be shown in Family module (display field "PatFields") and Superfamily grid.

**Other tables touched by patient (documented elsewhere but keyed by PatNum):** `custreference`, `ehrpatient`, `commoptout`, `phonenumber`, `payortype`, `familyhealth`, `deflink` (specialty).

### 1.6 Business rules & computations
* **Family** = all patients with the same `Guarantor`. `Patients.GetFamilies` loads `patient f INNER JOIN patient p ON f.Guarantor=p.Guarantor`, ordered guarantor first then by Birthdate (oldest first); includes Deleted patients to avoid concurrency crashes. `Family.Guarantor` = member where `Guarantor==PatNum`.
* **Superfamily**: `GetBySuperFamily`, `AssignToSuperfamily(guarantor, sfNum)` sets `SuperFamily` and `HasSuperBilling=1` on all members of that guarantor's family; `MoveSuperFamily(old,new)`; `DisbandSuperFamily` (perm `SuperFamilyDisband`; also converts SF-level popups to family level). Only guarantors may be SF head; cannot move the head while other SF members exist; deleting requires removal. Super-family grid in Family module lists member families with balances and chosen PatField columns.
* **Aging / family balance** (`Ledgers.ComputeAging(guarantors, asOfDate)`; same SQL mirrored in custom aging report) - results written to guarantor's `patient` row (non-guarantors set to 0), via a temp `famaging` table when computing all families (guarded by pref `AgingBeginDateTime` lock). Transaction set per patient: completed procs (`ProcStatus=2`, `ProcFee*(UnitQty+BaseUnits)`), claimprocs (negative InsPayAmt + WriteOff for statuses != NotReceived; estimates `InsPayEst`/`WriteOff` for NotReceived), adjustments, paysplits (patient payments `TranType='PatPay'`), payplan charges (`ChargeDate <= asOf + PayPlansBillInAdvanceDays`), payplan principal/interest per pref `PayPlansVersion`. Rules: charges (positive amounts excluding PatPay) bucketed by age (`<-90`, `-90..-60`, `-60..-30`, `-30..asOf`) based on TranDate; all credits (negatives + patient payments, dated <= asOf) are applied **oldest bucket first**; `BalTotal` = sum of everything incl. future-dated (excluded after asOf if historic); `InsEst = sum(InsPayEst)+sum(WriteOff est)` of not-received claimprocs; `PayPlanDue` = payplan charges due minus credits. Optional modes: `AgingProcLifo` (age by procedure), writeoff aged (`woAgedType`), monthly vs daily aging pref (`AgingCalculatedMonthlyInsteadOfDaily`, `DateLastAging`). Patient-level (non-guarantor) balances never stored; `GetAgingList` and `FamAgings` tables serve statements/reports.
* **Patient status -> recalls** (`UpdateRecalls`): Archived/Deceased/Inactive/NonPatient/Prospective => all recalls `IsDisabled=true, DateDue=min`; transition back to `Patient` => re-enable and `Recalls.Synch`.
* **Name formatting**: `GetNameLF` ("Last, (Pref) First M"), `GetNameFL`, `GetNameFirstOrPrefL`, formal with Title, etc. - used pervasively; rebuild needs the same set of formatters.
* **Duplicate detection** on create: `GetListByName` then compare birthdate; warn not block.
* **Age/minor**: `DateToAge`, `IsMinor(birthdate, date, minorAge)`.
* **Billing provider "same"**: `UpdateBillingProviderForFam` only if user has `PatPriProvEdit`.
* **Concurrency**: `Update(patient, oldPatient)` writes only changed columns; `PatientCrud` also re-hashes `SecurityHash`.
* **Hide archived**: `ArchivedPatientSelect`/`ArchivedPatientEdit` permissions gate seeing/editing Archived patients.
* **Reminders/templates**: `Patients.ReplacePatient(message)` substitutes [FName], [LName], [NameF], etc. for email/text/letter templates.

### 1.7 Integrations
HL7 ADT (A04/A08), HIE queue, REST API (`GetPatientsSimpleForApi`, `GetChangedSince`), Open Dental Mobile/eClipboard, patient portal (`HasPatientPortalAccess`, `PatientPortalInvite`), Web Forms (`FormPatientPickWebForm` -> create or update patient from sheet), X12 834 import (`GetAllPatsFor834Imports`, match by name+birthdate), USPS address verification, Pearl/Transworld (TSI guarantor lock), SMS short code opt-in, CCD/EHR (race/ethnicity CDCREC, SNOMED smoking), Texting via `PatComm`.

### 1.8 Rebuild priority
**MVP** - the patient/family model, status semantics, search, edit, guarantor/move/split/soft-delete rules and security logging are required by every other module.
(Phase 2: superfamilies, clones, status setter tool, required fields, USPS verify. Later: HL7/EHR/Canada fields, public-health fields.)

---

## 2. Family module & family-level billing

### 2.1 Purpose
Landing page for a patient showing the family, demographics, insurance, recalls, superfamily and clone relationships; entry point for family/insurance management.

### 2.2 Features
* Grids: **Patient Info** (configurable via display-field category `PatientInformation`: Last, First, Middle, Preferred, Preferred Pronoun, Title, Salutation, Status, Gender, Position, Birthdate, Age, Address, City, State, Country, Tax Address, Zip, Hm/Wk/Wireless Phone, Contact Method, Chart Num, Billing Type, Ward, AdmitDate, DischargeDate, Primary Provider, Payor Types, Language, Clinic, ResponsParty, Referrals, PatFields, Guardians, Arrive Early, Super Head, References, Pat Restrictions, ICE Name/Phone, plus notes); **Family members** (name, position, gender, status, age, recall due; double-click selects member; right-click context for details); **Insurance** (per patplan: ordinal, carrier, subscriber, ID, relationship, effective/term, benefit summary: annual max, deductible, remaining, frequency); **Recall**; **SuperFamily**; **Patient Clones**; plus discount plan row, and popups.
* Toolbar: Family Members Add / Delete / Set Guarantor / Move; Clones Add/Sync/Break (if `ShowFeaturePatientClone`); Super Family Add/Remove/Disband (if `ShowFeatureSuperfamilies`); Add Insurance dropdown and Discount Plan dropdown (hidden if `EasyHideInsurance`); bridges (programs on `EnumToolBar.FamilyModule`).
* Family popups (`Popup` PopupLevel Family/SuperFamily) shown on patient selection; right-click "Popups for family".
* "Family balancer" (`FormFamilyBalancer`/`FamilyBalancer`) bulk tool that creates income-transfer payments to balance guarantor accounts.
* Family-level fields shared: `FamFinUrgNote`, `patientnote.FamFinancial` (stored on guarantor), balances on guarantor, statement/billing type; `UpdateFamilyBillingType`, `UpdateAllFamilyBillingTypes`.
* Super family: `SuperFamHasSameAddrPhone`, address sync for entire SF (`addressSameSuperFamily` checkbox).
* Unmask SSN/DOB with permission checks.

### 2.3 Actors
Front desk, billing, treatment coordinators.

### 2.4 Key flows
See Patient flows B-E. Additional:
* **Select patient**: `GlobalFormOpenDental.PatientSelected` loads `Patients.GetFamily`, family popups (`Popups.GetForPatient`), `InsSubs.RefreshForFam`, `InsPlans.RefreshForSubList`, `PatPlans`, `Benefits`, `PatientNotes.Refresh`, `RefAttaches`, `Guardians`, `PatRestrictions`, `PatFields`, `DiscountPlanSub`, clone links.
* **Add to SuperFamily** (`AddSuper`): pick another family, `AssignToSuperfamily`; if pref `SuperFamNewPatAddIns`, copy superfamily head's primary insurance to members (`AddSuperGuarPriInsToFam`).
* **Remove from SuperFamily**: sets `SuperFamily=0` for that guarantor's family, copies SF-level popups to patient (`Popups.CopyForMovingSuperFamily`).

### 2.5 Entities
`patient` (see 1.5), `patientnote.FamFinancial`, `famaging` (transient), `popup`, `patientlink`, `discountplansub`.

### 2.6 Rules
Family-level balance = guarantor row aggregate (see 1.6). Patient-level display splits by walking transactions. Moving a patient never moves financial data; only popups are copied. Superfamily statements: members with `HasSuperBilling` roll to the SF head.

### 2.7 Integrations
Statements/e-statements (billing agent), Transworld collections (`IsGuarTSI`), bridge programs.

### 2.8 Priority
**MVP** for family grid/add/move/set guarantor; **Phase 2** for superfamily, balancer, clones.

---

## 3. Guardians & other patient-to-patient relationships

### 3.1 Purpose
Record guardian (and non-guardian) relationships between patients, for consent, appointment display, portal PHI access and EHR.

### 3.2 Features
* Many-to-many link between two PatNums (not required to be in the same family).
* `IsGuardian` true => shows in "Guardians" appointment view field and family module field; grants patient-portal PHI access to the child's record (`GetPatNumsForPhi`).
* Default relationship builder (`butGuardianDefaults` -> `SetDefaultRelationships`).
* Relationships listbox of family members available as the "other" party.

### 3.3 Actors
Front desk.

### 3.4 Flow - add guardian
1. FormPatientEdit -> Add -> `FormGuardianEdit` (pick family member or any patient, choose relationship, tick Is Guardian).
2. On save `Guardians.Sync(new, old)`; if the edit form is cancelled `RevertChanges`.
3. On patient merge, all guardian rows for the merged-from patient are deleted (prevent duplicates).

### 3.5 Entity `guardian`
GuardianNum PK; PatNumChild FK patient; PatNumGuardian FK patient (if Relationship = Mother, PatNumGuardian is the mother); Relationship enum GuardianRelationship: 0 Father,1 Mother,2 Stepfather,3 Stepmother,4 Grandfather,5 Grandmother,6 Sitter,7 Brother,8 CareGiver,9 FosterChild,10 Guardian,11 Grandparent,12 Other,13 Parent,14 Stepchild,15 Self,16 Sibling,17 Sister,18 Spouse,19 Child,20 LifePartner,21 Friend,22 Grandchild; IsGuardian bool. `[IsSynchable]` for CEMT.
Related: `familyhealth` (EHR family medical history by relationship Parent/Sibling/Offspring + DiseaseDef + PersonName).

### 3.6 Rules
`Guardians.GetGuardianRelationshipStr` localizes names; `ExistForFamily(guar)` prevents default builder from overwriting; `DeleteForFamily`.

### 3.7 Integrations
Patient portal, eClipboard, appointment view fields.

### 3.8 Priority
**Phase 2** (minors are common, but core flows work without it; simplified "guardian" flag is minimal).

---

## 4. Popups (alert messages)

### 4.1 Purpose
Short alert shown when a patient/family is selected (e.g., "Allergic to latex", "Account in collections").

### 4.2 Features
* Levels: Patient(0), Family(1), SuperFamily(2), Automation(3, UI-only, never in DB).
* Optional auto-disable at `DateTimeDisabled`; manual disable; history is retained.
* Edit creates an **archive copy** of the previous version (history via `PopupNumArchive` chain); "delete" = archive. Popup edit log per `PopupEdit` permission.
* Fade popup / display popup forms; "popups for family" viewer including deleted ones.

### 4.3 Actors
Any staff; office manager for policy.

### 4.4 Flows
1. Select patient -> `Popups.GetForPatient(pat)` returns non-archived rows where (`DateTimeDisabled > now OR = min`) AND (PatNum = patient OR (PatNum in family AND level=Family) OR (PatNum in superfamily AND level=SuperFamily)).
2. Add/Edit popup -> if text changes, copy old row to archive (`IsArchived=1`, `PopupNumArchive` -> new parent) and insert new current row with new `DateTimeEntry`.
3. Family moves/deletes: `CopyForMovingFamilyMember`, `CopyForMovingSuperFamily`, `MoveForDeletePat`, `RemoveForDisbandingSuperFamily` (convert SF level to family).

### 4.5 Entity `popup`
PopupNum PK; PatNum FK; Description (text); IsDisabled (deprecated); PopupLevel enum EnumPopupLevel; UserNum FK userod; DateTimeEntry; IsArchived; PopupNumArchive FK popup (0 for current & deleted); DateTimeDisabled.

### 4.6 Rules
Archived/deleted rows are never shown on selection; the "most recent deleted" can be restored by creating a new row. DateTimeEntry is preserved on copies (`EditPopupDate`).

### 4.7 Integrations
Appointment book hover, patient select, Automation (triggers can create popups).

### 4.8 Priority
**MVP-light** (single patient/family level, text, disable date); history/archive chain is **Phase 2**.

---

## 5. Employer, Zip/County, Language, Payor type

### 5.1 Purpose
Reference lists supporting patient & plan data entry.

### 5.2 Features
* **Employer** (`employer`: EmployerNum, EmpName, Address, Address2, City, State, Zip, Phone). Only name is used in UI. Employers are found/created by name (`GetEmployerNum(empName)` inserts if missing), autocomplete, "Combine employers" (`Employers.Combine` repoints patients and insplans, deletes), delete blocked when in use (`DependentPatients`, `DependentInsPlans`). Insert/Update/Delete log via `InsEditLog(InsEditLogType.Employer)`; perm `EmployerCreate`.
* **ZipCode** (`zipcode`: ZipCodeNum, ZipCodeDigits, City, State, IsFrequent). Zips are *copied* into patient rows, not linked. Frequent zips appear in a dropdown in Patient Edit; typing a zip auto-fills city/state when exactly one match.
* **County** (`county`: CountyNum, CountyName, CountyCode) - used in public health; patient.County validated against list; rename cascades to patients.
* **Language**: (a) UI translation tables `language` (ClassType + English phrase) and `languageforeign` (Culture + Translation) - dynamic per culture; (b) patient-facing `languagepat` (PrefName or EFormFieldDefNum, Language, Translation) for email/text templates and eForms; (c) `patient.Language` string chosen from pref `LanguagesUsedByPatients` (comma-separated 3-letter codes/custom names). Templates choose translation matching patient language.
* **PayorType** (`payortype`: PayorTypeNum, PatNum, DateStart, SopCode FK sop, Note). Time-series of source of payment for public health (SOP codes e.g. 81 self-pay); DateStart of next row = end of prior. Plans have a default `InsPlan.SopCode`.

### 5.3 Actors
Office admin (setup), front desk (select).

### 5.4 Flows
* Pick employer when typing in patient/plan edit: textbox -> list of similar names -> select or create new on leave (`IsEmployerValid` prompts).
* Zip validation: on Leave, if zip not in table, prompt to add (`butEditZip`).

### 5.5 Entities - see above.
### 5.6 Rules
Employer match is case-insensitive by name; Combine is destructive (keep one). Zip list has no FK; deleting never harms patients. County rename synchronizes.
### 5.7 Integrations
USPS/zip import tools, HL7 PID, 834 import (employer, group).
### 5.8 Priority
Employer: **MVP** (insurance plans use it). Zip: **Phase 2** (convenience). County/PayorType: **Later** (public health). Language (patient-facing): **Phase 2**; UI localization **Later**.

---

## 6. Referrals

### 6.1 Purpose
Track referral sources ("referred from" patients/doctors/ads) and outgoing referrals ("referred to" specialists) with status, for production-by-referral reports, thank-you slips, claim referring-provider fields.

### 6.2 Features
* Referral directory with names, title (DMD/DDS), SSN/TIN (`UsingTIN`), NPI, specialty (Definition), phones, email, address, business name, notes, display note (global scheduling note shown in patient info), hidden flag (cannot delete, only hide), preferred flag (filter), `NotPerson` (e.g., Yellow Pages), `IsDoctor`, `IsTrustedDirect` (Direct secure email), custom referral slip sheet (`Slip`), link to a patient (`PatNum`; a patient can also be a referral source - name/address kept in sync on patient save/merge).
* Attach to patient (RefAttach) with date, type, order, note, transition-of-care flag, referred procedure + completion date, referring provider (for RefTo).
* "Referral procedure tracking" (`FormReferralProcTrack`): list referred-to attachments with status and procedures completed.
* Merge referrals (`Referrals.MergeReferrals`): repoint `claim.ReferringProv` and `refattach.ReferralNum`, delete `referralcliniclink` rows and the from-referral (perm `ReferralMerge`).
* Per-clinic referral visibility via `referralcliniclink`.

### 6.3 Actors
Front desk, referral coordinator, marketing.

### 6.4 Flow - add referral to patient
1. FormPatientEdit/Family module "Referred From" -> choose referral (or new; "Other" referral exists as fallback `Referrals.GetOther`) -> `RefAttach` row (RefType RefTo/RefFrom/RefCustom). For RefTo, status progresses None -> Scheduled -> Consulted -> InTreatment -> Complete (or Declined).
2. Referral Add/Edit require `ReferralAdd`/`ReferralEdit`. Delete blocked if attached to patients, claims or procedures.

### 6.5 Entities
`referral` (ReferralNum PK; LName, FName, MName, SSN, UsingTIN, Specialty FK definition, ST, Telephone (10 digits), Phone2, Address, Address2, City, Zip, Note, IsHidden, NotPerson, Title, EMail, PatNum FK, NationalProvID, Slip FK sheetdef, IsDoctor, IsTrustedDirect, DateTStamp, IsPreferred, BusinessName, DisplayNote).
`refattach` (RefAttachNum PK, ReferralNum FK, PatNum FK, ItemOrder (1-based), RefDate, RefType enum ReferralType 0 RefTo/1 RefFrom/2 RefCustom, RefToStatus enum ReferralToStatus 0 None/1 Declined/2 Scheduled/3 Consulted/4 InTreatment/5 Complete, Note, IsTransitionOfCare (EHR), ProcNum FK, DateProcComplete, ProvNum FK (-1 unless RefTo), DateTStamp).

### 6.6 Rules
Only the first RefFrom (by ItemOrder) is "the" referrer for `GetReferralForPat`; `GetIsDoctorReferralsForPat` feeds claim referring provider. Merge of patients moves refattach and updates the patient's referral row with surviving patient's info.

### 6.7 Integrations
Claims (referring provider on 837/ADA form), EHR transition of care/CCD, letters/referral slip sheets, email templates (`ReplaceRefProvider`).

### 6.8 Priority
**Phase 2** (MVP can ship with a single free-text referred-by, but dental practices expect it quickly).

---

## 7. Carrier

### 7.1 Purpose
Insurance company master list with claim routing data.

### 7.2 Features
* Name, address, phone, **ElectID** (payer ID for e-claims), `NoSendElect` (0 SendElect, 1 NoSendElect, 2 NoSendSecondaryElect), hidden flag, appointment-view text color (`ApptTextBackColor`), `CarrierGroupName` (FK definition; groups carriers for Blue Book), `TIN` (834 import key), coinsurance inverted flag (`IsCoinsuranceInverted`: carrier returns patient % rather than ins %), trusted etrans flags (`TrustedEtransFlags` flags: 1 RealTimeEligibility), COB override (`CobInsPaidBehaviorOverride`: 0 Default,1 ClaimLevel,2 ProcedureLevel,3 Both), ERA automation override (`EraAutomationOverride` enum EraAutomationMode, UseGlobal falls back to pref `EraAutomationBehavior`), ortho payment consolidation (`OrthoInsPayConsolidate`: 0 Global,1 On,2 Off).
* Canada: `IsCDA`, `CDAnetVersion`, `CanadianNetworkNum`, `CanadianEncryptionMethod` (deprecated =1), `CanadianSupportedTypes` ([Flags] CanSupTransTypes bit per CDANet message type: 08 eligibility,18,07 COB,11e,21e,02 reversal,12,03 predetermination,13,04,14,24 email,05,15,06,16,09 attachment).
* Big list search (`GetBigList` by name/phone/ElectID/canadian/hidden); **combine carriers** (`Carriers.Combine`: repoints `insplan`, `insbluebook`, `etrans.CarrierNum/CarrierNum2`, writes InsEditLog rows, deletes others); delete only if no insplan (any subscriber) and no etrans uses it; **GetIdentical** (see flow).
* Carrier change auditing (`CarrierCreate`, `CarrierEdit`, `InsPlanChangeCarrierName` perms + InsEditLog).

### 7.3 Actors
Insurance coordinator/billing.

### 7.4 Flow - choose carrier in the plan window
1. User types in carrier name; list of similar carriers appears; select or fill in all fields.
2. On plan save `Carriers.GetIdentical(carrier)` searches for a carrier with identical name, address, address2, city, state (LIKE), zip, ElectID, NoSendElect AND phone (digits-only compare). Found -> reuse CarrierNum. Not found -> insert new carrier (US/other); in Canada throw "Carrier not found" (must be added from list).
3. If carrier **name** changed from original and claims have been received for the plan, user is warned (`CheckForReceivedClaims`) because that would alter historical carrier for those claims; changing is logged (`InsPlanChangeCarrierName`).

### 7.5 Entity `carrier`
CarrierNum PK; CarrierName; Address; Address2; City; State; Zip; Phone; ElectID; NoSendElect enum; IsCDA; CDAnetVersion; CanadianNetworkNum; IsHidden; CanadianEncryptionMethod; CanadianSupportedTypes flags; TIN; CarrierGroupName FK definition; ApptTextBackColor (int ARGB); IsCoinsuranceInverted; TrustedEtransFlags; CobInsPaidBehaviorOverride; EraAutomationOverride; OrthoInsPayConsolidate; SecUserNumEntry; SecDateEntry; SecDateTEdit. Cached in `Carriers` (short list = non-hidden).

### 7.6 Rules
Carriers are shared by many plans; editing a carrier from a plan creates a new carrier if any key field differs (rather than mutating shared row), unless "change for all" flows. `Carriers.IsMedicaid(carrier)` is name/ElectID-based. `GetByNameAndPhone` auto-creates carriers during 834 import / eligibility response.

### 7.7 Integrations
Clearinghouse payer lists (ElectID lookup/`FormElectIDs`), X12 837/270/271/835, CDANet, 834 import, Blue Book carrier groups.

### 7.8 Priority
**MVP** (needed to bill claims). Canadian fields **Later**.

---

## 8. Insurance plan, subscriber, patient-plan (InsPlan / InsSub / PatPlan)

### 8.1 Purpose
Model who has what coverage, in what order, and how each plan calculates allowed amounts/COB.

### 8.2 Features
* **InsPlan (plan definition)**: group name/number, division no (Canada plan suffix), employer, carrier, `PlanType` (string: `""`=category percentage (default), `"p"`=PPO percentage, `"f"`=flat copay, `"c"`=capitation), fee schedules: `FeeSched` (the fee schedule used to calc allowed/UCR for PPO or flat; for category % plans it's the "fee schedule override" billed fee), `CopayFeeSched` (patient copay amounts - capitation/flat/fixed benefit), `AllowedFeeSched` (out-of-network allowed amounts, type OutOfNetwork), `ManualFeeSchedNum` (manual Blue Book schedule), `ClaimFormNum`, `UseAltCode`, `ClaimsUseUCR` (bill UCR fee even though PPO), `IsMedical`, `FilingCode` (+`FilingCodeSubtype`) for e-claims, `ShowBaseUnits`, `CodeSubstNone` (no downgrade substitution), `IsHidden`, `HideFromVerifyList`, `MonthRenew` (benefit year renewal month 1-12, 0 = calendar year), `PlanNote`, `RxBIN`, Trojan ID, Dentaide card seq (Canada), `SopCode` (payor type default), `BillingType` override, `HasPpoSubstWriteoffs` (default true), `ExclusionFeeRule` (0 PracticeDefault,1 DoNothing,2 UseUcrFee), `IsBlueBookEnabled` (default true), per-plan overrides of zero-writeoff prefs (`InsPlansZeroWriteOffsOnAnnualMaxOverride`, `InsPlansZeroWriteOffsOnFreqOrAgingOverride`: YN 0 default, 1 true, 2 false), per-visit amounts (`PerVisitPatAmount`, `PerVisitInsAmount` - auto-create a visit procedure from prefs when appt scheduled/completed), **COB rule** `CobRule` (0 Basic, 1 Standard, 2 CarveOut, 3 SecondaryMedicaid), **ortho auto-claims**: `OrthoType` (0 InitialClaimOnly, 1 InitialPlusVisit, 2 InitialPlusPeriodic), `OrthoAutoProcFreq` (0 Monthly,1 Quarterly,2 SemiAnnual,3 Annual), `OrthoAutoProcCodeNumOverride`, `OrthoAutoFeeBilled`, `OrthoAutoClaimDaysWait`. Canadian: `CanadianPlanFlag` (A/V/N), `CanadianDiagnosticCode`, `CanadianInstitutionCode`.
* **InsSub (subscription)**: PlanNum, Subscriber (patient who holds the policy), DateEffective, DateTerm, ReleaseInfo, AssignBen (assignment of benefits/pay dentist), SubscriberID, BenefitNotes, SubscNote. One plan can have many subs; "Plans for family" lookups; subscribers list/move (`FormSubscribersList`, `FormSubscriberMove` -> `InsSubs.MoveSubscribers`, blocked for subscribers with a claim dated today for that plan); bulk `SetAllSubsAssignBen`.
* **PatPlan (patient coverage)**: PatNum, InsSubNum, Ordinal (1=primary, 2=secondary...; medical plans interleaved - `PatPlans.GetOrdinal(PriSecMed)` returns the nth dental or first medical), `IsPending`, `Relationship` to subscriber (enum Relat 0 Self,1 Spouse,2 Child,3 Employee,4 HandicapDep,5 SignifOther,6 InjuredPlaintiff,7 LifePartner,8 Dependent), `PatID` (patient-specific ID, if differs from subscriber ID), ortho overrides (`OrthoAutoFeeBilledOverride` -1 = plan default, `OrthoAutoNextClaimDate` blank = ortho stopped).
* Plan edit window (`FormInsPlan`): plan picker ("pick from list"), employer, carrier (autocomplete), plan type, fee schedules, filing code, benefits grid (`FormInsBenefits` / quick frequency editor `FormBenefitFrequencies`), benefit notes, subscriber change, relationship, ordinal, pending flag, drop, delete, verify (patplan + plan), eligibility request (270/271 via Etrans), adjustments (`InsAdj` - insurance used/deductible adjustments as claimproc Adjustment status), audit logs, substitution codes (`FormInsPlanSubstitution`), ortho settings, Trojan import (`butImportTrojan`), IAP lookup (`butIapFind`), Dentaide label printing.
* List tools: Insurance Plans list (`FormInsPlans`: search by employer/carrier/group name/number/plan num/ trojan; **merge plans** `FormInsPlansMerge` -> `InsPlans.ChangeReferences`; bulk change fee schedule `ChangeFeeScheds`; bulk change plan type `ChangeInsPlanTypes`; generate allowed fee schedules `GenerateAllowedFeeSchedules`; hide unused plans `UnusedHideAll`; set all COB rule `UpdateCobRuleForAll`; "overrides" list).
* Insurance remaining view (`FormInsRemain`), insurance history setup (`FormInsHistSetup` - which procedure codes count as the "last exam/BW/pano/etc." for frequency), `InsPayFix`.
* Medicaid secondary logic (CobRule=3), capitation estimates (CapEstimate claimproc).

### 8.3 Actors
Insurance coordinator, front desk (add coverage at check-in), clinical coordinator (verifies benefits), billing.

### 8.4 Key flows

**A. Add insurance to a patient (Family module -> Add Insurance)**
1. Block if patient has a discount plan ("Cannot add insurance if patient has a discount plan").
2. Prompt "Is this patient the subscriber?" Yes -> subscriber=current patient. No -> `FormSubscriberSelect` (family members) -> subscriber.
3. If subscriber has existing InsSubs, `FrmInsSelectSubscr` lists them + "New". Choose existing -> use that InsSub/InsPlan.
4. New plan path: insert blank `insplan` (PlanType `""`, EmployerNum = subscriber's employer), `inssub` (Subscriber, SubscriberID defaults to subscriber's `MedicaidID`, `ReleaseInfo=true`, `AssignBen=pref InsDefaultAssignBen`); auto-create default **Benefit** rows: one `CoInsurance` per non-hidden CovCat having `DefaultPercent != -1` (percent = DefaultPercent, TimePeriod CalendarYear, CodeNum 0) plus **zero deductible** (Individual, MonetaryAmt=0, CalendarYear) for the Diagnostic and RoutinePreventive eBenefit categories.
5. Insert `patplan` (Ordinal = existing patplan count+1, Relationship=Self, InsSubNum). Open `FormInsPlan` (`IsNewPlan`, `IsNewPatPlan`).
6. User completes plan (see Save logic 8.6). On Cancel the new patplan (and new plan+benefits) is deleted from within the dialog. On OK: SecurityLog `PatPlanCreate`; `TreatPlans.UpdateTreatmentPlanType` (patient TPs switch from discount-plan/no-ins to insurance); estimates recomputed; `Patients.SetHasIns` => `HasIns="I"`.
7. Perms involved: `InsPlanCreate/Edit/CreateSub/EditSub/AddPat/DropPat/PickListExisting/ChangeSubsc/ChangeAssign/ChangeCarrierName/Merge/OrthoEdit/VerifyList`.

**B. Drop insurance** (`FormInsPlan` Drop): blocked if patient has a claim for that plan dated today; `PatPlans.Delete(patPlanNum)` deletes patplan, its per-patient benefits, `InsVerify` (PatientEnrollment), un-assigns the verify user, decrements the other patplans' ordinals (InsEditPatLog per change), **recomputes estimates for all patient procs incl. completed** (removing claimproc estimates for that plan). Subscriber/plan remain.

**C. Delete plan** (`InsPlans.Delete`): blocked if any claim, any non-estimate claimproc, any complete/broken/ptnote appointment referencing plan, any payplan, or >1 subscriber. Deletes the single subscriber (if allowed; this deletes its patplans, estimates), all benefits (logged), the plan, and `InsVerify` for plan.

**D. Change plan for all subscribers vs create new** (in `FormInsPlan.butSave_Click`): when editing a plan shared by other subscribers, user chooses (radio) "change all subscribers" -> `InsPlans.Update`, or "create new plan if needed" -> `InsPlans.Insert` (new PlanNum), `InsSub.PlanNum` repointed, **benefits copied** (BenefitNum=0 -> insert) and `SubstitutionLinks.CopyLinksToNewPlan`. Picking an existing plan from list and then editing handles 10 sub-cases (regions 4-10 + 5a/6a for users without InsPlanEdit): empty "new" plan gets deleted if replaced by picked plan; insHist claimprocs repointed (`UpdatePlanNumForInsHist`). After save: `Benefits.UpdateList(old,new)` (diff-only), `InsSubs.Update`, `InsSubs.SynchPlanNumsForNewPlan` (claims, claimprocs, payplans, etrans, insbluebook now point to the sub's plan), `InsPlans.ComputeEstimatesForSubscriber`, InsEditPatLog, security log for subscriber change; blue book rows deleted when plan no longer `PlanType==""` or blue book disabled else `InsBlueBooks.UpdateByInsPlan`.

**E. Change priority (ordinal)**: edit Ordinal in plan window -> `PatPlans.SetOrdinal` renumbers others sequentially (clamped to 1..count) with InsEditPatLog entries; estimates recomputed on close (`_hasOrdinalChanged`). `ControlFamily.UpdateConflictingOrdinals` repairs duplicates. After merges, `SetOrdinal` normalizes.

**F. Combine/merge plans**: `FormInsPlansMerge` -> pick plan to keep; `InsPlans.ChangeReferences(planNum, planTo)`: updates `appointment.InsPlan1/2`, deletes old plan's benefits (logged), updates `claim.PlanNum/PlanNum2`, `claimproc.PlanNum`, `insbluebook` (kept only when target is category-% & blue-book enabled else deleted), `etrans.PlanNum`, `inssub.PlanNum`, `payplan.PlanNum`; old plan deleted. Perm `InsPlanMerge`.

**G. Eligibility/benefit import** (270/271): `FormInsPlan.butGetElectronic_Click` sends via clearinghouse (X12 270) or DentalXchange; response 271 shown (`FormEligibilityResponseDisplay`) and user can import benefits into benefit list (replace) / or Canadian CDANet eligibility. Results stored in `etrans`/`etransmessagetext`; history in `FormBenefitElectHistory`. With `TrustedEtransFlags.RealTimeEligibility`, batch verification can auto-update (see section 12).

### 8.5 Key data entities

`insplan` (PK PlanNum): fields listed in 8.2; FK carrier (CarrierNum), employer, feesched x4 (FeeSched, CopayFeeSched, AllowedFeeSched, ManualFeeSchedNum), claimform, insfilingcode, insfilingcodesubtype, definition (BillingType), sop; `SecDateTEdit` auto; `NumberSubscribers` is not a column. Plans can exist with NO subscribers. Never hard-referenced by name: identity of a "same plan" = Employer + Carrier + GroupName + GroupNum + DivisionNo + IsMedical (`GetPlanNumsOfSamePlans`, `AreEqualValue`).
`inssub` (PK InsSubNum): PlanNum FK, Subscriber FK patient, DateEffective, DateTerm, ReleaseInfo, AssignBen, SubscriberID, BenefitNotes (text), SubscNote (text), Sec* audit; FK claim.InsSubNum, claimproc.InsSubNum, etrans.InsSubNum, payplan.InsSubNum. Delete rules: `ValidateNoKeys(strict)`: blocked by claims, non-estimate claimprocs, etrans, payplans.
`patplan` (PK PatPlanNum): PatNum, Ordinal (byte, 1-based), IsPending, Relationship (Relat), PatID, InsSubNum, OrthoAutoFeeBilledOverride, OrthoAutoNextClaimDate, SecDateTEntry, SecDateTEdit. Invariant: Ordinals for a patient are contiguous 1..n (`IsPatPlanListValid`, `DeleteNonContiguous` is the only exception).
`substitutionlink`: SubstitutionLinkNum, PlanNum, CodeNum, SubstitutionCode, SubstOnlyIf (enum SubstitutionCondition) - codes the plan wants to skip/limit for downgrade substitution (posterior composite -> amalgam).
`insfilingcode`: InsFilingCodeNum, Descript, EclaimCode (e.g., CI commercial, VA, WC), ItemOrder, GroupType (FK definition, reporting group), ExcludeOtherCoverageOnPriClaims (secondary plan using this code not listed on primary claim); `insfilingcodesubtype`: subtype per filing code (e.g., Medicaid type).
`ineditlog` (`InsEditLog`: LogType enum InsEditLogType 0 InsPlan,1 Carrier,2 Benefit,3 Employer; FKey; ParentKey; FieldName; OldValue; NewValue; UserNum; DateTStamp; Description) and `inseditpatlog` (PatPlan/Subscriber history: LogType InsEditPatLogType). Every field-level change of plans, carriers, benefits, employers, patplans, inssubs is logged.
`insverify`, `insverifyhist` (section 12).
`Appointment.InsPlan1/InsPlan2` store plan snapshots (updated by `Appointments.UpdateInsPlansForPat`).

### 8.6 Business rules (selected)
* **Plan types**: `""` category percentage (benefits supply coinsurance % by category; allowed = fee schedule fee, with optional AllowedFeeSched override), `"p"` PPO (allowed = PPO fee schedule fee; writeoff = UCR - allowed; "claim uses UCR" optional), `"f"` flat copay (allowed from schedule; `GetPercent` always 100), `"c"` capitation (CapEstimate claimprocs: copay from CopayFeeSched; `GetPercent` always 100; WriteOffEst = BaseEst - copay).
* **Allowed fee** (`InsPlans.GetAllowed`): for PPO/flat: fee for code (or substitution code if not `CodeSubstNone` and substitution fee not higher) from `FeeSched` using provider/clinic fee lookup; non-PPO: `AllowedFeeSched` if set and not hidden; else -1 (none; use proc fee) except posterior-composite substitution case which uses plan or provider fee schedule. `GetAllowedForProc`: if carrier allowed > UCR fee, use proc fee total; else allowed * quantity; Blue Book overrides when valid for the claimproc (section 13).
* **Copay** (`GetCopay`): -1 if no CopayFeeSched; else fee from copay schedule; blank -> pref `CoPay_FeeSchedule_BlankLikeZero` decides -1 vs regular fee.
* **Benefit year**: `BenefitLogic.ComputeRenewDate(dateAsOf, monthRenew)`: monthRenew==0 -> Jan 1 of dateAsOf's year; if monthRenew<=dateAsOf.Month -> 1st of monthRenew this year; else 1st of monthRenew previous year. Used for used/remaining math (`dateStop = renew+1yr`).
* **Insurance remaining** (`InsPlans.GetInsRem`): annualMax = max(individual max, family max) from `Benefits.GetAnnualMaxDisplay` (-1 => unlimited -> returns 999999); remaining = max(0, annualMax - insUsed - insPending). `GetInsUsedDisplay` sums claimproc hist `Amount` for Received/Adjustment/Supplemental in current benefit year for same plan, inssub and patient, skipping codes that have non-general limitations (e.g. ortho); `GetPendingDisplay` sums NotReceived estimates likewise. Deductible remaining (`GetDedRemainDisplay`): Ind/Fam deductible minus sums of `Deduct` over claimproc hist (family-level sums all patients in benefit year); result = max(0, min(ind remaining, fam remaining)) when family deductible >= 0.
* **COB rules** applied in estimate (`ComputeBaseEst`, secondary+): `Basic` max pay = allowed - paidOtherIns; `Standard` = min(own base est, procFee - paidOtherIns - writeOffOtherIns); `CarveOut` = own InsEstTotal - paidOtherIns; `SecondaryMedicaid` (ordinal 2) acts like Basic and writes off remaining patient portion (WriteOffEst = procFee - paidOther - writeOffOther - InsEstTotal, floor 0); at ordinal >2 treated as Standard. Carrier `CobInsPaidBehaviorOverride` affects how "ins paid" is sent on e-claims.
* **Writeoff estimate**: only PPO gets WriteOffEst automatically: normalWriteOff = procFee - min(allowed, procFee); remainingWriteOff = procFee - paidOtherIns - writeOffOtherIns; secondary writeoffs suppressed unless pref `InsPPOsecWriteoffs`; zeroed (per plan override or prefs) when annual max/frequency/age limits exhausted (`DoZeroOutWriteOffOnAnnualMaxLimitation`, `...OnOtherLimitation`); substitution without `HasPpoSubstWriteoffs` => -1 (blank). Category-% & flat plans return -1 (none).
* **Exclusions**: `ExclusionFeeRule` (PracticeDefault uses pref; UseUcrFee => writeoff 0/blank & allowed = UCR); pref `InsPlanExclusionsMarkDoNotBillIns` auto sets claimproc.NoBillIns.
* **Auto-create sub/plan**: eligibility responses may create carriers (`GetByNameAndPhone`). HasIns flag is set/cleared via `SetHasIns`.
* **Insurance and discount plan are mutually exclusive** per patient (UI blocks both directions; merge blocked if one patient has insurance and the other discount plan).
* **IsPending** patplan: coverage not yet confirmed; estimates still computed but flagged.
* **Fixed-benefit PPO** (CopayFeeSched of type FixedBenefit with PlanType "p"): Percentage=100, copay = PPO fee (or UCR if `InsPpoAlwaysUseUcrFee`) - fixed benefit amount; blank fixed benefit => copay -1 unless `FixedBenefitBlankLikeZero`.

### 8.7 Integrations
Clearinghouses (X12 837D claims, 270/271 eligibility, 835 ERA, 834 enrollment import), DentalXchange eligibility, CDANet (Canada), Trojan Express Collection plan import, IAP/eligibility web lookups, Dentaide cards, HL7 DFT/ADT (insurance in PV1/IN1), PerioChart none. Also feeds Claims/ClaimProcs, Treatment Plan (TP module shows ins estimates and remaining), Appointment (plan snapshots), Statements (InsEst), Ortho auto-claims.

### 8.8 Priority
**MVP** (plan/sub/patplan, ordinals, relationship, subscriber IDs, claim form/filing code essentials, plan type, fee schedules, COB basic). **Phase 2**: ortho auto-claims, substitution links, merge plans, bulk tools, Trojan/IAP, per-visit copays, CarveOut/SecondaryMedicaid. **Later**: Canada-specific fields, Dentaide, 834 import.

---

## 9. Benefits, coverage categories (CovCat/CovSpan) & benefit lookup

### 9.1 Purpose
Machine-readable coverage definitions used by the estimator, TP, claims and the "insurance remaining" displays.

### 9.2 Features
* One generic `benefit` row type representing any plan rule (percent, deductible, copay, exclusion, limitation, waiting period) modelled on X12 EB segments.
* Category system: user-editable **CovCats** (insurance categories shown in the benefit grid) each linked to an X12 **EbenefitCategory**, each with **CovSpans** (inclusive procedure-code ranges; string compare, need not be valid codes). Defaults for USA/Canada can be reset (`SetOrdersToDefault`, `SetSpansToDefault`).
* Frequency limitations by code, code group (`codegroup`), or fixed groups (bitewing, pano, exam, prophy, fluoride, sealant, SRP, full debridement, perio maint) with simplified UI (`FormBenefitFrequencies`/`FormBenefitFrequencyEdit` via `FrequencyOptions`: 0 Every # Years, 1 # Per Benefit Year, 2 Every # Months, 3 # in Last 12 Months), age limits (`CreateAgeLimitationBenefit`), ortho age/max/percent benefits, per-patient overrides (PatPlanNum).
* Display matrix `GetDisplayMatrix` (plan-level vs patient override benefits), sorting `Benefit.CompareTo` (Family level first, then BenefitType, CovCat order, code group order, code, time period, qualifier; PatPlan overrides sort above plan-level).
* Benefit notes per plan (`InsPlan.PlanNote`) and per subscriber (`InsSub.BenefitNotes`).

### 9.3 Actors
Insurance coordinator; the estimator (system).

### 9.4 Flows

**A. Enter benefits for a plan**: FormInsPlan benefits grid -> add/edit `FormBenefitEdit` or frequency editor; on save `Benefits.UpdateList(old,new)` inserts/updates/deletes differences and writes InsEditLogs (Benefit).

**B. Benefit lookup for a procedure (estimate path, `ClaimProcs.ComputeBaseEst`)** for claimproc of procedure P (code C) on plan X, patplan N:
1. Filter benefits: those with PlanNum==X (PatPlanNum==0) OR PatPlanNum==N (PlanNum==0).
2. **Exclusion** check `Benefits.IsExcluded(C)`: any `Exclusions` benefit that matches by CodeNum, CodeGroup (procedure in group), or CovCat span containing C (CovCat-less exclusions ignored). If excluded: BaseEst=InsEstTotal=0, note "Exclusion", optionally NoBillIns.
3. **Fee/allowed/copay** per plan type (8.6): `allowed`, `BaseEst=InsEstTotal=allowed (or procFee)`, subtract copay (CopayOverride > CopayAmt).
4. **Deductible** `Benefits.GetDeductibleByCode`: considers only `Deductible` benefits with TimePeriod CalendarYear/ServiceYear/Lifetime; picks best individual and family match by precedence: no-category (general) < category span match (higher CovCat order wins on overlap) < code group < specific code; subtracts deductible already applied in claimproc history this benefit year (`ClaimProcHist` Deduct, plus current loop), individual and family independently; if procedure percent==0 deductible is 0; DedEst capped to InsEstTotal; override (`DedEstOverride`) wins; `InsEstTotal -= ded`.
5. **Percentage** `Benefits.GetPercent`: precedence: patplan-override and plan-level each resolved as {no-category general} -> {CovCat whose span contains code; among several matching, **larger CovOrder wins**} -> {code group} -> {specific code}; patient override beats plan benefit; none found => 0; flat/capitation => 100. `PercentOverride` beats computed. `BaseEst *= pct/100`, `InsEstTotal *= pct/100`. `CovCat.DefaultPercent` seeds new plans only.
6. **Paid-other-ins/COB** (secondary+) per CobRule (8.6).
7. **Annual max & limitations** `Benefits.GetLimitationByCode`: finds the best-matching *Limitations* benefit by precedence (general (code must lie in General span) -> category -> code group -> code) separately for individual and family coverage; reduces `InsEstTotal` by amount already used (Received/Supplemental/NotReceived estimates + adjustments in claimproc history for the benefit year; family max sums across family), enforces frequency (counts/months/years/last-12-months by code or code group, per tooth/area using `TreatArea`), age limits (`BenefitQuantity.AgeLimit` vs patient age); returns `LimitationTypeMet` (None, PeriodMax, FamilyPeriodMax, Aging, Frequency) and a note appended to `EstimateNote`; triggers writeoff zeroing per prefs. `InsEstTotalOverride` bypasses (note still generated).
8. Round to cents; `InsPayEst = InsEstTotalOverride != -1 ? override : InsEstTotal`.

**C. Display of annual max / deductible for UI** `GetAnnualMaxDisplay(isFam)` picks Limitations benefits with no qualifier, CalendarYear/ServiceYear, no code/codegroup, category None/General; returns min amount preferring category-less; `GetDeductGeneralDisplay` returns max deductible of same shape; -1 means none.

### 9.5 Entities

`benefit` (PK BenefitNum): PlanNum FK insplan **XOR** PatPlanNum FK patplan (override); CovCatNum FK covcat (0 = none/general); BenefitType enum InsBenefitType (0 ActiveCoverage, 1 CoInsurance, 2 Deductible, 3 CoPayment, 4 Exclusions, 5 Limitations, 6 WaitingPeriod); Percent (int, -1 empty; 0-100 = insurance pays; electronic benefits arrive inverted - patient pays - and are converted unless `Carrier.IsCoinsuranceInverted`); MonetaryAmt (double, -1 empty); TimePeriod enum BenefitTimePeriod (0 None, 1 ServiceYear [renew != Jan], 2 CalendarYear, 3 Lifetime, 4 Years, 5 NumberInLast12Months); QuantityQualifier enum BenefitQuantity (0 None, 1 NumberOfServices, 2 AgeLimit, 3 Visits, 4 Years, 5 Months); Quantity byte; CodeNum FK procedurecode (if used, CovCat should be 0); CodeGroupNum FK codegroup; CoverageLevel enum BenefitCoverageLevel (0 None [percent/copay], 1 Individual [default for ded/max], 2 Family); TreatArea enum TreatmentArea (frequency scope: mouth/tooth/quad/arch/surf; 0 default); SecDateTEntry; SecDateTEdit. Typical encodings (from code docs): Annual max indiv $1000 = (cat 0, Limitations, $1000, CalendarYear, Individual); Restorative 80% = (Restorative cat, CoInsurance, 80); $50 ded = (Deductible, $50, CalendarYear, Individual); deductible waived on preventive = (Preventive cat, Deductible, $0); pano 1 per 5 years = (code D0330, Limitations, Years, qty 5); 2 exams/yr = (Limitations, NumberOfServices, 2, CalendarYear); fluoride to age 18 = (code, Limitations, AgeLimit, 18).

`covcat` (PK CovCatNum): Description; DefaultPercent (-1 skip); CovOrder (display order incl. hidden; used as precedence when spans overlap - higher wins); IsHidden; EbenefitCat enum EbenefitCategory (0 None, 1 General[X12 30/35 = D0000-D7999 & D9000-D9999], 2 Diagnostic[23], 3 Periodontics[24], 4 Restorative[25], 5 Endodontics[26], 6 MaxillofacialProsth[27], 7 Crowns[36], 8 Accident[37], 9 Orthodontics[38], 10 Prosthodontics[39], 11 OralSurgery[40], 12 RoutinePreventive[41], 13 DiagnosticXRay[4], 14 Adjunctive[28]). Default order (US): General, Diagnostic, DiagnosticXRay, RoutinePreventive, Restorative, Endodontics, Periodontics, OralSurgery, Crowns, Prosthodontics, MaxillofacialProsth, Accident, Orthodontics, Adjunctive, then custom, then hidden. Must keep one CovCat per EbenefitCategory used; deleting blocked if benefits reference it (`CovCats.Delete`).
`covspan` (PK CovSpanNum): CovCatNum FK, FromCode, ToCode (string compare `String.Compare` inclusive). Defaults (US): General D0000-D7999 + D9000-D9999; Diagnostic D0000-D0999; DiagnosticXRay D0200-D0399; RoutinePreventive D1000-D1999; Restorative D2000-D2699 + D2800-D2999; Crowns D2700-D2799; Endodontics D3000-D3999; Periodontics D4000-D4999; Prosthodontics D5000-D5899 + D6200-D6899(fixed); MaxillofacialProsth D5900-D5999; OralSurgery D7000-D7999; Orthodontics D8000-D8999; Adjunctive D9000-D9999.
`codegroup` (other agent): CodeGroupNum, ItemOrder, ProcCodes (comma list), fixed-group enum for frequency.
`claimprochist` (in-memory class `ClaimProcHist`): not a table; projection of claimprocs (PlanNum, InsSubNum, PatNum, ClaimNum, ProcDate, Status, Amount, Deduct, StrProcCode, Qty) used for year-to-date math. Statuses of hist: NotReceived(0), Received(1), Adjustment(3 in comments), Supplemental(4).

### 9.6 Rules / gotchas
* Benefit equality (`Equals/GetHashCode/CompareTo`) treats ServiceYear == CalendarYear.
* `IsSimilar` ignores PlanNum, used by diff sync.
* Benefit grids for secondary insurance "paid by other" is **not** a benefit; it is claimproc data.
* Unsupported benefit types noted in class comment: posterior composites, COB duplication, amounts used, in/out of network, authorization required, missing tooth, date-related waiting periods (WaitingPeriod exists as type but not enforced).
* Hidden CovCats are retained for old benefits.

### 9.7 Integrations
X12 271 import (EB01..EB13 mapped to fields; `EB271` class), 270 request, CDANet, Trojan/IAP imports, TP module, Claim edit, Statements, `FormInsRemain`.

### 9.8 Priority
**MVP** for percent + deductible + annual max + exclusions + categories/spans. **Phase 2**: frequency limits, age limits, per-patient overrides, code groups, family-level max/deductible, 271 import. **Later**: waiting periods, treat-area frequencies.

---

## 10. Patient merge, clone & link

### 10.1 Purpose
Fix duplicate patient charts (merge) and maintain "clone" patients used for production splitting (e.g., ortho/hygiene clones).

### 10.2 Features
* **Merge two patients** (`FormPatientMerge` -> `Patients.MergeTwoPatients(patTo, patFrom)`), perm `PatientMerge`. Pre-checks: cannot merge into itself; cannot merge when one has insurance and the other a discount plan; user confirmation; **PatField conflict resolution** prompt (per field that differs: overwrite with "from" value / keep "into" / cancel all) before anything changes; retries up to 5 times on exceptions.
* **Clone**: create sibling patient (`CreateClone`: names UPPERCASE, own PriProv/Clinic, Insert, `patientlink` type Clone From=original To=clone, family or superfamily placement controlled by pref `CloneCreateSuperFamily`), **Sync** (`SynchClonesWithPatient`: copies demographics, insurance, patplans, etc. to clones; PriProv intentionally not synced), **Break** clone link. Flag `patient.PatNumCloneFrom`. Clone patients are excluded from ins verify list when pref `InsVerifyExcludePatientClones`.

### 10.3 Actors
Office manager / administrator.

### 10.4 Flow - merge (`MergeTwoPatientPointOfNoReturn`)
1. Resolve PatField conflicts; delete/update patfields.
2. Merge internal `custreference` (latest DateMostRecent, concatenate notes " | ", OR of IsBadRef); move `ehrpatient` if target has none; move `document` rows when images are stored in DB (disk files moved client side).
3. Delete `guardian` rows touching patFrom (both columns).
4. `PatientNotes.Merge`: append text of FamFinancial, Medical, Service, MedicalComp, Treatment (newline separated); ICE name/phone/ortho overrides only if target blank.
5. Family: all patients whose Guarantor was patFrom get `Guarantor = (patFrom==patTo.Guarantor ? patTo : patTo.Guarantor)` (rehash); `famaging`, `tsitranslog` PatNum -> new guarantor.
6. Bulk `UPDATE <table> SET PatNum=patTo WHERE PatNum=patFrom` over `StringArrayPatNumForeignKeys` (~130 columns incl. adjustment, appointment, claim, claimproc, commlog, creditcard, disease, document-related, emailmessage, etrans, inssub.Subscriber, installmentplan, labcase, medicationpat, orthocase, patplan, payment, payplan(+charge, Guarantor too), paysplit, perioexam, popup, procedurelog, refattach, repeatcharge, rxpat, screenpat, sheet, statement, treatplan, vaccinepat, vitalsign, etc.). **Excluded on purpose**: patientnote, patientrace, recall (re-synced), securitylog (history preserved), patientlink, patfield (handled), discountplansub (special), oidexternal & task keys (special), patient.PatNumCloneFrom.
7. Rehash paysplits (hash includes PatNum).
8. Insurance/discount: if patTo now has patplans set `HasIns="I"` and delete its discount plan sub; else if patTo has no discount plan, move patFrom's sub; delete patFrom's remaining discount subs. Normalize patplan ordinals.
9. Task/taskhist `KeyNum` (ObjectType=Patient), `oidexternal` (DoseSpot rules) repointed.
10. **patFrom -> `PatStatus=Archived`** (unless Deceased), SuperFamily cleared; referral row of patFrom (if it was a referral) repointed to patTo and refreshed from patTo's data.
11. `Recalls.Synch(patTo)`; delete Clone links for patFrom, then insert `PatientLink` (Merge, From=patFrom, To=patTo); re-point remaining clone links to patTo.
12. Security log `PatientMerge`.

### 10.5 Entities
`patientlink`: PatientLinkNum, PatNumFrom, PatNumTo (or PaySimple id), LinkType enum PatientLinkType (0 Undefined, 1 Merge, 2 Clone, 3 PaySimple), DateTimeLink. History is never rewritten on merge so audit entries still resolve.

### 10.6 Rules
* A merged (Archived) patient cannot be re-activated (validation in `ValidatePatientEdit`), and guarantor that is "merged-from" can move families.
* Merge is not reversible; keep patFrom archived so missed tables can be re-merged after bugfix.
* `PatientLinks.GetPatNumsLinkedFromRecursive/ToRecursive` give merge chains; patient search can "Show merged".

### 10.7 Integrations
Portal, HL7, CEMT replication.

### 10.8 Priority
Merge **Phase 2** (needs the full FK list of the rebuilt schema); Clone **Later**.

---

## 11. Discount plans

### 11.1 Purpose
Membership/discount programs for uninsured patients: when a procedure is completed, an adjustment equal to (UCR fee - discount fee-schedule fee) is created, subject to annual max and category frequency limits.

### 11.2 Features
* `discountplan`: Description, FeeSchedNum (FK feesched of discount fees), DefNum (adjustment type Definition used so discounts can be queried), IsHidden, PlanNote, frequency limits per category (ExamFreqLimit, XrayFreqLimit, ProphyFreqLimit, FluorideFreqLimit, PerioFreqLimit, LimitedExamFreqLimit, PAFreqLimit; -1 = no limit), AnnualMax (-1 none).
* `discountplansub`: DiscountSubNum, DiscountPlanNum, PatNum (subscriber), DateEffective, DateTerm (year<1880 = open ended), SubNote; `IsValidForDate`. One sub per patient (`GetSubForPat`).
* Setup list/edit/merge (`FormDiscountPlans/Edit/Merge`), bulk patient list (`FormPatientListDiscount`), remove from patient via context menu; perms `DiscountPlanAdd/Edit/AddDrop/Merge`.

### 11.3 Actors
Front desk/office manager.

### 11.4 Flow
1. Family module -> Discount Plan -> pick plan -> edit sub dates -> save; blocked if patient has insurance. `TreatPlans.UpdateTreatmentPlanType` converts TPs.
2. On `Procedures.Insert` of a completed proc (or status change to C): `procedure.DiscountPlanAmt` computed by `GetDiscountAmountForDiscountPlanAndValidate` and `Adjustments.CreateAdjustmentForDiscountPlan`.
3. Calculation: only if procDate within [effective, term] (annual segments computed from effective date); returns 0 if frequency limit exceeded (counts completed + passed history by category code lists) or if annual max exceeded (running total of existing discount adjustments of plan's DefNum in the segment); amount = max(0, UCR fee - discount schedule fee) clipped to remaining annual max.

### 11.5 Entities - above. `patient.DiscountPlanNum` mirrors.
### 11.6 Rules - as above; mutually exclusive with insurance; merge of patients handles discount subs specially.
### 11.7 Integrations
Treatment plan module (discount shown), adjustments, statements.
### 11.8 Priority
**Phase 2**.

---

## 12. Insurance verification

### 12.1 Purpose
Worklist that tracks when plan benefits and patient eligibility were last verified, targeted at upcoming appointments.

### 12.2 Features
* Two verification types: **InsuranceBenefit** (per plan; FKey=PlanNum) and **PatientEnrollment** (per patient coverage; FKey=PatPlanNum). Exactly one current `insverify` row per FKey+type; changes archived to `insverifyhist`. Row created automatically with no date when plan/patplan is created; deleted when plan/patplan deleted.
* Worklist (`FormInsVerificationList`): filters by appointment date range, clinic(s), region, status (Definition category InsVerifyStatus), assigned user, carrier, last-verified cutoff dates, Medicaid vs standard lists (pref `InsVerifyMedicaidFilingCodes`), exclude patients with no insurance, exclude clones; user assignment to split work; status/notes per row; "hours available for verification" calc (`SetTimeAvailableForVerify`) from appointment date, when it was scheduled (HistAppointment), last verified, scheduled re-verify days, and benefit-year renewal.
* Setup (`FormInsVerificationSetup`) with prefs: `InsVerifyAppointmentScheduledDays`, `InsVerifyBenefitEligibilityDays`, patient enrollment days, `InsVerifyDaysFromPastDueAppt`, `InsVerifyFutureDateBenefitYear`, `InsVerifyFutureDatePatEnrollmentYear`, `InsVerifyExcludePatVerify`, `InsVerifyExcludePatientClones`, Medicaid variants of each.
* **Batch real-time verify** (`TryBatchPatInsVerify`): for carriers with `TrustedEtransFlags.RealTimeEligibility`, auto-send 270/parse 271 and set status; validates group number (`ValidateGroupNumber`), plan dates (`ValidatePlanDates`), annual max & general deductible vs stored benefits (`ValidateAnnualMaxAndGeneralDeductible`); may auto-create an insurance **adjustment** to reflect used maximum/deductible (`CreateInsuranceAdjustmentIfNeeded`).
* `InsPlan.HideFromVerifyList`, perms `InsuranceVerification`, `InsPlanVerifyList`.

### 12.3 Actors
Insurance coordinator, front desk.

### 12.4 Flow
1. List loads rows for appointments in date range lacking a recent verification.
2. User calls/portal/eligibility checks; sets status, note, date -> `InsVerifies.Update` + `InsVerifyHist`.
3. Plan window shows both "last verified" dates; editing writes a history row.

### 12.5 Entities
`insverify` (InsVerifyNum, DateLastVerified, UserNum, VerifyType enum VerifyTypes 0 None/1 InsuranceBenefit/2 PatientEnrollment, FKey, DefNum FK definition (status), DateLastAssigned, Note, DateTimeEntry, HoursAvailableForVerification, SecDateTEdit) + non-DB helpers (PatNum, PlanNum, PatPlanNum, AptNum, ClinicNum, AppointmentDateTime...). `insverifyhist` mirrors columns.

### 12.6 Rules
Never more than one row per plan; plan deletion/patplan deletion cleans rows and unassigns user if the assigned user matches. Cleanup query removes rows no longer needed (`CleanupInsVerifyRows`).

### 12.7 Integrations
X12 270/271 (clearinghouse), appointment module (scheduled appointments), eServices.

### 12.8 Priority
**Phase 2** (valuable operationally but not blocking billing).

---

## 13. Insurance Blue Book (out-of-network allowed-fee estimator)

### 13.1 Purpose
Estimate allowed fees for category-percentage (out-of-network) plans from history of what carriers actually allowed on received claims, instead of UCR.

### 13.2 Features
* Active when pref `AllowedFeeSchedsAutomate == BlueBook` (enum 0 None, 1 LegacyBlueBook, 2 BlueBook), plan `PlanType==""` and `IsBlueBookEnabled`, claimproc belongs to primary dental plan.
* Ordered, user-configurable **rules** (`insbluebookrule`: ItemOrder 0=highest priority, RuleType, LimitValue, LimitType). RuleTypes: 0 InsurancePlan (needs pref `InsBlueBookUsePlanNumOverride`), 1 GroupNumber, 2 InsuranceCarrier, 3 InsuranceCarrierGroup (needs carrier.CarrierGroupName), 4 ManualBlueBookSchedule (plan.ManualFeeSchedNum), 5 UcrFee (percent `InsBlueBookUcrFeePercent` of provider's UCR). LimitType 0 None,1 Years,2 Months,3 Weeks,4 Days (history window for rules 0-3).
* Method for aggregating matching history: pref `InsBlueBookAllowedFeeMethod` (0 Median, 1 Average, 2 MostRecent).
* Log of each estimate decision (`insbluebooklog`: ClaimProcNum, AllowedFee, DateTEntry, Description text) - saved when the estimate is persisted.
* History collection `insbluebook`: on received primary/secondary claims, one row per procedure: ProcCodeNum, CarrierNum, PlanNum, GroupNum, InsPayAmt (sum of received+supplemental claimprocs), AllowedOverride (received claimproc's AllowedOverride), DateTEntry, ProcNum, ProcDate, ClaimType ("P"/"S"), ClaimNum. Synched by `InsBlueBooks.SynchForClaimNums`; deleted when claims removed or plan no longer eligible; repointed on plan merge/carrier combine.

### 13.3 Actors
Billing/insurance coordinators (setup rules); system.

### 13.4 Flow (`BlueBookEstimateData.GetAllowed`)
Iterate rules in order; for date-limited rules filter history by ProcDate >= now - limit and ProcCodeNum (substitution code if allowed), then by plan/group/carrier/carrier-group; compute median/average/most-recent of AllowedOverride; if none continue; manual schedule or UCR % rules produce fee from fee schedules. First rule yielding value wins; if none, -1. Result rounded to cents; if allowed*qty > proc fee, proc fee is used. A text log is created for each use.

### 13.5 Entities - above.
### 13.6 Rules - see above; changing plan type away from category-% or unchecking Use Blue Book deletes history rows for plan after a confirmation.
### 13.7 Integrations
Fee schedule module (`FeeScheds` manual blue book type, ManualBlueBook = type 4), anonymous fee sharing pref, claims.
### 13.8 Priority
**Later**.

---

## 14. Cross-cutting: security, permissions, audit

Permissions (`EnumPermType`) relevant to this domain: FamilyModule, PatientCreate, PatientEdit, PatientBillingEdit, PatPriProvEdit, PatientApptRestrict, PatientMerge, ArchivedPatientEdit/Select, PatientSSNView, PatientDOBView, PatientFieldEdit, PopupEdit, SuperFamilyDisband, PatPlanCreate, InsPlanCreate/Edit/CreateSub/EditSub/AddPat/DropPat/PickListExisting/ChangeSubsc/ChangeAssign/ChangeCarrierName/Merge/OrthoEdit/VerifyList, InsuranceVerification, InsWriteOffEdit, CarrierCreate/Edit, InsCarrierCombine, EmployerCreate, ReferralAdd/Edit/Merge, DiscountPlanAdd/Edit/AddDrop/Merge, PatProblem/Medication/Allergy/FamilyHealth edit, PatientPortal.
Audit: `SecurityLog` with FKey (PatNum/PlanNum) and hash tamper detection (patient, paysplit, claim...), `InsEditLog`, `InsEditPatLog`, `FamAgingTruncate`.
Concurrency: Signalod cache invalidation (`InvalidType.Carriers`, `InsPlan`, `Employers`, `Referral`, `ZipCodes`, `PatFields`, etc.); plan/benefit saves re-read DB to detect "plan removed/merged by another user".

---

## 15. Rebuild priority summary

| Area | Priority | Reason |
|---|---|---|
| Patient demographics, status, search, notes, security log | MVP | Foundation for all modules |
| Family (guarantor key), add/move/guarantor/soft-delete, family balances | MVP | Billing and statements depend on it |
| Employer | MVP | Required to identify group plans |
| Carrier | MVP | Needed for claims routing |
| InsPlan/InsSub/PatPlan, ordinals, relationship, default benefits, drop/delete rules | MVP | Insurance billing core |
| Benefits + CovCat/CovSpan + estimate math (percent, deductible, annual max, exclusions, COB basic) | MVP | Treatment-plan estimates |
| Popups (simple) | MVP | Safety alerts |
| Guardians, PatRestriction, PatField, Referrals | Phase 2 | Common but not blocking |
| Frequency/age limits, per-patient benefit overrides, ortho auto-claims, substitution codes, plan merge, bulk tools | Phase 2 | Accuracy / efficiency |
| Superfamily, discount plans, insurance verification | Phase 2 | Operational features |
| Patient merge | Phase 2 | Needs final FK inventory |
| Zip/County/Language/PayorType | Phase 2 / Later | Convenience / public health |
| Clones, Blue Book, Canadian (CDANet), EHR/HL7/834, family balancer, Trojan/IAP | Later | Niche or integration-heavy |

---

## 16. Open questions / gotchas for rebuild

1. **No `family` table** - never introduce one blindly. All family operations are `Guarantor` pointer updates; balances live only on the guarantor row (non-guarantors are zeroed). Decide whether to keep denormalized balances or compute on the fly; the aging algorithm (credits applied oldest-first, future-dated items in BalTotal but not buckets, InsEst = est. payments + est. writeoffs of unreceived claimprocs, PayPlanDue per payplan version) must match exactly for statements to agree. The payplan section depends on `PayPlansVersion` (1-4) with different charge logic; owned by the accounting agent but affects `PayPlanDue`.
2. **Patient delete vs merge vs archive**: three different "soft" states (Deleted=temp/abandoned or user-deleted with no data; Archived=merged-from; Deceased). A new-family-member temp row is inserted as Deleted before the dialog; rebuild should use a draft/transaction instead, but must preserve the observable behavior (cancel leaves no visible patient).
3. **Guarantor == self convention**: `Guarantor=PatNum` must be set right after insert (two-step in `CreateNewPatient`). A patient with Guarantor=0 is corrupt.
4. **Superfamily** is keyed by a PatNum (head guarantor); SF-level popups and PatFields are replicated/moved as members change (copy semantics, not links). `HasSuperBilling` set whenever assigned.
5. **Insurance relationship numbering**: `PatPlan.Ordinal` is a single sequence across dental AND medical plans; "primary dental" is computed by skipping medical (`PriSecMed`). `InsPlan.IsMedical` plus pref decide which claim form. Keep contiguity invariant; do not allow gaps (except transient `DeleteNonContiguous`).
6. **Plan sharing semantics**: editing a shared plan prompts "change all" vs "create new plan if needed" - creating a new plan copies benefits and substitution links; subscribers are the unit that points to a plan. Hidden dependencies: `claim.PlanNum` must be re-synced from `inssub.PlanNum` (`SynchPlanNumsForNewPlan`), and claimprocs are keyed by both PlanNum and InsSubNum. Appointment stores `InsPlan1/2` snapshots.
7. **Benefit per-patient overrides** (PatPlanNum) take precedence over plan benefits but are rare; ensure lookups merge both lists and "plan XOR patplan" rule is enforced. CovCat precedence relies on `CovOrder` (higher wins) **and** string-range spans; changing CovCat order changes estimates.
8. **Percent semantics**: stored as insurance-pays %, but X12 271 delivers patient-pays; flip unless `Carrier.IsCoinsuranceInverted`. Percentage -1 means "unset", while GetPercent returns 0 when nothing matches (procedure not covered).
9. **Procedure-code string comparison** is lexical (`String.Compare`) - spans like D2000-D2699 work only because codes are fixed-width; custom/ non-ADA codes require care. Frequencies by "code group" use `CodeGroup.ProcCodes` substring `Contains` (case-insensitive) - a known loose match.
10. **Estimate engine lives in ClaimProcs** (shared with Treatment Plan agent). Ensure the rebuild exposes a single `ComputeEstimates(patient, procs, plans, benefits, claimprocHist, prefs)` API; many prefs alter output (`InsPPOsecWriteoffs`, `InsPpoAlwaysUseUcrFee`, `FixedBenefitBlankLikeZero`, `CoPay_FeeSchedule_BlankLikeZero`, `InsPlansZeroWriteOffsOnAnnualMax`, `InsPlansZeroWriteOffsOnFreqOrAging`, `InsPlanExclusionsMarkDoNotBillIns`, `AllowedFeeSchedsAutomate`, `InsBlueBook*`, `InsDefaultAssignBen`, `SuperFamNewPatAddIns`, `PatientSSNMasked`, `EasyHideInsurance`, `ShowFeatureSuperfamilies`, `ShowFeaturePatientClone`, `CloneCreateSuperFamily`, `LanguagesUsedByPatients`, `PracticeDefaultBillType`, `PracticeDefaultProv`, `PriProvDefaultToSelectProv`).
11. **Merge FK list** is hand-maintained (`StringArrayPatNumForeignKeys`, ~130 entries); comments call out why some tables are skipped. A rebuild with FK constraints should implement merge as a generic "repoint all PatNum FKs" with an explicit exception list (patientnote, patientrace, recall, securitylog, patientlink, patfield, discountplansub, task/oid external, ehrpatient, document). Merge is irreversible; PatFields prompt is interactive (needs UI flow or a conflict policy).
12. **Security hash**: `patient.SecurityHash` is a salted hash of PatNum only (not whole record). Paysplit/claim/appointment/payplan/claimproc hashes include PatNum and must be rehashed on merge.
13. **Search performance**: `GetPtDataTable` has special phone logic (REGEXP vs `phonenumber` table, exact-match option for enterprise), paging and exact-match ranking; rebuild should index digits-only phone and normalized address.
14. **Localization/Canada**: many fields only matter for CA (carrier CDANet flags, plan flags, patient eligibility code, `CovCats` default order) - gate behind a locale feature flag rather than dropping.
15. **Cached lists** (Carriers, Employers, CovCats, CovSpans, InsFilingCodes, PatFieldDefs, Referrals, ZipCodes) are loaded entirely at client startup and invalidated by signals; huge lists (carriers, zips) imply paging/search in a server-based rebuild.
16. **Combine/merge utilities** for carriers, employers, referrals, plans, discount plans all follow "repoint then delete" with InsEditLogs; keep them transactional.
17. **`Patient.HasIns`** is a cached "I"/"" flag; `PatField` date values are free-text strings (not queryable as dates) - decide whether to normalize.
18. **Odd enum naming**: `Relat` (subscriber relationship) differs from `GuardianRelationship` and `FamilyRelationship`; `PatientPosition` is marital/family position, not relationship; `PatientStatus.Deleted` must remain hidden from pickers except when current.
19. **HL7/EHR/CCD, 834, DoseSpot, PaySimple, TSI collections, Transworld** have patient-level hooks (oidexternal, patientlink PaySimple type, TSI lock on moving guarantor); stub extension points even if not rebuilt initially.
20. Unknown/unclear in code: exact `SubstitutionCondition` enum values and `TreatmentArea`/`EraAutomationMode` semantics were not expanded here; check `Procedures`/`FeeScheds`/`Etrans835` owners when rebuilding those pieces.
