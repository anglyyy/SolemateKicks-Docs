# Track A · Solemate client profile and scope
**PENDING SIGNATURE** · Requirements discussion draft · PC 316

| Item | Record and source |
|---|---|
| Client named in the team's current brief | Lou Ann Villacorta Famador |
| Business | Solemate, a physical shoe retailer. The supplied *Solemate System Analysis* §1 describes its founding in 2022 and social-media presence. |
| Contact person, position and authority to sign | Lou Ann Villacorta Famador, Owner (confirmed by the team). Preferred contact and signing method [TO CONFIRM WITH CLIENT]. |
| Name reconciliation | The earlier analysis names Gwyneth Villacorta as owner. The team subsequently identified Lou Ann Villacorta Famador as owner. Current submission documents follow that correction. The earlier PDF remains a historical source. |
| Team | Cabag, Chelsey Mae · Mante, Joanah Loraine · Opon, Angelie. Opon is Project Lead, Cabag is Frontend/UI Developer and Mante is QA/Documentation Specialist. Student IDs await team entry. |
| Evidence | Physical PDF pp2–4, Figure 1 p5, proposed process pp6–10. This summary records information the team supplied through its analysis. Interview date, location, exact words and attendee list [TO CONFIRM WITH CLIENT]. |

### As-is and to-be

| Documented current practice | Pain point | Behavior to demonstrate |
|---|---|---|
| Cashier counts stock manually and notices an item is out. | A sale does not automatically update the notebook. Some replenishment begins only after stock-out. | A saved sale reduces free physical stock immediately and writes a movement. Inventory has a Refresh action. A threshold notification is recommended, pending approval. |
| Staff request stock through Messenger. Head reviews the request. | There is no formal request identifier or status register. | A Cashier or Manager submits a numbered request. The Head reviews each line. The requester can filter by status and revise or cancel an eligible request. |
| Owner compares supplier prices by phone before ordering. The analysis identifies UK and Vietnam as supply origins. | Formal orders, purchase records and payment terms are unclear. | Reserve available pairs, create a PR for uncovered quantities, have the Head decide budget, compare complete offers and prepare the PO. Exact suppliers, payment terms and purchasing exceptions [TO CONFIRM WITH CLIENT]. |
| The Manager checks incoming goods and distributes them. The Cashier records receipts in a notebook and may send a photograph via Messenger. | Late, short and unsuitable deliveries are hard to reconcile. | Inspect the expected delivery, record accepted and rejected pairs, issue a receiving report for accepted stock, track outstanding quantities and record follow-up. |
| The Manager tracks distribution and staff count branch stock. | Branch balances are hard to consolidate. | Manager releases reserved pairs from the central balance. The current schema has no separate branch inventory ledger. Workstation sharing and downstream branch sales [TO CONFIRM WITH CLIENT]. |
| The business carries Nike, Adidas, Puma, Asics, New Balance, Fila and Crocs. | Staff need product records organized by brand. | Filter Inventory, Sales and Requisition catalogs by brand and SKU. |

**Objectives and acceptance measures.** On an isolated demonstration database, one sale of one free pair must reduce on-hand by exactly one and create one matching movement. Reserving again without a stock change must add zero. A two-line review must preserve both line decisions and expose the correct header status to authorized users. A brand filter must show only matching products. A 9-pair approved request against 7 free pairs must reserve 7 and create a PR for 2. Setup must reach Login on the agreed Windows test image without end-user SQL actions. The QA member records observed values and the client signs only after reviewing the result.

**Scope for this build.** WinForms on Windows, local database, role-based stock requests, central inventory, counter sales, purchasing, delivery and branch release. Paper.md §3.2 defines the implemented workflow. The earlier PDF proposes an issuance slip and signed branch acknowledgment. This release provides a release action and ledger movement. The client can accept this difference or record it as an outstanding change on the requirements sign-off.

**Scope boundaries.** The three declined management reports cover best sellers, low stock and sales history. Recent transaction lookup and receiving documents support daily work. Supplier price history, optional terms and a threshold alert remain recommendations pending client approval. The customer website was declined and is outside delivery scope. Online ordering, payment methods, courier integration, customer returns, multi-PC deployment and local data retention are [TO CONFIRM WITH CLIENT]. Demo identities, terms and supplier prices are sample data.
