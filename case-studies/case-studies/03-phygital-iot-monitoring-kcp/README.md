# Onvation — IoT Gateway & Device Monitoring | Kimberly-Clark Professional

**Technical Product Management · Phygital Innovation · Data Intelligence · AI Enablement**

| Project Overview | |
|---|---|
| Role | Product Owner |
| Business Area | Digital Sales Technology |
| Product Ecosystem | Onvation |
| Product Initiative | Gateway & Device Monitoring |
| Target Users | R&D Engineers & Operational Teams |
| Core Contribution | Data Requirements, KPI Calculation Logic & Business Rules |
| Tools | Google Sheets, Figma, Figma Make |

## Challenge

Extend an existing IoT ecosystem with a unified gateway and device monitoring experience, reducing the complexity of monitoring health, configuration, and connectivity across two disconnected systems.

## My Contribution

- Conducted product discovery with R&D engineers and operational stakeholders.
- Mapped the IoT ecosystem, technical data sources, and monitoring requirements.
- Defined data semantics, KPI calculation logic, and health aggregation rules.
- Proposed alert classification and conditional display rules.
- Validated proposed business rules with R&D engineers.
- Translated technical requirements into dashboard specifications.
- Explored AI-assisted product prototyping using Figma Make.

## 01 — Conceptual IoT Ecosystem

```mermaid
flowchart TD
    A[Physical Environment and Connected Devices] --> B[IoT Gateways]
    B --> C[Telemetry and Connectivity Data]
    B --> D[Device Status and Configuration]
    C --> E[Data Definitions and KPI Calculation]
    D --> E
    E --> F[Business Rules and Health Aggregation]
    F --> G[Gateway and Device Monitoring Dashboard]
    G --> H[R&D Engineers and Operational Teams]

    style E fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style F fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
```

My primary contribution focused on the product intelligence layer, transforming technical data into actionable operational indicators.

## 02 — Rule-Based Operational Intelligence

Proposed a monitoring framework that aggregates technical indicators into consolidated gateway health statuses.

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

**Expected business value:** reduced monitoring complexity, faster identification of operational issues, and more efficient technical investigation.

## 03 — AI Product Vision: From Monitoring to Predictive Intelligence

While the proposed rule-based framework identifies current operational conditions, I see an opportunity to leverage historical IoT telemetry to anticipate potential failures and enable proactive maintenance.

### From Operational Indicators to Machine Learning Features

The data definitions and calculation logic established during product discovery could support future feature engineering in collaboration with Data Scientists.

| Defined Indicator | Potential ML Feature |
|---|---|
| Fresh Data | Average interval between telemetry messages |
| Radio Health | Frequency of communication interruptions |
| Scanning | Variation in discovered device count |
| Last Seen | Heartbeat interval patterns |
| Up Since | Gateway restart frequency |
| Time in Service | Gateway operational age |
| Firmware Version | Association between firmware versions and incidents |
| Device Status | Proportion of devices with active alerts |
| Overall Health | Frequency and duration of warning states |

### Proposed AI Product Evolution

```mermaid
flowchart TD
    A[IoT Telemetry] --> B[Structured Operational Data]

    B --> C[Expert-Defined Business Rules]
    C --> D[Current Health Status]

    B --> E[Historical Data and Feature Engineering]
    E --> F[Machine Learning Model]
    F --> G[Predicted Failure Risk]

    D --> H[AI-Assisted Monitoring Dashboard]
    G --> H
    H --> I[Proactive Operational Decisions]

    style F fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    style G fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
```

### Illustrative Use Case — Predictive Gateway Monitoring

![AI-Assisted IoT Gateway Monitoring](./assets/predictive-monitoring-dashboard.png)

A gateway may currently be classified as Healthy while historical telemetry patterns indicate an elevated risk of failure within the next 24 hours.

By combining deterministic health classification with predictive risk scoring, engineers could prioritize preventive investigations before operational failures occur.

A complementary Generative AI layer, supported by RAG and technical documentation, could provide contextual explanations and troubleshooting recommendations.

### AI Experimentation & Evaluation

| Product Decision | Proposed Approach |
|---|---|
| Prediction Objective | Anticipate gateway failures |
| Prediction Horizon | Next 24 hours |
| Initial ML Approach | Anomaly detection and failure risk classification |
| Data Requirements | Historical telemetry and confirmed incident records |
| Evaluation | Precision, recall, false alert rates and detection lead time |
| Business KPIs | Downtime, investigation time and maintenance efficiency |
| Human Oversight | Engineer validation of AI recommendations |

AI should complement existing business rules where it demonstrates measurable incremental value.

This represents a prospective AI product strategy, not an implemented machine learning solution. All illustrative predictions and operational data are synthetic.

## 04 — Project Documentation

### Data Requirements, KPI Calculation Logic & Business Rules

[View Partial Business Rules Documentation — Google Sheets](https://docs.google.com/spreadsheets/d/1Yz1QhhJq7PR3mbv7W0WNVTYUGE5DgauVVrbAyHWCTvE/edit?gid=0#gid=0)

Selected examples of data definitions, KPI calculation logic, health aggregation, alert classification, and conditional display rules proposed and validated with R&D engineers.

### AI-Assisted Product Prototyping

[View Gateway & Device Monitoring Prototype — Figma Make](https://www.figma.com/make/FXI9DIwQxZ9GvB0uvvwrNj/Jarvis_New-Prototype_05?code-node-id=0-9&p=f&t=zuTFcNN9XtqlsreB-0&fullscreen=1)

Hands-on AI-assisted experimentation exploring how technical product requirements can be translated into a unified monitoring experience.

## Confidentiality & Portfolio Scope

The original enterprise dashboard, complete business rules, proprietary technical specifications, and actual operational data are excluded due to corporate confidentiality restrictions.

Conceptual diagrams, partial documentation, and synthetic data illustrate my product management approach and potential AI enablement opportunities.

---

[Back to Portfolio](../../README.md)

