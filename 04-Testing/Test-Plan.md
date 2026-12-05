# Verification plan

**Accountable:** Mante, Joanah Loraine, QA/Documentation Specialist. Project Lead Opon, Angelie controls release evidence. Frontend/UI Developer Cabag, Chelsey Mae checks the real forms, role navigation and usability. The [case register](Test-Cases.md) contains 55 core cases covering FR-001–FR-020. The [supplement](Test-Cases-Supplement.md) adds three release cases for upgrade and interactive uninstall. The Excel sheet currently contains the 55 core cases. The [Excel execution sheet](Test-Cases.xlsx) uses the same cases. Keep engineering checks, independent QA and owner acceptance distinct.

**Fixtures.** Use a disposable Windows profile or VM snapshot and fresh demo data. Record image, privileges, LocalDB version, installer digest, tag, date, operator and whether offline. Start with NIK-01-7 at seven free pairs and a separate free SKU. Never use client stock, people or suppliers to test database-fixture or dispatch tests. Use a local draft only when checking a purchase document.

| Test group | Method | Evidence needed |
|---|---|---|
| Application services and UI | Build Release. Run the App repository's `verification/verify-release.ps1 -CaptureForms`. It uses the real login and role-specific forms against a new, uniquely named test instance. | Console output, build log, rendered form images, refs and observed balances. |
| Business acceptance | Execute each role's cases manually. Use two concurrent app sessions on the same Windows profile for cross-session refresh. | Before/after figures, SKU and REQ/PR/PO/DEL/RR references. Include rejected/partial/duplicate cases. |
| Installation | Snapshot a supported x64 Windows 10/11 VM with no SQL Server, Visual Studio or admin session. Test offline, standard-user elevation, account switching, catalog retention, reinstall and silent options. | Installer log, screenshot of prerequisites, Login and retained sentinel. Restore the VM snapshot between installation scenarios. |
| Non-functional | Time setup/login/catalog/sale on the target machine, test keyboard tabbing, resize and 100/150% DPI. Exercise failure messaging. | Machine profile, measured times and screenshots. Client target times remain open. |
| UAT | Client performs the task checklist and records any discrepancies before signing. | Real decision, signature, date and restricted evidence reference. |

**Entry:** candidate code, installer, checksum, scope, test data and release identity available. **Exit:** each mandatory case has an outcome and evidence, critical install/data-loss defects are closed and retested, unresolved items have an owner and the client makes a real acceptance decision. QA must retain failures and blockers in the report. No signatures or dates may be prefilled.
