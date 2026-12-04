# Requisition status transitions

[State diagram](Requisition-States.svg) · [Mermaid source](Requisition-States.mmd)

The dashboard filters by the five header statuses. Per-line decisions use Pending, Approved and Rejected. The separate purchasing and delivery status checks are listed under their own entities in the [data dictionary](Data-Dictionary.md). [src/SolemateKicksDB/Helper.cs:27](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/src/SolemateKicksDB/Helper.cs#L27) · [Database/01_Requisition.sql:77](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/Database/01_Requisition.sql#L77)

| From | To | Actor and condition | Source |
|---|---|---|---|
| New | Pending | Create request | [Database/01_Requisition.sql:359](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/Database/01_Requisition.sql#L359) |
| Pending | Pending | Requester revises pending request | [Database/01_Requisition.sql:764](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/Database/01_Requisition.sql#L764) |
| Pending | Approved | Head approves one or more lines | [Database/01_Requisition.sql:657](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/Database/01_Requisition.sql#L657) |
| Pending | Rejected | Head rejects all lines | [Database/01_Requisition.sql:657](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/Database/01_Requisition.sql#L657) |
| Rejected | Pending | Requester revises and resubmits | [Database/01_Requisition.sql:764](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/Database/01_Requisition.sql#L764) |
| Pending | Cancelled | Requester cancels | [Database/01_Requisition.sql:333](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/Database/01_Requisition.sql#L333) |
| Rejected | Cancelled | Requester cancels | [Database/01_Requisition.sql:333](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/Database/01_Requisition.sql#L333) |
| Approved | Approved | Partial release with approved pairs outstanding | [Database/04_Delivery.sql:725](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/Database/04_Delivery.sql#L725) |
| Approved | Closed | All approved pairs issued | [Database/04_Delivery.sql:725](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/Database/04_Delivery.sql#L725) |

Partial release reduces stock and increases IssuedQty for the selected approved request. Only approved lines count toward closure. The Manager’s release screen records the handover digitally. The shipped workflow has no signed issuance-slip record. [src/SolemateKicksDB/PurchasingForm.cs:514](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/src/SolemateKicksDB/PurchasingForm.cs#L514) · [Database/04_Delivery.sql:772](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.1/Database/04_Delivery.sql#L772)

## Mermaid

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Pending: Create request
    Pending --> Pending: Requester revises pending request
    Pending --> Approved: Head approves one or more lines
    Pending --> Rejected: Head rejects all lines
    Rejected --> Pending: Requester revises and resubmits
    Pending --> Cancelled: Requester cancels
    Rejected --> Cancelled: Requester cancels
    Approved --> Approved: Partial release with approved pairs outstanding
    Approved --> Closed: All approved pairs issued
```
