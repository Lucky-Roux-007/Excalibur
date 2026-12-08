<div align="center">

<img src="assets/banner.svg" alt="Cybersecurity Incident Management Platform" width="100%">

<br>

![Status](https://img.shields.io/badge/status-in%20development-f5a524?style=flat-square)
![Domain](https://img.shields.io/badge/domain-cybersecurity%20%2F%20SOC-2dd4bf?style=flat-square)
![Type](https://img.shields.io/badge/type-academic%20project-6366f1?style=flat-square)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](LICENSE)

**A centralized platform to manage the full cybersecurity incident lifecycle:**
**from first report to investigation, resolution and archiving.**

[Overview](#-overview) •
[Features](#-planned-features) •
[Lifecycle](#-incident-lifecycle) •
[Dashboard](#-dashboard) •
[Architecture](#-architecture) •
[Roadmap](#-roadmap) •
[Team](#-development-team)

</div>

---

## 📌 Overview

Security teams often handle incidents across emails, chats and spreadsheets, which makes it hard to know who owns what, what has been done, and what is still open.

This platform gives **SOC (Security Operations Center) analysts** one structured place to:

- log and classify incidents,
- coordinate who is responsible for each one,
- record every investigation step,
- and keep a complete, searchable history afterwards.

### 🎯 Project Objectives

| Objective | What it means in practice |
|---|---|
| **Report** | Register new cybersecurity incidents quickly and consistently. |
| **Prioritize** | Classify incidents by severity and criticality. |
| **Coordinate** | Assign incidents to SOC analysts and balance their workload. |
| **Track** | Follow each incident's status through its entire lifecycle. |
| **Document** | Keep detailed logs of every action and event. |
| **Monitor** | Visualize incident statistics on a security dashboard. |
| **Remediate** | Track corrective actions and keep the incident history. |

### 🧭 Design Principles

- **Structured:** every incident follows the same workflow.
- **Traceable:** every action is logged in chronological order.
- **Modular:** components can be developed and maintained independently.
- **Extensible:** ready for future integration with other cybersecurity tools and services.

---

## ✨ Planned Features

| | Feature | Description |
|---|---|---|
| 📥 | **Incident Reporting** | Create and register new cybersecurity incidents. |
| 🏷️ | **Incident Classification** | Categorize incidents based on severity and priority. |
| 👤 | **Analyst Assignment** | Assign incidents to responsible SOC analysts. |
| 📡 | **Incident Tracking** | Monitor incident status and investigation progress. |
| 📝 | **Activity Logging** | Maintain a chronological record of actions and events. |
| 📊 | **Security Dashboard** | Visualize incident statistics and security metrics. |
| 🛠️ | **Corrective Actions** | Document remediation measures and their outcomes. |
| 🗄️ | **Incident History** | Access previously resolved and archived incidents. |

---

## 🔄 Incident Lifecycle

Every incident moves through the same seven stages.

```mermaid
flowchart LR
    A([📥 Reporting]) --> B([🏷️ Classification])
    B --> C([👤 Assignment])
    C --> D([🔍 Investigation])
    D --> E([🛠️ Response & Remediation])
    E --> F([✅ Resolution])
    F --> G([🗄️ Archiving])
    F -. verification fails .-> D
```

| Stage | What happens |
|---|---|
| **1. Reporting** | A security incident is submitted to the platform. |
| **2. Classification** | The incident is evaluated and given a severity level. |
| **3. Assignment** | The incident is assigned to an appropriate SOC analyst. |
| **4. Investigation** | The analyst investigates and records findings. |
| **5. Response & Remediation** | Corrective actions are documented and implemented. |
| **6. Resolution** | The incident is marked as resolved after verification. |
| **7. Archiving** | The incident and its activity history are preserved for future reference. |

### Severity levels

A proposed starting point for classification. The final scale will be refined during the design phase.

| Severity | Meaning |
|---|---|
| 🔴 **Critical** | Active threat or confirmed compromise with major impact. Immediate response needed. |
| 🟠 **High** | Serious threat with likely impact. Needs urgent attention. |
| 🟡 **Medium** | Limited impact or contained threat. Handle within normal priorities. |
| 🟢 **Low** | Minor or informational event. Track and review. |

---

## 📊 Dashboard

The security dashboard gives an at-a-glance view of the platform's operational status.

<div align="center">
  <img src="assets/dashboard-preview.svg" alt="Security dashboard concept mockup" width="100%">
  <br>
  <sub><i>Concept mockup with sample data. Final design may differ.</i></sub>
</div>

<br>

**Planned metrics**

- Total number of incidents
- Open and resolved incidents
- Incidents grouped by severity
- Incident distribution by status
- Analyst workload and assignments
- Recent security activities

---

## 🏗️ Architecture

The technical architecture will be documented as development progresses. The diagram below is a **conceptual, technology-agnostic** view of how the pieces fit together.

```mermaid
flowchart TB
    subgraph Users["Users (proposed roles)"]
        R["Reporter"]
        A["SOC Analyst"]
        M["SOC Lead / Admin"]
    end

    UI["User Interface"]

    subgraph Core["Application Core"]
        I["Incident Management"]
        W["Assignment & Workflow"]
        L["Activity Logging"]
        D["Dashboard & Metrics"]
    end

    DB[("Incident Database")]

    R --> UI
    A --> UI
    M --> UI
    UI --> I & W & L & D
    I & W & L & D --> DB
```

### 🛠️ Technology Stack

To be defined and documented during the initial development phase.

| Layer | Choice |
|---|---|
| Frontend | _To be defined_ |
| Backend | _To be defined_ |
| Database | _To be defined_ |
| Authentication | _To be defined_ |
| Deployment | _To be defined_ |

---

## 🗺️ Roadmap

- [x] **Phase 0: Project definition.** Objectives, features and lifecycle documented.
- [ ] **Phase 1: Requirements and design.** Data model, user roles, severity scale, technology choices.
- [ ] **Phase 2: Core workflow.** Incident reporting, classification and analyst assignment.
- [ ] **Phase 3: Tracking and logging.** Status tracking, activity log, corrective actions.
- [ ] **Phase 4: Dashboard.** Statistics, severity and status charts, analyst workload.
- [ ] **Phase 5: History and polish.** Incident archive, testing, documentation.

---

## 🚀 Getting Started

Setup and usage instructions will be added once the technology stack is chosen and the first version is running.

---

## 📁 Project Structure

The repository structure will be updated as the project evolves.

```text
Excalibur/
│
├── assets/
│   ├── banner.svg
│   └── dashboard-preview.svg
├── README.md
└── LICENSE
```

---

## 👥 Development Team

| | Name |
|---|---|
| 👤 | **Yassine AQASBI** |
| 👤 | **Ziad Zouhri** |
| 👤 | **Yahya Khaldoune** |
| 👤 | **El Mahdi Idmalek** |
| 👤 | **Pussy V3** |

## 🎓 Academic Project

| | |
|---|---|
| **Project** | Cybersecurity Incident Management Platform |
| **Domain** | Cybersecurity / Security Operations Center (SOC) |
| **Type** | Academic Software Development Project |

---

## 📄 License

This project is licensed under the [MIT License](LICENSE). See the `LICENSE` file for more details.

<div align="center">

<sub>Building a structured approach to cybersecurity incident management.</sub>

[⬆ Back to top](#)

</div>
