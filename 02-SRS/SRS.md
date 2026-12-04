# Software requirements specification · Solemate Kicks 1.0
**PENDING SIGNATURE** · PC 316 · Track A · Cebu Technological University, College of Computer, Information and Communications Technology

## 1. Purpose, scope and sources

This specification describes the Windows Forms application the team will hand over for stock requests, procurement, receiving, central inventory and counter sales. Its readers are Solemate's owner and operational staff, the three developers and the course assessor. Lou Ann Villacorta Famador is the owner according to the team's latest clarification. The client's acceptance of this SRS remains pending.

The client analysis supplies the original needs and current manual workflow. The supplied prototype and `src/SolemateKicksDB/Paper.md` §3.2 define the software baseline. The instructor mandates a single-click installer and automatic database configuration. Functional requirements below separate these origins. The retained Phase 0 matrix records the earlier PDF proposal, including the issuance slip. The implemented handoff in this version is Manager release to branch. The sign-off form records acceptance of that difference or requests a change.

**Vocabulary.** A requisition (REQ) is a branch stock request. A PR covers the shortage after reservation. A PO orders priced lines from a supplier. DEL identifies the expected shipment and RR documents goods accepted on receipt. On-hand is the product balance. Free is on-hand minus reservations. Issued is the number of pairs already released to the requesting branch.

## 2. Product context and constraints

The desktop UI uses .NET Framework 4.7.2 WinForms. Services use the LINQ-to-SQL data context and stored procedures on SQL Server. The default is a per-Windows-user LocalDB catalog. Three application accounts may operate on the same catalog under one Windows profile. Independent profiles or PCs have separate catalogs by default. A shared SQL Express deployment requires an administrator-managed server, connectivity, permissions, backups and client agreement. All stock in the packaged schema belongs to one product balance. A branch release reduces the central balance. A later central sale must use stock still available there.

The existing dashboard gives all three app roles access to operational modules with role-specific actions. The activity lists are scoped as described below. Integrated Windows ownership of LocalDB means application roles govern the UI and normal service workflow. They do not form a database boundary against the Windows account that owns the files.

## 3. Role-permission matrix

| Action in the normal application | Cashier | Manager | Head |
|---|---|---|---|
| View request list | Own | All | All |
| Create request / revise or cancel eligible own request | Yes | Yes | No create control |
| Decide every request line | No | No | Yes |
| View Inventory / edit product or adjust stock | View | Both | View |
| Record sale / browse recent sales | Post and view latest 200 own sales | Post and view latest 200 across staff | View latest 200 across staff |
| Reserve again / release to branch | No | Yes | No |
| Approve/hold budget, create PO, confirm send | No | No | Yes |
| Maintain supplier master / terms | View | Yes | Yes |
| Change supplier prices | No | No | Yes |
| Receive/inspect delivery | No | Yes | No |
| Read notifications | Own or role-addressed | Own or role-addressed | Own or role-addressed |

Source examples are `Mainform.cs:170,233`, `InventoryForm.cs:35`, `SalesForm.cs:35`, `PurchasingForm.cs:210,672`, `SuppliersPanel.cs:25` and `Deliveryform.cs:41`. Manager sales are permitted by both the form and the sale procedure. The supplier-price UI can expose an editor to Manager while the write procedure enforces the Head-only rule.

## 4. Functional requirements and traceability

C# locations are relative to the App repository's `src/SolemateKicksDB/`. SQL symbols are in its `Database/` directory. Each row specifies the observable acceptance rule. Test numbers refer to the [test-case register](../04-Testing/Test-Cases.md). The accompanying [source index](Source-Index.md) provides file and line anchors for the installed SQL and startup code.

| ID | Module, priority and origin | Observable requirement / acceptance | Form or service and line | SQL or deployment boundary | Test IDs |
|---|---|---|---|---|---|
| FR-001 | Sales · Must · client §1.3 | Commit a counter sale from free stock. Deduct once, write the movement and price lines, and reject a request above the usable balance. Refresh the open catalog after a posted sale. Another open Inventory session has a Refresh button. | SalesForm.cs:343 · SalesService.cs:63 | usp_SalCreate, usp_SalGetCatalog | TC-001–003 |
| FR-002 | Requisition and approval · Must · client §1.3 | Create a referenced Pending request. Head saves a decision on every line with reasons for rejected lines. Any approved line yields Approved, all rejected yields Rejected. Filter the list by status and requester visibility. The owner may revise or cancel eligible requests. | RequisitionForm.cs:22 · Mainform.cs:194 · Requisitionreviewdialog.cs:447 · RequisitionService.cs:159 | usp_CreateRequisition, usp_ReviewRequisition, usp_GetRequisitions, usp_ReviseRequisition, usp_CancelRequisition | TC-004–007, TC-011–013 |
| FR-003 | Inventory and catalogs · Must · client §1.3 | Filter Inventory, Sales and Requisition by brand. Clearing the filter restores the eligible catalog. Product maintenance selects an existing brand. | InventoryForm.cs:298 · SalesForm.cs:237 · RequisitionForm.cs:428 | usp_GetBrands, usp_InvGetStock, usp_GetCatalog, usp_SalGetCatalog | TC-008–010 |
| FR-004 | Inventory allocation · Must · proposed §3.2 | Automatically reserve available pairs for approved lines. Allow the Manager to reserve again after stock changes. Repeating the action against identical balances adds zero. | PurchasingForm.cs:514 · PurchasingService.cs:302 · Requisitionreviewdialog.cs:447 | usp_ReviewRequisition, usp_IssReserve, usp_IssReserveCore | TC-014–015, TC-033 |
| FR-005 | Purchase requisitions · Must · proposed §3.3 | Create a shortage PR only for the unfilled approved quantity. Exclude rejected lines and already-covered supply. | PurchasingForm.cs:197 · PurchasingService.cs:288 | usp_PurEnsurePR, usp_PurGetPRs, usp_PurGetPRItems | TC-019 |
| FR-006 | Budget approval · Must · proposed §3.3 | Head approves or holds a PR. Hold requires a reason and notifies the requester. Reconsider a held PR before creating its order. | PurchasingForm.cs:431 · PurchasingService.cs:323 | usp_PurDecidePR | TC-021–022 |
| FR-007 | Price comparison · Should · proposed §3.3 | Compare supplier price coverage, lead time and total for the PR, flag a lowest complete quotation, and confirm supplier selection. The UI warns when another complete offer costs less. | QuotationDialogs.cs:116 · PurchasingService.cs:277 | usp_PurGetQuotes | TC-023 |
| FR-008 | Purchase orders · Must · proposed §3.3 | Head creates a PO from a budget-approved PR, prepares its document, handles physical dispatch and confirms it in the application. The recorded send creates a linked expected delivery. | PurchasingForm.cs:857 · QuotationDialogs.cs:238 · PurchasingService.cs:268 | usp_PurCreateOrderFromPr, usp_PurGetPrintHeader, usp_PurSend | TC-024, TC-027 |
| FR-009 | Delivery · Must · proposed §3.4 | Manager inspects order quantities and condition. Credit accepted pairs, record rejected or missing goods separately, create receiving reports for accepted quantities and permit a later partial receipt. | Deliveryform.cs:1112 · Deliverservice.cs:309 | usp_DelReceive, usp_DelGetItems, usp_DelGetReports | TC-028–031, TC-034 |
| FR-010 | Supplier follow-up · Should · proposed §3.4 | Show outstanding balances, overdue status and discrepancies. Record follow-up requests with a reference. Staff complete the actual supplier communication. | Deliveryform.cs:508 · SupplierRequest.cs:247 | usp_DelGetList, usp_DelLogFollowUp, usp_DelGetFollowUps, usp_DelGetDiscrepancies | TC-029, TC-032 |
| FR-011 | Branch release · Must · Paper.md §3.2 | Manager releases reserved approved pairs, records a referenced deduction, and closes only when all approved quantities have been handed over. Refuse duplicate release. The implemented handoff has no issuance slip or signed-receipt gate. The earlier PDF design difference requires client review. | PurchasingForm.cs:641 · PurchasingService.cs:308 | usp_RelRelease | TC-016–018, TC-035 |
| FR-012 | Stock warnings · Recommended · pending client approval | Issue a notification when on-hand stock falls from above to at/below the configured reorder level. Keep the warning separate from the declined low-stock report. | InventoryForm.cs:342 · NotificationsForm.cs:23 | trg_Products_LowStock, usp_NotGetMine | TC-020 |
| FR-013 | Suppliers and prices · Recommended · pending client approval | Maintain supplier records, supplier prices and order history. Only the Head changes supplier prices, including deletion. Default sample prices and supplier identities are demonstration records. | QuotationsPanel.cs:185 · SuppliersPanel.cs:25 · PurchasingService.cs:409 | usp_SupSave, usp_SupPriceSave, usp_SupPriceDelete, usp_SupOrderHistory | TC-025, TC-036 |
| FR-014 | Purchase terms · Recommended · pending client approval | Store agreed supplier terms and copy applicable terms to the PO. No actual supplier payment policy has been established by the client in the supplied record. | QuotationsPanel.cs:388 · PurchasingService.cs:268 | usp_SupSaveTerms, usp_PurCreateOrderFromPr | TC-026 |
| FR-015 | Login and roles · Must · project access control | Authenticate a seeded account, load its role and branch into a session, reject invalid credentials, and support the legacy hash upgrade on successful login. Logging out returns to Login. | LoginForm.cs:11 · RequisitionService.cs:32 · Mainform.cs:123 | usp_GetUserForLogin, usp_SetPasswordHash | TC-037–039 |
| FR-016 | Notifications · Must · proposed approval flow | List notices addressed to the signed-in user or role, show the unread count and mark that user's notices as read. | NotificationsForm.cs:23 · Mainform.cs:68 | usp_NotGetMine, usp_NotCountUnread, usp_NotMarkAllRead | TC-040–041 |
| FR-017 | Inventory maintenance · Must · project workflow | Manager adds or edits product details and makes reasoned adjustments. Preserve the movement record and prevent balances below reserved stock. | InventoryForm.cs:349 · InventoryService.cs:40 | usp_InvSaveProduct, usp_InvAdjustStock, usp_InvGetMovements | TC-042–043 |
| FR-018 | Installation and provisioning · Must · instructor critical rule | Install dependencies, copy the app, and provision for the launching Windows identity without manual SQL. Repeated launch preserves complete data. Report partial or newer schemas safely. Permit destructive repair only through an explicit decision. | Program.cs:15 · DatabaseProvisioner.cs:58 · installer/SolemateKicks.iss:167 | schema installation and version metadata | TC-044–050 |
| FR-019 | Retention and recovery · Must · deployment brief | Uninstall keeps the current user's database by default. A separately confirmed deletion applies only to the supported current-user database. Log errors to the user's profile. Reinstall can reopen an existing compatible database. | Program.cs:19 · DatabaseProvisioner.cs:103 · installer/SolemateKicks.iss:210 | schema inspection and explicit maintenance | TC-051–053 |
| FR-020 | Role-scoped sales history · Must · project workflow | Cashier can view only their own sales, including line details through the normal screen flow. Manager and Head can inspect recent transactions. Only Cashier and Manager post counter sales. | SalesForm.cs:35,387 · SalesService.cs:80 | usp_SalGetRecent, usp_SalGetItems, usp_SalCreate | TC-054–055 |

## 5. Use cases and exceptions

| Use case | Actor and preconditions | Main scenario and observable result | Exception or recovery |
|---|---|---|---|
| UC-01 Request stock | Cashier is signed in and products exist | Add SKU quantities, submit, record REQ and Pending. Owner tracks the request. | Empty or invalid lines fail validation. Owner can revise or cancel an eligible request. |
| UC-02 Review and reserve | Head selects a pending REQ | Review every line, give a reason for each rejection and save. Approved quantities reserve available pairs. Shortage becomes PR. | All rejected produces Rejected. Refresh the dashboard after the review. Review's on-hand display can differ from free balance when others hold reservations. |
| UC-03 Budget and order | Head sees PR | Approve budget, choose a complete supplier offer, create and send PO. Expected DEL references it. | Hold with a reason or fill missing price coverage. Staff confirm physical dispatch separately. |
| UC-04 Inspect and release | Manager sees expected DEL | Accept usable pairs, record discrepancies, inspect RR, then release reserved stock. Request closes after all approved lines are issued. | Keep delivery Partial for a later shipment or close short when no more goods will arrive. Follow up the outstanding quantity. |
| UC-05 Sell stock | Cashier or Manager selects a free pair | Complete sale; re-read product balance and movement. | Refuse insufficient free quantity, preserve balances, let operator adjust cart. |
| UC-06 Install and return | Windows operator has supported prerequisites or can authorize installation | Install and start. Complete local DB appears under the launching identity. Reinstall preserves existing references. | Inspect user log and choose safe exit if the catalog is partial. Repair is a separate data-loss decision after backup. |

## 6. Non-functional requirements and acceptance

| ID | Attribute | Verification criterion |
|---|---|---|
| NFR-01 | Security | Windows-integrated DB connection, no embedded client credentials, salted PBKDF2 upgrade for valid legacy demo logins. Verify role restrictions at each write tested in the register. Demo credentials are public and require deployment planning before real use. |
| NFR-02 | Reliability | Stock cannot fall below reserved quantity. Movement and business transaction reconcile. Repeat reserve and release, try a partial receipt, restart and rerun setup while preserving references. |
| NFR-03 | Installability | On the agreed clean Windows 10/11 image, a single installer reaches Login without SSMS, Visual Studio or hand-run SQL. Capture prerequisite, DB setup and login evidence for a standard user. |
| NFR-04 | Usability | Display readable cause and next step for setup failure, perform checkout and requisition review with keyboard controls, verify window resizing at 100%/150% display scale. Record actual evidence on the target device. |
| NFR-05 | Performance | Time first setup, returning login, catalog load and sale commit separately. Record device, record counts, elapsed times and repetitions. Acceptable client thresholds [TO CONFIRM WITH CLIENT]. |
| NFR-06 | Maintainability and privacy | Tag the source, identify the schema version, build Release reproducibly from documented inputs, keep private signatures/backups outside public Git history, and publish the build checksum. |

## 7. Boundaries and open issues

The product has no customer website, online ordering, customer-payment gateway, courier integration or customer-returns workflow. The client declined best-seller, low-stock and sales-history management reports. The application retains operational recent sales, stock movements and receiving documents. It has no signed branch acknowledgment, separate issuance screen or branch stock ledger.

Confirm with the owner the workspace topology, stock treatment after release, actual supplier names and terms, quote exceptions, approved sample data, permitted support access, production credentials, backup retention, signature method, throughput targets and any further scope changes. Record answers in the interview and requirements forms. Approval and verified UAT require a real signature or instructor-accepted evidence.
