# Phase 7 final privacy and rubric audit

Audit date: 2026-12-05 (Asia/Manila)
Scope: the current `SolemateKicks-Docs` checkout and the active `SolemateKicks-App` source checkout under `SolemateKicks-Phase2`. The separate `SolemateKicks-App` folder at the workspace root is an obsolete checkout and is not the active source repository.

## Privacy review

The public documentation uses **Client A** and does not include the client's real name, address, phone, logo, or shop name. A targeted text scan of the current Docs and active App source found no client-name strings, direct contact values, `PC 316`, Campanilla, or the obsolete GitHub owner in the Docs repository. Schema fields and wireframe labels for supplier contact information are structural fields, not actual contact records. Seed email examples use the reserved `.invalid` domain.

| Finding | Location | Disposition |
|---|---|---|
| Earlier screenshot versions showed person-like sample account names. | `05-User-Manual/Screenshots/*.png` (eight screenshots) | Replaced with role-anonymized captures. Spot-checked login, cashier main, manager inventory and Head purchasing captures; compare all captures once more before submission. |
| The active App README linked to `raineexxx` and described the published release as upcoming. | `SolemateKicks-App/README.md` | Corrected to `anglyyy` and the already-published v1.0.0 release. The old owner is treated as obsolete. |
| A local old checkout still has the obsolete `raineexxx` remote. Its installer file matches the team-supplied digest, but it is not the authoritative source checkout. | Workspace-root `SolemateKicks-App` checkout | Do not push from this checkout. Use `SolemateKicks-Phase2/SolemateKicks-App`, whose `origin` is `anglyyy/SolemateKicks-App`. |
| Local Phase2 build output differs from the release digest. | Phase2 App `dist/SolemateKicks-Setup-v1.0.0.exe` | Its hash is `D37758F4C92E1DC462BA7CB6CDA8BF70D00F9BE987CFA93CF79723984A1E2BD9`. It must not be represented as the published installer. The local release copy in the obsolete checkout has the supplied published hash `993FF8DD389988EA901A98987A6390B38D609DC7B457FF79ADB5FC26E082294`. Verify a fresh download from GitHub before hand-in. |

The text scan cannot establish that every pixel, file property, GitHub release page, or binary resource is free of identifying information. Team members should visually review every image and confirm the downloaded Release file and checksum. This audit did not inspect private identity-mapping material.

## Rubric audit

| Requirement | Status | Evidence and exact remaining action |
|---|---|---|
| Track A, Client A, initial notes and client evidence | **Partly / BLOCKED** | Interview kit, initial notes and ready-to-send requirements/UAT requests are present. No actual client response or acceptance evidence is recorded. Obtain the client's real response and keep raw correspondence privately. Ask the instructor whether dated email/chat approval satisfies the evidence rule. |
| Exactly three students and formal roles | **Partly** | Roster and IDs are recorded in `README.md`; responsibility matrix and task ownership are present. Students must fill actual contribution/commit evidence and set real deadlines. |
| Separate App and Docs repositories | **Partly** | Docs `origin` and active App `origin` point to the `anglyyy` repositories. The team reports both are published. Confirm public or instructor access and record the repository URLs in the hand-in record. |
| SRS, ERD, wireframes and user manual | **Met for files present** | SRS, ERD and dictionary, Mermaid/source diagrams and SVGs, 31 HTML wireframes, manual and demo guide are present in Docs. Student review against the actual submitted build remains advisable. |
| App Visual Studio C# solution | **Met for source present** | Active App checkout contains the solution, project and four SQL scripts. The recorded Release build reports 0 warnings and 0 errors. |
| Database auto-creation and data preservation | **Partly** | Engineering evidence records create-only provisioning and repeat-run preservation on the development workstation. The documented workstation already had LocalDB; the rubric's clean Windows 10/11 test is still open. |
| Inno Setup single-click installer | **Partly** | Inno source/build inputs and installer lifecycle evidence are present. Development-host install/reinstall checks passed, but no clean-VM result is recorded. |
| Release v1.0.0 on GitHub Releases | **Partly / reported published** | The team reports the release and attached EXE/checksum. The local release copy matches the team-provided SHA-256 `993ff8dd389988ea901a98987a6390b38d609dc7b457ff79adb5fcb26e082294`. Fresh remote download, asset list and checksum verification are not recorded here. |
| Required workflow and role restrictions | **Partly** | Development-host checks cover role visibility, mixed line review, reserve without double-counting, shortage PR, budget/PO permissions, partial receipt, release idempotence, statuses, and sale protection. Independent QA has not filled the case register. Do not claim these checks establish clean-machine or client acceptance. |
| QA plan and executed report | **Partly** | 55 core cases and 3 supplemental cases are prepared. The Excel sheet contains the 55 core cases; supplemental cases are in a separate Markdown file. `Test-Report.md` remains blank. Execute all cases, record evidence, and reconcile the Excel/Markdown registers. |
| Client agreements and acceptance | **BLOCKED** | Forms are ready and marked pending. Get genuine client responses after requirements review and after the demo; do not sign or date on the client's behalf. |
| Final stranger-download test | **Missing / TO VERIFY** | From a clean Windows 10/11 VM with no SQL Server or Visual Studio, download the Release from `anglyyy`, verify the digest, install as a standard user, launch/log in, exercise the workflow, restart, and test uninstall/reinstall data retention. Capture OS/build, LocalDB state, logs and results in the QA report. |

## Exact outstanding actions

1. Run the clean-VM test from the actual GitHub Release asset and record the downloaded file's hash and all installer/database outcomes.
2. Execute cases 001–058, fill `Test-Report.md`, and attach evidence without client identifiers.
3. Ask Client A for genuine requirements feedback and post-demo acceptance; ask the instructor to confirm the allowed email/chat evidence format.
4. Complete contribution evidence and deadlines with the students' real work only.
5. Confirm instructor access to both repositories; verify a fresh Release download and attached checksum. Do not use the Phase2 candidate hash as the release hash.
6. Review each screenshot and the published binary/resources once more for identity leaks before hand-in.

No signature, test result, clean-VM result, or client approval has been fabricated in this audit.
