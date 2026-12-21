# Deliverable 4: Data Model and Feasibility

[← Back to overview](../README.md)

## Entity relationship diagram (10 entities, 3NF)

The logical data model is in **third normal form (3NF)**. This reduces duplicate data and keeps it consistent. *Redrawn from the team's original. The Delivery entity's attributes come from the data dictionary, because the original diagram repeated the Product entity's fields there by mistake.*

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER ||--o{ INVOICE : receives
    CUSTOMER ||--o{ DISPUTE : submits
    CUSTOMER ||--o{ REPORT : "summarized in"
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "appears in"
    ORDER ||--|| INVOICE : generates
    ORDER ||--|| DELIVERY : requires
    ORDER ||--o{ DISPUTE : "subject of"
    INVOICE ||--|{ PAYMENT : "paid by"
    PAYMENT ||--|| RECEIPT : generates

    CUSTOMER {
        int CustomerID PK
        string BusinessName
        string Address
        string CustomerType
    }
    ORDER {
        int OrderID PK
        int CustomerID FK
        date OrderDate
        string Status
        date DeliveryDate
    }
    ORDER_ITEM {
        int OrderID PK, FK
        int ProductID PK, FK
        int Quantity
        decimal UnitPrice
    }
    PRODUCT {
        int ProductID PK
        string ProductName
        string Description
        decimal UnitPrice
        int StockQuantity
    }
    INVOICE {
        string InvoiceID PK
        int OrderID FK
        int CustomerID FK
        decimal Total
        string PaymentStatus
        date DueDate
    }
    PAYMENT {
        int PaymentID PK
        string InvoiceID FK
        date PaymentDate
        string PaymentMethod
        string PaymentStatus
    }
    RECEIPT {
        int ReceiptID PK
        int PaymentID FK
        date ReceiptDate
        string ReceiptNumber
        decimal AmountPaid
    }
    DELIVERY {
        int DeliveryID PK
        int OrderID FK
        date DeliveryDate
        int DriverID
        string ReceivedBy
        string Status
    }
    DISPUTE {
        int DisputeID PK
        int CustomerID FK
        int OrderID FK
        string Description
        string Status
        string Resolution
    }
    REPORT {
        int ReportID PK
        int CustomerID FK
        date ReportDate
        string Status
    }
```

**Assumptions**
- A customer places one or more orders.
- An order contains one or more order items, and each order item references one product.
- An order generates one invoice and requires one delivery.
- An invoice can receive one or more payments, and each payment generates one receipt.
- A customer makes zero or more disputes.
- A report summarizes a customer's account balances.

---

## Weighted feasibility matrix

Three options were scored from 1 to 5 on each criterion. Each score was multiplied by the criterion's weight, and the weights add up to 100.

| Criterion | Weight | Alt 1: Keep the manual process | Alt 2: Off-the-shelf wholesale software | Alt 3: Custom cloud system |
|---|---|---|---|---|
| **Technical** | | | | |
| Supports business requirements | 20 | 2 → 40 | 4 → 80 | 5 → 100 |
| Scalability | 10 | 2 → 20 | 4 → 40 | 5 → 50 |
| System integration | 10 | 2 → 20 | 4 → 40 | 5 → 50 |
| **Economic** | | | | |
| Initial implementation cost | 20 | 5 → 100 | 3 → 60 | 2 → 40 |
| Long-term operating cost | 10 | 2 → 20 | 3 → 30 | 5 → 50 |
| **Organizational** | | | | |
| Ease of adoption | 10 | 5 → 50 | 3 → 30 | 4 → 40 |
| Ease of use | 10 | 2 → 20 | 4 → 40 | 5 → 50 |
| Supports organizational goals | 10 | 2 → 20 | 4 → 40 | 5 → 50 |
| **Total (out of 500)** | **100** | **290** | **360** | **430** ✅ |

**Recommendation: Alternative 3, a custom cloud-based system.** It costs the most to build, but it fits the business's requirements, scales most easily and gives the most long-term value. The off-the-shelf tools we reviewed didn't fit the client's workflow (pay-after-sale terms, per-location attribution, negotiated pricing) closely enough to justify their cost.

---

## Cloud architecture

- **Provider:** Microsoft Azure. It offers managed services for business apps, strong security, and works with Microsoft 365.
- **Service model:** Platform as a Service (PaaS). Microsoft handles servers, patches and operating system updates, so a small business with no IT staff doesn't have to.
- **Deployment model:** public cloud, for easy scaling, automatic backups, high availability and remote access.

| Requirement | Azure service | Purpose |
|---|---|---|
| Customer management | Azure SQL Database | Stores customer records |
| Product management | Azure SQL Database | Stores products and pricing |
| Order processing | Azure App Service + Azure SQL Database | Hosts the web app and processes orders |
| Invoice management | Azure SQL Database | Stores invoices and billing data |
| Payment tracking | Azure SQL Database | Tracks customer payments |
| Delivery tracking | Azure SQL Database | Stores delivery records |
| Receipt storage | Azure Blob Storage | Stores electronic receipts and documents |
| Dispute management | Azure SQL Database | Stores disputes and resolutions |
| Backup and recovery | Azure Backup | Automated backups and disaster recovery |
| Reporting and dashboards | Power BI | Shows KPIs and business performance |
| User authentication | Microsoft Entra ID | Secure sign-in and role-based access control |
| Monitoring and alerts | Azure Monitor | Tracks performance, logs and health |
