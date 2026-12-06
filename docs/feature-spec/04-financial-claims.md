# 04 - Financial, Insurance Claims, Billing and Accounting (Open Dental 24.3)

Source of truth: C# under `/home/user/opendental`. Paths below are relative to that root. Facts marked **[code]** were read directly from source; items marked **[inferred]** or **[not verified]** were not traced to the bottom and should be re-checked before rebuild.

---

## 0. Domain summary

The financial domain is a double-entry-flavoured *patient ledger* plus an *insurance engine*. Everything revolves around a few core ideas:

1. **Completed procedures are the charges** (`procedurelog.ProcStatus=2`, amount = `ProcFee * (UnitQty+BaseUnits)`). Adjustments (`adjustment`), payment-plan debits and finance charges add/subtract charges. Patient payments (`paysplit`), insurance payments (`claimproc.InsPayAmt`), write-offs (`claimproc.WriteOff`) and negative adjustments are credits.
2. **There is no stored running balance table.** Balances are *derived* by one big UNION query (`Ledgers.GetTransQueryString`, `OpenDentBusiness/Db Multi Table/Ledgers.cs`) and cached on the guarantor's `patient` row (`Bal_0_30, Bal_31_60, Bal_61_90, BalOver90, BalTotal, InsEst, PayPlanDue`). Aging = FIFO application of credits to oldest charges, bucketed by transaction date.
3. **A `ClaimProc` is the atom of insurance.** One row per (procedure x insurance plan/subscriber) holds the *estimate* (BaseEst, InsEstTotal, DedEst, WriteOffEst, overrides) and, once attached to a `Claim`, the *actual* (InsPayAmt, DedApplied, WriteOff). Its `Status` (0..9) governs which numbers count. Estimates are recomputed in memory by `Procedures.ComputeEstimates` -> `ClaimProcs.ComputeBaseEst` using the plan's `Benefit` rows (coinsurance %, deductibles, annual max, frequency, waiting periods, exclusions), fee schedules (UCR / PPO allowed / copay / fixed-benefit / blue-book), COB rule, substitution rules and claim history (`ClaimProcHist`).
4. **Payments are allocated, not just recorded.** `Payment` (header) -> N `PaySplit` rows, each tied to exactly one patient, one provider, one clinic and optionally a procedure, adjustment, or payplan charge. `PaymentEdit` implements auto-split / implicit linking / unearned (prepayment) / income-transfer logic.
5. **Claims are a lifecycle** (`U -> W -> S -> R`, plus `H`, `I`) with paper (claim form render), electronic X12 837D (5010; legacy 4010), Canadian CDAnet, and other proprietary formats through ~25 clearinghouse "comm bridges". Responses arrive as X12 997/999/277/271/835. ERA 835 can be applied manually, semi-automatically, or fully automatically.
6. **Billing** = statements (mail / in-person / email / electronic), dunning messages, installment plans, payment plans (static legacy, dynamic), repeat charges (membership/ortho-style recurring procedures), recurring credit-card charges, finance/billing-charge adjustments, collections export (Transworld/TSI).
7. **Card processing** is via 5+ processors (PayConnect, X-Charge, XWeb/EdgeExpress, PaySimple, CareCredit) storing tokens in `creditcard`.
8. **Accounting module** (chart of accounts / journal / reconcile) is a small separate GL (`account`, `transaction`, `journalentry`, `reconcile`, `accountingautopay`) fed optionally from payments/deposits.
9. Heavy use of **security hashes** (`SecurityHash` on claim, claimproc, paysplit, payplan) and **security-log permissions** (EnumPermType: PaymentCreate, AdjustmentCreate, InsPayCreate, etc.) - rebuild must keep audit trail and lock-date semantics.

Top rebuild risk areas: (a) the estimate engine (Sections 5-6), (b) aging/balance SQL (Section 11), (c) PaymentEdit allocation and income transfers (Section 3), (d) ERA 835 matching/posting (Section 7), (e) PayPlan amortisation versions (Section 10).

---

## 1. Navigation map: the Account module (ledger grid)

**Purpose.** Per-family financial workspace: running ledger, create claims/payments/adjustments/statements/payplans.

**UI code.** `OpenDental/Main Modules/ControlAccount.cs` (4,921 lines). Data assembly: `OpenDentBusiness/Db Multi Table/AccountModules.cs` (`GetAll`, `GetAccount`, `GetSuperFamAccount`, `GetStatementDataSet`, `CreateClaim`).

**Features [code].**
- Main grid `gridAccount` (one row per proc, adjustment, payment, claim, statement, payplan charge, comm entry) with running `balance` column recomputed after sort (`AccountModules.GetAccount` re-runs balance loop after `SortRowsForStatmentPrinting`). Row colours from `DefCat.AccountColors`.
- Toolbar items (ToolBarMain_ButtonClick): Payment, Adjustment, Insurance (menu: Primary / Secondary / Other / Medical claim; also Pre-auth), PayPlan, InstallPlan, RepeatCharge, Statement (menus: Walkout, Email, "More", Limited, Limited Custom, Invoice, Receipt), QuickProcs. Context menus: Add Refund, Multi-adjust, Prepayment, Allocate Unearned, Income Transfer, Dynamic PayPlan, Insurance PayPlan, Send CareCredit CSS, Send Payment To Device, Send "Message to Pay", Sales Tax, Repeat-charge export variants.
- Panels: family member list with balances (`gridAcctPat`), patient info grid, payplan grid (static + dynamic, option "show complete payplans"), repeat-charge grid, ortho cases/auto-ortho grids, TP splits grid, comm-log, claim attachments (snip/paste/history), FamFinancial note (`patientnote.FamFinancial`) and UrgFinNote.
- Date-range filters (`butDatesAll`, `butToday`, service-date view), "show detail" (proc breakdown), "intermingle" family rows vs per-patient sections, hide hidden-unearned splits, exclude transfers.
- Balance header values come from the `misc` datatable (`AccountModules.GetMisc`): `FamFinancial`, `patientPayPlanDue`, `dynamicPayPlanDue`, `payPlanDue`, `balanceForward`, `patInsEst` (= SUM(InsPayEst+WriteOff) of claimprocs with Status=0 for the patient), `unearnedIncome` (= SUM(SplitAmt) of paysplits with UnearnedType>0 across family).
- Insurance-remaining label (`labelInsRem`) opens `FormInsRemain` (deductible/annual max left).

**Actors.** Front desk, billing/insurance coordinator, dentist (view), office manager (adjustments, lock dates), patient (via portal/eServices - out of scope).

**Rebuild priority.** MVP (ledger grid + running balance + create-claim/payment/adjustment entry points). Phase 2 for ortho grids, limited/custom statements, dynamic payplan panels.

---

## 2. Adjustments

**Purpose.** Signed charges/credits not tied to a payment or insurance: discounts, finance charges, write-offs, courtesy, sales tax, late charges, refunds.

**Table `adjustment`** [TableTypes/Adjustment.cs]
| Column | Type | Notes |
|---|---|---|
| AdjNum | PK | |
| AdjDate | date | date shown in account |
| AdjAmt | double | signed |
| PatNum | FK patient | |
| AdjType | FK definition (DefCat.AdjTypes=1) | `Def.ItemValue` "+" or "-" defines sign class (`Defs.GetPositiveAdjTypes/NegativeAdjTypes`) |
| ProvNum | FK provider | |
| ProcDate | date | procedure date when attached to a proc; used in aging-by-proc |
| ProcNum | FK procedurelog (0 if none) | e.g. discount on a procedure |
| ClinicNum | FK clinic | |
| StatementNum | FK statement | only when the statement is an invoice |
| TaxTransID | long | deprecated Avalara id |
| DateEntry / SecUserNumEntry / SecDateTEdit | audit | |

**Features / rules [code].**
- Discount on procedure: `Adjustments.CreateAdjustmentForDiscount` makes negative adj of `procedure.Discount` with `PrefName.TreatPlanDiscountAdjustmentType` when a TP proc with discount is completed.
- Discount plan: `Adjustments.CreateAdjustmentForDiscountPlan` -> adj type = `discountplan.DefNum`, amount = `-Procedures.GetDiscountAmountForDiscountPlanAndValidate`, then stores amount in `procedurelog.DiscountPlanAmt`. Annual-limit counting via `GetAnnualTotalsForPatByDiscountPlan`.
- Sales tax: `ClaimProcs.ComputeSalesTax` = `round((ProcFee - writeOff) * SalesTaxPercentage/100, 2)` (only if `procedurecode.IsTaxed` for estimates); `Adjustments.CreateOrUpdateSalesTaxIfNeeded` keeps a tax adjustment per proc (HQ uses Avalara `WebBridges/AvaTax.cs` - not needed for rebuild).
- Late-charge adjustments (`CreateLateChargeAdjustment`, tracked in `statementprod.LateChargeAdjNum`), Finance/Billing charges (Section 12).
- Prefs: `AdjustmentsForceAttachToProc`, `AdjustmentBlockNegativeExceedingPatPortion`, `AdjustmentsOffsetEachOther`, `RigorousAdjustments` (0=EnforceFully auto-link adjustments to procs, 1=LinkOnly, 2=Manual).
- Paysplits may be linked to an adjustment (`paysplit.AdjNum`) to offset a positive adjustment.
- Aging: positive adjustments are charges dated AdjDate; negative are credits (optionally dated by proc date via pref `AgingNegativeAdjsByAdjDate`/`AgingProcLifo`).

**Priority.** MVP.

---

## 3. Payments and PaySplits (patient payments, allocation, unearned/prepayment, transfers)

**Purpose.** Record money from patients/families, allocate to procedures/providers/clinics, manage prepayments (unearned income), refunds, and provider/clinic income transfers.

**UI.** `FormPayment`, `FormPaySplitEdit`, `FormPaymentPlanOptions`, `FormXWeb/FormPayConnect/FormPaySimple` (card), `FormDeposits/FormDepositEdit`. Logic: `OpenDentBusiness/Data Interface/Payments.cs`, `PaySplits.cs`, `Db Multi Table/PaymentEdit.cs` (4,324 lines - the allocation brain).

**Tables [code]**
`payment`: PayNum PK; PayType FK definition(DefCat.PaymentTypes=10) **0 = income transfer**; PayDate; PayAmt (must equal SUM(splits)); CheckNum; BankBranch; PayNote(4000); PatNum (where it displays); ClinicNum; DateEntry; DepositNum FK deposit (0 = not deposited); Receipt (text of CC receipt); IsRecurringCC; PaymentSource enum CreditCardSource (None, XCharge, XWeb, PayConnect, XChargePayConnect, PatientPortal, PaySimple, PaySimpleACH, ... CareCredit=10, EdgeExpress*, API, portal variants up to 22); ProcessStatus (ProcessStat: needs-processing flag for online payments: OfficeProcessed/OnlineProcessed/OnlinePending); RecurringChargeDate; ExternalId; PaymentStatus (None, PaySimpleAchPosted, Settled, Failed); IsCcCompleted; MerchantFee (display only); IsSplit (obsolete).

`paysplit`: SplitNum PK; PayNum FK payment; PatNum; ProvNum; ClinicNum; SplitAmt; DatePay (kept in sync with payment date); ProcNum (0 = unattached); AdjNum; PayPlanNum; PayPlanChargeNum; PayPlanDebitType (0 Unknown/legacy, 1 Principal, 2 Interest); UnearnedType FK definition (DefCat.PaySplitUnearnedType=29; >0 = unearned/prepayment; Def.ItemValue non-empty = "hidden unearned" bucket excluded from aging); IsDiscount/DiscountType/FSplitNum/ProcDate deprecated; SecurityHash over (PatNum, SplitAmt, DateEntry).

**Features.**
- Payment types (Defs), check number, bank/branch, notes, clinic default by pref `PayClinicSetting` (current clinic / patient clinic / hybrid).
- Auto-split on entry: `PaymentEdit.AutoSplitForPayment` (below). "Rigorous accounting" pref `RigorousAccounting`: 0 EnforceFully (auto-split + validity enforced), 1 AutoSplitOnly, 2 Manual (DontEnforce).
- Prepayment / unearned income: unallocated remainder becomes a split with `UnearnedType = PrefName.PrepaymentUnearnedType`, ProvNum 0 allowed. Later `PaymentEdit.AllocateUnearned` (and repeat-charge `RepeatCharges.AllocateUnearned`) creates transfer splits (negative on unearned bucket, positive on proc/provider) so the net on the payment is 0.
- Income transfer: a payment with PayType=0 whose splits sum to 0, used to move credit between providers/clinics/patients (`PaymentEdit.TryCreateIncomeTransfer`, `GetIncomeTransferDataFIFO`, `ReAutoSplitAllPaymentsForFamily`, `DeleteTransfersForFamily`); insurance-overpayment transfers (`TransferInsuranceOverpaymentsForFamily`); claims paid "as total" converted to per-procedure (`ClaimProcs.TransferClaimsAsTotalToProcedures`, `PaymentEdit.TransferClaimsPayAsTotal`).
- Refunds: negative payments (`Payments.MakeNegativePaymentsRefund`), void CC payments (`InsertVoidPayment`).
- Card payments create Payment rows from processors (`InsertFromXWeb/PayConnect/CareCredit/PaySimple`); web/portal payments flagged `ProcessStatus` to be "processed" (allocated) by office staff (`Payments.GetNeedingProcessed`, `ProcessPaymentForWeb`).
- Attach to deposit (`Payments.GetForDeposit`) - cash normally excluded; checks usually deposited (Section 15).
- Security hash on splits (`Payments.ArePaySplitHashesValid`).

**Key flow A: post a patient payment and split it** [code, PaymentEdit]
1. Account toolbar "Payment" (`toolBarButPay_Click`): create `Payment` {PatNum, PayDate=today, ClinicNum per pref, PayType default}. Option "prefer current patient", "prepay", "income transfer".
2. `PaymentEdit.GetLoadData`/`Init` load family procs/adjustments/paysplits/payplan charges/claimprocs; `ConstructAndLinkChargeCredits` builds `AccountEntry` objects (charges: completed Procedure, Adjustment, PayPlanCharge, FauxAccountEntry for payplan credits) each with `AmountOriginal`, `AmountStart`, `AmountEnd` after subtracting credits (earlier paysplits, ins pay, write-offs, negative adj). Credits are *explicitly linked* (split.ProcNum/AdjNum/PayPlanChargeNum) then *implicitly linked* (`ProcessImplicitLinkBucket`) inside buckets keyed by (patient, provider, clinic) in FIFO order.
3. `AutoSplitForPayment`: take entries with `AmountEnd>0`; drop TP procedures and payplan credits on TP procs; if payPlanNum given keep only that plan's entries; user-selected entries ("pay first") sorted to the top; for each entry `split = min(amountRemaining, entry.AmountEnd)` -> `CreatePaySplitHelper` (copies Pat/Prov/Clinic/Proc/Adj/PayPlanCharge/PayPlanDebitType from entry; payplan interest paid before principal); stop when amount exhausted. Remainder -> one unearned split (`UnearnedType=PrepaymentUnearnedType`, PatNum = payment patient, ClinicNum if clinics enabled). Negative payments get no auto splits.
4. User may edit splits (`FormPaySplitEdit`) - validation: SUM(splits)=PayAmt; over-payment of a procedure warns (`IsProcOverPaid`); rigorous mode blocks invalid splits.
5. Save: `Payments.Insert(pay, listPaySplits)`; SecurityLog PaymentCreate; aging recomputed for affected guarantors (`Ledgers.ComputeAging`); optional CC processing first (card buttons disabled once `IsCcCompleted`).
6. Receipt printing/emailing (`menuItemReceipt_Click` -> `Statements.CreateReceiptStatement`, `StmtType`/IsReceipt).

**Business rules / gotchas.**
- Payment.PayAmt == SUM(SplitAmt) always; splits can be on different patients of the family (and even other families for payplan guarantors) and different providers/clinics - this drives provider production/income reports.
- A split affects exactly one patient & one provider (provider income reports depend on it).
- Aging excludes splits whose `UnearnedType` is a *hidden* unearned def (`Ledgers.GetTransQueryString`) and, for dynamic payplans, "hidden unearned" is where prepayment is parked (`PayPlanEdit.ApplyPrepaymentToDynamicPaymentPlan`).
- Income-transfer payments are excluded from some aging/reporting variants (`doExcludeIncomeTransfers`).

**Priority.** MVP for payment + splits + auto-split + unearned; Phase 2 for income transfers, ins-overpayment transfers, rigorous-accounting enforcement.

---

## 4. Claims: data model and lifecycle

**Purpose.** Bill insurance for completed (or pre-auth for planned) procedures; track submission, payment and follow-up.

**UI.** `FormClaimEdit` (4.2k lines), `FormClaimCreate`, `FormClaimsSend` (send queue), `FormClaimProc`, `FormClaimPayTotal/Batch/Edit/List`, `FormClaimOverpay`, `FormClaimResend`, `FormClaimPrint`, `FormClaimAttachment*`, `FormClaimReports`, Canadian forms. Logic: `Data Interface/Claims.cs`, `ClaimProcs.cs`, `Db Multi Table/AccountModules.cs` (`CreateClaim`), `Eclaims/`.

### 4.1 Table `claim` [TableTypes/Claim.cs] (key columns)
- ClaimNum PK; PatNum; DateService; DateSent; DateSentOrig; DateResent; DateReceived.
- **ClaimStatus** (1-char string): `U` Unsent, `H` Hold until primary received, `W` Waiting to send (in queue / ready to print), `P` probably sent (legacy, unused), `S` Sent, `R` Received, `I` Hold for in-process (multi-visit procs not all complete), `A` adjustment (obsolete). C# enum `ClaimStatus {Unsent,HoldUntilPriReceived,WaitingToSend,ProbablySent,Sent,Received,HoldForInProcess}`.
- **ClaimType**: `P` primary, `S` secondary, `PreAuth`, `Other`, `Cap` (capitation); code also uses "Tertiary" in `CreateClaim` [code].
- PlanNum, InsSubNum (coverage billed); PlanNum2, InsSubNum2, PatRelat, PatRelat2 (other coverage shown on claim: limited to one other plan).
- ProvTreat, ProvBill, ProvOrderOverride, ReferringProv/OrderingReferralNum, ClinicNum (single clinic per claim; cannot change).
- Money: ClaimFee (sum FeeBilled), InsPayEst, InsPayAmt, DedApplied, WriteOff, ShareOfCost, PaymentsFromPatient (sum paid specifically to claim).
- Notes/flags: ClaimNote(<=400 for e-claim), ReasonUnderPaid, PreAuthString (X12 REF G3), PriorAuthorizationNumber, IsProsthesis (N/I/R) + PriorDate, AttachedFlags (EoB,Note,Perio,Misc,Unsup + Mail|Elect), AttachmentID, AttachedImages/Models/Radiographs, PlaceService (enum), AccidentRelated (A/E/O) + AccidentDate/ST, EmployRelated(YN), IsOrtho/OrthoDate/OrthoRemainM/OrthoTotalM, SpecialProgramCode (EPSDT etc.).
- Medical/institutional: MedType (0 Dental, 1 Medical, 2 Institutional), UniformBillType, AdmissionTypeCode, AdmissionSourceCode, PatientStatusCode, DateIllnessInjuryPreg(+qualifier 431/484), DateOther(+qualifier), IsOutsideLab, Narrative; child tables `claimcondcodelog` (UB04 condition codes 18-28), `claimvalcodelog` (value codes, up to 12).
- Resubmission: CorrectionType (0 Original, 1 Replacement X12 "7", 2 Void X12 "8"), OrigRefNum (REF F8), ClaimIdentifier (CLM01; defaults to PatNum/ClaimNum; unique per DB check `Claims.IsClaimIdentifierInUse`).
- CustomTracking FK definition (DefCat.ClaimCustomTracking); child `claimtracking` (TrackingType StatusHistory/ClaimUser/ClaimProcReceived; TrackingDefNum, TrackingErrorDefNum from DefCat.ClaimErrorCode).
- Canadian fields: Canadian* (materials forwarded, referral provider/reason, initial lower/upper prosthesis info, mand/max prosth material), CanadaTransRefNum (G01 used for reversal), CanadaEstTreatStartDate, CanadaInitialPayment, CanadaPaymentMode, CanadaTreatDuration, CanadaNumAnticipatedPayments, CanadaAnticipatedPayAmount.
- SecurityHash over (ClaimFee, ClaimStatus, InsPayEst, InsPayAmt).

### 4.2 Table `claimproc` [TableTypes/ClaimProc.cs] - the central insurance row
Identity: ClaimProcNum PK; ProcNum (0 for "pay-by-total" rows and Canadian carrier-issued); ClaimNum (0 for estimates, adjustments, capitation completes); PatNum; PlanNum; InsSubNum; ProvNum; ClinicNum (forced = proc clinic or claim clinic).
Estimate columns (**-1 = blank** for most): BaseEst, InsEstTotal, InsEstTotalOverride, DedEst, DedEstOverride, CopayAmt, CopayOverride, Percentage, PercentOverride, AllowedOverride, PaidOtherIns, PaidOtherInsOverride, WriteOffEst, WriteOffEstOverride, EstimateNote, NoBillIns, InsPayEst, FeeBilled.
Actual columns: InsPayAmt, DedApplied, WriteOff, Remarks, CodeSent (<=5 char alt/trimmed code), ClaimAdjReasonCodes (CSV of CARC from ERA), IsOverpay (Status=NotReceived row that represents an over/under payment), PaymentRow (order on EOB), ClaimPaymentNum FK claimpayment, ClaimPaymentTracking FK definition (rejection reason), PayPlanNum FK payplan (insurance payplan), IsTransfer.
Dates: ProcDate (date of service; used for benefit-year bucketing and, eventually, aging), DateCP (date payment counted for reports and aging; equals ClaimPayment date once attached), DateEntry (when set to Received/Supplemental), DateSuppReceived, DateInsFinalized, LineNumber.
SecurityHash over (ClaimNum, Status, InsPayEst, InsPayAmt).

**ClaimProcStatus enum [Db/Enumerations.cs:646]**
| # | Name | Meaning |
|---|---|---|
| 0 | NotReceived | on a claim, sent/created, no payment yet. Counts as insurance estimate in aging (`InsEst`). |
| 1 | Received | payment/EOB posted. |
| 2 | Preauth | pre-authorization claimproc; never computed (`ComputeBaseEst` returns early); not used for aging. |
| 3 | Adjustment | benefit adjustment from coverage window (`FormInsAdj`); never on a claim; counts against annual max in history; ProcNum may be 0. |
| 4 | Supplemental | extra payment on a proc already Received; second row for same proc. |
| 5 | CapClaim | claim to a capitation carrier (duplicate of CapComplete row). |
| 6 | Estimate | the default row created per procedure per current coverage (`ComputeEstimates`); not attached to claim. |
| 7 | CapComplete | completed capitation proc; stores copay/writeoff; never on a claim. |
| 8 | CapEstimate | TP capitation procedure; flips to CapComplete when proc completes. |
| 9 | InsHist | insurance-history placeholder procs (last exam, etc.) used for frequency checks. |
Helper sets [ClaimProcs.cs]: `GetEstimatedStatuses` = {NotReceived, Estimate, CapEstimate, InsHist}; `GetInsPaidStatuses` = {Received, Supplemental, CapComplete, CapClaim}.

### 4.3 Claim creation flow ("create a claim") [AccountModules.CreateClaim]
1. In Account module the user selects completed procedures and chooses Insurance -> Primary/Secondary/Other/Medical (or Pre-auth from TP). `AccountModules.GetCreateClaimData` loads plans, subs, patplans, benefits.
2. Validation (throws with accumulated `claimError`): at least 1 proc; claim types P/S/Tertiary: <=4 unique diagnosis codes (12 overall); no proc marked `NoBillIns`; proc not already on a claim for the same InsSub; all procs same clinic (if clinics on) and same place of service (unless public-health hidden); procs in an in-process multi-visit group -> claim gets status `I` and error text.
3. `claim.DateService` = last proc date. For each proc find existing estimate claimproc for (plan, sub) (`Procedures.GetClaimProcEstimate`), else create via `ClaimProcs.CreateEst` (needed for 3rd/4th ins).
4. Insert claim; for `CapComplete` claimprocs clone to a new claimproc (status CapClaim; WriteOff 0, Copay -1) so original remains.
5. Claimprocs get `ClaimNum`, status NotReceived (or Preauth for preauth type, CapClaim for cap), `FeeBilled`=proc fee (or UCR for plans with `ClaimsUseUCR`), `CodeSent` (alt code if `UseAltCode`, trimmed to 5 chars), `LineNumber`, `WriteOff=WriteOffEst`. Claim totals via `Claims.CalculateAndUpdate`.
6. `Claims.CalculateAndUpdate` (re)computes estimates for every proc on the claim with `Procedures.ComputeEstimates` (history list excludes this claim; loop list accumulates earlier procs on same claim so annual max/deductible are consumed in order), then sums claim totals (ClaimFee, InsPayEst, DedApplied, WriteOff; FeeBilled/ClaimFee not updated once claim is S or R; for received claimprocs uses actual InsPayAmt). Secondary claims are recalculated automatically after primary is received (`CalculateAndUpdateSecondariesFromPrimaries`; prefs `ClaimPrimaryReceivedRecalcSecondary`, `ClaimPrimaryRecievedForceSecondaryStatus`).
7. Claim opens in `FormClaimEdit`; status set to `W` (ready to send) to place in `FormClaimsSend` queue. Missing-data validation: `Eclaims.GetMissingData` / `X837_5010.Validate` -> `ClaimSendQueueItem.MissingData` (claim cannot be sent electronically until blank).

### 4.4 Sending a claim
- **Paper**: `FormClaimPrint` renders `ClaimForm`/`ClaimFormItem` (Section 8); status set to Sent via `Claims.SetClaimSent` (sets `ClaimStatus='S'`, `DateSent=now`, `DateSentOrig` if blank) and an `etrans` row EtransType.ClaimPrinted(1).
- **Electronic**: `FormClaimsSend` builds queue (`Claims.GetQueueList`) -> `Eclaims.SendBatch(clearinghouse, queueItems, medType)`: per-clearinghouse batch number (`clearinghouse.LastBatchNumber`, 1..999 cycling); generate by `Clearinghouse.Eformat` (x837D_4010 / x837D_5010_dental / x837_5010_med_inst via `X837_5010.GenerateMessageText`; Renaissance; Dutch CSV; Canadian (one claim per message, no batching); Ramq); write file to `ExportPath`; launch comm bridge (`Clearinghouse.CommBridge`: WebMD, BCBSGA, Renaissance, ClaimConnect (DentalXChange), RECS, Inmediata, AOS, PostnTrack, MercuryDE, ClaimX, DentiCal, EmdeonMedical, NHS, EDS, Ramq, EdsMedical, Lantek, VyneDental, ITRANS(2), Tesia, Claimstream); on success create shared `etransmessagetext` row and one `etrans` per claim (Etype ClaimSent), call `Claims.SetClaimSent`. On failure `x837Controller.Rollback` restores batch number.
- Carrier flag `carrier.NoSendElect` (0 send electronically, 1 never, 2 not non-primary) decides electronic vs paper; `carrier.ElectID` = payer ID; `electid` table = payer list (PayorID, CarrierName, IsMedicaid, ProviderTypes, Attributes bitmap for ClaimConnect/EDS capabilities).
- Pref `InsAutoReceiveNoAssign`/`Claims.ReceiveAsNoPaymentIfNeeded`: auto-receive a claim at $0 when assignment of benefits is off (and Canadian auto-secondary).
- Resend: `FormClaimResend` sets `CorrectionType` (replacement/void), `DateResent`; Canadian reversal (`butReverse`) uses `CanadaTransRefNum`.
- Claim splitting: `Claims.InsertSplitClaim` (move procs to a new claim).

### 4.5 Receiving payment - manual insurance payment entry
Three entry styles (buttons in `FormClaimEdit`):
- **By procedure** (`butPayProc`): for each claimproc user enters InsPayAmt, DedApplied, WriteOff, remarks -> claimproc.Status=Received, `DateCP`=today (or check date once attached), `DateEntry`=now, `ClaimPaymentNum` set when attached to the check. Writes SecurityLog InsPayCreate.
- **By total** (`butPayTotal`, `FormClaimPayTotal`): creates a ClaimProc with `ProcNum=0` carrying total InsPayAmt/WriteOff/Deduct; `ClaimProcs.ApplyAsTotalPayment` can distribute proportionally to procs; later `TransferClaimsAsTotalToProcedures` converts leftovers (pref `ClaimPayByTotalSplitsAuto`).
- **Supplemental** (`butPaySupp`, `MakeSuppPayment`): `ClaimProcs.CreateSuppClaimProcs` clones a Received claimproc into a Supplemental one (+`DateSuppReceived`).
- **Mark received with no payment**: `MarkAllReceived` sets NotReceived claimprocs to Received (DateCP today).
- **Over/Under payment**: `FormClaimOverpay` creates NotReceived claimproc with `IsOverpay=true` (`ClaimProcs.CreateOverpay`); transferred to patient via `TransferInsuranceOverpaymentsForFamily`.
1. User presses check/"Finalize payment": `ClaimPayment` row created (CheckDate=today normally to block backdating; CheckAmt, CheckNum, BankBranch, CarrierName, DateIssued, PayType=InsurancePaymentType def, PayGroup=ClaimPaymentGroups def, ClinicNum, IsPartial, Note, DepositNum). **CheckAmt must equal SUM(attached claimproc InsPayAmt)** (`FormClaimPayEdit`/`FormClaimPayBatch` validate).
2. `ClaimProcs.AttachToPayment/UpdateForClaimPayment` set `ClaimPaymentNum`, `DateCP`=check date, `PaymentRow`.
3. `FinalizePayment` marks `DateInsFinalized`; once finalized further edits locked unless permission (`ClaimPayment` + `InsPayEdit`); then optional provider income-transfer window; claim status -> `R` with `DateReceived`; prompts to create secondary claim if another coverage exists (`_isPaymentEntered`).
4. Batch insurance payment (`FormClaimPayBatch`): add many claims (outstanding by carrier: `Claims.GetOutstandingClaims(carrierName,date)`) to one ClaimPayment; `AttachAllOutstandingToPayment`.
5. EOB images attach to ClaimPayment via `eobattach` (file in A-Z `EOBs` folder, or RawBase64 when no A-Z).
6. Rules: ClaimStatus R requires all claimprocs Received (UI enforces; reverse direction just warns). `InsPayNoWriteoffMoreThanProc`, `InsPayNoInitialPrimaryMoreThanProc`, `ClaimProcAllowCreditsGreaterThanProcFee` guard against credits > fee (`Claims.GetAllCreditsGreaterThanProcFees`, etc.). `ClaimPaymentBatchOnly` forces batch screen only.
7. Insurance-paid procedure may be tied to an insurance payplan (`claimproc.PayPlanNum`, `payplan.PlanNum != 0`): expected insurance payments tracked as payplan debits with Guarantor=0; ins payments then "age" via payplan (aging excludes `pp.PlanNum=0 only` charges).

**Tables for check/EOB.** `claimpayment` [ClaimPaymentNum PK, CheckDate, CheckAmt, CheckNum, BankBranch, Note, ClinicNum, DepositNum, CarrierName, DateIssued, IsPartial, PayType, PayGroup]; `eobattach`; `claimattach` (ClaimNum, DisplayedFileName, ActualFileName, ImageReferenceId from DentalXChange); `claimsnapshot` (ProcNum, ClaimProcNum, ClaimType, Writeoff, InsPayEst, Fee, SnapshotTrigger, DateTEntry - frozen original estimates when claim created so "aged write-offs" can use original WO; prefs `ClaimSnapshotEnabled/TriggerType/RunTime`).

### 4.6 Pre-auth, capitation, COB, write-offs, PPO
- **Pre-auth**: claim type `PreAuth` with claimprocs `Preauth`; estimate never computed; received via `FormClaimPayPreAuth` entering allowed InsPayEst; ERA pre-auth lines use `Hx835_Claim.PreAuthInsEst`; excluded from "paid by other insurance" and history.
- **Capitation** (`InsPlan.PlanType=="c"`): estimates are `CapEstimate`/`CapComplete`; `ComputeBaseEst` sets `WriteOffEst = max(0, fee - copay)` (copay from `CopayFeeSched`), BaseEst=InsEstTotal=0, Percentage=-1; `WriteOff` set = WriteOffEst. Writeoff (not copay) affects balance. Optional CapClaim claim for utilisation reporting (`ClaimType "Cap"`).
- **COB** (`InsPlan.CobRule`): see 5.3.
- **Write-offs**: PPO plans (`PlanType "p"`) auto-estimate `WriteOffEst`; at receipt user (or ERA, pref `EraAutoPostWriteOff`: PriFromERA / Always / PriFromPlan) sets `WriteOff` actual. Only the primary plan normally gets a write-off (pref `InsPPOsecWriteoffs`). `InsPlan.InsPlansZeroWriteOffsOnAnnualMaxOverride`/`...OnFreqOrAging` (YN overrides of prefs) zero WO when max/frequency/age limit met. `InsPayNoWriteoffMoreThanProc` prevents WO > fee.
- **Blue Book** (out-of-network estimates from payment history; Section 5.8).

**Actors.** Insurance coordinator, front desk, dentist (diagnosis/narrative), billing service, clearinghouse, carrier.

**Priority.** MVP: claim create, paper/837D export, manual receive by proc/total, ClaimPayment, statuses. Phase 2: supplemental, over/underpay, batch payments, attachments, pre-auth, secondary auto-recalc, medical/institutional (837P/I). Later: Canadian, Dutch, NHS, RAMQ, capitation reporting.

---

## 5. Insurance estimate engine (riskiest module)

Files: `Data Interface/Procedures.cs` (`ComputeEstimates` 3436-3800, `ComputeForOrdinal`, `HasMetFrequencyLimitation` ~4024, `ComputeEstimatesForAll` 4238), `Data Interface/ClaimProcs.cs` (`ComputeBaseEst` 1881-2450, `GetHistList` 2938, `CreateEst` 1149, `GetPaidOtherIns*`), `Data Interface/Benefits.cs` (`GetPercent` 1594, `GetDeductibleByCode` 205, `GetLimitationByCode` 711, `IsExcluded` 1762), `Data Interface/InsPlans.cs` (`GetAllowed` 1037, `GetCopay`), `Logic/BenefitLogic.cs` (`ComputeRenewDate`), `Data Interface/Fees.cs`, `FeeScheds.cs`, `Logic/ProcedureLogic`, `Db Multi Table/BlueBook*`.

### 5.1 Inputs
Patient: age, `patplan` list (Ordinal 1..n, Relationship, IsPending), each pointing to `inssub` (subscriber, effective/term dates, AssignBen) -> `insplan`. Plan fields used: PlanType (""=percentage, p=PPO, f=flat copay, c=capitation), FeeSched, AllowedFeeSched (an OutNetwork-type sched), CopayFeeSched, CobRule (0 Basic, 1 Standard, 2 CarveOut, 3 SecondaryMedicaid), MonthRenew (0 = calendar year), CodeSubstNone / substitution links, ExclusionFeeRule, ManualFeeSchedNum / BlueBook, ZeroWriteOff overrides, `ClaimsUseUCR`. Benefits (`benefit`): see 5.2. History: `ClaimProcHist` list. Procedure: ProcFee, Quantity (=UnitQty+BaseUnits, min 1; `ProcFeeTotal = ProcFee*Quantity`), CodeNum, ToothNum/Surf/ToothRange, ProcDate, ProvNum, ClinicNum, ProcNumLab (Canada).
Prefs: `InsChecksFrequency`, `InsEstRecalcReceived`, `InsOutOfNetworkBlankLikeZero`, `FixedBenefitBlankLikeZero`, `InsPpoAlwaysUseUcrFee`, `InsPPOsecWriteoffs`, `InsPlanExclusionsMarkDoNotBillIns`, `InsPlanUseUcrFeeForExclusions`, `ClaimProcsAllowedToBackdate`, `MedicalFeeUsedForNewProcs`, etc.

### 5.2 Benefit table (`benefit`) and coverage model
Columns: BenefitNum; PlanNum (plan-wide) **or** PatPlanNum (patient override; then PlanNum=0); CovCatNum (FK covcat; 0 = general/none); BenefitType (0 ActiveCoverage, 1 CoInsurance, 2 Deductible, 3 CoPayment (info), 4 Exclusions, 5 Limitations (max, frequency, age), 6 WaitingPeriod); Percent (0-100 or -1); MonetaryAmt (or -1); TimePeriod (0 None, 1 ServiceYear, 2 CalendarYear, 3 Lifetime, 4 Years, 5 NumberInLast12Months); QuantityQualifier (0 None, 1 NumberOfServices, 2 AgeLimit, 3 Visits, 4 Years, 5 Months); Quantity (byte); CodeNum (specific code) ; CodeGroupNum (code group); CoverageLevel (0 None, 1 Individual, 2 Family); TreatArea (frequency scope: Surf/Tooth/Mouth/Quad/Sextant/Arch/ToothRange).
Category mapping: `covcat` (CovCatNum, Description, DefaultPercent, CovOrder, IsHidden, EbenefitCat X12 category: General, Diagnostic, Periodontics, Restorative, Endodontics, MaxillofacialProsth, Crowns, Accident, Orthodontics, Prosthodontics, OralSurgery, RoutinePreventive, DiagnosticXRay, Adjunctive) + `covspan` (FromCode..ToCode string ranges; compare by `String.Compare`). "General" category's spans define what counts for general annual max (ortho excluded).
**Most-specific-wins** resolution order (for percent, deductible, limitation): no category < covcat whose span contains the code (if several, higher `CovOrder` wins) < code group (overlap: higher group order / higher amount) < specific CodeNum. For percent: patient-level (`PatPlanNum!=0`) benefit beats plan-level at any specificity.

### 5.3 Algorithm: `Procedures.ComputeEstimates(proc, ...)` [code]
Called whenever fee, coverage, TP, or claim changes. Steps:
1. If `EnterpriseHygProcUsePriProvFee` and hygiene code, use appointment provider (for fee).
2. If proc linked to an OrthoCase -> `ClaimProcs.ComputeEstimatesByOrthoCase` (schedule-based) and return.
3. `isHistorical = ProcDate<today && ProcStatus==C`: do **not** auto-create estimates (unless pref `ClaimProcsAllowedToBackdate` or ortho). If any active plan is capitation and no cap claimproc exists, return untouched.
4. Delete `Estimate/CapEstimate` claimprocs whose (InsSubNum, PlanNum) no longer match a current patplan.
5. For each patplan lacking a non-(CapClaim/Preauth/Supplemental) claimproc for that sub: insert a new ClaimProc: Status `Estimate` (or `CapComplete`/`CapEstimate` for cap plans by proc status), DateCP=ProcDate, ProcDate=ProcDate, all overrides/est fields = -1 (AllowedOverride, PercentOverride, CopayOverride, PaidOtherIns, DedEst, DedEstOverride, PaidOtherInsOverride, WriteOffEst, WriteOffEstOverride, InsEstTotalOverride), `NoBillIns = InsPlanPreferences.NoBillIns(procCode, plan)` (procedurecode.NoBillIns overridden per plan via `insplanpreference`).
6. Build `BlueBookEstimateData` and substitution links; then `ComputeForOrdinal` for ordinals **1, 2, 3, 4** in order. Maintains three running totals across ordinals (per procedure): `paidOtherInsEstTotal`, `paidOtherInsBaseEst`, `writeOffEstOtherIns`. For each processed non-preauth claimproc of ordinal 1-3: if Received/Supplemental add `InsPayAmt` (to both paid totals) and `WriteOff`; else add `InsEstTotalOverride` (if not -1) else `InsEstTotal` to total, `BaseEst` to base, and `GetWriteOffEstimate` to WO total. Dropped-plan claimprocs (no patplan) processed on round 4 with patPlanNum 0.
7. Per claimproc: `ClaimProcs.ComputeBaseEst` (5.4) -> then `HasMetFrequencyLimitation` (5.5) zeroes BaseEst/InsEstTotal/DedEst, sets DedEstOverride=-1, DedApplied=0 and appends note "Frequency Limitation" if met (and zeroes WriteOffEst if `DoZeroOutWriteOffOnOtherLimitation`); **waiting periods** (benefit type 6; specific code > code group > general; cutoff = `InsSub.DateEffective + Months|Years`; compares claimproc date (today if past) in [DateEffective, cutoff)) zero the estimate with note "Waiting Period"; sync ProcDate (only if not on a claim) and clinic; capitation status follows proc status; ProvNum follows proc only while still an estimate; finally `InsPayEst = InsEstTotalOverride!=-1 ? override : InsEstTotal`.
8. Claimprocs with `Status=Received` are not recomputed unless pref `InsEstRecalcReceived`, but still feed the paid-other totals.
9. Post-pass: if primary plan is PPO and a secondary exists, cap primary `WriteOffEst` so `SUM(actual or est ins pay)+WriteOffEst <= ProcFee` (`WriteOffEst = max(0, fee - sumPay)`).
10. TP procs: `proc.TaxAmt = ComputeSalesTax(...)`.
11. Persist (`ClaimProcs.Update`), and `InsBlueBookLog` if blue-book was used. When `saveToDb=false` (e.g., FormClaimProc editing) only in-memory.

### 5.4 Algorithm: `ClaimProcs.ComputeBaseEst` (exact order) [code]
Early exits: Received && !InsEstRecalcReceived; Canadian lab procs delegate to parent; Status in {CapClaim, CapComplete, Preauth, Supplemental} -> return (never computed; Canadian preauth labs handled). Plan type "c" flips Estimate->CapEstimate; non-cap flips CapEstimate->Estimate. `NoBillIns` -> `ZeroOutClaimProc` and return. Then (all in doubles, per proc quantity already in `procFee = ProcFeeTotal`):
1. **Fee**: `BaseEst = InsEstTotal = procFee; allowed = procFee`.
2. **Allowed** (what percentage applies to):
   - If `AllowedOverride != -1`: `allowed = min(AllowedOverride, procFee)`; base/total = allowed.
   - Else if plan is capitation: allowed=procFee.
   - Else: `carrierAllowed` = BlueBook estimate if enabled/valid, else `InsPlans.GetAllowed(...)`:
     * PPO ("p") or flat copay ("f"): fee of **substituted code** (posterior-composite etc., `SubstitutionLinks`/`procedurecode.SubstitutionCode`+condition Always/Molar/SecondMolar/Never/Posterior) from `plan.FeeSched`; if substitute fee is blank or greater than original code fee use original code fee.
     * Otherwise if `AllowedFeeSched` set and not hidden: fee of substituted code from that out-of-network sched.
     * Otherwise `-1` (no allowed) unless substitution on ordinary sched (then substituted code fee from plan/provider fee sched).
     If `-1`: `allowed=procFee` (but if `InsOutOfNetworkBlankLikeZero` && AllowedFeeSched!=0 -> 0). Else `carrierAllowed*Quantity`, capped at procFee.
3. **Copay**: if PPO with `CopayFeeSched` of type FixedBenefit: `CopayAmt = ppoFee (or procFee if none) - fixedBenefitFee` (with `InsPpoAlwaysUseUcrFee` uses lesser of base) and percent forced 100; `-1` if no fixed-benefit fee and !`FixedBenefitBlankLikeZero`. Else `InsPlans.GetCopay` from `CopayFeeSched` (-1 blank). Multiply by Quantity; clamp `CopayAmt` and `CopayOverride` to `allowed`.
4. **Capitation branch** (Status CapEstimate): `WriteOffEst = BaseEst - (CopayOverride or CopayAmt)` (>=0; 0 if excluded/0% and plan uses UCR-for-exclusions); `WriteOff = WriteOffEst`; DedApplied/DedEst=0; Percentage/PercentOverride = -1; BaseEst=InsEstTotal=0; return.
5. Subtract copay: `BaseEst -= CopayOverride (if !=-1) else CopayAmt (if !=-1)`; same for InsEstTotal.
6. **Deductible**: date = `procedure.ProcDate` if `useProcDateOnProc`, else today for Estimate status, else claimproc.ProcDate. `DedEst = Benefits.GetDeductibleByCode(...)` (only when hist lists supplied) = best matching individual deductible (specific code > code group > category(by CovOrder) > general), reduced by `DedApplied` already used in the benefit year by the patient (history) and by prior procs in the loop list; family deductible limits the sum of individual (see 5.6); 0 if excluded or if `GetPercent==0` (uncovered). `DedEst` clamped to current InsEstTotal; `DedEstOverride` clamped likewise. `InsEstTotal -= (DedEstOverride != -1 ? override : DedEst != -1 ? DedEst : 0)`. (BaseEst is *not* reduced by deductible.)
7. **Percentage**: `Percentage = 100` for PPO+fixed-benefit copay sched; else `Benefits.GetPercent(...)` (100 for plan types f and c; most-specific coinsurance benefit; patient-level override; **0 if no coinsurance benefit found**). `x = PercentOverride!=-1 ? PercentOverride : Percentage`; `BaseEst *= x/100`; `InsEstTotal *= x/100`.
8. **Paid-other-insurance (COB)** only if patplan ordinal >1 and ProcNum != 0 (primary and "as total" rows get PaidOtherIns=0): `PaidOtherIns = paidOtherInsTot` (accumulated from earlier ordinals); `used = PaidOtherInsOverride != -1 ? override : paidOtherIns`. For **InsEstTotal** then separately for **BaseEst**:
   - CobRule **Basic** (or SecondaryMedicaid and ordinal 2): `maxPossible = allowed - paidOther`.
   - **Standard** (or SecondaryMedicaid ordinal>2): `patPortion = procFee - paidOther - writeOffOtherIns; maxPossible = min(thisPlanBaseEst, patPortion)` (secondary pays what it would as primary, up to remaining patient portion).
   - **CarveOut**: `maxPossible = (InsEstTotal or BaseEst) - paidOther`.
   - `maxPossible = max(0,...)`; value = min(value, maxPossible).
9. Canadian lab fee claimprocs created/updated (`CanadianLabBaseEstHelper`: lab fee * parent percentage minus primary est, limitation applied).
10. **Exclusion**: `Benefits.IsExcluded(code)` -> `BaseEst=InsEstTotal=0`, note "Exclusion", optionally `NoBillIns=true` (`InsPlanExclusionsMarkDoNotBillIns`). (Exclusions ignore dates.)
11. **Annual max/other limitations** (BaseEst is final now; only InsEstTotal changes): `Benefits.GetLimitationByCode` (5.6). Sets `LimitationTypeMet` {None, PeriodMax, FamilyPeriodMax, Aging, Frequency}; notes: "Over annual max", "Over lifetime max", "Over family max", "Over family annual max", "Over family lifetime max". If period max met and InsEstTotal<=0 and plan zero-WO setting (pref/override) -> `doZeroWriteoff`; if limitation = Aging and setting -> doZeroWriteoff.
12. **Write-off estimate** (`WriteOffEst`):
    - If plan uses UCR for exclusions and code excluded/0%: PPO -> 0, else -1.
    - SecondaryMedicaid ordinal 2: `WriteOffEst = max(0, procFee - paidOtherInsTot - writeOffOtherIns - InsEstTotal)`.
    - PPO with a substituted code and plan lacks `HasPpoSubstWriteoffs`: -1 (blank).
    - PPO otherwise: `allowedNoSubst` = fee sched amount for the *original* code (x qty, capped at fee); `normalWO = max(0, procFee - allowedNoSubst)`; `remainingWO = max(0, procFee - paidOtherInsTot - writeOffOtherIns)`; if (other ins paid >0 and `!InsPPOsecWriteoffs`) or other ins already wrote off -> 0; else if either is 0 -> 0; else if remaining<=normal -> remaining; else if IsOverpay -> 0; else normal. Finally if `paidOther + woOther + InsEstTotal + WriteOffEst > procFee` -> `WriteOffEst = max(0, procFee - paidOther - woOther - InsEstTotal)`.
    - Percentage and flat plans: -1 (unknown/blank).
13. Round BaseEst and InsEstTotal to 2 decimals; `InsPayEst = InsEstTotalOverride != -1 ? override : InsEstTotal`; if doZeroWriteoff and status in estimated statuses: `WriteOffEst=0`.
**Formulas to preserve:** `BaseEst = (allowed - copay) * pct`; `InsEstTotal = ((allowed - copay) - deductible) * pct`, then reduced by COB then max. **Patient portion** of a proc (`ClaimProcs.GetPatPortion`) = `ProcFeeTotal - SUM(InsPayEst + WriteOffEst for estimated statuses) - SUM(InsPayAmt + WriteOff for paid statuses) + SUM(adjustments attached to proc)` (Preauth ignored), rounded to cents.

### 5.5 Frequency limitations (`Procedures.HasMetFrequencyLimitation`)
Active only if pref `InsChecksFrequency`; ignores NoBillIns history rows and the claimproc's own row. Candidate benefits: `Limitations` benefits whose CodeNum/CodeGroupNum cover the code (benefit must have code or code group). History = `ClaimProcHist` statuses {Received, InsHist, NotReceived, Estimate, Supplemental} plus loop list, matched on same treatment-area scope (`IsSameProcedureArea` using benefit.TreatArea: Mouth, Arch (upper/lower by tooth number 1-16 / 17-32), Quad, Sextant, ToothRange, Tooth, Surf; defaults by `procedurecode.TreatArea`). Windows: Months/Years qualifiers -> lookback `CalculateForEndOfMonthOffset(ProcDate, Quantity or Quantity*12)` with no upper bound; NumberOfServices with TimePeriod NumberInLast12Months -> 12-month lookback (exclusive); CalendarYear/ServiceYear -> from `ComputeRenewDate(procDate, plan.MonthRenew)` (MonthRenew taken from the plan of the benefit, or patplan->plan for overrides). Counts each procedure once; only counts history with non-zero amount (or InsHist). Met when count >= Quantity (for Months/Years: any prior service in window).
Frequency categories (`Benefits.Is*Frequency`): bitewing, pano/FMX, exam, prophy, fluoride, sealant, SRP, full debridement, perio maint, crowns, dentures, implants, cancer screening, using code lists in `PrefName.InsBen*Codes` / `InsHist*Codes`.

### 5.6 Annual max / deductible details
- **Benefit year**: `dateStart = BenefitLogic.ComputeRenewDate(procDate, MonthRenew)`: MonthRenew=0 -> Jan 1 of procDate's year; if renew month == procDate month -> day 1 of that month this year; if renew month < procDate month -> that month this year; else previous year. `dateEnd = dateStart + 1 year - 1 day`. Lifetime benefits: from 1880-01-01.
- **GetHistList** (`ClaimProcs.GetHistList`): queries claimprocs of each current `InsSubNum` with `ProcDate >= dateStart` (start extended backward to cover frequency lookbacks; no upper limit) and Status in {NotReceived, Adjustment, Received, InsHist, Supplemental}; excludes the claim being edited; family-wide if any benefit has CoverageLevel=Family (else filtered by PatNum). `Amount = NotReceived ? InsPayEst : InsPayAmt`; `Deduct = DedApplied`; carries StrProcCode, Surf, Tooth, PlanNum, NoBillIns. Rows older than renew date are kept only if their code is covered by a limitation benefit.
- **Individual annual max**: best matching `Limitations` benefit (not family): general (only if code is in the General covspan - ortho excluded), category, then code. `maxInd = MonetaryAmt - SUM(hist.Amount in [dateStart,dateEnd] for same plan & patient matching the benefit's scope: specific code / code group / category spans / no-category umbrella limited to General span; "total payment" hist rows with blank code count toward General)`; also subtract loop list (earlier procs in this TP/claim). Rows covered by a *tighter* limitation benefit are skipped (`TighterLimitExists`). If `maxInd<=0` -> InsEstTotal=0 ("Over annual max"/"Over lifetime max"). Else `InsEstTotal = min(InsEstTotal, maxInd)`.
- **Family max**: same, across all family members (hist not filtered by patient); if `maxFam<=0` return 0 ("Over family max"); if no individual max or `maxFam<maxInd` -> `min(retVal, maxFam)`.
- With `InsEstTotalOverride` set the note text is computed from the override but returned value logic is unchanged.
- Age limits (benefit QuantityQualifier AgeLimit): only apply a limitation (e.g. fluoride) if patient age matches.
- **Deductible** (`GetDeductibleByCode`): picks best individual deductible and best family deductible; individual starts at benefit amount; reduced by `ClaimProcHist.Deduct` for the same patient in period (`GetDeductibleRemainingHelper`) and by the loop list; family deductible only caps the sum of individual deductibles across family; special workaround merging diagnostic+preventive deductible when equal; general vs category deductibles share the general cap (`benefitIndGeneral`). Returns 0 if excluded, no individual deductible, amount -1 or 0. (Internals of remaining-calc not fully traced [not verified].)

### 5.7 Fee/UCR selection feeding the estimate
- **Procedure fee at TP/entry**: `Procedures.GetProcFee`: completed procs before today keep stored fee; else fee schedule = first >0 of {primary plan's `FeeSched`, `patient.FeeSched`, procedure provider's `FeeSched` (or patient PriProv)} (`FeeScheds.GetFeeSched`); medical path uses `GetMedFeeSched` when `MedicalFeeUsedForNewProcs` and proc has MedicalCode. Amount via `Fees.GetAmount0(codeNum, feeSched, clinicNum, provNum)` (0 if none). If primary is PPO: fee = max(plan fee, provider UCR fee) -> always UCR when `InsPpoAlwaysUseUcrFee`; if plan uses UCR for exclusions and code excluded/0% -> UCR. Discount plans substitute `discountplan.FeeSchedNum`.
- **Fee lookup precedence** (`Fees.GetFeeFromDb/GetFeeFromList`): exact (code, sched, clinic, prov); then provider override (clinic 0); then clinic override (prov 0); then default (clinic 0, prov 0). If the schedule `IsGlobal` clinic/prov ignored (HQ fees only). `FeeSchedGroup` (ClinicNums CSV) synchronises clinic fees across clinics in a region.
- **FeeSched types** (`FeeScheduleType`): 0 Normal, 1 CoPay, 2 OutNetwork (formerly "Allowed"), 3 FixedBenefit, 4 ManualBlueBook.

### 5.8 Blue Book (out-of-network estimates) [code, partial]
Tables `insbluebook` (ProcCodeNum, CarrierNum, PlanNum, GroupNum, InsPayAmt, AllowedOverride, ProcNum, ProcDate, ClaimType P/S, ClaimNum) populated when out-of-network claims are received; `insbluebookrule` (ItemOrder, RuleType: InsurancePlan, GroupNumber, InsuranceCarrier, InsuranceCarrierGroup, ManualBlueBookSchedule, UcrFee; LimitValue + LimitType years/months/weeks/days); `insbluebooklog` (ClaimProcNum, AllowedFee, Description, DateTEntry). `BlueBookEstimateData.IsValidForEstimate/GetAllowed` supplies `carrierAllowed` per the first rule that yields data; prefs `InsBlueBookAllowedFeeMethod`, `InsBlueBookUcrFeePercent`, `InsBlueBookAnonShareEnable` (share across offices), `InsBlueBookUsePlanNumOverride`. Details of rule evaluation not traced [not verified].

### 5.9 Estimate display / editing
- `FormClaimProc` lets users set overrides (AllowedOverride, CopayOverride, PercentOverride, DedEstOverride, PaidOtherInsOverride, InsEstTotalOverride, WriteOffEstOverride) - overrides are never overwritten by recomputation; recomputed values are flagged by `-1` blanks. `ClaimProcs.GetEstimateDisplay/GetPercentageDisplay/GetCopayDisplay/GetWriteOffEstimateDisplay/GetDeductibleDisplay/GetEstimateNotes` format for UI.
- `Procedures.ComputeEstimatesForAll` / `GlobalUpdateWriteoffs` recompute after changes (plan, benefit, fee schedule changes) - background tools in FormInsPlan/Fee tools.
- Account "InsEst" = sum of NotReceived InsPayEst+WriteOff, not TP estimates.

**Rebuild guidance.** Implement estimate engine as a pure function: `(procedure, patient age, ordered coverages with plan+benefits, history rows, loop rows, fee lookups, prefs) -> claimproc fields`. Port unit tests from `UnitTests/` (see `OpenDentBusiness.Tests`, `UnitTestsCore`) for fidelity; 'manual' COB examples live in the Open Dental manual ("Unit Test #1 and COB" referenced in comments).

**Priority.** MVP: percentage plans, deductible, annual max, copay, PPO allowed/writeoff, primary+secondary Basic/Standard COB, exclusions, overrides. Phase 2: family max/deductible, frequency limits, waiting periods, substitution, fixed-benefit copay, capitation. Later: Blue Book, Canadian labs, ortho-case estimates, SecondaryMedicaid.

---

## 6. Insurance plans, subscribers, carriers, verification (inputs to the engine)

**Tables.** `carrier` (CarrierNum, CarrierName, address/phone, ElectID payer id, NoSendElect, IsCDA/CDAnetVersion/CanadianNetworkNum, EraAutomationOverride, IsHidden...), `insplan` (fields in 5.1 plus GroupName/GroupNum, PlanNote, EmployerNum, CarrierNum, FilingCode/FilingCodeSubtype (837 SBR09 filing indicator, blank -> 'CI'), IsMedical, UseAltCode, ShowBaseUnits, ClaimFormNum, TrojanID, DivisionNo, BillingType, OrthoType (InitialClaimOnly, InitialPlusVisit, InitialPlusPeriodic) + OrthoAutoProcFreq/OrthoAutoClaimDaysWait/OrthoAutoFeeBilled, PerVisitPatAmount/PerVisitInsAmount, CanadianPlanFlag etc., HideFromVerifyList, SopCode), `inssub` (PlanNum, Subscriber, DateEffective, DateTerm, ReleaseInfo, AssignBen, SubscriberID, BenefitNotes, SubscNote), `patplan` (PatNum, Ordinal 1..n, IsPending, Relationship (Relat: Self, Spouse, Child, Employee, HandicapDep, SignifOther, InjuredPlaintiff, LifePartner, Dependent), PatID override, InsSubNum, OrthoAutoNextClaimDate), `benefit`, `covcat`, `covspan`, `substitutionlink`, `insplanpreference` (per-plan NoBillIns override per proc code), `inseditlog`, `ins filing code`s, `payortype`.
**Plans are shared**: many subscribers -> one plan (identity = Employer+Carrier+GroupName+GroupNum+DivisionNo+IsMedical, `InsPlan.CompareTo`); merge tools `FormInsPlansMerge`, `FormCarrierCombine`. Benefits stored once at plan level; per-patient overrides by PatPlanNum.
**Features.** Plan/Subscriber/Patplan editor (`FormInsPlan`, `FormInsBenefits` grid matrix), benefit-year renewal (MonthRenew), insurance remaining (`FormInsRemain`), insurance history placeholders (`FormInsHistSetup`, claimproc InsHist), insurance categories and spans setup (`FormInsCatsSetup`), substitution codes (`FormInsPlanSubstitution`), blue-book rules, per-plan overrides (`FormInsPlansOverrides`), CarveOut/COB rules, ortho auto-claims (`Claims.CreateClaimForOrthoProc`, `OrthoAutoNextClaimDate`).
**Eligibility (270/271).** `Eclaims/x270Controller.RequestBenefits` builds `X270` (`X12/X270.cs`), sends to clearinghouse (ClaimConnect/EDS etc.), stores request/response as `etrans` (BenefitInquiry270 / BenefitResponse271) with `etransmessagetext`; `X271`/`EB271`/`DTP271` parse into `benefit` rows (`FormEtrans270Edit` imports to plan benefits & `inssub.BenefitNotes`). 834 import (`X834`, `EtransL.ImportInsurancePlansUsingPatientLimited`) creates plans/subs/patplans.
**Insurance verification (`insverify`, `insverifyhist`)**: one row per plan (benefits verification; VerifyType InsuranceBenefits FK=plan num) and per patplan (PatientEnrollment); DateLastVerified, UserNum, DefNum (status def DefCat.InsuranceVerificationStatus), DateLastAssigned, Note, HoursAvailableForVerification; worklist `FormInsVerificationList`; setup windows `InsVerifyAppointmentScheduledDays`, `InsVerifyBenefitEligibilityDays`, `InsVerifyPatientEnrollmentDays`, past-due days, medicaid variants; batch verify service (`InsBatchVerify*` prefs: check annual max/deductible, create adjustments, change InsHist, change effective dates) [service code not read].
**Priority.** MVP: carrier/plan/sub/patplan/benefit CRUD. Phase 2: shared plans merge, 270/271, verification worklist. Later: 834, batch verify.

---

## 7. Electronic data interchange: Etrans, Clearinghouse, ElectID, X12, ERA (835)

**Tables.**
- `clearinghouse` [TableTypes/Clearinghouse.cs]: ClearinghouseNum; Description; ExportPath; ResponsePath; Payors (CSV payer IDs routed here; IsDefault by type); **Eformat** (None, x837D_4010, Renaissance, Canadian, Dutch, x837D_5010_dental, x837_5010_med_inst, Ramq); **CommBridge** (EclaimsCommBridge list above); ClientProgram; LoginID/Password; ISA02/04/05/07/08/15/16, GS03, SenderTIN, SenderName, SenderTelephone (ISA/GS envelope fields), SeparatorData/SeparatorSegment/ISA16 (hex; Denti-Cal uses 1D/1C/22), LastBatchNumber (not cached), ClinicNum (clinic override rows; HqClearinghouseNum), IsEraDownloadAllowed (EraBehaviors: 0 DoNotDownload, 1 DownloadDoNotReceive, 2 DownloadAndReceive), IsClaimExportAllowed, IsAttachmentSendAllowed (DentalXChange attachments), LocationID.
- `etrans` [Etrans.cs]: EtransNum, DateTimeTrans, ClearingHouseNum, **Etype** (enum 0..35: ClaimSent 837, ClaimPrinted, Canada types 01..24 ("Claim_CA", "ClaimAck_CA", "ClaimEob_CA", "Eligibility_CA", "ClaimReversal_CA", "Predeterm_CA", "RequestOutstand_CA", "RequestSumRecon_CA", ... ), Renaissance, Acknowledge_997, StatusNotify_277, TextReport, BenefitInquiry270, BenefitResponse271, AckError, ERA_835, Acknowledge_999, AckStatus (simple generic ack), Ramq, ItransNcpl, HTML response, DXC attachments), ClaimNum, PatNum, CarrierNum(2), PlanNum, InsSubNum, BatchNumber (1-999), TransSetNum, OfficeSequenceNumber/CarrierTransCounter(2) (Canada), AckCode (A accepted, R rejected, Recd for 835), Note, EtransMessageTextNum FK etransmessagetext(MessageText longtext), AckEtransNum (link request->ack), TranSetId835 (ST02), CarrierNameRaw/PatientNameRaw, UserNum.
- `etrans835` (EtransNum, PayerName, TransRefNum (trace number), InsPaid, ControlId, PaymentMethodCode (ACH/CHK/FWT/NON...), PatientName, Status X835Status, AutoProcessed (X835AutoProcessed 0..4), IsApproved); `etrans835attach` (EtransNum, ClaimNum (0 = no match), ClpSegmentIndex, DateTimeEntry, DateTimeTrans) links each CLP segment to a claim.
- `electid` (payer list), `carrier.ElectID`.

**X12 code (`OpenDentBusiness/X12/`).** `X12object/X12Parse/X12Generator/X12Validate` base; `X837_5010` (dental, professional & institutional by `EnumClaimMedType`; builds ISA/GS/ST, 1000A submitter, 1000B receiver, 2000A billing provider (PRV taxonomy, NM1 85, REF EI), 2000B subscriber (SBR, filing code, NM1 IL, N3/N4, DMG), 2010BB payer, 2000C patient (PAT) when not subscriber, 2300 claim (CLM, DTP, CL1 inst, PWK attachments, AMT, REF G3/G1/F8, NTE, HI diagnosis codes max 12), 2310 providers, 2320 other-subscriber/COB (SBR, AMT payer-paid, OI), 2400 service lines (SV3 dental, DTP, TOO tooth, QTY, REF); `Validate` returns missing-data strings), `X837_4010` (legacy), `X270/X271`, `X277` (claim status; also used to match claims), `X834`, `X835` (parse ERA: BPR, TRN, payer N1, CLP claim, SVC lines, CAS adjustments (CARC), PLB provider adjustments, MIA/MOA remarks), `X997/X999` (acks; set `etrans.AckCode`).

**Eclaims folder.** One class per clearinghouse bridge (ClaimConnect = DentalXChange web service incl. attachments & claim status; EDS; DentiCal; MercuryDE; WebMD; BCBSGA; Renaissance; AOS; RECS; Inmediata; ClaimX; EmdeonMedical; Lantek; VyneDental; NHS; Dutch; Tesia; Ramq; ITRANS/CDAnet `Canadian.cs`, `CanadianOutput.cs`, `CCDField*` (CDAnet message formatting/parsing with field-level validation, versions 2 and 4)).

### Flow B: create and send a claim electronically
1. Create claim (4.3), ensure status `W`; `FormClaimsSend` lists queue (`Claims.GetQueueList` joins claim, patient, carrier, clearinghouse by carrier ElectID/Payors and claim type) with per-claim missing data (`X837_5010.Validate`: provider NPI/TIN/taxonomy, subscriber ID, relationship, dates, procedure codes (D codes trimmed), tooth/surface, ortho fields, attachments flags, PO box rules for billing address...).
2. User selects and presses Send -> `Eclaims.SendBatch` -> `x837Controller.GenerateBatch` -> file saved at `ExportPath` / sent by comm bridge (HTTPS API or launched client). `batchNum` increments.
3. On success: `etrans` per claim (`Etranss.SetClaimSentOrPrinted`), shared `etransmessagetext`; claim -> `S`, DateSent.
4. Clearinghouse returns 997/999/277/report files into `ResponsePath` (imported by `FormClaimReports`/service `ClaimReportReceive*`, prefs `ClaimReportReceiveInterval/Time/LastDateTime/ComputerName`): create `etrans` ack rows, set parent `AckCode`/`AckEtransNum`, optionally update claim status (277 matching via `Claims.GetClaimFromX12`).
5. Claim tracking (statuses/error codes) via `claimtracking`, `FormClaimCustomTrackingUpdate`.

### Flow C: receive an 835 ERA and apply it
1. ERA files downloaded by clearinghouse bridge (ClaimConnect, EDS, etc; `EraBehaviors`) or loaded manually (`FormEtrans835s`; `EtransL.AddMissingEtrans835s`). Each 835 -> `etrans` (ERA_835) + `etransmessagetext` + `etrans835` row; upsert computes `Status`.
2. **Claim matching** (`X835.GetClaimMatches` -> `Claims.GetClaimFromX12`): per-ERA, group CLP by claim identifier (split claims summed for fee), match claims where `claim.ClaimIdentifier` starts with the CLP identifier (ClaimIdentifier default `PatNum/ClaimNum`), else patient name + subscriber ID + service date range (dates widened across ERA; 1900-01-01 ignored) + claim fee; honours `EraStrictClaimMatching` and name-mismatch counts; unmatched stay detached/ClaimNum=0 (`Etrans835Attach`).
3. **Per-claim apply** (`FormEtrans835Edit` -> `FormEtrans835ClaimPay`, `EtransL.ImportEraClaimData`): maps ERA SVC lines to claimprocs (`Hx835_Proc.TryGetMatchedClaimProc`; pay-as-total rows if `EraAllowTotalPayments`); fills InsPayAmt, DedApplied (ERA patient deductible adds back: InsPayAmt += ded then subtract), WriteOff (computed = fee - paid - ded unless pref `EraAutoPostWriteOff`; `EraIncludeWOPercCoPay`), Remarks (RARC), `ClaimAdjReasonCodes` (CARC list); if claim already Received -> supplemental claimprocs inserted (`GetIsSupplemental`); CARC codes in `EraNoAutoProcessCarcCodes` block auto-processing; status Received, DateCP/DateEntry set.
4. **Finalize batch** (`EtransL.FinalizeBatchPayment`): validate all claims received (warn on unmatched/unreceived/preauth lines which must be detached), create `ClaimPayment` (CheckAmt = ERA total, CheckNum = TRN02, PayType from `EraAchPaymentType/EraChkPaymentType/EraFwtPaymentType/EraDefaultPaymentType` per payment method code (`X835.GetInsurancePaymentTypeDefNum`), CarrierName from payer), attach claimprocs, then `FormClaimPayBatch`. Status transitions: `X835Status` Unprocessed(2) -> Partial(3) -> NotFinalized(4) -> FinalizedSomeDetached(5)/FinalizedAllDetached(6)/Finalized(7).
5. **Automation** (`EraAutomationMode`, pref `EraAutomationBehavior`, carrier override `Carrier.EraAutomationOverride`): ReviewAll (1), SemiAutomatic (2, one-click `butAutoProcess`), FullyAutomatic (3, processed on import by service; `etrans835.AutoProcessed` records result; report `FormRpEraAutoProcessed`, `IsApproved` flag).
6. ERA print/EOB view (`butViewEra`, sheet fill in `SheetFiller`), batch tools, `EraPrintOneClaimPerPage`.
7. After posting run aging for claims (`RunAgingForClaims`), recalc secondary.

### Flow: eligibility
`x270Controller.RequestBenefits` -> etrans 270 -> response 271 -> parse into `EB271` list shown/imported (benefit rows with `EbenefitCategory` mapping; coinsurance percent inverted for X12 "patient pays" semantics).

**Canadian (CDAnet) summary.** Enabled by culture `*-CA`. Carriers flagged `IsCDA` with 6-digit ElectID and network; messages Type 01 claim, 02 reversal, 03 predetermination... (EtransType *_CA values), sequential counters (`OfficeSequenceNumber` 1..999999, `CarrierTransCounter` per carrier 1..99999), real-time ack/EOB/eligibility responses imported (`Canadian.EOBImportHelper` writes ClaimProc payments), lab-fee claimprocs (`ProcNumLab`, `CanadianLabBaseEstHelper`), special claim fields (G01 trans ref, prosthesis, initial payment). Treat as separate "locale module" - Later.

**Priority.** MVP: 837D export to a file/one clearinghouse, ClaimConnect/DentalXChange style API. Phase 2: 835 import & manual posting, 270/271, 997/999 ack handling, attachments (`claimattach` DXC), multiple clearinghouses. Later: ERA automation, 277, 834, Canadian/Dutch/NHS/RAMQ, medical 837P/I.

---

## 8. Claim forms (paper CMS/ADA print)

**Tables.** `claimform` (ClaimFormNum, Description, IsHidden, FontName, FontSize, UniqueID(deprecated), PrintImages, OffsetX/OffsetY (1/100 inch), Width/Height; internal forms live as XML resources since 17.2 in OpenDentBusiness.Properties.Resources, `IsInternal`), `claimformitem` (ClaimFormItemNum, ClaimFormNum, ImageFileName (background e.g. ADA2006), **FieldName** (one of hard-coded claim field names), FormatString (dates), XPos/YPos in pixels (100/inch), Width/Height clip).
**Features.** `FormClaimForms`/`FormClaimFormEdit` visual designer (drag fields over scanned form image), offsets for printer calibration, `FormClaimPrint` fills fields from claim, claimprocs (up to ~10 procedure lines), insplan, subscriber, providers; plan's `ClaimFormNum` selects form (claim.ClaimForm override), default ADA 2012/2019, CMS-1500, UB04 inst; Canadian/Dutch variants. Print uses PrintDocument; `ClaimsUseUCR`/`ShowBaseUnits`/`UseAltCode` affect procedure columns.
**Priority.** MVP: one ADA dental + CMS-1500 renderer (PDF) from a field map. Phase 2: designer + custom forms.

---

## 9. Fee schedules, fees, fee groups

**Tables.** `feesched` (FeeSchedNum, Description, FeeSchedType 0..4, ItemOrder (per type), IsHidden, IsGlobal), `fee` (FeeNum, FeeSched, CodeNum, Amount (-1/absent = no fee: row deleted), ClinicNum, ProvNum; unique per (sched, code, clinic, prov)), `feeschedgroup` (FeeSchedGroupNum, Description, FeeSchedNum, ClinicNums CSV), `procedurecode` (CodeNum, ProcCode, descriptions, `NoBillIns`, `IsTaxed`, `TreatArea`, `SubstitutionCode`/`SubstOnlyIf`, `ProvNumDefault`, `IsHygiene`, `BaseUnits`...), `patient.FeeSched`, `provider.FeeSched`, `insplan.FeeSched/CopayFeeSched/AllowedFeeSched/ManualFeeSchedNum`, `discountplan.FeeSchedNum`.
**Features.** Fee schedule CRUD/hide, per-clinic and per-provider overrides (localisation allowed when not global), copy/increase by % with rounding (`Fees.IncreaseNew`), import/export, `FormFeeSchedTools` (clear, copy, import canned), fees-for-insurance view (`FormFeesForIns`), group synchronisation (`doCheckFeeSchedGroups` on insert/update/delete), Ontario/Alberta auth for Canadian sched pickers, cache (`PrefName.FeesUseCache`), remote fee schedule pick (HQ). Fee lookup precedence in 5.7.
**Priority.** MVP: normal schedules + provider/clinic override. Phase 2: copay/out-of-network/fixed-benefit/blue-book types, groups, bulk tools.

---

## 10. Payment plans, installment plans, repeat charges, recurring charges, discount plans

### 10.1 PayPlan / PayPlanCharge / PayPlanLink / PayPlanTemplate [code]
`payplan`: PayPlanNum, PatNum (account that receives credit), Guarantor (person who pays; can be another family), PayPlanDate, APR, Note, PlanNum/InsSubNum (**insurance payplans** tracking expected ins payments; Guarantor=0), CompletedAmt (v1 aging credit), PaySchedule (legacy: Monthly, ...), NumberOfPayments, PayAmt, DownPayment, IsClosed, Signature/SigIsTopaz, PlanCategory (def), **IsDynamic**, ChargeFrequency (PayPlanFrequency: Weekly, EveryOtherWeek, OrdinalWeekday(specific weekday of month), Monthly, Quarterly), DatePayPlanStart, IsLocked, DateInterestStart, DynamicPayPlanTPOption (None, AwaitComplete (charges 0 until planned proc complete), TreatAsComplete), SecurityHash over (Guarantor, PayAmt, IsClosed, IsLocked).
`payplancharge`: PayPlanChargeNum, PayPlanNum, Guarantor (account charge hits), PatNum (account principal removed from), ChargeDate (future-dated charges do not affect balance), Principal, Interest, ProvNum, ClinicNum, ChargeType (**0 Debit** = amount due; **1 Credit** = production, v2 only), ProcNum (credit link), StatementNum, FKey+LinkType (dynamic plans: Procedure/Adjustment/OrthoCase), IsOffset, flags for credit/debit adjustments, Note.
`payplanlink` (PayPlanNum, LinkType None/Adjustment/Procedure/OrthoCase, FKey, AmountOverride, SecDateTEntry) - dynamic plan production links. `payplantemplate` (name, clinic, APR, InterestDelay, PayAmt, NumberOfPayments, ChargeFrequency, DownPayment, TP option, Note, IsHidden). `paysplit.PayPlanNum/PayPlanChargeNum/PayPlanDebitType` connect payments.
**PayPlanVersions pref (`PayPlansVersion`)**: 1 DoNotAge (legacy: age `CompletedAmt` as a credit, charges not on account), **2 AgeCreditsAndDebits (default; credits reduce patient's balance when proc production credited; debits are charges to guarantor on ChargeDate)**, 3 AgeCreditsOnly, 4 NoCharges. See aging SQL in 11.
**Amortisation** [`PayPlanEdit.CreateScheduleCharges`]: period rate = APR/100 / (52 weekly | 26 biweekly | 12 monthly or ordinal-weekday | 4 quarterly) ; payment = if PayCount given `ceil(P*r/(1-(1+r)^-n), 2dp)` (APR 0: P/n) else user payment amount; loop: for each period date (`CalcNextPeriodDate`) interest = `round(remainingPrincipal * rate, 2dp)` only if date >= DateInterestStart; principal = payment - interest; last charge (or when remaining+interest <= payment) takes remaining principal; downpayment is first debit with 0 interest; max 2000 charges; terms invalid if principal would increase. Recalculation (`RecalculateScheduleCharges`) handles over/under payments; dynamic plan engine issues charges automatically on due dates (`IssueChargesDueForDynamicPaymentPlans`, run from service), applies prepayments (hidden unearned) and closeout charges.
**Flow D: set up a payment plan and charge it.**
1. Account -> PayPlan (or Dynamic PayPlan): choose guarantor, patient, terms (or template). Static (legacy `FormPayPlan`): add credits (procs/adjustments with `ProcNum`) = production, set APR, payment amount/count, date of first charge, down payment; "Create Schedule" generates Debit charges. Dynamic (`FormPayPlanDynamic`): add production via `payplanlink`s, choose frequency/number of payments/APR/DateInterestStart/TP option; Lock plan (`IsLocked`; pref `PayPlanRequireLockForAPR`) to freeze terms.
2. Signature capture optional; print/email agreement; set `PlanCategory`.
3. Charges post on ChargeDate (<= today + `PayPlansBillInAdvanceDays` for "due" amounts); each charge increases guarantor balance (v2) and `PayPlanDue`.
4. Payments: Payment -> split with `PayPlanNum` (+ `PayPlanChargeNum`, debit type Principal/Interest; interest paid first); `PayPlanDue = SUM(past/billed-in-advance debits Principal+Interest) - SUM(splits attached to plan)`.
5. Recurring card: `creditcard.PayPlanNum` + `ChargeAmt` charges due amount automatically (Section 14).
6. Close/closeout (`CalculatePatPayPlanCloseoutCharge`) when procedures completed or paid; `IsClosed` excludes from aging in v2.

### 10.2 InstallmentPlan (simple)
`installmentplan` (PatNum, DateAgreement, DateFirstPayment, MonthlyPayment, APR, Note). Does **not** affect ledger; one per family; shows "pay now" on statements (`Statements.AddInstallmentPlansToStatements`) and overrides APR for finance charges (Section 12).

### 10.3 RepeatCharge (recurring procedures, e.g., memberships, monthly ortho)
`repeatcharge`: RepeatChargeNum, PatNum, ProcCode, ChargeAmt (overrides code fee), DateStart, DateStop (blank = perpetual), Frequency (Monthly, Quarterly, Annually), Note, CopyNoteToProc, CreatesClaim (auto claim for charge), IsEnabled, UsePrepay + UnearnedTypes (CSV defs to auto-allocate prepayments), Npi/ErxAccountId/ProviderName (eRx services), ChargeAmtAlt (HQ).
**Engine** `RepeatCharges.RunRepeatingCharges(dateRun)`: for each enabled charge in date range compute billing dates (`GetBillingDatesHelper`: 1st-of-month stepping from start; day = start day or patient `BillingCycleDay` when pref `BillingUseBillingCycleDay`; clamp to month length; only dates <= today, not before start, not older than ~1 month + 20 days (back-dating window), not after DateStop with partial-month scenarios); skip dates where a procedure with `RepeatChargeNum` already exists for that month (pre-16.1 charges matched by pat/code/fee/month); add completed procedure `AddProcForRepeatCharge` (provider = patient's pri provider/ clinic; adds sales tax adj if taxed; optionally creates claim `Claims.CreateClaimForRepeatCharge`), then `AllocateUnearned` if `UsePrepay`; reruns aging. Triggered from `FormRepeatChargesUpdate` or OpenDental service.
**RecurringCharge (card)** see Section 14.

### 10.4 Discount plans
`discountplan` (DiscountPlanNum, Description, FeeSchedNum, DefNum (adj type), IsHidden, PlanNote, annual limits: Exam/Xray/Prophy/Fluoride/Perio/LimitedExam/PA counts and `AnnualMax`, with code lists in `DiscountPlan*Codes` prefs), `discountplansub` (DiscountSubNum, DiscountPlanNum, PatNum, DateEffective, DateTerm, SubNote). A patient has at most one active discount plan (`DiscountPlanSubs.GetSubForPat`). Applies when a procedure is completed: proc fee taken from discount plan fee schedule and a negative adjustment (type = plan DefNum) created for the difference with frequency/annual max validation.
**Priority.** Payplans (static) MVP-ish Phase 2; dynamic payplans Phase 2/Later; installment plan Phase 2; repeat charges Phase 2; discount plans Phase 2.

---

## 11. Balances and aging (how derived) - high risk

**Storage.** `patient` columns (guarantor row only; other family members set 0): `Bal_0_30, Bal_31_60, Bal_61_90, BalOver90, BalTotal, InsEst, PayPlanDue`. `famaging` table (same columns, PK=guarantor PatNum) is a temp staging table (truncated and refilled during full-run). `dashboardar` stores historical monthly AR (DateCalc=month end, BalTotal, InsEst) for the dashboard. Prefs: `AgingBeginDateTime` (lock flag for running calc), `DateLastAging`, `AgingCalculatedMonthlyInsteadOfDaily`, `AgingIsEnterprise` (service-run), `AgingProcLifo`, `AgingNegativeAdjsByAdjDate`, `AgingReportShowAgePatPayplanPayments`, `AgingServiceTimeDue`.
**Run.** `Ledgers.ComputeAging(guarantorNum or 0, asOfDate)`: single guarantor: `UPDATE patient SET ... = CASE WHEN Guarantor!=PatNum THEN 0 ELSE value` for all family members. All patients (guarantor 0): select aged rows `HAVING` any non-zero, truncate `famaging` (security log FamAgingTruncate), insert, `UPDATE patient LEFT JOIN famaging` (missing -> 0). Called after payments, claim receipts, procedure completions, statements, nightly via service.
**Rules (from method docs)**: (1) buckets include only activity on/before asOfDate; (2) BalTotal includes all activity incl. future-dated entries (if historic, excludes after asOfDate); (3) InsEst includes all estimates (historic: excludes after asOfDate); (4) PayPlanDue = charges due minus credits.
**Transaction universe (`GetTransQueryString`)** - each row (TranType, PatNum, TranDate, TranAmount, PayPlanAmount, InsWoEst, InsPayEst):
1. `Proc`: completed procs (`ProcStatus=2`, ProcFee != 0): amount `ProcFee*(UnitQty+BaseUnits)` dated ProcDate.
2. `Claimproc` (Status in 0,1,4,5,7 and (ProcNum=0 or proc complete)), dated **DateCP**: `TranAmount = (Status!=0 ? (PayPlanNum=0 ? -InsPayAmt : 0) - WriteOff(unless writeoffs aged) : 0)`; **InsPayEst** column = `InsPayEst` and **InsWoEst** = `WriteOff` only for Status=0 (NotReceived) [historic: ProcDate<=asOf and (NotReceived or Received with DateCP>asOf)]. So not-yet-received claims do *not* reduce BalTotal but are shown in `InsEst`; patient-portion = BalTotal - InsEst. Note write-off for NotReceived claims is stored in WriteOff (copied from estimate at claim creation), shown in InsEst, not credited until received.
3. Optional (pref/param `isWoAged`) `WriteoffOrig`/`Writeoff` rows from `claimsnapshot` so original write-off ages with the procedure (ProcDate) and only the delta ages at DateCP.
4. `Adj`: AdjAmt dated AdjDate (AgedProcNum/Date = ProcNum/ProcDate when aging by proc).
5. `PatPay`: `-SplitAmt` dated DatePay. Splits on payplans (v1/v3) excluded from TranAmount unless `doAgePatPayPlanPayments`; `PayPlanAmount = -SplitAmt` for splits with PayPlanNum != 0 (v2: not for closed plans); excludes splits with hidden unearned type; optionally excludes income transfers.
6. `PPCharge`: payplan debits (ChargeType=Debit) with `ChargeDate <= asOf + PayPlansBillInAdvanceDays`, attributed to `ppc.Guarantor`: `PayPlanAmount = Principal+Interest` (only non-insurance plans: `pp.PlanNum=0`; v2 skips closed).
7. PayPlan principal/credits by version: v1 or v4 -> `PPComplete`: `-CompletedAmt` at PayPlanDate (v4 only insurance plans); v2 -> `PPCComplete`: credits `-Principal` to payplan patient on ChargeDate, debits `+Principal+Interest` to guarantor (non-ins plans); v3 -> credits only; v2/v3 also `PayPlanLink` (dynamic): `-(AmountOverride or (proc fee*qty + proc adjustments + claimproc ins pay/estimates + writeoffs + non-payplan splits))` dated link date or proc date, and for adjustments similar.
8. `FamPatNums`: zero rows so each family appears even when empty.
**Bucketing (`GetAgingQueryString`)**: sums per guarantor: charges = (`TranAmount>0` and not PatPay) or WriteoffOrig [or SumByProcAndDate] split by TranDate: `<asOf-90` over90, `[asOf-90, asOf-60)` 61-90, `[asOf-60, asOf-30)` 31-60, `[asOf-30, asOf]` 0-30; `TotalCredits = -SUM(TranAmount<0 non-charge or PatPay with TranDate<=asOf)` (note negative claimproc/adj rows become credits). **Credits applied oldest first**: `BalOver90 = max(0, ChargesOver90 - Credits)`; `Bal_61_90 = (Credits<=Over90) ? Ch61_90 : max(0, Over90+61_90 - Credits)`; likewise 31-60, 0-30. Credits exceeding all charges leave all buckets 0 while `BalTotal` can be negative. When aged by proc or writeoffs aged, buckets may go negative and excess moves into TotalCredits (`GREATEST/LEAST` wrapper). `PayPlanDue = SUM(PayPlanAmount)`; `InsEst = SUM(InsPayEst)+SUM(InsWoEst)`; `BalTotal = SUM(TranAmount)`; `DateLastPay = max PatPay date`.
**Derived/aux.** `Patients.GetAgingList` (guarantors with `ABS(BalTotal)>0.005` or insurance/payplan reasons; adds DateBalBegan via `Ledgers.GetDateBalanceBegan`, flags for pending ins/unsent procs), `PatAging` objects for statements; `Ledgers.ComputeAgingForPaysplitsAllocatedToDiffPats`; `FamilyBalancer` (Misc/FamilyBalancer.cs) repairs families by creating transfer payments/adjustments; `RpCustomAging`, aging report (`FormRpAging` - dates, billing type filters, include negative, bucket columns, by-clinic) must mirror these SQL rules (comment: "ANY CHANGE... MUST ALSO BE DONE IN RpCustomAging.cs"). DashboardAR monthly AR (BalTotal of positive balances + InsEst).
**TsiTransLog / Transworld** uses the same trans query (`GetTransQueryString(... doIncludeProcNum)`, `Ledgers.GetTransForGuars`) to emit incremental messages.
**Rebuild approach.** Either port the SQL as a materialised view per guarantor or compute in app code from the same trans set; keep FIFO credit application, date semantics (DateCP vs ProcDate), and the three payplan versions (default v2 only is acceptable for new systems; v1 legacy only needed for data migration).
**Priority.** MVP (simple v2 aging + insurance estimate column). Phase 2 (aged write-offs/snapshot, by-proc LIFO, historic as-of reports, dashboard). Later (enterprise service, Transworld).

---

## 12. Statements, billing, dunning, finance charges, collections

**Tables.** `statement` (StatementNum, PatNum (guarantor/patient), SuperFamily, DateSent, DateRangeFrom/To, Note, NoteBold, Mode_ (StatementMode 0 Mail, 1 InPerson, 2 Email, 3 Electronic), HidePayment, SinglePatient, Intermingled, IsSent, DocNum (PDF image), DateTStamp, IsReceipt, IsInvoice, IsInvoiceCopy, EmailSubject, EmailBody, IsBalValid, InsEst, BalTotal (snapshot at creation, since 16.1), StatementType (NotSet, LimitedStatement), ShortGUID/StatementURL/StatementShortURL (portal), SmsSendStatus, LimitedCustomFamily (None/Patient/Family/SuperFamily), attached id lists `_listAdjNums/_listPaySplitNums/_listProcNums/_listInsPayClaimNums/_listPayPlanChargeNums/_listPatNums` stored as stmtlink rows), `statementprod` (StatementNum, DocNum, FKey, ProdType Procedure/Adjustment/PayPlanCharge, LateChargeAdjNum), `dunning` (DunMessage, BillingType, AgeAccount 0/30/60/90, InsIsPending YN, MessageBold, EmailSubject, EmailBody, DaysInAdvance, ClinicNum, IsSuperFamily), `ebill` (per-clinic e-bill credentials/vendor), `installmentplan`, `statementprod`.
**Features.** Billing list (`FormBilling`; `Statements.GetBilling` returns unsent/sent statements with guarantor bal/InsEst/PayPlanDue, last statement date, billing type, mode, clinic) generated by `FormBillingOptions`/`BillingL.CreateStatementHelper` over `Patients.GetAgingList` with filters: age bucket (>30/60/90), last-statement window, billing types and ins filing codes, exclude bad addresses/inactive/negative balances/balances below `BillingExcludeLessThan`/insurance pending/unsent procs, "include changed since last statement", super-family bill, per-clinic, billing-cycle-day (`BillingUseBillingCycleDay`), default mode, SMS "message to pay". Send: print (PDF sheets `Statements.CreateStatementPdfSheets`), email (`GetEmailMessageForStatement`, autograph), electronic (e-bill vendors via `Bridges/EHG_statements, POS_statements, ClaimX_Statements, EDS_Statements` batch CSV/XML upload (`BillingElectBatchMax`, `BillingElectCreatePDF`), portal (`EmailStatementPatientPortal`), SMS. `BillingL.SendStatements` handles progress/pause; can be run unattended by the Open Dental Service (`BillingL.RunFromODService`, aging enterprise). Statement content built by `AccountModules.GetStatementDataSet/GetAccount/GetSuperFamAccount` (account rows within DateRange, running balance, payment plans table, appointments table, misc, dunning message by billing type + age + insurance-pending + clinic + superfamily with DaysInAdvance), "balance forward" row.
Statement variants: regular, receipt (`CreateReceiptStatement`), invoice (adjustments/procs attached by `StatementNum`, prefix `IsInvoice`, copy marker), limited (selected pats/procs/adjs/claims/paysplits/ppcharges), limited custom (`FormStatementOptions`), walkout, "Statement More".
**Finance / billing charges (`FormFinanceCharges`)**: for each guarantor `overallBalance = BalOver90 (+Bal_61_90 if 60-day option, +Bal_31_60 as well if 30-day option)`; skip if <= $0.01; subtract existing finance-charge adjustments (by type) already posted; `AdjAmt = round(APR*0.01/12 * overallBalance, 2)` (installment plan APR overrides); skip if `< FinanceChargeOnlyIfOver`; amount = `max(amount, FinanceChargeAtLeast)`; adjustment type `FinanceChargeAdjustmentType`, provider = patient primary prov or specific provider; last-run pref guards against running within 25 days (`FinanceChargeLastRun`); undo by date (`Adjustments.UndoFinanceOrBillingCharges`). Billing charge variant posts flat `BillingChargeAmount` (type `BillingChargeAdjustmentType`). Late charges (`LateChargeAdjustmentType`, `StatementProd`).
**Collections.** `tsitranslog` (Transworld/TSI): placements/cancel/suspend/reinstate/PIF, partial payments, adjustments; TsiTransType (Cancel, CreditAdjustment, DebitAdjustment, PaidInFull, Placement, PartialPayment, PaidInFullThankYou, Reinstate, Suspend, Aggregate, ...), TsiServiceType (Accelerator, ProfitRecovery, ProfessionalCollections), TsiServiceCode (Diplomatic, Intensive, BadCheck), TsiFKeyType (Adjustment, ClaimProc, PayPlan, PayPlanCharge, PaySplit, Procedure), pipe-delimited `RawMsgText`, `TransJson` snapshot, AccountBalance = BalTotal-InsEst; synced by service thread; setup `FormTransworldSetup`, history `FormTsiHistory`. Collections billing type def used to exclude from normal billing.
**Actors.** Billing clerk, office manager, patient (portal link), external e-bill vendor, collection agency.
**Flow E: create statement and mail/ebill.** (1) Billing -> options (filters above) -> `Create Statements` -> `statement` rows IsSent=0 with Mode_ per patient; (2) review list, edit notes, change mode; (3) Send: mail -> print queue (PDF stored as image `DocNum`, IsSent=1, DateSent); email -> `EmailMessage` w/ PDF; electronic -> batch file upload to vendor, DocNum optional (`BillingElectSaveHistory`); (4) aging recomputed for each family unless already current; (5) `StatementProd` rows synced for late charges.
**Priority.** MVP: single statement PDF + email, aging-based billing list. Phase 2: e-bill vendor integration, dunning, invoice/limited statements, finance charges, installment plans. Later: SMS/portal statements, Transworld.

---

## 13. Account / Insurance payment reports and monitoring (pointers)
Reports in `OpenDentBusiness/Reports` and `OpenDental/Reports`: production and income (provider/clinic), aging (`RpAging`, `RpCustomAging`), outstanding insurance claims (`FormRpOutstandingIns`, claims not received by carrier/age), claims sent-not-received, unfinalized ins pay, insurance payment batch report, PPO writeoffs, procedures not billed to insurance (`RpProcNotBilledIns`), receivable/AR dashboard (`OpenDentalGraph`, `DashboardAR`), deposit slips, ERA auto-processed report, X-Charge/PayConnect/XWeb transaction reports and reconciliation (`FormXChargeReconcile`, `FormXWebTransactions`), Finance charge report. (Only names verified; logic not read.)

---

## 14. Credit-card processing (CreditCard, PayConnect, X-Charge, XWeb/EdgeExpress, PaySimple, CareCredit, PayTerminal, recurring)

**Tables.**
- `creditcard`: CreditCardNum, PatNum, Address, Zip, CCNumberMasked (XXXXXXXXXXXX1234 only; PAN never stored), CCExpiration, ItemOrder, tokens (XChargeToken, PayConnectToken + PayConnectTokenExp, PaySimpleToken), CCSource (CreditCardSource enum, 0 None ... 22), ClinicNum, **recurring settings**: ChargeAmt, DateStart, DateStop, ChargeFrequency (string encoding: FixedDayOfMonth list or weekday-of-month with DayOfWeekFrequency every/every-other/1st-5th), PayPlanNum, Procedures (CSV proc codes that go on this card), CanChargeWhenNoBal, PaymentType override, IsRecurringActive, ExcludeProcSync, Nickname.
- `recurringcharge` (history of attempted charges): RecurringChargeNum, PatNum, ClinicNum, DateTimeCharge, ChargeStatus (0 NotYetCharged, 1 ChargeSuccessful, 2 ChargeFailed, 3 ChargeDeclined), FamBal (BalTotal-InsEst at time), PayPlanDue, TotalDue, RepeatAmt (card ChargeAmt), ChargeAmt, UserNum, PayNum, CreditCardNum, ErrorMsg.
- `paytemrinal` -> `payterminal` (PayConnect physical terminal: Name, ClinicNum, TerminalID); `xchargetransaction`, `xwebresponse`, `payconnectresponseweb`, `carecreditwebresponse`, `msgtopaysent` (text-to-pay).
**Processors (code locations).** PayConnect (web service `WebBridges/PayConnect.cs`, PayConnect2 hosted iframe `FormPayConnect2*`, terminal bridge `WpfControlsOD/Bridges/PayConnectTerminal.cs`, `OpenDental/Logic/PayConnectL.cs`); X-Charge (local client program launched with token and amount; results via file/txt parse, `FormXchargeTrans`, token tool); XWeb/EdgeExpress (`WebBridges/EdgeExpress.cs`, `WebTypes/Shared/XWeb`: browser/cloud card-not-present, portal payments, signup for recurring); PaySimple (`WebBridges/PaySimple.cs`: card + ACH with `PaymentStatus` posted/settled/failed); CareCredit (`Logic/CareCreditL.cs`, prequalify/CSS link); Avalara (tax, HQ). Preferences/credentials live in `program` + `programproperty` rows (per clinic).
**Flow: take card payment.** `FormPayment` -> choose processor -> sale/auth/void/refund -> on approval fill `Payment.Receipt`, `PaymentSource`, optionally save token to `creditcard`; `IsCcCompleted=true` prevents double click; void creates negative payment (`InsertVoidPayment`).
**Flow F: recurring charges** (`FormCreditRecurringCharges`, service): `CreditCards.GetRecurringChargeList` returns cards with DateStart<=today and (DateStop>=today or blank), IsRecurringActive, excluding portal/XWeb-origin cards and cards charged already (NotYetCharged rows today). Two sets: normal cards (no payplan) with `FamBalTotal = guar.BalTotal - guar.InsEst` and cards linked to a payplan with `PayPlanDueCalc = past debits(Principal+Interest) - splits on plan > 0`. Charge amount: card `ChargeAmt` capped/related to family balance and payplan due (`RecurringCharges.CanChargeWhenNoBal`), next-charge-date via `RecurringCharges.CalculateNextChargeDate(chargeFrequency, dateStart, dateStop)` and billing cycle day; process via the card's processor token; on success create `Payment` (IsRecurringCC=true, RecurringChargeDate, type from card or default), allocate splits (payplan-aware; procedures listed in `creditcard.Procedures` added as repeat procs), insert `recurringcharge` row (status), run aging. Failed/declined recorded with ErrorMsg.
**Priority.** MVP: one processor via hosted/tokenised flow (rebuild should prefer processor-hosted fields; never store PAN). Phase 2: recurring charges, ACH, terminals, portal pay links. Later: X-Charge local client, CareCredit.

---

## 15. Deposits

`deposit` (DepositNum, DateDeposit, BankAccountInfo, Amount (sum of attached payments and claim payments, read-only), Memo, Batch (25 chars), DepositAccountNum (def AutoDeposit when auto deposit), IsSentToQuickBooksOnline); attached by `payment.DepositNum` and `claimpayment.DepositNum`. `FormDeposits/FormDepositEdit`: choose undeposited checks (`Payments.GetForDeposit(dateStart, clinic, payTypes)`), print slip, optionally create accounting transaction (`transaction.DepositNum`) via `AccountingAutoPay`, export to QuickBooks Online. Cash typically not attached. Clinic-aware. Permission `DepositSlips`. Priority: Phase 2.

---

## 16. Accounting / General Ledger

Tables: `account` (AccountNum, Description, AcctType Asset/Liability/Equity/Revenue/Expense, BankNumber, Inactive, AccountColor, IsRetainedEarnings (exactly one)), `transaction` (TransactionNum, DateTimeEntry, UserNum, DepositNum, PayNum, TransactionInvoiceNum), `journalentry` (JournalEntryNum, TransactionNum, AccountNum, DateDisplayed, DebitAmt, CreditAmt (>=0 only), Memo, Splits (display), CheckNumber, ReconcileNum), `reconcile` (AccountNum, StartingBal, EndingBal, DateReconcile, IsLocked), `accountingautopay` (PayType def -> PickList CSV of account nums). Rules: each transaction has >=2 journal entries and debits=credits; reconciled entries cannot be altered; reconcile locks when StartingBal+selected=EndingBal; auto-pay maps patient payments to account picklist when "accounting" entry is made. UI: `FormAccounting`, `FormTransactionEdit`, `FormJournalEntryEdit`, `FormAccountingSetup`, `FormReconciles/FormReconcileEdit`, balance sheet/income statement reports. Priority: Later (many practices use external accounting; QuickBooks export exists).

---

## 17. Payment-related Defs and prefs index

Defs (`definition`, by `DefCat`): AdjTypes(1), BillingTypes(4), ClaimFormats, PaymentTypes(10), DiscountTypes(15), **PaySplitUnearnedType(29)**, ClaimCustomTracking(31), **InsurancePaymentType(32)**, FeeColors(34), **ClaimPaymentTracking(36)**, **InsuranceVerificationStatus(38)**, **ClaimPaymentGroups(40)**, ClaimErrorCode(43), **PayPlanCategories(47)**, **AutoDeposit(48)**, AccountColors(0). Key prefs (all `PrefName.*`): aging (see 11), billing (`Billing*`), `Claim*`, `Era*`, `Ins*`, `PayPlans*`, `FinanceCharge*`, `LateCharge*`, `Prepayment*` (`PrepaymentUnearnedType`), `RigorousAccounting/Adjustments`, `TreatPlanDiscountAdjustmentType`, `SalesTaxPercentage`, `PayClinicSetting`, `Statement*`, `PerVisit*ProcCode`, `ClaimSnapshot*`. Security permissions: `PaymentCreate/Edit/Delete`, `AdjustmentCreate/Edit`, `InsPayCreate/Edit`, `ClaimSentEdit`, `FamAgingTruncate`, `DepositSlips`, `Accounting`, `StatementCreate`, etc.; accounting lock date (`SecurityLockDate/Days`) blocks edits to old financial entries.

---

## 18. Integrations summary
| Integration | Direction | Notes |
|---|---|---|
| Clearinghouses (DentalXChange/ClaimConnect, EDS/Vyne, WebMD/Emdeon, Denti-Cal, MercuryDE, BCBSGA, Renaissance, ClaimX, AOS, RECS, Inmediata, Lantek, Tesia, NHS, Ramq, ITRANS) | out 837, in 997/999/277/835/271 | `Eclaims/*`, `clearinghouse.CommBridge` |
| Canadian CDAnet networks via ITRANS/ICA | real-time | `Canadian.cs`, `CanadianNetworks` |
| Statement vendors (EHG, POS, ClaimX, EDS, Patient Portal) | out | `Bridges/*_statements.cs` |
| Card processors (PayConnect, X-Charge, XWeb/EdgeExpress, PaySimple, CareCredit) | out/in | tokens in creditcard |
| Collections (Transworld/TSI) | out | `tsitranslog`, service thread |
| QuickBooks Online / accounting export | out | deposits |
| Avalara (sales tax) | HQ only | not needed |
| eServices patient portal payments, Text-to-pay (`msgtopaysent`), Web Sched | in | create Payment rows flagged ProcessStatus |
| OD API/FHIR (claims, claimprocs, payments, paysplits, adjustments, fees, benefits endpoints in the Data Interface `*ForApi`) | in/out | 24.3 has REST API methods |

---

## 19. Rebuild priority roll-up
**MVP:** Account ledger grid; Payment/PaySplit with auto-split and unearned; Adjustments (+ types); Fee schedules (+ provider/clinic override) and procedure fee selection; carriers/plans/subs/patplans/benefits; estimate engine core (5.4 steps 1-13 for non-family, non-frequency); Claim create/print/837D export; manual insurance payment (by proc/total) + ClaimPayment + status lifecycle; aging SQL (v2 payplan) + InsEst; single statement PDF/email; one card processor.
**Phase 2:** supplemental/over/underpay, batch claim payments, attachments, pre-auth, 835 ERA import/posting, 270/271, family max/deductible, frequency/waiting-period limits, substitution/COB variants, payplans (static+dynamic), installment plans, repeat/recurring charges, deposits, dunning/finance charges, discount plans, insurance verification, multi-clinic fee groups, claim snapshot-based aged writeoffs.
**Later:** ERA automation, Canadian/Dutch/NHS/RAMQ, medical/institutional claims, capitation workflows, Blue Book, accounting GL/reconcile, Transworld, X-Charge local client, CareCredit, HL7/FHIR hooks, dashboard AR.

---

## 20. Open questions / gotchas for rebuild
1. **-1 sentinel everywhere.** Many ClaimProc money/percent fields use `-1` for "blank/not set" (CopayAmt, DedEst, PercentOverride, WriteOffEst, etc.) and `0` is a real value. Model as nullable; keep display semantic ("blank" vs 0.00) and tests around -1 handling (e.g., WriteOffEst -1 for percentage plans).
2. **Status-dependent semantics.** Which numbers count depends on ClaimProcStatus and claim status; aging uses statuses {0,1,4,5,7} only and treats Estimate(6)/Preauth(2)/Adjustment(3)/InsHist(9) as non-ledger. Supplemental and CapClaim rows duplicate a procedure (one proc can have several claimprocs per plan) - do not assume 1:1.
3. **DateCP vs ProcDate.** Aging dates claimproc credits by DateCP (payment date), while benefit history uses ProcDate. Comments say aging will eventually use ProcDate - preserve current behaviour. For CapComplete DateCP is forced equal to proc date.
4. **Estimates are not persisted truth for history.** TP estimates are recomputed on view/changes; `claimsnapshot` is the only frozen original. Define when recompute runs (any fee/benefit/plan change, claim create, claim receive of primary -> secondary).
5. **Received claimprocs are frozen** unless `InsEstRecalcReceived`; but they still feed `paidOtherIns` for secondaries.
6. **Overrides are sacred.** Never overwrite *Override fields; clamp (not overwrite) them to allowed/fee.
7. **Deductible/annual-max "loop" semantics.** Multiple procs on the same claim/TP must consume max/deductible sequentially in a deterministic order (`SortListByTreatPlanPriority` / line number). Reordering changes allocation. `GetHistList` excludes the current claim and removes primary-claim NotReceived rows when computing a secondary.
8. **Coinsurance percent `0` means uncovered** when no benefit matches (GetPercent returns 0, not 100). Default plan setup (insurance categories & default percents) is therefore required seed data (`covcat` + `covspan` "need to look like in the manual").
9. **Benefit year logic** is a frequent bug source (explicitly unit-tested `ComputeRenewDate`). Frequency windows use `CalculateForEndOfMonthOffset` (end-of-month aware).
10. **COB rules** (Basic/Standard/CarveOut/SecondaryMedicaid) and PPO secondary write-off rules (`InsPPOsecWriteoffs`) are customer-driven and counter-intuitive; copy tests, not intuition.
11. **Payment allocation** has many modes (Rigorous accounting 0/1/2). Splits can cross patients/providers/clinics and families; income transfers must net to zero; unearned types may be "hidden" (excluded from aging and balances) - need exact semantics from `Def.ItemValue`.
12. **PayPlan versions 1-4** change what ages as charge vs credit; default is 2. Dynamic payplans add FIFO principal/interest logic, prepayment application, closeout charges; heavy service-side logic (`IssueChargesDueForDynamicPaymentPlans`). Interest calculation start date and rounding (ceil period payment to the cent, round interest to 2dp) must match.
13. **Aging is SQL-defined** and duplicated in a report (RpCustomAging) - decide single source of truth. Large DBs rely on `famaging` staging + `AgingBeginDateTime` mutex; non-guarantor family members always store 0 balances.
14. **Security hashes** (`SecurityHash` on claim, claimproc, paysplit, payplan) detect out-of-band edits; algorithm is salted - decide whether to keep tamper detection.
15. **Claim identifiers/batch numbers**: ClaimIdentifier must be unique within the DB for a claim type; clearinghouse `LastBatchNumber` must not be cached (1..999 wrap; ISA control numbers); rollback on failure. Canadian counters wrap at 999999/99999.
16. **837D validation is extensive** (`X837_5010.Validate` ~700 lines); port its missing-data checks and clearinghouse quirks (Denti-Cal separators, sender TIN/name defaults "810624427"/"OPEN DENTAL SOFTWARE" when SenderTIN blank, WebMD requires 10-digit sender phone).
17. **ERA matching**: claim identifier prefix, then name+subscriber+dates+fee; split claims (multiple CLP per claim) and reversals (`Is835Reversal`) handled specially; PLB provider-level adjustments are not attached to claims; supplemental detection by existing Received status. Needs a clear model for "detached" claims and finalization states (X835Status).
18. **Multi-clinic**: clinic on claim immutable; payments may have multiple clinics via splits; clearinghouse/credit-card credentials per clinic; fee overrides per clinic; `FeeSchedGroup` sync.
19. **Canadian module** is a large parallel path (CDAnet fixed-width messages, lab estimates, claim fields) - isolate behind a locale feature flag; confirm market need before building.
20. **Not fully verified by this review:** `Benefits.GetDeductibleRemainingHelper` internals; BlueBook rule evaluation; `PayPlanEdit` dynamic plan recalculation details; `PaymentEdit.ProcessImplicitLinkBucket` bucket ordering; dunning message selection exact precedence; reports logic; recurring charge amount-capping logic in `FormCreditRecurringCharges`; Open Dental Service threads. Read these before re-implementing.
21. **Compliance**: PCI (tokenise only; masked PAN), HIPAA X12 5010 envelope specifics, state sales-tax handling, audit log on every financial edit (PaymentEdit/AdjustmentEdit/InsPayEdit), accounting lock dates.
