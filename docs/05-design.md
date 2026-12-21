# Deliverable 5: Design (Structure Chart, Interface and Physical Models)

[← Back to overview](../README.md)

## Structure chart: Process 2.0, Record Wholesale Orders

Order processing was chosen because it touches almost every other part of the system: account validation, inventory checks and invoicing. It also maps directly to use case UC-1.

![Structure chart for Process 2.0](../images/structure-chart.png)

| Module | Responsibility |
|---|---|
| 2.1 Validate Customer | Retrieves the customer record (2.1.1) and checks whether the account is active (2.1.2). Returns an `AccountValid` flag, and the order proceeds only if it is set. |
| 2.2 Verify Product Availability | Looks up the product (2.2.1) and compares the quantity requested with stock (2.2.2). Returns a `StockOK` flag. |
| 2.3 Calculate Order Total | Gets the customer's negotiated price (2.3.1) and repeats the line-total calculation for each item (2.3.2). |
| 2.4 Record Order | Assigns an order number (2.4.1) and writes the order to the Orders and OrderItem tables (2.4.2). |
| 2.5 Generate Order Confirmation | Formats the confirmation (2.5.1) and emails it to the customer (2.5.2). |

---

## UI design standards

- **Consistent layout:** a fixed header, a left sidebar menu, and the main content on the right. The current section is highlighted in the menu.
- **Plain navigation labels:** for example "Orders", not "Order Management Module", so non-technical users can find things.
- **Color and type:** a dark blue header with medium blue buttons and links. Statuses use green (done), yellow (pending) and red (overdue or error). Text is Arial at 12 pt.
- **Forms:** required fields are marked with *, fixed choices use dropdowns, and dates use a date picker. Errors appear next to the field they relate to.
- **Tables:** a shaded header row, alternating row colors, right-aligned numbers, pagination and a record count.
- **Feedback:** success messages appear after an action, errors are shown at the field, and deletions or cancellations ask for confirmation.
- **Accessibility:** clean screens with good contrast and large click targets. The layout could be adapted for tablets.

---

## Interface prototypes

These are medium-fidelity wireframes. They aren't working software. *They are re-created here with made-up data to protect the client's privacy.*

### Customer dashboard
Summary cards plus a searchable account list. The **Last Order** column makes inactive accounts easy to spot (FR-10).

![Customer dashboard](../images/ui-1-dashboard.png)

### Order entry form
Choosing a customer fills in its type automatically, and you can pick a store location. Line totals are calculated as you go. Supports UC-1 and negotiated pricing (FR-08).

![Order entry form](../images/ui-2-order-entry.png)

### Invoice detail
Laid out like the invoices the client uses today, with buttons to print, email, record a payment or open a dispute. Supports UC-2.

![Invoice detail](../images/ui-3-invoice.png)

### Payment recording
Shows the invoice total, the amount paid and the balance before you enter a payment. Includes the payment method and payment plan (FR-04, FR-05, FR-09).

![Payment recording](../images/ui-4-payment.png)

### Delivery management
Delivery cards with color-coded status and a **Confirm Delivery** button. This replaces today's verbal confirmation. Supports UC-3.

![Delivery management](../images/ui-5-delivery.png)

---

## Physical Level 0 DFD: logical-to-physical mapping

The logical DFD was turned into a physical one using the Azure PaaS design from Deliverable 4. Customers connect through a web browser over HTTPS. Staff sign in through Microsoft Entra ID. Notifications, receipts and invoices go out by email.

| Logical element | Physical implementation |
|---|---|
| 1.0 Manage Customer Accounts | Azure App Service: `CustomerMgmt` |
| 2.0 Record Wholesale Order | Azure App Service: `OrderProcessing` |
| 3.0 Generate Invoice | Azure App Service: `InvoiceGen` |
| 4.0 Record Payment and Generate Receipt | Azure App Service: `PaymentRecording` |
| 5.0 Manage Delivery and Disputes | Azure App Service: `DeliveryMgmt` |
| D1 Customer | Azure SQL: `dbo.Customer` |
| D2 Product | Azure SQL: `dbo.Product` |
| D3 Wholesale Order | Azure SQL: `dbo.WholesaleOrder` |
| D4 Invoice | Azure SQL: `dbo.Invoice` |
| D5 Payment | Azure SQL: `dbo.Payment` |
| D6 Delivery | Azure SQL: `dbo.Delivery` |
| D7 Receipt | Azure SQL: `dbo.Receipt` |
| D8 Customer Notes / Disputes | Azure SQL: `dbo.Dispute` |
| Inventory System | External API |
