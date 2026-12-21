# Deliverable 1: Systems Request

[← Back to overview](../README.md)

## Project sponsor
The client's **Wholesale Operations Manager**. This person runs the wholesale distribution operation and was the project's main contact.

## Business need
The wholesale operation has outgrown its tools. An invoicing app creates invoices and keeps basic customer records. Nothing covers the rest of the operation: delivery confirmations, balances carried across cycles, order attribution across multiple locations, and visibility into reorders. All of that is handled by phone, text and memory, and it gets harder to manage as the number of accounts grows.

## Business requirements
The new system should:
- Maintain wholesale account records
- Record customer orders
- Track delivery confirmations
- Record payments and balances
- Generate invoices by store location
- Identify inactive accounts

## Business value
**Tangible**
- Saves the time spent piecing together order and account information from memory and messages. A rough estimate is 5 to 7 hours a week across about 20 accounts.
- Lowers the risk that a missed payment goes unnoticed.
- Invoices by store location reduce distribution errors when a multi-location owner places one large order.

**Intangible**
- The manager can see the state of the whole business at a glance.
- It's easier to spot accounts that have gone quiet before they're lost.
- The business no longer depends on one person mentally tracking every account.

## Constraints
- There is no existing system for wholesale account and order management, so the system has to be built from scratch.
- It must be simple enough for one non-technical person to run without IT support.
- The operation couldn't be observed directly, so every requirement comes from interviews and artifacts.

## Assumptions
- The sponsor has authority to make decisions about the wholesale operation.
- The sponsor is willing to adopt a new digital workflow.
- The system only needs to support one main user at first.

## Project impact
| Area | Today | With the new system |
|---|---|---|
| Tools | Calls, texts, memory, invoicing app | One central system |
| Processes | Informal order intake and invoicing | Structured data entry |
| Roles | Manager tracks everything mentally | Manager logs orders and manages records in the system |

## Preliminary recommendation
A lightweight web-based system for wholesale accounts and orders, sized for a single operator but able to support more staff later. It targets four gaps: no order records, no delivery confirmation history, no payment and balance tracking, and no visibility into reorders.
