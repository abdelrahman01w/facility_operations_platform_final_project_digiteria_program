# 🏢 Facility Operations Platform (FOP)

> A centralized platform for managing internal facility service requests — built for small and medium-sized organizations.


---

## 📖 Overview

**Facility Operations Platform (FOP)** replaces the fragmented, informal way organizations currently manage internal facility service requests — WhatsApp messages, phone calls, emails, and direct conversations — with a single, centralized, and traceable system.

### The Problem

When a facility issue occurs — a malfunctioning printer, a broken air conditioner, damaged furniture, an IT request — employees typically report it informally. Because these requests aren't managed through a centralized platform, organizations consistently face:

- Lost or untracked service requests.
- Delayed response and resolution times.
- Lack of ownership and accountability.
- Inconsistent request handling and approval workflows.
- Limited visibility into request status.
- No centralized reporting or operational analytics.
- Absence of measurable Key Performance Indicators (KPIs).
- Poor communication between employees, facility teams, and management.

These issues affect a wide range of organizational assets and services: IT equipment, office furniture, electrical systems, air conditioning, cleaning services, security requests, and general building maintenance. As an organization grows, the limitations of manual processes become increasingly costly.

### The Solution

FOP introduces a standardized digital workflow:

```
Employee submits a request → System creates a unique request
   → Supervisor reviews & assigns → Technician updates status during execution
   → Employee receives status updates → Manager monitors progress via dashboards
   → Request is completed and archived
```

### Who Is It For

FOP is designed for organizations that need a lightweight, easy-to-use alternative to expensive, complex enterprise facility/asset management suites. Five stakeholder roles are served: **Employee**, **Technician**, **Supervisor**, **Operations Manager**, and **System Administrator**.

### Product Goals

- Centralize all facility-related service requests.
- Standardize request handling workflows.
- Improve collaboration between employees and operations teams.
- Enable managers to monitor operational performance.
- Reduce request response and resolution times.
- Increase accountability through clear request ownership.

---

## 🔍 Market Research

We analyzed existing facility and maintenance management solutions to identify industry best practices and essential features:

| Solution | Purpose | Key Features |
|---|---|---|
| **ServiceNow** | Enterprise Service Management | Ticketing, Workflows, Asset Management |
| **IBM Maximo** | Enterprise Asset Management | Asset Tracking, Maintenance, Work Orders |
| **Jira Service Management** | IT Service Management | Ticketing, Workflows, SLA Tracking |
| **MaintainX** | Maintenance Management | Work Orders, Asset Management, Reporting |

**Key findings:** most existing solutions provide request management, work-order tracking, and asset management, but are largely designed for large enterprises — making them expensive, complex, and overkill for SMEs.

**Our competitive advantages:**
- Simple, user-friendly interface.
- Lightweight solution tailored for SMEs.
- Centralized platform for all facility-related requests (IT, Maintenance, Cleaning, Security, etc.).
- Customizable workflows for different request types.
- Real-time dashboards and operational insights.
- AI-powered features planned as a future enhancement (request classification, priority prediction).

---

## ✨ Features

### 🔐 User Authentication
- Secure login and logout.
- Password reset (optional for MVP).
- Role-based authorization.

### 📝 Request Management
- Create a request with category, priority, and description.
- Attach images to a request for better context.
- Edit and view requests.
- View all submitted requests with real-time status.

### 🔁 Request Workflow
Every request moves through a defined lifecycle:

```
New → Assigned → In Progress → Resolved → Closed
```

- Assign a technician.
- Change request status.
- Add comments for updates or additional information.
- Close a request once resolved.

### 🧰 Asset Management
- Create, edit, delete, and view asset details.
- Search assets by name, category, department, location, or status.
- Tracked fields: Asset ID, Asset Name, Category, Department, Location, Status.

### 🔔 Notifications
- Assignment notifications.
- Status change notifications.
- Request completion notifications.

### 📊 Dashboard & Reporting
- Total, open, and closed requests.
- Requests broken down by department and category.
- Average resolution time.
- Operational KPI monitoring for Supervisors and Operations Managers.

### 🛡️ Roles & Permissions

| Feature | Employee | Technician | Supervisor | Manager | Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| Create Request | ✅ | ❌ | ❌ | ❌ | ✅ |
| View Own Requests | ✅ | ✅ | ✅ | ✅ | ✅ |
| Assign Requests | ❌ | ❌ | ✅ | ✅ | ✅ |
| Update Status | ❌ | ✅ | ✅ | ✅ | ✅ |
| Manage Assets | ❌ | ❌ | ❌ | ❌ | ✅ |
| View Dashboard | ❌ | ❌ | ✅ | ✅ | ✅ |

### 🧱 Non-Functional Requirements

| Category | Requirement |
|---|---|
| **Performance** | Response time must not exceed 3 seconds for normal operations. |
| **Security** | Role-Based Access Control (RBAC); encrypted passwords. |
| **Usability** | Simple, intuitive interface; fully responsive web application. |
| **Reliability** | Data must be stored securely; requests should never be lost. |

---

## 🎬 Demo

- **Live Demo:** TODO — not yet deployed.
- **Video Demo:** TODO — not yet available.

> No screenshots are included in this repository at this stage.

---

## 🏗️ Repository Structure

This repository is organized into a **documentation layer** and an **implementation layer**. The documentation set below reflects the actual planning artifacts driving development — every feature and screen should trace back to one of these documents.

```
fop-platform/
├─ docs/
│  ├─ Business_Requirements_Document.docx    # BRD — business problem, objectives, scope, risks
│  ├─ Product_Requirements_Document_PRD.docx # PRD — features, workflow, roles, NFRs
│  ├─ Business_Analysis.docx                 # Problem statement, market research, competitive analysis
│  ├─ User_Personas.docx                     # The 5 stakeholder personas
│  ├─ User_Stories.docx                      # 21 user stories across 7 epics
│  └─ Acceptance_Criteria.docx                # Given/When/Then criteria per story
│
├─ frontend/         # TODO — client application source code
├─ backend/          # TODO — API / server-side source code
├─ database/         # TODO — schema, migrations, seed data
└─ README.md
```

> ⚠️ The `frontend/`, `backend/`, and `database/` folders will contain the actual platform implementation as development progresses. This README will be updated with real folder trees, setup instructions, and architecture diagrams once that code is added.

---

## 👥 User Personas

| Persona | Primary Responsibility | Key Goals |
|---|---|---|
| **Employee** | Submit and track requests | Submit requests quickly, track status, receive updates until resolved |
| **Technician** | Resolve assigned requests | View assigned tasks, update progress, complete requests efficiently |
| **Supervisor** | Assign and monitor requests | Assign requests quickly, balance technician workload, ensure timely completion |
| **Operations Manager** | Monitor KPIs and operational performance | Monitor performance, improve response time, analyze trends and reports |
| **System Administrator** | Manage the entire platform | Maintain system availability, manage users/permissions, configure settings |

### Pain Points Addressed

- **Employees:** requests get lost through WhatsApp/email; no visibility into progress; slow response times.
- **Technicians:** incomplete request details; unclear priorities; poor task organization.
- **Supervisors:** high request volume; no visibility into technician workload; delays from manual coordination.
- **Operations Managers:** no operational insights or KPI tracking; difficult to evaluate team performance.
- **System Administrators:** manual user management; permission conflicts; maintaining system integrity.

---

## 📋 Business & Product Requirements

### Business Requirements (BRD)

| ID | Business Requirement |
|---|---|
| BR-01 | The system shall allow employees to submit facility service requests. |
| BR-02 | The system shall support multiple request categories (IT, Maintenance, Cleaning, Security, etc.). |
| BR-03 | The system shall assign requests to the appropriate technician or team. |
| BR-04 | The system shall track the complete lifecycle of every request. |
| BR-05 | The system shall notify users when request status changes. |
| BR-06 | Managers shall be able to monitor all requests through dashboards. |
| BR-07 | The system shall maintain a complete request history for auditing purposes. |
| BR-08 | The system shall support role-based access control. |

### Project Scope

| In Scope | Out of Scope (current phase) |
|---|---|
| User Authentication | Mobile Application |
| Role Management | ERP Integration |
| Asset Management | IoT Integration |
| Request Management | Preventive Maintenance Scheduling |
| Request Assignment | AI Features *(future enhancement)* |
| Workflow Management | |
| Notifications | |
| Dashboard & Reports | |

### Business Rules

- Every request must belong to one category.
- Every request must have one creator.
- A request can only be assigned to one technician at a time.
- Only supervisors can assign requests.
- Only technicians can mark requests as resolved.
- Closed requests cannot be edited.

### Assumptions

- Users are authenticated before accessing the system.
- Departments and user roles already exist / are predefined.
- Assets are registered before requests are submitted.
- Each request is assigned to one responsible team.

### Constraints

- Limited project timeline and development team.
- The project will be delivered as an **MVP**.
- Budget and infrastructure are limited to academic project resources.

---

## 🧭 As-Is vs. To-Be Process

### Current Process (As-Is)

1. Employee notices an issue.
2. Employee reports it through WhatsApp, Email, Phone Call, or verbally.
3. The request is manually forwarded to the responsible department.
4. A technician resolves the issue *if* the request is remembered and assigned.
5. The employee receives no structured updates.
6. No historical record or performance data is maintained.

**Pain points:** requests can be forgotten or duplicated; no clear ownership; no visibility into status; difficult to measure response times; no centralized history.

### Proposed Process (To-Be)

1. Employee submits a request through the system.
2. The system creates a unique request.
3. Supervisor reviews and assigns the request.
4. Technician updates the request status during execution.
5. Employee receives status updates.
6. Manager monitors progress through dashboards.
7. Request is completed and archived.

---

## 📖 User Stories

User stories are grouped into **7 epics**, totaling **21 stories**, tracked from `US-001` to `US-021`.

| Epic | # of Stories |
|---|---|
| 1 — Authentication | 3 |
| 2 — Request Management | 4 |
| 3 — Request Assignment | 2 |
| 4 — Request Processing | 4 |
| 5 — Asset Management | 3 |
| 6 — Dashboard & Reporting | 3 |
| 7 — Administration | 2 |
| **Total** | **21** |

<details>
<summary><strong>Epic 1 — Authentication</strong></summary>

| ID | User Story |
|---|---|
| US-001 | As an Employee, I want to log in securely so that I can access the platform. |
| US-002 | As a Technician, I want to log in securely so that I can manage my assigned requests. |
| US-003 | As an Administrator, I want to manage user accounts and roles so that only authorized users can access the system. |

</details>

<details>
<summary><strong>Epic 2 — Request Management</strong></summary>

| ID | User Story |
|---|---|
| US-004 | As an Employee, I want to create a service request so that my issue can be resolved. |
| US-005 | As an Employee, I want to attach images to my request so that technicians can better understand the issue. |
| US-006 | As an Employee, I want to view my submitted requests so that I can track their progress. |
| US-007 | As an Employee, I want to receive notifications when my request status changes so that I stay informed. |

</details>

<details>
<summary><strong>Epic 3 — Request Assignment</strong></summary>

| ID | User Story |
|---|---|
| US-008 | As a Supervisor, I want to assign requests to technicians so that work is distributed efficiently. |
| US-009 | As a Supervisor, I want to prioritize requests so that urgent issues are handled first. |

</details>

<details>
<summary><strong>Epic 4 — Request Processing</strong></summary>

| ID | User Story |
|---|---|
| US-010 | As a Technician, I want to view my assigned requests so that I know what tasks to complete. |
| US-011 | As a Technician, I want to update the request status so that employees can monitor progress. |
| US-012 | As a Technician, I want to add comments to a request so that I can provide updates or additional information. |
| US-013 | As a Technician, I want to mark a request as resolved so that completed work is recorded. |

</details>

<details>
<summary><strong>Epic 5 — Asset Management</strong></summary>

| ID | User Story |
|---|---|
| US-014 | As an Administrator, I want to add new assets so that all company assets are recorded. |
| US-015 | As an Administrator, I want to update asset information so that asset records remain accurate. |
| US-016 | As an Administrator, I want to search for assets so that I can quickly find asset information. |

</details>

<details>
<summary><strong>Epic 6 — Dashboard & Reporting</strong></summary>

| ID | User Story |
|---|---|
| US-017 | As a Supervisor, I want to monitor all requests through a dashboard so that I can track operational performance. |
| US-018 | As an Operations Manager, I want to view KPIs and reports so that I can make informed decisions. |
| US-019 | As an Operations Manager, I want to analyze request trends by category and department so that I can identify recurring issues. |

</details>

<details>
<summary><strong>Epic 7 — Administration</strong></summary>

| ID | User Story |
|---|---|
| US-020 | As an Administrator, I want to manage users and roles so that permissions are controlled securely. |
| US-021 | As an Administrator, I want to configure system settings so that the platform meets organizational needs. |

</details>

---

## ✅ Acceptance Criteria

Acceptance criteria are written in **Given/When/Then** format and mapped to their corresponding user story.

| AC ID | Story | Given | When | Then |
|---|---|---|---|---|
| AC-001 | US-001 — User Login | The user has a valid account | They enter a valid email and password | The system grants access and redirects them to their dashboard |
| AC-002 | US-001 — User Login | The user enters invalid credentials | They click Login | The system displays an error message and denies access |
| AC-003 | US-004 — Create Request | The employee is logged in | They complete all required fields and submit the request | The system creates a new request with a unique ID |
| AC-004 | US-004 — Create Request | A required field is missing | The employee submits the form | The system displays validation errors and prevents submission |
| AC-005 | US-006 — View My Requests | The employee has submitted requests | They open "My Requests" | The system displays all requests with their current status |
| AC-006 | US-007 — Receive Notifications | A request status changes | The update is saved | The employee receives a notification |
| AC-007 | US-008 — Assign Request | A supervisor opens an unassigned request | They assign it to a technician | The request status changes to Assigned and the technician is notified |
| AC-008 | US-010 — View Assigned Requests | Requests are assigned to a technician | The technician opens the dashboard | Only their assigned requests are displayed |
| AC-009 | US-011 — Update Request Status | A technician is assigned to a request | They update the status | The new status is saved and visible to all authorized users |
| AC-010 | US-013 — Resolve Request | All required work is completed | The technician marks the request as Resolved | The system records the completion date and updates the request status |
| AC-011 | US-014 — Add Asset | The administrator enters valid asset information | They save the asset | The asset is added successfully to the system |
| AC-012 | US-017 — View Dashboard | The supervisor accesses the dashboard | Dashboard data is loaded | The system displays key operational metrics: total, open, completed requests, and average resolution time |
| AC-013 | US-020 — Manage Users | The administrator creates a new user | Valid user information is submitted | The system creates the account and assigns the selected role |

---

## ⚠️ Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Changing requirements | High | Freeze requirements before development |
| Limited user feedback | Medium | Conduct interviews and collect feedback early |
| Time limitations | High | Prioritize MVP features |
| Technical integration challenges | Medium | Use a modular architecture |

---

## 📈 Success Metrics

The project will be considered successful if:

- 100% of requests are managed through the platform.
- Employees can track request status in real time.
- Managers can monitor operational KPIs through dashboards.
- Request assignment and completion are fully traceable.
- The system successfully demonstrates an end-to-end operational workflow.
- Employees can submit and track requests; supervisors can assign efficiently; technicians can update status; managers can monitor operations — with the complete request lifecycle traceable from creation to closure.

---

## 🔭 Roadmap / Future Enhancements

- 🤖 **AI-powered request classification** and priority prediction.
- 📱 **Mobile application.**
- 🛠️ **Preventive maintenance scheduling.**
- 📧 **Email integration.**
- 🔗 **ERP integration.**
- 🌐 **IoT integration.**

---

## 🚀 Getting Started

> ⚠️ TODO — Installation, environment setup, and run instructions will be added once the `frontend/`, `backend/`, and `database/` implementation folders are populated. This section should eventually include:
> - Prerequisites (runtime versions, package manager)
> - Installation steps (`git clone`, dependency install)
> - Running the application locally
> - Available scripts (build, test, lint)

---

## 🤝 Stakeholders

| Stakeholder | Responsibility |
|---|---|
| Employee | Submit and track service requests |
| Supervisor | Review and assign requests |
| Technician | Resolve assigned requests and update progress |
| Operations Manager | Monitor operations and review reports |
| System Administrator | Manage users, roles, and system settings |

---

## 📚 Documentation

- **Business Requirements Document (BRD)** — business problem, objectives, scope, risks, success metrics.
- **Product Requirements Document (PRD)** — product vision, features, workflow, roles & permissions, NFRs.
- **Business Analysis** — problem statement, market research, competitive analysis.
- **User Personas** — the 5 stakeholder personas and their goals/pain points.
- **User Stories** — 21 stories across 7 epics.
- **Acceptance Criteria** — Given/When/Then criteria for core stories.

---

## 📄 License

TODO — specify a license (e.g. MIT, Apache 2.0) for this project.

---

## 🙌 Acknowledgments

Developed as an academic/graduation project, structured to move cleanly from documentation to a working MVP implementation.
