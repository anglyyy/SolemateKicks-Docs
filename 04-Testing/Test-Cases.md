# Test-case register · v1.0.0 release

QA executes each case on synthetic data. Record Pass, Fail or Blocked in the result column, attach a restricted evidence reference and date, and record the build and Windows image in the [test report](Test-Report.md). These blank fields are reserved for the QA member. Automated engineering observations are recorded separately.

| ID | Requirement | Setup and action | Expected observation | Pass / Fail | Evidence |
|---|---|---|---|---|---|
| TC-001 | FR-001 | Cashier, seven free pairs. Complete a sale of one. | Balance becomes six, exactly one sale-linked −1 movement and one sale reference. | | |
| TC-002 | FR-001 | Reserve the remaining test pairs and attempt a one-pair sale. | Sale refused. No new sale or movement, reserved and physical balances unchanged. | | |
| TC-003 | FR-001 | Keep a second Inventory view open on the same DB; sell in another session and press Refresh. | Updated value appears without restarting the app. Record behavior before clicking Refresh. | | |
| TC-004 | FR-002 | Create separate requests that reach Pending, Approved, Rejected, Cancelled and Closed. Select each dashboard filter. | Only rows with the selected status appear. All returns the full permitted list. | | |
| TC-005 | FR-002 | Manager and Cashier each submit one request. Compare lists under each role. | Cashier sees own. Manager and Head see both. | | |
| TC-006 | FR-002 | Submit two lines, approve one and reject one with a reason. Separately reject all lines on another request. | First header Approved, line decisions preserved. Second header Rejected. Missing reason is refused. | | |
| TC-007 | FR-002 | Save review and return to dashboard. Press Refresh and reselect request. | Current status is visible; document whether manual refresh was necessary. | | |
| TC-008 | FR-003 | Choose one brand in Inventory, search SKU, clear filters. | Rows match chosen brand and search. Full catalog returns after clearing. | | |
| TC-009 | FR-003 | Choose a brand in Sales. Inspect the eligible catalog and switch brands. | Only matching brand shown. Displayed sellable quantity respects reservations. | | |
| TC-010 | FR-003 | Choose a brand in New Requisition; add a size and switch brand. | Correct SKU and size reach cart, previously added item persists. | | |
| TC-011 | FR-002 | Submit two positive quantities from the Cashier screen; try an empty request. | Valid request persists with both lines; empty request refused. | | |
| TC-012 | FR-002 | Create consecutive requests and reopen the list. | Distinct REQ references, Pending state, correct requester and branch. | | |
| TC-013 | FR-002 | Reject a request, observe the requester notice, revise it, then cancel an eligible own request. | Resubmission returns to Pending. Cancelled is visible; another requester cannot edit it through the UI. | | |
| TC-014 | FR-004 | Reserve a SKU on a first request and review a competing request. | Second reservation never exceeds physical minus prior reservations. Record any different value shown in review. | | |
| TC-015 | FR-004 | Approve a fully covered request. Run Manager Reserve twice. | Correct approved quantity reserved, no shortage PR, repeat adds zero. | | |
| TC-016 | FR-011 | Open Manager → Purchasing → Release to Branch for a reserved request. | Request and releasable quantities can be inspected; release is the implemented handoff. | | |
| TC-017 | FR-011 | Verify scope with the client in requirements sign-off. | Record agreement or issue on the absence of printed issuance slips and signed branch acknowledgments. | | |
| TC-018 | FR-011 | Release all remaining approved pairs, then repeat. | On-hand and reserved balances fall by released quantity, request Closed, repeat refused. | | |
| TC-019 | FR-005 | Request nine against seven free, with a second rejected line. | Seven reserved, PR has exactly two of the approved SKU and no rejected SKU. | | |
| TC-020 | FR-012 | With test balances above reorder level, make a sale that crosses the threshold. | Intended roles receive low-stock notification; ordinary below-threshold updates do not duplicate a crossing. | | |
| TC-021 | FR-006 | Attempt budget approval as Manager, then approve as Head. | Manager refused. Head decision recorded; approved PR available for ordering. | | |
| TC-022 | FR-006 | Head holds a pending PR with a reason and later approves it. | Held visible, reason recorded, requester informed. Later approval succeeds. | | |
| TC-023 | FR-007 | Choose a PR with complete and missing prices across suppliers. | Complete offers sorted by comparable total; lowest marked, incomplete selection blocked. | | |
| TC-024 | FR-008 | Head creates PO after budget approval. Prepare document, confirm test dispatch in an isolated environment. | Correct supplier, costs and quantities; PO and expected DEL link. No real supplier contacted in QA. | | |
| TC-025 | FR-013 | Head changes a sandbox supplier's price. Inspect quote grid and supplier history. | Price persists for the intended supplier and product, history belongs to selected supplier. | | |
| TC-026 | FR-014 | Enter explicitly synthetic supplier terms, create PO, then edit master terms. | PO retains the terms recorded at order creation. | | |
| TC-027 | FR-008 | Attempt send as Manager. As Head, send once and reopen the order. | Manager denied; one expected delivery is associated with the sent PO. | | |
| TC-028 | FR-009 | Manager opens expected delivery; try receiving as Head. | Only Manager can record inspection; ordered SKU/quantities match the PO. | | |
| TC-029 | FR-009, FR-010 | Inspect two ordered pairs. Accept one and close short after marking a missing pair. Also inspect a damaged pair with a reason. | Accepted stock and report persist; discrepancy and uncovered replacement quantity reconcile. Rejected pairs do not enter stock. | | |
| TC-030 | FR-009 | Accept part of a delivery. Open Reports & Issues and preview the RR. | Unique RR, receiver and quantities agree with inspection. No customer sales report is generated. | | |
| TC-031 | FR-009 | Accept remaining valid pairs and inspect Inventory and stock movement history. | Only accepted units credit stock. Final outstanding quantity is zero. | | |
| TC-032 | FR-010 | Leave a delivery partial, view outstanding/overdue filters and record a draft follow-up in the sandbox. | Outstanding quantity, reference, history and intended follow-up are visible. No assumed proof of external dispatch. | | |
| TC-033 | FR-004 | Receive accepted units against a previously short approved request and reserve again. | Newly available pairs are allocated once. Rejected lines remain unreserved. | | |
| TC-034 | FR-009 | Trace a supplier shipment through DEL, PO and RR, recording any external receipt separately. | Expected-delivery and RR references are retrievable. Document any requested external attachment as a scope issue. | | |
| TC-035 | FR-011 | Follow one REQ through PR, PO, DEL, RR and release movement. | Reference chain and approved quantities reconcile to the final Closed request. | | |
| TC-036 | FR-013 | Try saving supplier price as Manager then Head. | Manager write refused and price unchanged. Head write succeeds. | | |
| TC-037 | FR-015 | Use each published demo login on a fresh isolated DB. | Login accepts each and Main shows expected name, branch and role. Stored legacy hashes upgrade. | | |
| TC-038 | FR-015 | Enter a wrong password and blank inputs. | Access refused without establishing a session or showing credentials. | | |
| TC-039 | FR-015 | Log out then sign in under another role. | Header, controls and scoped results reflect new role, previous role actions unavailable. | | |
| TC-040 | FR-016 | Submit and decide a request, inspect Head and requester notification lists. | Role-addressed and user-addressed messages appear for intended recipients. | | |
| TC-041 | FR-016 | Mark all read as one account, then compare another account's count. | First user's unread count changes independently. | | |
| TC-042 | FR-017 | As Manager add a synthetic SKU, then edit nonstock details. As Cashier inspect controls. | Manager change persists; Cashier has read-only inventory access. | | |
| TC-043 | FR-017 | Adjust free stock with a reason. Attempt removal below reserved or beyond on-hand. | Valid adjustment has movement and reason; invalid adjustment is refused. | | |
| TC-044 | FR-018 | Clean supported x64 Windows VM without SQL Server or VS. Use normal-user launch and authorize prerequisite install. | Single installer reaches Login; user performs no SQL or instance creation. | | |
| TC-045 | FR-018 | On a VM with supported LocalDB installed and no catalog, start the app. | Login appears. The four embedded scripts provide demo accounts, brands, products and procedures. | | |
| TC-046 | FR-018 | Run silent setup twice on complete DB with saved business references. | Exit 0 both times. Record counts, hash-upgraded accounts and references preserved. | | |
| TC-047 | FR-018 | Restore a snapshot with LocalDB installed and no catalog. Launch the app from its shortcut. | A fresh catalog provisions under the launching account and the three demo accounts can sign in. | | |
| TC-048 | FR-018 | Prepare a disposable partial catalog with a sentinel row. Run silent setup, then start the app. | Silent setup exits 0. No tables or procedures are created. The sentinel is preserved. Login requires a compatible schema. | | |
| TC-049 | FR-018 | Use a disposable catalog with an unrelated table and a higher version marker. Run setup twice. | Both checks skip the catalog. The table definition, marker and original rows stay identical. | | |
| TC-050 | FR-018 | Take clean VM offline and install as standard user; test both accepted and denied elevation. Repeat under a different Windows profile. | Supported offline prerequisites work; denial yields clear failure. DB identity and per-profile behavior documented. | | |
| TC-051 | FR-019 | Uninstall, then reinstall under the same profile with an existing sale and requisition. | Both business references and stock persist. Application registration matches installation state. | | |
| TC-052 | FR-019 | Uninstall silently on a disposable profile with a saved request. Reinstall and sign in. | The database, request and stock survive. Uninstall removes the application. | | |
| TC-053 | FR-019 | Start the app on a lab image lacking LocalDB. Separately, restore a test backup on a machine with the engine. | Startup directs the operator to reinstall using the installer. setup.log records the failure. A separate restore preserves a sampled reference. | | |
| TC-054 | FR-020 | Cashier and Manager each post free-stock sale, then compare recent sales lists. | Cashier sees only own rows and line details; authorized supervisors see both. | | |
| TC-055 | FR-020 | Attempt to complete a sale as Head and view recent transactions. | Posting unavailable or refused; authorized history remains readable. | | |
