# Submission checklist · PC 316 · Track A

| Rubric item | Status | Evidence / outstanding action |
|---|---|---|
| Real-world client, initial notes and authentic sign-off | **BLOCKED for signatures** | [Initial notes](01-Client/Initial-Notes.md) and [five unsigned forms/register](01-Client/Agreements/05-Signature-Log-and-Instructions.md) name Client A. Record only a genuine approval. |
| Three members and responsibilities | **Roles recorded** | [Formal roster and contribution register](06-Project-Management/Team-and-Contributions.md), [task ownership](06-Project-Management/RACI.md). Students enter IDs, course section and individual evidence. |
| Two separate GitHub repositories | **Prepared locally; remote verification pending** | The App and Docs Git repositories are independent. The lead must secure access under the requested owner, populate both destinations and confirm instructor access. [Deployment guide](06-Project-Management/Deployment.md) |
| SRS, ERD, wireframes and user manual | **Present** | [SRS](02-SRS/SRS.md), [ERD](03-Design/ERD.md), [dictionary](03-Design/Data-Dictionary.md), [wireframes](03-Design/Wireframes/index.html), [operator handbook](05-User-Manual/User-Manual.md). |
| Solution and clean source | **Verified locally** | App contains the SLNX solution, .NET Framework 4.7.2 C# project, four SQL sources and Inno project. Release builds with zero warnings and errors. [Build summary](04-Testing/Evidence/Release-build.txt) |
| Three client requirements and role workflow | **Verified on development host** | Actual WinForms selections filtered all five request statuses and all three brand catalogs. Posted sales immediately updated stock and movements and protected reserved quantities. [46 checks on v1.0.0](04-Testing/Evidence/Workflow-Release.txt) |
| Automatic integrated database | **Verified on the development host** | [Create-only tests and clean-VM procedure](04-Testing/Create-Only-Setup.md). All existing catalogs are skipped. |
| Single-click installer, uninstall and reinstall | **Verified on the development host** | Three installs and two uninstalls passed on v1.0.1 with a retained test record. [Current evidence](04-Testing/Create-Only-Setup.md) |
| GitHub Releases installer and checksum | **Published by team; not independently rechecked** | Installer, matching SHA-256 and matching release notes are available in the local App `dist/` directory. The team reports publication under the new App owner URL. Download verification remains to be recorded. |
| Clean machine and independent QA | **TO VERIFY** | [Test plan](04-Testing/Test-Plan.md), [case register](04-Testing/Test-Cases.md) and [blank QA report](04-Testing/Test-Report.md). The recorded workstation already had LocalDB. |
| Exception handling, traceability and demonstration | **Implemented; happy path exercised** | Startup and silent-mode errors log under `%LocalAppData%\SolemateKicks\setup.log`. [Engineering evidence](04-Testing/Engineering-Verification.md), [SRS traceability](02-SRS/SRS.md), [five-minute demo](05-User-Manual/Demo.md). |

The installer publisher is **Solemate Kicks Student Project**. The source rights holders still need to choose distribution terms. The packaged default is one LocalDB catalog per Windows profile. Confirm the real deployment arrangement with the owner during sign-off.
