# Process models

The existing and proposed flows use physical PDF page numbers, with the cover counted as page 1. The three application models and the activity diagram follow the implementation. Each SVG is a zoomable render of its adjacent Mermaid source. The two analysis flowcharts also have standalone PNGs.

| Model | How to read it | Source |
|---|---|---|
| [Existing flow](Existing-Process.svg) · [PNG](Existing-Process.png) · [Mermaid](Existing-Process.mmd) | The cashier, owner, Head, Manager and supplier use Messenger, telephone and notebooks. The supplier return loop covers incorrect incoming goods. | System Analysis §§2.1–2.4, pp. 3–4 and Fig. 1, p. 5. |
| [Proposed flow](Proposed-Process.svg) · [PNG](Proposed-Process.png) · [Mermaid](Proposed-Process.mmd) | Historical proposal. The sufficiency decision separates immediate reservation from purchasing. The document proposes a printed slip and signed branch acknowledgment. | System Analysis §§3.1–3.4, pp. 6–7, Figs. 2–3, pp. 8–9, §3.6, p. 10. |
| [DFD level 0](DFD-Level-0.svg) · [Mermaid](DFD-Level-0.mmd) | The application boundary includes the local catalog. Supplier exchanges pass through staff entry, printable documents, or the user’s email application. | [SRS](../SRS.md) and [architecture](../../03-Design/Architecture.md). |
| [DFD level 1](DFD-Level-1.svg) · [Mermaid](DFD-Level-1.mmd) | A decomposition of the same boundary. Rounded shapes transform data, cylinders represent logical groups of tables, and arrows name the data moving between them. Physical goods are outside this data model. | [Physical schema](../../03-Design/ERD.md) and [procedure index](../Source-Index.md). |
| [Use cases](Use-Cases.svg) · [Mermaid](Use-Cases.mmd) | Links show which signed-in role can initiate a business use case. The Cashier also has read access to purchasing and delivery information. Role-specific write actions are shown separately. | [Role-annotated screens](../../03-Design/Wireframes/index.html) and [SRS](../SRS.md). |
| [Requisition to release activity](Requisition-Release-Activity.svg) · [Mermaid](Requisition-Release-Activity.mmd) | Implemented workflow. Reservations can be released in parts. When approved quantities remain unissued, the request stays Approved. The implemented handover is a digital release. | [Requisition state model](../../03-Design/Requisition-States.md), [purchase and delivery source index](../Source-Index.md). |

The three requirements stated in §1.3 of the analysis are stock updates on sale, request status tracking and organization of products by brand. The proposal’s supplier terms, price/history records and low-stock alert are recommendations pending client approval. Its declined best-seller, low-stock and sales-history reports are outside this workflow.
