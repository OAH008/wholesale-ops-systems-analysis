# Deliverable 2: Requirements Determination

[← Back to overview](../README.md)

The team gathered requirements from two structured interviews and an analysis of a real invoice, then wrote **23 functional** and **13 non-functional** requirements and **3 use cases**.

---

## 1. Functional requirements (23)

### Process-oriented (13)
| ID | Requirement |
|---|---|
| FR-01 | The system shall allow manager-approved customers to order wholesale products, so that only authorized accounts can place orders. |
| FR-02 | The system shall generate an invoice after an order is submitted, itemizing products, quantities, prices and the total due. |
| FR-03 | The system shall allow staff to view orders before fulfillment, so that they can verify and correct orders before they are prepared for delivery. |
| FR-04 | The system shall record when a customer payment is received, so that outstanding and settled balances stay accurate. |
| FR-05 | The system shall record the payment method used (e.g. digital transfer, wire transfer, check). |
| FR-06 | The system shall allow staff to confirm that a delivery was completed and record it on the customer's account. |
| FR-07 | The system shall allow staff to check whether a client is a wholesaler or a distributor, so that the correct pricing tier and account type apply. |
| FR-08 | The system shall allow staff to set an item's price based on the price negotiated with that customer. |
| FR-09 | The system shall track payment plans such as monthly installments or payment after the product sells. |
| FR-10 | The system shall track customers who have not ordered within a set period, so that staff can follow up on accounts that may be inactive. |
| FR-11 | The system shall record payment, delivery and product disputes and track how each is resolved. |
| FR-12 | The system shall track outstanding balances by account, including days outstanding and whether an account should be escalated. |
| FR-13 | The system shall generate on-demand reports of customer history, invoice status, payment status and delivery status, and store them for later reference. |

### Information-oriented (10)
| ID | The system shall store… |
|---|---|
| FR-14 | Customer information: business name, address, contact person, phone, email and customer type |
| FR-15 | Location information: location name, address, owner and the customer account it belongs to |
| FR-16 | Product information: name, case quantity, unit price and case price |
| FR-17 | Invoice information: number, date, customer, products, quantities, prices, total due and payment status |
| FR-18 | Delivery status: requested, scheduled and completed delivery dates |
| FR-19 | Payment information: method, amount, date and remaining balance |
| FR-20 | Delivery information: route, staff, time and confirmation |
| FR-21 | Custom pricing negotiated with a specific customer |
| FR-22 | Notes on disputes, the customer relationship, product authenticity concerns and account status |
| FR-23 | Reorder history, so that staff can see when an account goes inactive |

## 2. Non-functional requirements (13)

| Category | ID | Requirement |
|---|---|---|
| Operational | NFR-01 | Support both wholesaler and distributor customers. |
| | NFR-02 | Support multiple store locations under one customer account. |
| | NFR-03 | Allow staff to access invoices at any time. |
| | NFR-04 | Be accessible to all authorized staff. |
| Performance | NFR-05 | Update fast enough to allow last-minute changes to orders and invoices. |
| | NFR-06 | Support the current number of accounts and scale as new accounts are added. |
| | NFR-07 | Retrieve customer, product and operations data promptly during peak use. |
| Security | NFR-08 | Allow access only to authorized users. |
| | NFR-09 | Protect customer, pricing and invoice records from unauthorized access. |
| | NFR-10 | Give each staff role its own level of access. |
| Cultural / political | NFR-11 | Support the business's personal, relationship-driven approach to sales. |
| | NFR-12 | Support product authenticity reports and records of each customer's authenticity status. |
| | NFR-13 | Be simple enough to fit into the current workflow without disruption. |

---

## 3. Stakeholder interviews

The team held two 30-minute video interviews with the Wholesale Operations Manager. Each used open-ended, closed-ended and probing follow-up questions.

| Interview | Approach | Purpose |
|---|---|---|
| 1 | **Top-down:** broad questions about the organization first, then specific processes | Understand how orders, deliveries and payments work today and which tools are used |
| 2 | **Bottom-up:** specific pain points first, then broader conclusions | Identify pain points, gaps and requirements for the new system |

**Sample questions**
- *(Open-ended)* Can you walk me through how a typical order works, from the moment a store reaches out to the moment it receives its products?
- *(Probing)* After a delivery is made, how do you confirm what was delivered and to which location? Is any record kept?
- *(Probing)* How do you currently know when an account has gone quiet or is overdue for a reorder?
- *(Closed-ended)* How many of your accounts have custom pricing arrangements?

**What we learned**
- The business is relationship-driven. Flexible payment arrangements are common, and the manager values long-term trust over short-term collections.
- Most larger accounts pay **after they sell the product**, so balances build up over several cycles.
- **Delivery confirmation is verbal.** No formal record is kept.
- **Pricing is negotiated per customer** and tracked from memory.
- **Inactive accounts are noticed only by gut feel.** Nothing flags them.
- Deliveries are grouped by region to save cost.

## 4. Artifact analysis: a real customer invoice

The team reviewed an invoice produced by the client's invoicing app to see which information is captured today.

| The invoice **includes** | The invoice **does not include** |
|---|---|
| Customer business name, address and phone | Customer type (wholesaler or distributor) |
| Seller contact details | Which store location the order is for |
| Invoice number, date, due date and balance | Account notes or balance history |
| Line items with quantity, unit price and total | Delivery details or confirmation |
| | Negotiated pricing |

---

## 5. Use cases

### UC-1: Record Wholesale Order
| | |
|---|---|
| **Actor** | Wholesale Operations Manager |
| **Priority** | High |
| **Trigger** | A customer submits a new order |
| **Preconditions** | System is available; the customer account is active and approved; the order is valid |
| **Normal course** | 1. Customer submits an order (product, quantity, store location, price) → 2. System receives the order → 3. System validates it → 4. System stores the order record → 5. System generates an order confirmation with an order number |
| **Postcondition** | The order is recorded and a confirmation is generated |
| **Exceptions** | System unavailable, so the order cannot be submitted · Invalid order details, so the user is asked to correct them · Database write fails, so the order is not stored and staff are notified |

### UC-2: Generate Store Invoice
| | |
|---|---|
| **Actor** | Wholesale Operations Manager |
| **Priority** | High |
| **Trigger** | An order is ready to invoice |
| **Preconditions** | Purchase details are entered; the customer account is valid |
| **Normal course** | 1. Customer purchases products → 2. Manager opens the invoice module → 3. System retrieves customer, order and product details → 4. System calculates charges and discounts → 5. Invoice is generated → 6. Manager reviews and approves it → 7. Invoice is sent to the customer and stored |
| **Postcondition** | The invoice is created, sent and stored |
| **Exceptions** | Missing customer details, so staff are asked to complete them · Product data can't be retrieved, so an error is shown · Generation fails, so staff are notified to retry · Invalid payment details, so the invoice can't be finalized |

### UC-3: Log Delivery Confirmation
| | |
|---|---|
| **Actor** | Wholesale Operations Manager |
| **Priority** | High |
| **Trigger** | Delivery staff report a completed delivery |
| **Preconditions** | An invoice was created and sent; the delivery has taken place |
| **Normal course** | 1. Delivery staff tell the manager the delivery is complete → 2. Manager opens the matching order → 3. Manager logs the delivery date, location and staff name → 4. System marks the order "Delivered" → 5. System stores the confirmation in the account history |
| **Postcondition** | The delivery is recorded and the account history is updated |
| **Exceptions** | Delivery not reported, so nothing can be logged · Order or account not found · Incorrect delivery details entered, so the record may be inaccurate |
