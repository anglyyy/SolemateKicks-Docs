# Physical entity–relationship model

[Scalable relationship diagram](ERD.svg) · [Mermaid source](ERD.mmd) · [Column dictionary and SQL checks](Data-Dictionary.md)

Each edge corresponds to a declared foreign key. Exactly one or zero-or-one at the parent end follows the child field’s nullability. A parent may have zero or more children. Solid Mermaid edges identify parents that participate in the child primary key. The SVG is the complete Mermaid render. Zoom into a table for its column types and key flags, or use the relationship lookup below.

## Declared relationships

| Child column | Parent column | Parents per child | Children per parent | Delete action |
|---|---|---|---|---|
| Products.BrandId | Brands.BrandId | 1 | 0–many | No action |
| Requisitions.RequestedById | AppUsers.UserId | 1 | 0–many | No action |
| Requisitions.ReviewedById | AppUsers.UserId | 0 or 1 | 0–many | No action |
| RequisitionItems.RequisitionId | Requisitions.RequisitionId | 1 | 0–many | Cascade |
| RequisitionItems.ProductId | Products.ProductId | 1 | 0–many | No action |
| Notifications.ToUserId | AppUsers.UserId | 0 or 1 | 0–many | No action |
| NotificationReads.NotificationId | Notifications.NotificationId | 1 | 0–many | Cascade |
| NotificationReads.UserId | AppUsers.UserId | 1 | 0–many | No action |
| StockMovements.ProductId | Products.ProductId | 1 | 0–many | No action |
| StockMovements.CreatedById | AppUsers.UserId | 0 or 1 | 0–many | No action |
| Sales.CashierId | AppUsers.UserId | 1 | 0–many | No action |
| SaleItems.SaleId | Sales.SaleId | 1 | 0–many | Cascade |
| SaleItems.ProductId | Products.ProductId | 1 | 0–many | No action |
| SupplierPrices.SupplierId | Suppliers.SupplierId | 1 | 0–many | No action |
| SupplierPrices.ProductId | Products.ProductId | 1 | 0–many | No action |
| PurchaseRequisitions.RequisitionId | Requisitions.RequisitionId | 1 | 0–many | No action |
| PurchaseRequisitions.ReviewedById | AppUsers.UserId | 0 or 1 | 0–many | No action |
| PurchaseRequisitionItems.PrId | PurchaseRequisitions.PrId | 1 | 0–many | Cascade |
| PurchaseRequisitionItems.ProductId | Products.ProductId | 1 | 0–many | No action |
| PurchaseOrders.RequisitionId | Requisitions.RequisitionId | 0 or 1 | 0–many | No action |
| PurchaseOrders.SupplierId | Suppliers.SupplierId | 0 or 1 | 0–many | No action |
| PurchaseOrders.CreatedById | AppUsers.UserId | 1 | 0–many | No action |
| PurchaseOrders.ReceivedById | AppUsers.UserId | 0 or 1 | 0–many | No action |
| PurchaseOrderItems.PurchaseOrderId | PurchaseOrders.PurchaseOrderId | 1 | 0–many | Cascade |
| PurchaseOrderItems.ProductId | Products.ProductId | 1 | 0–many | No action |
| Deliveries.RequisitionId | Requisitions.RequisitionId | 0 or 1 | 0–many | No action |
| Deliveries.CreatedById | AppUsers.UserId | 1 | 0–many | No action |
| DeliveryItems.DeliveryId | Deliveries.DeliveryId | 1 | 0–many | Cascade |
| DeliveryItems.ProductId | Products.ProductId | 1 | 0–many | No action |
| ReceivingReports.DeliveryId | Deliveries.DeliveryId | 1 | 0–many | No action |
| ReceivingReports.ReceivedById | AppUsers.UserId | 1 | 0–many | No action |
| ReceivingReportItems.ReportId | ReceivingReports.ReportId | 1 | 0–many | Cascade |
| ReceivingReportItems.ProductId | Products.ProductId | 1 | 0–many | No action |
| DeliveryDiscrepancies.DeliveryId | Deliveries.DeliveryId | 1 | 0–many | No action |
| DeliveryDiscrepancies.ProductId | Products.ProductId | 1 | 0–many | No action |
| DeliveryDiscrepancies.LoggedById | AppUsers.UserId | 0 or 1 | 0–many | No action |
| DeliveryFollowUps.DeliveryId | Deliveries.DeliveryId | 1 | 0–many | No action |
| DeliveryFollowUps.SentById | AppUsers.UserId | 0 or 1 | 0–many | No action |

## Application-level links

The following identifiers carry workflow relationships without a declared SQL foreign key.

| Field | Logical target |
|---|---|
| SupplierPrices.QuotedById | AppUsers.UserId |
| PurchaseRequisitionItems.RequisitionItemId, PurchaseOrderItems.RequisitionItemId | RequisitionItems.ItemId |
| PurchaseOrders.PrId, PurchaseOrders.ReviewedById | PurchaseRequisitions.PrId and AppUsers.UserId, respectively |
| Deliveries.PurchaseOrderId, Deliveries.PoRef, Deliveries.SupplierId | PurchaseOrders.PurchaseOrderId, PurchaseOrders.PoNo and Suppliers.SupplierId |
| ReceivingReportItems.ItemId, DeliveryDiscrepancies.ItemId | DeliveryItems.ItemId |

## Complete schema

```mermaid
erDiagram
    Brands {
        int BrandId PK "INT IDENTITY(1,1)"
        nvarchar BrandName UK "NVARCHAR(50)"
    }
    Products {
        int ProductId PK "INT IDENTITY(1,1)"
        int BrandId FK "INT"
        nvarchar Sku UK "NVARCHAR(30)"
        nvarchar ProductName "NVARCHAR(100)"
        int Size "INT"
        decimal Price "DECIMAL(10,2)"
        int StockQty "INT"
        int ReorderLevel "INT"
        int ReservedQty "INT"
    }
    AppUsers {
        int UserId PK "INT IDENTITY(1,1)"
        nvarchar Username UK "NVARCHAR(50)"
        nvarchar PasswordHash "NVARCHAR(200)"
        nvarchar FullName "NVARCHAR(100)"
        nvarchar Role "NVARCHAR(20)"
        nvarchar Branch "NVARCHAR(50)"
    }
    Requisitions {
        int RequisitionId PK "INT IDENTITY(1,1)"
        nvarchar RefNo UK "NVARCHAR(30)"
        int RequestedById FK "INT"
        nvarchar Branch "NVARCHAR(50)"
        datetime DateCreated "DATETIME"
        nvarchar Status "NVARCHAR(20)"
        nvarchar Remarks "NVARCHAR(200) nullable"
        int ReviewedById FK "INT nullable"
        datetime DateReviewed "DATETIME nullable"
        nvarchar RejectReason "NVARCHAR(200) nullable"
        nvarchar StockCheck "NVARCHAR(200) nullable"
    }
    RequisitionItems {
        int ItemId PK "INT IDENTITY(1,1)"
        int RequisitionId FK "INT"
        int ProductId FK "INT"
        int Quantity "INT"
        int ReservedQty "INT"
        int IssuedQty "INT"
        nvarchar ItemStatus "NVARCHAR(20)"
        nvarchar ItemRejectReason "NVARCHAR(200) nullable"
    }
    Notifications {
        int NotificationId PK "INT IDENTITY(1,1)"
        nvarchar ToRole "NVARCHAR(20) nullable"
        int ToUserId FK "INT nullable"
        nvarchar Message "NVARCHAR(300)"
        datetime CreatedOn "DATETIME"
    }
    NotificationReads {
        int NotificationId PK, FK "INT"
        int UserId PK, FK "INT"
    }
    StockMovements {
        int MovementId PK "INT IDENTITY(1,1)"
        int ProductId FK "INT"
        int QtyChange "INT"
        int StockAfter "INT"
        nvarchar Reason "NVARCHAR(100)"
        int CreatedById FK "INT nullable"
        datetime DateCreated "DATETIME"
    }
    Sales {
        int SaleId PK "INT IDENTITY(1,1)"
        nvarchar SaleNo UK "NVARCHAR(30)"
        int CashierId FK "INT"
        nvarchar Branch "NVARCHAR(50)"
        datetime DateCreated "DATETIME"
        decimal Total "DECIMAL(12,2)"
        nvarchar Remarks "NVARCHAR(200) nullable"
    }
    SaleItems {
        int ItemId PK "INT IDENTITY(1,1)"
        int SaleId FK "INT"
        int ProductId FK "INT"
        int Quantity "INT"
        decimal UnitPrice "DECIMAL(10,2)"
    }
    Suppliers {
        int SupplierId PK "INT IDENTITY(1,1)"
        nvarchar SupplierName UK "NVARCHAR(100)"
        nvarchar ContactPerson "NVARCHAR(100) nullable"
        nvarchar Phone "NVARCHAR(30) nullable"
        nvarchar Email "NVARCHAR(100) nullable"
        nvarchar Address "NVARCHAR(200)"
        bit IsActive "BIT"
        datetime DateCreated "DATETIME"
        nvarchar Country "NVARCHAR(50) nullable"
        nvarchar PaymentTerms "NVARCHAR(100) nullable"
        int LeadTimeDays "INT nullable"
    }
    SupplierPrices {
        int SupplierId PK, FK "INT"
        int ProductId PK, FK "INT"
        decimal UnitCost "DECIMAL(12,2)"
        datetime QuotedDate "DATETIME"
        int QuotedById "INT nullable"
    }
    PurchaseRequisitions {
        int PrId PK "INT IDENTITY(1,1)"
        nvarchar PrNo UK "NVARCHAR(30)"
        int RequisitionId FK "INT"
        nvarchar Status "NVARCHAR(20)"
        datetime DateCreated "DATETIME"
        int ReviewedById FK "INT nullable"
        datetime DateReviewed "DATETIME nullable"
        nvarchar ReviewNote "NVARCHAR(200) nullable"
    }
    PurchaseRequisitionItems {
        int Id PK "INT IDENTITY(1,1)"
        int PrId FK "INT"
        int RequisitionItemId "INT"
        int ProductId FK "INT"
        int RequestedQty "INT"
        int FreeQty "INT"
        int ShortQty "INT"
    }
    PurchaseOrders {
        int PurchaseOrderId PK "INT IDENTITY(1,1)"
        nvarchar PoNo UK "NVARCHAR(30)"
        int RequisitionId FK "INT nullable"
        nvarchar Supplier "NVARCHAR(100)"
        int SupplierId FK "INT nullable"
        int CreatedById FK "INT"
        datetime DateCreated "DATETIME"
        nvarchar Status "NVARCHAR(20)"
        datetime DateReceived "DATETIME nullable"
        int ReceivedById FK "INT nullable"
        nvarchar PaymentTerms "NVARCHAR(100) nullable"
        datetime DateSent "DATETIME nullable"
        date ExpectedDate "DATE nullable"
        int PrId "INT nullable"
        int ReviewedById "INT nullable"
        datetime DateReviewed "DATETIME nullable"
        nvarchar ReviewNote "NVARCHAR(200) nullable"
    }
    PurchaseOrderItems {
        int ItemId PK "INT IDENTITY(1,1)"
        int PurchaseOrderId FK "INT"
        int ProductId FK "INT"
        int Quantity "INT"
        decimal UnitCost "DECIMAL(12,2)"
        int RequisitionItemId "INT nullable"
    }
    Deliveries {
        int DeliveryId PK "INT IDENTITY(1,1)"
        nvarchar DeliveryRef UK "NVARCHAR(30)"
        nvarchar PoRef "NVARCHAR(30) nullable"
        nvarchar SupplierName "NVARCHAR(100)"
        int SupplierId "INT nullable"
        int PurchaseOrderId "INT nullable"
        int RequisitionId FK "INT nullable"
        date ExpectedDate "DATE nullable"
        nvarchar Status "NVARCHAR(20)"
        datetime DateCreated "DATETIME"
        int CreatedById FK "INT"
        datetime DateReceived "DATETIME nullable"
        nvarchar Remarks "NVARCHAR(200) nullable"
    }
    DeliveryItems {
        int ItemId PK "INT IDENTITY(1,1)"
        int DeliveryId FK "INT"
        int ProductId FK "INT"
        int OrderedQty "INT"
        int AcceptedQty "INT"
        int RejectedQty "INT"
        decimal UnitCost "DECIMAL(10,2) nullable"
        nvarchar Note "NVARCHAR(200) nullable"
    }
    ReceivingReports {
        int ReportId PK "INT IDENTITY(1,1)"
        nvarchar ReportRef UK "NVARCHAR(30)"
        int DeliveryId FK "INT"
        datetime DateReceived "DATETIME"
        int ReceivedById FK "INT"
        int TotalAccepted "INT"
        int TotalRejected "INT"
        nvarchar Remarks "NVARCHAR(200) nullable"
    }
    ReceivingReportItems {
        int Id PK "INT IDENTITY(1,1)"
        int ReportId FK "INT"
        int ItemId "INT"
        int ProductId FK "INT"
        int AcceptedQty "INT"
        int RejectedQty "INT"
        nvarchar Note "NVARCHAR(200) nullable"
    }
    DeliveryDiscrepancies {
        int DiscrepancyId PK "INT IDENTITY(1,1)"
        int DeliveryId FK "INT"
        int ItemId "INT"
        int ProductId FK "INT"
        nvarchar DiscrepancyType "NVARCHAR(20)"
        int Qty "INT"
        nvarchar Note "NVARCHAR(200) nullable"
        datetime DateLogged "DATETIME"
        int LoggedById FK "INT nullable"
    }
    DeliveryFollowUps {
        int FollowUpId PK "INT IDENTITY(1,1)"
        int DeliveryId FK "INT"
        nvarchar Kind "NVARCHAR(40)"
        nvarchar Summary "NVARCHAR(400)"
        int SentById FK "INT nullable"
        datetime DateSent "DATETIME"
    }
    SchemaVersion {
        int Version PK "INT"
        datetime2 AppliedUtc "DATETIME2"
    }
    Brands ||..o{ Products : "BrandId"
    AppUsers ||..o{ Requisitions : "RequestedById"
    AppUsers |o..o{ Requisitions : "ReviewedById"
    Requisitions ||..o{ RequisitionItems : "RequisitionId"
    Products ||..o{ RequisitionItems : "ProductId"
    AppUsers |o..o{ Notifications : "ToUserId"
    Notifications ||--o{ NotificationReads : "NotificationId"
    AppUsers ||--o{ NotificationReads : "UserId"
    Products ||..o{ StockMovements : "ProductId"
    AppUsers |o..o{ StockMovements : "CreatedById"
    AppUsers ||..o{ Sales : "CashierId"
    Sales ||..o{ SaleItems : "SaleId"
    Products ||..o{ SaleItems : "ProductId"
    Suppliers ||--o{ SupplierPrices : "SupplierId"
    Products ||--o{ SupplierPrices : "ProductId"
    Requisitions ||..o{ PurchaseRequisitions : "RequisitionId"
    AppUsers |o..o{ PurchaseRequisitions : "ReviewedById"
    PurchaseRequisitions ||..o{ PurchaseRequisitionItems : "PrId"
    Products ||..o{ PurchaseRequisitionItems : "ProductId"
    Requisitions |o..o{ PurchaseOrders : "RequisitionId"
    Suppliers |o..o{ PurchaseOrders : "SupplierId"
    AppUsers ||..o{ PurchaseOrders : "CreatedById"
    AppUsers |o..o{ PurchaseOrders : "ReceivedById"
    PurchaseOrders ||..o{ PurchaseOrderItems : "PurchaseOrderId"
    Products ||..o{ PurchaseOrderItems : "ProductId"
    Requisitions |o..o{ Deliveries : "RequisitionId"
    AppUsers ||..o{ Deliveries : "CreatedById"
    Deliveries ||..o{ DeliveryItems : "DeliveryId"
    Products ||..o{ DeliveryItems : "ProductId"
    Deliveries ||..o{ ReceivingReports : "DeliveryId"
    AppUsers ||..o{ ReceivingReports : "ReceivedById"
    ReceivingReports ||..o{ ReceivingReportItems : "ReportId"
    Products ||..o{ ReceivingReportItems : "ProductId"
    Deliveries ||..o{ DeliveryDiscrepancies : "DeliveryId"
    Products ||..o{ DeliveryDiscrepancies : "ProductId"
    AppUsers |o..o{ DeliveryDiscrepancies : "LoggedById"
    Deliveries ||..o{ DeliveryFollowUps : "DeliveryId"
    AppUsers |o..o{ DeliveryFollowUps : "SentById"
```
