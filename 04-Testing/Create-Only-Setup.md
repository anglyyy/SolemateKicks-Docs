# Create-only database setup · v1.0.1

Run the installer from the Windows account that will use the application. Open the sign-in screen from Finish or the Start menu. At startup the app connects to master on `(LocalDB)\MSSQLLocalDB`. When `SolemateKicksDB` is absent, all four embedded SQL scripts are applied in order in a staging catalog under one transaction. After commit, the app publishes the target catalog. The app skips any existing target, including partial, older, newer, unrelated and offline catalogs.

## Observed on the development workstation

The shipping installer SHA-256 is `08604c7e2d7f234ea3467e18a6d04419031d49d68e2f246c79728d56d7c709db`. On Windows build 26300 with LocalDB 17.0.4025.3 already installed, all 12 isolated create-only checks passed. Two concurrent starts produced one complete schema and retained seeded users, brands and products. Subsequent starts preserved edited stock, procedure definitions and existing unrelated data. An unavailable test instance generated installer guidance in setup.log. An off-screen check of the real setup dialog also confirmed that the operator sees the reinstall instruction and the setup.log location.

A script-02 failure injected into a separate test build left the requested name absent and zero user tables in the transaction’s staging fixture. The unmodified application then provisioned successfully. An interrupted attempt can leave a private staging catalog for support to inspect. The actual installer completed three installs and two uninstalls, preserving a sentinel across both reinstall paths. [Recorded checks](Evidence/v1.0.1-Checks.txt)

## Independent Windows 10/11 test · TO VERIFY

1. Start with a disposable x64 Windows 10 or 11 VM snapshot without LocalDB, SQL Server, Visual Studio or an existing project catalog. Sign in as a standard Windows user. Have a separate administrator available for a prerequisite prompt.
2. Copy the installer and its adjacent checksum to the VM. Verify the SHA-256 and open the installer as that standard user. Allow bundled prerequisites to install. If asked to restart, restart, sign in as the same user and reopen setup. Repeat offline from the original snapshot.
3. Start the app and sign in using `cashier / cashier123`. Check that brands and products load and record a synthetic requisition. Review `%LocalAppData%\SolemateKicks\setup.log` for first-time creation and the four scripts, in order.
4. Close and reopen the app. Check the existing-catalog skip entry in setup.log and the saved requisition. Uninstall, reinstall in the same profile and verify it again. No SQL commands are required.
5. To collect repeatable evidence, run the App repository's read-only QA checks from ordinary 64-bit Windows PowerShell on the fresh snapshot. Copy the `verification/verify-clean-pc.ps1` script to the VM and use `.\verify-clean-pc.ps1 -Installer '.\SolemateKicks-Setup-v1.0.0.exe'`. Record the OS build, LocalDB version, exit code, checksum and results in the [QA report](Test-Report.md).
6. For the missing-engine message, use a disposable snapshot with .NET Framework 4.7.2 or later but without LocalDB, and start the standalone app. Verify the instruction to reinstall using the installer and record the log. The development-host failure test used an unavailable named instance. A fresh-VM run with the engine absent remains open.
