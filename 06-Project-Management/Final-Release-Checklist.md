# Final release checklist

Complete this list for the exact candidate tag and installer. Leave unchecked items open. Do not publish or claim a result without evidence.

## Source and course
- [ ] App and Docs remotes point to anglyyy/SolemateKicks-App and anglyyy/SolemateKicks-Docs.
- [ ] App and Docs are separate repositories and instructor access is verified.
- [ ] Source tag is reviewed. No force push or unreviewed history replacement.
- [ ] PC 315, Prof. Angelbert P. Maghanoy, Section 3B and student IDs are correct.
- [ ] Each student has reviewed and recorded their actual contributions.

## Build and database
- [ ] Release build has zero errors and warnings. Attach the actual build log.
- [ ] Four SQL scripts are embedded in the executable.
- [ ] Clean VM installation provisions LocalDB and reaches Login without manual SQL.
- [ ] Second setup and app restart preserve a test request, stock and sale.
- [ ] Unrelated catalogs remain unchanged.

## Required workflow
- [ ] Cashier, Manager and Head accounts work with intended permissions.
- [ ] Head approves one request line and rejects another with reason.
- [ ] Manager reserves free stock. Repeating reserve does not double count.
- [ ] Shortage PR contains only missing approved quantities.
- [ ] Head approves budget and creates the PO. QA confirms no live supplier contact during testing.
- [ ] Delivery appears. Manager receives accepted and partial quantities.
- [ ] Manager releases reserved pairs. Repeating release is refused.
- [ ] Sale immediately lowers stock and cannot consume reserved pairs.

## Installer and data retention
- [ ] File is SolemateKicks-Setup-v1.0.0.exe.
- [ ] Downloaded SHA-256 matches the attached checksum.
- [ ] Install works on x64 Windows 10/11 without SQL Server or Visual Studio.
- [ ] Normal-user and prerequisite elevation behavior are recorded.
- [ ] Interactive uninstall choosing No preserves disposable records through reinstall.
- [ ] Interactive uninstall choosing Yes removes only the disposable app-created database.
- [ ] Silent uninstall and reinstall behavior is recorded.
- [ ] Logs and VM build are captured without client details.

## QA and Client A
- [ ] Core test cases 001–055 have actual results and evidence.
- [ ] Supplement cases 056–058 have actual results or a recorded Blocked reason.
- [ ] Failures have bug reports, owners and retest evidence.
- [ ] QA report records actual dates, testers and environment.
- [ ] Client requirements review and acceptance reflect actual client responses.
- [ ] Instructor confirms email/chat replies satisfy the Track A evidence requirement.
- [ ] Client identity mapping and raw messages remain outside public Git.

## Release and handoff
- [ ] App Release v1.0.0 under anglyyy/SolemateKicks-App has the EXE and checksum.
- [ ] Checksum matches 993ff8dd389988ea901a98987a6390b38d609dc7b457ff79adb5fcb26e082294 or the rebuilt approved binary.
- [ ] Notes match the delivered app and limitations.
- [ ] Signed-out download and checksum verification are recorded.
- [ ] Five-minute demo is rehearsed with synthetic records.
- [ ] Clean-VM snapshot is restored to the planned demo state.
- [ ] Pending client signature and clean-VM work remain visible in the grading checklist.