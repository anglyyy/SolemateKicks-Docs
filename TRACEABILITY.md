# Requirements traceability • Phase 0

[Audit, build results and scope decisions](AUDIT.md) · [Baseline file inventory](FILE-INVENTORY.md)

References use physical pages in *Solemate System Analysis* (cover = p1). Yes means a reachable screen, service or process supports the step. Partial identifies a behavioral or evidence gap. No means the requested behavior has no application implementation. External actions and retained scope exclusions are identified separately. The TC IDs below are proposed acceptance scenarios. Executed evidence is explicitly marked “DB” and covers only the observations in AUDIT.md. No screen or client acceptance test was executed.

## Client requirements

| Need | Planned FR | Implemented? | Screen, service and procedure | Evidence and remaining acceptance |
|---|---|---|---|---|
| §1.3 stock updates when a sale is made | FR-001 | Partial | SalesForm.cs:343 → SalesService.cs:75 → 02:206 usp_SalCreate. InventoryForm.cs:45,169 | DB check — 7→6, one −1 movement, reserved sale refused. Another open Inventory needs Refresh. TC-001–003: committed sale, blocked sale with no side effects, automatic stock refresh in second session. |
| §1.3 track Pending, Approved, Rejected | FR-002 | Yes | Mainform.cs:194,559,915. Helper.cs:18–27. RequisitionService.cs:159. 01:463 usp_GetRequisitions. Requisitionreviewdialog.cs:447 | DB check — created Pending, approved/closed and separate rejected request. Rejected Manager request visible to Manager/Head and hidden from Cashier. Saved review requires manual list refresh. TC-004–007: filters, visibility, mixed review, refresh. |
| §1.3 products organized by brand | FR-003 | Yes | InventoryForm.cs:298. SalesForm.cs:237. RequisitionForm.cs:428. 01:17–33,385–392. 02:282 usp_SalGetCatalog | DB check — seven brands with linked products. TC-008–010: filter Inventory, Sales and Requisition respectively. Brand maintenance is an additional project-requested change. |

## Proposed workflow

| PDF step (physical pages) | FR | Implemented? | Source evidence and limitation | Candidate acceptance test |
|---|---|---|---|---|
| 3.1.1 Staff create item request (p6) | FR-002 | Yes | RequisitionForm.cs. RequisitionService.cs:102. 01:326 usp_CreateRequisition restricts writers to Cashier/Manager. | TC-011 Submit multi-item request. |
| 3.1.2 Assign reference and Pending | FR-002 | Yes | 01:42,326,365. Mainform.cs:559. DB check — Pending on create. | TC-012 Check unique reference and first status. |
| 3.1.3 Head reviews and approves/rejects | FR-002 | Yes | Requisitionreviewdialog.cs:447. 01:624 usp_ReviewRequisition. one approved line makes the header Approved. DB check — both decisions observed on separate requests. | TC-006 Review mixed lines and all-rejected request. |
| 3.1.4 Notify rejection, revise/cancel | FR-002 | Yes | 01:194,300,731. Mainform.cs:749. NotificationsForm.cs:25. | TC-013 Check owner notice, revision to Pending, cancellation. |
| 3.1.5 Approval checks free stock | FR-004 | Partial | 01:499,679,711–722. 03:1141 usp_IssReserveCore. Review shows total on-hand. Actual reserve uses free stock after approval commits. | TC-014 Check another request's reserved pairs and failed follow-on processing. |
| 3.2.1 Compare usable stock to approved lines (p6) | FR-004 | Partial | Requisitionreviewdialog.cs. 01:510. 03:1141. Same discrepancy as 3.1.5. | TC-014 Compare physical and unreserved quantities. |
| 3.2.2 Sufficient stock — reserve and prepare slip | FR-004 / FR-011 | Partial | 03:1141 reserves available pairs. 04:728 exposes release. No slip. | TC-015 Reserve a fully supplied request. TC-016 print linked slip. |
| 3.2.3 Deliver to branch and obtain signed acknowledgment | FR-011 | Partial | PurchasingForm.cs:641. 04:728 usp_RelRelease. No signed-receipt field or acknowledgment gate. | TC-017 Verify signatory and block posting until acknowledgment. |
| 3.2.4 Deduct issued quantity and close | FR-011 | Yes | 04:758–779. DB check — nine issued, zero reserved and Closed after complete release. No branch credit balance. | TC-018 Verify partial/full releases and reject double posting. |
| 3.2.5 Reserve available, raise PR only for shortage | FR-004 / FR-005 | Yes | 01:716. 03:523,1141. DB check — nine requested, seven reserved and two on PR. | TC-019 Compare request, reservation, shortage PR and existing orders. |
| 3.2.6 Immediate stock update on sale | FR-001 | Partial | 02:206–279. Open inventory refresh remains manual. | TC-001–003. |
| 3.2.7 Brand-organized product records | FR-003 | Yes | Inventories and catalogs above. | TC-008–010. |
| 3.2.8 Early low-stock warning, recommended | FR-012 | Yes | 02:41–53 trg_Products_LowStock. NotificationsForm.cs:25. Downward threshold crossing generates a notice. | TC-020 Cross threshold and inspect intended recipients. |
| 3.3.1 Create shortage-only purchase request (p6) | FR-005 | Yes | PurchasingForm.cs. 03:523 usp_PurEnsurePR. DB check — PR for two only. | TC-019 Check zero and nonzero shortage. |
| 3.3.2 Owner or Head checks/approves budget | FR-006 | Yes | PurchasingForm.cs:431. 03:487 usp_PurDecidePR. DB check — Head approved. Separate Owner application role absent. | TC-021 Approve budget as Head and verify authority. |
| 3.3.3 Notify department on budget refusal. hold/revise | FR-006 | Partial | 03:198–225,487. Held includes reason and notices and permits later approval. Fig 2's return to an editable Pending item request has no direct transition. | TC-022 Hold, view reason, notify requester and confirm revision route. |
| 3.3.4 Obtain UK/Vietnam quotes and evaluate lowest | FR-007 | Partial | QuotationDialogs.cs:116,198–217. 03:714 usp_PurGetQuotes. Uses existing price lists and highlights lowest complete quote. Override possible. demo supplier countries differ from PDF. | TC-023 Compare complete/missing quotes and verify selection policy. |
| 3.3.5 Prepare and send approved PO | FR-008 | Yes | PurchasingForm.cs:857–875. QuotationDialogs.cs:238 PoPrinter. 03:403,778. Staff send the document and confirm dispatch. DB check — Expected delivery created. | TC-024 Create PO, inspect document and record manual dispatch. |
| 3.3.6 Maintain supplier list, prices and purchase history (recommended) | FR-013 | Yes | SuppliersPanel.cs. QuotationsPanel.cs:141,185. 03:979,997,1032,1047. | TC-025 Check authorized price update and supplier history. |
| 3.3.7 Store terms/purchase records (p7, recommended) | FR-014 | Yes | QuotationsPanel.cs:388. 03:403,1122. Approval of storage and term values [TO BE CONFIRMED WITH CLIENT]. | TC-026 Check terms and PO snapshot using approved examples. |
| 3.4.1 Supplier ships goods (p7) | FR-008 | Partial | External shipment. 03:778 usp_PurSend creates the expected-delivery record. application records dispatch expectation. | TC-027 Verify expected record links to PO. |
| 3.4.2 Manager inspects quantities and condition against PO | FR-009 | Yes | Deliveryform.cs:1112,1327. 04:303,533. Manager-only receipt. | TC-028 Compare PO, ordered/accepted/rejected and condition note. |
| 3.4.3 Discrepancy and correction/replacement | FR-009 / FR-010 | Partial | 04:509,611,644. SupplierRequest.cs:247–254 logs follow-up and opens a draft. DB check — closing a linked delivery short rolled back because replacement PR line lacked its ID. | TC-029 Damaged/rejected goods, supplier follow-up and close-short/reorder. |
| 3.4.4 Issue receiving report for accepted quantities | FR-009 | Yes | 04:618–639. Deliveryform.cs:1467. DB check — receiving report with two accepted. | TC-030 Verify report lines and absence of stock credit for rejected pairs. |
| 3.4.5 Update inventory automatically | FR-009 | Yes | 04:599–610. DB check — stock seven to nine after accepting two. | TC-031 Reconcile stock and receiving movement. |
| 3.4.6 Track outstanding and prompt supplier follow-up | FR-010 | Partial | 04:288,303,335,509,640. Deliveryform.cs:508. SupplierRequest.cs:247. Remaining quantities and overdue flag exist. Send requires human action. Short close can fail. | TC-032 Track partial receipt, due date, follow-up and remaining amount. |
| 3.4.7 Allocate accepted goods and return to slip | FR-004 / FR-011 | Partial | 04:107–139 reserves on Partial, Complete or Short. DB check — nine reserved after full receipt. Fig 3 loops until complete. No issuance slip. | TC-033 Confirm partial allocation timing and switch to approved issue document. |

## Document evidence, narrative controls and current practice

| §3.5 responsibility and record (p9) | FR | Status | Evidence and candidate verification |
|---|---|---|---|
| Branch staff / Head, approved item requisition | FR-002 | Yes | 01:42,58,624 records header, lines and review. TC-012 and TC-006. |
| Manager / warehouse, stock record and reservation | FR-004 | Partial | 01:21,58 and 03:1141 store product and line reservations. Review displays total on-hand. TC-014 and TC-015. |
| Owner / Head / purchasing officer, quotations and PO | FR-007 / FR-008 | Partial | 03:403,714 and QuotationDialogs.cs:238 generate totals and record PO prices. No verified original supplier quote attachment. TC-023 and TC-024. |
| Manager / warehouse, delivery receipt | FR-009 | Partial | 04:6,303,533 and Deliveryform.cs track expected and actual goods. A separate supplier-issued delivery receipt or proof of its filing was not identified. TC-034 trace a supplier delivery reference to the inspection. |
| Manager / warehouse, receiving report | FR-009 | Yes | 04:407,429,618. DB sample recorded two accepted pairs. TC-030. |
| Manager / branch, issuance slip | FR-011 | No | 04:728 release and Paper.md:25. TC-016. |
| Manager / branch, signed acknowledgment | FR-011 | No | 04:728 posts without a signed-receipt record. TC-017. |

PDF §3.6 (p10) sets four controls.

| Control | FR | Status | Evidence / candidate test |
|---|---|---|---|
| Purchase only a shortage after checking usable, unreserved stock | FR-004 / FR-005 | Yes | 03:523,1141. Check TC-014 and TC-019. |
| Book accepted quantities and track outstanding balance separately | FR-009 / FR-010 | Partial | 04:599–610,640. Normal receipt worked, closing short failed. TC-029–032. |
| Exclude rejected/damaged pairs from issuance | FR-009 / FR-011 | Yes | 04:599,611,758. TC-030 and TC-033. |
| Deduct issued stock and cross-reference the documents | FR-011 | Partial | 04:758–779 records the requisition in the stock movement. The signed document is absent. TC-016–018 and TC-035 trace request → PR → PO → receipt → acknowledgment → release. |

Fig 2 on p8 shows rejection notification, a separate budget hold or revision, and branch signature before deduction. Fig 3 on p9 loops deliveries until complete before transferring to issue. Proposed role consolidation and actual branch stock ownership are [TO BE CONFIRMED WITH CLIENT].

| Existing process from §2/Fig 1 (pp3–5) | Replacement or boundary |
|---|---|
| Cashier notices stock-out → sends Messenger request → Head declines (end) or approves for ordering. Restock requests average about three times a month. | FR-002, FR-012. The electronic request, status, notifications and optional pre-stockout alert cover the record gap. |
| Owner lists and compares suppliers → phones cheapest supplier, pays supplier → UK/Vietnam shipment. | FR-006–008, FR-013/014. Purchasing records approval, price comparison and PO. Actual payment and its terms [TO BE CONFIRMED WITH CLIENT]. |
| Manager inspects quantity/condition → incorrect shipment returns to supplier → reship/inspect. | FR-009/010. Discrepancy and follow-up are recorded. Supplier returns in Fig 1 differ from the unanswered customer returns policy. |
| Manager sorts and sends to branches → Cashier records in notebook and, in the text, sends a Messenger photo → Manager logs distribution → manual count. | FR-001/004/009/011. Received stock and release have electronic records. Signed handoff and a separate receiving branch balance are missing. |

PDF §4 (p10) declines best-seller, low-stock and sales-history reports. An operational recent-sales lookup exists in SalesForm.cs:387 and an optional low-stock alert in 02:41. No new reports are in scope. The website is described as currently unnecessary (§1.3) and future intent is unanswered (§4). Online ordering, payment methods, courier integration, customer returns and actual supplier payment terms are [TO BE CONFIRMED WITH CLIENT]. There is no scope approval for those features.

## Candidate requirements and acceptance scenarios

These identifiers connect the analysis to the later SRS and test workbook. Each scenario below describes a future acceptance check. The database observations above are the Phase 0 evidence.

| FR | Requirement | Origin | Candidate test cases |
|---|---|---|---|
| FR-001 | Post sales against unreserved stock and refresh the displayed balance | Client, §1.3 | TC-001 committed sale and ledger, TC-002 reserved-sale refusal and rollback, TC-003 second-session refresh |
| FR-002 | Record and track a stock request through review | Client, §1.3 and proposed §3.1 | TC-004 status filters, TC-005 role and owner visibility, TC-006 mixed review and rejection, TC-007 refresh after decision, TC-011 submit, TC-012 reference and initial state, TC-013 notify, revise and cancel |
| FR-003 | Organize product records by brand | Client, §1.3 | TC-008 Inventory filter, TC-009 Sales filter, TC-010 Requisition filter |
| FR-004 | Compare usable stock and reserve approved items | Proposed §§3.1–3.2,3.4 | TC-014 competing reservations, TC-015 full reservation, TC-033 reserve accepted stock |
| FR-005 | Purchase only the uncovered quantity | Proposed §§3.2–3.3 | TC-019 PR amount after reservation and existing orders |
| FR-006 | Record budget approval or hold | Proposed §3.3 | TC-021 Head approval, TC-022 hold, requester notice and revision route |
| FR-007 | Compare priced supplier offers | Proposed §3.3, current lowest-price practice in §2.3 | TC-023 complete quotes, missing prices and supplier selection |
| FR-008 | Prepare a PO, record dispatch and expect delivery | Proposed §§3.3–3.4 | TC-024 PO and manual dispatch, TC-027 expected delivery |
| FR-009 | Inspect delivery, record accepted/rejected quantities and post accepted goods | Proposed §3.4 | TC-028 inspect against PO, TC-029 damaged/short receipt, TC-030 receiving report, TC-031 stock credit, TC-034 supplier delivery reference |
| FR-010 | Track outstanding quantities, corrections and follow-up | Proposed §3.4 | TC-029 short close and replacement, TC-032 overdue/partial follow-up |
| FR-011 | Issue reserved goods, obtain acknowledgment, deduct and close | Proposed §§3.2,3.4–3.6 | TC-016 prepare slip, TC-017 signed acknowledgment, TC-018 release and repeated posting, TC-035 document chain |
| FR-012 | Alert before stock depletion | Recommended §3.2.8, pending client approval | TC-020 threshold crossing and recipients |
| FR-013 | Maintain supplier records, prices and orders | Recommended §3.3.6, pending client approval | TC-025 authorized price update and history |
| FR-014 | Store agreed terms with purchase records | Recommended §3.3.7, pending client approval | TC-026 terms snapshot on the purchase order |
