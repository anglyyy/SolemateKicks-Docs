# Phase 5 · System documentation

This documentation set uses the current course details, the supplied v1.0.0 App Release and the application's source/SQL for system facts. Client A details stay anonymous. Anything the client has not confirmed remains marked for confirmation.

## Software requirements specification

- [IEEE-style SRS](02-SRS/SRS.md) covers purpose, scope, actors, functional and nonfunctional requirements, use cases, business rules, role permissions, acceptance and traceability.
- [Source index](02-SRS/Source-Index.md) maps requirements to source files and line locations. The FR table also points to screens, procedures and test cases.
- [Process flows](02-SRS/Process-Flows/README.md) contains existing and proposed workflows and the use-case, activity and data-flow diagrams.

## Data and architecture

- [ERD](03-Design/ERD.md) explains declared SQL foreign keys, relationship cardinality and delete action. Its Mermaid source is [ERD.mmd](03-Design/ERD.mmd), with an SVG rendering.
- [Data dictionary](03-Design/Data-Dictionary.md) lists table columns, SQL types, nullability, keys, defaults and descriptions.
- [Architecture](03-Design/Architecture.md) records the Forms, service, LINQ to SQL, stored procedure and LocalDB layers.
- [Requisition states](03-Design/Requisition-States.md) explains the request status transitions.
- [Wireframe index](03-Design/Wireframes/index.html) links the 31 code-derived HTML screen and dialog wireframes. The screen-flow and process models are linked from [Process-Flows](02-SRS/Process-Flows/README.md).

## User guide

The [User Manual](05-User-Manual/User-Manual.md) includes installation, first launch, role walkthroughs, request-to-release tasks, troubleshooting, data location and screenshot placeholders. [Demo script](05-User-Manual/Demo.md) supports the classroom walkthrough. Images under Screenshots are captured from the real application with demonstration data.

The manual's release filename is SolemateKicks-Setup-v1.0.0.exe. The App Release reported by the team has SHA-256 993ff8dd389988ea901a98987a6390b38d609dc7b457ff79adb5fcb26e082294. Clean-VM results remain to be recorded.

## Evidence and remaining review

- [Test plan](04-Testing/Test-Plan.md), [55 test cases](04-Testing/Test-Cases.md), [execution workbook](04-Testing/Test-Cases.xlsx), and [test report](04-Testing/Test-Report.md).
- [Engineering verification](04-Testing/Engineering-Verification.md) contains observed development-host checks. Those results are not clean-VM results.
- Client interview and acceptance templates are in [Phase 4 records](01-Client/PHASE-4.md). They remain pending actual client replies.
- Obtain the instructor's confirmation that dated email or chat replies meet sign-off evidence requirements.
- Have the QA/Documentation Specialist compare SRS requirements, source links, screenshots and diagrams against the exact released source snapshot before final submission.
