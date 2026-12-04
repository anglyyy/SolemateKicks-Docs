# System design

| Artifact | Purpose |
|---|---|
| [ERD](ERD.md) · [scalable diagram](ERD.svg) | 22 domain tables and one engineering migration ledger. Includes 38 physical foreign keys and a separate list of application-level references. |
| [Data dictionary](Data-Dictionary.md) | All 169 columns with types, nullability, key membership, defaults, field meanings and table checks. |
| [Architecture and deployment](Architecture.md) | Installation identity, local startup, service and LINQ-to-SQL call paths, and transactional database operations. |
| [Requisition states](Requisition-States.md) | Header transitions, branch conditions and the corresponding SQL procedure. |
| [Wireframes](Wireframes/index.html) | Standalone browser-readable schematic for each of the 31 application forms and panels. Open the index locally to preview them. |
| [Process models](../02-SRS/Process-Flows/README.md) | Existing and proposed workflows, context/decomposed DFDs, role use cases and release activity. |

Source links target the application’s v1.0.0 tag. They activate after remote publication. The displayed paths and line numbers also work in a local checkout.

In GitHub’s file viewer, download or clone the docs and open the HTML index locally to view the wireframes. SVGs and Markdown are directly viewable in the repository.
