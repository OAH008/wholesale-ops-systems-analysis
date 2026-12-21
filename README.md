# Wholesale Operations & Customer Records System: Systems Analysis Case Study

Structured systems analysis and design for a small wholesale distributor. The client is not named here.
Capstone for **IS 436: Structured Systems Analysis & Design** at UMBC, Summer 2026, by a team of 8 students.

**My role:** Team Lead and Client Liaison

---

## The problem

The client sells wholesale to about 20 to 30 retail store accounts across the East Coast and Midwest. Invoices are made in an off-the-shelf invoicing app. Everything else is tracked by phone, text and memory:

- whether a delivery was completed
- balances that carry across delivery cycles (many stores pay after they sell the product)
- which store in a multi-location account an order was for
- which accounts have stopped reordering

That worked at a small size. As the business grows, it puts revenue and order accuracy at risk.

## What we found

Two structured interviews with the operations manager and an analysis of a real invoice (an *artifact analysis*) showed **3 core process gaps**:

1. **No delivery confirmation record.** Drivers report completed deliveries verbally.
2. **No running balance tracking** across delivery cycles and pay-after-sale arrangements.
3. **No order attribution by location** when one owner manages several stores.

## What we recommended

A **custom cloud-based system on Microsoft Azure (Platform as a Service)**, using Azure App Service, Azure SQL Database, Microsoft Entra ID for role-based access, and Power BI for reporting. It scored **430 of 500** in a weighted feasibility matrix. The other options were an off-the-shelf package (360) and keeping the current manual process (290).

## Deliverables

| # | Document | What it contains |
|---|---|---|
| 1 | [Systems Request](docs/01-systems-request.md) | Business need, requirements, value, constraints, assumptions |
| 2 | [Requirements Determination](docs/02-requirements.md) | 23 functional and 13 non-functional requirements, interview approach, artifact analysis, 3 use cases |
| 3 | [Process Models](docs/03-process-models.md) | Context diagram, Level 0 DFD, data dictionary |
| 4 | [Data Model and Feasibility](docs/04-data-model-and-feasibility.md) | 10-entity ERD in third normal form (3NF), weighted feasibility matrix, cloud architecture |
| 5 | [Design](docs/05-design.md) | Structure chart, UI design standards, 5 screen prototypes, physical DFD |
| + | [UAT Test Plan](docs/06-uat-test-plan.md) | 10 user acceptance test cases traced to the use cases *(written after the course as a portfolio addition)* |

## My contributions

- Led the 8-person team across the 5 deliverables and served as the client's main contact
- Led Deliverable 1, the systems request
- Co-ran both structured stakeholder interviews (one top-down, one bottom-up)
- Wrote the UAT test plan in this repository after the course

The requirements, diagrams, data model and prototypes were built **with the team**, and other teammates led those deliverables.

## Skills demonstrated

Requirements elicitation · stakeholder interviews · artifact analysis · functional and non-functional requirements · use cases · data flow diagrams (context, Level 0, physical) · data dictionary · ERD and normalization (3NF) · structure charts · weighted feasibility analysis · cloud solution design (Azure PaaS) · UI prototyping · UAT test planning

**Tools:** Visio, Lucidchart (diagrams) · Figma (prototypes)

## Notes on this repository

- **Privacy:** the client, the people involved, customer names, products, pricing, addresses and specific locations are removed or replaced with generic terms. The UI screens are re-created with **made-up data**.
- **Redrawn diagrams:** the context diagram, Level 0 DFD and ERD are redrawn in Mermaid so they show no client details. The ERD's Delivery entity uses the attributes from the data dictionary, because the original diagram repeated the Product entity's fields there by mistake.
- **AI use:** as disclosed in the original report, some requirement wording and use case formatting was refined with AI tools.
