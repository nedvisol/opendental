# 02 - Scheduling, Recall and Scheduling-Driven Patient Communication

Source: Open Dental 24.3 (`/home/user/opendental`). Primary code: `OpenDentBusiness/TableTypes/*.cs`, `OpenDentBusiness/Data Interface/{Appointments,Schedules,Recalls,Operatories,AppointmentTypes,AppointmentRules,ApptReminderRules,Reactivations,ConfirmationRequests,AsapComms,...}.cs`, `OpenDentBusiness/WebTypes/WebSched/TimeSlot/TimeSlots.cs`, `OpenDentBusiness/WebTypes/AutoComm/*`, `OpenDental/Main Modules/ControlAppt.cs`, `OpenDental/Logic/AppointmentL.cs`, `OpenDental/Forms/Form{Appt*,Recall*,ASAP,Unsched*,Confirm*,Schedule*,Reactivation*,WebSched*}.cs`.

Conventions: "Pref" = row in the `preference` table (PrefName enum in `TableTypes/Pref.cs`). "Def" = row in `definition` (category = `DefCat.*`), the generic user-editable lookup table owned by another domain. "DateT" = datetime, "Date" = date. All PK columns are `bigint` auto-increment (`long`). Tables that carry `DateTStamp` use MySQL `ON UPDATE CURRENT_TIMESTAMP` and are the basis for multi-workstation sync (`Signalod`).

---

## 0. Domain summary

This domain is the operational heart of the practice: a multi-operatory (chair) day-view/week-view schedule where appointments are blocks of time on an operatory column, backed by provider/employee schedules and blockouts that define when/where scheduling is permitted. Around that sits the patient-flow machinery that fills the schedule:

* **Appointment lists** - Unscheduled list (UnschedList + Broken), Planned appointment tracker (treatment-planned "next visits"), ASAP list (priority-flagged appointments/recalls that can be pulled forward), Pinboard (drag-and-drop staging area), Confirmation list, Waiting room.
* **Recall** - automatically computed per-patient due dates (prophy/perio/other types) driven by completed "trigger" procedures, a recall list for outreach, and recall-appointment creation. **Reactivation** is the lapsed-patient equivalent.
* **Automated communication** - appointment reminders, confirmations (two-way SMS/email), thank-yous, arrival instructions, birthday, general messages, Web Sched recall invitations, ASAP "a slot opened" offers. Delivery runs in a background "eConnector" service that talks to Open Dental HQ (SMS gateway + hosted patient-facing web pages); the open-source repo contains the data model, rule definitions and tag templates, not the HQ side.
* **Self-booking (Web Sched)** - patients book recall, new-patient, existing-patient and ASAP slots through hosted pages; slot discovery logic is in `TimeSlots.cs` and is fully reproducible.
* **Audit/comms** - `commlog` rows, `histappointment` snapshots, opt-out and excluded-date tables.

Key architectural facts a rebuild must preserve:
1. **Appointment length is encoded as a character string** (`appointment.Pattern`), 1 char = 5 minutes, `X` = provider (doctor/hyg) busy time, `/` = assistant-only time. Max sensible ~39 chars when auto-built from procedure time patterns.
2. **Schedules and blockouts are separate objects from appointments.** `schedule` rows (type Provider/Employee/Blockout/Practice/WebSchedASAP) define availability; appointments are independent and may legally be placed outside schedules. Conflict logic is largely *warning-based* and governed by prefs (`ApptsAllowOverlap`, blockout `NoSchedule` flag, `AppointmentRule`).
3. **Recall rows are derived data** - recomputed ("Recalls.Synch") from completed procedures matched through `recalltrigger`; user-entered `DateDue` overrides survive recomputation.
4. **Status is spread across several fields**: `AptStatus` (lifecycle), `Confirmed` (Def FK, user-configurable confirmation/check-in states), `Priority` (ASAP flag), `UnschedStatus` (Def FK reason for unscheduled list), plus timestamps `DateTimeArrived/Seated/Dismissed`.
5. **Auto-comm sending is asynchronous and idempotent**: every send creates a `*Sent` row keyed by (appointment, rule, original appointment datetime) so a re-schedule can trigger a re-send but a repeat run cannot duplicate.

---

## 1. Appointments module (calendar, appointment lifecycle)

### 1.1 Purpose
Display, create, move, resize, complete, break, delete and annotate appointments across operatories for a day or week; host the Pinboard, appointment lists and appointment search.

### 1.2 Features / capabilities
* Day view (columns = operatories or providers per the selected ApptView) and Week view (`ApptModuleDefaultToWeek`, `ApptWeekViewStartDay`). Mini-calendar plus +/-1 day/week/month, +3/4/6 month jump buttons ("make recall" shortcuts).
* Time grid increments 5/10/15 minutes (`AppointmentTimeIncrement`; the DB always stores patterns in 5-minute units, conversion functions in section 1.6). Scroll start, `ApptTimeScrollStart`, `IsScrollStartDynamic`.
* Provider bar (thin vertical strip left of each appointment) shows which time slices are provider time (`X`) vs assistant (`/`); `ProvBarText` is superimposed text (1 char per display increment).
* Appointment bubbles (hover) with `ApptBubbleDelay`, `AppointmentBubblesNoteLength`, can be disabled per view (`IsApptBubblesDisabled`).
* Drag/drop move, resize (right-click or drag bottom edge; permission `AppointmentResize`), drag to Pinboard, right-click context menu: Edit, Send to Pinboard, Copy to Pinboard (structure copy), Break, Delete, Unschedule, Mark ASAP, Set Complete, Text patient, Task/Job attach, Reschedule-to-new-op, "Update Op" etc.
* Check-in flow via the `Confirmed` Def: when the Def selected equals `AppointmentTimeArrivedTrigger` / `AppointmentTimeSeatedTrigger` / `AppointmentTimeDismissedTrigger`, the corresponding `DateTimeArrived/Seated/Dismissed` is stamped (FormApptEdit lines ~501-516).
* Patient notes ("post-it") placed on schedule: statuses `PtNote` / `PtNoteCompleted`; cannot be broken.
* Appointment fields (user-defined custom fields): `apptfielddef` + `apptfield`.
* Appointment types (colored, with default pattern and required procedure codes).
* Appointment search (find open slots by provider/ops/date range/time-of-day/before/after, `AppointmentSearchBehavior`: ProviderTime vs ProviderTimeOperatory), advanced search form `FormApptSearchAdvanced`.
* Print appointment card, label, day schedule (`ApptPrint*` prefs).
* Production for the day/ provider shown beneath the grid (`FillProduction`, `ApptModuleProductionUsesOps`, `ApptModuleAdjustmentsInProd`).
* Lab cases per day, patient reminders (task-based reminders), provider/employee schedule summary grids.
* Auto-refresh (`ApptAutoRefreshRange`, `ApptModuleRefreshesEveryMinute`) plus push invalidation via `Signalod` (`Signalods.SetInvalidAppt`).
* HL7 SIU messages on schedule (S12), modify (S14), cancel/break (S15) when an HL7 def is enabled; HIE queue entries.
* Audit trail per appointment (security log perms: AppointmentCreate/Edit/Move/Resize/Delete/CompleteEdit/CompleteDelete/ApptConfirmStatusEdit, `ViewAppointmentAuditTrail`).

### 1.3 Actors
Front-desk/scheduler (primary), dental assistant/hygienist (check-in, seat, complete), provider (views schedule), office manager (setup, blockouts, schedule templates), patient (indirectly via Web Sched), eConnector/automation (status changes via confirmation responses and web sched), API clients (appointment CRUD endpoints exist: `GetAppointmentsForApi`, `UpsertApptFromWeb`, `TryMoveApptWebHelper`).

### 1.4 Key flows

**A. Create a new appointment from the grid**
1. User double-clicks an empty cell in operatory column at time T (`contrApptPanel_ApptMainAreaDoubleClicked`). Must have a patient selected; patient status must be allowed (message: "Appointments cannot be scheduled for <status> patients" for non-active, e.g. deleted/archived/deceased/non-patient per `FormApptEdit` ~1402).
2. Permission `AppointmentCreate` checked; (T) must be a valid start (`HasValidStartTime`).
3. `Appointments.MakeNewAppointment(patient,aptDateTime,opNum,useApptDrawingSettings)` builds object: status `Scheduled`, `Op`, `AptDateTime`, ClinicNum from op/patient, default Pattern from `AppointmentWithoutProcsDefaultLength` (`GetApptTimePatternForNoProcs`; default `//////` = 30 min if unset), `TimeLocked` from `AppointmentTimeIsLocked`.
4. Provider assignment: `Schedules.GetAssignedProvNumForSpot` (see 4.5) fills `ProvNum` (non-secondary provider scheduled in that op at that time, else `operatory.ProvDentist`) and `ProvHyg` (secondary provider scheduled, else `operatory.ProvHygienist`); `IsHygiene` set if op is hygiene or only hyg assigned.
5. Appointment is inserted immediately (so it has an AptNum) and `FormApptEdit` opens. If the user cancels a new appointment, it is deleted.
6. In FormApptEdit the user picks procedures (attach TP procs, add from ProcButtons / quick-add Defs `ApptProcsQuickAdd`), appointment type, note, confirmation status, provider(s), assistant, op, pattern. Time pattern is auto-recomputed from attached procedure codes (see 1.6) unless `TimeLocked`.
7. On OK, `Appointments.ApptSaveHelper` runs: attaches/detaches procedure rows (`procedurelog.AptNum`, `PlannedAptNum`), recomputes `ProcDescript` (`SetProcDescript`), sets `InsPlan1/2` snapshot on completion, rewires planned appointment linkage (`NextAptNum`), creates per-visit procedures (`TryAddPerVisitProcCodesToAppt`), `ApptTypeMissingProcHelper` (adds required codes of the appointment type), writes SecurityLog (incl. confirmation status change as `ApptConfirmStatusEdit`), emits HL7, writes `histappointment` row, sends `Signalod`, and triggers `Recalls.SynchScheduledApptFull(patNum)`.
8. Validations on save: `ApptsRequireProc` (at least one proc), `AppointmentType.RequiredProcCodesNeeded` (None/AtLeastOne/All) via `AppointmentTypes.CheckRequiredProcsAttached`, `AppointmentRule` double-booking rules, blockout overlap, `ApptSchedEnforceSpecialty` (Block/Warn clinic/patient specialty mismatch), `InsChecksFrequency` insurance frequency conflicts (`ApptsCheckFrequency`), procedure completion permission when completing.

**B. Schedule from Pinboard (planned / unscheduled / ASAP / recall)**
1. Source items go to Pinboard: from Unscheduled list, Planned list, ASAP list, Recall list ("Schedule" button -> `FillAppointmentForRecall`), Family recall, patient chart planned appt, "Copy to pinboard" (`Appointments.CopyStructure` = new UnschedList appt copying PatNum, ProvNum, Pattern, Note, AppointmentTypeNum) or "Break -> pinboard".
2. Pinboard holds appointments with `AptStatus=UnschedList` and `AptDateTime=MinValue`; clearing the pinboard deletes such not-yet-placed appts (comment in `FillAppointmentForRecall`).
3. User may press Search (see 1.4 F) to jump to the first open slot, or drag the pinboard item onto a grid cell. `pinBoard_ApptMovedFromPinboard` -> `MoveAppointments` -> `TryMoveAppointment`.
4. Validation/adjustment in `TryMoveAppointment` (section 1.5), then:
   * If the item is a **Planned** appointment: `Appointments.SchedulePlannedApt` copies the planned row into a **new** `Scheduled` appointment (`NextAptNum = planned.AptNum`), copies apptfields, re-points TP procedures (`procedurelog.AptNum`), adds per-visit procs, moves lab cases. The planned appointment itself is retained (it shows as "scheduled" in tracker because another appt references it via `NextAptNum`).
   * If it is an **UnschedList** appointment: status -> `Scheduled`, `Op/AptDateTime` set, `UnschedStatus` cleared semantically, `Confirmed` reset to "unconfirmed" Def when `resetConfirmationStatus`.
   * Recall: `recall.DateScheduled` refreshed (`Recalls.SynchScheduledApptFull`).
5. `DateTimeAskedToArrive` recomputed if patient has `AskToArriveEarly` minutes.

**C. Move/reschedule a scheduled appointment**
1. Drag to new op/time. Permission `AppointmentMove`. If `BrokenApptRequiredOnMove` and appt is Scheduled, user must record a break (missed/cancelled) before moving (appointment edit/ControlAppt 4267+).
2. `TryMoveAppointment` determines provider for new spot; provider prompt behavior per `ApptModuleProviderPrompt` (`EnumApptProvPrompt`: 0 PromptDefaultYes, 1 PromptDefaultNo, 2 NoPromptChange, 3 NoPromptNoChange). If provider changes and appointment not TimeLocked and user has `AppointmentResize`, optionally recalculates pattern for new provider.
3. Overlap check (1.5), frequency conflicts, specialty rule.
4. Confirmation status reset to the "unconfirmed" Def (`Appointments.GetUnconfirmedStatus` = first Def of ApptConfirmed) so reminders/confirmations re-send (the Sent rows store original datetime).
5. `histappointment` row (action Changed), Signalod, ConfirmationRequests flagged for resend (`ConfirmationRequests.HandleConfirmationsApptChanged` deletes ConfirmationRequest rows by ShortGUID unless `DoNotResend`, telling HQ to terminate old ones).

**D. Break an appointment** (`ControlAppt.butBreak_Click` + `AppointmentL.BreakApptHelper`)
1. Preconditions: appt selected; permission AppointmentEdit (or AppointmentCompleteEdit if Complete); PtNote cannot be broken; if `BrokenApptAdjustment` pref true then `BrokenAppointmentAdjustmentType` must be configured.
2. If `BrokenApptProcedure` pref != None (0 None, 1 Missed -> D9986, 2 Cancelled -> D9987, 3 Both), `FormApptBreak` asks Missed vs Cancelled and destination: Unscheduled list / Pinboard / leave on Appt book / Delete (recall appts cannot go to unscheduled list when `UnscheduledListNoRecalls` - offers delete instead).
3. `Appointments.SetAptStatus(appt, Broken)`; broken appt shows with big X in the grid; SecurityLog AppointmentEdit/AppointmentCompleteEdit ("Broken from the Appts module"); HL7 S15; HIE queue.
4. Charting: if D9986/D9987 chosen, a **Complete** procedure row is created (provider = appt provider or procedurecode default prov, ProcDate today, ProcFee from fee schedule); `histappointment` entry action `Missed` or `Cancelled` instead of generic Changed (generic history suppressed).
5. Optional `BrokenApptAdjustment` creates an adjustment of type `BrokenAppointmentAdjustmentType` for the fee; `BrokenApptCommLog` creates a commlog; `BrokenApptCommLogNotAdjustment` creates commlog when no adjustment.
6. Recall sync (`DateScheduled` cleared), Signalod, optional HL7.

**E. Unschedule / delete**
* Unschedule (`SetApptUnschedHelper`): `AptStatus=UnschedList`, `Op=0` ("so this appointment does not stop an operatory from being hidden"), `AptDateTime` retained (used by unsched list date filters), `UnschedStatus` Def chosen. Pending CallbackRequested alerts cleared.
* Delete (`Appointments.Delete`): appointments table is `IsDeleteForbidden` in crud but method deletes via explicit SQL; it detaches procs (`AptNum=0`, `PlannedAptNum=0`), detaches lab cases, clears `NextAptNum` pointers, removes apptfields, sets `DateFirstVisit` rules for new patients, writes histappointment action Deleted. Empty-appointment cleanup when `ApptsRequireProc` (`GetApptsGoingToBeEmpty`, `DeleteEmptyAppts`).

**F. Appointment search (find open time)**
1. User enters date range, provider(s)/clinic/ops, before/after time, "after" pattern from appointment length. `DoSearch` -> `Appointments.GetApptSearchProviderScheduleForProvidersAndDate` builds per-provider per-day boolean arrays `IsProvAvailable[5-min slot]` from provider schedules minus existing appointments' `X` time.
2. With `AppointmentSearchBehavior=ProviderTimeOperatory`, op availability is also required.
3. Results list (up to a limit; "More" button); selecting a result jumps the calendar and positions the pinboard appt.

**G. Complete an appointment** (`ControlAppt.butComplete_Click`, `Appointments.CompleteClick`)
1. Not allowed for future-dated unless `ApptAllowFutureComplete`; empty (no procs) blocked unless `ApptAllowEmptyComplete`; needs `ProcComplCreate` permission; `ApptPreventChangesToCompleted` restricts later edits.
2. Sets TP procs to Complete (`removeCompletedProcs` option), `SetAptStatusComplete(appt,planNum1,planNum2)` stores insurance plan snapshot, then recall sync (`Recalls.Synch`) so due dates move forward, per-visit procs added, automation (ProcedureCode automation rules run), HL7/triggers; general-message auto-comm (`ApptGeneralMessageSent`) later keys off complete status.

### 1.5 Conflict / double-booking detection (code-level rules)
* **Same-operatory overlap** (`Appointments.IsSlotAvailable`, `TryAdjustAppointment_HasOverlap`): another appointment in same Op with `AptDateTime < newEnd AND AptDateTime + len(Pattern)*5min > newStart` and `AptStatus IN ListScheduledApptStatuses` (Scheduled, Complete, PtNote, PtNoteCompleted - verify in code; Broken/UnschedList/Planned excluded). Pref `ApptsAllowOverlap=true` skips appointment-vs-appointment overlap (only blockout overlap is then checked, with a warning `ShowAppointmentBlockoutMessage`).
* **TryAdjustAppointment**: on overlap, options (a) shorten pattern one char at a time down to 1 char (`canShortenPattern`), (b) try other visible ops left-to-right then right-to-left (`canChangeOp`), else report collision. (Note: the loop passes `appointment.Op` rather than `opNum` into `HasOverlap` in the loops - appears to be a bug in 24.3; a rebuild should test candidate op.)
* **Blockout overlap** (`CheckForBlockoutOverlap`, `GetBlockoutsOverlappingNoSchedule`): blockouts whose Def (DefCat.BlockoutTypes) `ItemValue` contains the "NS" (`BlockoutType.NoSchedule`) flag prevent scheduling (`Schedules.CanScheduleInBlockout`). Appointment types can list which blockout types they may be scheduled in (`AppointmentType.BlockoutTypes`, `ControlAppt.CanScheduleAppointmentTypeOnBlockoutType`).
* **Provider double booking** (`GetDoubleBookedCodes`): for the appt's provider (hyg if `IsHygiene` else ProvNum) compares only `X` slots of the new pattern to `X` slots of other same-day appts of same provider (ignores Broken and own AptNum); returns the proc codes on all colliding appts plus the new appt's codes. Then `AppointmentRules.IsBlocked(codes)`: if any code string falls within an enabled rule's `[CodeStart,CodeEnd]` (string compare) the booking is blocked with the rule description (`GetBlockedDescription`); else only a warning. This is how "no two hygiene exams at once" style rules work.
* **Slot validity vs schedule**: not hard-enforced; schedule only drives provider assignment and the search. Web Sched enforces it.
* **Specialty enforcement** (`ApptSchedEnforceSpecialty`: 0 DontEnforce, 1 Warn, 2 Block) - patient's specialty Def vs clinic specialty (`ClinicHasSpecialty`, `HasSpecialtyConflict`).
* **Insurance frequency** conflicts when `InsChecksFrequency` pref on.
* **Security hash**: `SecurityHash` = salted hash over `AptStatus, Confirmed, AptDateTime`; `IsAppointmentHashValid` flags tampering (only validated for appts after the hashing start date).

### 1.6 Time pattern and length encoding
* `Pattern`: string of `X` and `/`; length*5 = minutes (`Appointment.Length`); `EndTime = AptDateTime + Length`. Stored always in 5-minute granularity.
* `ConvertPatternTo5(p)`: expands each char 1x/2x/3x for display increment 5/10/15 (empty -> "/"). `ConvertPatternFrom5(p)`: samples every 1st/2nd/3rd char.
* Auto-build from procedures: each procedure's pattern comes from `ProcCodeNotes.GetTimePattern(provNum, codeNum)` (per-provider override) falling back to `procedurecode.ProcTime`; hygiene codes (`ProcedureCode.IsHygiene`) use `ProvHyg`, else `ProvNum`. `GetApptTimePatternFromProcPatterns`: concatenate the *middle* (trimmed of `/`) of every pattern = total provider time; keep the **max** leading `/` run and **max** trailing `/` run (trailing only if any `X`). Examples: `XX + X = XXX`; `/X/ + /X/ + /XX/ + /XX/ = /XXXXXX/`; `//XXX/ + /X/ = //XXXX/`. Result truncated to 39 chars. No procs -> default length pref.
* `PatternSecondary`: parallel pattern for secondary provider time, display only.
* `TimeLocked`: when true, add/remove procedures does not change the pattern.
* AppointmentType.Pattern (5-min), if blank pattern is computed dynamically from `CodeStr` comma list of proc codes via `CalculatePattern`.
* Recall pattern: `RecallType.TimePattern` (stored in user's increment; converted via `RecallTypes.ConvertTimePattern`) or `Recall.TimePatternOverride`.

### 1.7 Key data entities

**`appointment`** (PK AptNum; large table; `IsSynchable`; security-stamped = SecUserNumEntry/SecDateTEntry; DateTStamp auto)
| Column | Type | Meaning / FK |
|---|---|---|
| AptNum | long PK | |
| PatNum | long | FK patient |
| AptStatus | enum int | ApptStatus: 0 None, 1 Scheduled, 2 Complete, 3 UnschedList, 4 ASAP (deprecated 17.4, use Priority), 5 Broken, 6 Planned, 7 PtNote, 8 PtNoteCompleted |
| Pattern | string | 5-min X// pattern |
| Confirmed | long | FK definition (DefCat.ApptConfirmed); also holds arrived/in-chair/etc. states |
| TimeLocked | bool | do not auto-resize on proc changes |
| Op | long | FK operatory (0 when unscheduled) |
| Note | text | |
| ProvNum | long | FK provider (primary/dentist) |
| ProvHyg | long | FK provider, optional hygienist |
| AptDateTime | DateT | start (kept even for UnschedList/Broken) |
| NextAptNum | long | FK appointment: on a scheduled appt, the Planned appt it was derived from (better name PlannedAptNum) |
| UnschedStatus | long | FK definition (DefCat.RecallUnschedStatus), unsched/planned reason |
| IsNewPatient | bool | first visit at the office |
| ProcDescript | text | one-line summary of procs (regenerated) |
| Assistant | long | FK employee |
| ClinicNum | long | FK clinic (0=none) |
| IsHygiene | bool | which provider "owns" time for double-booking; may be false even for hyg appts if office wants dentist color |
| DateTStamp | ts | auto |
| DateTimeArrived / DateTimeSeated / DateTimeDismissed | DateT | check-in timestamps |
| InsPlan1 / InsPlan2 | long | FK insplan, snapshot at set-complete |
| DateTimeAskedToArrive | DateT | |
| ProcsColored | text (XML) | colored proc list for display (ProcApptColor) |
| ColorOverride | int ARGB | not DB-synced via crud; appointment type color or manual |
| AppointmentTypeNum | long | FK appointmenttype |
| SecUserNumEntry / SecDateTEntry | long / DateT | |
| Priority | enum | ApptPriority: 0 Normal, 1 ASAP |
| ProvBarText | string | |
| PatternSecondary | string | |
| SecurityHash | string | |
| ItemOrderPlanned | int | 1-based order of a patient's planned appts (replaced deprecated `plannedappt` table) |

Status semantics: Scheduled shows in grid; Complete greyed; UnschedList only in Unscheduled list (Op=0); Broken shows with X in grid on its date AND (optionally) in unscheduled list when "include broken" filter is on; Planned appears only in Chart module/planned tracker (never in the grid; "scheduled" when some other appt has `NextAptNum`=its AptNum); PtNote(+Completed) are post-it notes.

**`histappointment`** - Full copy of every appointment column (any new appointment column must also be added here) plus: `HistApptNum`, `HistUserNum` (FK userod), `HistDateTStamp`, `HistApptAction` (HistAppointmentAction: 0 Created, 1 Changed, 2 Missed, 3 Cancelled, 4 Deleted), `ApptSource` (EServiceTypes - which eService created/changed it, e.g. WebSched). Written by `HistAppointments.CreateHistoryEntry` on create, change, break (missed/cancelled), delete. Used for broken-appointment reports and audit.

**`appointmenttype`**: AppointmentTypeNum, AppointmentTypeName, AppointmentTypeColor (int ARGB), ItemOrder, IsHidden, Pattern (5-min; blank = compute from CodeStr), CodeStr (comma list of ProcCodes to attach), CodeStrRequired (codes that must be attached), RequiredProcCodesNeeded (enum EnumRequiredProcCodesNeeded: 0 None, 1 AtLeastOne, 2 All), BlockoutTypes (comma list of blockout Def nums in which this type may be scheduled). Changing type color back-fills future appts' `ColorOverride` (`UpdateFutureApptColorForApptType`). Prefs `AppointmentTypeShowPrompt` / `AppointmentTypeShowWarning` control prompting on new appt / on proc detach. Also linked from `DefLink` to Web Sched new-patient appointment types.

**`appointmentrule`**: AppointmentRuleNum, RuleDesc, CodeStart, CodeEnd (procedure code range, string-compared), IsEnabled. Semantics = "procedures in this range may not be double-booked with each other".

**`apptfielddef`**: ApptFieldDefNum, FieldName (unique), FieldType (ApptFieldType 0 Text, 1 PickList), PickList (CRLF separated, 4000 chars), ItemOrder. **`apptfield`**: ApptFieldNum, AptNum, FieldName, FieldValue.

**`procapptcolor`**: ProcApptColorNum, CodeRange ("D1000-D1999,D2140" no spaces), ShowPreviousDate (append last completed date to display), ColorText (ARGB). `ProcApptColors.GetMatch(procCode)` colors procedure text inside appointment bubbles (`ProcsColored` display element).

### 1.8 Integrations
HL7 (SIU S12/S14/S15 on `hl7msg` table), HIE queue, Podium (reads security log text "Set Complete"), eCW appointment send (`EcwAppointmentRevise`), API (appointments CRUD, ASAP list, web sched appointments), Mobile web (`UpsertApptFromWeb`, `GetMobileBitmap` of day view), Tasks/Jobs attach to appointments (`TasksForApptAllowMultiple`), Insurance frequency check module, Fee schedule for broken-proc charting, Lab cases, Clinical Decision Support not involved.

### 1.9 Rebuild priority
* **MVP**: appointment CRUD, status model, pattern encoding, operatory grid day view, drag/drop, overlap checks (+`ApptsAllowOverlap`), provider auto-assign from schedule, break/unschedule/delete/complete with history, pinboard, Confirmed Def, check-in timestamps, security permissions. Reason: core daily workflow, everything else depends on it.
* **Phase 2**: week view, appointment types, appointment rules, ApptFields, proc colors, appointment search, planned appt scheduling, custom views, auditing UI, per-visit procs, frequency/specialty checks, print cards.
* **Later**: HL7/HIE, mobile web bitmap, eCW, ortho-schedule integration, plugin hooks (`Plugins.HookAddCode` are scattered through code), dental-school fields.

---

## 2. Operatories

### 2.1 Purpose
Physical chairs/rooms that appointments occupy; columns in the schedule; link to default providers and eServices eligibility.

### 2.2 Features
* Ordered list (`ItemOrder`), hide (`IsHidden`) without deleting, abbreviation for narrow columns, per-clinic ownership.
* Default dentist (`ProvDentist`) and hygienist (`ProvHygienist`) used when no schedule assigns a provider.
* `IsHygiene` op: appointments dropped in it become hygiene appts.
* `SetProspective`: placing a patient in this op sets patient status to Prospective ("op for new/prospective patients").
* Web Sched flags: `IsWebSched` (recall web sched), `IsNewPatAppt` (old flag; superseded by DefLink entries `ListWSNPAOperatoryDefNums` for New Patient Appointments and `ListWSEPOperatoryDefNums` for Existing Patient Appointments, keyed to appointment-type Defs), `OperatoryType` (Def FK).
* Merge operatories (`Operatories.MergeOperatoriesIntoMaster` after `MergeApptCheck`/`HasConflict` check for overlapping appointments), `HasFutureApts` guard before hiding/deleting.

### 2.3 Actors
Office manager/admin (setup), scheduler (consumer).

### 2.4 Flow: hide/merge an op
1. Admin opens Operatory setup -> picks op -> "Hide" blocked if future appts exist (`HasFutureApts`, ignoring statuses passed).
2. Merge: choose master + children; `MergeApptCheck` lists appts that would overlap in master; if none, all child appointments, schedule ops (`scheduleop`) and blockout links repoint to master and children are hidden.

### 2.5 Entity `operatory`
OperatoryNum PK, OpName, Abbrev, ItemOrder int, IsHidden, ProvDentist FK provider, ProvHygienist FK provider, IsHygiene bool, ClinicNum FK clinic (0 none), SetProspective bool, DateTStamp, IsWebSched bool, IsNewPatAppt bool, OperatoryType long (Def FK). Non-DB: `IsInHQView`, `ListWSNPAOperatoryDefNums`, `ListWSEPOperatoryDefNums` (persisted as `deflink` rows, `DefLinkType.Operatory`).

### 2.6 Integrations: Web Sched slot search, ApptView filtering, ScheduleOp linking, DefLink.
### 2.7 Priority: **MVP** (needed for grid). Web Sched flags Phase 2.

---

## 3. Provider/employee schedules, blockouts, holidays (Schedule, ScheduleOp)

### 3.1 Purpose
Define who works when and where (provider/employee time blocks, optionally assigned to operatories), mark non-appointment time (blockouts with typed reasons), practice-wide notes and holidays, and special "Web Sched ASAP" slots.

### 3.2 Features
* Provider schedule blocks: ProvNum + date + start/stop, optionally restricted to specific operatories via `scheduleop`. Without `scheduleop` rows the schedule is "dynamic" and applies to ops where the provider is the op default dentist/hygienist (Web Sched uses this; see 6.4).
* Employee schedules (staff shift display; also feeds time clock/employee schedule grids).
* Blockouts (`SchedType=Blockout`): typed time regions in specific ops (many ops via `scheduleop`), with `BlockoutType` = Def (DefCat.BlockoutTypes). Blockout Def `ItemValue` may contain flags: "NS" NoSchedule (block appointments), "DC" DontCopy (cannot be cut/copied/pasted over). Used to reserve time for e.g. "Emergency", "New patient", "Recall" or to forbid scheduling.
* Cut/Copy/Paste blockouts, copy by day/week range with replace option (`Schedules.CopyBlockouts`), clear day/op/clinic (`ClearBlockoutsForDay/Op/Clinic`), `BlockoutLogHelper` writes security log entries per action (`BlockoutAction` enum Cut, Copy, Paste, Delete, NewToPinBoard, PinboardAndSearch).
* Duplicate blockout detection/repair (`GetDuplicateBlockoutCount`, `ClearDuplicates`, `FormBlockoutDuplicatesFix`).
* Practice schedule (`SchedType=Practice`): per-day practice note (Status Open) or **Holiday** (Status=Holiday, times ignored, ClinicNum=0 means all clinics; `Schedules.DateIsHoliday`). Holidays can be per clinic (`GetAllHolidaysForDateRange(listClinicNums)`).
* Web Sched ASAP slots (`SchedType=WebSchedASAP`): "a slot of time that an ASAP appointment can be moved up to" - defined by blockout-like regions on the grid; deletable via `DeleteWebSchedAsapBlockout`.
* Schedule editor: weekly default pattern copying, "Edit day" (`FormScheduleDayEdit`), schedule block edit (`FormScheduleBlockEdit`), schedule setup with date-range copy and clear (`Schedules.Clear`, `SetForDay`, `Sync`).
* Overlap prevention: `Schedules.Overlaps` - same SchedType+provider (or blockout sharing at least one op) on same date with time overlap (`new.Stop > x.Start && new.Start < x.Stop`).
* Production goals: `GetProvSchedsForProductionGoals`, `GetHoursSchedForProvsInRange` for hourly production goal reports.
* Blockout restrictions for Web Sched: `GetRestrictedToBlockoutsByReason` and `GetRestrictedToBlockoutsByRecallType` (via `DefLink` of types BlockoutType / RecallType) so some web-bookable appointment types/recalls only fit inside specific blockout kinds.

### 3.3 Actors: office manager (builds schedule), scheduler (blockouts on the fly), provider (views), employee (staff schedule), HR/time-clock consumers.

### 3.4 Key flows
**A. Build provider schedule**: Setup -> Schedules -> choose provider(s)/employees + clinic -> pick weekday cells -> double-click to add block (start/stop, ops, note) -> `Schedules.Insert(validate:true)` rejects overlapping blocks for same provider (`Overlaps`) -> a Signalod invalidates other workstations -> `Appointments` module recolors available time and drives provider bar.
**B. Add blockout**: right-click op/time -> "Add Blockout" (`menuBlockAdd_Click`) -> pick type Def, time range, ops -> insert `schedule` (SchedType=Blockout, BlockoutType=DefNum) + `scheduleop` rows; overlap check against other blockouts sharing ops; log via `BlockoutLogHelper`.
**C. Copy blockouts across range**: ApptView + week/day, `CopyBlockouts(apptViewNum,isWeek,includeWeekend,doReplace,dateCopyStart,...)` copies blockouts for the ops in the view; `doReplace` deletes existing in the target period first; DontCopy types skipped.
**D. Holiday**: Practice schedule row with Status=Holiday on a date; Web Sched and ASAP (?) treat the date as closed; appointment grid shows holiday note.

### 3.5 Entities
**`schedule`** (large table; batch write methods)
| Column | Type | Notes |
|---|---|---|
| ScheduleNum | PK | |
| SchedDate | Date | |
| StartTime / StopTime | TimeSpan (stored as time) | ignored for Practice type |
| SchedType | enum ScheduleType | 0 Practice, 1 Provider, 2 Blockout, 3 Employee, 4 WebSchedASAP |
| ProvNum | FK provider | for Provider type |
| BlockoutType | FK definition (BlockoutTypes) | 0 for provider/employee schedule; >0 identifies a blockout (code uses `BlockoutType>0` as the blockout test in Web Sched) |
| Note | text | |
| Status | enum SchedStatus | 0 Open, 1 Closed, 2 Holiday ("closed" nearly phased out; still used by blockouts; Holiday = practice type without providers) |
| EmployeeNum | FK employee | |
| DateTStamp | ts | |
| ClinicNum | FK clinic | Only for SchedType.Practice(0=all clinics) / others typically 0 (clinic derived from op) |
| Ops (non-DB) | List<long> | loaded from scheduleop |

**`scheduleop`**: ScheduleOpNum, ScheduleNum FK schedule, OperatoryNum FK operatory. Practice-type schedules have none (clinic implied via operatory.ClinicNum).

### 3.6 Provider assignment algorithm (`Schedules.GetAssignedProvNumForSpot`)
1. Consider only Provider-type schedules on the date whose `Ops` contain the op, whose provider's `IsSecondary` flag matches the requested role (dentist vs hygienist), where `Start <= time < Stop`.
2. If `preferredProvNum` given, prefer that provider's block; else first match.
3. If none match, fall back to `operatory.ProvDentist` (primary) or `operatory.ProvHygienist` (secondary). `ApptSecondaryProviderConsiderOpOnly` lets the hygienist be overwritten by op even when no schedule.

### 3.7 Integrations: Web Sched slot generation, time clock (employee schedule), production goals reports, Signalod refresh, Security log.
### 3.8 Priority: **MVP** for provider schedule + ScheduleOp + blockouts with NoSchedule flag + holidays; **Phase 2** for cut/copy/paste tooling, duplicate repair, restricted-to-blockout web sched; **Later** employee schedule extras, ortho schedules (`OrthoSchedules.cs`).

---

## 4. Appointment views (ApptView / ApptViewItem)

### 4.1 Purpose
Configurable layouts of the appointments module: which ops/providers are columns and what text/fields appear inside each appointment block.

### 4.2 Features
* Multiple named views per clinic; per-user default view (`UserodApptViews` links a user and clinic to a view).
* View = list of operatories and/or providers (`apptviewitem` rows with OpNum or ProvNum), plus **row elements** (`ElementDesc` from `EnumApptViewElement`, placed in alignment Main / UR / LR with an order and color) and custom appointment/patient field items (`ApptFieldDefNum`, `PatFieldDefNum`).
* `OnlyScheduledProvs` (+`OnlySchedBeforeTime` / `OnlySchedAfterTime`): only show ops for providers scheduled that day (and ops with no provider); `OnlyScheduledProvDays` limits week view to days with schedule or appts.
* `RowsPerIncr` (1 or 2), `StackBehavUR`/`StackBehavLR` (Vertical/Horizontal element stacking), `WidthOpMinimum` (min column width then horizontal scroll), `ApptTimeScrollStart` / `IsScrollStartDynamic` (scroll to first scheduled op start/first appt), `IsApptBubblesDisabled`, `WaitingRmName` (LastFirst / FirstLastI / First), `ClinicNum` (0=all).
* Mobile variant (`IsMobile` on item, `FormApptViewEditMobile`).
* Element list (`EnumApptViewElement` strings stored in DB): None, Address, AddrNote, Age, ASAP, AssistantAbbr, Birthdate, ChartNumAndName, ChartNumber, ConfirmedColor, CreditType, DiscountPlan, EstPatientPortion, Guardians, HasFamilyBalance, HmPhone, Insurance, InsuranceColor, Lab, LateColor, MedUrgNote, NetProduction, Note, PatientName, PatientNameF, PatientNamePref, PatNum, PatNumAndName, PatientWard, PremedFlag, Procs, ProcsColored, Production, Provider, TimeAskedToArrive, WirelessPhone, WkPhone. (Strings are persisted; never rename.)

### 4.3 Actors: office manager (setup), every scheduler (selects view, `ComboView`).
### 4.4 Flow: user picks view in combo -> `SetView` -> `GetForCurView` returns visible ops/providers, row elements -> grid is redrawn; last view stored per user/clinic (`GetApptViewNumForUser`). "None" HQ-view (all clinics) handled by `IsHqNoneView`.

### 4.5 Entities
**`apptview`**: ApptViewNum, Description, ItemOrder (unique per clinic), RowsPerIncr byte, OnlyScheduledProvs bool, OnlySchedBeforeTime/AfterTime time, StackBehavUR/LR enum(0 Vertical,1 Horizontal), ClinicNum, ApptTimeScrollStart time, IsScrollStartDynamic bool, IsApptBubblesDisabled bool, WidthOpMinimum int, WaitingRmName enum EnumWaitingRmName(0 LastFirst,1 FirstLastI,2 First), OnlyScheduledProvDays bool.
**`apptviewitem`**: ApptViewItemNum, ApptViewNum FK, OpNum FK, ProvNum FK, ElementDesc string, ElementOrder byte, ElementColor int ARGB, ElementAlignment enum(0 Main, 1 UR, 2 LR), ApptFieldDefNum FK, PatFieldDefNum FK, IsMobile bool. Exactly one of OpNum / ProvNum / ElementDesc / ApptFieldDefNum / PatFieldDefNum is set per row.
**`userodapptview`** (UserodApptViews.cs): UserNum, ClinicNum, ApptViewNum.

### 4.6 Priority: **Phase 2** (MVP can ship with one built-in "all ops" view). Reason: pure presentation; but ops filter is needed early.

---

## 5. Pinboard, Unscheduled list, Planned appointments, ASAP list, Waiting room, Reminders

### 5.1 Pinboard
* Purpose: temporary staging of appointment(s) being moved/created. Holds appointments (UnschedList with no date). Multi-appointment families can be pinned together. Drag from pinboard calls `pinBoard_ApptMovedFromPinboard` (the largest single handler in `ControlAppt`, ~400 lines) which validates, schedules and removes the item. "Clear pin" deletes never-scheduled placeholders. Persisted only in memory (refreshed via `ModuleSelectedWithPinboard`) with underlying appointment rows in DB.
* Priority: MVP.

### 5.2 Unscheduled list (`FormUnsched`, `FormUnschedListSetup`, `FormUnschedListPatient`)
* Purpose: appointments waiting to be scheduled (UnschedList status), optionally including Broken appts.
* Query `Appointments.RefreshUnsched(orderBy,provNum,siteNum,includeBrokenAppts,clinicNum,codeStart,codeEnd,dateStart,dateEnd)`: AptStatus = UnschedList (plus Broken when requested), provider matches ProvNum OR ProvHyg, `appointment.ClinicNum`, optional proc-code range (TP procs attached with ProcDate range), `AptDateTime >= dateStart` (when no end) else between; patient status in (Patient, Prospective); sort `status` (UnschedStatus then date), `alph` (LName,FName) or date. Default window prefs `UnschedDaysPast` / `UnschedDaysFuture`.
* Actions: send to pinboard, schedule directly, edit, delete, mass text (`SendTextMessages`), print/export, set `UnschedStatus` Def (DefCat.RecallUnschedStatus, user-defined reasons such as "Called - no answer"), mark ASAP.
* Rule: `UnscheduledListNoRecalls` forbids recall appointments on this list.
* Priority: MVP (simple list), reasons/mass text Phase 2.

### 5.3 Planned appointment tracker (`ListPlanned_Click`, `RefreshPlannedTracker`)
* Purpose: treatment-planned "next visit" placeholders. A planned appointment is an `appointment` with `AptStatus=Planned` (+ `ItemOrderPlanned`) holding the TP procedures via `procedurelog.PlannedAptNum`; never shown in the grid. The old `plannedappt` table (PlannedApptNum, PatNum, AptNum, ItemOrder) is deprecated - data moved to appointment.ItemOrderPlanned.
* Tracker query: planned appts for active patients LEFT JOINed to appointments referencing them via `NextAptNum`, i.e. only those **not yet scheduled** (unless pref `PlannedApptTreatedAsRegularAppt`), filtered by provider/site/clinic/proc range/date window (`PlannedApptDaysPast/Future`), sorted per user choice.
* Flow "schedule planned": from Chart/tracker send to pinboard -> drag to op -> `SchedulePlannedApt` (copies; see 1.4 B). Procedures complete -> planned appt auto-removed when all its procs done (`GetApptsGoingToBeEmpty(isForPlanned)`), or when scheduled appt is deleted the planned remains.
* Priority: Phase 2.

### 5.4 ASAP list (`FormASAP`, `FormAsapSetup`, `AsapComms`)
* Purpose: list of patients wanting an earlier slot; includes appointments (scheduled, unscheduled, planned, broken) with `Priority=ASAP` and recalls with `Priority=ASAP`. Appointment status 4 `ASAP` is deprecated.
* Appointments: `Appointments.RefreshASAP(provNum,siteNum,clinicNum,listApptStatuses,codeRangeStart,codeRangeEnd)` -> `Priority=1`, provider OR hyg match, clinic, status filter, optional proc-code filter; recalls: `Recalls.GetRecallList(...,isAsap:true)` -> `recall.Priority=ASAP AND DateScheduled < 1880` (unscheduled) inside DateDue window.
* Actions: set/unset ASAP on right-click, mass Text/Email "a slot opened" (`AsapComms.CreateSendList` with `SendMode`), Web Sched ASAP offers.
* **Web Sched ASAP** ("Auto-fill" openings): when practice defines `WebSchedASAP` schedule blocks (open slots) and Pref `WebSchedAsapEnabled`, the system finds matching ASAP appointments/recalls whose patient can be offered that slot; sends text (and/or email) with link; patient responses tracked in `asapcomm`.
* `asapcomm`: AsapCommNum, FKey (AptNum or RecallNum), FKeyType (AsapCommFKeyType: 0 None, 1 ScheduledAppt, 2 UnscheduledAppt, 3 PlannedAppt, 4 Recall, 5 Broken), ScheduleNum (FK schedule slot offered), PatNum, ClinicNum, ShortGUID, DateTimeEntry, DateTimeExpire, DateTimeSmsScheduled, SmsSendStatus + EmailSendStatus (AutoCommStatus), DateTimeSmsSent, DateTimeEmailSent, EmailMessageNum FK, ResponseStatus (AsapRSVPStatus), DateTimeOrig (appt datetime or recall due), TemplateText, TemplateEmail, TemplateEmailSubj, Note, GuidMessageToMobile, EmailTemplateType.
* AsapRSVPStatus: 0 UnableToSend, 1 AwaitingTransmit, 2 PendingRsvp, 3 Viewed, 4 ViewedNotAvailable, 5 AcceptedAndMoved, 6 AcceptedAndNotAvailable, 7 Declined, 8 ChoseDifferentSlot, 9 Expired, 10 Failed, 11 DeclinedStopComm.
* Related prefs: `AsapPromptEnabled`, `ASAPTextTemplate`, `WebSchedAsapEmailSubj`, `WebSchedAsapEmailTemplate(Type)`, `WebSchedAsapTextTemplate`, `WebSchedAsapTextLimit`, `WebSchedVerifyASAP*`, `WebSchedSendASAPThreadFrequency`. History view `FormWebSchedASAPHistory` (`AsapComms.GetHist`).
* Priority: manual ASAP flag + list = Phase 2; Web Sched ASAP = Later.

### 5.5 Waiting room
* Computed, not stored: `GetPeriodWaitingRoomTable`: today's appointments (Scheduled or Complete) with `DateTimeArrived` > midnight and < now, same date as appointment (prevents "stuck" rows), and `DateTimeSeated` and `DateTimeDismissed` both empty (time-of-day 0). Wait time = now - arrival. `FormOpenDental` timer ticks (`timerWaitingRoom`); `WaitingRoomAlertTime/Color` highlight long waits; `WaitingRoomFilterByView` limits to view's ops; name format from view `WaitingRmName`.
* Priority: Phase 2.

### 5.6 Appointment-module "Reminders"
Task-based reminders (not patient reminders): `gridReminders` shows tasks flagged as reminders for the user (`RefreshReminders(listTasksReminder)`); mark Done / Go to. Separately, `ReminderRule`/`reminderrule` (ReminderRules.cs, `GetRemindersForPatient`) are clinical-decision-support style patient reminders (age/problem/med/lab based) shown in the Chart - belongs to another domain; only noted here.
* Priority: Later.

---

## 6. Recall

### 6.1 Purpose
Keep patients on a periodic-visit cycle (prophy every 6 months etc.): compute due dates automatically from completed procedures, expose a list for outreach (postcard/email/text/call) and one-click scheduling of the recall appointment.

### 6.2 Features
* Recall types (`recalltype`): description, default interval, time pattern, procedures to attach, trigger procedure codes (`recalltrigger`), `AppendToSpecial`.
* Special system types selected by prefs: `RecallTypeSpecialProphy`, `RecallTypeSpecialPerio`, `RecallTypeSpecialChildProphy`; `RecallAgeAdult` age cutoff (children get child prophy procs/pattern when `Recalls.IsChildRecall(patient,dueDate)`: age on due date < adult age, e.g. 12th birthday falls after due date).
* Interval type `Interval` struct (Years, Months, Weeks, Days) packed into a single int (`Interval.ToInt/FromInt`), added to a date via `DatePrevious + RecallInterval`.
* Per-patient recall rows with user override: `DateDue` (editable) vs `DateDueCalc` (system), `RecallInterval`, `RecallStatus` Def (DefCat.RecallUnschedStatus - same Def category as unscheduled reasons: e.g. "Mailed", "Emailed", "Texted"; prefs `RecallStatusMailed/Emailed/Texted/EmailedTexted`), `Note`, `IsDisabled`, `DisableUntilBalance` (hide while family balance >= value), `DisableUntilDate`, `Priority` (ASAP), `TimePatternOverride`.
* Recall list (`FormRecallList`): filter by date range (`RecallDaysPast/Future` defaults), provider, clinic, site, number of reminders sent (`RecallListShowNumberReminders`: All, Zero, One..Five, SixPlus), billing type, recall type subset (`RecallTypesShowingInList`), "show reminded" flag, group by family, sort by `RecallListSort` (DueDate, Alphabetical, BillingType). Mass actions: send postcards (`RecallPostcardsPerSheet`, 3 message templates by reminder number `RecallPostcardMessage/2/3`, family variants), email (`RecallEmailSubject/Message` 1-3, family variants), text, Web Sched invitations, set status, print recall cards/labels, create commlog entries, schedule (to pinboard).
* Reminder-count logic (`HasTooManyReminders`, `RecallMaxNumberReminders`, `RecallMaxNumberAutoReminders`, `RecallShowIfDaysFirstReminder/SecondReminder` - min days between reminders). Reminder count derived from commlog entries of auto commlog type "RECALL" (`CommItemTypeAuto`).
* Exclusion options: `RecallExcludeIfAnyFutureAppt` (exclude patient if *any* scheduled future appt) else only if `recall.DateScheduled` set (recall-trigger procedure on a future scheduled appt).
* Recall status auto-reset: when a new `DatePrevious` is detected, `RecallStatus=0, Note=""` and DateDue resets to DateDueCalc.
* Disable/delete recall types: `Recalls.DeleteAllOfType`; change default interval propagates (`UpdateDefaultIntervalForPatients` updates patients on the old default).
* Family recall (`FormRecallsPat`): all recalls for one patient or family on one dialog; "Make appt" (`butMakeAppt`), "Make recall" (`butMakeRecall`) from Appointments module with search.
* Undo recall list mailing (`FormRecallListUndo`).

### 6.3 Actors
Front desk/recall coordinator, hygienist (due soon), office manager (types/intervals), patient (receives outreach, self-books via Web Sched), eConnector (auto recall web sched messages).

### 6.4 Key flows
**A. Recall generation / synchronization (`Recalls.Synch(patNum)`)** - runs after procedures are completed/edited, patient changes, procedure code triggers change; `SynchAllPatients` runs for all (setup/maintenance).
1. Skip if `PatStatus != Patient`.
2. Take active recall types (`RecallTypes.GetActive` = types having triggers). Determine `isPerio` = patient already has a Perio-type recall; remove the opposite special type (perio patients don't get Prophy and vice versa) from the working list.
3. Query last completed trigger date per type: `MAX(ProcDate)` of `procedurelog JOIN recalltrigger ON CodeNum` where `ProcStatus IN (C, EC, EO)` (complete, existing-current, existing-other). If patient has no trigger procedures at all, return (no recall created).
4. Prophy/Perio share the **newest** date across both types (`prevDateProphy`).
5. For each type with at least one trigger:
   * No existing recall: create when type is special Prophy/Perio (even with no previous date -> DateDue empty) or when `prevDate` valid. Set `DatePrevious=prevDate`, `RecallInterval=type.DefaultInterval`, `DateDueCalc = prevDate + interval` (MinValue if no prevDate), `DateDue = DateDueCalc`. SecurityLog `RecallEdit` "Recall added by Recall Sync."
   * Existing recall: if not disabled, no DisableUntil balance/date, `prevDate` valid and different from stored `DatePrevious` -> reset `RecallStatus=0`, `Note=""`, `DateDue=DateDueCalc`. If no previous date: clear DatePrevious; DateDue cleared only if it equaled DateDueCalc (user hasn't overridden). Else set `DatePrevious=prevDate`; if disabled, `DateDue=MinValue`; if DateDue was blank or equaled old DateDueCalc, `DateDue = DatePrevious + RecallInterval`; finally `DateDueCalc = DatePrevious + RecallInterval`.
6. `Recalls.SynchScheduledApptFull(patNum)` (call on appt create/move/break/complete/delete): clears `DateScheduled`, then sets `recall.DateScheduled = MIN(date of future Scheduled appointment (AptDateTime > today)` that has a procedure whose code is a trigger of that recall type)`. Skipped for archived patients.
**B. Recall list -> contact -> schedule**
1. `Recalls.GetRecallList(fromDate,toDate,groupByFamilies,provNum,clinicNum,siteNum,sortBy,showReminders,maxReminders,isAsap,codeRange,...)`: recalls with DateDue in range, `IsDisabled=0`, `PatStatus=Patient`, type in allowed list, exclusion per `RecallExcludeIfAnyFutureAppt`/DateScheduled, provider = patient.PriProv OR SecProv, patient.ClinicNum, SiteNum; joins guarantor, carriers; computes contact method text, number of reminders, last reminder date, WebSchedRecall send status per row; DisableUntilBalance/Date filtering in post-processing.
2. User selects rows -> choose action (postcard/email/text/web sched) -> each send inserts a commlog (type RECALL auto Def) and `recall.RecallStatus` update; `Recalls.UpdateStatus`.
3. Patient answers -> user clicks Schedule -> `Appointments.CreateNewAppointment/FillAppointmentForRecall`: appointment with status UnschedList (Pinboard placeholder), `ProvNum = patient.PriProv` else `PracticeDefaultProv`, `ProvHyg = patient.SecProv` (IsHygiene true when present), ClinicNum from patient, `Pattern` from `GetRecallTimePattern`, `TimeLocked` default, insurance plans snapshot, TP procedures created from `RecallType.Procedures` (fees computed, estimates, TP note) -> pinboard -> search/drag to schedule.
4. **Recall pattern & procedures with special types** (`GetRecallTimePattern`): start with type pattern (or `TimePatternOverride`); for Prophy/Perio and child patient use the ChildProphy type's procs/pattern if defined; then append procs+pattern of *other* active recalls for same patient where `AppendToSpecial` is true and (DateDue <= this DateDue or already overdue/DateDue<=today) and not disabled; fuse with `GetApptTimePatternFromProcPatterns`.
5. After the appointment is scheduled, `DateScheduled` is set so the patient leaves the list; when the appointment is completed trigger procs push DatePrevious forward and the cycle repeats.
**C. Past due detection**: `Recalls.IsPatientPastDue(patNum,aptDateTime,isProphyOrPerio,listPastDue)`: recall with DateDue < today, valid, and (never scheduled or scheduled after this appt date) and same prophy/perio class; used to warn when scheduling a non-recall visit while recall overdue.

### 6.5 Entities
**`recall`**: RecallNum, PatNum FK, DateDueCalc Date (system computed), DateDue Date (effective/overridable; used for reporting), DatePrevious Date, RecallInterval int (packed Interval), RecallStatus long FK Def (RecallUnschedStatus), Note, IsDisabled bool, DateTStamp, RecallTypeNum FK, DisableUntilBalance double, DisableUntilDate Date, DateScheduled Date (date of future appt carrying a trigger proc; empty if none), Priority enum RecallPriority (0 Normal, 1 ASAP), TimePatternOverride string. Rule: one recall per patient per type.
**`recalltype`**: RecallTypeNum, Description, DefaultInterval int (packed Interval), TimePattern string, Procedures string (comma list of ProcCodes to add), AppendToSpecial bool. Special types identified by prefs not flags. Static ids: `RecallTypes.ProphyType`, `PerioType`, `ChildProphyType`.
**`recalltrigger`**: RecallTriggerNum, RecallTypeNum FK, CodeNum FK procedurecode. Existence of a trigger gates a type being "active" and defines `DatePrevious`.
Interval packing: struct `Interval{Years,Months,Weeks,Days}` stored as one int (see `OpenDentBusiness/Db/Interval.cs`); addition operator adds Years, Months, then Weeks*7+Days to a DateTime. Rebuild: store four small ints or a normalized ISO-8601 duration.

### 6.6 Integrations: Procedures (completion triggers sync), Commlog, Web Sched Recall, SMS/email (`GetContactFromMethod`, patient `PreferRecallMethod`/ContactMethod enum), postcards printing, patient/guarantor billing type & family balance, Insurance (carrier shown in list, plans on recall appointment), Reports (`RpAppointments`, recall-related reports).
### 6.7 Priority: **MVP** (types, triggers, Synch, recall list, schedule-from-recall). Auto reminders/Web Sched recall = Phase 2. Postcard printing = Phase 2/Later.

---

## 7. Reactivation

### 7.1 Purpose: lapsed-patient outreach list (patients not seen for N months with no future appointment).
### 7.2 Features
* List (`FormReactivationSetup`/`Reactivations.GetReactivationList`): patients (Patient, Prospective, optionally Inactive) whose **last completed procedure date** (excluding D9986/D9987 broken-appt codes) is `< dateSince` and `>= dateStop` (window defined by `ReactivationDaysPast`), **no appointment on/after today** (`MIN(appt.AptDateTime) IS NULL`), not marked DoNotContact (unless "show do not contact"), contact-interval throttle `ReactivationContactInterval` (no contact within N days), max contact count `ReactivationCountContactMax`; filters provider (PriProv), clinic, site, billing type; contact count filter (`RecallListShowNumberReminders`); sort `ReactivationListSort` (LastContacted, BillingType, Alphabetical, LastSeen); group by family (guarantor email).
* Mass mail postcards (`ReactivationPostcardMessage/FamMsg`, `ReactivationPostcardsPerSheet`), email (`ReactivationEmailSubject/Message/FamMsg`), text; each send logs a commlog of auto type REACT; statuses `ReactivationStatusMailed/Emailed/Texted/EmailedTexted`.
### 7.3 Actors: recall/marketing staff.
### 7.4 Flow: set date range -> refresh -> select -> send -> set status/note -> mark DoNotContact when requested -> patient calls -> schedule normally (patient leaves list because future appt exists).
### 7.5 Entity `reactivation`: ReactivationNum, PatNum FK, ReactivationStatus long (Def FK, DefCat.RecallUnschedStatus), ReactivationNote, DoNotContact bool. Contact counts derived from `commlog` rows whose `CommType` Def has ItemValue "REACT".
### 7.6 Priority: **Later** (marketing add-on, easily built over completed procs + appointments).

---

## 8. Confirmations and reminders (automated and manual)

### 8.1 Purpose
Reduce no-shows: remind patients, obtain two-way confirmation (text reply code / email link), record the result in the appointment's `Confirmed` Def, and thank/arrival/follow-up messaging.

### 8.2 Features
**Manual confirmation list** (`FormConfirmList`, `Appointments.GetConfirmList`): scheduled appointments in a date range for non-... patients with filters: provider, clinic, include recall/non-recall appointments, hygiene prescheduled, current `Confirmed` Def, group by family (guarantor email/phone). Shows contact methods (`PreferConfirmMethod`, `TxtMsgOk`), premed flag, med urgent note, date scheduled (from security log AppointmentCreate entry). Actions: send postcard (`ConfirmPostcardMessage`, family variant), email (`ConfirmEmailSubject/Message/FamMessage`), text (`ConfirmTextMessage/FamMessage`), set status (prefs `ConfirmStatusEmailed`, `ConfirmStatusTextMessaged` Defs), commlog creation.

**Automated eServices ("eConfirmations/eReminders")** - rule-driven:
* `apptreminderrule` is the "eServices Automated Messaging Rules" table. One rule row per (type, clinic, language, time offset). `ClinicNum=0` = practice defaults; clinic rows override (`ApptConfirmUseDefaults`, `ApptReminderUseDefaults`, etc. per type pref switch whether a clinic uses defaults).
* Types (`ApptReminderType`): -1 Undefined, 0 Reminder, 1 ConfirmationFutureDay, 2 ReminderFutureDay (deprecated), 3 PatientPortalInvite, 4 ScheduleThankYou, 5 Arrival, 6 Birthday, 7 GeneralMessage (after appointment complete), 8 WebSchedRecall, 9 NewPatientThankYou, 10 PaymentPortalMsgToPay. Helper predicates: `IsForAppointment`, `IsReminderTypeAlwaysSendBefore/After`.
* Timing: `TSPrior` (e.g. default Reminder 3h before; Confirmation 7 days before), `DoNotSendWithin` (suppress if appointment created within this time of the appointment, e.g. booked 2 days before -> no 7-day confirmation), `IsEnabled`.
* Channel selection: `SendOrder` comma list of `CommType` (0 Preferred, 1 Text, 2 Email, 3 Secure email), `IsSendAll` (send text AND email), `ContactMethod` per patient (None/HmPhone/WkPhone/WirelessPh/Email/SeeNotes/Mail/DoNotCall/Text...).
* Templates with tag replacement: SMS, email subject, email body, aggregated variants (multiple appointments for same patient/family in one message): `TemplateSMSAggShared/PerAppt`, `TemplateEmailSubjAggShared`, `TemplateEmailAggShared/PerAppt`; email type (`EmailTemplateType`, `AggEmailTemplateType`: plain/html/raw html) and optional `EmailHostingTemplateNum`; tags e.g. [NameF], [ApptTime], [ApptDate], [ClinicName], [OfficeName], [OfficePhone], [ClinicPhone], [ConfirmCode], [ConfirmURL], [AddToCalendar], [Premed], [Appts] (see `ApptReminderRules.GetAvailableTags/GetAvailableAggTags`, TagReplacer classes in `WebTypes/AutoComm/TagReplacementPhiSafe`).
* Auto-reply templates when patient replies positively (`TemplateAutoReply`, `TemplateAutoReplyAgg`, `IsAutoReplyEnabled`) or fails (`TemplateFailureAutoReply`); `TemplateComeInMessage` (invite patient to come in).
* Per-language rules (`Language` matched to patient language text such as eng/fra/spa).
* Birthday: `IsSendForMinorsBirthday`, `MinorAge`. Patient Portal invites: `SendMultipleInvites` enum 0 UntilPatientVisitsPortal, 1 EveryAppointment, 2 NoVisitInTimespan with `TimeSpanMultipleInvites`.
* Minors: `AutoCommUnder18SendToGuarantor`.
* Global enable prefs: `ApptConfirmAutoEnabled`, `ApptRemindAutoEnabled`, `ApptThankYouAutoEnabled`, `ApptArrivalAutoEnabled`, `ApptGeneralMessageAutoEnabled`, `ApptNewPatientThankYouEnabled`; exclusion prefs `ApptConfirmExclude*` (e.g. exclude eClipboard, ESend, EConfirm... per patient/appt types); `ApptEConfirm2ClickConfirmation`; eConfirm status Defs written back to appointment: `ApptEConfirmStatusSent`, `ApptEConfirmStatusAccepted`, `ApptEConfirmStatusDeclined`, `ApptEConfirmStatusSendFailed`.
* Exclusions: `autocommexcludedate` (ClinicNum, DateExclude) - dates on which no automated messages are sent (holidays); `commoptout` per patient.

### 8.3 Actors: patient (receives, replies), eConnector service (scans every few minutes, builds messages), Open Dental HQ (SMS gateway, hosted confirmation page, status callbacks), front desk (monitors confirmation status, resends), office manager (rule setup).

### 8.4 Key flows
**A. Automated confirmation via text (two-way)**
1. eConnector "AutoComm" thread loads appointments (`ApptLite`) in the window defined by each enabled `apptreminderrule` (`TSPrior`), excluding: statuses other than Scheduled, `autocommexcludedate`, patients opted-out (`CommOptOut.OptOutSms/OptOutEmail` flags for eConfirm/eReminder/...), appointments inside `DoNotSendWithin`, patients with no valid contact for the channel, clinics not enabled.
2. For each (appt, rule) not already present in `confirmationrequest`/`apptremindersent` matching (ApptNum, ApptDateTime, TSPrior, ApptReminderRuleNum), a Sent row is created with rendered message (tags replaced), `SendStatus=SendNotAttempted`.
3. For confirmations: a `confirmationrequest` row (`RSVPStatus=AwaitingTransmit`) is created; eConnector transmits to HQ -> status `PendingRsvp`, HQ returns `ConfirmCode` and `ShortGUID`, sets `DateTimeConfirmExpire` (= appt time; `SecondsFromEntryToExpire` used to avoid timezone drift).
4. HQ sends SMS (`smstomobile` row, `MsgType` ConfirmationRequest=6 or Confirmation=5). Patient replies with code (inbound row in `smsfrommobile`, `GuidMessageFromMobile` on request) or clicks [ConfirmURL].
5. HQ resolves reply -> RSVPStatusCodes: AwaitingTransmit, PendingRsvp, PositiveRsvp, NegativeRsvp, Callback, ... (full list in `ConfirmationRequest.cs` ~line 332+; includes expired/terminated/failed variants). eConnector syncs back: appointment.`Confirmed` set to the Def in `ApptEConfirmStatusAccepted/Declined/Sent/SendFailed` prefs; `Appointments.SetConfirmed` (also may create check-in sheets "createSheetsForCheckin"); Callback creates `AlertItem` type CallbackRequested for staff (cleared when appt status changes from Scheduled).
6. If appointment time changes: `ConfirmationRequests.GetForApptChanged` + `HandleConfirmationsApptChanged` -> asks HQ to terminate old request (`DoNotResend` honoured), deletes local rows so AutoComm sends a new one.
7. Commlog entry (`CommSource=ApptReminder`) and `smstomobile` history visible in patient's Commlog/Text window.
**B. Automated reminder/thank-you**: same as above without RSVP. Sent rows: `apptremindersent`, `apptthankyousent` (adds `ApptSecDateTEntry`, `DoNotResend`, `DateTimeThankYouTransmit`), `apptnewpatthankyousent`, `apptgeneralmessagesent`; shared columns from `IAutoCommSent`: PatNum, ClinicNum, Contact, SendStatus (AutoCommStatus 0 Undefined,1 DoNotSend,2 SendNotAttempted,3 SendSuccessful,4 SendFailed,5 SentAwaitingReceipt), TemplateMessage, MessageFk(+ MessageType), Subject, Message, DateTimeEntry, DateTimeSent, ResponseDescript, ApptReminderRuleNum, ApptNum, ApptDateTime, TSPrior, ShortGUID; deprecated: GuidMessageToMobile/ShortGuidEmail/IsForSms/IsForEmail/PhonePat/MsgText*.
**C. Manual text from schedule**: right-click appt or "Text appointments for day / op / view" (`menuTextApptsForDay*`) / "Text ASAP list" -> `SendTextMessages` -> `SmsToMobiles` records, permission `TextMessageSend`; replies appear in Text Messaging window (`SmsFromMobile`).

### 8.5 Entities (columns summarized above; keys)
* `apptreminderrule` columns: ApptReminderRuleNum, TypeCur, TSPrior, SendOrder, IsSendAll, TemplateSMS, TemplateEmailSubject, TemplateEmail, ClinicNum, TemplateSMSAggShared, TemplateSMSAggPerAppt, TemplateEmailSubjAggShared, TemplateEmailAggShared, TemplateEmailAggPerAppt, DoNotSendWithin, IsEnabled, TemplateAutoReply, TemplateAutoReplyAgg, TemplateFailureAutoReply, IsAutoReplyEnabled, Language, EmailTemplateType, AggEmailTemplateType, TemplateComeInMessage, IsSendForMinorsBirthday, EmailHostingTemplateNum FK emailhostingtemplate, MinorAge, SendMultipleInvites, TimeSpanMultipleInvites.
* `confirmationrequest`: ConfirmationRequestNum (HQ-generated PK), DateTimeConfirmExpire, SecondsFromEntryToExpire, ConfirmCode, DateTimeConfirmTransmit, DateTimeRSVP, RSVPStatus, GuidMessageFromMobile FK smsfrommobile.GuidMessage, DoNotResend, ShortGUID, ApptNum FK, ApptDateTime, TSPrior, PatNum, ClinicNum, Contact, SendStatus, TemplateMessage, MessageFk, Subject, Message, DateTimeEntry, DateTimeSent, ResponseDescript, ApptReminderRuleNum.
* `autocommexcludedate`: AutoCommExcludeDateNum, ClinicNum, DateExclude.
* `commoptout`: CommOptOutNum, PatNum FK, OptOutSms, OptOutEmail - both flags of `CommOptOutType` ([Flags], bit values): All=0b1, eConfirm=0b10, eReminder=0b100, eThankYou=0b1000, WebSchedRecall=0b10000, WebSchedASAP=0b100000, PatientPortalInvites=0b1000000, Verify=0b10000000, Statements=0b100000000, Arrivals=0b1000000000, Birthdays=0b10000000000, GeneralMessages=0b100000000000, MsgToPay=0b1000000000000 (None implied by 0). One row per patient (`Upsert`, `GetForPat`).
* `smstomobile`: SmsToMobileNum, PatNum, GuidMessage, GuidBatch, SmsPhoneNumber (sender), MobilePhoneNumber (recipient), IsTimeSensitive, MsgType (SmsMessageSource: 1 Direct, 2 Recall, 3 Reminder, 4 Test, 5 Confirmation, 6 ConfirmationRequest, 7 RecallFromEConnector, 8 ASAP-window text, 9 WebSchedASAP, 10 WebSchedVerify, 11-12 statement notices, 13 Headmaster, 14 short-code auto reply, 15 ODMobile, 16 ThankYou, 17 positive-eConfirm response, 18-21 short-code opt-in/out/help/confirm, 22 arrival instructions, ...), MsgText, SmsStatus (SmsDeliveryStatus 0 None,1 Pending,2 DeliveryConf,3 DeliveryUnconf,4 FailWithCharge,5 FailNoCharge), MsgParts, MsgChargeUSD, MsgDiscountUSD, ClinicNum, CustErrorText, DateTimeSent, DateTimeTerminated, IsHidden, SecDateTEdit. **`smsfrommobile`** inbound messages (matched to patients by phone). `smsphone` (clinic sending numbers), `smsblockphone` (blocked numbers).
* `commlog`: CommlogNum, PatNum, CommDateTime, CommType FK Def (DefCat.CommLogTypes; ItemValue like APPT, RECALL, REACT, etc. marks automatic types), Note, Mode_ (CommItemMode phone/email/mail/in person/text...), SentOrReceived (0 Neither,1 Sent,2 Received), UserNum, Signature, SigIsTopaz, DateTStamp, DateTimeEnd, CommSource (CommItemSource: 0 User, 1 WebSched, 2 ProgramLink, 3 ApptReminder, 4 EServices, 5 SupplementalBackup, 6 ApptThankYou, 7 FHIR, 8 NewPatThankYou, 9 MsgToPay), ProgramNum, DateTEntry, ReferralNum, CommReferralBehavior. `commloghist` stores edit history.
* Eservice plumbing: `eservicesignal`, `eservicelog`, `eserviceshortguid`.

### 8.6 Integrations
Open Dental HQ web services (`WebServiceMainHQProxy`, payload `eServiceCode.ConfirmationRequest`), eConnector Windows service (not in repo), Twilio-like SMS gateway behind HQ, Email (SMTP/ Secure email / Email hosting templates), Patient Portal, eClipboard/ODMobile arrivals (`Arrivals.cs` reads/writes apptremindersent for Arrival rules), calendar `.ics` generation (`ListCalIcsInfos`, [AddToCalendar] tag), Short code SMS compliance (opt in/out/help auto replies).
### 8.7 Priority
* Manual confirmation list + `Confirmed` Def + commlog: **MVP**.
* Rule-based reminders/confirmations/thank-you: **Phase 2** (needs a messaging provider; keep rule/sent tables as designed since they give idempotency).
* Birthday, arrival, general message, patient portal invite, msg-to-pay automations: **Later**.

---

## 9. eServices Web Sched (patient self-scheduling)

### 9.1 Purpose
Let patients book appointments from hosted web pages without staff, within offices' availability rules.

### 9.2 Features / modes
1. **Web Sched Recall** (existing patients with a recall due): link sent in recall messages or via the Web Sched button in the Recall List (`WebSchedRecallSource.FormRecallList=1`) or auto-created by eConnector (`=2`). Time slots for the recall type; provider rule `WebSchedProviderRule` (`WebSchedProviderRules` enum 0 FirstAvailable, 1 PrimaryProvider, 2 SecondaryProvider, 3 LastSeenHygienist); can allow provider selection (`WebSchedRecallAllowProvSelection`), search starts after N days (`WebSchedRecallApptSearchAfterDays`), max months ahead (`WebSchedRecallApptSearchMaximumMonths`), double booking preference (`WebSchedRecallDoubleBooking`), ignore blockout types (`WebSchedRecallIgnoreBlockoutTypes`), confirm status Def to apply (`WebSchedRecallConfirmStatus`), insurance-carrier rules (`webschedcarrierrule`).
2. **New Patient Appointment (WSNPA)**: new patients choose appointment type (Defs linked to operatories via `DefLink`), enter demographics/insurance via web forms (`WebSchedNewPatWebFormsURL`), pick slot; prefs `WebSchedNewPatApptEnabled`, `...TimePattern`, `...Procs`, `...SearchAfterDays`, `...DoubleBooking`, `...IgnoreBlockoutTypes`, `...Message`, `...ForcePhoneFormatting`, `WebSchedNewPatAllowChildren`, `...AllowProvSelection`, `...RequestInsurance`, `...VerifyInfo`, `...ConfirmStatus`, authentication (`WebSchedNewPatDoAuthEmail/Text`).
3. **Existing Patient Appointment (WSEP)**: logged-in/auth'd existing patients (`WebSchedExistingPat*` prefs: `...DoAuthEmail/Text`, `...RecallName`, `...AllowDisabledRecalls`, `...AllowProvSelection`, `...RequestInsurance`, `...SearchAfterDays`, `...DoubleBooking`, `...IgnoreBlockoutTypes`, `...ConfirmStatus`, `...Message`, `...WebFormsURL`).
4. **Web Sched ASAP** (see 5.4).
5. Carrier restrictions (`webschedcarrierrule`: WebSchedCarrierRuleNum, ClinicNum, CarrierName, DisplayName, Message, Rule enum RuleType Allow / AllowWithInput / AllowWithMessage / Block).
6. Recall outreach automation: prefs `WebSchedAutomaticSendSetting` / `WebSchedAutomaticSendTextSetting` (`WebSchedAutomaticSend` enum: 0 DoNotSend, 1 SendToEmail, 2 SendToEmailNoPreferred, 3 SendToEmailOnlyPreferred, 4 SendToText, 5 SendToTextNoPreferred, 6 SendToTextOnlyPreferred), up to 3 reminder tiers (`WebSchedSubject/Message/MessageText` 1-3), `WebSchedAggregated*` templates for family messages, `WebSchedTextsPerBatch`, `WebSchedSendThreadFrequency`, `RecallMaxNumberAutoReminders`, `RecallShowIfDaysFirstReminder/SecondReminder`, `AutoCommNumClinicsParallel`.
7. Booked appointments are tagged `HistAppointment.ApptSource=eService WebSched`, commlog `CommSource=WebSched`, optional notification to office (`SendWebSchedNotify`, `ReplaceAppointment` tags) and confirmation/thank-you rules.

### 9.3 Actors: patient (new/existing), office staff (receive notification, review in `FormWebSchedAppts` "Web Sched Appointments" list), eConnector/HQ (hosting, SMS/email), office manager (setup operatories, blockouts, rules).

### 9.4 Key flow: slot computation (`TimeSlots.GetAvailableWebSchedTimeSlots*`, `GetTimeSlotsForRange`, `AddTimeSlotsFromSchedule`)
1. Determine appointment time pattern: Recall: `Recalls.GetRecallTimePattern` (child recall adjusts type); WSNPA/WSEP: `AppointmentType` pattern or the web pref pattern; in 5-min chars.
2. Providers: `Providers.GetProvidersForWebSched(patNum, clinicNum)` applying `WebSchedProviderRule`; each provider's `WebSchedDescript`/`WebSchedImageLocation` shown to patient.
3. Operatories: only `IsWebSched` (recall) or those linked via DefLink to the appointment type (WSNPA/WSEP) and matching clinic (when clinics enabled: null clinic => only ClinicNum=0 ops).
4. Schedules in range (up to 30 days at a time): provider schedules (`BlockoutType==0`) and blockouts (`BlockoutType>0`), dropping schedules before today. Schedules with `scheduleop` rows apply to those ops; others "dynamic" apply to ops where provider is `ProvDentist` or `ProvHygienist`.
5. For each schedule block, snap start up to next multiple of `AppointmentTimeIncrement`; walk the block in increments; a slot of `Length(pattern)*5` minutes is valid when: no existing appointment in that op overlaps, no `NoSchedule` blockout overlaps (blockout types listed in `*IgnoreBlockoutTypes` are ignored), restrict-to-blockout lists (if provided by DefLink for recall type or appointment reason) must overlap the slot, and double-booking check passes: if appointment type has codes, evaluate `AppointmentRules`; else if double booking not allowed use `IsApptPatternDoubleBooked` on the provider's per-5-min availability array (only `X` chars checked; hygiene `/` conflicts ignored for Web Sched).
6. "Perfect slot starts" preference: starts aligned to schedule start + multiples of appointment length are preferred to keep hours tidy even when odd appts exist.
7. Remove slots starting earlier than now for today; sort by start time then op ItemOrder; offer to patient.
8. On booking (`Recalls.CreateRecallApptForWebSched` / equivalent for new pat): creates `Scheduled` appointment with `Confirmed` = configured status, TP procedures from recall type, `Priority` normal; notify; recall `DateScheduled` updates through synch.
9. `ApptTypeMissingProcHelper`, `ValidateApptForWeb`, `UpsertApptFromWeb` (for mobile/web move/cancel; `TryMoveApptWebHelper` checks `IsSlotAvailable`).

### 9.5 Entities: `webschedrecall` (WebSchedRecallNum HQ PK, RecallNum FK, DateDue, ReminderCount, DateTimeSendFailed, Source enum, CommlogNum FK commlog, + IAutoCommSent columns PatNum, ClinicNum, Contact, SendStatus, CommType, TemplateMessage, MessageFk(+MessageType), Subject, Message, DateTimeEntry, DateTimeSent, ResponseDescript, ApptReminderRuleNum, ShortGUID); `webschedcarrierrule`; `timeslot` (non-DB DTO: DateTimeStart/Stop, OperatoryNum, ProvNum, DefNumApptType); DefLink rows (`DefLinkType.Operatory`, `BlockoutType`, `RecallType`, `AppointmentType`), operatory flags; Prefs listed above; `ApptFieldDef`/`AppointmentType` for appointment types.
### 9.6 Integrations: OD HQ hosted pages (OD HQ renders UI and calls back into the customer DB through the eConnector web service), SMS/email, Insurance carrier (rules), Patient forms (WebForms for new patient data), Google-calendar-like `.ics`.
### 9.7 Priority: **Phase 2** for Web Sched Recall + Existing Patient (high ROI, logic in `TimeSlots.cs` can be ported nearly verbatim); **Later** for New Patient flow with web forms, ASAP, carrier rules, aggregated messaging.

---

## 10. Provider, Clinic and ProviderClinic as they relate to scheduling (summary only; admin domain owns setup)
* `provider`: relevant flags: `IsSecondary` (hygienist role in schedule assignment), `IsHidden`, `IsNotPerson`, `ProvColor`, `OutlineColor` (appointment coloring), `SchedNote`, `WebSchedDescript`, `WebSchedImageLocation` (Web Sched display), `HourlyProdGoalAmt` (production goal), `ItemOrder`, `ProvStatus`, `IsInstructor/SchoolClassNum` (dental school), `Abbr` shown in views.
* `providerclinic`: per-clinic provider attributes; schedules/ops/appointments carry `ClinicNum`; `Clinic` drives per-clinic `ApptView`, `ApptReminderRule`, `AutoCommExcludeDate`, `ClinicPref`, Web Sched filter (ops belong to clinics), patient clinic = default appointment clinic.
* When "clinics" are disabled `ClinicNum=0` everywhere; code branches heavily on `PrefC.HasClinicsEnabled` (e.g. in slot search) - rebuild should treat "no clinic" as a single implicit clinic.
* Provider time computation for production and "time of day" display derives from provider schedules (`GetHoursSchedForProvsInRange`) and from the `X` characters of appointments (provider bar). Provider-assigned pattern used by `ProcCodeNotes.GetTimePattern(provNum,codeNum)` allows per-provider procedure durations.

---

## 11. Cross-cutting rules and prefs worth carrying over

| Pref | Effect |
|---|---|
| AppointmentTimeIncrement (5/10/15) | display grid increment and slot snapping; pattern chars are always 5-min in DB |
| AppointmentWithoutProcsDefaultLength | default pattern for blank appt |
| AppointmentTimeIsLocked | new/moved appts TimeLocked by default |
| ApptsAllowOverlap | disables same-op overlap prevention (blockout still checked) |
| ApptsRequireProc | every appointment needs >=1 proc; empty appts auto-deleted |
| ApptAllowFutureComplete / ApptAllowEmptyComplete / ApptPreventChangesToCompleted | completion rules |
| BrokenApptProcedure (0 None,1 Missed D9986,2 Cancelled D9987,3 Both) / BrokenApptAdjustment / BrokenAppointmentAdjustmentType / BrokenApptCommLog / BrokenApptRequiredOnMove | break behaviors |
| UnscheduledListNoRecalls | recall appts cannot go to unsched list |
| PlannedApptTreatedAsRegularAppt, PlannedApptDaysPast/Future | planned tracker |
| ApptModuleProviderPrompt (EnumApptProvPrompt) | prompt on provider change when moving |
| ApptSecondaryProviderConsiderOpOnly | hygienist forced from op defaults |
| ApptSchedEnforceSpecialty (0/1/2) | specialty conflicts |
| InsChecksFrequency | frequency-limit warnings on schedule |
| AppointmentSearchBehavior (0 ProviderTime, 1 ProviderTimeOperatory) | search semantics |
| Recall*: RecallTypeSpecial*, RecallAgeAdult, RecallExcludeIfAnyFutureAppt, RecallDaysPast/Future, RecallMaxNumberReminders, RecallShowIfDays*Reminder, RecallTypesShowingInList | recall list |
| Reactivation*: DaysPast, ContactInterval, CountContactMax | reactivation list |
| ApptConfirm*/ApptRemind*/ApptThankYou*/ApptArrival*/ApptGeneralMessage* | auto-comm enablement + exclusions |
| WebSched* (about 90 prefs) | Web Sched behavior |

---

## 12. Data volume / performance notes
* `appointment`, `schedule`, `scheduleop`, `histappointment` are flagged large tables; period queries `GetPeriodApptsTable` (500+ line SQL assembling grid rows with patient, procs, insurance, ins-verify flags, premed, family balance estimates, lab, appointment fields) must be indexed on (AptDateTime, AptStatus, Op) and (PatNum).
* Recall list and reactivation list queries are heavy joins (patient/guarantor/patplan/inssub/insplan/carrier); the code caches by dictionary then computes display columns in memory; a rebuild should precompute `recall.DateScheduled` (already denormalized) and store reminder counts.
* Cache: Operatories, AppointmentTypes, AppointmentRules, ProcApptColors, ApptReminderRules, AutoCommExcludeDates, Reactivation (short list), Recall types are in-memory caches invalidated by `Signalod` InvalidType.

---

## 13. Open questions / gotchas for rebuild

1. **eConnector/HQ dependency**: reminders/confirmations/Web Sched pages/SMS are implemented by closed HQ services plus a background service not in this repo (only `ConfirmationRequests`, `Arrivals`, `AsapComms.CreateSendList`, tag replacers, and the row schemas exist). Feature parity requires choosing your own SMS/email provider, a hosted booking site, and reproducing rule evaluation (window = `TSPrior`, `DoNotSendWithin`, exclusion dates, opt-outs, sent-row idempotency keyed by appointment datetime). The exact eligibility scan is not visible in code reviewed - confirm with the product owner.
2. **`ListScheduledApptStatuses`** definition not read; verify exactly which statuses block overlaps (assumed Scheduled/Complete/PtNote/PtNoteCompleted). Same for `ApptStatus.ASAP` (4) which is deprecated but may exist in old data.
3. **Potential bug**: `Appointments.TryAdjustAppointment` loops try each visible op but pass `appointment.Op` into `TryAdjustAppointment_HasOverlap` instead of `opNum`; do not replicate.
4. **Appointment `Confirmed` is both confirmation state and check-in state** (Def category ApptConfirmed). Triggers (`AppointmentTime*Trigger` prefs) map a Def to timestamp stamping. Keep Defs user-configurable; seed "Unconfirmed" as first Def (code uses first Def as unconfirmed - `GetUnconfirmedStatus`).
5. **`NextAptNum` naming**: really "PlannedAptNum" on the scheduled appt; planned appt has `AptStatus=Planned` and procs reference it with `procedurelog.PlannedAptNum`. Legacy `plannedappt` table is deprecated; migrations should read from `appointment.ItemOrderPlanned`.
6. **Dual representation of time**: pattern stored in 5-min chars but UI/prefs use 5/10/15; procedure and recall type patterns are stored in the *office's increment at save time* (comment in `GetApptTimePatternFromProcPatterns`), so patterns can be inconsistent if the increment pref changes. A rebuild should normalize all stored patterns to 5-min.
7. **Interval packing** (`RecallInterval` single int) needs a defined bit layout (see `Interval.cs`); migration must unpack/repack.
8. **Recall DateDue vs DateDueCalc semantics**: user override must survive sync unless previous date changes; `IsDisabled` forces empty DateDue; `DisableUntilBalance/Date` interplay is evaluated in the list (post-query) logic - re-read `Recalls.GetRecallList` lines ~470-650 before porting.
9. **Clinic-specific behavior** is pervasive (`HasClinicsEnabled`); `ClinicNum=0` can mean "all clinics" (schedule Practice type, views, rules) or "unassigned" (operatories, patients). Disambiguate per table.
10. **Week-by-week blockout cloning** uses ApptView ops, so blockout copy is tied to view definitions.
11. **SecurityHash** on appointments only validated for dates after a "hashing start date" (`Misc.SecurityHash.GetHashingDate`); decide whether to keep tamper detection.
12. **Time zones**: confirmation expiry uses `SecondsFromEntryToExpire` because HQ and customers are in different zones; treat appointment times as local-clinic naive datetimes and store clinic time zone explicitly in a rebuild.
13. **Broken appointments semantic overload**: Broken status, procedures D9986/D9987 (charted complete), adjustment, commlog, `histappointment` Missed/Cancelled and unscheduled-list inclusion are separate toggles; reports rely on histappointment.
14. **HL7/API/mobile** use the same `UpsertApptFromWeb` validations as Web Sched; keep one code path for validation (`ValidateApptForWeb`).
15. **Plugin hooks** (`Plugins.HookAddCode`) appear inside scheduling, pattern calc, and provider assignment; third-party customizations may depend on them.
16. Items not verified in this pass (read only headers/summary): `FormApptEdit` full validation list, `GetPeriodApptsTable` column set, `AsapComms.CreateSendList` send-mode details, `Providers.GetProvidersForWebSched`, `Reactivations` contact-type Def seeding, ortho schedules (`OrthoSchedules.cs`), `ScheduledProcess` (auto-scheduled recurring procedures), `TimeAdjust/TimeCardRule` (belong to HR/time-clock).
