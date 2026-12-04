# Requisition status transitions

[State diagram](Requisition-States.svg) · [Mermaid source](Requisition-States.mmd)

The dashboard filters by the five header statuses. Per-line decisions use Pending, Approved and Rejected. The separate purchasing and delivery status checks are listed under their own entities in the [data dictionary](Data-Dictionary.md). [src/SolemateKicksDB/Helper.cs:27](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/Helper.cs#L27) · [Database/01_Requisition.sql:68](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/01_Requisition.sql#L68)

| From | To | Actor and condition | Source |
|---|---|---|---|
| New | Pending | Create request | [Database/01_Requisition.sql:350](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/01_Requisition.sql#L350) |
| Pending | Pending | Requester revises pending request | [Database/01_Requisition.sql:755](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/01_Requisition.sql#L755) |
| Pending | Approved | Head approves one or more lines | [Database/01_Requisition.sql:648](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/01_Requisition.sql#L648) |
| Pending | Rejected | Head rejects all lines | [Database/01_Requisition.sql:648](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/01_Requisition.sql#L648) |
| Rejected | Pending | Requester revises and resubmits | [Database/01_Requisition.sql:755](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/01_Requisition.sql#L755) |
| Pending | Cancelled | Requester cancels | [Database/01_Requisition.sql:324](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/01_Requisition.sql#L324) |
| Rejected | Cancelled | Requester cancels | [Database/01_Requisition.sql:324](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/01_Requisition.sql#L324) |
| Approved | Approved | Partial release with approved pairs outstanding | [Database/04_Delivery.sql:725](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/04_Delivery.sql#L725) |
| Approved | Closed | All approved pairs issued | [Database/04_Delivery.sql:725](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/04_Delivery.sql#L725) |

Partial release reduces stock and increases IssuedQty for the selected approved request. Only approved lines count toward closure. The Manager’s release screen records the handover digitally. The shipped workflow has no signed issuance-slip record. [src/SolemateKicksDB/PurchasingForm.cs:514](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/src/SolemateKicksDB/PurchasingForm.cs#L514) · [Database/04_Delivery.sql:772](https://github.com/raineexxx/SolemateKicks-App/blob/v1.0.0/Database/04_Delivery.sql#L772)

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
