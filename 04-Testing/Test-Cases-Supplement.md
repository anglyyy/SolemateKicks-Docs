# Test-case supplement · additional release checks

These cases extend the 55-case core register. Record actual results in the result and evidence fields. The workbook currently covers the 55 core cases. The QA owner should add these three rows to the workbook before recording combined execution totals.

| ID | Requirement | Setup and action | Expected observation | Pass / Fail / Blocked | Evidence |
|---|---|---|---|---|---|
| TC-056 | FR-018 / FR-019 | Install an approved previous app version in a disposable Windows profile. Create a synthetic request, sale and unique marker. Install the next approved version over it using the same profile and connection. | Upgrade succeeds. Request, sale, stock and marker remain unchanged. Record both versions, installation log and before/after values. If a later approved package is not available, mark Blocked. | | |
| TC-057 | FR-019 | In a populated disposable profile, close the app and uninstall interactively. At the data question choose No, the default. Reinstall and sign in. | App files are removed, while the saved request, sale and stock remain available after reinstall. | | |
| TC-058 | FR-019 | Restore a disposable populated snapshot. Uninstall interactively and explicitly choose Yes. Reinstall and sign in. | Only the application-created test catalog and its data files are deleted. The new install provisions fresh demo data. No unrelated database or profile data changes. | | |

Use only disposable VMs and synthetic records for these tests. Never run TC-058 against a student or client database.