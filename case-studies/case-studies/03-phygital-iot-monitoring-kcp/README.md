# Onvation — Phygital IoT Monitoring | Kimberly-Clark Professional

**Technical Product Management · IoT · Data Intelligence · AI Readiness**

| Project Overview | |
|---|---|
| Role | Product Owner |
| Business Area | Digital Sales Technology |
| Product | IoT Gateway Monitoring Dashboard |
| Target Users | R&D Engineers & Operational Teams |
| Core Contribution | Data Requirements, KPI Calculation Logic & Business Rules |

## Challenge

Reduce the time and complexity involved in monitoring IoT gateway health, configuration, and connectivity across two disconnected systems.

## My Contribution

- Conducted product discovery with R&D engineers and operational stakeholders.
- Analyzed the IoT ecosystem, data sources, and monitoring requirements.
- Defined data attributes, KPI definitions, and proposed calculation logic.
- Proposed health indicator aggregation and alert classification rules.
- Specified conditional display logic for operational and configuration data.
- Validated proposed business rules with R&D engineers.
- Translated technical requirements into actionable dashboard specifications.

## 01 — Conceptual IoT Ecosystem

Understanding the connected physical and digital ecosystem was essential to defining meaningful monitoring requirements.

```mermaid
flowchart TD
    subgraph Physical["Physical Environment"]
        A[Connected Devices and Sensors]
        B[Device Telemetry]
        A --> B
    end

    subgraph Gateway["IoT Gateway"]
        C[Device Discovery and Scanning]
        D[Communication and Connectivity]
        E[Gateway Configuration]
    end

    subgraph Data["Data and Monitoring Layer"]
        F[Telemetry and Heartbeat Data]
        G[Device Status]
        H[Configuration and Firmware Data]
    end

    subgraph Intelligence["Product Intelligence Layer"]
        I[Data Definitions]
        J[KPI Calculation Logic]
        K[Business Rules]
        L[Health Status Aggregation]
        I --> J --> K --> L
    end

    subgraph Experience["Product Experience"]
        M[Unified Monitoring Dashboard]
        N[R&D Engineers]
        O[Operational Teams]
        M --> N
        M --> O
    end

    B --> C
    C --> D
    D --> F
    C --> G
    E --> H
    F --> I
    G --> I
    H --> I
    L --> M
```

Simplified conceptual architecture for portfolio purposes. This diagram does not represent the proprietary production architecture.

## 02 — Data Requirements & Product Logic

The proposed product specification organized technical information into actionable monitoring dimensions.

| Data Dimension | Product Purpose |
|---|---|
| Data Freshness | Monitor telemetry availability |
| Radio Health | Monitor communication conditions |
| Scanning | Monitor device discovery |
| Overall Health | Consolidate operational health indicators |
| Device Status | Identify connected device conditions |
| Time in Service | Monitor gateway operational lifetime |
| Last Seen & Up Since | Monitor communication and operational availability |
| Configuration & Firmware | Support technical investigation and maintenance |

## 03 — Key Product Decision

Proposed a rule-based monitoring framework that aggregates multiple technical indicators into consolidated gateway health statuses.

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

The objective was to reduce information overload and enable engineers to prioritize investigation based on operational severity.

## 04 — Illustrative IoT Gateway Monitoring

### Gateway Health Overview

| Healthy | Warning | Error | Total Gateways |
|---:|---:|---:|---:|
| 84 | 12 | 4 | 100 |
| 84% | 12% | 4% | 100% |

### Gateway Monitoring Table

| Gateway ID | Connectivity | Data Freshness | Overall Health |
|---|---|---|---|
| GW-001 | Connected | Current | Healthy |
| GW-002 | Intermittent | Delayed | Warning |
| GW-003 | Disconnected | Unavailable | Error |

Synthetic data and generic monitoring conditions for illustrative purposes only. This example does not reproduce the original dashboard or proprietary calculation thresholds.

## 05 — Expected Business Value

- Reduced monitoring complexity and cognitive load.
- Improved visibility into gateway health and connectivity.
- Faster identification of critical operational conditions.
- More efficient technical investigation and decision-making.

## 06 — AI Enablement Opportunities

The proposed data definitions, KPI calculation logic, and operational classification rules could provide a foundation for future AI-driven capabilities.

| AI Capability | Potential Business Value |
|---|---|
| Anomaly Detection | Identify unusual telemetry patterns |
| Predictive Maintenance | Anticipate potential gateway failures |
| Intelligent Alert Prioritization | Reduce alert fatigue |
| AI-Assisted Root Cause Analysis | Support technical investigation |
| Generative AI Insights | Generate contextual operational recommendations |

### Potential Product Evolution

```mermaid
flowchart TD
    A[IoT Telemetry] --> B[Structured Data and Metadata]
    B --> C[Rule-Based Intelligence]
    B --> D[Historical Data and Pattern Analysis]
    C --> E[Operational Monitoring]
    D --> F[Machine Learning Models]
    F --> G[Predictive Insights]
    E --> H[AI-Assisted Operations]
    G --> H
    H --> I[Proactive Decision Support]
```

These capabilities represent potential future product opportunities, subject to data availability, technical feasibility, and validation. They were not implemented as part of the original initiative.

The same product principles could be applied to connected physical environments across retail, hospitality, entertainment, healthcare, and smart facilities.

## 07 — Project Documentation

### Data Requirements, KPI Calculation Logic & Business Rules

[View Proposed Business Rules — Google Sheets](https://docs.google.com/spreadsheets/d/1Yz1QhhJq7PR3mbv7W0WNVTYUGE5DgauVVrbAyHWCTvE/edit?gid=0#gid=0)

Technical product specification covering:

- Data definitions and source mapping.
- Health indicator calculation and aggregation logic.
- Alert classification and severity rules.
- Device status monitoring.
- Conditional information display.
- Gateway configuration and firmware information.

Proposed business rules were reviewed and validated in collaboration with R&D engineers, with selected technical thresholds pending further definition.

---

The original dashboard design is excluded due to corporate confidentiality restrictions. Conceptual diagrams and illustrative examples use generic concepts and synthetic data.

[Back to Portfolio](../../README.md)

