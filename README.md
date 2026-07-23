# 🏢 Facility Operations Platform (FOP)

> Centralized internal service request management for small and medium-sized enterprises.

---

## 📖 Overview

**Facility Operations Platform (FOP)** is a centralized, web-based system designed to replace the fragmented, informal way small and medium-sized enterprises (SMEs) currently handle internal service requests — WhatsApp messages, scattered emails, verbal phone calls, and shared Excel sheets.

### The Problem

In most SMEs, requests for internal operational support (IT, Maintenance, Cleaning, Electrical, Security, Furniture) are routed informally, which means:

- Requests get lost or forgotten in chat threads.
- There is no visibility into who is handling what, or its current status.
- Supervisors assign work manually with no record of workload distribution.
- Management has no dashboard or report to evaluate operational performance.
- Recurring issues (e.g. a chronically faulty AC unit) can't be tracked historically.
- Employees repeatedly follow up on the same request across multiple channels.

### The Solution

FOP consolidates every internal service request into a single, structured workflow:

```
Employee submits request → Supervisor reviews & assigns → Technician resolves → Manager monitors & reports
```

### Who Is It For

FOP targets organizations with **50–1,000 employees** across one or more facilities — companies for whom an enterprise-grade Computerized Maintenance Management System (CMMS) is too costly or complex, but informal tools (chat, spreadsheets, email) are no longer sufficient.

Five primary user groups are served: **Employees**, **Technicians**, **Supervisors**, **Operations Managers**, and **System Administrators**.

### Main Objectives

- Centralize all internal service requests into a single platform.
- Reduce average request resolution time.
- Provide managers with real-time operational visibility.
- Establish clear accountability for every request from creation to closure.
- Build a scalable foundation that can later support AI-assisted routing and mobile access.

> ⚠️ **Current Phase Note:** This repository currently covers the **software engineering documentation, UI/UX design, Jira planning, and frontend prototype phase** of FOP. Backend implementation, API design, and database architecture are intentionally out of scope for this phase and will be addressed in a future engineering phase.

---

## ✨ Features

### 📝 Request Creation & Tracking
- Submit a service request with category, description, location, and priority.
- Attach photos to a request to clarify the issue.
- View real-time status of personal requests (Submitted, Assigned, In Progress, Completed, Blocked).
- View a searchable history of past requests.

### 🗂️ Assignment & Triage
- Shared queue of all unassigned requests for Supervisors.
- Assign a request to a specific technician.
- Reassign or escalate a request when needed.

### 🔧 Technician Task Execution
- Personal, priority-sorted task list for each technician.
- Update request status (In Progress, Completed, Blocked).
- Add resolution notes when closing a request.

### 📊 Reporting & Dashboards
- Organization-wide dashboards for Operations Managers.
- Filter reports by date range and department/category.
- Export reports for a given date range.

### 👤 User & System Administration
- Create and manage user accounts.
- Assign roles and permissions.
- Configure request categories to match an organization's real departments.

### 🔔 Notifications & Communication
- In-app notifications when a request's status changes.
- Search and filter requests by category, status, date, and location.

### 🔐 Roles & Permissions
Five distinct roles, each with scoped permissions: **Employee**, **Technician**, **Supervisor**, **Operations Manager**, **System Administrator**.

### ♿ Non-Functional Highlights
- Fully responsive across desktop, tablet, and mobile breakpoints.
- WCAG 2.1 AA accessibility guidelines for color contrast and keyboard navigation.
- Cross-browser support: latest versions of Chrome, Firefox, Edge, and Safari.
- Core screens load and become interactive within 2 seconds on standard broadband.
- Consistent design system across all screens and components.

---

## 📸 Screenshots

> Screenshots will be added later. Visual mockups are currently maintained in a linked Figma design file (not included in this repository).

<!--
![Login](images/login.png)
![Dashboard](images/dashboard.png)
![Create Request](images/create-request.png)
![Request Details](images/request-details.png)
![Reports](images/reports.png)
-->

---

## 🎬 Demo

- **Live Demo:** TODO — not yet deployed (prototype phase, no production deployment in current scope).
- **Video Demo:** TODO — not yet available.

---

## 🏗️ Project Architecture

FOP's current phase is a **frontend-only React single-page application** using **static/mock data**. There is no live backend, API, or database in this phase — all data is sourced from local mock JSON structured to mirror the shape of a future real API response, so that swapping in real API calls later requires minimal refactoring.

| Layer | Status in This Phase |
|---|---|
| Frontend (React SPA) | ✅ In scope — fully designed and prototyped |
| Backend / business logic | ⛔ Out of scope — planned for a future phase |
| REST/API layer | ⛔ Out of scope — planned for a future phase |
| Database / ERD | ⛔ Out of scope — planned for a future phase |
| Machine learning pipeline | ⛔ Not applicable to this project |
| Third-party integrations (ERP, email/SMS gateways) | ⛔ Out of scope for this phase |

```mermaid
graph TD
    A[Employee] --> B[FOP Frontend - React SPA]
    C[Technician] --> B
    D[Supervisor] --> B
    E[Operations Manager] --> B
    F[System Administrator] --> B

    B --> G[Mock Data Layer - Static JSON]
    B -.future phase.-> H[Backend API]
    H -.future phase.-> I[(Database)]
```

### Frontend Folder Structure

```
fop-frontend/
├─ public/
├─ src/
│ ├─ assets/            # icons, images, illustrations
│ ├─ components/        # reusable UI building blocks
│ │  ├─ common/         # Button, Input, Modal, Badge, Table
│ │  └─ layout/         # Sidebar, TopNav, PageContainer
│ ├─ pages/             # one folder per screen
│ │  ├─ Login/
│ │  ├─ Dashboard/
│ │  ├─ Requests/
│ │  ├─ Assets/
│ │  ├─ Reports/
│ │  └─ Admin/
│ ├─ routes/            # route definitions and route guards
│ ├─ state/             # global state (contexts/stores)
│ ├─ hooks/             # shared custom hooks
│ ├─ styles/            # design tokens, global styles
│ └─ mock-data/         # static JSON used by the prototype
└─ package.json
```

### Routing

| Route Group | Example Paths | Access |
|---|---|---|
| Public | `/login` | Unauthenticated |
| General | `/dashboard`, `/requests`, `/requests/:id`, `/notifications`, `/profile` | Any authenticated role |
| Supervisor | `/requests/queue` | Supervisor, Operations Manager |
| Manager | `/reports` | Operations Manager, System Administrator |
| Admin | `/admin/users`, `/admin/settings` | System Administrator |

### State Management (High-Level)

- **Session/auth state** (current user, role) held in a global context available to all routes.
- **Request data** sourced from local mock data, mimicking the shape of a future API response.
- **UI state** (modals, filters, toasts) kept local to the owning component to avoid unnecessary global complexity.

### Responsive Breakpoints

| Breakpoint | Target Devices | Layout Behavior |
|---|---|---|
| ≥ 1200px | Desktop | Full sidebar, multi-column dashboard, full-width data tables |
| 768–1199px | Tablet | Collapsible sidebar, dashboard cards reflow to two columns |
| < 768px | Mobile | Bottom navigation bar, single-column layout, tables convert to stacked cards |

---

## 🖥️ Core Screens

| Screen | Purpose |
|---|---|
| **Login** | Authenticate the user and route to the correct role-based landing page. |
| **Dashboard** | Role-aware landing page summarizing what matters most to the logged-in user. |
| **Create Request** | Let an Employee submit a new service request with category, description, location, priority, and photos. |
| **Request Details** | Show the complete lifecycle of a single request — timeline, metadata, technician, notes, comments. |
| **My Requests** | Personal, filterable list of an Employee's or Technician's requests/tasks. |
| **Assets** | Reference list of facility assets (equipment, rooms, furniture) linkable to requests. |
| **Notifications** | Centralized in-app alerts about status changes and assignments. |
| **Reports** | Analytical dashboards for Operations Managers (KPIs, category/status charts, export). |
| **User Management** | Account, role, and permission management for System Administrators. |
| **Profile** | View/update personal account information and password. |
| **Settings** | Configure system-wide preferences: categories, notification defaults, display options. |

---

## 👥 User Personas

| Persona | Role | Primary Goal |
|---|---|---|
| "The Requester" | Employee | Get issues resolved quickly with minimal effort |
| "The Resolver" | Technician | See a clear, prioritized task list without duplicate/conflicting assignments |
| "The Coordinator" | Supervisor | Balance workload fairly; ensure no request is left unassigned |
| "The Overseer" | Operations Manager | Understand operational health at a glance for data-informed decisions |
| "The Gatekeeper" | System Administrator | Keep the system secure and correctly configured |

---

## 📋 Requirements Summary

### Business & Product Requirements

- Support six request categories: IT Support, Maintenance, Cleaning, Electrical, Security, Furniture.
- Provide distinct capabilities for five roles: Employee, Technician, Supervisor, Operations Manager, System Administrator.
- Allow any employee to submit a request in under one minute.
- Give supervisors a single queue to triage and assign incoming requests.
- Give managers a dashboard summarizing request volume, status, and performance.

### Functional Requirements (Highlights, MoSCoW Priority)

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Employees can create a service request with category, description, location, priority | Must |
| FR-03 | Employees can view real-time status of their own requests | Must |
| FR-04 | Supervisors can view all unassigned requests in a shared queue | Must |
| FR-05 | Supervisors can assign a request to a specific technician | Must |
| FR-07 | Technicians can view a personal task list sorted by priority | Must |
| FR-08 | Technicians can update request status | Must |
| FR-10 | Operations Managers can view org-wide dashboards and reports | Must |
| FR-12 | System Administrators can manage user accounts, roles, and permissions | Must |
| FR-13 | Users receive in-app notifications on status change | Should |
| FR-14 | All users can search/filter requests by category, status, date, location | Should |
| FR-11 | Operations Managers can export reports for a date range | Could |

Full functional and non-functional requirements, business rules, assumptions, and constraints are documented in the [engineering documentation](#-additional-documentation).

### Business Rules

- A request cannot be marked **Completed** unless it has been assigned to a technician.
- Only **Supervisors** and **Operations Managers** can reassign a request after initial assignment.
- Every request must belong to exactly one of the six defined categories.
- **System Administrators** are the only role permitted to deactivate a user account.

---

## 🧭 Agile Planning (Jira)

The backlog is structured hierarchically: **Epic → Story → Task → Sub-task**, with 6 Epics mapping directly to the documented user stories (US-01 through US-20).

| Epic | Stories | Backlog Status |
|---|---|---|
| Epic 1 — Request Creation & Tracking | US-01 to US-04 | Groomed, ready for sprint |
| Epic 2 — Request Assignment & Triage | US-05 to US-08 | Groomed, ready for sprint |
| Epic 3 — Technician Task Execution | US-09 to US-12 | Groomed, ready for sprint |
| Epic 4 — Reporting & Dashboards | US-13 to US-15 | Groomed, in backlog |
| Epic 5 — User & System Administration | US-16 to US-18 | Groomed, in backlog |
| Epic 6 — Notifications & Communication | US-19 to US-20 | Groomed, in backlog |

### Sprint Plan (2-week sprints)

| Sprint | Focus | Key Deliverables |
|---|---|---|
| Sprint 1 | Foundations & Design System | Design tokens, component library skeleton, Login & Dashboard shells |
| Sprint 2 | Epic 1 — Request Creation & Tracking | Create Request flow, My Requests list, request detail view |
| Sprint 3 | Epic 2 — Assignment & Triage | Supervisor queue, assignment modal, reassignment flow |
| Sprint 4 | Epic 3 — Technician Task Execution | Task list, status update controls, resolution notes |
| Sprint 5 | Epic 4 & 5 — Reporting and Administration | Manager dashboard, reports view, user management screen |
| Sprint 6 | Epic 6, polish & hardening | Notifications, search/filter, responsive & accessibility pass |

### Workflow

```
Backlog → To Do → In Progress → Review → Testing → Done
```

An issue can only move to **Done** after passing **Testing**. Defects found in Testing move the issue back to **In Progress** rather than creating a duplicate ticket, preserving history.

---

## 🔀 Contributing & Git Workflow

### Branching Model

| Branch | Purpose |
|---|---|
| `main` | Always reflects the latest stable, reviewed, tested build. Protected — no direct commits. |
| `develop` | Integration branch where completed feature branches are merged before a release cut. |
| `feature/*` | One branch per Jira story/task, e.g. `feature/US-06-assign-request`. |
| `fix/*` | Bug fix branches, e.g. `fix/US-10-status-update-crash`. |

```
feature/US-06 → Pull Request → Code Review → develop → main (release)
```

### Commit Convention

Commits follow [Conventional Commits](https://www.conventionalcommits.org/): `<type>(<scope>): <description>`

| Type | Usage | Example |
|---|---|---|
| `feat` | New feature or screen | `feat(requests): add create-request form` |
| `fix` | Bug fix | `fix(dashboard): correct status count on load` |
| `style` | Styling/UI-only change | `style(sidebar): adjust spacing on tablet breakpoint` |
| `docs` | Documentation update | `docs(jira): update sprint 3 backlog notes` |
| `refactor` | Code change with no behavior change | `refactor(components): extract StatusBadge component` |

### Pull Requests

- All changes are merged via pull request into `develop` — direct pushes are disabled.
- Each PR links the related Jira story ID and includes a summary plus screenshots for UI changes.
- At least one team member must review and approve before merge.
- Automated checks (linting, build) must pass before merge is enabled.

### Merge Strategy & Versioning

- **Squash merging** is used for `feature/*` and `fix/*` branches into `develop`.
- `develop` is merged into `main` via a regular merge commit at each release milestone.
- The project follows **Semantic Versioning** (`MAJOR.MINOR.PATCH`). During the prototype phase, the **MINOR** version increments at the end of each sprint (e.g. `0.1.0 → 0.2.0`), reserving `1.0.0` for the first release covering the complete Must-priority scope.

---

## 🧪 Testing Strategy

Because this phase delivers a UI/frontend prototype without a live backend, testing focuses on **interface correctness, navigation integrity, and usability** rather than backend or data-layer testing.

| Area | What Is Verified |
|---|---|
| UI Testing | Every screen renders all components with correct states (default, loading, empty, error). |
| Navigation Testing | Every link, button, and route guard sends the user to the correct destination for their role. |
| Form Validation | Required fields, format checks, and error messages behave as specified. |
| Responsive Testing | Layouts adapt correctly at desktop, tablet, and mobile breakpoints. |
| Usability Testing | Representative users from each persona can complete their core task without assistance. |
| Browser Compatibility | Verified on the latest versions of Chrome, Firefox, Edge, and Safari. |

### Bug Reporting Process

```
Bug found in Testing → Logged as Jira issue → Linked to original story → Fixed on fix/* branch → Re-tested & closed
```

Every defect is logged with steps to reproduce, expected vs. actual behavior, affected browser/breakpoint, and a screenshot, and triaged by severity (Blocker, Major, Minor, Cosmetic).

---

## 🚀 Getting Started

> ⚠️ TODO — Installation, environment setup, and run instructions are not included in the source documentation. Once the frontend codebase is added to this repository, this section should include:
> - Prerequisites (Node.js version, package manager)
> - Installation steps (`git clone`, `npm install`)
> - Running the development server
> - Available scripts (build, test, lint)

---

## ⚠️ Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Limited team hours per week may compress the UI design or testing phases. | Prioritize Must-priority stories first; defer Could-priority stories to future iterations. |
| Design inconsistency across screens built by different contributors. | Enforce a shared component library and design tokens before page-level work begins. |
| Scope creep toward backend implementation before UI sign-off. | Keep the phase's scope boundary visible in every sprint review. |
| Reduced test coverage across all browser/breakpoint combinations due to time constraints. | Prioritize the testing checklist on Must-priority flows first. |

---

## 🔭 Roadmap / Future Enhancements

**Near-Term**
- 📱 **Mobile Application** — companion app for technicians to update requests from the field.
- 📧 **Email Notifications** — extend in-app alerts to email for users not actively logged in.

**Longer-Term**
- 🤖 **AI Features** — smart categorization of incoming requests and suggested technician assignment based on historical resolution data.
- 🔗 **ERP Integration** — connect FOP to existing enterprise resource planning systems for asset and budget data.
- 📈 **Analytics Improvements** — predictive maintenance insights derived from recurring request patterns.
- 🗄️ **Backend, API, and Database Layer** — the next engineering phase will build the backend services, database, and integrations required to move FOP from prototype to production.

---

## 📊 Competitive Positioning

| Category | Examples | Limitation for SMEs |
|---|---|---|
| Enterprise CMMS / Facility Suites | Large-scale CMMS platforms | High licensing cost, long implementation cycles, built for large enterprises |
| General-purpose helpdesk tools | IT-focused ticketing systems | Optimized for IT tickets only; poor fit for cross-department requests |
| Manual tools | WhatsApp, Email, Excel | No workflow enforcement, no reporting, no accountability, high risk of lost requests |

**FOP's advantages:** purpose-built for multi-department facility operations, lightweight and SME-priced, minimal-training role-based workflow, and a clear growth path toward mobile and AI-assisted routing.

---

## 📚 Additional Documentation

The full internal engineering documentation (business analysis, complete requirements, acceptance criteria, and detailed UI specifications) is maintained separately as:

> **Facility Operations Platform — Software Engineering Documentation, v1.0** *(Internal — Confidential)*

TODO: Link or embed this document (e.g. in a `/docs` folder) once the repository is populated with source code.

---

## 📄 License

TODO — specify a license (e.g. MIT, Apache 2.0) for this project.

---

## 🙌 Acknowledgments

Developed by the Software Engineering Team as part of a graduation project, structured for direct handoff into Jira, GitHub, and a production engineering phase.
