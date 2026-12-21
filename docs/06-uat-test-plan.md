# User Acceptance Test (UAT) Plan

[← Back to overview](../README.md)

> **Note:** I wrote this plan after the course as a portfolio addition. It was not part of the team's graded deliverables, and the system was never built, so these tests have not been run. They show how the use cases and requirements would be checked before go-live.

## Scope
User acceptance tests for the three core workflows: recording an order (UC-1), generating an invoice (UC-2) and logging a delivery (UC-3). Each test is traced back to its use case and requirements.

## Approach
- **Testers:** the Wholesale Operations Manager (business owner) and one staff user
- **Environment:** a test copy of the system loaded with sample customers, products and orders. No real customer data.
- **Entry criteria:** all modules built and passing system testing; test data loaded; tester accounts created with the right roles
- **Exit criteria:** every high-priority case passes, and no critical or high defects remain open
- **Defect severity:** Critical (blocks a workflow) · High (wrong result, no workaround) · Medium (wrong result, workaround exists) · Low (cosmetic)

## Test data
| Item | Value |
|---|---|
| Active wholesaler | Harbor Market (CustomerID 1042), 2 store locations |
| Active distributor | Lakeside Foods Co. (CustomerID 1043), negotiated price for Product A |
| Inactive account | Riverside Grocers (CustomerID 1044), no orders in 120+ days |
| Products | Product A, Product B, Product C, all in stock |

## Test cases

| Test ID | Use case / requirement | Preconditions | Steps | Expected result | Pass/Fail |
|---|---|---|---|---|---|
| UAT-01 | UC-1 · FR-01 | Harbor Market is active and approved | 1. Open New Wholesale Order 2. Select Harbor Market and the "Main St" location 3. Add Product A ×50 4. Submit | Order saved with an order number; confirmation shown; order linked to the chosen location | ☐ |
| UAT-02 | UC-1 exception · FR-01 | Riverside Grocers is marked inactive | 1. Start a new order for Riverside Grocers 2. Submit | Order blocked; message says the account is not active | ☐ |
| UAT-03 | UC-1 exception | Logged in | 1. Start a new order 2. Leave quantity blank 3. Submit | Submission blocked; the quantity field is highlighted with an error | ☐ |
| UAT-04 | UC-1 · FR-07, FR-08 | Lakeside Foods has a negotiated price for Product A | 1. New order for Lakeside Foods 2. Add Product A ×20 | Customer type shows "Distributor"; the line uses the negotiated price, not the list price | ☐ |
| UAT-05 | UC-2 · FR-02 | Order from UAT-01 exists | 1. Open the order 2. Generate the invoice 3. Review and approve | Invoice shows products, quantities, prices and the correct total; status is "Pending"; saved to the account | ☐ |
| UAT-06 | UC-2 exception | A customer record is missing its address | 1. Generate an invoice for that customer's order | Invoice not finalized; message asks staff to complete the customer's details | ☐ |
| UAT-07 | FR-04, FR-05, FR-09 | Invoice from UAT-05 is unpaid | 1. Record Payment 2. Enter half the total, method "Check", plan "Monthly" 3. Save | Payment saved; balance shows the remaining half; invoice status "Partially Paid" | ☐ |
| UAT-08 | UC-3 · FR-06 | Order from UAT-01 is invoiced and "In Transit" | 1. Open Delivery Management 2. Confirm Delivery 3. Enter date, location and driver 4. Save | Order status "Delivered"; confirmation appears in the account history with date, location and driver | ☐ |
| UAT-09 | UC-3 exception | Logged in | 1. Search for a delivery with an order number that doesn't exist | "Order not found" message; nothing is saved | ☐ |
| UAT-10 | FR-10, FR-23 | Riverside Grocers has no orders in 120+ days | 1. Open the Customer Dashboard 2. Sort by Last Order | Riverside Grocers is flagged "Inactive" and listed among accounts needing follow-up | ☐ |

## Sign-off
| Role | Name | Decision | Date |
|---|---|---|---|
| Business owner (Wholesale Operations Manager) | | ☐ Accept ☐ Reject | |
| Business analyst | | ☐ Accept ☐ Reject | |
