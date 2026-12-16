# Onvation — IoT Gateway & Device Monitoring | Kimberly-Clark Professional

**Technical Product Management · Phygital Innovation · Product Execution · AI Product Vision**

| Project Overview | |
|---|---|
| Role | Product Owner |
| Business Area | Digital Sales Technology |
| Product Ecosystem | Onvation |
| Product Initiative | Gateway & Device Monitoring |
| Target Users | R&D Engineers, Foremen & Customer Success Managers |
| Core Contribution | Technical Product Definition, Interactive Prototyping, User Validation & Engineering Handoff |
| Tools | Google Sheets, Figma, Figma Make |

## Challenge

Extend an existing IoT ecosystem with a unified gateway and device monitoring experience, reducing the time and complexity involved in monitoring health, configuration, and connectivity across two disconnected systems.

## My Contribution

- Conducted product discovery with R&D engineers, foremen, and customer success managers.
- Mapped the IoT ecosystem, technical data sources, and operational monitoring requirements.
- Defined business-level data semantics, KPI calculation logic, and operational classification rules.
- Proposed health aggregation and alert classification criteria, validated in collaboration with R&D engineers.
- Developed the initial navigable prototype, translating technical requirements into a unified monitoring experience.
- Validated product workflows and interactions with end users.
- Prepared the engineering handoff, specifying data sources, business rules, and functional requirements.
- Conducted AI-assisted product experimentation using Figma Make.

## 01 — Conceptual IoT Ecosystem

```mermaid
flowchart TD
    subgraph Physical["Physical Environment"]
        A[Connected Devices and Sensors]
    end

    subgraph Gateway["IoT Gateway Layer"]
        B[Device Discovery and Scanning]
        C[Communication and Connectivity]
        D[Gateway Configuration]
    end

    subgraph Data["Data and Monitoring Layer"]
        E[Telemetry and Heartbeat Data]
        F[Device Status]
        G[Configuration and Firmware Data]
    end

    subgraph Intelligence["Product Intelligence Layer"]
        H[Data Definitions and Semantics]
        I[KPI Calculation Logic]
        J[Business Rules]
        K[Health Status Aggregation]
        H --> I --> J --> K
    end

    subgraph Experience["Product Experience"]
        L[Gateway and Device Monitoring Dashboard]
        M[R&D Engineers and Operational Teams]
        L --> M
    end

    A --> B
    B --> C
    C --> E
    B --> F
    D --> G
    E --> H
    F --> H
    G --> H
    K --> L

    style H fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style I fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style J fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style K fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style L fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
```

My contribution connected the **Product Intelligence Layer** with the **Product Experience**, translating technical data into meaningful operational indicators and validated user workflows.

## 02 — Rule-Based Operational Intelligence

Proposed a monitoring framework that aggregates multiple technical indicators into consolidated gateway health statuses.

```mermaid
flowchart TD
    A[IoT Gateway Telemetry] --> B[Data Freshness]
    A --> C[Radio Health]
    A --> D[Scanning]
    B --> E[KPI Calculation and Business Rules]
    C --> E
    D --> E
    E --> F[Overall Health Aggregation]
    F --> G[Healthy]
    F --> H[Warning]
    F --> I[Error]

    style G fill:#DCFCE7,stroke:#16A34A,color:#14532D
    style H fill:#FEF3C7,stroke:#D97706,color:#78350F
    style I fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
```

### Illustrative Gateway Health Overview

| Healthy | Warning | Error | Total Gateways |
|---:|---:|---:|---:|
| 84 | 12 | 4 | 100 |
| 84% | 12% | 4% | 100% |

**Expected business value:** reduced monitoring complexity, improved operational visibility, faster identification of critical conditions, and more efficient technical investigation.

## 03 — Product Execution & Delivery Readiness

Led the product definition process from discovery and technical requirements through interactive prototyping, end-user validation, and engineering handoff.

```mermaid
flowchart TD
    A[Product Discovery] --> B[Data Source Mapping]
    B --> C[KPI Calculation and Business Rules]
    C --> D[Technical Validation with R&D Engineers]
    D --> E[Initial Interactive Prototype]
    E --> F[End-User Workflow Validation]
    F --> G[Product Refinement]
    G --> H[Engineering Handoff]
```

The engineering handoff connected validated user workflows with their respective data sources, calculation logic, business rules, and functional requirements to support implementation readiness.

## 04 — AI Product Vision: From Monitoring to Predictive Intelligence

While the proposed rule-based framework identifies current operational conditions, I see an opportunity to leverage historical IoT telemetry to anticipate potential failures and enable proactive maintenance.

### From Operational Indicators to Machine Learning Features

The data definitions and calculation logic established during product definition could support future feature engineering in collaboration with Data Scientists.

| Defined Indicator | Potential ML Feature |
|---|---|
| Fresh Data | Average interval between telemetry messages |
| Radio Health | Frequency of communication interruptions |
| Scanning | Variation in discovered device count |
| Last Seen | Heartbeat interval patterns |
| Up Since | Gateway restart frequency |
| Time in Service | Gateway operational age |
| Firmware Version | Firmware version as a potential incident risk factor |
| Device Status | Proportion of devices with active alerts |
| Overall Health | Frequency and duration of warning states |

### Proposed AI Product Evolution

```mermaid
flowchart TD
    subgraph Current["Original Product Approach"]
        A[IoT Telemetry] --> B[Expert-Defined Business Rules]
        B --> C[Current Health Classification]
    end

    subgraph Future["Proposed AI Evolution"]
        D[Historical IoT Telemetry] --> E[Feature Engineering]
        E --> F[Machine Learning Model]
        F --> G[Predicted Failure Risk]
    end

    C --> H[AI-Assisted Monitoring Dashboard]
    G --> H
    H --> I[Proactive Operational Decisions]

    style F fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style G fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
```

### Illustrative Use Case — Predictive Gateway Monitoring

![AI-Assisted IoT Gateway Monitoring](./assets/predictive-monitoring-dashboard.png)

| Gateway | Current Health | Predicted 24h Failure Risk |
|---|---|---:|
| GW-024 | Warning | 85% |
| GW-018 | Healthy | 72% |
| GW-032 | Warning | 61% |
| GW-007 | Healthy | 8% |

**Illustrative Predictive Insight — GW-024**

Elevated failure risk associated with declining radio connectivity, increasing telemetry delays, and reduced device discovery over the past 48 hours.

**Suggested Investigation**

Review connectivity logs, radio configuration, and recent firmware changes.

The key product opportunity is illustrated by GW-018: although currently classified as Healthy, historical telemetry patterns could indicate an elevated risk of future failure.

This would enable engineers to prioritize preventive investigations before operational failures occur.

### Generative AI & Contextual Recommendations

A complementary Generative AI layer, supported by RAG and authorized technical documentation, could provide contextual explanations and troubleshooting recommendations.

```mermaid
flowchart TD
    A[IoT Telemetry] --> B[Business Rules]
    A --> C[Machine Learning]
    B --> D[Current Health Status]
    C --> E[Predicted Failure Risk]
    D --> F[AI Operations Assistant]
    E --> F
    G[Technical Documentation and Incident History] --> H[RAG]
    H --> F
    F --> I[Contextual Insights and Recommendations]
    I --> J[Engineer Validation and Decision-Making]
```

### AI Experimentation & Evaluation

| Product Decision | Proposed Approach |
|---|---|
| Prediction Objective | Anticipate gateway failures |
| Prediction Horizon | Next 24 hours |
| Initial ML Approach | Anomaly detection and failure risk classification |
| Data Requirements | Historical telemetry and confirmed incident records |
| Model Evaluation | Precision, recall, probability calibration, false alert rates, and detection lead time |
| Business KPIs | Downtime, investigation time, and maintenance efficiency |
| Human Oversight | Engineer validation of AI recommendations |

AI should complement reliable business rules where it demonstrates measurable incremental value, rather than replace deterministic logic unnecessarily.

These capabilities represent a prospective AI product strategy, subject to data availability, technical feasibility, and model validation. They were not implemented as part of the original initiative.

The same product principles could be applied to connected physical environments across retail, entertainment, hospitality, healthcare, and smart facilities.

## 05 — Project Documentation

### Technical Product Definition & Business Rules

[View Partial Business Rules Documentation — Google Sheets](https://docs.google.com/spreadsheets/d/1Yz1QhhJq7PR3mbv7W0WNVTYUGE5DgauVVrbAyHWCTvE/edit?gid=0#gid=0)

Selected examples of technical product specifications, including:

- Data definitions and source mapping.
- KPI calculation and health aggregation logic.
- Alert classification and severity rules.
- Device status monitoring.
- Conditional information display.
- Gateway configuration and firmware information.

The proposed business rules were reviewed and validated in collaboration with R&D engineers, with selected technical thresholds pending further definition.

### Interactive Prototyping & AI-Assisted Experimentation

[View Gateway & Device Monitoring Prototype — Figma Make](https://www.figma.com/make/FXI9DIwQxZ9GvB0uvvwrNj/Jarvis_New-Prototype_05?code-node-id=0-9&p=f&t=zuTFcNN9XtqlsreB-0&fullscreen=1)

AI-assisted product experimentation illustrating how technical requirements and operational workflows can be translated into a navigable gateway and device monitoring experience.

This experiment demonstrates the use of AI-enabled prototyping tools to accelerate product exploration and specification.

## Confidentiality & Portfolio Scope

Due to corporate confidentiality restrictions, the original enterprise dashboard, complete business rules, proprietary technical specifications, and actual operational data are excluded.

The business rules documentation represents a partial view of the original product definition. Conceptual diagrams do not represent the proprietary production architecture.

Synthetic data, hypothetical predictions, and proposed AI capabilities are presented exclusively to illustrate my product management approach and future AI enablement vision.

---

[Back to Portfolio](../../README.md)
