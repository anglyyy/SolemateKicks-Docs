# Application architecture

[Architecture diagram](Architecture.svg) · [Mermaid source](Architecture.mmd) · [Physical database model](ERD.md) · [Screen wireframes](Wireframes/index.html)

## Runtime boundary

The Windows Forms application targets .NET Framework 4.7.2. The default connection selects the SolemateKicksDB catalog in the current Windows profile’s MSSQLLocalDB automatic instance using integrated security. Cashier, Manager and Head are application roles stored in that catalog. A separate Windows profile can select a different LocalDB instance and data set. A shared database deployment across workstations would require its own confirmed configuration. [src/SolemateKicksDB/App.config:5](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/App.config#L5) · [src/SolemateKicksDB/Helper.cs:11](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/Helper.cs#L11) · [src/SolemateKicksDB/DatabaseProvisioner.cs:27](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/DatabaseProvisioner.cs#L27)

## From installation to the first business operation

1. The installer checks prerequisites, elevating their installation when required, then runs the app’s setup command as the original user and waits for its exit code. [installer/SolemateKicks.iss:167](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/installer/SolemateKicks.iss#L167) · [installer/SolemateKicks.iss:138](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/installer/SolemateKicks.iss#L138)
2. Interactive startup also opens DatabaseSetupForm before login. It reports progress and exposes copyable diagnostic details on failure. [src/SolemateKicksDB/Program.cs:42](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/Program.cs#L42) · [src/SolemateKicksDB/DatabaseSetupForm.cs:68](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/DatabaseSetupForm.cs#L68)
3. DatabaseProvisioner obtains a SQL application lock, creates a missing catalog, validates existing objects and applies embedded GO-delimited migrations. Each newly applied module records its version in a transaction. Complete recognizable legacy schemas use an adoption path that updates definitions without replaying seeds. [src/SolemateKicksDB/DatabaseProvisioner.cs:84](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/DatabaseProvisioner.cs#L84) · [src/SolemateKicksDB/DatabaseProvisioner.cs:154](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/DatabaseProvisioner.cs#L154) · [src/SolemateKicksDB/DatabaseProvisioner.cs:232](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/DatabaseProvisioner.cs#L232)
4. Login authenticates the application user. MainForm hosts role-aware module pages. The data services issue generated LINQ to SQL methods or parameterized ExecuteQuery calls. [src/SolemateKicksDB/RequisitionService.cs:32](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/RequisitionService.cs#L32) · [src/SolemateKicksDB/Mainform.cs:826](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/Mainform.cs#L826) · [src/SolemateKicksDB/RequisitionService.cs:161](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/RequisitionService.cs#L161) · [src/SolemateKicksDB/SalesService.cs:75](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/SalesService.cs#L75)

## Write and read paths

| Entry point | State change or read | Evidence |
|---|---|---|
| Requisition review | Review line decisions, aggregate the header, reserve approved stock and raise a shortage PR when needed. | [Database/01_Requisition.sql:648](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/01_Requisition.sql#L648) |
| Inventory and sales | Sales check unreserved stock, save header and items, deduct pairs and log movements. A threshold-crossing trigger inserts low-stock notices. | [Database/02_Inventory.sql:204](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/02_Inventory.sql#L204) · [Database/02_Inventory.sql:39](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/02_Inventory.sql#L39) |
| Purchasing | Services obtain supplier prices and submit budget and PO operations. Orders retain supplier and reference data. | [src/SolemateKicksDB/PurchasingService.cs:226](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/PurchasingService.cs#L226) · [Database/03_Purchasing.sql:61](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/03_Purchasing.sql#L61) |
| Delivery | Accepted receipts update stock and inspection records. Manager release transfers reserved pairs to the branch and closes a fully issued request. | [src/SolemateKicksDB/Deliverservice.cs:189](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/Deliverservice.cs#L189) · [Database/04_Delivery.sql:531](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/04_Delivery.sql#L531) · [Database/04_Delivery.sql:725](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/04_Delivery.sql#L725) |
| Notifications | The app reads messages addressed to the signed-in user/role and records a per-user read marker. | [src/SolemateKicksDB/NotificationsForm.cs:107](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/NotificationsForm.cs#L107) |

## Files and external hand-offs

New default data files are placed under %LOCALAPPDATA%/SolemateKicks/Data. Diagnostic logs use %LOCALAPPDATA%/SolemateKicks/logs. The supplier follow-up and PO actions can generate a local HTML document and open the default mail application. Opening a mail draft does not establish supplier receipt. [src/SolemateKicksDB/DatabaseProvisioner.cs:38](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/DatabaseProvisioner.cs#L38) · [src/SolemateKicksDB/AppLog.cs:7](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/AppLog.cs#L7) · [src/SolemateKicksDB/SupplierRequest.cs:173](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/SupplierRequest.cs#L173) · [src/SolemateKicksDB/QuotationDialogs.cs:238](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/QuotationDialogs.cs#L238)

## Mermaid

```mermaid
flowchart LR
    setup["Inno Setup under the interactive user"] -->|"setup-db"| boot["DatabaseProvisioner"]
    ui["WinForms and current application role"] --> svc["Module services"]
    svc --> ctx["SolemateDataContext"]
    ctx --> sql["LocalDB stored procedures and triggers"]
    sql --> data["Domain tables"]
    exe["Interactive startup"] --> boot
    boot -->|"ADO.NET and embedded migrations"| version["SchemaVersion and domain definitions"]
    boot -->|"on success"| ui
```
