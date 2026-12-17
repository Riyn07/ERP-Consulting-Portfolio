![ERP Consulting System — project showcase](assets/banner.png)

# ERP Consulting System

A full-stack enterprise resource planning (ERP) application developed collaboratively from scratch for a consulting business. It brings commercial operations, project execution and resource logistics into a single internal workspace.

**Role:** Full-stack contributor · **Development:** Team project · **Source code:** Private

[Application screenshots](#application-screenshots) · [Technical overview](#technical-overview) · [My contributions](#my-contributions) · [Full gallery](GALLERY.md)

> This is a portfolio case study, not a distribution of the application. The original source code remains in a private company repository. The screenshots use fictional demonstration data; names, contact details, amounts and operational figures are not real business records. The application interface is in Spanish.

## Project overview

The system supports the progression from commercial proposals and accepted service engagements to project delivery and operational coordination. Project teams can organize tasks, plan deadlines and request the materials or spaces they need. Logistics staff can review demand, manage available resources, prepare purchases and track reservations. Administration tools provide role management and an activity history.

| Area | Capabilities |
| --- | --- |
| Commercial management | Company directory, proposals, recipients, budgets and accepted engagements |
| Project management | Project lifecycle, milestones, task planning, teams, departments and activity history |
| Logistics | Material and service requests, warehouse inventory, reservations, purchasing, returns and maintenance |
| Resource scheduling | Room and space requirements, reservation tracking and operational calendar |
| Administration | User and role administration, permission management and activity logs |
| Productivity | Global search, contextual forms, filters and light/dark appearance |

## Application screenshots

### Operations dashboard

![Operations dashboard with status indicators and calendar](assets/screenshots/dashboard-overview.webp)

Central overview of pending work, active projects, commercial activity and calendar events. All visible counts are demonstration figures.

### Project execution workspace

![Work center with projects, tasks and contextual details](assets/screenshots/work-center.webp)

A three-column work center makes it possible to review tasks, progress, priorities and related resource requirements without losing the project context.

| Project planning | Project overview |
| --- | --- |
| [![Timeline planning](assets/screenshots/project-planning.webp)](assets/screenshots/project-planning.webp) | [![Project detail](assets/screenshots/project-overview.webp)](assets/screenshots/project-overview.webp) |

### Commercial and logistics operations

| Commercial proposals | Logistics operations center |
| --- | --- |
| [![Commercial proposals in dark mode](assets/screenshots/dark-mode.webp)](assets/screenshots/dark-mode.webp) | [![Logistics operations dashboard](assets/screenshots/logistics-overview.webp)](assets/screenshots/logistics-overview.webp) |
| Proposal tracking, status, validity and pricing. | Operational queues for requests, purchases, deliveries and maintenance. |

| Inventory management | Contextual request form |
| --- | --- |
| [![Inventory and stock management](assets/screenshots/inventory-management.webp)](assets/screenshots/inventory-management.webp) | [![Logistics side panel](assets/screenshots/logistics-request-panel.webp)](assets/screenshots/logistics-request-panel.webp) |

### Search and access management

| Global search | Roles and permissions |
| --- | --- |
| [![Global search results](assets/screenshots/global-search.webp)](assets/screenshots/global-search.webp) | [![Roles and permissions administration](assets/screenshots/roles-permissions.webp)](assets/screenshots/roles-permissions.webp) |

**[Explore the complete screenshot gallery →](GALLERY.md)** — sign-in, CRM, proposal wizard, service engagements, project planning, resource reservations, purchasing, audit logs and more.

## Technical overview

| Layer | Technologies |
| --- | --- |
| Backend | PHP, Laravel |
| Frontend | Blade, JavaScript, HTML, CSS |
| Data | Relational SQL database |
| Testing | PHPUnit, Laravel feature tests |
| Collaboration | Git, GitHub, issues and pull requests |

![High-level conceptual application architecture](assets/architecture.png)

The diagram illustrates the functional separation of the application. It is intentionally high-level and does not disclose internal database schemas, infrastructure, routes or proprietary implementation details.

### Engineering focus

- **Business workflows:** coordinate commercial records, project tasks and resource requirements while preserving their relationships and state transitions.
- **Resource integrity:** distinguish physical stock, serviceable units and reserved availability; handle purchasing requirements and reservation conflicts.
- **Access control:** review role-specific visibility and server-side authorization, including access through navigation and direct requests.
- **Maintainability:** consolidate repeated UI patterns, simplify forms and improve consistency across operational screens.
- **Quality assurance:** use automated feature and regression tests to check workflows, validation and access restrictions.

## My contributions

As part of the development team, my work has focused on:

- Developing and refining logistics, inventory, purchasing and resource reservation workflows.
- Reviewing stock availability and room reservation conflict handling.
- Improving project navigation, reusable tables, filters, forms and contextual side panels.
- Improving the global search experience and reviewing role-based access boundaries.
- Writing and running automated tests, investigating regressions and resolving defects.
- Collaborating through Git branches, issues, code reviews and pull requests.

The application was built as a team project; the complete feature set is not presented as individual work.

## Source code and confidentiality

The original repository is private and is not included in this showcase. This repository contains only project presentation materials, demonstration screenshots and a conceptual architecture illustration. It does not grant access to the ERP application or its source code.

---

Portfolio by [riyn07](https://github.com/riyn07).
