# 03 - Clinical domain feature spec (Open Dental 24.3)

Scope: Chart module, procedures and procedure codes, procedure status lifecycle, tooth chart, treatment plan module, perio, medical (problems, allergies, medications, Rx/eRx, vitals, family health, immunizations), EHR/Meaningful Use (summary only), encounters, lab cases, ortho, dental school (summary only), Images module, Sheets and EForms, CDT and other code systems, Quick Paste, AutoNote, AutoCode, Automation, signatures, screenings.

Source of truth: `OpenDentBusiness/TableTypes/*.cs`, `OpenDentBusiness/Data Interface/*.cs`, `OpenDentBusiness/Logic/*.cs`, `OpenDentBusiness/Db Multi Table/ChartModules.cs` and `TreatmentPlanModules.cs`, `OpenDental/Main Modules/ControlChart.cs`, `ControlTreat.cs`, `ControlImages.cs`, `OpenDental/Forms/Form*.cs`. Anything marked "(not verified)" was inferred from a column comment or a name and not traced end to end.

Conventions used below: "Db table" is the MySQL table name; C# class name is given when it differs. Enum values are shown as `Name=int`. "Pref" means a row in the `preference` table (`PrefName.*`). All FKs are `bigint` unless stated. Most tables carry `DateTStamp` (auto-updated) for sync; omitted unless relevant.

---

## 0. Domain summary

The clinical domain is the system of record for what is wrong with the patient, what is planned, what was done, and the documents that prove it. Its center of gravity is one table: `procedurelog` (class `Procedure`). Every procedure (planned, completed, existing, referred, condition, deleted) is a row; status is the only lifecycle field. Procedure rows are never physically deleted (`IsDeleteForbidden=true`); "delete" sets `ProcStatus=D`. A procedure is linked to: a patient, an optional scheduled appointment (`AptNum`) and optional planned appointment (`PlannedAptNum`), a procedure code (`CodeNum`), a provider, a clinic, claim procs (`claimproc`, which hold insurance estimates and claim linkage), adjustments, pay splits, payment plans, treatment plan attachments, ortho case links, and append-only notes (`procnote`).

Major building blocks:

1. Chart module: a single combined "progress notes" grid (procedures, appointments, commlogs, tasks, emails, lab cases, Rx, sheets/EForms, family commlogs) + interactive tooth chart + procedure entry controls (status radio, priority, diagnosis, prognosis, quick buttons, procedure buttons, typed code entry) + patient info grid + planned appointments + images preview + ortho chart sub-panel.
2. Procedure engine: fee lookup, estimate computation (`ComputeEstimates`), status transitions with side effects (adjustments, payment-plan charges, sales tax, discount plans, prepayment transfer, recall sync, tooth chart "missing" side effects, ortho auto-claim dates, encounters, automation, security log).
3. Treatment plans: one Active plan (live, via `treatplanattach`), any number of Inactive plans, and any number of Saved (snapshot, via `proctp`) plans; signing, PDF, discounts, presentation, preauth, planned appointment.
4. Tooth model: universal numbering in the DB (1-32 permanent, A-T primary, 51-82 / AS-TS supernumerary), display nomenclature conversion, surface tidy rules, `toothinitial` (missing/hidden/primary/movement/drawing/text).
5. Perio exams: one exam per date, up to six measures per row per tooth per measure type.
6. Medical: problems (`disease`/`diseasedef`), allergies, medications (`medication`/`medicationpat`), prescriptions (`rxpat`/`rxdef`, eRx via NewCrop or DoseSpot), vitals, family health, immunizations, plus the EHR/CQM scaffolding.
7. Images: documents in patient folders (local "AtoZ" folder, Dropbox, SFTP, or in the DB), mounts (radiograph layouts), draw annotations, TWAIN acquisition, Pearl AI, XVWeb.
8. Sheets (fixed-layout forms, 28 sheet types, PDF/print, signatures) and EForms (dynamic layout web/tablet forms with import rules).
9. Productivity helpers: AutoCode, AutoNote (+AutoNoteControl prompts), Quick Paste, Procedure Buttons, Automation (triggered actions), ProcCodeNote default notes.

Cross-domain dependencies (documented elsewhere, referenced here): fee schedules and `GetAmount0`; insurance benefit engine behind `ComputeEstimates`; claim creation; appointments and scheduling; account module/payments/adjustments; security permissions; commlog; tasks; patient/family; HL7; eServices (eClipboard, patient portal, WebSched).

---

## 1. Procedure (procedurelog), status lifecycle, and Chart module

### 1.1 Purpose
Record and drive everything the practice plans, performs, or imports as history for a patient, and feed billing (claims, statements, estimates) from the same rows.

### 1.2 Features / capabilities
- Add procedures by: procedure buttons (multi-code, autocode aware), quick buttons (single code with preset surface), typed code entry (`textProcCode` + Enter), "Add Proc" picker (`FormProcCodes`), tooth chart selection, appointment edit window (not covered here).
- Entry status selector (radio in chart): TP, C (complete), EC (existing current provider), EO (existing other provider), R (referred out), Cn (condition). Entry date defaults to today and is editable (`textDate`).
- Per-add controls: Priority (DefCat TxPriorities), Diagnosis (DefCat Diagnosis, `Procedure.Dx`), Prognosis (DefCat Prognosis), selected treatment plan(s) to attach to when status is TP.
- Multi-tooth entry: selecting N teeth then clicking a Tooth/Surf-area button creates N procedures (isAdditional = n>0 used by autocodes "first"/"each additional"). Quad area code with no teeth selected loops UR, UL, LL, LR on repeated adds; with teeth selected it adds a proc per distinct quadrant (`AddQuadProcs`); arch and tooth-range variants exist when `AreaAlsoToothRange` is set on the code.
- Surface entry buttons (M, O/I, D, B/F, L, V) build the `Surf` string via `Tooth.SurfTidyFromDisplayToDb`.
- Progress notes grid: filters (completed, existing, referred, condition, TP, appointments, commlog, family/superfamily commlog, tasks, email, lab cases, Rx, sheets/EForms, notes, audit mode, selected-teeth-only, date range, text search), saved Chart Views (`chartview`), custom layouts, print progress notes, print day, route slip.
- Context actions on selected rows: Edit, Set Complete, Set EC, Set EO, Delete, Group note (`~GRP~`), multi-visit group / view group (In Process), attach/detach Canadian lab fee, print, AI chat (feature-flagged; not verified).
- Right panel tabs: Treatment plans mini-grid (TP charting "Tx Chart" mode), Planned appointments (reorder, pin/unpin, mark done), images/dx proc images, Ortho chart, patient info (medical, allergies, problems, meds, premed flag, notes).
- Tooth chart controls: select teeth, set missing/not missing, hide/unhide, edentulous, all-perm/all-primary/mixed dentition, primary toggle, movements (shift M/O/B, rotate, tip M/B), drawing (pen, color changer, eraser, text), big chart, save chart as image into Images, graphical chart date slider (`trackToothProcDates`).
- Procedure edit window (`FormProcEdit`): status, date, time start/end, provider, clinic, site, tooth, surfaces/quad/sextant/arch/tooth range, fee, discount, unit qty and type, base units, diagnoses ICD (4 codes + version), medical code, place of service, prosthesis initial/replacement + original date (+ estimated flag), claim note, billing note, billing types 1/2, revenue code, drug unit/qty/NDC, SNOMED body site, urgency, procedure notes with autonote prompts and Quick Paste, signature (OD or Topaz), lock/invalidate, CPOE flag, Canadian type codes and lab fees, ordering provider/referral override, per-claimproc estimate view (insurance override, allowed override, deductible etc.), freq limitation warnings.

### 1.3 Actors
Dentist, hygienist, assistant, front desk (enters TP and existing procedures), billing staff (edits fees/claims), admin (locks procedures, defines codes/buttons). Provider-only behaviors: CPOE flag; provider-restricted signing for some sheet fields.

### 1.4 Key flows

**A. Chart a treatment-planned procedure (from the Chart module)**
1. User selects patient, picks entry status TP, optionally selects teeth, priority, diagnosis, prognosis, and one or more treatment plans in `gridTreatPlans`.
2. User clicks a procedure button, quick button, or types a code. `ProcButtonClicked` resolves each `procbuttonitem`: either `CodeNum` or an `AutoCodeNum` (autocode resolved per tooth by `AutoCodeItems.GetCodeNum` with conditions evaluated against tooth, surface, additional flag, will-be-missing, age).
3. Fees are bulk loaded (`Fees.GetListFromObjects`) for all candidate codes.
4. For each (code x tooth): the proc is pre-inserted. If the tooth/surf selection is invalid for the code's `TreatArea` and status is TP or C, status is inserted as **D (deleted)** so another workstation cannot schedule a half-edited proc (bug fix B44786 noted in code); then `FormProcEdit` opens (`IsNew=true`). Cancel in the form hard-calls `Procedures.Delete` (soft delete + claimproc cleanup). Otherwise status is set to the user's choice.
5. `ChartModules.AddProcHelper` sets: `PatNum`, `ProcDate=DateTP` (except EO keeps entered date), `Priority`, `Dx`, `Prognosis`, provider (see 1.5.3), `ClinicNum` (patient clinic, or today's appointment clinic if clinics enabled), default note (`ProcCodeNotes.GetNote`, stripping `[[...]]` autonote tokens if `ProcPromptForAutoNote` is false), fee (0 for R/EO/EC, else `Procedures.GetProcFee`), `MedicalCode`, `BaseUnits`, `SiteNum`, `RevCode`, default diagnostic codes, `PlaceService`, `IsCpoe` if user is a CPOE user. For tooth-less treat areas (None, Mouth, Quad, Sextant, Arch, ToothRange) `ToothNum` is blanked before insert.
6. `Procedures.Insert` stamps `SecUserNumEntry`, computes `DiscountPlanAmt`, sets `DateComplete` (Today if C else MinValue), gets AvaTax estimate if TP, inserts the row, and (if C) creates discount-plan adjustment and sales tax adjustment; writes `procnote` row if a note exists.
7. If TP, `AttachProcToTPs` adds `treatplanattach` rows for each selected plan with the chosen priority; if no plan is selected it goes to the active plan (or "Unassigned" inactive plan when it is TPi) via `TreatPlans.AuditPlans`.
8. `ComputeEstimates` creates/updates `claimproc` estimate rows for each insurance in `patplan` (primary/secondary/etc.) with a loop list of prior TP procs for annual max and deductible running totals.
9. After a procedure of an extraction paint type is C/EC/EO: `ToothInitials.SetValue(...,Missing)`.
10. Complete only: `Encounters.InsertDefaultEncounter`, `Recalls.Synch`, `AfterProcsSetComplete` (sales tax if `SalesTaxDoAutomate`), security log `ProcComplCreate`, and Automation trigger.

**B. Complete a procedure (from Chart: right-click Set Complete, or by completing the appointment)**
1. Preconditions (`CanChangeProcsStatus`): audit mode off; if status C requires pref `AllowSettingProcsComplete`; row is a real procedure (not `~GRP~`); code not in a hidden proc category; proc exists, not locked, status actually changes, code exists; permission checks by `CheckPermissionsAndGlobalLockDate` (see 1.5.6); date not in future unless `FutureTransDatesAllowed`.
2. `MenuItemSetSelectedProcsStatus`: append default note from `ProcCodeNotes.GetNote(prov, code, C)` to existing note; set `DateEntryC=Now`; default ICD codes if empty; for codes D9986/D9987 (missed/cancelled) call `SetDateFirstVisit(...,2,...)`; if attached to appointment copy `ClinicNum`, `ProcDate`=appointment datetime, `PlaceService`; else `ProcDate=textDate`; `SiteNum`=patient site; EC/EO clears `DiagnosticCode`; `IsCpoe=true` if current user is CPOE (never reset to false).
3. Ortho: `OrthoCaseProcedureLinker` links the proc to the active OrthoCase (banding / debond / visit) if codes match; then `Procedures.FormProcEditUpdate` and `ComputeEstimates` with ortho case info (estimates then come from the ortho case, not insurance).
4. `Procedures.Update(new, old)` fires the side effects in 1.5.2.
5. `Recalls.Synch`, `AutomationL.Trigger(ProcedureComplete, codes)`, `AfterProcsSetComplete`, refresh.
6. Set complete via appointment complete uses `Procedures.SetCompleteInApptInList` (provider/clinic from appointment, procdate=appointment date, auto-complete, automation) - owned by the appointments domain.

**C. Auto-code selection**
1. Procedure button item references an `autocode`. For each selected tooth, `AutoCodeItems.GetCodeNum(autoCodeNum, toothNum, surf, isAdditional, patNum, age, willBeMissing)` iterates the autocode's `autocodeitem` rows in order; for each, all its `autocodecond` rows must be true (`AutoCodeConds.ConditionIsMet`). The first item with all conditions met wins. If none match it returns the first item's code.
2. Condition enum `AutoCondition`: Anterior=0, Posterior=1, Premolar=2, Molar=3, One_Surf=4, Two_Surf=5, Three_Surf=6, Four_Surf=7, Five_Surf=8, First=9, EachAdditional=10, Maxillary=11, Mandibular=12, Primary=13, Permanent=14, Pontic=15, Retainer=16, AgeOver18=17. Pontic/Retainer rely on "will be missing" (`Procedures.WillBeMissing`: tooth is missing or has a pending/complete extraction/bridge pontic logic).
3. Verification when closing the procedure: `AutoCodeItems.GetRecommendedCodeNum` re-runs `VerifyCode` with the final tooth/surface. Skipped for treat areas Mouth, None, Quad, Sextant, and when the proc is already attached to a claim. For Arch it tests tooth "1" (U) or "32" (L); for ToothRange it tests max/mand. If a better code exists and `autocode.LessIntrusive` is false, `FrmAutoCodeLessIntrusive` prompts (accept/keep); if `ProcEditRequireAutoCodes` is on the user cannot keep the original (they must accept or the proc dialog reopens).
4. Applying: `AutoCodes.ApplyAutoCodeToProcedure` swaps `CodeNum`, re-fetches fee, recomputes estimates.
5. Defaults are seeded by `AutoCodes.SetToDefault()` / `SetToDefaultCanada()` (amalgam, composite, crown, etc.).

**D. Sign a procedure note**
1. In `FormProcEdit` the note text box holds the current note; user (with permission `ProcedureNoteUser` for own notes, `ProcedureNoteFull` for any) edits; a signature box (OD on-screen or Topaz pad) captures a point list.
2. Signature key data = `Note + UserNum` with CRLF normalized to LF (`Procedures.GetSignatureKeyData`); hash = MD5 -> 16 bytes; signature points ("x,y;x,y;0,0" where 0,0 = pen up) are encrypted with AES-128 (Rijndael, IV=16 zero bytes) using that hash as key and stored base64 in `procnote.Signature` (`SigBox.EncryptSigString`). If the note text changes the signature can no longer be decrypted (tamper evidence). `SigIsTopaz` records the pad type.
3. Saving always inserts a **new** `procnote` row (append-only; no note is ever edited or deleted) whenever Note, UserNum, SigIsTopaz or Signature changed. `Procedure.Note/Signature/SigIsTopaz/UserNum` are non-DB fields hydrated from the most recent `procnote` row.
4. If the user changed after a signature existed, a `SignatureCleared` alert may be generated for the prior signer (`AlertSubs`). Pref `ProcNoteSigsBlockedAutoNoteIncomplete` blocks signing if autonote prompts remain unfilled. `ProcNoteConcurrencyMerge` merges concurrent edits (not verified in detail).

**E. Lock a procedure (immutable record)**
1. Pref `ProcLockingIsAllowed`. A completed proc can be locked in `FormProcEdit` (`IsLocked=true`), or in bulk `Procedures.Lock(date1,date2)` sets `IsLocked=1` for all `ProcStatus=C` or `~GRP~` code rows with `ProcDate` in range.
2. Locked: only append a note, sign, or "invalidate". Invalidate sets status D and keeps `IsLocked`. Rule from table comments: locked procs have status C or D; locked group notes are EC or D. `CanChangeProcsStatus` refuses any status change on locked procs.

**F. Group note**
1. Select procedures (must share the same `ProcDate`, `ClinicNum` when clinics are on, and `ProvNum`) -> Group Note. A new procedure with code `~GRP~` (constant `ProcedureCodes.GroupProcCode`) is inserted with status **EC**, then one `procgroupitem` (`ProcNum`=member, `GroupNum`=group proc) per selected proc. With `ProcGroupNoteDoesAggregate` the member notes are concatenated into the group note and removed from members that have a note and no signature.
2. Default group note text comes from `ProcCodeNotes.GetNote(..., isGroupNote:true)` which uses the proc-code-note rows with `ProcStatus=C`.

**G. Multi-visit procedure (In Process)**
1. Procedure button with `IsMultiVisit` or manual "Group Multi Visit": selected procs (e.g., crown prep + seat) get `procmultivisit` rows: first row's `ProcMultiVisitNum` becomes `GroupProcMultiVisitNum` for the rest. `ProcStatus` is mirrored from `procedurelog`.
2. `IsInProcess` (pseudo-status `C/P`) is true for all rows of a group when the group has a mix of complete and not-complete members (`IsGroupInProcess` logic; not verified in full). Hiding the "in process" nature: claims for such procs are held.
3. `Procedures.Update/Delete` always call `ProcMultiVisits.UpdateGroupForProc`: on status D the row is deleted and group leader reassigned; otherwise `ProcStatus` updated. It then re-evaluates claims attached to any group procs (excluding PreAuth) whose `ClaimStatus` is U, W, I or H: if any proc is still In Process -> claim status `I` (In Process); else `W` (Waiting to send), or `H` (Hold until primary received) when a non-primary claim shares procs with a primary claim. Signal `InvalidType.ProcMultiVisits` refreshes caches on all clients.

**H. Delete a procedure**
`Procedures.Delete` -> `ValidateDelete` (unless force) blocks if: attached to a claim (excluding preauth), has insurance payment (InsPayAmt>0 on received/supplemental/cap), has referral attach, paysplit, adjustment (except AvaTax tax adj), Rx (`rxpat.ProcNum`), payplan charge or payplan link. Then: delete adjustments, delete all claimprocs, detach Canadian labs, delete payplan charges, `ProcMultiVisits.UpdateGroupForProc(...,D)`, set `ProcStatus=D`, `AptNum=0`, `PlannedAptNum=0`, clear `DateComplete` if it was today, optionally `HideGraphics=1`; resync appointment/planned appointment procedure description. Deleting a completed proc additionally needs `ProcCompleteStatusEdit`; non-complete needs `ProcDelete`.

### 1.5 Key data entities and business rules

#### 1.5.1 Table `procedurelog` (class `Procedure`)
Key: `ProcNum`. `[CrudTable IsDeleteForbidden, IsSecurityStamped, IsSynchable]`.

| Column | Type | Notes |
|---|---|---|
| ProcNum | PK | |
| PatNum | FK patient | |
| AptNum | FK appointment | only one real appt; 0 if none |
| PlannedAptNum | FK appointment | planned appt link (was NextAptNum) |
| OldCode | string | unused |
| CodeNum | FK procedurecode | |
| ProcDate | date | date performed (C) or tp date; ProcTime / ProcTimeEnd are TimeSpan columns split out for reporting |
| DateTP | date | date originally treatment planned; unchanged on complete |
| DateEntryC | date | entry/complete date, system managed |
| DateComplete | date | date first set complete; cleared only if complete date is today when un-completing (one-customer feature) |
| ProcFee | double | fee per unit; `ProcFeeTotal = ProcFee * Max(1,BaseUnits+UnitQty)` |
| Discount | double | dollar discount for TP; becomes an adjustment on completion (see below) |
| DiscountPlanAmt | double | UCR minus discount-plan fee; recalculated when TP |
| TaxAmt | double | sales tax estimate; final when C |
| UnitQty int (default 1), BaseUnits int, UnitQtyType enum `ProcUnitQtyType` MultProcs=0, MinutesAnesth=1, ServiceUnits=2, Days=3 | | dental always MultProcs |
| Surf | string | surfaces or quad/sextant/arch code, see 2.2 |
| ToothNum | string | US/universal, see 2.1 |
| ToothRange | string | comma list, no dashes, no supernumerary |
| ProcStatus | enum `ProcStat` | TP=1, C=2, EC=3, EO=4, R=5, D=6, Cn=7, TPi=8 (see 1.5.2) |
| Priority | FK definition (DefCat TxPriorities) | |
| Dx | FK definition (Diagnosis), Prognosis FK definition (Prognosis) | |
| ProvNum | FK provider | provider for production |
| ClinicNum | FK clinic | 0 = none |
| SiteNum | FK site | from patient |
| PlaceService | enum `PlaceOfService` | defaults from clinic; Office=0 until complete |
| Prosthesis | char | blank, I (initial), R (replacement); DateOriginalProsth; IsDateProsthEst |
| ClaimNote | string | goes on e-claims |
| MedicalCode | FK procedurecode.ProcCode | medical equivalent code |
| DiagnosticCode, 2, 3, 4 | string | ICD codes; IcdVersion byte (9, 10); IsPrincDiag |
| BillingTypeOne / Two | FK definition | optional |
| CodeMod1-4, RevCode | string | CPT modifiers, NUBC revenue code |
| DrugUnit enum `EnumProcDrugUnit` None=0, InternationalUnit=1, Gram=2, Milligram=3, Milliliter=4, Unit=5; DrugQty float | | 837I |
| StatementNum | FK statement | procs on an invoice |
| IsLocked | bool | see flow E |
| BillingNote | string | shows in Account; also repeat charge disambiguation |
| RepeatChargeNum | FK repeatcharge | kept even if the repeat charge is deleted |
| ProcNumLab | FK procedurelog | Canada only, lab fee attached to a procedure |
| CanadianTypeCodes | string(5) | A,B,C,E,L,S,X |
| HideGraphics | bool | hide on 2D/3D chart (e.g., crown then extraction) |
| SnomedBodySite | string | |
| ProvOrderOverride, OrderingReferralNum | FK | medical eclaim ordering provider |
| Urgency enum `ProcUrgency` Normal=0, Emergency=1 | | 1500 box 24c |
| IsCpoe | bool | provider-created -> true; once true stays true |
| SecUserNumEntry, SecDateEntry, DateTStamp | audit | |
| StartTime, StopTime | int | military; StopTime unused |

Non-DB hydrated fields: `Note`, `UserNum`, `Signature`, `SigIsTopaz` (from latest `procnote`), `IsAdditional` (autocode "first/each additional").

#### 1.5.2 Status semantics and transitions

| Code | Name | Meaning | Visible/behavior |
|---|---|---|---|
| TP=1 | Treatment planned | Planned, on the active treatment plan | Counts in TP module; `claimproc` estimates exist; fee/discount editable; can attach to appts |
| C=2 | Complete | Performed here | Production, claims, `DateComplete`, security-logged; edits need perms; may be locked |
| EC=3 | Existing, current provider | History done at this practice | Fee forced 0 in chart add; not billed; group notes use EC |
| EO=4 | Existing, other provider | History done elsewhere | Fee 0; `ProcDate` as entered |
| R=5 | Referred out | Referred; no fee | Fee 0; referral reporting `GetReferred` |
| D=6 | Deleted | Soft deleted | Excluded everywhere except audit; `AptNum=0` |
| Cn=7 | Condition | Diagnosed condition, not a plan | Listed under Conditions filter |
| TPi=8 | TP inactive | Planned but on an inactive TP | Not in active plan; flipped to TP when attached to the active plan |

Pseudo-statuses (not stored in procedurelog): `ProcStatExt.Invalid="I"`, `ProcStatExt.InProcess="C/P"` (from `procmultivisit.IsInProcess`).

Sort order used everywhere (`ProcedureLogic.CompareProcedures`): TPi, Cn, TP, R, EO, C, EC, D, then Priority (priority 0 sorts last; others by definition order), then ToothRange string, then tooth int (`Tooth.ToInt`), then proc code string, then ProcNum. EC deliberately after C so group notes sort after their member procedures.

Transition side effects (all in `Procedures.Update(new,old)` unless stated):
- Any -> TP: if attached to a *completed* appointment, `AptNum` is set 0. AvaTax estimate if fee/discount changed (HQ only, not needed for rebuild).
- non-C -> C (and not linked to an ortho case): `CreateAdjustmentForDiscountPlan`, then if `Discount != 0` and no matching adjustment of type `TreatPlanDiscountAdjustmentType` for `-Discount` exists, `CreateAdjustmentForDiscount`; sales tax adjustment create/update if fee or date changed; `DateComplete=Today` if blank; TP->C triggers prepayment transfer (`Payments.CreateTransferForTpProcs` for unearned pay splits on this proc); payplan charges attached to the proc are updated (`PayPlanCharges.UpdateAttachedPayPlanCharges`) on any change into/out of TP or C.
- C -> non-C: all adjustments for the proc are deleted (`Adjustments.DeleteForProcedure`); `DateComplete` cleared only if it was today.
- Any status change: `ProcMultiVisits.UpdateGroupForProc`.
- Any change to Note/UserNum/signature fields: new `procnote` row.
- In `FormProcEditUpdate` (UI path): `Appointments.UpdateProcDescriptionForAppt`, security log entries (`ProcComplCreate`, `ProcCompleteStatusEdit`, `ProcCompleteEdit`, `ProcExistingEdit` for EC/EO), `UpdateTpProcPriority` for TP, `SetToothInitialForCompExtraction` (extraction paint type + C/EC/EO -> tooth Missing), Canadian lab fee status sync.
- On first becoming C (`ProcWasSetComplete`): default encounter inserted, ortho auto-claim dates set (`SetOrthoProcComplete`: if code is in `OrthoBandingCodes` pref list or starts with D8080/D8090, sets `patplan.OrthoAutoNextClaimDate` for plans of OrthoType InitialPlusPeriodic, and sets `patientnote.OrthoMonthsTreatOverride` once), debond code with `OrthoDebondProcCompletedSetsMonthsTreat` updates months treated.

#### 1.5.3 Provider and clinic assignment (chart entry)
1. `procedurecode.ProvNumDefault` if non-zero.
2. Else, if the patient has a non-planned appointment today, use that appointment's `ProvNum` as primary and `ProvHyg` as secondary (and, with clinics on, the appointment's `ClinicNum`); else the patient's `PriProv` / `SecProv`.
3. If the chosen primary provider is hidden, fall back to the clinic default provider (clinics on) or practice default.
4. If `procedurecode.IsHygiene` and a non-hidden secondary exists, use secondary; else primary.
5. Appointment-based flows later override provider/clinic via `Procedures.SetProvidersInAppointment` / `GetProvNumFromAppointment` (appointments domain).
Changing the provider of a completed procedure can require re-validating claimprocs (`ProcProvChangesClaimProcWithClaim`) and pay split/adjustment provider (`VerifyProviderChange`).

#### 1.5.4 Fee lookup at creation (reference only)
`Procedures.GetProcFee`: complete procs dated before today keep their fee; fee schedule chosen by `FeeScheds.GetFeeSched(pat, plans, patplans, subs, provNum)`; if pref `MedicalFeeUsedForNewProcs` and the proc has a `MedicalCode`, use the medical fee schedule and medical code's CodeNum; PPO primary plan (`insplan.PlanType=="p"`): take max(UCR from provider fee schedule, plan fee) when plan fee < UCR or pref `InsPpoAlwaysUseUcrFee`; if primary plan's `ExclusionFeeRule` uses UCR and the code is excluded or 0% covered, use provider UCR. Fee rows are `fee(CodeNum, FeeSched, ClinicNum, ProvNum, Amount)`. Initial fee for Chart add is taken from a cached list (`listFees`) built in one query for all codes on a button.

#### 1.5.5 Estimate recalculation triggers
`Procedures.ComputeEstimates(proc, patNum, claimProcs, isInitialEntry, plans, patPlans, benefits, ...)` must run whenever a procedure or an insurance setting changes: creation, status change, fee change, tooth/surface change (freq limitation by area), date change, provider change, adding/removing/reordering `patplan`, plan or benefit edit, TP module open (active TP always recalculated; saved to DB only when date is today and plan is Active), `Update Fees` button. It creates, edits, or removes `claimproc` rows (status Estimate/CapEstimate/NotReceived etc.) and skips statuses Adjustment, CapClaim, Preauth, Supplemental. Inputs: loop list (`ClaimProcHist` of earlier TP procs), `HistList`, substitution links (`substitutionlink` and `procedurecode.SubstitutionCode`/`SubstOnlyIf` enum `SubstitutionCondition` Always=0, Molar=1, SecondMolar=2, Never=3, Posterior=4), Blue Book estimates, ortho case data (estimates come from `orthocase`/`orthoschedule` instead of benefits when linked), `InsChecksFrequency` pref. Rebuild: treat insurance benefit logic as the insurance domain's module; the clinical domain only needs to call it at those trigger points.

#### 1.5.6 Permissions (EnumPermType, selected)
`ProcComplCreate`, `ProcComplEdit` / `ProcCompleteEdit` (fee/date/code changes on completed), `ProcCompleteStatusEdit` (change status away from C, also delete), `ProcCompleteEditMisc`, `ProcCompleteNote`, `ProcCompleteAddAdj`, `ProcComplEditLimited`, `ProcExistingEdit` (EC/EO), `ProcEdit`, `ProcDelete` (non-complete), `ProcEditShowFee`, `ProcFeeEdit`, `ProcedureNoteFull`, `ProcedureNoteUser`, `ProcCodeEdit`, `AccountProcsQuickAdd`, `TreatPlanEdit`, `TreatPlanSign`, `TreatPlanPresenterEdit`, `TreatPlanDiscountEdit`, `PerioEdit`, `PerioEditCopy`, `RxCreate`, `RxEdit`, `RxMerge`, `PatProblemListEdit`, `PatAllergyListEdit`, `ProblemDefEdit`, `AllergyDefEdit`, `AllergyMerge`, `ImageCreate`, `ImageEdit`, `ImageDelete`, `ImageExport`, `SheetEdit`, `SheetDelete`, `OrthoChartEditFull`, `OrthoChartEditUser`, `ChartModule` (view), `MedicalInfoViewed`, `EhrEmergencyAccess`, `AdminDentalEvaluations`, `ClaimSentEdit` / `PreAuthSentEdit` (editing a procedure attached to a sent/received claim). Date-limited permissions use `Security.IsAuthorized(perm, date)`; global lock date (`procedurecode.BypassGlobalLock`: NeverBypass=0, BypassIfZero=1, BypassAlways=2) blocks creating procs before the global lock date. `GroupPermissions.SwitchExistingPermissionIfNeeded` maps C-perm checks to the EC/EO perms for existing procs.

#### 1.5.7 Claim linkage points
- `claimproc.ProcNum` links a procedure to each insurance (estimate) and to claims (`claimproc.ClaimNum != 0`).
- Editing a procedure attached to a Sent or Received claim requires `ClaimSentEdit` using the oldest claim date; for pre-auths `PreAuthSentEdit`.
- `Procedures.IsAttachedToClaim`, `NoBillIns` (code flag `NoBillIns` suppresses claim creation), `GetClaimDescript` (what is sent: substituted code, `CodeSent`), `NeedsSent`.
- Autocode verification is suppressed once attached to a claim.
- Delete is blocked once on a claim (see flow H).
- `ProcMultiVisits` toggles claim status I/W/H (see flow G).
- `procedurecode.DefaultClaimNote` is copied to the claim when created.

#### 1.5.8 Table `procnote`
`ProcNoteNum` PK, `PatNum`, `ProcNum`, `EntryDateTime` (server time), `UserNum`, `Note` (text; `CleanText`), `SigIsTopaz` bool, `Signature` text (encrypted base64). Append-only; "no note can EVER be edited or deleted".

#### 1.5.9 Table `procgroupitem` (`ProcGroupItem`)
`ProcGroupItemNum`, `ProcNum` (member), `GroupNum` (FK procedurelog.ProcNum of the group-note proc).

#### 1.5.10 Table `procmultivisit`
`ProcMultiVisitNum`, `GroupProcMultiVisitNum` (leader), `ProcNum`, `ProcStatus` (copy), `IsInProcess` bool, `PatNum`, `SecDateTEntry`, `SecDateTEdit`.

#### 1.5.11 Procedure code tables
`procedurecode` (class `ProcedureCode`, cached): `CodeNum` PK, `ProcCode` (e.g., D0120; immutable after create), `Descript`, `AbbrDesc`, `ProcTime` (pattern like `/XX/` = assistant/doctor time in appointment minute increments), `ProcCat` (FK definition ProcCodeCats), `TreatArea` enum `TreatmentArea` None=0, Surf=1, Tooth=2, Mouth=3, Quad=4, Sextant=5, Arch=6, ToothRange=7 (None claims blank; Mouth claims "00"), `AreaAlsoToothRange` bool, `NoBillIns`, `IsProsth` (forces initial/replacement + date), `DefaultNote` (copied when set complete), `DefaultTPNote` (copied when added as TP), `DefaultClaimNote`, `IsHygiene`, `MedicalCode`, `IsTaxed`, `TaxCode`, `PaintType` enum `ToothPaintingType` None=0, Extraction=1, Implant=2, RCT=3, PostBU=4, FillingDark=5, FillingLight=6, CrownDark=7, CrownLight=8, BridgeDark=9, BridgeLight=10, DentureDark=11, DentureLight=12, Sealant=13, Veneer=14, Text=15, RetainedRoot=16, SpaceMaintainer=17; `PaintText` (text drawn when PaintType=Text), `GraphicColor` (override color), `LaymanTerm` (TP description), `IsCanadianLab`, `PreExisting`, `BaseUnits`, `SubstitutionCode`, `SubstOnlyIf`, `DrugNDC` (11 digits), `RevenueCodeDefault`, `ProvNumDefault`, `CanadaTimeUnits`, `IsRadiology` (EHR CPOE rad denominator), `BypassGlobalLock`, `DiagnosticCodes` (up to 4 ICD-10, comma separated, overrides `ICD9DefaultForNewProcs` pref), `IsMultiVisit` (deprecated), `AlternateCode1` (Medicaid), `GTypeNum`/`OldCode` unused.
`proccodenote`: `CodeNum`, `ProvNum`, `Note`, `ProcTime`, `ProcStatus` (only TP=1 or C=2) - provider-specific overrides of default note/time. Lookup: provider+code+status match; else code default (DefaultTPNote when status TP, DefaultNote otherwise). Group notes only look at rows with status C.
`procbutton` (`Description`, `ItemOrder`, `Category` FK def ProcButtonCats, `ButtonImage` base64, `IsMultiVisit`), `procbuttonitem` (`ProcButtonNum`, `CodeNum` or `AutoCodeNum`, `ItemOrder`), "quick buttons" are `definition` rows in DefCat ApptProcsQuickAdd/AccountQuickCharge or the `ProcButtonQuick` panel items (code + surf) - (not verified for panel storage).
`autocode` (`Description`, `IsHidden`, `LessIntrusive`), `autocodeitem` (`AutoCodeNum`, `CodeNum`), `autocodecond` (`AutoCodeItemNum`, `Cond` enum).
`autonote` (`AutoNoteName`, `MainText`, `Category` FK def AutoNoteCats), `autonotecontrol` ("prompt": `Descript`, `ControlType` Text | OneResponse | MultiResponse, `ControlLabel`, `ControlOptions`). Syntax inside MainText: `[Prompt:"descript"]`; inside default procedure notes or sheet text, `[[AutoNoteName]]` references an autonote. Autonotes are importable/exportable as JSON.
`quickpastecat` (`Description`, `ItemOrder`, `DefaultForTypes` comma ints of `EnumQuickPasteType`: None=0, Procedure, Appointment, CommLog, Adjustment, Claim, Email, InsPlan, Letter, MedicalSummary, ServiceNotes, MedicalHistory, MedicationEdit, MedicationPat, PatAddressNote ...), `quickpastenote` (`QuickPasteCatNum`, `ItemOrder`, `Note`, `Abbreviation` - typing `?abbr` auto-expands).
`procapptcolor` (`CodeRange`, `ShowPreviousDate`, `ColorText`) - colors proc text in appointments.
`codegroup` (`GroupName`, `ProcCodes` comma list, `CodeGroupFixed` enum `EnumCodeGroupFixed` None, BW, PanoFMX, Exam, Perio, Prophy, SRP, FMDebride, Fluoride, Sealant, `ItemOrder`, `IsHidden`, `ShowInAgeLimit`) used by benefit frequencies, insurance history and static sheet text (e.g., last BW date).
`chartview` (`Description`, `ItemOrder`, `ProcStatuses` flags TP=1, C=2, EC=4, EO=8, R=16, D=32, Cn=64, All=127, `ObjectTypes` flags Appointments=1, CommLog=2, CommLogFamily=4, Tasks=8, Email=16, LabCases=32, Rx=64, Sheets=128, CommLogSuperFamily=256, All=511, `ShowProcNotes`, `IsAudit`, `SelectedTeethOnly`, `DatesShowing` All/Today/Yesterday/ThisYear/LastYear, `IsTpCharting`).
`automation` (`Description`, `Autotrigger` enum `EnumAutomationTrigger` ProcedureComplete=0, ApptBreak=1, ApptNewPatCreate=2, PatientOpen=3, ApptCreate=4, ProcSchedule=5, BillingTypeSet=6, RxCreate=7, ClaimCreate=8, ClaimOpen=9, ApptComplete=10; `ProcCodes` comma list for proc triggers; `AutoAction` enum `AutomationAction` PrintPatientLetter, CreateCommlog, PrintReferralLetter, ShowExamSheet, PopUp, SetApptASAP, ShowConsentForm, SetApptType, PopUpThenDisable10Min, PatRestrictApptSchedTrue, PatRestrictApptSchedFalse, PrintRxInstruction, ChangePatStatus; `SheetDefNum`, `CommType`, `MessageContent`, `AppointmentTypeNum`, `PatStatus`), `automationcondition` (`AutomationNum`, `CompareField` enum `AutoCondField` NeedsSheet, Problem, Medication, Allergy, Age, Gender, Labresult, InsuranceNotEffective, BillingType, IsProcRequired, IsControlled, IsPatientInstructionPresent, PlanNum, ClaimContainsProcCode; `Comparison` enum Equals, GreaterThan, LessThan, Contains, None; `CompareString`). All conditions on one automation are ANDed. One action per automation row; make multiple rows for multiple actions.

### 1.6 Integrations
- Insurance engine (ComputeEstimates), Fees, AvaTax (HQ only), Recalls, Appointments, Payment plans, Adjustments, Encounters, EHR CPOE, HL7 (DFT messages on procedure/TP save under eCW), eCW tight/full integration (suppresses recall sync, sends PDF of saved TP).
- Chart integrations: dosespot/newcrop eRx toolbar (see section 8), HL7 toolbar button, MedLab toolbar, CCD, EHR window.

### 1.7 Rebuild priority
- MVP: procedurelog CRUD with the full status machine, procnote (append-only), proc codes with treat area/paint type/default notes, chart add flow incl. fee + estimate hooks, soft delete with the validation list, provider/clinic defaulting, progress notes grid with filters, permission checks and security log, completion side effects (adjustments, payment plan, recall, DateComplete).
- MVP: procedure buttons and quick buttons (huge usability value), group notes.
- Phase 2: autocodes, autonotes/quick paste, ProcCodeNote by provider, multi-visit/In Process, locking/invalidate, chart views, automation, Canadian lab fees.
- Later: Topaz hardware pads, AvaTax, ProcMultiVisit claim holds (if claims already built), AI chat.

---

## 2. Tooth model and tooth chart

### 2.1 Purpose
Consistent tooth identity and surface encoding that every clinical feature (procedures, perio, ortho, images, screenings, claims) relies on; graphical odontogram.

### 2.2 Features
- Database always stores **universal** numbering ("American"): permanent 1-32, primary A-T (A-J upper right to upper left, K-T lower left to lower right: universal order list is 1..16, 32..17, A..J, T..K), supernumerary permanent 51-82 (add 50), supernumerary primary AS-TS. Canadian FDI users use 51 as a placeholder for supernumerary (CDHA tooth 99); logic is in `Tooth`.
- Display nomenclature (pref `UseInternationalToothNumbers`, enum `ToothNumberingNomenclature`): Universal, FDI, Haderup, Palmer. `Tooth.Display`, `Tooth.Parse`, `IsValidEntry` (validates user text in the active nomenclature), `DisplayRange`/`ParseRange` (dashes for sequences), `DisplayOrthoCommas/Dash` for ortho hardware.
- Classification helpers: `IsAnterior`, `IsPosterior`, `IsMolar`, `IsSecondMolar`, `IsPreMolar`, `IsMaxillary`, `IsPrimary`, `IsSuperNum`, `GetQuadrant` (UR 1-8, UL 9-16, LL 17-24, LR 25-32), `GetSextant`, `PermToPri`/`PriToPerm`, `SupToPerm`, `ToOrdinal` (1-32 perm, 33-52 primary) and `ToInt` (primary/supernum converted to permanent equivalent; -1 for blank).
- Surfaces: stored as a string of letters. Valid letters: M, O (posterior only), I (anterior only), D, B (posterior), F (anterior; Canada uses V), V (US "vestibular" fifth surface; Canada uses "5" for V). `SurfTidyForDisplay` orders and filters to M,O,I,D,B,F,V,L; `SurfTidyForClaims` converts DB to claim form; `SurfTidyFromDisplayToDb` reverse. `Procedure.Surf` doubles as quad (`UR`,`UL`,`LL`,`LR`), sextant (`1`-`6`; Canada 03-08) or arch (`U`,`L`) depending on treat area.
- Tooth chart rendering (`SparksToothChart`): 2D, DirectX, OpenGL and WPF render modes (`ToothChartWrapper`, `ToothChart2D/DirectX/OpenGL/Wpf`), `ToothGraphic`/`ToothGroup`/`ToothChartData`; colors per status from DefCat ChartGraphicColors (TP, C, EC, EO, R, Cn, text, background, drawn colors); procedure paint types determine glyph (crown, filling by surface, RCT, post/BU, implant, bridge pontic/retainer, denture, sealant, veneer, extraction X, retained root, space maintainer, text watermark). Code-level `GraphicColor` overrides. Proc `HideGraphics` suppresses a proc; `DrawProcGraphics` draws all procs in date-range (`trackToothProcDates` slider) and TP/C/EC/EO/R/Cn rules (e.g., EC drawn under C of the same date).
- Tooth selection UI: click teeth to select (multi-select), keyboard function keys, quadrant/arch buttons.
- Hardware (ortho) is drawn on the chart (`DrawOrthoHardware`).

### 2.3 Actors
Any clinical user.

### 2.4 Key flows
1. **Mark missing**: select teeth -> Missing button -> `ToothInitials.SetValue(patNum,tooth,Missing)`. Not missing: `ClearValue`. Edentulous: set all missing.
2. **Hidden**: `Hidden` type hides the tooth and its number (works for primary or permanent).
3. **Primary/permanent**: `Primary` type on 1-32 "sets" a tooth as primary, showing the letter too and applying default shifts; all-perm/all-primary/mixed buttons are bulk operations. 
4. **Movements** (shift M/O/B mm, rotate degrees, tip M/B degrees): `AddMovement` accumulates `Movement` on the matching `toothinitial` row; Apply/Clear selected/Clear all.
5. **Free drawing and text**: Pen creates `Drawing` rows (point list in 410 x 307 chart coordinates), eraser deletes segments, text creates `Text` rows (`DrawText="x,y;text"`, floats allowed).
6. **Auto-missing**: completing/existing extraction procs set Missing. Conversely, an extraction in TP status does not mark missing but `WillBeMissing` is true for autocode pontic logic and perio skip logic.

### 2.5 Entities
`toothinitial` (class `ToothInitial`): `ToothInitialNum`, `PatNum`, `ToothNum` (1-32 or A-Z; supernum not supported here), `InitialType` enum `ToothInitialType` Missing=0, Hidden=1, Primary=2, ShiftM=3, ShiftO=4, ShiftB=5, Rotate=6, TipM=7, TipB=8, Drawing=9, Text=10; `Movement` float (mm or degrees); `DrawingSegment` text (e.g., "45,68;48,70;0,0;55,88", origin upper-left, extent 410,307, positives only); `ColorDraw` (Color stored as int); `DrawText`; `SecDateTEntry`, `SecDateTEdit`. Tooth display grid tables `toothgridcol/cell/def` exist for the older tooth grid (not verified).

### 2.6 Integrations
None external. Used by perio (skipped teeth from missing), claims (surface and tooth conversion), images (`Document.ToothNumbers`, `MountItem.ToothNumbers`), ortho (`OrthoHardware.ToothRange`).

### 2.7 Rebuild priority
- MVP: universal storage, validation, `Tooth` classification helpers and surface tidy rules; missing/hidden/primary; basic 2D chart with status colors and paint types.
- Phase 2: other nomenclatures (FDI/Palmer/Haderup), movements, drawing/text, 3D chart.
- Later: DirectX/OpenGL renderers (any modern web canvas/WebGL will replace them).

---

## 3. Treatment Plan module

### 3.1 Purpose
Plan, price, present, sign, and track proposed treatment, including insurance estimates and patient portion, with the ability to snapshot a plan for historical record.

### 3.2 Features
- Plan types: **Active** (exactly one per patient, live procedures), **Inactive** (live, alternate plans; includes the system "Unassigned" inactive plan holding TPi procs not on any plan), **Saved** (frozen snapshot).
- Grid options (stored per plan in `treatplanparam` for eClipboard PDF reproduction): Fees, Insurance estimates, Standard fee ("UCR"), Discount, Max/Deductible adjustments ("use ins max and deduct"), Subtotals (by priority), Totals, Graphical completed treatment, Itemized (pref `TreatPlanItemized`), sort by tooth vs by priority (`TreatPlanSortByTooth`), show completed procs (pref `TreatPlanShowCompleted`), show graphics, date picker for estimate "as of" date.
- Toolbar: PreAuthorization (creates preauth claim from selected procs), Discount, Update Fees, LabCase, Consent (custom sheet types Consent), Print TP, Email TP, Sign TP; "New TP" and "Save TP" buttons; "Send to device" (push to eClipboard/MobileAppDevice); planned appointment button (creates planned appt from TP procs); set priority by clicking priority list; insurance remaining ("Ins Rem"); Canadian lab handling.
- Sheet-based TP printing (`TreatPlanUseSheets`, `SheetTypeEnum.TreatmentPlan`) or classic MigraDoc PDF.
- Discount plan type TPs (`TPType=Discount`) show discount plan savings instead of insurance (patients with a `discountplansub`).
- Dual signatures: patient (`Signature`, `DateTSigned`, `SignatureText` typed name) and practice (`SignaturePractice`, `DateTPracticeSigned`, `SignaturePracticeText`). Signed PDF saved to Images in TP-flagged categories (`DocNum`; pref `TreatPlanSaveSignedToPdf`).
- Presenter (`UserNumPresenter`) editable with `TreatPlanPresenterEdit`; `ResponsParty` (public health).
- Declined treatment: pref `TreatPlanPriorityForDeclined` selects the priority definition used to mark declined procs (not verified in detail).

### 3.3 Actors
Dentist (presenter), treatment coordinator, front desk, patient (signing in office or on eClipboard tablet), billing (preauth).

### 3.4 Key flows

**Create / maintain the active treatment plan**
1. Chart a TP procedure (flow 1.4.A). `AttachProcToTPs` creates `treatplanattach(TreatPlanNum, ProcNum, Priority)`. Procedure priority is per attach; `Procedure.Priority` is the default/last.
2. `TreatPlans.AuditPlans(patNum, type)` runs when TP/Chart modules load and keeps invariants: only one Active plan (others set Inactive; heading "Active Treatment Plan" renamed "Inactive Treatment Plan"); create an Active plan if TP procs exist without one; create the "Unassigned" inactive plan for unplanned TPi procs; procs on the active plan (via attach, or ProcStatus TP, or attached to scheduled/planned appt) are TP; procs only on inactive plans are TPi (`Procedures.SetTPActive` bulk flips TP<->TPi); orphan attaches for C/D procs are deleted (`TreatPlanAttaches.DeleteOrphaned`).
3. `SyncTreatPlanStatusWithProcs` runs when a plan is made Active: sets all other Active plans to Inactive, syncs attach rows, flips procs, and updates `procmultivisit` mirror statuses (TP vs TPi).
4. `Update Fees`: for each TP proc recompute `ProcFee` via `GetProcFee`, `ComputeEstimates`, `DiscountPlanAmt`, tax; update procedurelog if fee/tax/discount plan amount changed. Only for Active/Inactive plans; resets date picker to today.

**Present and accept a plan**
There is **no explicit "accepted" status** in the schema. Acceptance is represented by (a) the patient signature on a Saved plan, (b) scheduling its procedures (planned appointment / appointment attach), and (c) completion. Presentation tracking: `UserNumPresenter`, `DateTP`, and signature timestamps.
1. Review active plan grid; choose columns (fees, ins, discount, subtotal/total). Optionally select procedures (none selected = all).
2. Optional discount: Discount toolbar -> `FormTreatmentPlanDiscount`: percent defaults to pref `TreatPlanDiscountPercent`; sets `Procedure.Discount = ProcFee * percent/100` for each selected proc (0 for ones cleared); logs `TreatPlanDiscountEdit`; needs `AdjustmentCreate` rights for adj type `TreatPlanDiscountAdjustmentType`. Active/Inactive only. When a discounted TP proc is completed an adjustment `-Discount` is created automatically (see 1.5.2).
3. Save TP (`ToolBarMainCreate_Click`): requires an Active or Inactive plan selected. If no rows are selected all rows are used. If `TreatPlanPromptSave`, prompts for heading and auto-numbers duplicates ("Heading (2)"). `TreatPlans.CreateArchivedTreatPlan` inserts a `treatplan` (`TPStatus=Saved`, `DateTP=today`, `Note` copied from plan, `ResponsParty`=patient's responsible party, `UserNumPresenter`=current user, `TPType` copied) and for each selected row inserts a `proctp` snapshot: ProcNumOrig, ItemOrder, Priority (from attach), tooth/surface text already converted for display nomenclature (surf converted by treat area: surf tidy / sextant text / raw), ProcCode, Descript (user-editable text, layman term honored), FeeAmt, PriInsAmt, SecInsAmt, PatAmt, Discount, Prognosis text, Dx text, ProcAbbr, FeeAllowed, TaxAmt, ProvNum, DateTP, ClinicNum, CatPercUCR. "Never gets automatically updated".
4. Sign TP: only Saved plans. `FormTPsign` captures patient (and optionally practice) signature on an on-screen pad/Topaz. Key data = hash of TP note + DateTP + each ProcTP Descript and PatAmt (`TreatPlans.GetKeyDataForSignatureSaving`); AES-encrypted as in procedure notes; signature scaled to a 331 x 79 box (`GetScaledSignature`). If pref `TreatPlanSaveSignedToPdf`, a PDF of the signed plan is rendered (sheet or classic) and saved in an image category flagged for TPs; `DocNum` stores it. A signed+PDF plan cannot be re-signed; must "Unsign" from the plan edit window.
5. Print/Email TP (PDF), Send to eClipboard device (`MobileAppDeviceNum`), unlock codes for eClipboard (`OpenUnlockCodeForTP`).
6. Schedule: select procs -> Planned Appointment button; or attach to an appointment from the appointment module (planned appt linking via `procedurelog.PlannedAptNum`).
7. Complete procedures from appointment: procs leave the plan (attach rows removed on next module load).

**Pre-authorization from TP**
Select procs -> PreAuthorization -> creates a PreAuth claim (`claim.ClaimType="PreAuth"`) with claimprocs of status Preauth; claimprocs listed in `gridPreAuth` (attach images, check status). Needs clearinghouse defaults check.

### 3.5 Entities
`treatplan`: `TreatPlanNum`, `PatNum`, `DateTP`, `Heading` ("Active Treatment Plan", "Inactive Treatment Plan", "Unassigned" are reserved headings used by logic; "Proposed Treatment Plan" usual), `Note` text (default from pref `TreatmentPlanNote`), `Signature` text, `SigIsTopaz`, `SignaturePractice`, `DateTSigned`, `DateTPracticeSigned`, `SignatureText`, `SignaturePracticeText`, `ResponsParty`, `DocNum`, `TPStatus` enum `TreatPlanStatus` Saved=0, Active=1, Inactive=2, `TPType` enum `TreatPlanType` Insurance=0, Discount=1, `UserNumPresenter`, `MobileAppDeviceNum`, `SecUserNumEntry`, `SecDateEntry`, `SecDateTEdit`.
`treatplanattach`: `TreatPlanAttachNum`, `TreatPlanNum`, `ProcNum`, `Priority` (FK def TxPriorities) - links Active/Inactive plans to procedurelog; allows different priorities on different plans.
`proctp`: described above; plus `PatNum`, `TreatPlanNum`, `SecUserNumEntry`, `SecDateEntry`, `SecDateTEdit`.
`treatplanparam`: `PatNum`, `TreatPlanNum`, `ShowDiscount`, `ShowMaxDed`, `ShowSubTotals`, `ShowTotals`, `ShowCompleted`, `ShowFees`, `ShowIns` (and others).
Display: `TpRow` (Done, Priority, Tth, Surf, Code, Description, Prognosis, Dx, ProcAbbr, Fee, PriIns, SecIns, Discount, Pat, FeeAllowed, TaxEst, ProvNum, DateTP, ClinicNum, Appt ('X' scheduled, 'P' planned), CatPercUCR, RowType Procedure/Total/Subtotal).
Priority definitions: DefCat TxPriorities (ordering of the definition decides sort).

Business rules worth porting: Active/Inactive/Saved semantics; TP list is recomputed each open from live procs and live insurance; saved plan is immutable except note/heading/signature/priority per `TreatPlanEdit`; Saved plan priority changes are logged and need `TreatPlanEdit`; priority update on Active/Inactive writes to `treatplanattach.Priority`.

### 3.6 Integrations
Insurance estimates (`ComputeEstimates` with TP-date override and loop lists), discount plans, ortho cases (estimates from case), eClipboard / mobile (push TP, patient signs on tablet, PDF generation via `treatplanparam`), eCW HL7 (DFT with PDF), Images (signed PDF), Sheets (TP sheet type), claims (preauth).

### 3.7 Rebuild priority
- MVP: Active TP with attach rows and priorities, estimates display, totals, print PDF, save plan snapshot (`proctp`).
- MVP: audit logic for single Active plan and TPi flip.
- Phase 2: patient/practice signatures + signed PDF, discounts to adjustments, update fees, preauth, planned appointment, sheet-based layout, discount plan TPs.
- Later: eClipboard push/unlock codes, eCW HL7 DFT, Canadian lab rows.

---

## 4. Perio charting

### 4.1 Purpose
Record periodontal probing exams per tooth per surface, compute CAL, and compare exams over time.

### 4.2 Features
- Multiple exams per patient; each has date, provider, note; exam list in `FormPerio`; graphical perio chart (`FormPerioGraphical`), keyboard or voice entry (`FormPerioVoice`), auto-advance, copy previous exam values (`PerioEditCopy` permission), setup of colors/thresholds (`FormPerioSetup`: prefs `PerioColorProbing`, `PerioColorProbingRed`, `PerioColorFurcations`, `PerioColorFurcationsRed`, `PerioColorGM`, `PerioColorMGJ`, `PerioColorCAL`, red thresholds `PerioRedProb`, `PerioRedFurc`, `PerioRedGing`, `PerioRedMGJ`, `PerioRedMob`, `PerioRedCAL`, bleeding/suppuration/plaque/calculus colors in DefCat MiscColors, default probe depths `PerioDefaultProbeDepths`), PDF export (`PerioExams.CreatePerioPDF`), eClipboard perio graphical option, DiscountPlanPerioCodes pref.
- Skip tooth marking (teeth not charted).

### 4.3 Actors
Hygienist, dentist. Requires `PerioEdit`.

### 4.4 Key flow: perio exam
1. Chart toolbar Perio Chart -> `FormPerio` -> New exam. `PerioExams.CreateNewExam`: `ExamDate=Today`, `ProvNum=patient PriProv`, then `PerioMeasures.SetSkipped`: copy the **skipped teeth** from the patient's most recent other exam; if there is none and pref `PerioSkipMissingTeeth` is on, mark every missing/hidden numeric tooth skipped, except teeth that ever had a C/EC/EO procedure of `ToothPaintingType.Implant` when pref `PerioTreatImplantsAsNotMissing` is on.
2. Chart sequences in order; measurements typed (cells advance along surfaces). Gingival margin values above zero recession shown as negative are stored with +100 (e.g., -5 stored 105).
3. Save: `perioexam.DateTMeasureEdit` updated; measures synced with `PerioMeasures.Sync`.
4. Print, compare, graph.

### 4.5 Entities
`perioexam`: `PerioExamNum`, `PatNum`, `ExamDate`, `ProvNum`, `DateTMeasureEdit`, `Note`.
`periomeasure`: `PerioMeasureNum`, `PerioExamNum`, `SequenceType` enum `PerioSequenceType` Mobility=0, Furcation=1, GingMargin=2 (recession), MGJ=3, Probing=4, SkipTooth=5, BleedSupPlaqCalc=6, CAL=7 (never stored, computed), `IntTooth` (1-32; every measurement tied to a tooth), `ToothValue` (for mobility and skiptooth: 0-19, -1 none), `MBvalue`, `Bvalue`, `DBvalue`, `MLvalue`, `Lvalue`, `DLvalue` (-1 = no measure; values >=100 mean negative: stored 100+|n| and decoded by `AdjustGMVal` as 100-value; used only for gingival margin), `SecDateTEntry`, `SecDateTEdit`. One row = up to six values for one tooth and one sequence type. For `BleedSupPlaqCalc` each surface value is a flag sum `BleedingFlags` Blood=1, Suppuration=2, Plaque=4, Calculus=8. For SkipTooth set surfaces none and `ToothValue=1`. Surface enum `PerioSurf` None, MB, B, DB, ML, L, DL.
Business rules: perio exams use only 1-32 (primary teeth not supported); primary dentition not charted.

### 4.6 Integrations
Perio PDF to Images (optional), eClipboard graphical perio, insurance (perio codes in benefit history, SRP/perio maintenance recall `RecallTypeSpecialPerio`), EHR.

### 4.7 Rebuild priority
- Phase 2: full chart entry with six-site probing, skip logic, CAL computation, history. Perio is a hygiene must-have for dental practices, but a basic MVP can defer it behind procedures.
- Later: voice entry, graphical perio, PDF/eClipboard.

---

## 5. Medical (problems, allergies, medications, Rx, vitals, family health, immunizations)

### 5.1 Purpose
Medical history management with safety alerts at the chart, plus prescriptions and electronic prescribing; EHR-grade structures for CQM/CCD.

### 5.2 Features
- Patient info grid in Chart: medical notes (`patientnote.Medical`, `Service`, `MedicalComp`, `Treatment`), ICE name/phone, `patient.Premed` flag and `MedUrgNote` alert, problems, allergies, medications (active only by default; stopped meds filtered by `DateStop`).
- `FormMedical` (medical history window), `FormMedPat`, `FormDiseaseDefs`, `FormAllergySetup`, `FormMedications`.
- Problems: patient `disease` rows linked to `diseasedef` (hidden defs remain on existing patients); defs map to ICD-9, ICD-10 and SNOMED; statuses Active=0, Resolved=1, Inactive=2 (`ProblemStatus`); start/stop dates; per-patient note.
- Allergies: patient `allergy` rows linked to `allergydef`; reaction text, active flag, adverse reaction date; hidden defs.
- Medications: master `medication` list (generic vs brand via `GenericNum`), patient `medicationpat` (start/stop dates, notes, provider, RxCui, eRx GUID).
- Rx: `FormRxSelect` (choose `rxdef` or blank), `FormRxEdit` (print or electronic), `FormRxManage`, Rx alerts (`FormRxAlertEdit`), RxNorm reference (`FormRxNorms`), merge (`RxMerge` perm), pharmacies, controlled substance flag with required procedure (`IsProcRequired`), PDMP access logging, print as sheet type `Rx`/`RxMulti`/`RxInstruction`.
- eRx: NewCrop, DoseSpot, or both; eRx toolbar in Chart; refill requests, pending prescriptions and transaction errors surfaced as notification counts (DoseSpot); imported Rx and medication orders update `rxpat` and `medicationpat` by `ErxGuid`.
- Vitals (`vitalsign`), family health (`familyhealth`), immunizations (`vaccinepat`/`vaccinedef`), not-performed (`ehrnotperformed`), interventions, medical orders (lab/radiology), care plans, education resources, reminders - mainly EHR window.
- CDS: `ehrtrigger` + `cdspermission` allow rule-based interventions (problem, med, allergy, demographic, lab, vital triggers, per-user enable) (summary only).

### 5.3 Actors
Dentist/provider (prescribing; CPOE), hygienist/assistant (history entry), front desk (intake forms), patient (EForm/sheet import). Medical views are permission gated (`MedicalInfoViewed`, `PatProblemListEdit`, `PatAllergyListEdit`, `RxCreate`, `RxEdit`).

### 5.4 Key flows
**Prescribe (print)**
1. Chart -> New Rx -> `FormRxSelect` (pick `rxdef` template; copies fields to `rxpat`, not a reference) or custom. `RxCreate` permission; automation `RxCreate` trigger fires (can print patient instructions).
2. Edit drug, sig, disp, refills, notes (staff only), controlled flag, procedure requirement (controlled requires attaching a procedure and `DaysOfSupply`), pharmacy, patient instruction; `RxDate`; provider; clinic.
3. Print using sheet defaults (`SheetDefs.GetSheetsDefault(Rx, clinic)`); print logs "Printed as: date, drug, ProvNum, Disp...". If send status was InElectQueue or SentElect and the user prints, status changes to Printed. `SendStatus` enum `RxSendStatus`: Unsent=0, InElectQueue=1 (proof of concept only), SentElect=2, Printed=3, Faxed=4, CalledIn=5, GaveScript=6.
4. A medication order (`medicationpat`) may be created for CPOE.

**Prescribe (eRx)**
1. eRx toolbar button -> bridge program property `eRx Option` (`ErxOption` NewCrop=0, DoseSpot=1, DoseSpotWithNewCrop=2) -> opens the vendor web UI with signed parameters (NewCrop builds an XML to a hosted page; DoseSpot v2 uses `DoseSpotV2`/`DoseSpot` classes with clinic ID/key properties).
2. Provider/clinic must be enabled at HQ (`ErxStatus`: Disabled=0, Enabled=1, Undefined=2, PendingAccountId=3, NeedsManualAccountId=4, PendingEmail=5, PendingPodio=6, PendingEconnTransmit=7, InTransitToEconn=8, NeedsManualOfficeContact=9, NeedsErxId=10 - HQ onboarding workflow; not needed outside Open Dental).
3. After browser closes (`ErxBrowserClosed`) the app pulls prescriptions: `Erx.InsertOrUpdateErxMedication` inserts/updates `rxpat` (matched by `ErxGuid`) and creates `medicationpat` order rows; security log "eRx automatically created". Sentinel GUID prefixes: `OD_SelfReported` (created in OD), `DS_PatientReported` (DoseSpot patient-reported; never imported as Rx), `Unsent` + medicationpat num (created in OD not yet sent).
4. `erxlog` stores raw message text (`MsgText` up to 16 MB), patient, provider, user.

**Medical history intake**
EForm/sheet import (see section 9) writes `disease`, `allergy`, `medicationpat`; "None" checkbox marks existing active allergies inactive; free-text "Other" creates records on an "Other" def with the text in `Reaction`/`PatNote`/`MedDescript`.

### 5.5 Entities
`disease`: `DiseaseNum`, `PatNum`, `DiseaseDefNum`, `PatNote`, `ProbStatus` (0 Active, 1 Resolved, 2 Inactive), `DateStart`, `DateStop` (MinValue if active), `SnomedProblemType` (55607006 Problem/Concern default blank, 404684003 Finding, 409586006 Complaint, 282291009 Diagnosis, 64572001 Condition, 248536006 Functional limitation, 418799008 Symptom; enum `SnomedProblemTypes` Problem=0 ... Symptom=6), `FunctionStatus` enum `FunctionalStatus` (0 default, 1 cognitive status result observation, 2 cognitive status problem observation, 3 functional status result observation, 4 functional status problem observation). Rule: cannot delete or change dates of a problem linked as the pregnancy diagnosis to a vital sign exam (`VerifyCanDelete`, `VerifyCanUpdate`).
`diseasedef`: `DiseaseDefNum`, `DiseaseName`, `ItemOrder`, `IsHidden`, `ICD9Code`, `Icd10Code`, `SnomedCode`, `DateTStamp`. Cannot delete if in use.
`allergy`: `AllergyNum`, `AllergyDefNum`, `PatNum`, `Reaction`, `StatusIsActive`, `DateAdverseReaction`, `SnomedReaction`, `DateTStamp`.
`allergydef`: `AllergyDefNum`, `Description`, `IsHidden`, `SnomedType` enum `SnomedAllergy` None=0, AllergyToSubstance=1 (418038007), DrugAllergy=2 (416098002), DrugIntolerance=3 (59037007), FoodAllergy=4 (414285001), FoodIntolerance=5 (235719002), PropensityAdverse=6, PropensityDrug=7, PropensityFood=8, PropensitySubstance=9, `MedicationNum` (optional, for CCD), `UniiCode`.
`medication`: `MedicationNum`, `MedName` (not editable once created), `GenericNum` (= own MedicationNum for generics), `Notes` (interactions, class), `RxCui` (RxNorm), `DateTStamp`. Not deletable when in use.
`medicationpat`: `MedicationPatNum`, `PatNum`, `MedicationNum` (0 = came from eRx or eForm free text), `PatNote` (dose instructions), `DateStart`, `DateStop` (MinValue = not discontinued; before today = discontinued; today/future = not yet), `ProvNum` (patient primary provider by default), `MedDescript`, `RxCui`, `ErxGuid`, `IsCpoe` (order entered by provider; considered an order only with PatNote, ProvNum and DateStart).
`rxpat`: `RxNum`, `PatNum`, `RxDate`, `Drug`, `Sig` (pharmacist directions), `Disp`, `Refills`, `ProvNum`, `Notes` (staff only), `PharmacyNum`, `IsControlled`, `DateTStamp`, `SendStatus`, `RxCui` (deprecated), `DosageCode` (NCI form code), `ErxGuid`, `IsErxOld` (pre-15.4), `ErxPharmacyInfo`, `IsProcRequired`, `ProcNum`, `DaysOfSupply`, `PatientInstruction`, `ClinicNum`, `UserNum` (PDMP access log), `RxType` enum `RxTypes` Rx=0, LogicoyAccess=1, BambooAccess=2 (PDMP bridges; indexed).
`rxdef`: `RxDefNum`, `Drug`, `Sig`, `Disp`, `Refills`, `Notes` (not copied to rxpat), `IsControlled`, `RxCui`, `IsProcRequired`, `PatientInstruction`. Safe to alter or delete (copies not references). `rxalert` (not read in detail; drug/disease/allergy alert rules).
`pharmacy`: `PharmacyNum`, `PharmID` (NCPDP), `StoreName`, `Phone`, `Fax`, `Address`, `Address2`, `City`, `State`, `Zip`, `Note`.
`erxlog`: `ErxLogNum`, `PatNum`, `MsgText`, `ProvNum`, `UserNum`, `DateTStamp`. `providererx` (provider eRx enablement; `ErxStatus`).
`vitalsign`: `VitalsignNum`, `PatNum`, `Height` (inches float), `Weight` (lbs float), `BpSystolic`, `BpDiastolic` (mmHg ints), `Pulse` (bpm), `DateTaken`, `HasFollowupPlan`, `IsIneligible`, `Documentation`, `ChildGotNutrition`, `ChildGotPhysCouns`, `WeightCode` (SNOMED 238131007 overweight, 248342006 underweight, blank normal; set on save from age-group BMI range), `HeightExamCode`, `WeightExamCode`, `BMIExamCode` (LOINC), `BMIPercentile` (CDC tables), `EhrNotPerformedNum`, `PregDiseaseNum` (FK disease). BMI computed on demand.
`familyhealth`: `FamilyHealthNum`, `PatNum`, `Relationship` enum `FamilyRelationship` (Parent, Sibling, Child, etc.), `DiseaseDefNum`, `PersonName`.
`vaccinepat`: `VaccinePatNum`, `VaccineDefNum` (0 only when CompletionStatus=NotAdministered; CVX 998), `DateTimeStart`, `DateTimeEnd`, `AdministeredAmt` (0 -> 999 in HL7), `DrugUnitNum` (UCUM unit; blocks HL7 export if invalid), `LotNumber`, `PatNum`, `Note`, `FilledCity`, `FilledST`, `CompletionStatus` (HL7 0322), `AdministrationNoteCode` (NIP001), `UserNum`, `ProvNumOrdering`, `ProvNumAdminister`, `DateExpire`, `RefusalReason` (NIP002), `ActionCode` (HL7 0323), `AdministrationRoute` (0162), `AdministrationSite` (0163). `vaccinedef`: `VaccineDefNum`, `CVXCode`, `VaccineName`, `DrugManufacturerNum`. `drugunit`: `UnitIdentifier`, `UnitText`. `drugmanufacturer`. `vaccineobs` (observations; not read).
`encounter`: `EncounterNum`, `PatNum`, `ProvNum`, `CodeValue`, `CodeSystem` (CDT, CPT, HCPCS, SNOMEDCT only), `Note`, `DateEncounter`. `Encounters.InsertDefaultEncounter(patNum,provNum,date)` runs when a procedure is first completed.
`medicalorder`: `MedicalOrderNum`, `MedOrderType` Laboratory=0, Radiology=1, `PatNum`, `DateTimeOrder`, `Description`, `IsDiscontinued`, `ProvNum`. `intervention` (code value/system, `CodeSet` enum AboveNormalWeight, BelowNormalWeight, TobaccoCessation, Nutrition, PhysicalActivity, Dialysis, `IsPatDeclined`).
`patient`: relevant clinical fields `Premed` bool, `MedUrgNote`, `PriProv`, `SecProv`; `patientnote` (medical text, `OrthoMonthsTreatOverride` default -1, `UserNumOrthoLocked`).

### 5.6 EHR / Meaningful Use (summary)
Open Dental carries a large EHR layer (tables `ehrcode`, `ehrmeasure`, `ehrmeasureevent`, `ehrquarterlykey`, `ehrprovkey`, `ehrpatient`, `ehrnotperformed`, `ehramendment`, `ehrsummaryccd`, `ehrcareplan`, `ehraptobs`, `ehrlab*`, `medlab*`, `labpanel`, `reconcile`-type tables, `loinc`, `snomed`, `rxnorm`, `cvx`, `cpt`, `hcpcs`, `icd9`, `icd10`) and forms for CCD export, summary of care, quality measures (2014 and later), medication reconciliation, immunization HL7 export, lab order/result import (HL7 and MedLab), clinical decision support triggers, patient education (Infobutton), and CPOE tracking (`procedurelog.IsCpoe`, `medicationpat.IsCpoe`). Certification is tied to provider and quarterly keys purchased from Open Dental HQ. For a rebuild without certification goals, only the data structures that serve clinical value are worth keeping (problem/med/allergy lists, vitals, immunizations, lab results), not the CQM, key, and reporting machinery. (Note: `Reconcile.cs` in TableTypes is an Accounting reconciliation table, not medication reconciliation.)

### 5.7 Integrations
NewCrop, DoseSpot (eRx), Logicoy and Bamboo (PDMP access), HL7 (lab, immunization), MedLab, RxNorm/SNOMED/CVX/LOINC imported code sets, patient forms (EForm/sheet import), Automation (RxCreate), Infobutton (CDS), HQ licensing for EHR keys.

### 5.8 Rebuild priority
- MVP: problems, allergies, medications lists with statuses, patient medical notes, premed flag/alert, medical alerts in chart.
- MVP: manual Rx (rxdef/rxpat, print), controlled-substance + procedure requirement.
- Phase 2: eRx integration (choose one vendor, e.g., DoseSpot), vitals, immunizations, family history, Rx alerts, intake import.
- Later: CQM/EHR certification, CCD, MedLab/HL7, CDS triggers, PDMP bridges.

---

## 6. Ortho

### 6.1 Purpose
Track orthodontic chart data (visit notes, hardware), case financials (banding/debond/visit schedule), and auto-claims for ortho insurance.

### 6.2 Features
- Ortho Chart (`FormOrthoChart`) in chart and a docked ortho panel: tabs (`orthocharttab`), configurable columns via display fields (`displayfield` category OrthoChart), one row per date/time of service (`orthochartrow`) with cells (`orthochart`), signature per row (OD/Topaz), user/provider stamping; setup (`FormOrthoChartSetup`).
- Ortho hardware: brackets, wires, elastics (`orthohardware`, specs `orthohardwarespec`); per exam date copy forward; ortho "Rx" bundles (`orthorx`) for fast entry of multiple teeth/hardware; draw on tooth chart; hide/unhide.
- Ortho cases (`FormOrthoCase`): per patient case with total fee, insurance portion, patient portion, banding date, expected/actual debond date, transfer flag, ortho type (def), linked schedule (`orthoschedule`), linked payment plans (`orthoplanlink`), and linked procedures (`orthoprolink`: banding, debond, visit). Only one active case per patient (`Activate` deactivates others).
- Production schedule: banding amount, visit amount (repeated until fee exhausted), debond amount; date overrides.
- Estimates for procs linked to an ortho case use case numbers, not benefit engine.
- Insurance auto-claims (`FormOrthoAutoClaims`): `patplan.OrthoAutoNextClaimDate`, `insplan.OrthoType` (`OrthoClaimType`), `OrthoAutoClaimDaysWait`, month-based claim generation.
- `patientnote.OrthoMonthsTreatOverride` months of treatment (set from `OrthoDefaultMonthsTreat` on first banding completion unless set).
- Prefs: `OrthoBandingCodes`, `OrthoDebondCodes`, `OrthoVisitCodes`, `OrthoDebondProcCompletedSetsMonthsTreat`, `OrthoDefaultMonthsTreat`.

### 6.3 Actors
Orthodontist, ortho assistants, billing.

### 6.4 Key flow: ortho case lifecycle
1. Create `orthocase` (fee, ins fee, banding/debond dates, provider, clinic, ortho type, active). Optionally an `orthoschedule` (banding, visit, debond amounts) and payment plans, linked by `orthoplanlink` (`LinkType` OrthoSchedule=0, InsurancePaymentPlan=1, PatientPaymentPlan=2, `IsActive`).
2. When a banding, debond or visit procedure code (from prefs) is charted or completed, `OrthoCaseProcedureLinker.LinkProcedureToActiveOrthoCaseIfNeeded` creates an `orthoproclink` (`ProcLinkType` enum `OrthoProcType`: Banding=0, Debond=1, Visit=2) and the proc's fee/estimate come from the case (`skipDiscountPlanAdjustment`).
3. Completing banding: `OrthoCases.UpdateDatesByLinkedProc` sets `BandingDate`; completing debond sets `DebondDate`.
4. Ortho chart rows are added per visit and signed.

### 6.5 Entities
`orthocase`: `OrthoCaseNum`, `PatNum`, `ProvNum`, `ClinicNum`, `Fee`, `FeeInsPrimary`, `FeePat` (= Fee - FeeIns), `BandingDate`, `DebondDate`, `DebondDateExpected`, `IsTransfer`, `OrthoType` (FK def), `SecDateTEntry`, `SecUserNumEntry`, `SecDateTEdit`, `IsActive`.
`orthoschedule`: `OrthoScheduleNum`, `BandingDateOverride`, `DebondDateOverride`, `BandingAmount`, `VisitAmount`, `DebondAmount`, `IsActive`, `SecDateTEdit`.
`orthoplanlink`, `orthoproclink` as above.
`orthochartrow`: `OrthoChartRowNum`, `PatNum`, `DateTimeService`, `UserNum`, `ProvNum`, `Signature` ("0:" or "1:" prefix + data: first char = Topaz flag).
`orthochart`: `OrthoChartNum`, `OrthoChartRowNum`, `FieldName` (matches displayfield description), `FieldValue`; deprecated PatNum/DateService/UserNum/ProvNum columns remain.
`orthochartTab` (`TabName`, `ItemOrder`, `IsHidden`) and link to display fields.
`orthohardware`: `PatNum`, `DateExam`, `OrthoHardwareType` enum `EnumOrthoHardwareType` Bracket=0, Wire=1, Elastic=2, `OrthoHardwareSpecNum`, `ToothRange` (universal; brackets single tooth, wires range like 2-15; displayed Palmer), `Note`, `IsHidden`.
`orthohardwarespec`: `OrthoHardwareType`, `Description` (e.g., NITI 16x25), `ItemColor`, `IsHidden`, `ItemOrder`.
`orthorx`: `OrthoHardwareSpecNum`, `Description`, `ToothRange`, `ItemOrder`.

### 6.6 Integrations
Insurance ortho auto-claims, payment plans, Appointments (ortho types), Tooth chart drawing.

### 6.7 Rebuild priority
- Phase 2: ortho chart rows, hardware; ortho case + schedule + linking; auto-claims.
- Later: signature per row, ortho Rx bundles. Ortho practices need all of it, so reorder if ortho is a target segment.

---

## 7. Lab cases and laboratories

### 7.1 Purpose
Track work sent to dental labs and received back, tied to appointments.

### 7.2 Features
- Lab case list (`FormLabCases`), per patient (Chart/TP toolbar), attach to scheduled and/or planned appointment, lab slip printing (sheet type `LabSlip`, per-lab custom slip `laboratory.Slip`), turnaround-based due date calculation (`labturnaround`), appointment "lab case" indicator and appointment edit attach/detach.
- Statuses are derived from date columns: created, sent (`DateTimeSent`), received (`DateTimeRecd`; "if filled the case is considered received"), quality checked (`DateTimeChecked`).

### 7.3 Actors
Assistant, front desk, dentist.

### 7.4 Key flow
1. Create lab case: pick lab, provider, instructions, fee, due date (`DateTimeDue` = date on the lab slip, not the appointment). Due dates can be computed from `labturnaround.DaysActual` backward from appointment.
2. Attach to appointment (`LabCases.AttachToAppt`, `AttachToPlannedAppt`). Multiple cases per appointment; can exist unattached.
3. Print lab slip, mark sent, mark received, mark checked. Appointment shows warnings if a lab case is not received.
4. Delete: unattached or per permission (`LabCases.Delete` has guards; not read in detail).

### 7.5 Entities
`labcase`: `LabCaseNum`, `PatNum`, `LaboratoryNum`, `AptNum`, `PlannedAptNum`, `DateTimeDue`, `DateTimeCreated`, `DateTimeSent`, `DateTimeRecd`, `DateTimeChecked`, `ProvNum`, `Instructions`, `LabFee` (tracking only, not used in calculation), `InvoiceNum`, `DateTStamp`.
`laboratory`: `LaboratoryNum`, `Description`, `Phone`, `Notes`, `Slip` (FK sheetdef; 0 = internal slip), `Address`, `City`, `State`, `Zip`, `Email`, `WirelessPhone`, `IsHidden`.
`labturnaround`: `LabTurnaroundNum`, `LaboratoryNum`, `Description`, `DaysPublished`, `DaysActual`.
Related: Canadian lab fees are `procedurelog.ProcNumLab`, unrelated to `labcase`. Lab test results (`labpanel`, `medlab*`) are EHR lab results, not dental labs.

### 7.6 Integrations
Appointments, Sheets (lab slip), Email (lab email field).

### 7.7 Rebuild priority
- Phase 2: lab case + laboratory + attach to appointment + lab slip.
- Later: turnaround automation, planned-appointment linking.

---

## 8. Images module

### 8.1 Purpose
Store, view, annotate, and organize all patient images and documents (radiographs, photos, scanned documents, PDFs, signed forms), with radiograph mounts and device acquisition.

### 8.2 Features
- Tree of image categories (DefCat ImageCats), documents, mounts; thumbnails; floating image windows; patient folder per patient; "move to patient"; export; copy/paste; print; sign.
- Image category flags in `definition.ItemValue` (ImageCats), concatenated letters: X=show in Chart module, M=show thumbnails, F=show in Patient Forms, L=patient portal, P=patient pictures, S=statements, T=graphical tooth charts, R=treatment plans, E=expanded by default, A=payment plans, C=claim attachments, B=lab cases, U=autosave forms, Y=task attachments, N=claim responses.
- Import: file picker, drag/drop, auto-import folder (`DefaultImageImportFolder`, "Import auto"), paste from clipboard, `ImageStore.Import` variants (path, Bitmap, byte[], form PDF, to mount item), screenshot to image.
- Acquire: TWAIN scanners (scan document, scan multi/duplex, scan photo, scan x-ray), video capture (`FormVideo`), imaging devices (`imagingdevice`: `Description`, `ComputerName` (blank = all machines), `DeviceType` enum `EnumImgDeviceType` TwainRadiograph=0, XDR=1 (not functional), TwainMulti=2, `TwainName`, `ItemOrder`, `ShowTwainUI`), web scanning (cloud) variants, mount acquisition series (`ToolBarMountAcquire`, per-item `RotateOnAcquire`, `FlipOnAcquire`, `AdjModeAfterSeries`).
- Mounts: `mountdef` templates (+`mountitemdef`) generate `mount` + `mountitem` rows for a patient; unmounted bar for images not yet placed (ItemOrder -1), remount/retake.
- Image processing stored non-destructively on `document`: rotation `DegreesRotated`, flip `IsFlipped`, crop rectangle (`CropX/Y/W/H` relative to image center after rotation), windowing `WindowingMin/Max` (0-255; 12-bit images scaled x16) for radiographs, DICOM support (`BitmapDicom`, auto windowing on import), brightness/contrast, zoom/pan, measure with scale (`ImageDraw` `ScaleValue`).
- Annotations (`imagedraw`): text, line, pen, scale, polygon; coordinates in original image pixel space (pre-crop/rotation) or entire mount space; vendor flag `EnumImageAnnotVendor` OpenDental=0, Pearl=1; Pearl layers `PearlLayer` (enum `Pearl.EnumCategoryOD`) toggle visibility; `Details` stores hover text.
- Signature on a document: signature bound to the original image bytes hash (`ImageStore.GetHashString`) - same encrypt-with-hash scheme.
- Storage modes (pref `AtoZfolderUsed`, enum `DataStorageType`): InDatabase=0 (`document.RawBase64`, `Thumbnail`), LocalAtoZ=1 (shared network folder `AtoZ/<FirstLetter>/<PatientFolder>`), DropboxAtoZ=2, SftpAtoZ=3 (`OpenDentalCloud` project provides cloud task classes for upload/download/copy/move/delete/thumbnail). Patient folder name built from the patient name (non-letters removed) and stored in `patient.ImageFolder`.
- External sources: `document.ExternalSourceType` None=0, Dropbox=1, XVWeb=2 with `ExternalGUID` (XVWeb = Dexis/Carestream imaging cloud; thumbnails fetched via ODThread in Chart).
- Other categories of attached files: EOB attachments (`eobattach`), amendment attachments (`ehramendment`), claim attachments, task attachments, eClipboard image captures (`EClipboardImageCaptureDefs`).
- Pearl AI: send to Pearl (single or auto by category via program property), asynchronous upload via presigned URL, polling (`pearlrequest` with `EnumPearlStatus`, TimedOut handling), results rendered as `imagedraw` rows with vendor=Pearl, layers, tooth parts, show by default property.
- Imaging bridges (OpenDental/Bridges and `Bridges` toolbar): Dr Ceph, HouseCalls, Iap, Oryx, PatienteBill, Trophy, Trojan, etc. (launch external programs by program links; not data models).

### 8.3 Actors
Assistant (acquire), dentist (view/annotate/sign), front desk (scan documents), patients (portal / eClipboard uploads).

### 8.4 Key flows

**Import an image**
1. Select category in tree; Import -> file(s). `ImageStore.Import(path, category, patient)`: get patient folder (creates folder, sets `ImageFolder`); build `Document` (`FileName`=extension, `DateCreated`=file last-write time, `PatNum`); if image extension -> `ImgType=Photo` and, for JPEG, read EXIF orientation 6/3/8 to set `DegreesRotated` 90/180/270; if `.dcm` -> `ImgType=Radiograph`, compute windowing, `PrintHeading=true`; otherwise `ImgType=Document`.
2. `Documents.InsertAndGet` assigns a unique file name (and `DocNum`); `SaveDocument` writes file (and thumbnail) to AtoZ/cloud, or base64 into the DB; failures delete the row; audit via `LogDocument` (`ImageCreate`).
3. Thumbnails regenerate; patient "Photo" categories can drive chart photo.

**Acquire a radiograph into a mount**
1. Create mount from `mountdef` (copy geometry, colors, `ScaleValue` -> a `ScaleValue` `imagedraw`), `DefaultCat` overrides category.
2. For each mount item in order the TWAIN device acquires; bitmap gets `RotateOnAcquire` and `FlipOnAcquire`; `ImageStore.ImportImageToMount` saves a `document` with `MountItemNum` set so it only shows on the mount.
3. Unmounted images appear in the unmounted bar and can be dragged into slots; items have crop/pan/adjust modes; mount note and drawings (coordinates relative to the whole mount).

**Sign an image/document**
Select doc -> Sign: key = document hash (file bytes + patient/doc info as per `GetHashString`), captured signature encrypted and stored in `document.Signature`, `SigIsTopaz`.

**Delete a document**
Permission `ImageDelete`; `ImageStore.DeleteDocuments` removes files and rows and thumbnails; log entry.

**Save sheet or TP to images**
Sheets (`AutoCheckSaveImage` on the def, `SaveImageCategory` on EForm) create PDFs through `ImageStore.ImportForm`.

### 8.5 Entities
`document`: `DocNum`, `Description`, `DateCreated`, `DocCategory` (FK definition ImageCats), `PatNum`, `FileName` (no directories), `ImgType` enum `ImageType` Document=0 (incl. scans and screenshots), Radiograph=1, Photo=2, File=3, Attachment=4, `IsFlipped`, `DegreesRotated`, `ToothNumbers` (universal, comma separated), `Note` (medium text up to 16 MB for API base64), `SigIsTopaz`, `Signature`, `CropX/Y/W/H`, `WindowingMin/Max`, `MountItemNum` (FK; if non-zero hidden from main tree), `DateTStamp`, `RawBase64`, `Thumbnail` (100x100 jpg base64), `ExternalGUID`, `ExternalSourceType`, `PrintHeading`, plus user/entry/edit audit columns (SecUserNumEntry etc., not fully read).
`mount`: `MountNum`, `PatNum`, `DocCategory`, `DateCreated`, `Description`, `Note`, `Width`, `Height` (pixels), `ColorBack`, `ColorFore`, `ColorTextBack`, `ProvNum`, `FlipOnAcquire`, `AdjModeAfterSeries`. Mount layout is immutable after creation; items can have images replaced.
`mountitem`: `MountItemNum`, `MountNum`, `Xpos`, `Ypos`, `ItemOrder` (1-indexed; 0 = static text; -1 = unmounted), `Width`, `Height`, `RotateOnAcquire` (0/90/180/270), `ToothNumbers`, `TextShowing`, `FontSize`.
`mountdef`: `MountDefNum`, `Description`, `ItemOrder`, `Width`, `Height`, `ColorBack`, `ColorFore`, `ColorTextBack`, `ScaleValue` (format "123.4 0 mm": scale, decimals, optional unit), `DefaultCat`, `FlipOnAcquire`, `AdjModeAfterSeries`. `mountitemdef`: same geometry/fields keyed by `MountDefNum`.
`imagedraw`: `ImageDrawNum`, `DocNum`, `MountNum` (one or the other), `ColorDraw`, `ColorBack`, `DrawingSegment` ("45.2,68.1;48,70;0,0;..."; positive floats, 1 decimal), `DrawText` ("x,y;text", ints), `FontSize`, `DrawType` enum `ImageDrawType` Text=0, Line=1, Pen=2, ScaleValue=3, Polygon=4, `ImageAnnotVendor`, `Details`, `PearlLayer`. Not changed by cropping/rotation.
`pearlrequest` (Pearl async job tracking by DocNum, `RequestStatus` `EnumPearlStatus`, request id).
`imagingdevice` as above.
Preferences: `AtoZfolderUsed`, `ImageCategoryDefault`, `DefaultImageImportFolder`, `ImageWindowingMin/Max`, `ImagesModuleTreeIsCollapsed`, `VideoImageCategoryDefault`, `ImagesModuleUsesOld2020`.

### 8.6 Integrations
Pearl (AI radiograph annotation, Pearl program property for categories and show-annotations default), XVWeb (cloud imaging), TWAIN scanners/sensors, DICOM, Dropbox and SFTP AtoZ, webcam (`WebCamOD`), external imaging bridges (Dr Ceph, Oryx, Trophy, etc.), Chart module image preview and "Dx Proc images", eClipboard image capture, claim attachments, EOB scans, Patient portal sharing flag (L).

### 8.7 Rebuild priority
- MVP: documents with categories, import/upload of images and PDFs, thumbnails, storage abstraction (DB blob or object store), view with zoom, rotate/flip/crop non-destructive, delete with audit.
- Phase 2: mounts (mountdef/mountitem), radiograph windowing, DICOM, annotations/measure scale, signature, TWAIN or equivalent browser/device acquisition, auto-import folder.
- Later: Pearl and other AI, XVWeb/Dropbox/SFTP specifics, vendor bridges.

---

## 9. Sheets and EForms

### 9.1 Purpose
Configurable documents: patient intake/registration, medical history, consents, Rx, referral and lab slips, letters, statements, exam sheets, screening forms, and printed reports; fixed layout sheets for print/PDF and EForms for responsive patient fill on devices.

### 9.2 Features

**Sheets (fixed layout, 100 px per inch):**
- Types `SheetTypeEnum`: LabelPatient=0, LabelCarrier=1, LabelReferral=2, ReferralSlip=3, LabelAppointment=4, Rx=5, Consent=6, PatientLetter=7, ReferralLetter=8, PatientForm=9, RoutingSlip=10, MedicalHistory=11, LabSlip=12, ExamSheet=13, DepositSlip=14, Statement=15, MedLabResults=16, TreatmentPlan=17, Screening=18, PaymentPlan=19, RxMulti=20, ERA=21, ERAGridHeader=22, RxInstruction=23, PatientDashboard=24 (deprecated), PatientDashboardWidget=25, ChartModule=26, None=27. Each type requires specific `SheetParameter`s (PatNum, ReferralNum, AptNum, RxNum, LabCaseNum, ScreenNum, DepositNum, TreatmentPlan, ...). Labels and routing slip and deposit slip and statement are generated and not saved (except where noted); `CanAutoSave` types can auto-save to images.
- Designer (`FormSheetDefEdit`): fields of type `SheetFieldType`: OutputText, InputField, StaticText, Parameter (sheet only), Image, Drawing, Line, Rectangle, CheckBox, SigBox, PatImage, Special (ToothChart, ToothChartLegend), Grid, ComboBox, ScreenChart, MobileHeader. Static text supports bracket variables like `[nameLF]` (`EnumStaticTextField`), including `[dateLastBW]`-style fields driven by code groups. Growth behavior `GrowthBehaviorEnum` None, DownLocal, DownGlobal, FillRightDown, FillDown, FillRight, FillDownFitColumns. Radio-button style checkboxes via `RadioButtonGroup`/`RadioButtonValue` with `FieldName="misc"`. Required fields, tab order, mobile tab order and labels (`TabOrderMobile`, `UiLabelMobile`), reportable names, locked fields, per-language translation (`SheetFieldDef.Language` matched to `patient.Language`), electronic signature options (`CanElectronicallySign`, `IsSigProvRestricted`).
- Filling: `Sheets.CreateSheetFromSheetDef` copies defs to `sheetfield` rows (language-aware), `SheetFiller.FillFields` populates OutputText and InputField from the DB; `PreFillSheetFromPreviousAndDatabase` prefill from last sheet; patient forms (`FormSheetFillEdit`) allow edit, sign, print, save-to-images; import (`FormSheetImport`) pushes InputField values back to patient/insurance/medical records subject to `EFormImportRule`-style rules.
- Output: print (`SheetPrinting2`), PDF (`CreatePdfForXamarin`, MigraDoc/PdfSharp), page count/margin handling, multi-page vs single-page legacy.
- Terminals/eClipboard: `Sheet.ShowInTerminal` order (Kiosk queue; also treated as boolean for eClipboard), check-in sheets created from appointment (`CreateSheetsForCheckIn`), `RevID` + eClipboard `PrefillStatus` determine whether to show a new or previously filled form.
- Web forms: sheets downloaded from the WebForms service (`IsWebForm`, `WebFormSheetID`), unmatched web forms list.
- Special: Chart module can be a sheet layout (`ChartModule` type, layout modes Default / Ecw / MedicalPractice), exam sheets (clinical exam forms, searchable via `GetExamSheetsTable`, `GetMostRecentExamSheet`), screening sheets (see section 12).
- Sheet signature: key data derived from field values, with the field list sorted by PK to keep the order stable (`Sheets.GetSignatureKey`). SigBox field value = char `0|1` (Topaz flag) followed by encrypted signature; `DateTimeSig`.

**EForms (dynamic layout):**
- Template `eformdef` + `eformfielddef`; instance `eform` + `eformfield`. Types `EnumEFormType` PatientForm=0 (patient + insurance info), MedicalHistory=1, Consent=2 (no behavioral difference yet). Field types `EnumEFormFieldType` TextField, Label (WPF FlowDocument rich text), DateField, CheckBox, RadioButtons, SigBox, PageBreak, MedicationList (JSON `EFormMedListLayout`/`EFormMed`).
- Behavior: `DbLink` ties a field to a database field (list in `EFormFieldsAvailable`; same strings as sheets; special `allergy:<name>`, `problem:<name>`, `allergiesNone`, `allergiesOther`, `medsOther`, `problemsOther` links); `PickListVis` (shown) vs `PickListDb` (stored, 1:1), conditional visibility (`ConditionalParent` label + `ConditionalValue`), width as px or percent, horizontal stacking, wrap, font scale 50-300, border style `EnumEFormBorder` None/3D, label alignment `EnumEFormLabelAlign` TopLeft/LeftLeft/Right, space below / to the right, required, locked (consent text), reportable name, bold labels option, max width 50-1000 (default 450), internal templates (`EnumEFormInternalType`: patient registration, medical history, consent, dental history, HIPAA ...), language translation.
- Statuses `EnumEFormStatus`: None=0 (staff filling), ShowInEClipboard=1, Filled=2, Imported=3, UnmatchedToPatient=4.
- Import (`EFormImport`, prior to the UI import form `FormSheetImport`): maps fields to patient columns, insurance, allergies (hide/inactivate on "None"), medications, problems; "Other" free-text entries create/attach to an "Other" def; rules table `eformimportrule` (`FieldName` global when empty, `Situation` enum `EnumEFormImportSituation`, `Action` enum `EnumEFormImportAction`).
- Save to image category (`SaveImageCategory`) generates PDF at import.

### 9.3 Actors
Office staff (design, send, review, import), patient (kiosk/tablet/web/patient portal), provider (sign consent, exam sheets, restricted signature fields).

### 9.4 Key flows

**Capture an intake form (EForm via eClipboard)**
1. Appointment check-in (or staff action) creates `eform` rows from the configured eClipboard `eformdef` list with `Status=ShowInEClipboard`, respecting `RevID` and prefill rules.
2. Patient fills on tablet: DB-linked fields are prefilled from patient data (EFormFiller.FillFields); the form enforces required, conditional visibility; patient signs `SigBox`.
3. Submit -> `Status=Filled`; if patient not matched (web) `UnmatchedToPatient`.
4. Staff review in "Patient Forms" list; Import runs `EFormImport` with import rules: for each DbLink field, apply per-field rule if present else global rule for the situation (e.g., original blank -> new value: auto import; original not blank, value changed -> prompt; etc.) (rule enums defined as Situation 0-3, Action 0-3; semantic names not read).
5. Import writes patient demographics, insurance, allergies, meds, problems; `Status=Imported`; optional PDF saved to the images category (`SaveImageCategory`).

**Fill and print a sheet (e.g., consent)**
1. Toolbar Consent (custom sheet defs of type Consent) -> `SheetDefs` list -> `Sheets.CreateSheetFromSheetDef(def, patNum)` -> `SheetFiller` -> `FormSheetFillEdit`.
2. Patient signs on pad; save inserts `sheet` + `sheetfield` rows; `DateTimeSheet` appears in the chart progress notes ("Sheets" filter) and optionally saves a PDF to Images (`AutoCheckSaveImage` + `AutoCheckSaveImageDocCategory`).
3. Later edits update `DateTSheetEdited` and warn if someone else edited.

**Rx sheet / referral letter / lab slip** - same engine with the appropriate parameters; referral letters/slips store the PDF to Images (`Sheet.DocNum`).

### 9.5 Entities
`sheet`: `SheetNum`, `SheetType`, `PatNum`, `DateTimeSheet`, `FontSize`, `FontName`, `Width`, `Height` (pixels per page, 100 per inch), `IsLandscape`, `InternalNote`, `Description`, `ShowInTerminal` (byte), `IsWebForm`, `IsMultiPage`, `IsDeleted`, `SheetDefNum` (0 for internal/pre-17.2), `DocNum`, `ClinicNum`, `DateTSheetEdited`, `HasMobileLayout`, `RevID`, `WebFormSheetID`. Non-DB: `Parameters`, `SheetFields`.
`sheetfield`: `SheetFieldNum`, `SheetNum`, `FieldType`, `FieldName` (semantics depend on type: db column name, `table.Column`, lowercase non-db name, image file name under `AtoZ/SheetImages`, parameter name), `FieldValue` (e.g., SigBox "0|1"+signature; Drawing points; ComboBox "chosen;opt1|opt2"; PatImage DocNum or "MountNum:####"; ScreenChart "0;S,P,N;..." where first digit 0=permanent 1=primary; InputField with autonote "AutoNoteNum:###"), `FontSize`, `FontName`, `FontIsBold`, `XPos`, `YPos`, `Width`, `Height`, `GrowthBehavior`, `RadioButtonValue`, `RadioButtonGroup`, `IsRequired`, `TabOrder`, `ReportableName`, `TextAlign`, `IsLocked`, `ItemColor`, `DateTimeSig`, `TabOrderMobile`, `UiLabelMobile`, `UiLabelMobileRadioButton`, `SheetFieldDefNum`, `CanElectronicallySign`, `IsSigProvRestricted`.
`sheetdef`: `SheetDefNum`, `Description`, `SheetType`, `FontSize`, `FontName`, `Width`, `Height`, `IsLandscape`, `PageCount`, `IsMultiPage`, `BypassGlobalLock`, `HasMobileLayout`, `DateTCreated`, `RevID` (bumped on field add/delete/static text change/translation), `AutoCheckSaveImage`, `AutoCheckSaveImageDocCategory`. `sheetfielddef`: mirror of sheetfield plus `ImageData` (base64, upload only), `IsPaymentOption`, `LayoutMode` enum `SheetFieldLayoutMode` (Chart module ecw/medical), `Language`. `sheetdef` defaults per type and clinic (`SheetDefs.GetSheetsDefault(type, clinicNum)`).
`eform`: `EFormNum`, `FormType`, `PatNum`, `DateTimeShown`, `Description`, `DateTEdited`, `MaxWidth`, `EFormDefNum`, `Status`, `RevID`, `ShowLabelsBold`, `SpaceBelowEachField`, `SpaceToRightEachField` (-1 = default), `SaveImageCategory`. `eformfield`: `EFormFieldNum`, `EFormNum`, `PatNum`, `FieldType`, `DbLink`, `ValueLabel`, `ValueString`, `ItemOrder`, `PickListVis`, `PickListDb`, `IsHorizStacking`, `IsTextWrap`, `Width`, `IsWidthPercentage`, `FontScale`, `IsRequired`, `ConditionalParent`, `ConditionalValue`, `LabelAlign`, `SpaceBelow`, `ReportableName`, `IsLocked`, `Border`. `eformdef`/`eformfielddef` as above minus patient data. `eformimportrule`.
`sheetparameter` is not a table; parameters travel as `SheetParameter` objects and persist as `Parameter`-type sheetfields.
Others that store form text: `quickpastenote` expansions inside sheet text boxes; `autonote` inside InputFields.

### 9.6 Integrations
eClipboard (tablet/kiosk), Web Forms service (HQ-hosted, patient web fill), Patient Portal, PDF generation (MigraDoc/PdfSharp), Images (autosave), Automation (ShowExamSheet, ShowConsentForm, PrintPatientLetter, PrintReferralLetter, PrintRxInstruction, `NeedsSheet` condition), Statements/ERA (other domains), Topaz signature pads, OCR/none.

### 9.7 Rebuild priority
- MVP: simple form engine for consents and patient intake (EForms-style dynamic layout is the better modern target) with DB import into patient/medical lists, signature capture, PDF to images.
- Phase 2: sheet designer with fixed layout for letters/Rx/referral/lab slips/statements; multi-language; kiosk/tablet (eClipboard-like) workflow; web forms.
- Later: Chart-as-sheet (eCW), ERA sheets, patient dashboards, ScreenChart/Special fields.

---

## 10. Code systems and CDT

### 10.1 Purpose
Standardized procedure and diagnosis code vocabularies used by claims, EHR and the clinical UI.

### 10.2 Features
- CDT (ADA) codes are shipped inside the program (`CDT.Class1.GetADAcodes()` returns the dictionary: code, abbreviation, description; `GetProcedureCodeSettings()` returns default settings per common code: treat area, no-bill, prosth, hygiene, paint type, category, time pattern, abbreviation, radiology). `ProcedureCodes.GetADAcodes()` merges them; codes seeded in `procedurecode` with category "Never Used" when no default settings exist. Composite posterior substitutions seeded (D2391 -> D2140, D2392 -> D2150, D2393 -> D2160, D2394 -> D2161, `SubstOnlyIf=Always`). CDT is licensed material: descriptions must be reset to official wording (`ResetADAdescriptionsAndAbbrs`); updates arrive through program updates (CodeSystem note "CDT codes distributed via program updates").
- Procedure code setup: add/edit codes (`FormProcCodeEdit`, `FormProcCodeNew`, `FormProcCodes2` list/search with sort and hidden toggle prefs `ProcCodeListSortOrder`, `ProcCodeListShowHidden`), categories (DefCat ProcCodeCats; hidden categories block chart add/complete), fee schedule maintenance, treatment areas auto-set for ADA codes (`SetTreatAreasForADACodes`), quick-add lists (`ResetApptProcsQuickAdd` seeds DefCat ApptProcsQuickAdd with exam, polishing, scaling, fluoride, sealant, pano, PAs, BWs, OHI etc.; Canadian variant), "TCodes" temp code clearing, eService billing codes (`ListEServiceProcCodes` map eServiceCode to procedure codes), code ranges with commas/dashes (`IsCodeInRange`, `ValidateProcedureCodeEntry`), `GetCodeNumsForProcCodes`.
- Other code system tables (imported on demand through the code system importer in FormCodeSystems): `icd9` (ICD9Num, ICD9Code, Description), `icd10` (`Icd10Code` with dots, `Description`, `IsCode` "0" header not billable / "1" valid), `snomed` (`SnomedCode` concept ID, `Description` fully specified name only), `cpt` (`CptCode`, `Description`, `VersionIDs` list of imported years; license purchase from AMA), `hcpcs`, `loinc`, `cvx`, `rxnorm`, `ehrcode` (curated value sets). `codesystem` tracks `CodeSystemName`, `VersionCur`, `VersionAvail`, `HL7OID` (e.g., 2.16.840.1.113883.6.13), `Note`.
- `DiseaseDef` copies ICD9/ICD10/SNOMED codes by string FK (SNOMED "Codes in use are copied into the DiseaseDef table").

### 10.3 Actors
Practice admin / office manager (setup), billing.

### 10.4 Key flow: add or import procedure codes
1. Setup > Procedure Codes; new code needs unique `ProcCode`, category, treat area, abbreviation/description, time pattern; optional note/claim note, substitution code, paint type, etc.
2. Program update inserts new CDT year codes (Convert DB script) and a "CodeSystem version" bump; offices reset descriptions via the "Reset" button (license requirement).
3. Fee schedules need fees entered per new code (fee domain).
4. Validation on removal: codes in use cannot be deleted (use hide via category). `ProcedureCodes.ClearFkey` is used for merge-like cleanup.

### 10.5 Entities
`procedurecode` (above), `codegroup`, `codesystem`, `icd9`, `icd10`, `snomed`, `cpt`, `hcpcs`, `loinc`, `cvx`, `rxnorm` tables; `substitutionlink` (plan-specific substitution overrides: plan, code, option); `proccodenote` (above).
Note that `ProcedureCodes` also stores non-dental codes (medical CPT/HCPCS-style codes can be entered as procedure codes, `MedicalCode` links proc to a medical equivalent used for medical claims).

### 10.6 Integrations
Claims (ADA 2019 form fields, 837D/837P/837I), Fee schedules, Insurance benefit categories (codes mapped to coverage categories), EHR code sets, HL7 OIDs, Avalara tax codes.

### 10.7 Rebuild priority
- MVP: procedure code table with treat area, paint type, notes, categories; seed with CDT list the team is licensed to use; ADA license obligations; code ranges.
- Phase 2: ICD-10 and SNOMED lookup tables, CPT/HCPCS for medical billing, code groups, substitution rules.
- Later: LOINC/CVX/RxNorm import tools.

---

## 11. Clinical notes, signatures, Quick Paste, AutoNote (cross-cutting)

### 11.1 Purpose
Fast, auditable clinical documentation.

### 11.2 Features and rules
- **Note immutability**: procedure notes append-only (`procnote`); ortho chart rows signed per row; document and sheet signatures bound to content hash.
- **Signature scheme (shared)**: key data (varies by object: proc note+UserNum; TP note+date+proc descriptions+patient amounts; document file bytes hash; sheet field list) -> hash -> symmetric key (AES-128, zero IV) -> encrypt UTF-8 text "x,y;x,y;0,0" (OD) or Topaz-format -> base64 stored; verification re-derives the key and decrypts; if content changed the signature cannot be rendered. Signature box is 331 x 79 for TP; scaled points. Alerts when a signature is cleared by another user (`AlertType.SignatureCleared`).
- **AutoNotes**: pick an autonote template in a note text box; prompts (`autonotecontrol`) of type Text, OneResponse (combo), MultiResponse (checklist) are presented; results substitute into the template. Autonote stored as `[[Name]]` placeholders in default procedure notes; `ProcPromptForAutoNote` false strips them on chart add/complete. Export/import as JSON; categories via DefCat AutoNoteCats.
- **Quick Paste**: category + note list; `?abbr` in any supported text box expands; categories can be default for specific note types (Procedure, Appointment, CommLog, Adjustment, Claim, Email, InsPlan, Letter, MedicalSummary, ServiceNotes, MedicalHistory, MedicationEdit, MedicationPat, PatAddressNote, ...). Setup by `FormQuickPaste*` (not read).
- **Default notes by provider**: `proccodenote`.
- **Chart text box helper (`ODtextBox`)**: spell check, autonote prompt launch (regex `\[Prompt:"[a-zA-Z_0-9 ]+"\]`), quick paste.
- **Topaz**: hardware signature pad; `SigIsTopaz` stored per signature and format differs; Topaz library is Windows-specific, rebuild should support only on-screen/touch/stylus capture unless legacy data must be rendered.

### 11.3 Rebuild priority
- MVP: append-only notes, on-screen signature with content-bound hash (use modern approach: store hash and stroke data separately).
- Phase 2: AutoNote prompts, Quick Paste, default notes by provider, signature-cleared alerts.
- Later: Topaz.

---

## 12. Screenings (public health)

### 12.1 Purpose
Run school-based or community dental screenings and optionally link results to patients; Basic Screening Survey compliant.

### 12.2 Features
`ScreenGroup` (a screening event: classroom/school/date/provider/place) contains `Screen` rows (one child per row, ordered within group) and `ScreenPat` rows (pre-registered student list linked to `patient` for consent/permission and to a sheet). Exam sheet (`SheetTypeEnum.Screening`, `ScreenChart` field type with per-tooth surface codes) can be attached.

### 12.3 Actors
Public health hygienists/screeners.

### 12.4 Key flow
1. Create screen group (date, county, grade school/site, provider name required, optional provider FK, place of service, sheet def).
2. Add students (`screenpat`, `PatScreenPerm` enum records permission), enter results per student (`screen`: gender, race, grade, age, urgency, caries/sealant yes-no-unknown flags) or fill the screening sheet.
3. Optionally create patients/procs (sealants/fluoride) from screening results (procs created via `CreateProcForPat`, surfaces specific for screening sealants).

### 12.5 Entities
`screengroup`: `ScreenGroupNum`, `Description`, `SGDate`, `ProvName` (required), `ProvNum`, `PlaceService` (enum `PlaceOfService`), `County`, `GradeSchool` (FK site description), `SheetDefNum`.
`screen`: `ScreenNum`, `Gender`, `RaceOld`, `GradeLevel` (`PatientGrade`), `Age` byte, `Urgency` (`TreatmentUrgency`), `HasCaries`, `NeedsSealants`, `CariesExperience`, `EarlyChildCaries`, `ExistingSealants`, `MissingAllTeeth` (all enum `YN`), `Birthdate`, `ScreenGroupNum`, `ScreenGroupOrder`, `Comments`, `ScreenPatNum`, `SheetNum`.
`screenpat`: `ScreenPatNum`, `PatNum`, `ScreenGroupNum`, `SheetNum` (legacy, never used), `PatScreenPerm`.

### 12.6 Rebuild priority
Later (specialized). Defer unless targeting public health.

---

## 13. Dental school features (summary only)

`schoolclass` (GradYear, Descript), `schoolcourse` (CourseID, Descript), `reqneeded` (requirements per course and class), `reqstudent` (completed requirements: student ProvNum, appointment, patient, instructor, date), `evaluationdef`/`evaluationcriteriondef` (templates), `evaluation` (instructor and student provider, course, title, date, grading scale, overall grade computed as nearest scale item of averaged criterion numbers), `evaluationcriterion`, `gradingscale`/`gradingscaleitem`. Students are providers; procedures require instructor sign-off via `EnumPermType.AdminDentalEvaluations` and student/instructor rules in appointment and procedure forms. Student-instructor requirement tracking appears in appointments and chart. Entirely optional; defer unless dental education is a target market.

---

## 14. Rebuild priority summary

| Area | Priority | One-line reason |
|---|---|---|
| procedurelog + status machine + procnote | MVP | Core of every workflow and billing |
| Procedure codes (CDT seed), treat areas, paint types | MVP | Needed to chart anything |
| Chart module: add flow, progress notes grid, filters | MVP | Main clinical UI |
| Tooth model (universal numbering, surfaces) + 2D chart (missing/primary/paint) | MVP | Every clinical object keys off teeth |
| Treatment plan (Active/Inactive attach, saved snapshot, print) | MVP | Core to case acceptance and production |
| Fee + estimate hooks at proc creation/status changes | MVP | Billing correctness |
| Medical lists (problems, allergies, meds) + alerts | MVP | Patient safety |
| Rx (manual) | MVP | Daily need |
| Documents/Images (import, categories, view, storage abstraction) | MVP | Daily need, legal records |
| Intake and consent forms (EForm-like) + signature | MVP | Front desk workflow |
| Group notes, procedure buttons/quick buttons | MVP | Productivity |
| Perio charting | Phase 2 | Hygiene core but separable |
| AutoCode, AutoNote, Quick Paste, ProcCodeNote | Phase 2 | Productivity, depends on MVP |
| Multi-visit / In Process | Phase 2 | Depends on claims being built |
| Locking/invalidate | Phase 2 | Compliance feature |
| TP signature, discounts, preauth, planned appts | Phase 2 | Valuable but layered |
| Mounts, DICOM windowing, annotations, TWAIN | Phase 2 | Radiograph-heavy offices |
| Sheets designer (fixed layout) | Phase 2 | Letters, Rx, referral, lab slips, statements |
| Ortho (chart, hardware, case, schedule, auto-claims) | Phase 2 | Only for ortho segment but deep |
| Lab cases | Phase 2 | Moderate use |
| eRx integration | Phase 2 | Regulatory convenience |
| Vitals, immunizations, family health | Phase 2 | Medical practices / EHR |
| EHR/CQM/CCD/CDS | Later | Certification-driven |
| Pearl/XVWeb/Dropbox/SFTP, vendor bridges | Later | Integrations by demand |
| Dental school, screenings | Later | Niche |
| 3D tooth chart, Topaz | Later | Hardware/rendering specifics |
| Automation (triggers) | Phase 2 | Glue; implement a small trigger set first (ProcedureComplete, ApptBreak) |

---

## 15. Open questions / gotchas for rebuild

1. **No physical delete for procedures.** Everything (reports, sync, audit) assumes `ProcStatus=D` rows persist. Foreign keys from claimproc, adjustment, paysplit, payplancharge must keep working; "delete" also deletes claimprocs and adjustments.
2. **Pre-insert as deleted during procedure entry.** When the edit window is required, the proc is inserted with status D to block concurrent scheduling, then flipped. Re-implement with a draft/pending concept to avoid orphaned D rows; cancel must clean up.
3. **`Procedures.Update` has hidden side effects** (adjustment creation/deletion, payplan updates, prepayment transfers, multivisit mirror, note rows, AvaTax). The code comments admit this is a bad pattern; a rebuild should model these as explicit domain events on status change but preserve behavior, especially: C->non-C deletes all adjustments for the proc, TP->C triggers discount and prepayment transfers.
4. **Discount semantics**: `procedurelog.Discount` is a dollar amount meaningful for TP; it is *not* an accurate historical value for completed procedures (adjustment is the record). `DiscountPlanAmt` is separate.
5. **ProcDate vs DateTP vs DateEntryC vs DateComplete**: four dates with different meanings (see 1.5.1). Permission checks use `GetDateForPermCheck` (not verified exactly which date it chooses). `DateComplete` rules are oddly specific (cleared only if it was today).
6. **EC status is overloaded**: existing-current-provider history and also the status of group notes (`~GRP~`). Sorting puts EC after C intentionally. Locked group notes are EC or D.
7. **Single procedure status enum value 8 (TPi)** is derived/maintained by `AuditPlans`; do not let users set it directly. Plans with no procs may still exist.
8. **No "accepted" TP status.** If the target product needs case-acceptance analytics, design an explicit status; do not assume parity.
9. **Saved TP snapshot stores display text** (tooth already in the office nomenclature, surf already localized) not codes; later changes to numbering nomenclature will not update old saved plans.
10. **Tooth numbering**: DB always universal; Canadian supernumerary uses 51 placeholder for tooth 99; `ToothRange` excludes supernumerary; `ToothInitial` excludes supernumerary; perio supports only 1-32. Surface letter rules differ by country (US F vs Canada V; "V" fifth surface "5" in Canada) and by tooth type (O vs I, B vs F).
11. **Procedure fee changes for completed procedures**: `GetProcFee` returns the stored fee for completed procs dated before today; completed-today procs can be re-priced when edited/rescheduled.
12. **Estimate engine coupling**: ComputeEstimates needs loop lists to be correct for TP order (annual max/deductible running totals). TP list order is priority then tooth then code; wrong ordering changes estimates.
13. **Signatures**: cryptography is homegrown (MD5-derived AES key, zero IV, Rijndael) and keyed on content; not suitable for modern legal non-repudiation. Decide whether to preserve readability of migrated signatures (needs the same algorithm) or store hash + strokes with a modern signature service. Topaz signatures are a different byte format.
14. **Procedure notes concurrency**: pref `ProcNoteConcurrencyMerge` and multiple workstations editing; consider optimistic concurrency with merge.
15. **Permission matrix is large and date-aware** (many permissions have "days back" limits). The chart code calls `Security.IsAuthorized(perm, date)` extensively; plan the permission service before building clinical forms.
16. **Image storage modes**: AtoZ is a shared network folder with per-patient folder names derived from the patient name (privacy and rename issues: folder is stored in `patient.ImageFolder` once created). A rebuild should use object storage keyed by document id. DB-stored images (`RawBase64`) are legacy.
17. **Document vs MountItem**: documents with `MountItemNum != 0` are hidden from the tree and only visible via the mount. Mount layout is immutable; the image slot is re-targetable.
18. **Pearl** annotations are stored as `imagedraw` rows with `FontSize=0` and an external vendor layer; deleting annotations has dedicated UI and avoids re-send logic.
19. **Sheets vs EForms duplication**: two form engines co-exist; import logic is duplicated and the code states "any changes should be duplicated in EFormFiller and EFormFieldsAvailable". Choose one engine in the rebuild; EForms are the stated future direction but sheets are still required for printed documents (Rx, statements, TP, referral, lab slips).
20. **Rx**: `rxpat` is a copy of `rxdef` (not a reference); controlled substances need a procedure link and `DaysOfSupply`; `RxSendStatus.InElectQueue` was proof-of-concept only; eRx GUID sentinel prefixes control sync behavior; `rxpat.IsErxOld` preserves pre-15.4 reports.
21. **Medication master vs patient meds**: `medicationpat.MedicationNum=0` means imported or free-text; `RxCui` is copied from medication at save time; query on `medicationpat.RxCui`, not `medication.RxCui` (per column comment).
22. **Automations** run only on client events through `AutomationL.Trigger(...)` (UI-side); server-side/API-created procedures may not fire them. Decide where triggers live.
23. **Cache invalidation**: many clinical lists (proc codes, autocodes, defs, proc code notes, proc multi visits) are client caches refreshed by `Signalods`/`InvalidType`. A multi-user rebuild needs equivalent push invalidation.
24. **Canadian support** is woven in (lab fees via `ProcNumLab`, `CanadianTypeCodes`, FDI, sextant 03-08, V surface, CDHA codes, CAN time units on codes). Decide early whether in scope.
25. **Dental school and public health** features piggyback on providers (students are providers), sheets (`Screening`), and appointments; they are optional modules.
26. **Not verified in this pass**: exact `IsInProcess` computation rules (`IsGroupInProcess`), `LabCases.Delete` guards, quick paste UI details, `ProcButtonQuick` panel persistence, exact `GetDateForPermCheck`, EFormImport rule situation/action semantics, full EHR table list, SheetFiller field catalog, and the tooth grid defs. These should be re-read from `OpenDentBusiness/Data Interface/ProcMultiVisits.cs`, `LabCases.cs`, `EForms/EFormImport.cs`, `SheetFramework/SheetFieldsAvailable.cs` before implementation.
