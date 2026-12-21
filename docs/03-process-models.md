# Deliverable 3: Process Models

[← Back to overview](../README.md)

These logical process models show how data moves through the proposed system: its external entities, its processes and its data stores. *The diagrams are redrawn from the team's originals with client details removed.*

## Context diagram

```mermaid
flowchart LR
    C[Wholesale Customer]
    INV[Inventory System]
    ACC[Accounting Department]
    MGR[Wholesale Manager / Staff]
    S((Wholesale Operations and<br/>Customer Records System))

    C -- "Business name, customer type,<br/>order request, payment method" --> S
    S -- "Order confirmation, invoice, receipt" --> C
    S -- "Product name and quantity" --> INV
    INV -- "Inventory status" --> S
    S -- "Invoice due date, payment status" --> ACC
    ACC -- "Payment records" --> S
    S -- "Account, delivery and payment reports" --> MGR
    MGR -- "Account and delivery updates" --> S
```

## Level 0 data flow diagram

```mermaid
flowchart LR
    C1[Customer]
    INV[Inventory System]
    ACC[Accounting Department]
    MGR[Wholesale Operations Manager]
    STF[Staff]

    P1([1.0 Manage Customer Accounts])
    P2([2.0 Record Wholesale Order])
    P3([3.0 Generate Invoice])
    P4([4.0 Record Payment and Generate Receipt])
    P5([5.0 Manage Delivery and Disputes])

    D1[(D1 Customer)]
    D2[(D2 Product)]
    D3[(D3 Wholesale Order)]
    D4[(D4 Invoice)]
    D5[(D5 Payment)]
    D6[(D6 Delivery)]
    D7[(D7 Receipt)]
    D8[(D8 Customer Notes / Disputes)]

    C1 -- Customer information --> P1
    P1 -- Customer account record --> D1
    C1 -- Wholesale order request --> P2
    D2 -- Product information --> P2
    P2 -- Wholesale order record --> D3
    P2 -- Order information --> INV
    D1 -- Customer account information --> P3
    D3 -- Order details --> P3
    D2 -- Product pricing --> P3
    P3 -- Invoice --> C1
    P3 -- Invoice record --> D4
    C1 -- Payment information --> P4
    P4 -- Payment record --> D5
    P4 -- Receipt record --> D7
    P4 -- Payment verification --> ACC
    P4 -- Customer receipts --> P1
    D5 -- Payment confirmation --> P5
    MGR -- Delivery management information --> P5
    STF -- Delivery status --> P5
    P5 -- Delivery record --> D6
    P5 -- Dispute record --> D8
```

## Data dictionary (sample of 10 elements)

All example values are made up.

| # | Name | Type | Description | Example | Constraints |
|---|---|---|---|---|---|
| 1 | Wholesale Customer | Entity | An external store or distributor that places orders | BusinessName: 'Harbor Market', CustomerType: 'Wholesaler' | BusinessName VARCHAR(100), ContactName VARCHAR(100), CustomerType CHAR(15) |
| 2 | Wholesale Operations Manager | Entity | Internal staff member who manages accounts, approves invoices and monitors operations | Name: 'J. Doe', Role: 'Manager' | StaffName VARCHAR(100), Role VARCHAR(50), Email VARCHAR(100) |
| 3 | Delivery Driver | Entity | Employee who delivers orders to store locations | VehicleID: 'TRK-04', Route: 'East Route' | DriverName VARCHAR(100), VehicleID VARCHAR(20), Route VARCHAR(100) |
| 4 | D1: Customer | Data store | All customer account records, including multi-location relationships | CustomerID: 1042, CustomerType: 'Wholesale' | CustomerID INT (PK), BusinessName VARCHAR(100), Address VARCHAR(200), CustomerType CHAR(15), IsActive BOOLEAN |
| 5 | D3: Wholesale Order | Data store | All order records: products, quantities and delivery schedule | OrderID: 5021, CustomerID: 1042, Products: [{ProductID: 3, Qty: 50}] | OrderID INT (PK), CustomerID INT (FK), OrderDate DATE, Status VARCHAR(20), DeliveryDate DATE |
| 6 | D4: Invoice | Data store | Generated invoices linking orders to customers, with payment status | InvoiceID: INV0101, Total: 400.00, Status: Unpaid | InvoiceID VARCHAR(15) (PK), CustomerID INT (FK), Total CURRENCY, PaymentStatus VARCHAR(20), DueDate DATE |
| 7 | Order Request | Data flow | Data a customer sends when placing an order | CustomerID: 1042, ProductList: [Product A ×50, Product B ×50] | CustomerID INT, ProductID INT, Quantity INT, RequestedDate DATE |
| 8 | Invoice | Data flow | The completed invoice sent to the customer | InvoiceNum: INV0101, Total: $400, Due: On receipt | InvoiceNum VARCHAR(15), InvoiceDate DATE, LineItems MEMO, TotalAmount CURRENCY, DueDate VARCHAR(30) |
| 9 | Delivery Confirmation | Data flow | Confirmation from the driver that an order was delivered | OrderID: 5021, DriverID: 7, Status: 'Complete' | OrderID INT (FK), DeliveryDate DATE, DriverID INT (FK), ReceivedBy VARCHAR(100), Status CHAR(10) |
| 10 | Balance Report | Data flow | Report of outstanding balances across all accounts | CustomerID: 1042, Outstanding: $400 | ReportDate DATE, CustomerID INT, OutstandingBalance CURRENCY, LastOrderDate DATE, DaysPastDue INT |
