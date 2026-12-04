# Solemate • Phase 0 engineering audit

**Cebu Technological University – College of Computer, Information and Communications Technology**

PC 316 · Prof. Bell Campanilla · Track A, real-world client Solemate

Cabag, Chelsey Mae · Mante, Joanah Loraine · Opon, Angelie

Audited 4 December 2026, Asia/Manila. Team role assignments and client sign-off are pending.

**Verdict.** The unchanged WinForms solution compiles cleanly. A fresh database installation fails in two purchasing batches. A short supplier delivery can also lose the entire receipt transaction. The prototype can demonstrate the main database workflow after diagnostic continuation, but it cannot yet meet the installer or data-preservation requirements.

[Source file inventory and hashes](FILE-INVENTORY.md) · [Requirements and process traceability](TRACEABILITY.md)

## Sources and scope

The workspace contains the 10-page *Solemate System Analysis* PDF and an expanded `Solemate-Clone/Solemate-Clone/` directory. The original source ZIP was absent. The ZIP under `.archify/` contains an explainer. The inventory covers 80 files under the solution and all 11 auxiliary files in that expanded directory. Physical PDF page 1 is the cover (printed folio 0). Figures 1–3 were reviewed alongside the text. The client interview, meeting dates, agreement, signatures and deployment topology have no independent confirmation in this audit.

The PDF §1 and §4 identify three client requirements. Sales must update stock immediately, users must be able to track requests, and product records must be organized by brand. The proposed procurement/issuance workflow, optional recommendations and course deployment requirements have separate origins. The matrix preserves them. The prototype's seeded people, suppliers, prices and credit terms are demonstration data.

**Source path key.** `SolemateKicksDB.slnx` sits in `Solemate-Clone/Solemate-Clone/SolemateKicksDB/`. Unless marked “outer”, code references start in its child `SolemateKicksDB/`. SQL prefixes `01`, `02`, `03` and `04` refer to `Database/01_Requisition.sql`, `02_Inventory.sql`, `03_Purchasing.sql` and `04_Delivery.sql`. Numbers after the filenames identify source lines.

## Release build

| Check | Observed result |
|---|---|
| Entry point | `SolemateKicksDB.slnx:2` selects `SolemateKicksDB/SolemateKicksDB.csproj`. The project beside the solution has the same GUID and is outside its project list. |
| Compiler configuration | Visual Studio Community MSBuild 18.10.1.42706, Release / Any CPU, .NET Framework 4.7.2 reference assemblies, C# 7.3, warning level 4. |
| Result | Exit 0. **0 warnings, 0 errors.** An empty temporary intermediate directory forced a fresh compilation. MSBuild elapsed time 5.38 seconds. |
| Output | `SolemateKicksDB.exe` (273,408 bytes), `SolemateKicksDB.exe.config` (520 bytes) and `SolemateKicksDB.pdb` (722,432 bytes). EXE SHA-256 `FADA67944BA7D4650EB4BE9E46DAF1063E28592D1B77C11DE0993969AEA341DD`. These are build outputs, distinct from a release installer. |
| Project contents | The active project compiles 30 C# files, embeds the resource file and lists all four SQL scripts as Content with no output-copy setting. Its EXE has no embedded SQL installation scripts. |

## Database checks actually executed

Two fresh, uniquely named SQL Server 2025 LocalDB instances (17.0.4025.3) ran the scripts through a Windows-integrated SqlClient connection. Each instance started with no Solemate catalog. The harness split standalone `GO` lines and changed only the physical data/log placement in the `CREATE DATABASE` batch to unique temp files. The source files were read unchanged. Each run used its own catalog and both audit instances were removed. No test targeted the user's automatic `MSSQLLocalDB` instance.

| Script | Nonempty batches | Failed | Result on a fresh catalog |
|---|---:|---:|---|
| 01 Requisition | 29 | 0 | Core schema and demo seed installed. Its destructive existing-database branch was established by source inspection. |
| 02 Inventory | 13 | 0 | Stock and sales schema installed. |
| 03 Purchasing | 51 | 2 | Batch 19, `usp_PurCreateOrder`, references missing `PurchaseRequisitionId`. Batch 34, `usp_PurMarkSent`, references missing `SentById`. Both returned invalid-column errors. A fail-fast install stops at batch 19. |
| 04 Delivery | 25 | 0 | Executed after deliberately continuing through the two errors to inspect the remaining baseline. |

The four source files declare 22 tables, 79 stored procedures, six triggers, three views and two table-valued functions. SQL Server contained **22 tables and 77 `usp_` procedures** after diagnostic continuation. The visible purchase screen creates orders through `usp_PurCreateOrderFromPr` and records dispatch through `usp_PurSend`. Those two active procedures worked in the database check below.

| Check | Recorded observation |
|---|---|
| Sale and ledger | A demo Cashier sold one NIK-01-7 pair through `usp_SalCreate`. Product stock went from 7 to 6. The ledger contained one matching sale movement of −1. When all six remaining pairs were reserved, a one-pair sale was refused. |
| Brands | Seven distinct brand IDs joined successfully to product records on the seeded database. Catalog filtering in all three forms was verified from source. |
| Request and purchase | A Cashier requested nine pairs with seven in stock. The status changed from Pending to Approved after the Head reviewed the line. Seven pairs became reserved. The shortage PR contained two. After the Head approved the budget, the active PO and send procedures produced an Ordered PO and an Expected delivery. |
| Short receipt | The Manager attempted to accept one of two and close short. SQL Server refused a NULL `PurchaseRequisitionItems.RequisitionItemId`. Accepted quantity remained zero and the delivery had zero receiving reports. |
| Complete receipt and release | The Manager then accepted both pairs. The receiving report recorded two accepted. Stock and reservations both reached nine. Release issued nine, reduced both stock and reservations to zero, and set the requisition to Closed. |
| Status filter and role visibility | A separate Manager request was rejected by the Head. The Rejected filter returned that request to the Manager and Head and excluded it from the Cashier's result. |

These are stored-procedure checks on a diagnostic installation. The WinForms UI, clean Windows installer, prerequisite elevation, physical delivery/send, multi-profile deployment, concurrency and live client acceptance were outside the executed tests. The sale and purchase scenarios used separate disposable databases.

## Findings

“Critical” blocks installation or risks erasing an existing catalog. “High” affects ordinary stock operations or a grading deliverable. “Medium” covers functional gaps, reproducibility and documentation drift. Each fix has one accountable student role.

| ID | Severity | Evidence / file | Finding and proposed fix | Owner role |
|---|---|---|---|---|
| A01 | Critical | `01:4–14,84–93,180–189` | Baseline switches to single-user, forces rollback and drops an existing catalog. Core tables and seeds assume a blank DB and fixed identities. Create only if missing, use versioned migrations and seed only genuinely empty demo tables with resolved IDs. Adopt legacy catalogs without resetting them. | Project Lead |
| A02 | Critical | `03:63–82,335,383,750,763` | The two invalid procedure definitions fail on a new database. Inventory their contracts and remove unused legacy definitions or migrate their dependencies. Validate every migration on a fresh catalog and an upgraded copy. | Project Lead |
| A03 | Critical | `Helper.cs:101–120`, `Program.cs:9–26`, `Paper.md:5–16`, active `.csproj:145–148` | Startup connects to the target catalog and accepts any 14 matching procedures. Script 01 alone declares 21. Supply embedded migrations, a schema version, per-user data folder, installer and interactive init entry points, startup progress and failure logs. The current error directs users to a nonexistent `SolemateDataContext.cs`. | Project Lead |
| A04 | High | `03:53,456–481`, `04:107–139,533` | Closing a linked delivery short omits its required requisition-line ID when raising the new shortage PR. Reuse the line-linked shortage calculation. Cover receipt rollback, partial arrival, close-short and replacement order. | Project Lead |
| A05 | High | `01:711–722`, `03:1141` | Approval commits before reservation and shortage purchasing. A downstream failure can leave Approved with incomplete allocations. Make the transition atomic or safely recoverable, and exercise retries. | Project Lead |
| A06 | High | `04:546–596,675`, `03:413–447,788–804` | Acceptance and order/send preconditions are checked before the write transaction. Concurrent operations can reuse the same balance or PR. Serialize the affected documents, recheck balances inside the transaction and ensure one expected delivery per dispatch. The multi-table supplier edit also needs a transaction. Source review only. | Project Lead |
| A07 | High | `02:206–279`, `SalesForm.cs:343–348`, `InventoryForm.cs:45,169`, `Mainform.cs:68,782` | The sale commits immediately. The Sales catalog reloads. Another session's open Inventory requires manual refresh. Refresh live stock while that screen is visible, preserving filters and row selection. The main window's timer polls notifications. | Frontend/UI Developer |
| A08 | Medium | `01:499–510,679`, `03:1141–1176` | Head review displays on-hand as available. Reservation uses stock minus existing reservations. Display usable stock consistently and verify with a competing request. | Frontend/UI Developer |
| A09 | Medium | `InventoryForm.cs:268–298,474–477`, `SalesForm.cs:237`, `RequisitionForm.cs:428`, `01:17–33,385` | All three catalogs support brand filtering. Existing forms read brands and assign an existing brand to a product. Project-requested brand create/rename/delete controls are missing. Preserve linked product records when a brand is in use. | Frontend/UI Developer |
| A10 | High | `04:728–786`, `PurchasingForm.cs:641`, `Paper.md:25`, PDF §§3.2,3.5 | Release deducts and closes with no slip, signed receipt, or issuance record that can be reprinted. Confirm the paper acknowledgment sequence and implement the approved handoff. | Frontend/UI Developer |
| A11 | High | `App.config:6–8`, `01:21–32`, `02:265–270`, `04:758–779`, PDF §2.2 | Separate Windows profiles ordinarily obtain separate LocalDB data. The schema also has one product balance. Release deducts it and no branch account is credited. Confirm workstation/profile topology and which balance a branch sale should debit before choosing deployment or extending the schema. | Project Lead |
| A12 | Medium | `03:335–392,830–953`, `PurchasingService.cs:428–460`, `QuotationsPanel.cs:141,185` | Older per-requisition quotation paths reference absent `Quotations` and `QuotationItems`. The active tab uses `SupplierPrices`. Reconcile unused wrappers and procedures with the reachable form and verify price comparison after cleanup. | Project Lead |
| A13 | Medium | `03:1185–1207`, `QuotationDialogs.cs:116–122,198–217`, PDF §§2.3,3.3 | Seed rows include USA/Vietnam/China, synthetic prices and terms. Rerunning can refill deleted prices or overwrite terms when country is blank. Treat examples as demo-only. The UI ranks complete quotes by price and permits an override. Client supplier identities, terms and override policy are [TO BE CONFIRMED WITH CLIENT]. | Project Lead |
| A14 | Medium | `App.config:6–8`, `Solemate.dbml:1–7`, `Solemate.designer.cs:50–51`, `Properties/Settings.settings:8,11`, `Properties/Settings.Designer.cs:29`, `01:37` | The runtime context already reads the named app setting. LocalDB/catalog literals also appear in designer defaults. Make configuration authoritative for setup and normal sessions, retain integrated security, synchronize designer metadata. DBML declares a 64-character password hash, SQL uses 200. Login upgrades through a stored procedure. | Project Lead |
| A15 | Medium | Active `.csproj:9,50`, `Solemate.dbml:1–2`, `Solemate.designer.cs:12`, `Properties/Settings.Designer.cs:11` | Forms, services and generated entities/context are `SolemateKicks`. Project root and generated properties are `SolemateKicksDB`. This builds. Unify root, generator metadata, resource manifest and config key together while preserving the SQL table/procedure mappings and EXE name. | Project Lead |
| A16 | Medium | `SolemateKicksDB.slnx:2`, active `.csproj:50`, `PoDocument.cs:13`, `QuotationDialogs.cs:238`, `PurchasingForm.cs:857–875` | The stale outer project has the same GUID and missing relative inputs. Root `Deliverservice.cs` is compiled. `Database/Deliverservice.cs` differs only by BOM/final newline. `PoDocument.cs` is excluded and references types absent from the compiled project. The actual PO writer is `PoPrinter`. Keep the solution-selected input and reuse the compiled writer's pattern. | Project Lead |
| A17 | Medium | File inventory | Under the solution there are nine files in `.vs`, nine in `bin`, sixteen in `obj` and one `.user` file. No supplied Git metadata or `.gitignore` was found. Omit these artifacts from the new App repository and keep the original delivery available for comparison. | Project Lead |
| A18 | High | Full inventory, `Properties/AssemblyInfo.cs:32–33` | Assembly version is 1.0.0.0. The supplied tree has no installer, prerequisite acquisition, release build script, Actions workflow or published-asset evidence. Build on the tested target, initialize as the installing Windows user, preserve data by default, and publish installer/checksum after clean-machine tests. | Project Lead |
| A19 | Medium | `01:179–183`, `Helper.cs:30–96`, `RequisitionService.cs:34–46`, `Program.cs:9–39` | Demo credentials are published and hashes upgrade on successful login. No change-password UI, app-wide exception handler or persistent diagnostic log was found. Provide a password-change path and copyable local logs. Test keyboard use, resize and DPI in running WinForms. | Frontend/UI Developer |
| A20 | Medium | `Paper.md:29–74`, `SalesForm.cs:35,187,387`, `02:219`, `03:198–225` | Paper says only Cashier sells. Code also allows Manager. A budget notification tells Manager to create the PO although SQL reserves this for Head. Sales History is a recent-transaction viewer. Reconcile the role text and notification with the approved matrix, keep declined reports out of scope. | QA/Documentation Specialist |
| A21 | High | PDF §§1.2–1.3,3–4, full file inventory | The handoff includes analysis and prototype notes. The final SRS, complete ERD, wireframes, test evidence, manual, agreements and signed acceptance are outstanding. Develop the documentation using verified sources and actual test results. | QA/Documentation Specialist |
| A22 | Medium | `Requisitionreviewdialog.cs:447–458`, `Mainform.cs:915–923` | After saving its decisions, the review dialog instructs the Head to press Refresh and closes as Cancel. The main list returns without reloading. Return a distinct saved result and reload the list once, preserving the status filter and avoiding a second database decision. | Frontend/UI Developer |

**Where the application assumes an installed database.** Startup checks the target catalog before showing login. The parameterless LINQ context reads the configured connection throughout `RequisitionService.cs:34` (including authentication), `Requisitionreviewdialog.cs:54`, `InventoryService.cs:33`, `SalesService.cs:57`, `PurchasingService.cs:233`, `Deliverservice.cs:194`, `NotificationsForm.cs:25` and `SupplierRequest.cs:32`. All four scripts use a fixed database name. A parameterized installer/self-test needs consistent catalog selection in both runtime and migration paths. The database has more tables and procedures than the five table mappings and fourteen mapped functions in the original DBML. The other services issue named procedure calls through the same data context.

## PDF and implementation decisions

| Topic | PDF | Current behavior | Recommendation for team confirmation |
|---|---|---|---|
| Duties and permissions | Cashier, Head, Manager, Owner, Warehouse staff and Purchasing officer participate across §§3.1–3.5. | Three application roles. Head approves requests/budgets and buys. Manager handles stock, inspection and release. Cashier and Manager can sell. | Keep three application roles. Map Owner approval and Purchasing officer duties to Head, warehouse duties to Manager, requester/retail duties to Cashier. Obtain client confirmation of duties and Manager sale permission. |
| Issuance and acknowledgment | Prepare slip, branch verifies and signs, then deduct and close (Fig 2). | Manager's Release action immediately posts stock movements. No printable issuance slip or acknowledgment. | Prepare a reference-numbered printable slip first. Record receipt of the signed paper before posting exactly one release. Retain a reprintable record. Paper custody, signer and retention are [TO BE CONFIRMED WITH CLIENT]. |
| Low stock and reports | Early warning recommended. Best-seller, low-stock and sales-history reports declined. | A downward threshold crossing sends a notification. Sales exposes recent individual transactions. | Keep the alert labeled *recommended — pending client approval*. Document recent transaction lookup accurately. Exclude the three declined reports. |
| Payment terms and purchase records | §2.3 leaves terms and recordkeeping unanswered. §3.3.7 recommends storage. | `usp_SupSaveTerms` and the PO fields can store terms. Demo values are prefilled. | Mark payment terms and purchase-record policy [TO BE CONFIRMED WITH CLIENT]. Treat configurable storage as *recommended — pending client approval*. |
| Deployment and stock ownership | §2.2 identifies the gap in cross-branch visibility. The process sends stock to branches. | LocalDB is per Windows profile. SQL keeps one product stock balance and both sales and branch release debit it. | Use one shared Windows profile for a one-PC demo if confirmed. If shared live stock across PCs/profiles or branch resale of released pairs is required, agree a shared deployment or branch ledger before development. |
| Installer prerequisite | A course delivery requirement. The client analysis specifies no packaging preference. | LocalDB is present on this engineering machine. No prerequisite is packaged. | Prefer an offline-capable bundle with the chosen Microsoft LocalDB MSI once redistribution and size are verified. Use the install-time download alternative if required. |

## Phase plan and ownership

The three names on the cover are the full team. **Project Lead** — [team member] · **Frontend/UI Developer** — [team member] · **QA/Documentation Specialist** — [team member]. The following are prospective team assignments by role. Phase 0 is the current checkpoint.

| Phase | Accountable role | Task and exit evidence |
|---|---|---|
| 0 | QA/Documentation Specialist | Maintain this audit, the file inventory, evidence matrix and answers to scope questions. |
| 1 | Project Lead | Prepare the separate App repository from the solution-selected project, add ignores, reconcile mappings and connection settings. Rebuild with zero warnings. |
| 2 | Project Lead | Repair SQL and add safe versioned provisioning, `/initdb` and isolated flow tests. Demonstrate data preservation and startup on a fresh profile. |
| 2 | QA/Documentation Specialist | Capture clean Windows, offline, non-admin, existing database and upgrade evidence, including exact installer and schema versions. |
| 3 | Frontend/UI Developer | Verify live stock and role filters, finish brand maintenance and the approved acknowledgment flow, and exercise validation, password changes, logging and DPI. |
| 3 | Project Lead | Repair short receipt/reprocurement, protect transaction boundaries and reconcile stock ownership against the confirmed deployment. |
| 4 | Project Lead | Build and validate Inno Setup, prerequisite handling, per-user initialization, tagged release, checksum and uninstall retention. |
| 5 | QA/Documentation Specialist | Produce the full SRS, diagrams, wireframes, test cases and report, user manual, five-minute demo and genuine client acceptance records. |

## Definition of done at the Phase 0 checkpoint

| Grading item | Status | Evidence / outstanding work |
|---|---|---|
| Track A client, interview notes and sign-off | ⚠️ | Client and analysis verified. Interview notes and signature templates are due in Phase 5. |
| Exactly three members, roles and task owners | ✅ | Cover and plan above list three students, three required roles and an owner for each task. Name-to-role assignments remain placeholders by request. |
| Complete documentation repository | ⚠️ | Local Docs repository has Phase 0 deliverables. The final document set and GitHub remote are pending. |
| Clean App repository and build instructions | ⚠️ | Original solution compiled. App repository and cleanup are Phase 1 work. |
| Three client requirements demonstrated | ⚠️ | Database sale, status transitions, role filtering and brand data checked. Three WinForms walkthroughs and automatic open-inventory refresh remain. |
| Fresh-machine, one-click deployment with login | ❌ | No installer. Two SQL definition failures reproduced. |
| Preservation across reinstall/upgrade and uninstall choice | ❌ | Existing-database branch of script 01 explicitly drops the catalog. No uninstaller or migration versioning. |
| Inno Setup installer on GitHub Releases with checksum | ❌ | No release asset was supplied or built in this phase. |
| Happy-path UX and app logs | ⚠️ | Database happy path sampled. Global exception logging and interactive validation are outstanding. |
| Client need → FR → code → test, no orphans | ⚠️ | Phase 0 matrix supplies proposed FR and test IDs. Final SRS and test-case register must reconcile IDs and execution evidence. |
| Five-minute three-role demo | ❌ | Phase 5 deliverable. The DB walkthrough above supplies verified quantities for a future demo. |

## Reproducing and reviewing this phase

From the workspace root in PowerShell, use the MSBuild installed with Visual Studio and the 4.7.2 targeting pack. This builds to a new temp directory and leaves the source checkout untouched.

```powershell
$solution = (Resolve-Path 'Solemate-Clone/Solemate-Clone/SolemateKicksDB/SolemateKicksDB.slnx').Path
$vswhere = Join-Path ${env:ProgramFiles(x86)} 'Microsoft Visual Studio/Installer/vswhere.exe'
$msbuild = & $vswhere -latest -products '*' -requires Microsoft.Component.MSBuild -find 'MSBuild\Current\Bin\MSBuild.exe' | Select-Object -First 1
$auditBuild = Join-Path ([IO.Path]::GetTempPath()) ('Solemate-Phase0-' + [guid]::NewGuid().ToString('N'))
& $msbuild $solution /nologo /nr:false /t:Build /p:Configuration=Release "/p:OutDir=$auditBuild/out/" "/p:IntermediateOutputPath=$auditBuild/obj/" "/p:BaseIntermediateOutputPath=$auditBuild/obj/" /p:UseSharedCompilation=false /v:normal
if ($LASTEXITCODE -ne 0) { throw "MSBuild failed with exit code $LASTEXITCODE" }
Get-FileHash -Algorithm SHA256 -LiteralPath "$auditBuild/out/SolemateKicksDB.exe"
```

Inspect the root commit's changed paths and full unified patch from the same workspace. The commit adds only documentation, so the patch contains the full text of each new file.

```powershell
git -C Solemate-Docs log -1 --oneline
git -C Solemate-Docs show --root --stat HEAD
git -C Solemate-Docs show --root --format= --no-ext-diff HEAD
```

## Decisions requested before Phase 1

1. May the SRS keep three application roles, with Head covering Owner approval and purchasing, Manager covering warehouse work and permitted to record a sale, and Cashier creating requests and recording sales?
2. Should the team implement a printable issuance slip, obtain the branch signature on paper and post the stock deduction only after acknowledgment is recorded?
3. Will operators share one Windows profile on one PC, or do multiple Windows profiles or PCs need the same live inventory?
4. Does release remove pairs from this system's tracked stock, or does a branch need to sell those same pairs from a branch balance? This determines which balance a subsequent sale debits.
5. Should the offline-capable installer bundle the LocalDB prerequisite if redistribution is verified, or is an internet-dependent setup acceptable?
