# 05 - Practice Administration, Platform & Integrations (Open Dental 24.3)

Scope: Manage module, security, provider/employee/clinic setup, time clock, tasks, messaging (signals, email, SMS, letters), reports/dashboards, supplies/equipment, wiki, setup/preferences/definitions, program links (bridges), HL7, API/FHIR, eServices/mobile, multi-office (Central Manager, replication), server architecture, DB maintenance/upgrade, licensing, alerts, automation.
Source of truth: C# code under `/home/user/opendental` (OpenDentBusiness/TableTypes, Data Interface, Reports, Bridges, WebBridges, OpenDental/Forms, Main Modules). Items marked **(inferred)** come from names/summaries rather than a full read of the implementation.

---

## 1. Domain summary

Open Dental is a Windows Forms (.NET) desktop practice-management client over a MySQL/MariaDB database, with an optional ASP.NET "middle tier" (OpenDentalServer) that fronts the DB for remote clients. This domain is everything that is not clinical/billing core: who may log in and do what (security), how the practice is organized (providers, employees, clinics, schedules, time clock), internal collaboration (tasks, signals, email, SMS), reporting, configuration (about 1,270 `PrefName` preferences, 56 definition categories, display fields, printers, computers), integrations with ~150 third-party programs ("Program Links"/bridges), standards interfaces (HL7, FHIR/REST API, X12 handled elsewhere), cloud "eServices" (Web Sched, eClipboard, patient portal, texting, mobile), multi-database management (Central Manager, replication), and platform operations (schema versioning, DB maintenance, backups, licensing, alerts).

Key architectural facts a rebuild team must internalize:
1. **Everything is data-driven by a tiny set of generic tables**: `preference` (key/value, ~1,270 keys), `definition` (category + ordered items, 56 categories), `grouppermission` (permission rows with optional FKey), `userodpref` (per-user key/value), `clinicpref` (per-clinic override of selected prefs), `programproperty` (per-bridge, per-clinic, per-computer key/value).
2. **Cache + Signal invalidation**: every setup table is cached in memory on each client; a `signalod` row with an `InvalidType` tells all clients/middle tier to refresh that cache. Polling is the "push" mechanism.
3. **Audit-first**: `securitylog` records almost every meaningful edit tagged with a permission type; many permissions exist purely as audit tags (no UI).
4. **Permission = (group, PermType, optional FKey, optional date/days limit)**, evaluated centrally by `Security.IsAuthorized`, plus a global lock date.
5. **Clinics ("multi-location") are an overlay**: `EasyNoClinics` pref + at least one non-hidden clinic turns it on; users can be restricted to clinics; many tables carry `ClinicNum`.
6. **Client uses `Meth.*` reflection to proxy any S-class method through the middle tier** (see Solution architecture).

---

## 2. Solution architecture overview

### 2.1 Projects in `OpenDental.sln`
In repo (present on disk):
| Project | Role |
|---|---|
| `OpenDental` | Main WinForms client (~831 `Form*.cs`), main modules (Appointments, Family, Account, TreatPlan, Chart, Images, Manage in `OpenDental/Main Modules`), menus (`FormOpenDentalMenus.cs`), local bridge launchers (`OpenDental/Bridges`: DrCeph, HouseCalls, IAP, Oryx, PatienteBill, Trojan print, Trophy name pick), reporting forms (`Forms Reports`, `ReportingComplex`, `ReportingForRdl`). |
| `OpenDentBusiness` | Business layer + data layer, shared by client AND server. `TableTypes/` (424 files: POCO per table + enums), `Crud/` (459 generated CRUD classes), `Data Interface/` (the "S-classes": static `Xs` classes per table with logic), `Db Multi Table/` (cross-table logic: AccountModules, ChartModules, Ledgers, Security, ProcEdit...), `Reports/` (Rp*.cs data builders), `Bridges/` + `WebBridges/` (outbound integrations), `Eclaims/` + `X12/` (claims), `HL7/`, `EForms/`, `WebTypes/` (eServices DTOs, Web Forms tables, AutoComm, push notifications, eConnector), `Remoting/` (middle tier DTO plumbing), `Cache/`, `Misc/` (ConvertDatabases*.cs = schema migrations, Authentication, SecurityHash, FHIRUtils...), `InternalTools/` (HQ-only: Job Manager, Phones, Cloud billing, OpenAi, Web chat; skip for rebuild). |
| `OpenDentalServer` | ASP.NET ASMX web service (`ServiceMain.asmx.cs` exposes ONE method `ProcessRequest(string dtoString)`); loads `OpenDentalServerConfig.xml` (DB host/user/pwd, low-privilege user for ad-hoc queries, `ApplicationName`). This is the "middle tier" (MT). |
| `xCodeBase` (`CodeBase`) | UI utilities, threading (`ODThread`), logging, ODException, file utils. |
| `xDataConnectionBase` | Low-level MySQL access (`DataConnection`, `MySqlHelper`, `QueryMonitor`, `SIn/SOut`, `CentralConnectionBase`). |
| `xCrudGenerator` | Developer tool: reads `[CrudTable]/[CrudColumn]` attributes on TableTypes and emits `Crud/*Crud.cs` plus schema SQL (insert/update/select/sync/`ListToTable`). |
| `OpenDentalWpf`, `WpfControlsOD` | WPF controls, newer "Frm*" windows (e.g. `FrmChildCareMap`), and `WpfControlsOD/Bridges/*.cs` = the ~120 per-vendor bridge launchers (Dexis, VixWin, Cerec, Romexis...). |
| `OpenDentalGraph` | Graphical reports + Dashboard widgets (GraphIncome, GraphQuantityOverTime, Production, BrokenAppt, HqMessagesRealTime). |
| `RdlEngine`, `RdlViewer`, `RdlDesign` | Embedded RDL (SSRS-style) report definition engine/viewer/designer used for custom/RDL reports. |
| `ODR` | "OD Reports" library: parameterized query-to-report objects for 3rd-party/custom report authors (`Query`, `Parameter`, `Aggregate`, `MakeReadable*`). |
| `CentralManager` (`xCentralManager`) | Separate WinForms app (CEMT) for managing many OD databases: connections, connection groups, cross-DB security/users/groups sync, patient search/transfer, consolidated prod/inc report. |
| `OpenDentHL7` | Windows service (`ServiceHL7`) that polls HL7 in/out folders (eCW legacy `EcwOld`), parses/produces HL7 per `HL7Def`. |
| `ServiceManager` | Admin tool: manage Windows services (OpenDentalService, eConnector, HL7) and IIS web.config settings. |
| `MySQLManager` | GUI for MySQL user/privilege setup. |
| `DatabaseIntegrityCheck` | Standalone DB check tool (mirrors DBM). |
| `UpdateFileCopier` | Copies updated binaries into the install dir during self-update; hosts `ODCloudClient` for Cloud launch. |
| `OpenDentalCloud` | Cloud storage abstraction for the A-to-Z image folder: `InDatabase`, `LocalAtoZ`, `DropboxAtoZ`, `SftpAtoZ`. |
| `MobileWeb` | Legacy ASP.NET mobile site (patient/appointment/pharmacy lists, login) - largely superseded by ODMobile/ODTouch apps. |
| `SparksToothChart`, `Direct2dWrapper`, `TestToothChart` | Tooth chart rendering (OpenGL / Direct2D). |
| `WebCamOD`, `PasswordVaultWrapper`, `QueryExecutor`, `SlowQueryLogTool`, `JobManagerDashboard`, `DocumentationBuilder`, `PluginExample`, `Macros` | Misc tools (webcam, Windows credential vault, ad-hoc SQL runner, slow-log analysis, HQ job dashboard, docs, plugin sample). |
| `UnitTests`, `UnitTestsCore`, `OpenDentBusiness.Tests` | Test projects. |
| `DataClassesOld`, `packaging` | Legacy classes; Linux/Debian packaging (`BUILDING.Linux`, `Makefile`). |

Referenced by the .sln but NOT in this repo (closed/other repos): `xEHR` (EHR/MU module), `xODApi` (the REST API server), `OpenDentalWebApps` (WebCore, Socket, ODXam mobile, WebApis), `xBridges` (additional bridge assemblies), `xCDT`/`xODCrypt` (crypto/license), `OpenDentalHelp`, `xImagingDeviceManager`, `VirtualWeb`. A rebuild must treat these as black boxes whose contracts are the DB tables + HTTP endpoints documented below.

### 2.2 Client/server model - three connection modes
`RemotingClient.MiddleTierRole` (`Cache/EnumMiddleTierRole.cs`):
- **ClientDirect**: workstation connects straight to MySQL using creds from `FreeDentalConfig.xml` (`<DatabaseConnection>`: ComputerName, Database, User, Password, NoShowOnStartup) - the classic small-office mode. Passwords are only obfuscated, not secret.
- **ClientMT**: workstation holds only `<ServerConnection>` (URI, port, database) and sends every data call as a serialized DTO to `OpenDentalServer`. DB creds exist only on the server (`OpenDentalServerConfig.xml`, optionally `<AppName>Config.xml` per IIS virtual path to host many DBs).
- **ServerMT**: the OpenDentBusiness dll running inside IIS.
Also `ConnectionTypes` in `activeinstance`: Direct, MiddleTier, Thinfinity, AppStream (Open Dental Cloud variants).

**The `Meth` pattern** (`Remoting/Meth.cs`; "Jordan is the only one allowed to edit"): the first line of every S-class method is `if(RemotingClient.MiddleTierRole==ClientMT){ return Meth.GetObject<T>(MethodBase.GetCurrentMethod(), args...); }`. `Meth` builds a `DtoObject` (method full name by reflection + typed params + `Credentials{Username, Password}` + `ComputerName`), XML-serializes, POSTs to `ServiceMain.ProcessRequest`; the server `DtoProcessor.ProcessDto`:
1. one-time init; loads DB config file; sets role=ServerMT;
2. verifies `OpenDentBusiness` assembly version == `ProgramVersion` pref (else "Version mismatch" - clients and DB must match exactly);
3. every 6 s processes `signalod` rows itself and refreshes caches;
4. re-authenticates EVERY request with `Userods.CheckUserAndPassword` (no session token for the main client; pwd kept in memory as `Security.PasswordTyped`), sets thread-static `Security.CurUser`/`CurComputerName`;
5. dispatches via reflection to the same S-class method, returning `DtoGetTable/GetDS/GetObject/GetVoid/GetLong/GetInt/GetString/GetBool/GetTableLow` results. `GetTableLow` runs raw SQL with the *low-privilege* MySQL user (read-only) - used for User Queries.
Rebuild implication: replace with a conventional authenticated REST/gRPC API with per-endpoint authorization; keep the same logical operations.

### 2.3 Data access pattern (CRUD framework)
- One POCO per table in `TableTypes/` decorated `[CrudTable(TableName, IsSynchable, IsDeleteForbidden, IsMissingInGeneral)]` and `[CrudColumn(IsPriKey, SpecialType: DateT/IsText/EnumAsString/TimeSpanNeg/CleanText..., IsNotCemtColumn, IsCemtSyncKey)]`.
- Generated `Crud/XCrud.cs`: `Insert/InsertNoCache/Update(new,old)` (diff-based - only changed columns written)/`Delete/SelectOne/SelectMany/TableToList/ListToTable/Sync(listNew,listDB)` (for synchable setup lists).
- S-classes (`Data Interface/Xs.cs`) hold business logic; UI never touches SQL. Cross-table logic in `Db Multi Table/`.
- Primary keys are `long` auto-increment (`RandomPrimaryKeys` pref + `ReplicationServer` ranges for multi-master replication).
- Setup tables are cached via `CacheListAbs/CacheDictAbs` (read lock/write lock, `Cache.Refresh(InvalidType[])`, `FillCacheIfNeeded`). Prefs: `PrefC.GetBool/GetInt/GetString/GetDate(PrefName)`.
- Enums stored as int or (selected) as strings (`ProgramName` in `program.ProgName`, `WatchTable` in apisubscription).
- Ad-hoc `Db.GetTable/NonQ/GetScalar` raw SQL is used widely in S-classes (MySQL-specific: `DbHelper.Now()`, `LIMIT`, `GROUP BY` semantics).
- Optional **read-only reporting server** (`ReportingServerCompName/DbName/Uri`, `ReadOnlyServer*` prefs) and **query monitor** for slow queries.

### 2.4 Schema versioning / upgrades
- `preference.ProgramVersion` is the DB version; `DataBaseVersion`, `MySqlVersion`, `UpdateInProgressOnComputerName`, `UpdateCode` also tracked.
- Migrations are hand-written C# methods named `To<Major>_<Minor>_<Build>()` in `Misc/ConvertDatabases1..8.cs` (~816 methods: 141+104+64+36+99+123+159+90), discovered by reflection (`ConvertDatabases.GetAllVersions`), sorted by version, run sequentially up to `LatestVersion` (24.3.x tail seen: `To24_3_49/53/63`). They run raw SQL (`ALTER TABLE`, `INSERT` into preference/definition/displayreport/program rows) and may seed data. `LargeTableHelper` handles altering huge tables. `updatehistory` logs each program update (version, signature). Client auto-update: `FormUpdate`, `UpdateFileCopier`, `UpdateServerAddress` prefs (+ proxy prefs); `UpdateInstall` permission gates it.
- Clients refuse to run if their version != DB version (they prompt to upgrade or to download the DB's version).
- `SecurityHash` (since 2025-03-27) writes tamper-evident hash columns on paysplit, claimproc, patient, appointment, claim, payplan after conversion; `GroupPermission` also tracked by `securityloghash`.

### 2.5 Other runtime services
- **OpenDentalService** (Windows service; `OpenDentalServiceComputerName/Heartbeat` prefs): runs scheduled work (recall sync, insurance batch verify, statements via `scheduledprocess`, reports from clearinghouses, eService polling, CareCredit, Transworld sends...). One instance per DB; alerts fire if multiple (`MultipleOpenDentalServices`).
- **eConnector** (HQ-hosted listener + local service in `OpenDentBusiness/WebTypes/eConnector`): bridge between the office DB and Open Dental HQ cloud services (Web Sched, texting, eClipboard, payments, email hosting). `EConnectorEnabled`, `EServiceListenerEnabled`, `CustListener*` prefs; `EServiceSignal` rows report health; `Userod.EServiceType` creates "phantom" users (EConnector, Broadcaster, BroadcastMonitor, ServiceMainHQ, OpenDentalService, OpenDentalAPIService) that bypass normal permission checks for allow-listed perms.
- **Open Dental Cloud / Thinfinity / AppStream**: hosted desktop; `CloudAllowedIpAddresses`, `CloudSessionLimit`, `cloudaddress` table, `AllowLoginFromAnyLocation`, `CloseOtherSessions`, `Zoom` permissions; `ODCloudClient` for local file launch.

---

## 3. Security (Users, Groups, Permissions, Audit)

### 3.1 Purpose
Authenticate users, grant group-based permissions (optionally scoped by date/age or object FK), restrict clinic access, lock historical data, and keep a tamper-evident audit trail (HIPAA).

### 3.2 Features
- Users (`Userod`): username/password (hashed), hidden flag, linked Provider (`ProvNum`), Employee (`EmployeeNum`), default clinic, clinic restriction, task inbox list, AD domain login (`DomainUser`, prefs `DomainLoginEnabled/Path/ObjectGuid`), badge ID for time clock/kiosk (`BadgeId`, pref `SecurityBadgesRequirePassword`), mobile PINs (`MobileWebPin`, `EClipboardClinicalPin`), forced password reset, strong-password enforcement.
- User groups; users may belong to several groups (permission = union); `UserGroupAttach`.
- Group permissions with optional **date/days limits** ("only if item newer than N days or date X") for permissions flagged `PermTakesDates`.
- **Global lock date** (`SecurityLockDate`) or rolling days (`SecurityLockDays`) blocking edits to financial/sheet/commlog data; admin bypass unless `SecurityLockIncludesAdmin`; some proc codes/sheet defs may be flagged bypass; `AccountingLockDate` separate for accounting entries.
- Passwords: hash types None/MD5/MD5_ECW/SHA3_512 stored as `HashType$Salt$Hash`; legacy hashes silently upgraded to SHA3-512 on successful login. Strong password rule (`PasswordsMustBeStrong`): >=8 chars, upper, lower, digit, optional special (`PasswordsStrongIncludeSpecial`); `PasswordIsStrong` flag per user; `PasswordsWeakChangeToStrong`; API always requires strong.
- Lockout: 5 consecutive failures within 5 minutes locks the account for 5 minutes (hard-coded; `Userod.FailedAttempts` byte, `DateTFail`); admin can clear. Failure counters reset on success; `DateTLastLogin` recorded. `loginattempt` table does the same for web users (patient portal etc.) keyed by username + `UserWebFKeyType`.
- Auto log-off: `SecurityLogOffAfterMinutes` (0 = off) with `SecurityLogOffAllowUserOverride` (per-user setting), `SecurityLogOffWithWindows`; `Security.DateTimeLastActivity` updated on UI activity; log source `AutoLogOff` used when the app must force-close blocked forms. Users also get `UserLogOnOff` audit entries.
- Per-user clinic restriction: `Userod.ClinicIsRestricted` + `UserClinic` rows; `UnrestrictedSearch` permission lets restricted users search all clinics; `PatientSelectFilterRestrictedClinics` pref.
- Patient-level restriction: `PatRestriction` (`ApptSchedule` = patient cannot be scheduled without override; permission `PatientApptRestrict`), `ArchivedPatientEdit/Select`.
- Masking PHI: `PatientSSNMasked`, `PatientDOBMasked` prefs; `PatientSSNView`/`PatientDOBView` permissions unmask temporarily and log.
- Security admin rule: at least one user must hold `SecurityAdmin`; `AddNewUser` separately grantable ("Security Add User" menu).
- Default group for new users: `DefaultUserGroup` pref. Dental-school groups: `SecurityGroupForStudents/Instructors`.
- Cloud: IP allow-list, session limit, forced password reset (`CloudPasswordNeedsReset`).
- Central Manager syncs users/groups/permissions across DBs (`UserNumCEMT`, `UserGroupNumCEMT`, `IsCemtSyncKey`).
- Audit trail UI (Tools > Audit Trail, perm `AuditTrail`; patient-scoped trails in Chart/Account; `AuditTrailEntriesDisplayed`, `AuditTrailUseReportingServer`), purge by date (`DeleteBeforeDateInclusive`), `SecurityLogHash` per log row.
- Query-level protections: User Query forbids non-SELECT unless `CommandQuery`; unreleased queries need `UserQueryAdmin`; `QueryMonitor` permission.

### 3.3 Actors
Security admin, office manager, any logged-in user (self password change via File > User Password), eService phantom users, Central Manager admin, API clients (via API key + `SecurityLog` tagged `LogSources.API`).

### 3.4 Key flows
1. **Login**: choose user from list (or manual entry when `UserNameManualEntry`) -> password -> `Userods.CheckUserAndPassword` (case-insensitive username, lock check, hash verify, upgrade hash, update fail counters) -> if `IsPasswordResetRequired` or weak under strong policy force change -> set `Security.CurUser` -> `UserLogOnOff` log -> load user prefs, clinic default, task inbox, signals.
2. **Permission check**: `Security.IsAuthorized(perm, date?, suppress?, fKey?)` -> eService phantom allow-list -> `GroupPermissions.HasPermission(user, perm, fKey)` (any of user's groups) -> accounting lock date (for AccountingCreate/Edit) -> `IsGlobalDateLock` (only for a fixed set: AdjustmentCreate/Edit, PaymentCreate/Edit, ProcComplCreate/Edit/StatusEdit, InsPayCreate/Edit, SheetEdit/Delete, CommlogEdit, PayPlanEdit; skipped for admin unless `SecurityLockIncludesAdmin`, and for proc codes/sheet defs flagged bypass) -> per-permission date/days limit (`GetDateLimit` = least restrictive across groups; min-date items special-cased).
3. **Grant permission**: Security window -> pick group -> check permission (+ optional "newer than" date/days) -> row in `grouppermission`; absence of row = denied. `AdjustmentTypeDeny` inverts: row means DENY for that adjustment type (FKey = DefNum). `Reports` permission with FKey=`DisplayReportNum` grants a single report; FKey 0 = all reports. `DashboardWidget` FKey = widget id.
4. **Failed login**: increment counter, 5th failure sets lock window; message "Account has been locked due to failed log in attempts".
5. **Auto logoff**: timer compares now vs last activity; closes forms, logs `AutoLogOff`, returns to login.
6. **Audit write**: `SecurityLogs.MakeLogEntry(permType, patNum, text, fKey?, source?)` -> insert row with user, computer name (client's, even via MT), timestamp, `LogHash`.

### 3.5 Key data entities
- `userod`: UserNum PK; UserName; Password (`HashType$Salt$Hash`); EmployeeNum, ProvNum, ClinicNum (default), ClinicIsRestricted, TaskListInBox, IsHidden, DefaultHidePopups, InboxHidePopups, PasswordIsStrong, IsPasswordResetRequired, FailedAttempts, DateTFail, DateTLastLogin, DomainUser, MobileWebPin(+failed attempts), EClipboardClinicalPin, BadgeId, AnesthProvType, UserNumCEMT.
- `usergroup`(UserGroupNum, Description, UserGroupNumCEMT); `usergroupattach`(UserNum, UserGroupNum); `userclinic`(UserNum, ClinicNum).
- `grouppermission`: GroupPermNum, UserGroupNum FK, PermType (enum), NewerDate, NewerDays, FKey.
- `securitylog`: SecurityLogNum, PermType, UserNum, LogDateTime, LogText, PatNum, CompName, FKey (meaning depends on PermType), LogSource (enum below), PatientName (snapshot), LogHash, DefNum/DefNumError (error code defs), DateTPrevious (previous entity date for lock-date reasoning). `securityloghash` side table.
- `sessiontoken` (SessionTokenHash, Expiration, TokenType: PatientPortal, MobileWeb, ODHQ, PatientPortalVerifyUser; FKey) for web/mobile; `userweb` (patient portal credentials; PasswordResetCode, RequirePasswordChange...); `loginattempt`; `userodpref` (UserNum, Fkey, FkeyType, ValueString, ClinicNum).
- `UserOdFkeyType` examples: ImageCategoryExpanded, ClinicLast, WikiHomePage, AutoNoteExpandedCats, TaskCollapse, CommlogPersist*, PerioCurrentExamOnly, SmsGroupBy, TaskListBlock, Program (DoseSpot user id), SuppressLogOffMessage, AcctProcBreakdown, ProgramUserName/ProgramPassword, Dashboard.
- `LogSources`: None, WebSched, InsPlanImport834, HL7, DBM, FHIR, PatientPortal, WebSchedNewPatAppt, AutoConfirmations, Diagnostic, MobileWeb, CanadaEobAutoImport, WebSchedASAP, OpenDentalService, BroadcastMonitor, AutoLogOff, ODMobile, TextMessaging, CareCredit, WebSchedExistingPatient, eRx, SignupPortal, EmployerImport834, API, ClaimReceiveAutomatic, PaymentPortal.

### 3.6 Complete permission list (`EnumPermType`, stored as int in `grouppermission.PermType` / `securitylog.PermType`; DO NOT renumber)
"Date" = supports date/days limit. "Audit" = tracking-only, no UI grant. "HQ" = Open Dental-company internal only (skip in rebuild).

**Module access**
1 AppointmentsModule, 2 FamilyModule, 3 AccountModule, 4 TPModule (Treatment Plan), 5 ChartModule, 6 ImagingModule, 7 ManageModule - open the module. 127 MobileWeb - ODTouch/mobile access.

**Setup / admin / system**
8 Setup (wide range of setup windows); 11 ChooseDatabase; 24 SecurityAdmin (>=1 user must have); 28 Backup; 91 EServicesSetup (also starts listener monitor on login); 152 ReplicationSetup; 158 AddNewUser; 212 ManageHighSecurityProgProperties; 220 DefEdit; 221 UpdateInstall; 226 SecurityGlobal (audit: global lock date changes); 229 SetupWizard; 230 ShowFeatures; 231 PrinterSetup; 233 ClinicEdit; 138 GraphicsEdit; 121 GraphicsRemoteEdit (audit); 199 Zoom; 195 CloseOtherSessions; 206 AllowLoginFromAnyLocation (cloud); 258 LicenseAccept (audit); 225 ApiSubscription (audit); 234 ApiAccountEdit (HQ); 235/236 RegistrationKeyCreate/Edit (audit); 255 BadgeIdEdit; 262 ChartViewsEdit; 176 FAQEdit; 179 SupplementalBackup (audit); 192 QueryMonitor; 160 RepeatChargeTool.

**Audit/trail & reports**
19 UserQuery; 87 UserQueryAdmin; 151 CommandQuery (non-SELECT SQL); 22 Reports (FKey=DisplayReportNum for per-report); 39 ReportProdInc (deprecated); 59 GraphicalReports; 107 GraphicalReportSetup; 132 ReportProdIncAllProviders; 133 ReportDaily (deprecated); 134 ReportDailyAllProviders; 173 DashboardWidget; 122 AuditTrail; 247 ViewAppointmentAuditTrail; 171 AgingRan (audit); 183 FamAgingTruncate (audit); 126 StatementPatNumMismatch (audit).

**Appointments / schedule**
12 Schedules; 13 Blockouts; 25 AppointmentCreate; 26 AppointmentMove; 27 AppointmentEdit; 96 AppointmentCompleteEdit; 237 AppointmentDelete; 238 AppointmentCompleteDelete; 245 AppointmentResize; 120 ApptConfirmStatusEdit; 52 EcwAppointmentRevise; 239 AppointmentTypeEdit (audit); 156 RecallEdit (audit); 180 WebSchedRecallManualSend (audit); 135 PatientApptRestrict; 143 PopupEdit; 178 TaskReminderPopup (audit).

**Patient / family / referral**
106 PatientCreate; 108 PatientEdit; 94 PatientMerge; 129 PatPriProvEdit; 131 PatientBillingEdit; 165 ArchivedPatientEdit; 249 ArchivedPatientSelect; 164 UnrestrictedSearch; 181 PatientSSNView; 182 PatientDOBView; 263 SuperFamilyDisband; 205 EmployerCreate; 80 PatientFieldEdit (audit); 98 RequiredFields (audit: saved with required fields missing); 54 ReferralAdd; 130 ReferralEdit; 56 RefAttachAdd; 57 RefAttachDelete; 99 ReferralMerge.

**Chart / procedures / clinical**
23 ProcComplCreate (incl. set complete); 10 ProcComplEdit (deprecated); 117 ProcComplEditLimited (deprecated); 185 ProcCompleteStatusEdit; 186 ProcCompleteAddAdj; 187 ProcCompleteEditMisc; 188 ProcCompleteNote; 189 ProcCompleteEdit; 163 ProcExistingEdit (EO/EC); 49 ProcDelete (non-complete); 46 ProcEditShowFee; 64 ProcFeeEdit (audit); 100 ProcEdit (audit: IsCpoe flag); 53 ProcedureNoteFull; 146 ProcedureNoteUser; 147 GroupNoteEditSigned; 103 AccountProcsQuickAdd; 157 ProcCodeEdit; 60 AutoNoteQuickNoteEdit; 63 ProblemDefEdit; 45 PerioEdit; 257 PerioEditCopy; 79 OrthoChartEditFull; 145 OrthoChartEditUser; 9 RxCreate; 76 RxEdit; 219 RxMerge; 214 MedicationDefEdit; 102 MedicationMerge; 215 AllergyDefEdit; 253 AllergyMerge; 71 PatProblemListEdit; 72 PatMedicationListEdit; 73 PatAllergyListEdit; 74 PatFamilyHealthEdit; 70 MedicalInfoViewed (audit); 207 LogDoseSpotMedicationNoteEdit (audit); 38 TreatPlanEdit; 82 TreatPlanDiscountEdit (audit); 123 TreatPlanPresenterEdit; 162 TreatPlanSign; 42 SheetEdit; 136 SheetDelete; 259 EFormEdit; 260 EFormDelete; 200 FormAdded; 194 WebFormAccess; 43 CommlogEdit; 193 CommlogCreate; 166 CommlogPersistent (HQ); 6-module imaging: 44 ImageDelete; 89 ImageEdit (audit); 201 ImageExport; 202 ImageCreate.

**Billing / financial / insurance**
15 PaymentCreate; 16 PaymentEdit; 17 AdjustmentCreate; 18 AdjustmentEdit; 47 AdjustmentEditZero; 222 AdjustmentTypeDeny (deny-by-row, FKey=adjustment DefNum); 36 InsPayCreate; 37 InsPayEdit; 14 ClaimSentEdit; 104 ClaimSend; 118 ClaimDelete; 150 ClaimEdit (audit); 159 ClaimView; 95 ClaimHistoryEdit; 125 ClaimProcReceivedEdit; 140 ClaimProcClaimAttachedProvEdit; 252 ClaimProcFeeBilledToInsEdit; 119 InsWriteOffEdit; 137 UpdateCustomTracking; 153 PreAuthSentEdit; 174 NewClaimsProcNotBilled; 55 InsPlanChangeSubsc; 65 InsPlanChangeCarrierName (audit); 88 InsPlanChangeAssign; 109/110 InsPlanCreate/Edit; 111/112 InsPlanCreateSub/EditSub; 113/114 InsPlanAddPat/DropPat; 115 InsPlanVerifyList; 139 InsPlanOrthoEdit; 141 InsPlanMerge; 144 InsPlanPickListExisting; 128 PatPlanCreate (audit); 142 InsCarrierCombine; 58 CarrierCreate; 224 CarrierEdit; 169 InsuranceVerification; 62 Billing; 223 StatementCSV; 30 DepositSlips; 33 Accounting; 31 AccountingEdit; 32 AccountingCreate; 116 SplitCreatePastLockDate; 149 PayPlanEdit; 208 PayPlanChargeDateEdit; 248 PayPlanChargeEdit (audit); 161 DiscountPlanAddDrop; 184 DiscountPlanMerge; 209 DiscountPlanAdd; 210 DiscountPlanEdit; 170 CreditCardMove; 213 CreditCardEdit; 246 CreditCardTerminal (audit); 196/197/198 RepeatChargeCreate/Update/Delete; 211 AllowFeeEditWhileReceivingClaim; 92 FeeSchedEdit; 93 ProviderFeeEdit; 154 LogFeeEdit (audit; FKey=FeeNum); 155 LogSubscriberEdit (audit); 168 SalesTaxAdjEdit (HQ).

**Providers / staff / time**
51 ProviderEdit; 232 ProviderAdd; 101 ProviderMerge; 124 ProviderAlphabetize; 29 TimecardsEditAll; 40 TimecardDeleteEntry; 190 ProtectedLeaveAdjustmentEdit; 191 TimeAdjustEdit (audit); 203 CertificationEmployee; 204 CertificationSetup; 83 UserLogOnOff (audit).

**Messaging / tasks / wiki / email / SMS**
85 EmailSend; 86 WebMailSend; 97 WebMailDelete (audit); 217 TextMessageView; 218 TextMessageSend; 216 Advertising; 66 TaskNoteEdit; 84 TaskEdit (others' tasks); 105 TaskListCreate; 227 EditReadOnlyTasks; 228 TaskDelete; 67 WikiListSetup; 148 WikiAdmin; 261 MobileNotification (audit); 241 WebChatEdit (audit); 242 SupplierEdit; 243 SupplyPurchases (audit); 41 EquipmentDelete; 61 EquipmentSetup; 34 AnesthesiaIntakeMeds; 35 AnesthesiaControlMeds.

**EHR / privacy tracking**
48 EhrEmergencyAccess; 50 EhrKeyAdd (HQ); 68 Copy (audit); 69 Printing (audit); 75 PatientPortal (audit); 175 PatientPortalLogin (audit); 90 EhrMeasureEventEdit; 77 AdminDentalStudents; 78 AdminDentalInstructors; 81 AdminDentalEvaluations.

**HQ-only / internal (ignore for rebuild)** 140s-250s: 166 CommlogPersistent, 167 VerifyPhoneOwnership, 168 SalesTaxAdjEdit, 172 HeadmasterSetup, 177 FeatureRequestEdit, 240 TextingAccountEdit, 244 PreferenceEditBroadcastMonitor, 250 CloudCustomerEdit, 251 ChanSpy, 254 AiChatSession, 256 ChildDaycareEdit. Deprecated/unused: 20/21 StartupSingleUserOld/StartupMultiUserOld, 10, 39, 117, 133.
Permission 0 = None.

### 3.7 Integrations
Active Directory login; Central Manager sync; eConnector phantom users; API keys (`apikey`, `ApiSubscription`); HL7 (log source HL7); Cloud (Thinfinity/AppStream) IP/session controls; Windows credential vault wrapper.

### 3.8 Rebuild priority
- **MVP**: users, groups, permissions list incl. FKey and date/days limits, central `IsAuthorized`, security log with all enum tags, lockout, strong passwords, global lock date, auto-logoff, clinic restriction.
- Phase 2: tamper hashes, AD/SSO, badge login, per-report permissions, masked SSN/DOB unmask logging, Central Manager sync.
- Later: HQ-only perms, eService phantom users (replace by service accounts/scopes).

---

## 4. Providers, Employees, Clinics, Sites, Schedules, Time Clock

### 4.1 Purpose
Model the practice's staff, locations, and working time; feed scheduling, billing (billing/treating provider, per-clinic identifiers), payroll (time cards) and multi-location restrictions.

### 4.2 Features
- **Provider** (clinical/billing entity, independent of Userod): abbreviation, names, specialty (Def `ProviderSpecialties`), fee schedule, color/outline color for appt book, `IsSecondary` (hygienist), `IsHidden`, `IsHiddenReport`, `IsNotPerson` (e.g., "Dr. Practice" placeholder), `IsInstructor`/`SchoolClassNum` (dental school), NPI/State license/DEA/TIN/BlueCross/Medicaid IDs, `TaxonomyCodeOverride`, `ProvNumBillingOverride`, `ProvStatus` (Active/Deleted - `ProviderStatus`; deleted providers are kept for history), `DateTerm`, eRx enabled status (`ErxEnabledStatus`), `EhrMuStage`, Canadian office number/CDAnet flag, Web Sched description/image, hourly production goal, schedule note, `PreferredName`, `CustomID`, `EmailAddressNum` (webmail identity). Order via `ItemOrder` (Alphabetize tool with `ProviderAlphabetize`). Merge providers tool. Provider-clinic overrides: `ProviderClinic` (DEANum, StateLicense, StateRxID, StateWhereLicensed, CareCreditMerchantId per clinic); `ProviderClinicLink` restricts which clinics a provider appears in; `ProviderIdent` (per-payer provider IDs); `ProviderErx`.
- **Employee**: name, `ClockStatus` (text: Home/Working/Lunch/Break...), phone ext, payroll ID, wireless phone, work/personal email, `IsFurloughed`, `IsWorkingHome`, `ReportsTo`. Linked to Userod via `userod.EmployeeNum` (so time card is private to that user unless `TimecardsEditAll`).
- **Clinic**: address blocks (physical, billing, pay-to), phone/fax, `DefaultPlaceService`, `InsBillingProv`, `DefaultProv`, `EmailAddressNum`, SMS contract date/monthly limit, `IsMedicalOnly`, `UseBillAddrOnClaims`, `Region` (Def `Regions`), `ItemOrder`, `IsInsVerifyExcluded`, `Abbr`, `MedLabAccountNum`, eConfirm flags (`IsConfirmEnabled/IsConfirmDefault`, `IsNewPatApptExcluded`), `IsHidden`, `ExternalID`, `SchedNote`, `HasProcOnRx`, `TimeZone`, `EmailAliasOverride`. Clinic list sorted alphabetically optional (`ClinicListIsAlphabetical`), "headquarters" (ClinicNum 0) behavior via `ClinicAllowPatientsAtHeadquarters`; `ClinicTrackLast` remembers last clinic; title bar shows clinic abbreviation.
- **ClinicPref**: (ClinicNum, PrefName, ValueString) overrides for clinic-aware prefs (e.g., eConfirm templates, eClipboard, WebSched settings, ASAP, texting).
- **Site** (`site`): lighter location entity (description, address, ProvNum, PlaceService) for public health/schools; `ShowFeaturePatientClone`, title bar site.
- **Schedules** (`schedule`): provider/practice/employee/blockout/note schedules by date with start/stop, `SchedType` (Practice, Provider, Blockout, Employee, WebSchedASAP), `Status` (Open/Closed/Holiday), `BlockoutType` (Def `BlockoutTypes`), `ScheduleOp` links to operatories, clinic. Set via Setup > Schedules; "View Schedule" button in Manage module shows selected employees/providers.
- **Time clock** (Manage module bottom-left): employee grid, Clock In / Clock Out with status (Home, Lunch, Break - `TimeClockStatus`; event rows for Lunch/Break have `ClockStatus` set), `ClockEvent` rows (TimeEntered1/TimeDisplayed1 in/out pairs with `Note`, `ClinicNum`, `IsWorkingHome`), automatic overtime computation (`OTimeAuto`, `Rate2Auto`, `Rate3Auto`, `AdjustAuto`) vs. manual overrides (`OTimeHours`, `Rate2Hours`, `Rate3Hours`, `Adjust`, `AdjustIsOverridden`), `TimeAdjust` (manual regular/OT/PTO adjustments incl. `IsUnpaidProtectedLeave`, `PtoDefNum` Def `TimeCardAdjTypes`), `PayPeriod` (DateStart, DateStop, DatePaycheck; generation by interval Weekly/BiWeekly/Monthly/SemiMonthly with prefs `PayPeriodIntervalSetting/PayAfterNumberOfDays/PayDay/PayDateBeforeWeekend/ExcludesWeekends`), `TimeCardRule` (per employee or all: over-hours-per-day, after/before time of day, overtime exempt, min clock-in time, weekend rate 3), ADP export (`ADPCompanyCode`, `TimeCardADPExportIncludesName`), prefs `TimeCardOvertimeFirstDayOfWeek`, `TimeCardsUseDecimalInsteadOfColon`, `TimeCardShowSeconds`, `TimeCardsMakesAdjustmentsForOverBreaks`, `TimecardSecurityEnabled`, `TimecardUsersCantEditPastPayPeriods`, `TimecardUsersDontEditOwnCard`, `ClockEventAllowBreak`, `ProviderPayrollAllowToday`. Time card benefits report; Time card manage (all employees, by clinic).
- Provider payroll report (Reports > Standard > Provider Payroll Summary/Detailed) uses prefs `ShowProviderPayrollReport`.

### 4.3 Actors
Office manager/admin (setup, edit all time cards), employee (clock in/out, view own card), provider, payroll clerk.

### 4.4 Key flows
1. **Add provider**: Lists > Providers > Add (`ProviderAdd`) -> set abbr/names/fee schedule/specialty/IDs/color -> optional clinic overrides -> Userod linked later via Security.
2. **Clinic enablement**: add first clinic -> `HasClinicsEnabled` true -> clinic combo bars appear across modules; user defaults (`Userod.ClinicNum`) and restrictions apply.
3. **Clock in**: Manage module -> choose employee (own, or any if permitted) -> Clock In -> `ClockEvents.ClockIn` closes any open event, inserts new row; with `isAtHome` flag; Plugin hook `ContrStaff.butClockIn_Click_ClockIn`. Clock out with status (Home/Lunch/Break) -> row end time set; breaks recorded as separate event rows (isBreaks view).
4. **Time card**: Manage > Time Card (requires pay periods defined) -> `FormTimeCard` per pay period: events, adjustments, weekly totals/OT computed using `TimeCardRule`; `ValidatePayPeriod` ensures no overlap/gaps; export/print; admin "Time Card Manage" for all employees with clinic filter.
5. **Schedule**: Setup > Schedules to build provider/employee/practice schedules & blockouts; copy day/week; Manage > View Schedule for read-only.

### 4.5 Key data entities
`provider`, `providerclinic`, `providerclinicLink`, `providerident`, `employee`, `clinic`, `clinicpref`, `site`, `sitelink`, `schedule`(ScheduleNum, SchedDate, StartTime, StopTime, SchedType, ProvNum, BlockoutType, Note, Status, EmployeeNum, ClinicNum), `scheduleop`, `clockevent`, `timeadjust`, `payperiod`, `timecardrule`, `userclinic`, `cert/certemployee` (staff certifications, Def `CertificationCategories`). Invariants: ProvNum/ClinicNum/EmployeeNum never reused; hidden rather than deleted when referenced; Userod<->Employee<->Provider are all optional links; `ClinicNum=0` = HQ/unassigned.

### 4.6 Integrations
Payroll export (ADP), eRx provider registration (DoseSpot/NewCrop IDs per clinic: `clinicerx`, `providererx`), HL7 provider ids (eCW `EcwID`), Web Sched (provider descriptions), CareCredit merchant id per clinic-provider, CEMT provider sync (prod/inc by provider).

### 4.7 Rebuild priority
MVP: providers, clinics, employees, schedules, user<->provider/employee link. Phase 2: time clock + pay periods + OT rules, ClinicPref overrides, provider-clinic overrides. Later: certifications, sites, ADP export, dental-school instructor fields.

---

## 5. Tasks (internal work queue)

### 5.1 Purpose
Lightweight ticketing/messaging between staff, optionally attached to a patient or appointment, with per-user inboxes, subscriptions, reminders and repeating lists.

### 5.2 Features
- Hierarchy: `TaskList` (folders; `Parent` tree; main trunk + per-user **Inbox** list `Userod.TaskListInBox`), `Task` (description, status New/Viewed/Done, priority Def `TaskPriorities`, patient/appointment link via `ObjectType`+`KeyNum`, `FromNum` (source task for repeats), `UserNum` author, `IsUnread` (derived), `DateTimeEntry/Finished`, `SecDateTEdit`, `IsReadOnly`, `DescriptOverride`, `TriageCategory` (HQ)), `TaskNote` (threaded notes per user), `TaskAttachment` (documents/text), `TaskAncestor` (denormalized ancestor lists for fast "new tasks in subtree" counts), `TaskHist` (audit copy on every edit/note change), `TaskUnread` (per user unread rows), `TaskTaken` (claim-lock JSON), `TaskSubscription` (user subscribes to a TaskList or single Task - subscribed lists appear in the user's trunk and trigger new-task popups).
- Views: Main trunk, Open Tickets (my open), Patient tickets, New for me (`RefreshUserNew`), Reminders, Repeating (Daily/Weekly/Monthly dated lists - `TaskDateType` Day/Week/Month, `TasksUseRepeating` pref), Appointment tasks (`TasksForApptAllowMultiple`).
- **Reminders**: `ReminderType` bit flags (Daily=1, Weekly=2, Monthly=4, Yearly=8, Mon..Sun 16..1024, Once=2048), `ReminderFrequency`, `ReminderGroupId`; completing a reminder copies it to the next due date (`CopyReminderToNextDueDate`/`CalcTaskForwardDate`); popup on due (`TaskReminderPopup` audit).
- Filters: global filter by clinic/region (`TasksGlobalFilterType`), `TaskListAlwaysShowsAtBottom`, `TasksCheckOnStartup`, `TasksShowOpenTickets`, `TaskSortApptDateTime`, `TasksNewTrackedByUser`, `DoLimitTaskSignals`, `EnterpriseManualRefreshMainTaskLists`, `TaskAttachmentCategory`.
- Permissions: `TaskNoteEdit`, `TaskEdit` (others'), `TaskListCreate`, `TaskDelete`, `EditReadOnlyTasks`; owner always may edit own (IsAuthorizedOrOwner).
- Search tasks by text/date/user/list; Go-to patient/appointment from task; "send to" user inbox via Quick message button; Manage module button; docked task window (position in `ComputerPref.TaskDock/TaskX/TaskY`, `TaskKeepListHidden`).
- Signals: task changes emit `Signalod` (`InvalidType.Task`/`TaskPopup`, FKeyType `Task`) so other clients refresh counts/popups (`ProcessSigsIntervalInSecs`).

### 5.3 Actors
Any staff user; office managers; HQ triage staff (ignore).

### 5.4 Key flows
1. **Send task**: Right-click patient/appt -> "Task" or Manage > Tasks -> pick list/user inbox -> create Task (status New, unread for recipients) -> `TaskUnread` rows + signal -> recipient's task button flashes/pop-up unless blocked (`InboxHidePopups`, `TaskListBlock`).
2. **Work a task**: open -> status Viewed -> add notes -> mark Done (`DateTimeFinished`) -> moves out of open lists; `TaskHist` row each change.
3. **Repeating**: Repeating trunk lists tasks per day/week/month; on date, instances are generated from the repeating template task (`FromNum`).
4. **Subscribe**: right-click list -> Subscribe -> `TaskSubscription`; new tasks in list notify.
5. **Delete**: `Tasks.Delete` also clears attachments/notes; permission `TaskDelete`.

### 5.5 Key data entities
`task`, `tasklist`, `tasknote`, `tasksubscription`, `taskancestor`, `taskhist`, `taskunread`, `tasktaken`, `taskattachment`. Enums: `TaskStatusEnum` New/Viewed/Done; `TaskObjectType` None/Patient/Appointment; `TaskDateType` None/Day/Week/Month; `TaskListStatusEnum`; `TaskType` filter All/Reminder/Normal; `EnumTaskFilterType`.

### 5.6 Integrations
Appointments/Patients (go-to, auto-created tasks from eConfirm "callback requested", web forms, insurance verification), Automation, Alerts, HQ triage; API exposes tasks (`GetTasksForApi`).

### 5.7 Rebuild priority
MVP: tasks, task lists, notes, inbox, unread counts, patient/appointment link. Phase 2: subscriptions, reminders/repeating, history, attachments, clinic filtering. Later: HQ triage, taken-locks.

---

## 6. Messaging: Signals, Quick Messages, Email, SMS, Letters

### 6.1 Purpose
Cross-workstation signaling (cache invalidation + staff "buttons"), patient communication via email/SMS/letters/postcards, all logged to Commlog (covered elsewhere).

### 6.2 Features

**Signals (`Signalod`)** - the platform's change-notification bus.
- Columns: SignalNum, SigDateTime, DateViewing (appointment/schedule date being viewed), `IType` (InvalidType), `FKey`+`FKeyType`, `RemoteRole`, `MsgValue`.
- `InvalidType` values (what to refresh): ToothRange, Date, AllLocal, Task, ProcCodes, Prefs, Views, AutoCodes, Carriers, ClearHouses, Computers, InsCats, Employees, Defs, Email, Fees, Letters, QuickPaste, Security, Programs, ToolButsAndMounts, Providers, ClaimForms, ZipCodes, LetterMerge, DentalSchools, Operatories, TaskPopup, Sites, Pharmacies, Sheets, RecallTypes, FeeScheds, PhoneNumbers, Signals, DisplayFields, PatFields, AccountingAutoPays, ProcButtons, Diseases, Languages, AutoNotes, ElectIDs, Employers, ProviderIdents, ShutDownNow, InsFilingCodes, ReplicationServers, Automation, PhoneAsteriskReload, TimeCardRules, Vaccines, HL7Defs, DictCustoms, Wiki, Sops, EhrCodes, AppointmentTypes, Medications, SmsTextMsgReceivedUnreadCount, ProviderErxs, Jobs, JobPermission, StateAbbrs, RequiredFields, Ebills, UserClinics, Appointment, OrthoChartTabs, SigMessages, AlertSubs.
- `KeyType` for FKey: FeeSched, Job, Operatory, PhoneExtension, Provider, SigMessage, SmsMsgUnreadCount, Task, ProcessId, ConfKick, PatNum, UserOd, EmailAddress, ChanSpy, Computer.
- Consumption: each client ticks (timer `ProcessSigsIntervalInSecs`; separate regular-priority vs high-priority watermarks `DateTRegularPrioritySignalLastRefreshed`/`DateTHighPrioritySignalLastRefreshed`; appointment-module watermark `DateTApptSignalLastRefreshed`); queries `signalod WHERE SigDateTime > last AND < NOW()`; clears affected caches; refreshes visible appt book/schedule only if signal's DateViewing/op intersects view. Special: `ShutDownNow` forces all workstations to close (Tools > Shutdown All Workstations). Signals are purged by `SignalLastClearedDate`. `DataValid.SetInvalid(types)` is the writer API.
- Middle tier processes signals itself every 6 s and dedups with a concurrent hash set of processed SignalNums.

**Quick messages (SigMessage / Manage module bottom-right)** - legacy instant messaging between workstations/users.
- `SigButDef` (button definitions per computer: text, index, `SynchIcon`, three element slots), `SigElementDef` (element types User/Extra/Message with LightRow/LightColor/Sound), `SigMessage` (sent message: From/To user, text, timestamps, `AckDateTime`). Buttons produce a coded message to a user/group; recipient sees it in list + sound and acknowledges (Ack). Setup: Setup > Manage > Messaging Buttons; `SignalInactiveMinutes` pref.

**Email**
- `EmailAddress`: SMTP server/port/SSL, username/password, sender address, incoming POP3 server/port, `DownloadInbox`, `UserNum` (per-user address), `WebmailProvNum` (provider webmail identity), OAuth (`AuthenticationType` Google/Microsoft with AccessToken/RefreshToken), plus clinic default (`Clinic.EmailAddressNum`) and practice default (`EmailDefaultAddressNum`, `EmailNotifyAddressNum`, `EmailSenderAddress`).
- `EmailMessage`: PatNum, To/From/Cc/Bcc, Subject, BodyText, HtmlText (`HtmlType` Plain/Html/RawHtml), `SentOrReceived` (Sent, Received, Read, WebMailReceived/Read/Sent/SentRead, SentDirect, ReceivedEncrypted, ReceivedDirect, ReadDirect, AckDirectProcessed/NotSent, SecureEmailSent/ReceivedUnread/Read, SendFailed), `MsgType` source (Manual, Recall, Statement, TreatmentPlan, EConfirmation, EReminder, WebSchedRecall/ASAP, PatPortalInvite/Reset, PaymentReceipt, Promotion, Sheet, Verification, MsgToPay, ThankYou, NewPatThankYou, GeneralMessage, WebMail, Hosting, JobManager, Forward, Reply...), `ProvNumWebMail`, `PatNumSubj`, `AptNum`, `HideIn` flags, `RawEmailIn`, `FailReason`, `SecDateTEntry/Edit`; attachments `EmailAttach` (displayed vs actual filename, stored in the `EmailAttachments` folder under A-to-Z); `EmailMessageUid` (POP3 UID tracking).
- `EmailTemplate` (subject/body/type), `EmailAutograph` (signatures), `EmailHostingTemplate` (templates for HQ-hosted bulk email), master template (`EmailMasterTemplate`), disclaimer (`EmailDisclaimerIsOn/Template`), tag replacement (`ReplaceTags`: [FName], [LName], [ApptDate], [ClinicName] ...).
- **Secure email**: `EmailSecure` + `EmailSecureAttach` (hosted encrypted-message service; prefs `EmailSecureStatus`, `EmailSecureDownloadInterval`, `EmailStatementsSecure`); **Direct/EHR** encrypted send/receive (certs, `FormEmailCertRegister`, `FormEmailDigitalSignature`); legacy "webmail" between provider and patient via patient portal.
- Email Inbox (Manage > Email Inbox): checks POP3/IMAP/OAuth on interval (`EmailInboxCheckInterval`, `EmailInboxComputerName` = designated downloader), reads/forwards/replies, attaches to patient, hide-in flags; send throttles/timeouts (`EmailSendExternal*TimeoutMs`), failure alerting (`EmailAlertMaxConsecutiveFails`). Permissions `EmailSend`, `WebMailSend`, `WebMailDelete`.
- Mass email (`MassEmailStatus/Guid/Secret`), Postcards (`Advertising` perm, birthday/recall/reactivation postcards, `AdvertisingPostCardGuid`; Divvy postcard bridge).

**SMS/Texting**
- Provisioned through HQ ("Integrated Texting"): `SmsPhone` (clinic phone number, active/inactive dates, `InactiveCode`, country, primary), `SmsToMobile` (outbound: PatNum, message guid/batch, from/to numbers, `MsgType` source: DirectSms, Recall, Reminder, TestNoCharge, Confirmation, ConfirmationRequest, RecallAuto, AsapManual, WebSchedASAP, Verify; status `SmsDeliveryStatus`; parts/charge/discount USD; `IsTimeSensitive`; error text; sent/terminated times; hidden), `SmsFromMobile` (inbound: matched PatNum, CommlogNum, parts, ref id, `SmsFromStatus`, `MatchCount`, `IsConfirmationResponse`), `SmsBlockPhone`, `CommOptOut` (per patient SMS/email opt-out), pref `SmsMonthlyLimit`, `SmsContractDate/Name`, `TextOptOutSendNotification`, `TextMsgOkStatusTreatAsNo`, GSM char sets and `BytesPerSmsMessagePart`, short codes (`ShortCode*` prefs for opt-in scripts). Text Messaging window (`FormSmsTextMessaging`) groups threads by patient (`SmsGroupBy`), unread count signal (`SmsTextMessageReceivedUnreadCount`), `TextMessageView/Send` perms.
- Auto-communication engine (see eServices): `ApptReminderRule` per clinic/type (eReminders, eConfirmations, thank-yous, arrival, general message, birthday, Web Sched recall/ASAP, new-patient thank-you, payment link "MsgToPay", patient portal invite) with `TSPrior`, SMS/email templates (+aggregate templates, auto-replies, language), send order, `DoNotSendWithin`; sent-tracking tables `ApptReminderSent`, `ApptThankYouSent`, `ApptNewPatThankYouSent`, `ApptGeneralMessageSent`, `WebSchedRecall`, `PatientPortalInvite`, `MsgToPaySent`, `AsapComm`, `ConfirmationRequest`, `AutoCommExcludeDate`.

**Letters / Letter Merge**
- `Letter` (simple text letters - now "obsolete" menu) and `LetterMerge` (Word/doc template `TemplateName`, data file name, category Def `LetterMergeCats`, image folder Def `ImageCats`, field list `LetterMergeField`). Merge writes a CSV-ish data file for selected patients (from Recall list, Family, Referrals...) and launches Microsoft Word with mail-merge (Windows/Office dependent); output filed to Images. Sheets (Patient Letter, Referral Letter) replace many letter uses.

### 6.3 Actors
Front desk, hygienists, office manager, patients (recipients/replies), HQ services (eConnector).

### 6.4 Key flows
1. **Cache refresh**: client A edits a fee schedule -> `DataValid.SetInvalid(InvalidType.Fees)` inserts a signal -> client B's tick sees signal -> clears Fee cache -> next read refetches from DB.
2. **Send patient email**: from Commlog/Family/Chart/Recall -> `EmailMessage` composed with template tags -> choose `EmailAddress` (clinic default fallback) -> SMTP/OAuth send (or hosted/secure channel) -> row saved Sent + Commlog created -> failures set SendFailed/FailReason and alert after N consecutive fails.
3. **Receive email**: designated computer polls POP3/IMAP -> rows `Received` with `RawEmailIn` -> shown in inbox -> user marks read/attaches patient.
4. **Send SMS**: Text window or auto-comm -> row `SmsToMobile` (status pending) -> eConnector uploads to HQ -> HQ gateway sends -> delivery status/charge returned -> `SmsFromMobile` replies matched by phone to patients (ambiguous = `MatchCount`>1) -> optional Commlog `CommlogNum`, STOP words -> `CommOptOut`.
5. **Quick message**: click button -> `SigMessage` row + signal -> recipient's message list lights up -> Ack sets `AckDateTime`.
6. **Letter merge**: pick patients -> pick LetterMerge -> data file generated -> Word opens -> saved in image folder.

### 6.5 Key data entities
See lists above plus `commoptout`, `emailaddress`, `emailmessage`, `emailattach`, `emailsecure`, `emailtemplate`, `emailautograph`, `emailhostingtemplate`, `smsphone`, `smstomobile`, `smsfrommobile`, `smsblockphone`, `sigelementdef`, `sigbutdef`, `sigmessage`, `signalod`, `letter`, `lettermerge`, `lettermergefield`, `quickpastecat/quickpastenote` (canned text insertion), `popup` (patient popups; `EnumPopupLevel` Patient/Family/SuperFamily/Automation).

### 6.6 Integrations
SMTP/POP3/IMAP, Google & Microsoft OAuth, Open Dental HQ SMS gateway and email hosting (via eConnector), Direct messaging (EHR), Microsoft Word (merge), Divvy postcards, Podium (text/reviews, `WebBridges/Podium.cs`), CallFire/RapidCall/DemandForce bridges.

### 6.7 Rebuild priority
MVP: signals/cache-invalidation (replace with websockets/pub-sub), email send/templates/inbox (SMTP+OAuth), email-to-patient logging. Phase 2: SMS provider integration, opt-out, auto-comm reminder/confirm engine, secure email. Later: quick-message buttons, Letter Merge via Word (replace with PDF/docx templates), Direct/EHR messaging.

---

## 7. Manage Module (ControlManage.cs)

### 7.1 Purpose
Back-office hub: one screen of buttons that launch practice-wide workflows, plus the time clock panel and quick-message panel.

### 7.2 Features (buttons / panels, with permission gate)
- **Billing** (`Billing`): if unsent statements exist show the billing list, else billing options to build a list; clinic-aware (`ShowBilling(clinicNums)`); electronic statements (ClaimX/EDS/POS vendor prefs `BillingElect*`), mail/email/text statements, intermingle families.
- **Send Claims** (`ClaimSend`): `FormClaimsSend` non-modal queue; go-to patient.
- **Claim Pay / Batch ins payments** (`InsPayCreate` or `InsPayEdit`): `FormClaimPayList`.
- **ERAs** (`InsPayCreate`): `FormEtrans835s` electronic remittance (835) import/auto-process.
- **Import Ins Plans**: X12 834 enrollment import (`FormEtrans834Import`; prefs `Ins834*`).
- **Deposit slips** (`DepositSlips`, date-limited): `FormDeposits`.
- **Accounting** (`Accounting`): general ledger, chart of accounts, journal, QuickBooks export.
- **AR Manager** (`Billing`; Transworld TSI collections): requires the `Transworld` program link enabled with valid SFTP details, else redirects to vendor page; sent/unsent grids.
- **Email Inbox**; **Tasks** (non-modal task window); **Supply Inventory** (`FormSupplyInventory`); **Backup** (`Backup` perm, logs access; restore returns `DialogResult.OK` -> unload patient, invalidate all caches); **Reports** via menu.
- **Time clock panel**: employee grid (name, status), Clock In/Out with status list, Time Card, Breaks, Manage (all), View Schedule; hooks for plugins.
- **Quick message panel**: message list, Send, Ack, include-ack check, status list (SigMessage).
- HQ-only buttons (Schedule graph, Daycare map/check-in) - ignore.
- Plugin hook points (`Plugins.HookMethod`) in ControlManage allow vendor customization.

### 7.3 Actors
Office manager, billing coordinator, front desk, all employees (clock).

### 7.4 Key flows
Billing: Manage > Billing -> (options: billing types, age, exclusions, min balance, `Billing*` prefs) -> generate `Statement` rows -> print/e-bill/email/text -> mark sent. Claim send: Manage > Send Claims -> select claims by clearinghouse -> validate -> X12 837 transmit -> status updates. Backup: Manage > Backup -> choose from/to paths (`BackupToPath`, `BackupFromPath`, `BackupRestore*`, `SupplementalBackup*`) -> mysqldump / copy A-to-Z -> restore flow.

### 7.5 Entities
`statement`, `claim`, `etrans`/`etrans835`, `deposit`, `claimpayment`, `account/transaction/journalentry`, `employee`, `clockevent`, `sigmessage`.

### 7.6 Integrations
Clearinghouses (X12), Transworld, accounting/QuickBooks, ADP.

### 7.7 Priority
MVP: Billing, Send Claims, Claim Pay, Deposits, Tasks, time clock (basic). Phase 2: ERA, AR Manager, Accounting, 834 import. Later: quick messages, backup UI (replace by managed DB backups), daycare/HQ.

---

## 8. Reports, Queries, Dashboards

### 8.1 Purpose
Standard reports, custom SQL queries, graphical reports, dashboards, and a report-definition (RDL) engine; per-report permissioning.

### 8.2 Menu structure
Reports menu: Standard, Standard Favorites (`FormReportsFiltered`, favorites via `DisplayReport.IsVisibleInSubMenu`), Graphic, User Query, User Query Favorites, eService Activity Log, Unfinalized Payments; plus **Custom Reports** menu (user-added `DisplayReport`/RDL items) and Setup > Reports (`FormReportSetup`: show/hide, order, category per report, pop-out submenu). `DisplayReport` rows: InternalName, ItemOrder, Description, Category (ProdInc, Daily, Monthly, Lists, PublicHealth, ArizonaPrimaryCare), IsHidden, IsVisibleInSubMenu. Permission `Reports` (FKey = DisplayReportNum; 0 = all). Many reports are clinic-aware (clinic multi-select; restricted users limited) and use the optional reporting (read-only) server.

### 8.3 Standard reports (internal name -> what it computes). Data builders live in `OpenDentBusiness/Reports/Rp*.cs`; forms in `OpenDental/Forms Reports/FormRp*.cs`.
**Production & Income (ProdInc category)**
- ODToday / ODYesterday (Monday -> last Friday) / ODThisMonth / ODLastMonth / ODThisYear / ODMoreOptions -> `FormRpProdInc`/`RpProdInc`: per-provider (and clinic) Production (completed procedure fees +/- adjustments +/- writeoffs, per prefs `ReportPandIschedProdSubtractsWO`, `ApptModuleAdjustmentsInProd`) vs Income (patient payments + insurance payments), Daily/Monthly/Annual layouts, optional clinic breakdown (`ReportPandIhasClinicBreakdown/Info`), all-providers perms (`ReportProdIncAllProviders`).
- ODProviderPayrollSummary / ODProviderPayrollDetailed -> `FormRpProviderPayroll`: per-provider commission base = production net of adjustments/writeoffs and income.
- ODMonthlyProductionGoal -> `RpProdGoal`: scheduled production vs provider goal (`HourlyProdGoalAmt`) per month.
**Daily**
- ODAdjustments -> `RpAdjSheet`: adjustments by date/type/provider. ODPayments -> `RpPaySheet`: payments by type (patient/insurance) with deposit grouping. ODProcedures -> `RpProcSheet`: completed procedures by date/provider/clinic. ODWriteoffs -> `RpWriteoffSheet`: claim writeoffs by date. ODRoutingSlips -> `RpRouting`: one-page-per-appointment routing slips for a day. ODNetProdDetailDaily -> `FormRpNetProdDetail`: line-level net production (proc fee - writeoff - adjustments) for a day.
- Daily reports require provider link or `ReportDailyAllProviders`.
**Monthly**
- ODAgingAR -> `RpAging`/`RpCustomAging`: Accounts receivable by 0-30/31-60/61-90/90+ buckets per family/guarantor; options (by billing type, include negative, insurance estimates). ODCapitation -> `RpCapitation`: capitation utilization by plan/patient. ODFinanceCharge -> `RpFinanceCharge`: finance charges assessed. ODPPOWriteoffs -> `RpPPOwriteoff`: PPO writeoffs by procedure date/claim. ODPaymentPlans -> `RpPayPlan`: payment plan balances/overdue/types (`PayPlanType`). ODReceivablesBreakdown -> `RpReceivablesBreakdown`: A/R split by guarantor/insurance/patient portions. ODUnearnedIncome -> `RpUnearnedIncome`: prepayments/unearned paysplits. ODInsuranceOverpaid -> `RpInsOverpaid` (and `RpProcOverpaid`): claims/procs where ins paid more than allowed. ODPresentedTreatmentProd -> `RpPresentedTreatmentProduction`: TP production by presenter. ODTreatmentPresentationStats -> `RpTreatPlanPresentationStatistics`: TP presented vs accepted. ODInsurancePayPlansPastDue -> `FormRpInsPayPlansPastDue`. ODHiddenPaySplits -> `RpHiddenPaySplits`; ODDynamicPayPlanOvercharged -> `RpDPPOvercharged`.
**Lists**
- ODActivePatients -> `RpActivePatients` (patients with activity in range). ODAppointments -> `RpAppointments` (appointment list by date/prov/clinic; `SecDateTEntry` sort option). ODBirthdays -> `RpBirthday`. ODBrokenAppointments -> `RpBrokenAppointments`. ODInsurancePlans -> `RpInsCo` (plans/carriers listing). ODNewPatients -> `RpNewPatients` (first-visit patients with referral/prod). ODPatientsRaw -> `FormRpPatients` raw patient export. ODPatientNotes -> `FormSearchPatNotes`. ODPrescriptions -> `RpPrescriptions`. ODProcedureCodes -> `RpProcCodes` (codes x fee schedules). ODReferralsRaw/ODReferralAnalysis -> `RpReferralAnalysis` (referrals in/out with production). ODDiscountPlan -> `RpDiscountPlan`.
**Public Health / FQHC / Arizona**
- ODRawScreeningData -> `FormRpPHRawScreen`; ODRawPopulationData -> `FormRpPHRawPop`; ODDentalSealantMeasure -> `RpDentalSealantMeasure` (CMS dental sealant quality measure); ODEligibilityFile / ODEncounterFile -> Arizona Primary Care exports.
**Other report forms** (not DisplayReport-driven): Outstanding Insurance Claims (`RpOutstandingIns`, with "zero claim" tool), Claims Not Sent (`RpClaimNotSent`), Procedures Not Billed to Insurance (`RpProcNotBilledIns`, bulk create claims, perm `NewClaimsProcNotBilled`), Patient Portion Uncollected (`RpPatPortionUncollected`), Unfinalized Insurance Payments (`RpUnfinalizedInsPay`), Treatment Finder (`RpTreatmentFinder`), Procedure notes (`RpProcNote`), Service Date View (`RpServiceDateView`), Insurance Aging (`RpInsAging`), Recall/Confirm lists (`FormRpRecall/FormRpConfirm`), Referrals, Statements, Laser Labels, Accounting reports (Balance Sheet, General Ledger, Profit & Loss), Time Card Benefits, Incomplete Procedure Notes (`ReportsIncompleteProcs*` prefs), Unscheduled/ASAP lists.
- Report display prefs: `ReportsWrapColumns`, `ReportsShowPatNum`, `ReportsShowHistory`, `ReportFolderName`, `OutstandingInsReportDateFilterTab`, `ReportsPPOwriteoffDefaultToProcDate`, `ReportsDoShowHiddenTPPrepayments`.

### 8.4 Other reporting subsystems
- **User Query** (`UserQuery` table: QueryNum, Description, FileName, QueryText, IsReleased, IsPromptSetup, DefaultFormatRaw): SQL editor with `?param` prompts, run through the low-privilege DB user; Favorites list; export to file; `UserQueryDefaultRaw`; `UserQueryAdmin` to write unreleased queries; `CommandQuery` for non-SELECT; Query Monitor (live running queries).
- **Graphical reports** (`OpenDentalGraph`): Production, Income, Broken Appointments, New Patients/quantity-over-time with grouping/filtering (provider, clinic, procedure code category); perms `GraphicalReports/GraphicalReportSetup`; cached summary tables (`DashboardAR`).
- **Dashboards**: `DashboardLayout` (per user or user group; tab name/order; rows x columns), `DashboardCell` (cell type, JSON `CellSettings`, `LastQueryData` cache, `RefreshRateSeconds`), widgets gated by `DashboardWidget` perm; Patient Dashboards (sheet-based, `UserOdFkeyType.Dashboard`).
- **RDL engine** (`RdlEngine/RdlViewer/RdlDesign` + `ReportingForRdl`): render SSRS-style .rdl files with Open Dental data sources for Custom Reports.
- **ODR** (`ODR` project): C# API for custom reports (`ODR.Query`, `Parameter`, validators, `MakeReadable*` to translate DefNum/PatNum into names).
- **Reporting forms framework** (`ReportingComplex`): `ReportComplex` objects with sections/columns/summaries and print preview/export.
- **eService Activity Log** (`EServiceLog`): per-patient communications audit of eServices.

### 8.5 Actors / flows
Practice owner, office manager, providers (own daily reports). Flow: Reports > Standard -> list by category (favorites pinned) -> report window w/ filters (date range, provider, clinic multi-select, billing type) -> run (`Reports.GetTable` / `ReportsComplex`, optionally on reporting server) -> grid/print/export -> `SecurityLogs.MakeLogEntry(Reports, ...)`. Query: write SQL -> Submit -> results grid -> export/favorite.

### 8.6 Priority
MVP: Production & Income (daily/monthly/annual), Aging, Daily payments/adjustments/procedures, Outstanding Insurance, Procs Not Billed, New Patients, Birthdays, Appointments, Treatment Finder. Phase 2: User Query (sandboxed read-only), dashboards, graphical reports, per-report permissions, Lists. Later: RDL engine, ODR, public-health/Arizona reports, Dental Sealant measure.

---

## 9. Supplies & Equipment

- **Supply inventory** (Manage > Supply Inventory; `FormSupplyInventory`): `Supplier` (name, phone, customer id, website, username/password, note; perm `SupplierEdit`), `Supply` (supplier FK, catalog number, description, category Def `SupplyCats`, item order, `LevelDesired`, hidden, price, barcode/ID, dispense defaults `DispDefaultQuant/DispUnitsCount/DispUnitDesc`, `LevelOnHand`, `OrderQty`), `SupplyOrder` (supplier, `DatePlaced`, note, `AmountTotal`, user, `ShippingCharge`, `DateReceived`), `SupplyOrderItem` (supply, qty, price, `DateReceived` -> receiving updates on-hand), `SupplyNeeded` (quick "need" notes), `DispSupply` (dispensary/anesthesia med dispensing; `FormDispensary` disabled). Flow: set desired levels -> create order (per supplier, auto-fill under-level items) -> place -> receive -> update `LevelOnHand`; `SupplyPurchases` audit perm.
- **Equipment** (`Equipment`: description, serial, model year, date purchased/sold, cost, market value, location, `ProvNumCheckedOut`, checkout/expected-back dates, dispense note, status); Lists/equipment window; `EquipmentSetup`, `EquipmentDelete` perms. Used mainly for insurance-claim style asset lists. **Priority**: Later (both), Phase 2 if inventory is a target market.

---

## 10. Wiki

- Internal wiki (Tools > Wiki, `WikiPage`: title, keywords, `PageContent` in custom markup, `PageContentPlainText` for search, author, `DateTimeSaved`, `IsDeleted`, `IsDraft`, `IsLocked`); history `WikiPageHist` (versions); **wiki lists** = user-defined mini tables stored as dynamic DB tables `wikilist_<name>` with column metadata `WikiListHeaderWidth` (ColName, ColWidth, PickList, IsHidden) and history `WikiListHist`; wiki links `[[PageTitle]]`, `[[List:name]]`, tables, images, color, per-user home page (`UserOdFkeyType.WikiHomePage`), rename/delete/restore, lock/unlock (`WikiAdmin`), list setup (`WikiListSetup`), search, "Wiki Master" pages, Cert links (`Cert.WikiPageLink`), SOPs, and `MarkupEdit` (`Db Multi Table/MarkupEdit.cs`) translating markup to HTML for display. Signal `InvalidType.Wiki`. **Priority**: Later (replace with any KB), except lists if offices rely on them.

---

## 11. Setup, Preferences & Definitions

### 11.1 Purpose
Central configurability: global prefs, clinic prefs, user prefs, user-editable lookup lists (definitions), display fields, sheets, printers, computers, languages.

### 11.2 Preferences (`preference`: PrefNum, PrefName (string key), ValueString, Comments)
~1,270 `PrefName` enum entries with metadata `[PrefName(ValueType=...)]` (value types Bool, Int, String, Date, DateT, Color, Enum, Double, Long...). Grouped by prefix/theme (representative, not exhaustive):
- **Practice**: Practice* (name/address/phone/billing/pay-to), `PracticeDefaultProv/BillType`, `PracticeIsMedicalOnly`, `SoftwareName`, `MainWindowTitle`, title-bar toggles (`ShowIDinTitleBar`, `TitleBarShowSite/Specialty`).
- **Appointments**: Appointment*/Appt* (time increment, bubbles, week view start day, overlap, required procs, auto-refresh, print layout), recalls (`Recall*` thresholds, status Defs, reminder messages x3), unscheduled/planned appts, ASAP, Web Sched (`WebSched*` ~80 prefs for recall/new-pat/existing-pat/ASAP), eConfirm/eReminder/eThankYou (`ApptConfirm*`, `ApptRemind*`, `ApptThankYou*`, `ApptArrival*`, `ApptNewPatientThankYou*`, `ApptGeneralMessage*`), insurance verification (`InsVerify*`), reactivation (`Reactivation*`).
- **Money/accounts/aging/claims**: Aging* (monthly vs daily, LIFO, enterprise), Billing* (~50), `Statement*`, `FinanceCharge*`, `LateCharge*`, `Claim*` (~45: validation, COB, received behavior), `Ins*` (benefit code lists InsBen*/InsHist*, PPO writeoffs, blue book), Era*, `Payment*`, `PayPlan*`, `DynamicPayPlan*`, `RecurringCharges*`, `RepeatingCharges*`, `SalesTax*`, `Unearned/Prepayment*`, `Income transfer*`, `FamilyBalancer*`, `ArManager*`, `Transworld*`, `TrojanExpressCollect*`, `StoreCCnumbers/Tokens`, `RigorousAccounting/Adjustments`, accounting integration (`Accounting*`, `QuickBooks*`).
- **Chart/clinical**: Chart*, Proc* (locking, notes, auto notes), Perio* colors/red thresholds, Ortho* (case codes, banding/debond lists), Treat plan (`TreatPlan*`), Rx (`Rx*`, `NewCrop*`, `DoseSpot*`), problems/medications/allergies "indicate none", `DxIcdVersion`, CQM/pregnancy default codes, EHR.
- **Imaging**: `Image*`, `Scanner*`, `DefaultImageImportFolder`, A-to-Z storage (`AtoZfolderUsed` DataStorageType, `DocPath`, `AtoZfolderNotRequired`), `WebCam*`, ToothChart prefs.
- **Security**: `Security*` (lock date/days, log-off), `Passwords*`, `PatientSSNMasked/DOBMasked`, `UserNameManualEntry`, `DomainLogin*`, `Cloud*`.
- **Messaging**: `Email*` (~40), `Sms*`, `ShortCode*`, `TextOptOut*`, `Confirm*`, `AutoComm*`, `AutomaticCommunicationTimeStart/End`, `EClipboard*` (~25), `PatientPortal*`, `Mobile*`, `Mass email`, `BirthdayPromotions*`.
- **Platform**: `ProgramVersion`, `DataBaseVersion`, `UpdateServerAddress/Code/...`, `Backup*`, `SupplementalBackup*`, `Archive*` (DB archive/purge to another server), `ReportingServer*`, `ReadOnlyServer*`, `ConnectionSettingsHQ`, `CentralManager*`, `ConnGroupCEMT`, `Replication*`, `RandomPrimaryKeys`, `EConnector*`, `CustListener*`, `OpenDentalService*`, `DatabaseMaintenance*`, `AlertCheckFrequencySeconds`, `ApptsCheckFrequency`, `ProcessSigsIntervalInSecs`, `FeesUseCache`, `MiddleTierCacheFees`, `Enterprise*` (large-org performance toggles), `ShowFeature*`/`Easy*` (feature visibility: Show Features window hides Insurance, Clinical, Medicaid, Hospitals, DentalSchools, PublicHealth, RepeatCharges, Clinics, etc.), `ProgramAdditionalFeatures`, `ProgramLinksDisabledForWeb`.
- **Licensing**: `RegistrationKey`, `RegistrationKeyIsDisabled`, `LicenseAgreementAccepted`, `HelpKey`, `DistributorKey`, `OpenDentalVendor`.
- **Defaults for sheets**: `SheetsDefault*` (~25 sheet types).
Clinic overrides in `clinicpref` for clinic-aware keys. Read via `PrefC` (cached); write via `Prefs.UpdateX` then `DataValid.SetInvalid(InvalidType.Prefs)`.

### 11.3 Definitions (`definition`: DefNum, Category (DefCat), ItemOrder, ItemName, ItemValue, ItemColor, IsHidden) + `deflink` (Def <-> other entity links e.g., web-sched appointment types)
All `DefCat` values (0-55): 0 AccountColors; 1 AdjTypes (value +/-); 2 ApptConfirmed; 3 ApptProcsQuickAdd; 4 BillingTypes; 5 ClaimFormats (unused); 6 DunningMessages (unused); 7 FeeSchedNamesOld (unused); 8 MedicalNotes (unused); 9 OperatoriesOld (unused); 10 PaymentTypes; 11 ProcCodeCats; 12 ProgNoteColors; 13 RecallUnschedStatus; 14 ServiceNotes (unused); 15 DiscountTypes (unused); 16 Diagnosis; 17 AppointmentColors; 18 ImageCats (value flags X chart, M thumbnails, F patient forms, L portal, P patient pictures, S statements, T graphical...); 19 ApptPhoneNotes (unused); 20 TxPriorities; 21 MiscColors (enum DefCatMiscColors); 22 ChartGraphicColors; 23 ContactCategories; 24 LetterMergeCats; 25 BlockoutTypes; 26 ProcButtonCats; 27 CommLogTypes; 28 SupplyCats; 29 PaySplitUnearnedType; 30 Prognosis; 31 ClaimCustomTracking; 32 InsurancePaymentType; 33 TaskPriorities; 34 FeeColors; 35 ProviderSpecialties; 36 ClaimPaymentTracking; 37 AccountQuickCharge; 38 InsuranceVerificationStatus; 39 Regions; 40 ClaimPaymentGroups; 41 AutoNoteCats; 42 WebSchedNewPatApptTypes; 43 ClaimErrorCode; 44 ClinicSpecialty; 45 JobPriorities (HQ); 46 CarrierGroupNames; 47 PayPlanCategories; 48 AutoDeposit; 49 InsuranceFilingCodeGroup; 50 TimeCardAdjTypes; 51 WebSchedExistingApptTypes; 52 CertificationCategories; 53 EClipboardImageCapture; 54 TaskCategories (HQ); 55 OperatoryTypes (informational).
`DefCatOptions` governs per-category UI: can delete/hide/edit name, enable color, enable value (with helper text), whether value is a DefNum, show-no-color. Definitions are hidden rather than deleted when in use; Def edits need `DefEdit`.

### 11.4 Other setup entities
- **DisplayField** (`InternalName`, `ItemOrder`, `Description`, `ColumnWidth`, `Category`, `ChartViewNum`, `PickList`, `DescriptionOverride`): user-configurable grid columns for categories PatientSelect, PatientInformation, AccountModule, RecallList, ChartPatientInformation, ProcedureGroupNote, TreatmentPlanModule, OrthoChart, AppointmentBubble, AccountPatientInformation, StatementMainGrid, FamilyRecallGrid, AppointmentEdit, PlannedAppointmentEdit, OutstandingInsReport, CEMTSearchPatients, ArManagerSentGrid/UnsentGrid.
- **Computer / ComputerPref** (`computer`: name + `LastHeartBeat`; `computerpref`: per-workstation graphics (DirectX11, double buffering, pixel format), A-to-Z path override, scanner settings (resolution/duplex/grayscale/quality), task dock position, appt view defaults, patient search mode, zoom, OS, video rectangle) - drives "Computers" setup and `GraphicsEdit`.
- **Printer** (`PrintSit` situation -> printer name, `DisplayPrompt`, `FileExtension`, `IsVirtualPrinter`) per computer for each print situation (statements, claims, Rx, lab slips, labels...); `PrinterSetup` perm; pref `PdfLaunchWindow`.
- **Language/translation** (`language`: ClassType + English text; `languageforeign`: Culture + Translation; `LanguagePat`; prefs `LanguageAndRegion`, `LanguagesUsedByPatients`): every UI string passes through `Lan.g(this,"text")`/`Lans.g(...)`; Tools > Language Translation edits translations; `UseInternationalToothNumbers`, `DictCustom` (spell-check words), `SpellCheckIsEnabled`.
- **Sheets/SheetDefs/eForms** (patient forms, statements, Rx, labels, dashboards): custom sheet designer; `SheetDef.CanBypassLockDate`; eForms replace sheets for web/mobile forms.
- **Required Fields** (`RequiredField` + conditions, color pref) for patient edit; **Automation**, **Alert Categories**, **Operatories**, **Appt Views**, **Procedure buttons**, **Auto codes/notes**, **Quick paste**, **Clearinghouses**, **Fee schedules**, **Insurance filing codes**, **Schedule Processes** (`ScheduledProcess`: actions RecallSync, InsVerifyBatch, Statements; frequency Daily) etc. - covered by other domain specs but configured from the same Setup menu.
- Setup menu map (verbatim): Preferences (Appointments, Family/Insurance, Account, Chart, Imaging, Manage sub-menus), Advanced Setup (API, Computers, HIE, HL7, Replication, Show Features, Scheduled Processes), Alert Categories, Auto Codes, Automation, Auto Notes, Cloud Management/Users, Code Groups, Data Paths, Definitions, Dental Schools, Display Fields, eForms, Fee Schedules/Groups, Laboratories, Practice, Program Links, Quick Paste Notes, Reports, Required Fields, Requirements Needed, Schedules, Security, Security Add User, Security Badges, Sheets, Spell Check, Tasks, Web Forms; Obsolete (Letters, Questionnaire). Setup Wizard walks first-time config.

### 11.5 Priority
MVP: preference store (typed key/value + per-clinic overrides + per-user), definitions with categories, display field customization, printers/computers (adapt), localization. Phase 2: Setup Wizard, Show Features gating. Later: language translation tool, spell-check dictionaries.

---

## 12. Program Links & Bridges (third-party integrations)

### 12.1 Purpose
Let each office enable and configure integrations with outside software/services from one screen (Setup > Program Links), and surface launch buttons in module toolbars, patient menus and the main toolbar.

### 12.2 Mechanism
- `program` table (`ProgramNum`, `ProgName` = `ProgramName` enum stored as STRING so lists sort alphabetically, `ProgDesc`, `Enabled`, `Path` (exe or file), `CommandLine`, `Note`, `PluginDllName` (for plugins), `ButtonImage` 22x22 bitmap base64, `FileTemplate`/`FilePath` for custom "output file" links, `IsDisabledByHq` + `CustErr` = HQ remote kill-switch via `Programs.IsEnabledByHq`).
- `programproperty` (`ProgramNum`, `PropertyDesc` key, `PropertyValue`, `ComputerName` for per-workstation paths, `ClinicNum` for per-clinic credentials, `IsMasked` (show as ****), `IsHighSecurity` (needs `ManageHighSecurityProgProperties`)). Typical keys: "InfoFile path", "Enter 0 to use PatientNum, or 1 to use ChartNum", "Username", "Password", "Import Folder", "Disable Advanced Setup".
- `toolbutitem` (`ProgramNum`, `ToolBar` = `EnumToolBar`: AccountModule, ApptModule, ChartModule, ImagingModule, FamilyModule, TreatmentPlanModule, ClaimsSend, MainToolbar, ReportsMenu; `ButtonText`) places launch buttons. `Programs.NameIsEnabled`, `ProgramProperties.GetCur(list,desc)`.
- Launch pattern for most bridges (`WpfControlsOD/Bridges/<Name>.cs`, `static SendData(Program, Patient)`): resolve exe path (`Programs.GetProgramPath`, per-computer override), build a bridge-specific "info file"/command-line/registry/COM/DDE/named-pipe/URL payload from the current patient (PatNum or ChartNumber as ID, name, DOB, gender), write it (often code page 1252), `Process.Start` the vendor app. Patient-to-vendor is one-way; imaging bridges optionally watch an `Import Folder` (`AutoImportFolder`) to pull images back (Images module). Cloud: `ODCloudClient.LaunchFileWithODCloudClient`.
- `Programs.UsingEcwTightOrFullMode()`/`UsingOrion` flip global behavior (eCW mode changes login and appointment ownership - see HL7).
- Plugins: `PluginLoader` + `PluginBase`/`Plugins.HookMethod(sender,"Class.Method",args)`: third-party DLLs can intercept named hook points (e.g. `ContrStaff.butClockIn_Click_ClockIn`). Plugin registered as a Program row with `PluginDllName`.
- HQ web bridges (`OpenDentBusiness/WebBridges`): `APIRequest/IApiRequest/RESTfulTemplate` HTTP helpers, `HqProgram`, `CloudStorage`, `Sftp`, `Dropbox`, `Google` (OAuth + token refresh), `AvaTax`, `PayConnect/PayConnect2`, `PaySimple`, `EdgeExpress`, `Podium`, `Erx/*`, `PDMP/*`, `OcrInsScan`, `Pearl`.

### 12.3 Bridges by category (all `ProgramName` values in 24.3; category assigned from the vendor/product identity, **inferred** where the code is only a launcher)
**Digital X-ray / intraoral sensors & imaging suites (launch + image import)**: ActeonImagingSuite, Apixia, Apteryx (XrayVision/ImageFX family: ApteryxImage, XVWeb), Camsight, CaptureLink, Carestream, CleaRay, CliniView, DBSWin, DentalEye, DentalStudio, Dexis, DexisIntegrator, Digora, Dimaxis, Dxis, EvaSoft, EzDenti, Ez3Di, iCat (CBCT), iDixel, ImageFX, JazzClassicCapture/ExamView/PatientUpdate, Lightyear, MediaDent, CADI (MediaDent COM), MiPACS, NewTomNNT (CBCT), Owandy, PatientGallery (formerly FxImage), PORTRAY, PreXionAcquire/PreXionViewer (CBCT), Progeny, RayBridge/RayMage (Ray/SMARTDent), Romexis (Planmeca), Scanora, Schick, Shining3D, Sirona (Sidexis), SMARTDent, Sopro, ThreeShape (scanners/3Shape), TigerView, Triana, Trophy/TrophyEnhanced, Tscan, VisionX, visOra, VistaDent, VixWin/VixWinBase36/VixWinBase41/VixWinNumbered/VixWinOld (Gendex/Dentsply VixWin variants by ID scheme), XDR, ZImage, Cerec (CAD/CAM; file-based), Planmeca. Imaging devices also via `ImagingDevice` (TWAIN/webcam/XDR) and `ImagingDeviceManager` (external repo).
**Ceph/ortho analysis & planning**: AudaxCeph, Dolphin, DrCeph, OrthoCAD, OrthoInsight3d, OrthoPlex ; Oryx (has a user-settings form `FormOryxUserSettings`; imaging/ortho, exact function not verified).
**Perio charting/probes**: FloridaProbe, PerioPal, PandaPerio, PandaPerioAdvanced.
**Practice analytics / marketing / patient engagement**: Adstra, BencoPracticeManagement, DemandForce, DentalIntel, Divvy (postcards), PracticeBooster, PracticeByNumbers, PracticeWebReports, Podium (reviews/text), UAppoint, Guru, Vipersoft, Mountainside, HandyDentist, Patterson, Office (Microsoft Office/Word), HdxWill, DentForms, DentX, EasyNotesPro, ClioSoft, One2, IAP (launcher with its own form `FormIap`), HouseCalls (launcher with form `FormHouseCalls`), PatienteBill (`FormPatienteBill`). Exact vendor function not verified for the less-known names; all are launch/export bridges with property sets.
**Patient communication / phone / call**: CallFire, RapidCall, DentalTekSmartOfficePhone, plus HQ-internal Asterisk phone integration (`AsteriskServerIp`, `PhoneAsterisk*`; skip).
**Payments / financing / credit-card processing**: PayConnect (+PayConnect2 iFrame), PaySimple, EdgeExpress, Xcharge (X-Charge terminal, reconcile and token tools), CareCredit (financing, `CareCreditWebResponse`), DXCPatientCreditScore, `PayTerminal` hardware, `XWebResponse` (Open Dental payment portal), `TerminalActive` (patient kiosk).
**Collections / billing services**: Transworld (TSI; SFTP file export/import, AR Manager), Trojan (insurance plan database; `FormPrintTrojan`), TrojanExpressCollect, Midway (obsolete), ClaimX/EDS/POS statements (electronic statement vendors).
**e-Prescribing & drug monitoring**: eRx (NewCrop legacy, DoseSpot v1/v2; `clinicerx`, `providererx`, `ErxLog`), PDMP (Bamboo (ex-Appriss), Logicoy; `PDMPScript`), AiDental and BolaAI (AI-assist integrations, details not read), Pearl (AI radiograph analysis; `PearlRequest`, `Bridges/Pearl` client with mock).
**Lab / sterilization / misc clinical tools**: BioPAK, SteriSimple (sterilization tracking); lab cases (`LabCase`/`Laboratory`) are internal, reference-lab results arrive via MedLab HL7.
**Accounting / ERP**: QuickBooksOnline (`QuickBooks*` prefs), AvaTax (sales tax), CentralDataStorage, SOTACloud.
**EHR/PM interop**: eClinicalWorks (eCW HL7 full/tight/standalone modes), FHIR (API program entry), Orion (obsolete; `UsingOrion`), Cerner/Centricity HL7 (`InternalCentricity`).
**File/cloud storage**: Dropbox, SFTP (A-to-Z storage back ends via `DataStorageType`), Google (OAuth, Gmail email, Calendar).
**Other**: Office, PT/PTupdate (Paperless Technology), Pixel, Sopro, Scanora, Camsight.
Dental-claims related "bridges" (clearinghouses, `Eclaims/*.cs`: AOS, BCBSGA, Canadian (CDAnet), ClaimConnect, ClaimX, DentiCal, Dutch, EDS, EdsMedical, EmdeonMedical, Inmediata, Lantek, MercuryDE, NHS, RECS, Ramq, Renaissance, Tesia, VyneDental, WebMD, X12 270/837 controllers) are documented in the claims spec; they are configured via `Clearinghouse`, not `Program`.

### 12.4 Actors / flows
Admin/IT: Setup > Program Links -> select vendor -> Enable, set exe path (per workstation), set properties (credentials per clinic via `FormProgramLinkHideClinics`/property per clinic), choose toolbar placement -> button appears. User: open patient -> click bridge button -> vendor app opens on that patient; images saved in vendor DB or import folder -> Imaging module picks up. HQ can disable a program remotely (`IsDisabledByHq`).

### 12.5 Priority
MVP: none mandatory except those the market needs first - recommend a generic "launch external program with patient context (URL/file/command-line)" framework + payment processor + eRx + clearinghouse. Phase 2: top imaging bridges (Dexis, Sirona/Sidexis, Carestream/Schick, Planmeca/Romexis, VixWin), PayConnect/Xcharge/EdgeExpress, DoseSpot, PDMP, CareCredit, Transworld, QuickBooks. Later: long tail (~100 legacy imaging/ceph/perio vendors), obsolete ones (Midway, Orion).

---

## 13. HL7

### 13.1 Purpose
Exchange patient/appointment/procedure/financial/lab messages with other systems (notably eClinicalWorks and hospital EHRs).

### 13.2 Features
- `HL7Def` (a configurable interface definition): description, incoming/outgoing folders or ports/IPs (`IncomingFolder/OutgoingFolder`, `IncomingPort`, `OutgoingIpPort`, SFTP in/out credentials), separators (field `|`, component `^`, subcomponent, repetition, escape), `IsInternal` + `InternalTypeVersion` (built-in profiles), `IsEnabled`, `ShowAppts/ShowAccount` (UI changes), `IsQuadAsToothNum`, `LabResultImageCat`, `HasLongDCodes`, `IsProcApptEnforced`, `HL7Server/HL7ServiceName` (which machine/service runs it), `Note`. Children: `HL7DefMessage` (message type + event, direction, item order), `HL7DefSegment` (MSH/PID/PV1/PV2/AL1/ORC/OBR/OBX/...: item order, repeat/optional), `HL7DefField` (ordinal position, `FieldName` mapped to a OD field (e.g. patient.lname, `apt.AptDateTime`), `FixedText`, table id).
- Built-in profiles (`OpenDentBusiness/HL7`): `InternalEcwFull`, `InternalEcwTight`, `InternalEcwStandalone` (eCW modes), `InternalCentricity` (GE Centricity), `InternalHL7v2_6` (generic), `MedLabv2_3` (reference-lab results: Quest/LabCorp ORU -> `MedLab`, `MedLabResult`, `MedLabSpecimen`, `MedLabFacility`).
- Engine: `MessageParser`, `MessageConstructor`, `FieldParser/FieldConstructor`, `SegmentHL7/ComponentHL7/FieldHL7`; `HL7Msg` stores raw messages (`MsgText`, AptNum, PatNum, status/Note) for audit/retry; `HL7ProcAttach` links procedures to messages (DFT charges). Outbound: ADT (A04/A08/A28/A31), SIU (appointments), DFT (completed procedures), plus eCW "ProcedureComplete" triggers; inbound: ADT patient create/update, SIU schedule, ORU lab results, MDM docs. Log source `HL7` in security logs; `HL7FolderIn/Out` prefs.
- Runtime: `OpenDentHL7` Windows service (poll folder or listen on port; also SFTP) or run inside the client when `HL7ServiceName` empty. eCW tight/full modes also change authentication (`MD5_ECW` hash; eCW launches OD via command-line patient/user pass-off - `FormCommandLinePassOff`) and appointment/chart ownership (eCW is the scheduler).
- Debug: `FormHL7Msgs`, `FormDebug`.

### 13.3 Actors/flows
Integrator/admin sets up def (copy built-in, customize fields). Flow (eCW): eCW sends ADT -> file in IncomingFolder -> service parses -> creates/updates patient -> eCW SIU creates appointment; clinician completes procedure in OD -> DFT message out. Failures retained in `hl7msg`.

### 13.4 Priority
Phase 2 for a generic HL7 v2 engine (configurable defs); eCW-specific modes = Later (market specific). MedLab (lab results) Phase 2/Later.

---

## 14. REST API / FHIR / Subscriptions

### 14.1 Purpose
Let third-party developers read/write practice data over HTTPS using customer + developer keys.

### 14.2 Features
- **Open Dental API** (`xODApi` closed project; documented behavior): REST endpoints per entity (patients, appointments, procedures, tasks, clock events, security logs, signals via `Signalods.GetSignalOdsForApi`, etc.; `*ForApi(limit,offset,...)` pagination helpers exist in S-classes: `Tasks.GetTasksForApi`, `ClockEvents.GetClockEventsForApi`, `SecurityLogs.GetManyForApi`). Auth header = developer key + customer key (`apikey` table: `CustApiKey`, `DevName`, `CustomerKey`, status `FHIRKeyStatus` (Unknown, Enabled, DisabledByCustomer, DisabledByDeveloper), developer name/email/phone, `DateDisabled`, `FHIRDeveloperNum`, `FHIRAPIKeyNum`); keys issued by HQ developer portal and copied locally. API strong-password requirement; all writes logged with `LogSources.API` and developer name in security log. `OpenDentalAPIService` phantom user (`EServiceTypes`); `ApiPaymentType` pref; `ApiSubscription` perm audit; setup UI `FormFHIRSetup/FormFHIRAPIKeyEdit/FormFHIRAssignKey` ("Setup > Advanced Setup > API").
- **API Subscriptions (`apisubscription`)**: developers register an `EndPointUrl` to receive pushed events: `WatchTable` (enum-as-string of tables to poll), `PollingSeconds`, optional `Workstation`, `UiEventType` (UI-originated events like patient selected), `CustomerKey`, `DateTimeStart` (advanced on each poll), `DateTimeStop` (expiry), `Note`. Events sent blindly (no ack).
- **FHIR** (legacy FHIR STU3 server): `FHIRSubscription` (Criteria, Reason, `SubStatus`, ErrorNote, `ChannelType` rest-hook, endpoint/payload/header, DateEnd, `APIKeyHash`), `FHIRContactPoint`, helper `Misc/FHIRUtils.cs`; log source `FHIR`; Program `FHIR`.
- CCD/CDA export (`EhrCCD.cs`, summary of care), Direct messaging - EHR.
### 14.3 Flows
Developer gets key -> customer enters key in Setup (API) -> enable -> developer calls endpoints -> OD service (OpenDentalService/API service) executes via S-classes with phantom user permissions and audit entries.
### 14.4 Priority
MVP-adjacent: a documented public REST API is a key product feature (Phase 2; design natively). Subscriptions/webhooks Phase 2. FHIR Later (only if certification needed).

---

## 15. eServices & Mobile

### 15.1 Purpose
Cloud-hosted patient-facing and automation services connected to each office DB through the eConnector. Configured in `FormEServicesSetup` (tabs: Signup, Patient Portal, Mobile Web, Mobile Settings, eClipboard, Web Sched Recall/New Pat/Existing Pat/ASAP/Advanced/Notify, Auto Messaging, Texting, Payment Portal, eConnector, Misc, 2FA, Mobile App Device Manage), gated by `EServicesSetup` perm and clinic sign-up lists (`PatientPortalSignedUp`, `MobileWebClinicsSignedUp`, `EClipboardClinicsSignedUp`, `OCRClinicsSignedUp`).

### 15.2 Components
- **Patient Portal** (`PatientPortalURL`, `userweb` logins, `SessionToken`, `PatientPortalInvite` auto-comm, `PatientPortalNotify*`): patients view statements/balances, appointments, forms, make payments, message (webmail), view image categories flagged `L`; audit `PatientPortal`/`PatientPortalLogin` tags; `LoginAttempt` throttling; `FamPhiAccess`.
- **Web Sched**: recall appointment booking (`WebSchedRecall` emails/texts with short-GUID links `EServiceShortGuid`), **New Patient Appointment** (defs `WebSchedNewPatApptTypes`, time patterns, insurance/verify info, double-booking and blockout rules, `WebSchedCarrierRule`), **Existing Patient** (`WebSchedExistingApptTypes`), **ASAP** list notifications (`AsapComm`, `WebSchedASAP*`), authentication via email/text codes, provider selection rules (`WebSchedProviderRule`), confirm statuses, aggregated messages; alerts `WebSchedNewPat`, `WebSchedNewPatApptCreated`, `WebSchedASAPApptCreated`, `WebSchedRecallApptCreated`.
- **eClipboard** (tablet/phone check-in, `MobileAppDevice` rows: device name, unique id, `IsEclipboardEnabled`, `IsBYODDevice`, last activity/login, page `MADPage`): self check-in (`EClipboardAllowSelfCheckIn`), forms/eForms list per clinic (`EClipboardSheetDef` with prefill status, age range, resubmit interval, frequency), image capture (`EClipboardImageCaptureDef`, OCR types, self-portrait), payment on check-in, BYOD SMS, 2FA, kiosk mode, clinical PIN (`EClipboardClinicalPin`) for exam sheets on ODTouch; web-form ingestion into `Sheet`/`EForm` (`FormAdded` perm).
- **eForms** (`EFormDef/EFormFieldDef/EForm/EFormField/EFormImportRule/EFormInternal/EFormFiller/EFormImport`): configurable digital forms replacing Sheets for web/mobile with import rules mapping answers to patient/insurance fields; `EFormEdit/EFormDelete` perms.
- **Web Forms** (legacy): HQ-hosted forms (`WebForms_Sheet/WebForms_SheetDef/WebForms_SheetField/WebForms_Log/WebForms_Preference` in `WebTypes/WebForms`), office downloads submissions (`WebFormsDownloadAutomcatically`, `WebFormsDownloadAlertFrequency`, `WebFormsAutoFillNameAndBirthdate`), matches/creates patients; `WebFormAccess` perm; keyed by `RegistrationKeyNum`/`DentalOfficeID`.
- **Mobile**: `MobileWeb` (ODTouch-era web UI: login via `MobileWebPin`, `SessionToken` type MobileWeb, `MobileDataByte` payload exchange: base64 data+code+tag by `ActionType`, expiry), **ODMobile** app (`EnumAppTarget.ODMobile`; text messages, appointments, patients), **ODTouch** (clinical exam sheets/perio; `IsODTouchEnabled`, `ODTouchDeviceLimit`), `MobileBrandingProfile` (office description/logo per clinic), **push notifications** (`MobileNotification`: `MobileNotificationType` CI_CheckinPatient, CI_AddSheet, CI_RemoveSheet, CI_GoToCheckin, CI_NewEClipboardPrefs, IsAllowedChanged, ODM_LogoutODUser, CI_TreatmentPlan, CI_RemoveTreatmentPlan, CI_SendPayment, CI_RefreshPayment, CI_PaymentPlan, CI_RemovePaymentPlan, ODT_ExamSheetsAll, ODT_ExamSheet, ODT_PrintError, ODM_NewTextMessage, CI_AddEForm; per-device or by tags, with expiry; `MobileNotification` audit perm; `PushNotification*` helpers).
- **Auto-communications** (see 6): eConfirmations/eReminders/thank-yous/arrivals/birthdays/reactivation/MsgToPay with per-clinic `ApptReminderRule`; quiet hours (`AutomaticCommunicationTimeStart/End`), `AutoCommExcludeDate`, `EConfirmExcludeDays`, `CommOptOut`, `ApptConfirmExclude*`.
- **Payments online**: Payment Portal (`PaymentPortalSubDomain`, `XWebResponse`, `OnlinePaymentsMarkAsProcessed`, alert `OnlinePaymentsPending`), text-to-pay links (`TextPaymentLink*`), `MsgToPay`.
- **eConnector service** statistics/monitoring (`EConnectorStatistics`, `EServiceSignal` with severity, `InvalidTypeHistory`, `ShutDownAlert`), `EServiceLog` activity log, `EServiceShortGuid` short URLs (`RedirectShortURLsFromHQ`), UTM tracking (`Utm`).
- **Email hosting / Mass email / Postcards**; **Signup portal/Resellers** (`Reseller`, `ResellerService` for hosted URLs; HQ-only).

### 15.3 Actors/flows
Patient (portal/web sched/forms/check-in), front desk (accept forms, review web-sched appts), admin (signup/config). Flow (Web Sched recall): OpenDentalService/eConnector builds list of due recalls -> sends link (SMS/email) with short GUID -> patient opens HQ-hosted page -> picks slot computed from schedule/blockouts/op rules (time slots computed by `WebTypes/WebSched/TimeSlot` code against office data fetched through eConnector) -> HQ posts appointment to office via eConnector -> appt created, `Commlog`, optional confirmation status, alert. Flow (eClipboard): front desk clicks "Send to eClipboard"/patient self check-in -> MobileNotification to device -> device loads forms via HQ -> submission -> office imports into Sheet/EForm -> staff review.

### 15.4 Priority
MVP: none required for first release except optional patient email/SMS reminders. Phase 2: eReminders/eConfirmations, Web Sched, patient portal, digital forms/eForms, online payments. Later: eClipboard/ODTouch/ODMobile apps, kiosk, mass email, resellers.

---

## 16. Multi-office: Clinics, Central Manager (CEMT), Replication, Archive

### 16.1 Purpose
Run one practice across many locations in a single DB (Clinics), or manage many independent DBs from one console (CEMT), or scale reads with replication.

### 16.2 Features
- **Clinics (single DB multi-location)**: see section 4; patient has `ClinicNum`; operatories/appointments/procs/claims/payments/statements/commlogs carry ClinicNum; per-clinic prefs, phones, billing addresses, email accounts, SMS numbers, eService sign-ups; `ClinicAllowPatientsAtHeadquarters`, regions (Def), `UserClinic` restrictions; most reports and billing lists filter by selected clinics; `Clinics.ClinicNum` is the "current clinic" per workstation (`ClinicTrackLast`, `UserOdFkeyType.ClinicLast`); security `ClinicIsRestricted`; HQ clinic (0) concept; `ClinicsChanged` alerts; `PatientMaintainedOnUserChange`.
- **Central Manager (CEMT)**: standalone app (`CentralManager`) with its own DB (`CentralManagerPassHash/Salt`, `CentralManagerSecurityLock`); `CentralConnection` (ServerName, DatabaseName, MySqlUser/Password, `ServiceURI` (middle tier), OdUser/OdPassword/OdPassHash, `ConnectionStatus`, `WebServiceIsEcw`, `HasClinicBreakdownReports`, `SslCA`, `IsAutomaticLogin`, `ItemOrder`); `ConnectionGroup`/`ConnGroupAttach` (set of DBs for report grouping, pref `ConnGroupCEMT`); features: connect to a chosen office DB (launch client), multi-DB **patient search** and **patient transfer** between DBs, **consolidated Production & Income** across DBs (`FormCentralProdInc`, `RpProdInc` isCEMT mode), **central security** (users/groups/permissions with `IsCemtSyncKey` columns `UserNumCEMT/UserGroupNumCEMT`; push to child DBs via `CentralSyncHelper`), central password change, report setup (`FormCentralReportSetup`), user settings; flagged columns `IsNotCemtColumn` are excluded from sync (e.g., Userod passwords/fail counts). `CentralManagerUseDynamicMode/IsAutoLogon`, `ConnectionSettingsHQ`.
- **Replication** (`ReplicationServer`: `ServerId`, `RangeStart/RangeEnd` PK ranges per server, `AtoZpath`, `UpdateBlocked`, `SlaveMonitor`; `RandomPrimaryKeys` pref; `ReplicationFailureAtServer_id`, `ReplicationUserQueryServer` (run User Queries on replica)); setup perm `ReplicationSetup`; alerts if replication lags. Master-master or master-slave handled at MySQL level; app avoids PK collisions by per-server auto-increment offset/range and allows a designated read replica for reports (`ReportingServer*`, `ReadOnlyServer*`).
- **Archive**: `ArchiveDate/ArchiveKey/Archive*` prefs: move old data to an archive DB (`FormArchive`, security log & audit trail archival `AuditTrailUseReportingServer`).
- **Sites** & **Super families** as patient-grouping aids.

### 16.3 Flows
CEMT: add connection(s) -> test -> create connection groups -> run consolidated reports / push security -> open child office with auto-login. Replication: set ServerId/ranges per DB -> app uses `RandomPrimaryKeys`/ranges when inserting.

### 16.4 Priority
MVP: single-DB clinics with clinic scoping everywhere (design `ClinicNum` into data model from day 1). Phase 2: central admin console for multi-tenant (replace CEMT with native multi-tenant SaaS); read replica for reporting. Later: PK-range replication, archive.

---

## 17. Server Operations: DB Maintenance, Backups, Updates, Services

### 17.1 DB Maintenance (DBM) - `Data Interface/DatabaseMaintenances.cs` (~204 `[DbmMethodAttr]` methods) + `DatabaseMaintenance`, `DbmLog` tables
- Each DBM method has modes **Check / Breakdown / Fix** (`DbmMode`), result text, and optional `[DbmMethodAttr]` flags (HasBreakDown, HasPatNum, IsCanada, IsPatDependent, IsOneOff, IsReplicationUnsafe, HasExplain, HasWarningMessage). `databasemaintenance` table tracks method name, hidden, old, last run; `DbmLog` records every fix (UserNum, FKey+type, action Insert/Update/Delete, method, text) for undo-ability/audit. Windows: `FormDatabaseMaintenance` (all), `FormDatabaseMaintenancePat` (single patient), `FormDatabaseMaintTemp`. Pref `DatabaseMaintenanceDisableOptimize/SkipCheckTable`, `DatabaseIntegritiesWhiteList`, `CorruptedDatabase`.
- Method families (representative names): MySQL server option validation, zero/invalid dates, special characters in notes, clinicnum negative, appointment inconsistencies (no pattern, no date/procs, planned duplicate item order, completed with TP attached, ending on different day), claim integrity (invalid sub/patnum/prov, writeoff sums, claimproc orphans/duplicates/mismatched status, estimates attached to group notes), clearinghouse, deposit/payment/paysplit integrity (amount mismatches, missing splits, detached deposits, unearned/prepay), payplan, procedure log (invalid codes/provs/appts/clinic/tooth ranges/units/base units, attached to wrong appts), patient (bad guarantor, missing clinic, super family head, hidden primary provider), patplan ordinal duplicates, provider hidden-but-used, program property duplicates, perio measure duplicates, preferences sanity (allergies/medications/problems "indicate none", deposit start date, practice provider, ins billing prov), orphaned eClipboard defs, group permission invalid NewerDays, etc.
- Run automatically on update and from Tools > Database Maintenance; `SecurityLog` source `DBM`; DBM can recreate missing patients.

### 17.2 Backups
- `FormBackup` (perm `Backup`; log "FormBackup was accessed"): local backup (MySQL dump + A-to-Z copy), restore (`BackupRestore*FromPath/ToPath`), reminder (`BackupReminderLastDateRun`), `BackupExcludeImageFolder`, `BackupIndexesDisabled`; **supplemental backup** (`SupplementalBackup*`: scheduled upload to network share/cloud with size/timeout limits, via OpenDentalService); `RegistrationKey.DateTBackupScheduled/BackupPassCode` for HQ-hosted backup service; `MySQLManager` tool manages DB users; `ServiceManager` manages services. DB integrity: `DatabaseIntegrityCheck` standalone tool.

### 17.3 Update/upgrade flow
Admin runs `FormUpdate` (checks `UpdateServerAddress` for new version, registration/support status via HQ web service `WebServiceMainHQProxy`), downloads installer (`UpdateFileCopier` replaces binaries), sets `UpdateInProgressOnComputerName` lock (other workstations see `FormUpdateInProgress`), first client on new version runs `ConvertDatabases` (sequential `ToX_Y_Z` methods inside try/catch with automatic backup-first prompt), refreshes `ProgramVersion`, runs hashing/`SecurityHash`, DBM subset, then releases the lock. Other clients block until their binary matches (shared `ProgramVersion`). `UpdateMultipleDatabases` pref lists extra DBs to update at once; `UpdateStreamLinePassword`, proxy prefs; `UpdateHistory` logs.

### 17.4 Misc ops
Query Monitor and `SlowQueryLogTool`; `HasVerboseLogging`, `Logger.LogToPath` categories (Startup, Signals...); `ActiveInstance` (who is logged in from which computer/process; heartbeat `DateTimeLastActive`; used for forced shutdown, session limits); `Computer.LastHeartBeat`; time sync (`NistTimeServerUrl`, `LocalTimeOverridesServerTime`); `TempFolderDateFirstCleaned`; `SendUnhandledExceptionsToHQ` (bug submissions `BugSubmission`); `ShutDownNow` signal; `TestLatency` tool; `FormCloudManagement`.

### 17.5 Priority
MVP: automated DB backups + migrations framework + version lock. Phase 2: data-integrity checks (rebuild only the invariants that your schema can't enforce with constraints; many DBM checks exist because MySQL schema lacks FKs), update orchestration. Later: Windows-service/ServiceManager tooling.

---

## 18. Registration / Licensing

- `RegistrationKey` (`PatNum` = the customer-patient in HQ's own OD DB, `RegKey`, `Note`, `DateStarted/DateDisabled/DateEnded`, `IsForeign`, `UsesServerVersion`, `IsFreeVersion`, `IsOnlyForTesting`, `VotesAllotted` (feature-request voting), `IsResellerCustomer`, `HasEarlyAccess`, backup schedule/passcode). Practice-side: pref `RegistrationKey` (+ `RegistrationKeyIsDisabled`); entered in `FormRegistrationKey`; validated at startup and with HQ (`WebServiceMainHQ` `IWebServiceMainHQ` proxies: real, mock demo). Support status shown via Help > Support Status (`MenuItemSupportStatus`); eServices signup uses the key to bind office <-> HQ (`WebForms_Sheet.RegistrationKeyNum`). `LicenseAgreementAccepted` + `LicenseAccept` audit perm; `RegistrationKeyCreate/Edit` audit perms are HQ. `Reseller`/`ResellerService` for reseller customers; `DistributorKey`; `LimitedBetaFeature` (per-clinic beta signups); `ShowFeatures`. Free/open-source distribution: the repo's `README`/license implies the code is open; the commercial value is the hosted services + support.
- **Rebuild**: replace with your own tenant/subscription model; treat key-validation as out of scope.

---

## 19. Alerts

### 19.1 Purpose
Cross-workstation notifications displayed in the main menu ("Alerts (N)") and a pop-up/alert window.
### 19.2 Features
- `AlertItem` (ClinicNum (-1 = all clinics), Description, `Type` (`AlertType`: Generic, OnlinePaymentsPending, VoiceMailMonitor, RadiologyProcedures, CallbackRequested, WebSchedNewPat, WebSchedNewPatApptCreated, NumberBarredFromTexting, MaxConnectionsMonitor, WebSchedASAPApptCreated, AsteriskServerMonitor, MultipleEConnectors, EConnectorDown, EConnectorError, DoseSpotProviderRegistered, DoseSpotClinicRegistered, WebSchedRecallApptCreated, ClinicsChanged, ClinicsChangedInternal, MultipleOpenDentalServices), `Severity` (Normal, Low, Medium, High), `Actions` flags (MarkAsRead=1, OpenForm=2, Delete=4, ShowItemValue=8), `FormToOpen`, FKey, `ItemValue`, `UserNum` (specific user or 0 all), `SecDateTEntry`), `AlertRead` (per-user read marker), `AlertSub` (per-user, per-clinic subscription by type or category), `AlertCategory` (internal or HQ categories) + `AlertCategoryLink` (type -> category). Setup: Alert Categories. Prefs: `AlertCheckFrequencySeconds`, `AlertInactiveMinutes`, `EmailAlertMaxConsecutiveFails`. Signals: `AlertSubs` invalid type. Clicking an alert opens the relevant form (e.g., Web Sched appt, text message, eConnector status).
### 19.3 Priority
Phase 2 (notification center with subscription by category/clinic).

---

## 20. Automation / Triggers

- `Automation` (`Autotrigger` = `EnumAutomationTrigger`: ProcedureComplete, ApptBreak, ApptNewPatCreate, PatientOpen, ApptCreate, ProcSchedule, BillingTypeSet, RxCreate, ClaimCreate, ClaimOpen, ApptComplete; `ProcCodes` (comma list filter), `AutoAction` = `AutomationAction`: PrintPatientLetter, CreateCommlog, PrintReferralLetter, ShowExamSheet, PopUp, SetApptASAP, ShowConsentForm, SetApptType, PopUpThenDisable10Min, PatRestrictApptSchedTrue/False, PrintRxInstruction, ChangePatStatus; `SheetDefNum`, `CommType`, `MessageContent`, `AptStatus`, `AppointmentTypeNum`, `PatStatus`) + `AutomationCondition` (`CompareField` `AutoCondField` (e.g. NeedsSheet, Problem, Medication, Allergy, Age, Gender, Labresult, InsuranceNotEffective, ...), `Comparison` (`AutoCondComparison`: Equals, GreaterThan, LessThan, Contains), `CompareString`) - e.g. "when procedure D0120 completed AND patient age < 18 -> print letter / create commlog / pop up". Evaluated client-side by `AutomationL.Trigger` when the UI event occurs (not a server job); DBM checks "AutomationTriggersWithNoSheetDefs". `Popup`s from automation use `EnumPopupLevel.Automation`.
- Related schedulers: `ScheduledProcess` (OpenDentalService: RecallSync, InsVerifyBatch, Statements; Daily), `AutoCodes`, `Reminder rules` (`ReminderRule` EHR clinical decision support), **eRouting** (`ERoutingDef/ERoutingActionDef/ERouting/ERoutingAction`: configurable patient check-in/out workflow checklists), `Requirements/Evaluations` (dental school).
- Priority: Phase 2 (simple rules engine; consider server-side event bus).

---

## 21. Internal Tools & Peripheral Domains (brief)

- **HQ-only (skip)**: Job Manager (`Job*`, bugs, feature requests, quotes, sprints, `JobManagerDashboard`), Phones/Asterisk (`Phone*`, `PhoneMetrics`, `ChanSpy`), Web Chat (`WebChat*`), AI chat (`OpenAi*`, `AiChatSession` perm), Customer Management/Billing (`Cloud/EService/SMS/API billings`, `CustReference`), Resellers/Signup portal, Child daycare (`Child*` tables, `FrmChildCareMap`), FAQ (`Faq`), HQ triage, Broadcast Monitor.
- **Dental school**: `SchoolClass/SchoolCourse`, `GradingScale(+Item)`, `Evaluation(+Criterion/Def)`, `ReqNeeded/ReqStudent`, Instructors/Students (`AdminDentalStudents/Instructors/Evaluations` perms; `SecurityGroupForStudents/Instructors`). Later.
- **EHR / Meaningful Use / CQM** (`xEHR` external, many `Ehr*` tables: labs, measures, med orders, care plans, vaccines (`VaccineDef/VaccinePat/VaccineObs`), CDS (`CDSPermission`, `EhrTrigger`), `Encounter`, `Vitalsign`, `Intervention`, summary of care CCD, `EhrProvKey/QuarterlyKey` (HQ-issued); Pref `ShowFeatureEhr`, `MeaningfulUseTwo`). Later/optional.
- **Orion** (obsolete oncology program link: `OrionProc`), **Public health** (`Screen`, `ScreenGroup`, `ScreenPat`, sealant measure), **Anesthesia** module (`AnesthMed*`, `EnableAnesthMod`), **Ortho charts** (`OrthoChart*`, `OrthoCase`, `OrthoSchedule`) - covered in clinical specs.

---

## 22. Non-Functional Requirements

### 22.1 Audit logging & HIPAA-relevant controls
- Central `securitylog` with ~263 permission-tagged event types; per row: user, workstation (client name even through middle tier), timestamp, patient, free text, FKey, source system, hash. Required by EHR rules: Copy, Printing, MedicalInfoViewed, PatientPortal logins, EhrEmergencyAccess ("break-glass").
- Immutable-by-convention: no UI to edit/delete except bulk purge by date by a permission holder (`DeleteBeforeDateInclusive`); `SecurityLogHash` and `LogHash` provide tamper evidence; `SecurityHash` columns on financial/patient tables (2025+).
- Authentication: salted SHA3-512; 5-fail lockout; strong-password mode; forced reset; AD integration; auto log-off; badge login; MFA only for eClipboard/portal (2FA pref `EClipboardDoTwoFactorAuth`, `FormEServices2FactorAuthentication`).
- Least privilege: per-permission FKey/date scoping; read-only SQL for ad-hoc queries (second MySQL account); `IsHighSecurity` program properties; SSN/DOB masking with logged unmask; patient/clinic restrictions; archived patient lockdown; DB credentials hidden behind middle tier.
- Data-protection gaps to improve in rebuild: DB passwords in `FreeDentalConfig.xml` are only obfuscated; client re-sends plaintext password on every middle-tier call; supplier/credential passwords in tables (`Supplier.Password`, `EmailPassword`, `ProgramProperty`) are weakly obfuscated (`IsMasked` is display-only); no field-level encryption of PHI (SSN stored plain unless masked in UI).
- Retention: `ArchiveDate`, bulk purge tools; `Deleted objects` tracking (`DeletedObject` for sync clients).
### 22.2 Multi-tenancy / clinic scoping
- One database = one practice (tenant). Multi-location via `ClinicNum` on most operational tables; `Clinic 0` = HQ/unassigned; user clinic restriction; clinic prefs; per-clinic eService/SMS/email identities. Cross-tenant admin only via CEMT (separate app/DB). Cloud hosting runs a DB (or middle-tier virtual path) per customer. Rebuild: introduce true tenant id + clinic id hierarchy; row-level access checks mirroring `UserClinic`.
### 22.3 Performance patterns
- Whole-table in-memory caches for setup data (defs, prefs, providers, clinics, fee schedules (with `FeesUseCache`/`MiddleTierCacheFees`), programs, etc.) invalidated via signals; `ClientMT` also caches via `GetCacheDs` bundles on login.
- Polling timers (signals ~every few seconds, appts `ApptsCheckFrequency`, alerts `AlertCheckFrequencySeconds`, inactive back-off `SignalInactiveMinutes/AlertInactiveMinutes`) with watermark timestamps; high-priority vs regular signal queues; `DoLimitTaskSignals`.
- Denormalization for speed: `FamAging` (family aging table; `AgingIsEnterprise`, `AgingCalculatedMonthlyInsteadOfDaily`), `TaskAncestor`, `DashboardCell.LastQueryData`, `PageContentPlainText`, planned/unscheduled lists.
- "Enterprise" toggles for very large DBs (`Enterprise*` prefs: manual refresh of task lists, exact-match phone search, appointment list limits), reporting server/read replica, query monitor, `LargeTableHelper` for schema changes, paging in API (`limit/offset`), diff-based UPDATE (only changed columns), threads (`ODThread`) for background work with thread-static user context propagation.
- Time: server time (`MiscData.GetNowDateTime`) is the source of truth for signals/locks (`LocalTimeOverridesServerTime` optional); MySQL second-granularity timestamps worked around with `< NOW()` boundaries.
### 22.4 Reliability / operations
Heartbeats (`Computer.LastHeartBeat`, `ActiveInstance`, `OpenDentalServiceHeartbeat`, `AsteriskServerHeartbeat`), service-down alerts, shutdown-all signal, version lock, update-in-progress lock, unhandled exception reporting, verbose logging switch, DBM.
### 22.5 Localization
Every UI string via `Lan.g`; DB-stored translations per culture; US/Canada/UK/NL/etc. behaviors (CDAnet, RAMQ, NHS, Dutch clearinghouses); tooth numbering international flag; date/phone/zip formats per culture (`USlocales`, `TelephoneNumbers`).
### 22.6 Platform
Windows-first (WinForms, WPF, Word interop, TWAIN scanners, registry, named pipes) with Linux packaging stubs (`BUILDING.Linux`, `packaging/`); cloud via Thinfinity/AppStream; ODXam mobile; MySQL 5.x-8.x/MariaDB (MySQL-specific SQL).

---

## 23. Consolidated Rebuild Priorities (this domain)

| Tier | Items | Reason |
|---|---|---|
| **MVP** | Users/groups/permissions + central IsAuthorized + audit log + lockout/strong password; prefs/definitions/display-field config; providers/clinics/employees/schedules; tasks; email send/templates; signals/pub-sub cache invalidation; core reports (Prod/Inc, Aging, daily sheets, outstanding ins, procs not billed); billing & claim send hub (Manage module); DB migrations + backups; ClinicNum scoping | Required for any practice to operate safely; permission/audit model is cross-cutting and expensive to retrofit |
| **Phase 2** | Time clock/payroll; user query sandbox, dashboards, graphical reports, per-report permissions; SMS + auto-comm engine; Web Sched / portal / eForms; payments bridges, eRx, PDMP, top imaging bridges; REST API + webhooks; HL7 generic engine; alerts center; automation rules; DBM-style integrity checks; Central/multi-tenant admin; read replica; secure email; wiki lists | High-value differentiators but separable |
| **Later** | Long-tail imaging/ceph/perio bridges, FHIR, EHR/MU, dental school, replication PK ranges, quick-message buttons, Word letter merge, supplies/equipment, HQ internal tools, RDL/ODR, Orion/daycare/anesthesia | Niche, legacy, or vendor-specific |

---

## 24. Open questions / gotchas for rebuild

1. **Permission semantics are non-uniform**: FKey meaning differs per PermType (Reports -> DisplayReportNum; AdjustmentTypeDeny -> DefNum and is an inverted "deny" row; DashboardWidget -> widget id; LogFeeEdit logs FeeNum not CodeNum). Date/days limits only apply to a hard-coded set (`GroupPermissions.PermTakesDates`), with special-case min-date handling. Document and test each. Global lock date applies only to a hard-coded list and has exemptions (admin, bypass proc codes, sheet defs).
2. **Many permissions are audit-only** (no UI) but are still written to `grouppermission`-keyed enum values; the enum integers must remain stable if migrating data. Several are HQ-only; decide to drop.
3. **Enum-as-int stored in DB** across hundreds of columns; `ProgramName` and `WatchTable` are stored as strings. Migration tooling must map these.
4. **Stringly-typed preferences**: ~1,270 keys all as text; types only in attributes; some prefs have misspellings baked in (`ShowPreferedReferrals`, `ArManagerExcluded*`, `PriClaimRecieved...`, `ServicesHqMySqpPasswordObf`). Keep a compatibility mapping if importing data.
5. **`Meth` + reflection middle tier** couples client API to method names/signatures; version must match DB exactly. A rebuild should define an explicit API; do not replicate reflection dispatch.
6. **Credentials**: middle tier re-validates user+password on every call and keeps plaintext password client-side; replace with tokens/OIDC. `GetTableLow` lets clients send raw SQL to the server - never replicate.
7. **Signals are poll-based and eventually consistent** (second-granularity timestamps, `< NOW()` workaround, per-client watermarks); rebuild can use real push but must preserve InvalidType-to-cache mapping and appointment-book targeted refresh semantics (`DateViewing`, operatory-scoped).
8. **Clinic semantics**: `ClinicNum=0` can mean "HQ", "none", or "all" depending on context; `-1` used for "all clinics" in alerts; users with `ClinicIsRestricted` have 'All' removed in many dropdowns; reports silently filter. Define a single scoping model.
9. **Time card math** (OT after N hours/day or week, weekend rate 3, auto vs manual override columns, breaks, protected leave adjustments, PTO) is subtle; `ClockEvent` stores TimeSpans possibly negative (adjust) - confirm payroll rules with a customer.
10. **Standard report formulas** (Production = fees +/- adjustments +/- writeoffs; Income = payments incl. ins; "net production", provider payroll) depend on ~20 prefs; read `RpProdInc.cs`, `RpAging.cs` and `RpCustomAging.cs` carefully before re-implementing; numbers must tie out to user expectations (this document lists intent, not formulas - **inferred** from names for most reports).
11. **Bridges are largely file/exe based and Windows-only** (registry, COM, named pipes, DDE, 1252-encoded info files); a cloud rebuild needs a local agent for them. Confirm which vendors matter before porting.
12. **eServices depend on Open Dental HQ servers** (eConnector, HQ SMS gateway, Web Sched hosting, email hosting, payment portal, push notifications, registration key validation). None of this exists in the repo; the rebuild must provide its own backend equivalents, using the DB tables/DTOs (`WebTypes`, `AutoComm`, `MobileNotification`, `EServiceShortGuid`) as the contract.
13. **Closed-source modules referenced but absent**: REST API server (`xODApi`), EHR (`xEHR`), `OpenDentalWebApps`, `xBridges`, `xCDT/xODCrypt`. Their behavior is only visible indirectly (tables, `*ForApi` helpers).
14. **DBM exists because the schema has few foreign keys/constraints**; ~200 checks encode implicit invariants (paysplit sums, claimproc status vs claim, planned appt ordering). A rebuild with enforced constraints can drop many, but data migration from OD must run equivalent checks first.
15. **Security hash/tamper columns started 2025-03-27**; data created before that date lacks hashes - migration must tolerate nulls.
16. **Letter merge and some email features require Microsoft Word / Windows**; `Letter` is flagged obsolete; Questionnaire is obsolete.
17. **Version drift**: `To24_3_xx` conversions seen; the DB tail may include features (e.g., eForms, OrthoChartTab, MobileNotification) that are partially rolled out (`LimitedBetaFeature`, `*UseDefaults` prefs). Confirm feature flags with product owner.
18. **Time zones**: `Clinic.TimeZone` exists but DB timestamps are server local; eService schedules assume clinic time; decide UTC storage + clinic offset.
19. **Reseller/HQ-only enums** (permissions 166-256 subsets, DefCats 45/54, AlertTypes MaxConnectionsMonitor/VoiceMailMonitor...) are polluting shared enums; exclude them from the rebuilt public model.
20. **Open Dental's published manual** (https://www.opendental.com/manual/) was not fetched for this draft; terminology above is from code. Validate user-facing names against the manual before finalizing UX specs.

---

## Appendix A. Standard report catalog (DisplayReport.InternalName -> UI action)
Source: `OpenDental/Forms/FormReportsMore.cs` switch; each launch writes a `Reports` security-log entry; each is permission-checked with `GroupPermissions.HasPermission(user, Reports, DisplayReportNum)` (FKey = that report's `DisplayReportNum`; FKey 0 grants all).

| InternalName | Category | Form / builder | Notes |
|---|---|---|---|
| ODToday | ProdInc | FormRpProdInc (Daily, today..today) | Daily P&I |
| ODYesterday | ProdInc | FormRpProdInc (Daily) | On Monday jumps back to Friday (-3 days) |
| ODThisMonth / ODLastMonth | ProdInc | FormRpProdInc (Monthly) | 1st..last day |
| ODThisYear | ProdInc | FormRpProdInc (Annual) | Jan 1..Dec 31 |
| ODMoreOptions | ProdInc | FormRpProdInc | free date range, provider/clinic filters |
| ODProviderPayrollSummary / Detailed | ProdInc | FormRpProviderPayroll | per-provider payroll basis |
| ODMonthlyProductionGoal | ProdInc/Monthly | FormRpProdGoal / RpProdGoal | scheduled production vs goal |
| ODAdjustments | Daily | FormRpAdjSheet / RpAdjSheet | requires provider link or ReportDailyAllProviders |
| ODPayments | Daily | FormRpPaySheet / RpPaySheet | same provider rule |
| ODProcedures | Daily | FormRpProcSheet / RpProcSheet | same provider rule |
| ODWriteoffs | Daily | FormRpWriteoffSheet / RpWriteoffSheet | |
| ODRoutingSlips | Daily | FormRpRouting / RpRouting | printable per-appointment slips |
| ODNetProdDetailDaily | Daily | FormRpNetProdDetail | uses `NetProdDetailUseSnapshotToday` |
| ODAgingAR | Monthly | FormRpAging / RpAging | buckets 0-30/31-60/61-90/90+ |
| ODCapitation | Monthly | FormRpCapitation / RpCapitation | |
| ODFinanceCharge | Monthly | FormRpFinanceCharge / RpFinanceCharge | |
| ODPPOWriteoffs | Monthly | FormRpPPOwriteoffs / RpPPOwriteoff | |
| ODPaymentPlans | Monthly | FormRpPayPlans / RpPayPlan | |
| ODReceivablesBreakdown | Monthly | FormRpReceivablesBreakdown | |
| ODUnearnedIncome | Monthly | FormRpUnearnedIncome | |
| ODInsuranceOverpaid | Monthly | FormRpInsOverpaid / RpInsOverpaid | |
| ODPresentedTreatmentProd | Monthly | FormRpPresentedTreatmentProduction | by presenter |
| ODTreatmentPresentationStats | Monthly | FormRpTreatPlanPresentationStatistics | |
| ODInsurancePayPlansPastDue | Monthly | FormRpInsPayPlansPastDue | |
| ODHiddenPaySplits | Monthly | FormRpHiddenPaySplits | data-integrity style |
| ODDynamicPayPlanOvercharged | Monthly | FormRpDPPOvercharged | |
| ODActivePatients | Lists | FormRpActivePatients | |
| ODAppointments | Lists | FormRpAppointments | |
| ODBirthdays | Lists | FormRpBirthday | |
| ODBrokenAppointments | Lists | FormRpBrokenAppointments | |
| ODInsurancePlans | Lists | FormRpInsCo | |
| ODNewPatients | Lists | FormRpNewPatients | |
| ODPatientsRaw / ODReferralsRaw | Lists | FormRpPatients / FormRpReferrals | raw exports |
| ODPatientNotes | Lists | FormSearchPatNotes | |
| ODPrescriptions | Lists | FormRpPrescriptions | |
| ODProcedureCodes | Lists | FormRpProcCodes | fee schedule comparison |
| ODReferralAnalysis | Lists | FormRpReferralAnalysis | |
| ODDiscountPlan | Lists | FormRpDiscountPlan | |
| ODRawScreeningData / ODRawPopulationData | PublicHealth | FormRpPHRawScreen / FormRpPHRawPop | |
| ODDentalSealantMeasure | PublicHealth | FormRpDentalSealantMeasure | FQHC quality measure |
| ODEligibilityFile / ODEncounterFile | ArizonaPrimaryCare | FormRpArizonaPrimaryCare* | state export |

## Appendix B. Tables owned by this domain (quick inventory)
| Area | Tables |
|---|---|
| Security | userod, usergroup, usergroupattach, grouppermission, userclinic, userodpref, userodapptview, securitylog, securityloghash, loginattempt, sessiontoken, userweb, patrestriction |
| Staff/clinic | provider, providerclinic, providerclinicLink, providerident, providererx, employee, clinic, clinicpref, clinicerx, site, schedule, scheduleop, clockevent, timeadjust, payperiod, timecardrule, cert, certemployee |
| Tasks | task, tasklist, tasknote, tasksubscription, taskancestor, taskhist, taskunread, tasktaken, taskattachment |
| Messaging | signalod, sigmessage, sigbutdef, sigelementdef, emailaddress, emailmessage, emailattach, emailmessageuid, emailsecure, emailsecureattach, emailtemplate, emailautograph, emailhostingtemplate, smsphone, smstomobile, smsfrommobile, smsblockphone, commoptout, letter, lettermerge, lettermergefield, quickpastecat, quickpastenote, popup, promotion, promotionlog |
| Auto-comm | apptreminderrule, apptremindersent, apptthankyousent, apptnewpatthankyousent, apptgeneralmessagesent, webschedrecall, patientportalinvite, msgtopaysent, asapcomm, confirmationrequest, autocommexcludedate, webschedcarrierrule, eservicelog, eserviceshortguid, eservicesignal, utm |
| Mobile/eClip | mobileappdevice, mobilenotification, mobilebrandingprofile, mobiledatabyte, eclipboardsheetdef, eclipboardimagecapturedef, eclipboardimagecapture, eform*, eroutingdef/erouting*, terminalactive |
| Reports | userquery, displayreport, dashboardlayout, dashboardcell, dashboardar, famaging |
| Supplies | supplier, supply, supplyorder, supplyorderitem, supplyneeded, dispsupply, equipment |
| Wiki | wikipage, wikipagehist, wikilistheaderwidth, wikilisthist, dynamic `wikilist_*` |
| Setup | preference, definition, deflink, displayfield, printer, computer, computerpref, program, programproperty, toolbutitem, language, languageforeign, languagepat, dictcustom, requiredfield, requiredfieldcondition, limitedbetafeature, scheduledprocess, activeinstance, cloudaddress |
| Integration | hl7def*, hl7msg, hl7procattach, medlab*, apikey, apisubscription, fhirsubscription, fhircontactpoint, pearlrequest, erxlog, xwebresponse, payconnectresponseweb, caredreditwebresponse, xchargetransaction, tsitranslog |
| Multi-DB | centralconnection, connectiongroup, conngroupattach, replicationserver |
| Platform | databasemaintenance, dbmlog, updatehistory, deletedobject, entrylog, registrationkey, reseller, resellerservice, bugsubmission |
| Alerts/Auto | alertitem, alertread, alertsub, alertcategory, alertcategorylink, automation, automationcondition, reminderrule |
(Non-`Crud` Web Forms HQ tables: WebForms_Sheet, WebForms_SheetDef, WebForms_SheetField, WebForms_Log, WebForms_Preference.)

## Appendix C. Full `ProgramName` list (stored as strings in `program.ProgName`)
None, ActeonImagingSuite, Adstra, AiDental, Apixia, Apteryx, AudaxCeph, AvaTax, BencoPracticeManagement, Bamboo, BioPAK, BolaAI, CADI, CallFire, Camsight, CaptureLink, CareCredit, Carestream, CentralDataStorage, Cerec, CleaRay, CliniView, ClioSoft, DBSWin, DemandForce, DentalEye, DentalIntel, DentalStudio, DentalTekSmartOfficePhone, DentForms, DentX, Dexis, DexisIntegrator, Digora, Dimaxis, Divvy, Dolphin, DrCeph, Dropbox, DXCPatientCreditScore, Dxis, EasyNotesPro, eClinicalWorks, EdgeExpress, eRx, EvaSoft, EzDenti, Ez3Di, FHIR, FloridaProbe, Guru, HandyDentist, HdxWill, HouseCalls, IAP, iCat, iDixel, ImageFX, iRYS, JazzClassicCapture, JazzClassicExamView, JazzClassicPatientUpdate, Lightyear, MediaDent, MeditLink, Midway (obsolete), MiPACS, Mountainside, NewTomNNT, Office, One2, Orion (obsolete), OrthoCAD, OrthoInsight3d, OrthoPlex, Oryx, Owandy, PandaPerio, PandaPerioAdvanced, PayConnect, PaySimple, PatientGallery, Patterson, Pearl, PerioPal, PDMP, Pixel, Podium, PORTRAY, PracticeBooster, PracticeByNumbers, PracticeWebReports, PreXionAcquire, PreXionViewer, Progeny, PT, PTupdate, QuickBooksOnline, RapidCall, RayBridge, RayMage, Romexis, Scanora, Schick, SFTP, Shining3D, Sirona, SMARTDent, Sopro, SOTACloud, SteriSimple, ThreeShape, TigerView, Transworld, Triana, Trojan, TrojanExpressCollect, Trophy, TrophyEnhanced, Tscan, UAppoint, Vipersoft, visOra, VisionX, VistaDent, VixWin, VixWinBase36, VixWinBase41, VixWinNumbered, VixWinOld, Xcharge, XDR, XVWeb, ZImage. (~150 values; launch code for ~120 lives in `WpfControlsOD/Bridges/*.cs`; web/API bridges in `OpenDentBusiness/WebBridges` and `OpenDentBusiness/Bridges`.)

## Appendix D. `InvalidType` -> cache/UI refreshed (signal contract)
| InvalidType | Refreshes |
|---|---|
| Prefs | preference cache (+ clinic prefs) |
| Defs | definition cache |
| Security | users, groups, group permissions, user-groups, user-clinics |
| Providers / Employees / Operatories / Sites / Computers | corresponding setup caches |
| Fees / FeeScheds | fee schedule + fee cache |
| ProcCodes / AutoCodes / AutoNotes / ProcButtons / QuickPaste | procedure/chart setup lists |
| Carriers / InsCats / InsFilingCodes / ElectIDs / ClearHouses / ClaimForms | insurance setup lists |
| Programs / ToolButsAndMounts | program links, toolbar buttons, mount defs |
| DisplayFields / PatFields / RequiredFields | grid/field configuration |
| Languages / DictCustoms / ZipCodes / StateAbbrs | localization & lookup |
| Email / Letters / LetterMerge / Sheets | communication templates |
| Task / TaskPopup | task counts and popups (FKey = TaskNum) |
| Appointment / Date (+ DateViewing) | appointment book / schedule refresh for a given date/operatory |
| SigMessages / Signals / AlertSubs | quick messages, generic signals, alert subscriptions |
| ShutDownNow | all workstations exit |
| ReplicationServers / HL7Defs / Automation / TimeCardRules / RecallTypes / Wiki / Medications / Vaccines / AppointmentTypes / UserClinics / OrthoChartTabs / Ebills / ProviderErxs | per-entity caches |
| AllLocal | everything local to a workstation |
| SmsTextMsgReceivedUnreadCount | texting unread badge |
| Jobs / JobPermission / PhoneAsteriskReload / PhoneNumbers | HQ-internal |
