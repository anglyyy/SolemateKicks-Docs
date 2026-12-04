# Solemate Kicks · operator handbook

**Audience.** The Cashier raises requests and rings up sales. The Manager maintains stock, receives, reserves and releases. The Head reviews requisitions and authorizes purchases. Use one Windows profile for one local catalog. Signing out of Solemate switches application roles while keeping the same stock. A different Windows profile ordinarily sees a separate LocalDB. [Microsoft LocalDB reference](https://learn.microsoft.com/sql/database-engine/configure-windows/sql-server-express-localdb)

## Install and sign in

1. Obtain `SolemateKicks-Setup-v1.0.0.exe` from the team's App release. Compare its SHA-256 with the release checksum. From PowerShell use `Get-FileHash -Algorithm SHA256 -LiteralPath '.\SolemateKicks-Setup-v1.0.0.exe'`.
2. Open the installer normally from the Windows account that will use Solemate Kicks. Accept the machine prerequisite elevation prompt if presented. Use the suggested application folder and choose a desktop shortcut if wanted.
3. Let **Setting up database** finish. The application creates its own database. A first launch under a different supported Windows profile provisions that user's data. SQL Server Management Studio and Visual Studio are unnecessary for an operator.
4. Start **Solemate Kicks** from Start. Enter the demonstration credentials below on a training database. Actual customer identities and deployment credentials are separate from the demo accounts.

| Role | Demo username | Demo password | First activity |
|---|---|---|---|
| Cashier | cashier | cashier123 | Submit a requisition or record a sale |
| Manager | manager | manager123 | Inspect delivery, reserve and release |
| Head | head | head123 | Review pending requests and approve budgets |

*Screenshot slot 1 — clean Windows installer and prerequisite prompt, captured by QA.*  
*Screenshot slot 2 — successful first launch and Login on the target VM.*  
*Screenshot slot 3 — Main window for each role, with a synthetic reference.*

## Screens from the Windows verification run

![Login with username and password fields](Screenshots/login.png)

![Manager Inventory showing SKU, available stock and brand selection](Screenshots/inventory-manager.png)

The app rendered these forms against synthetic data on the development workstation. Additional views cover [Cashier Main](Screenshots/main-cashier.png), [Cashier Sales](Screenshots/sales-cashier.png), [Manager Delivery](Screenshots/delivery-manager.png), [Head Main](Screenshots/main-head.png), [Head Purchasing](Screenshots/purchasing-head.png) and [Head Inventory](Screenshots/inventory-head.png). Use the screenshot slots for the separate clean-machine and client walkthroughs.

## Cashier • request stock and sell

Select **+ New Requisition** on Main. Select a brand, find the correct SKU and size, set a positive quantity and add it to the request. Review the lines, submit, and write down the REQ reference. On Main use the status filter or **Refresh**. The Cashier sees their own requests. Select an eligible own Pending or Rejected request to revise or cancel. A resubmitted request returns for review.

Open **Sales**, select a brand and size, add a free pair to the sale, check quantities and **Complete Sale**. Record the sale reference. Unavailable or reserved pairs are refused. Reopen or refresh Inventory to see the new balance. **Sales History** opens recent individual transactions and their items. Cashier history is scoped to the current Cashier.

## Head • review lines and purchase a shortage

Open the Pending request using **Details**, **Approve** or **Reject**. Review each line. Mark each decision, provide a reason for each rejection and choose **Save Decisions**. Refresh Main. One approved line makes the request Approved, even if another line is rejected. Available stock is reserved for the approved lines. A shortage becomes a PR.

Open **Purchasing → Purchase Requisitions**. Select the PR and use **Approve Budget**, or **Hold** with a reason. For an approved PR choose **Supplier Prices / Create PO**. Compare price coverage, total and lead time. The lowest complete offer is marked. Add a missing price in **Quotations** if necessary. Only Head can save supplier prices.

Under **Purchase Orders**, select the PO and **Send PO to Supplier**. Inspect the generated document. The application opens the document and may prepare an email draft. Staff send it through the agreed channel and then confirm dispatch in the application. During a demo use a test supplier and never send to a real contact. Recording dispatch creates the linked expected DEL.

## Manager • inventory, inspection and release

- **Inventory.** Choose a brand or SKU and inspect stock. Use **+ Add Product** or **Edit Product** for product data. For a counted adjustment use **Stock In / Adjust**, enter the signed quantity and reason, then check **History**. Use Delivery for receiving a PO so the receipt and order stay linked.
- **Delivery.** Select the expected DEL and **Receive / Inspect**. Compare the physical SKU, size, quantity and condition with the PO. Enter only the quantities accepted or rejected now. Give a reason for rejected goods. Choose **Confirm Receipt**. Accepted stock enters inventory. Missing or rejected goods do not increase spendable stock.
- **Partial or short.** Leave outstanding items open if more shipments are expected. Use **Ask Supplier** for follow-up. **Reports & Issues** shows receiving reports and discrepancies. Close as Short only if no more goods will arrive on that delivery. Record any replacement PR and double-check the remaining balance.
- **Reserve and release.** Under **Purchasing → Purchase Requisitions**, choose **Reserve Stock** or **Release to Branch**, select the approved REQ and use **Reserve** or **Release** in the dialog. Repeating reserve without new stock adds zero. Release deducts reserved central stock and writes a movement against the REQ. Once every approved line is released, the status is Closed. The current implementation has no issuance slip or branch inventory credit.
- **Notifications.** Open **Notifications** to inspect role or personal messages and mark them read. Use Refresh if another user just changed stock or status.

*Screenshot slot 4 — mixed line decisions and the shortage-only PR.*  
*Screenshot slot 5 — partial receiving report, remaining balance and release movement.*

## Troubleshooting and backup

| Symptom | Operator action |
|---|---|
| Prerequisite missing or Windows requests elevation | Start the original installer normally and ask the PC administrator to approve the prerequisite installer. Keep the same Windows profile for Solemate. If a restart is requested, restart and rerun setup. |
| Database setup or connection fails | Record the readable error and time. Open `%LocalAppData%\SolemateKicks\logs\`. Give the relevant log to authorized support. Check the Windows account, remaining disk space, LocalDB installation and configured instance. |
| Partial database / repair offered | Exit and contact the project lead if there is any business data. Repair recreates the affected catalog and loses its data. Use it only after verifying a backup and confirming the exact catalog and Windows profile. |
| Signed in but expected records are missing | Check Windows identity first, then the application role, filter and connected catalog. A Cashier's list is scoped. Press Refresh. |
| Forgot password | Contact the authorized team administrator. This version provides no self-service reset. Keep the database and use an approved recovery process. Never recreate the catalog to recover one login. |
| Reinstall or upgrade | Back up the database, keep the same Windows account and catalog, and keep data if uninstalling. Verify an existing request or sale reference afterward. |
| Stock looks sufficient but sale is refused | Some pairs may be reserved for another request. Check free stock and refresh the Sales catalog. Try a permitted lower quantity. |

**Administrator backup.** Sign into the Windows profile that owns the catalog. In SQL Server Management Studio connect to `(LocalDB)\MSSQLLocalDB` with Windows authentication. Right-click `SolemateKicksDB` → **Tasks → Back Up**. Choose **Full**, **Copy-only** and a writable, timestamped `.bak` destination. Store a protected copy off-device. Test restoration to a separate catalog and separate data/log paths, then check a known REQ and sale reference. Never overwrite a live catalog during a validation restore. Backup is an administrator maintenance task, separate from installation. [Microsoft copy-only backups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/copy-only-backups-sql-server)

**Uninstall.** Close the application. In Windows **Installed apps**, select Solemate Kicks and choose Uninstall. Keep data when returning later or handing the workstation back to its operator. Select deletion only after verifying ownership, backup and the exact scope of deletion. Never delete another Windows user's files. *Screenshot slot 6 — actual retention prompt on the disposable VM.*
