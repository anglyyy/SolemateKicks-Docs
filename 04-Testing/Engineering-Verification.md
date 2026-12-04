# Historical engineering verification · v1.0.0

This report documents the previous candidate. Its upgrade and deletion results apply only to that version. The [v1.0.1 verification sheet](Create-Only-Setup.md) covers the create-only policy.

The team can reproduce these checks on a Windows development workstation. They used synthetic records in dedicated LocalDB instances. The [independent QA report](Test-Report.md) and [client UAT form](../01-Client/Agreements/04-UAT-Acceptance.md) remain open.

| Artifact or environment | Recorded value |
|---|---|
| Release executable | SolemateKicksDB.exe, .NET Framework 4.7.2 |
| Application SHA-256 | `c2e9eefa615207d40cb3fa770f89b17963b38ff52c230f38e93bdf0218aeaa3d` |
| Compiler and host | MSBuild 18.10.1, Windows NT build 26300, installed LocalDB 17.0.4025.3 |
| Installer | SolemateKicks-Setup-v1.0.0.exe · 167,885,010 bytes · SHA-256 `993ff8dd389988ea901a98987a6390b38d609dc7b457ff79adb5fcb26e082294` |
| Test identity | Tools ran in Windows under the development profile. Application logins used the three demonstration accounts. The installer smoke ran without elevating the parent process. |

## Executed checks

| Check | Observed outcome | Evidence |
|---|---|---|
| Compile Release | Build succeeded, 0 warnings, 0 errors. The installer build also validated embedded SQL resources and assembly version. | [Compiler summary](Evidence/Release-build.txt) |
| Authentication and role controls | Actual login forms accepted Cashier, Manager and Head and the legacy hashes upgraded. Invalid credentials failed. The test inspected visible actions on role-specific Main, Sales, Inventory, Purchasing and Delivery forms. | [Workflow output](Evidence/Workflow-Release.txt) |
| Three original client requirements | Both test sales decreased stock and recorded movements. A sale using reserved stock was refused. The Main status selector displayed only the appropriate populated Pending, Approved, Rejected, Cancelled or Closed rows. Inventory, Sales and Requisition each successfully filtered to Nike and restored the complete eligible catalog. | [Workflow output](Evidence/Workflow-Release.txt) |
| Requisition to release and sale | One Head approval and one rejection generated a two-pair shortage. Repeat reservation added zero. PO dispatch produced the expected delivery. Separate receipts of one pair each produced two RR entries. One release issued nine pairs and closed the request. A duplicate release was refused. A separate close-short saved the accepted pair and produced a replacement PR for two. | [Workflow output and transaction references](Evidence/Workflow-Release.txt) |
| Silent provisioning and retention | A fresh catalog was created through the real EXE. Its second setup preserved sale and request counts, total stock, and movement count. Setup recreated a deliberately deleted test catalog. An incomplete test catalog was refused without recreation. The full workflow/provisioning run contains 46 passing assertions. | [Workflow output](Evidence/Workflow-Release.txt) |
| Versioning and ownership | An unmanaged, unversioned fixture missing the two known prototype procedures was adopted. A simulated v3 ledger resumed at v4 and preserved edited stock. A simulated v5 and an unrelated catalog with its own version table were both protected. Explicit deletion required the app's ownership marker. All 11 checks passed. | [Migration output](Evidence/Migration-fixtures.txt) |
| Inno installer | The actual shipping EXE was installed three times and uninstalled twice. All five exit codes were zero. Setup created the previously absent catalog, kept an operator-selected connection, and a unique brand survived default-keep uninstall and both reinstall paths. | [Installer smoke output](Evidence/Installer-smoke.txt) |
