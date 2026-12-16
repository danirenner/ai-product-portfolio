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

Extend an existing IoT product ecosystem with a unified gateway and device monitoring experience, reducing the time and complexity involved in monitoring health, configuration, and connectivity across two disconnected systems.

## My Contribution

- Conducted product discovery with R&D engineers, foremen, and customer success managers.
- Mapped the IoT ecosystem, technical data sources, and monitoring requirements.
- Defined data semantics, KPI definitions, and proposed calculation logic.
- Proposed health indicator aggregation and alert classification rules.
- Specified conditional display logic for operational and configuration data.
- Validated proposed business rules with R&D engineers.
- Translated technical requirements into dashboard specifications.
- Explored AI-assisted product prototyping using Figma Make.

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
```

My primary contribution focused on the **Product Intelligence Layer**, connecting technical data to meaningful operational indicators and actionable decision-making.

This diagram represents a simplified conceptual ecosystem rather than the proprietary production architecture.

## 02 — Data Requirements & Product Logic

| Data Dimension | Product Purpose |
|---|---|
| Data Freshness | Monitor telemetry availability |
| Radio Health | Monitor communication conditions |
| Scanning | Monitor device discovery |
| Overall Health | Aggregate operational health indicators |
| Device Status | Identify connected device conditions |
| Time in Service | Monitor gateway operational lifetime |
| Last Seen & Up Since | Monitor communication and operational availability |
| Configuration & Firmware | Support technical investigation and maintenance |

## 03 — Rule-Based Operational Intelligence

Proposed a monitoring framework that aggregates multiple technical indicators into consolidated gateway health statuses, enabling engineers to prioritize investigation based on operational severity.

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

The objective was to reduce information overload by transforming complex technical signals into actionable operational statuses.

## 04 — Illustrative IoT Gateway Monitoring

### Gateway Health Overview

| Healthy | Warning | Error | Total Gateways |
|---:|---:|---:|---:|
| 84 | 12 | 4 | 100 |
| 84% | 12% | 4% | 100% |

### Gateway Monitoring

| Gateway ID | Connectivity | Data Freshness | Overall Health |
|---|---|---|---|
| GW-001 | Connected | Current | Healthy |
| GW-002 | Intermittent | Delayed | Warning |
| GW-003 | Disconnected | Unavailable | Error |

Synthetic data and generic monitoring conditions for illustrative purposes only.

## 05 — Expected Business Value

- Reduced monitoring complexity and cognitive load.
- Improved visibility into gateway and device health.
- Faster identification of critical operational conditions.
- More efficient technical investigation and decision-making.

## 06 — AI Product Vision

### From Rule-Based to AI-Driven Intelligence

My approach to AI enablement starts with understanding business problems, establishing reliable data foundations, and defining how operational information should support decision-making.

Rather than introducing AI as an isolated feature, I see an opportunity to progressively evolve rule-based operational monitoring toward predictive intelligence and AI-assisted decision-making.

### AI Readiness & Transferable Product Capabilities

| My Contribution | Relevance to AI Product Development |
|---|---|
| Data source mapping | Data readiness |
| Semantic definition of indicators | Data semantics and contextual understanding |
| KPI calculation logic | Potential ML feature definition |
| Operational health classification | Classification criteria and potential labeling strategy |
| Alert business rules | Automated decision logic |
| Validation with R&D engineers | Cross-functional technical validation |

### Rule-Based vs. AI-Driven Intelligence

```mermaid
flowchart LR
    subgraph Current["Original Product Approach"]
        A[IoT Telemetry] --> B[Expert-Defined Business Rules]
        B --> C[Health Classification]
        C --> D[Operational Monitoring]
    end

    subgraph Future["Potential AI-Driven Evolution"]
        E[Historical IoT Telemetry] --> F[Feature Engineering]
        F --> G[Machine Learning Models]
        G --> H[Predictive Insights]
        H --> I[Proactive Decision Support]
    end

    D -. Potential Evolution .-> E
```

The rule-based approach relies on predefined expert knowledge, while machine learning could complement it by identifying patterns and relationships within historical operational data.

### Potential AI Opportunities

| AI Capability | Potential Business Value |
|---|---|
| Anomaly Detection | Identify unusual telemetry patterns beyond predefined thresholds |
| Predictive Maintenance | Anticipate potential gateway failures |
| Intelligent Alert Prioritization | Reduce alert fatigue and prioritize relevant incidents |
| AI-Assisted Root Cause Analysis | Accelerate technical investigation |
| Generative AI Operational Insights | Generate contextual explanations and recommendations |

### Product Evolution Strategy

1. **Data Readiness:** Establish reliable telemetry, data definitions, and historical data availability.
2. **Rule-Based Baseline:** Define measurable operational conditions and deterministic monitoring logic.
3. **AI Experimentation:** Evaluate anomaly detection and predictive models against the rule-based baseline.
4. **AI-Assisted Operations:** Explore contextual recommendations and intelligent alert prioritization.
5. **Continuous Evaluation:** Measure prediction accuracy, false alert rates, detection lead time, and operational efficiency.

AI should complement reliable business rules where it demonstrates measurable incremental value, rather than replace deterministic logic unnecessarily.

These capabilities represent potential future product opportunities, subject to data availability, technical feasibility, model evaluation, and human oversight. They were not implemented as part of the original initiative.

The same product principles could be applied to connected physical environments across retail, hospitality, entertainment, healthcare, and smart facilities.

## 07 — Project Documentation

### Data Requirements, KPI Calculation Logic & Business Rules

[View Partial Business Rules Documentation — Google Sheets](https://docs.google.com/spreadsheets/d/1Yz1QhhJq7PR3mbv7W0WNVTYUGE5DgauVVrbAyHWCTvE/edit?gid=0#gid=0)

Selected examples of technical product specifications, including:

- Data definitions and source mapping.
- Health indicator calculation and aggregation logic.
- Alert classification and severity rules.
- Device status monitoring.
- Conditional information display.
- Gateway configuration and firmware information.

The proposed business rules were reviewed and validated in collaboration with R&D engineers, with selected technical thresholds pending further definition.

### AI-Assisted Product Prototyping

[View Gateway & Device Monitoring Prototype — Figma Make](https://www.figma.com/make/FXI9DIwQxZ9GvB0uvvwrNj/Jarvis_New-Prototype_05?code-node-id=0-9&p=f&t=zuTFcNN9XtqlsreB-0&fullscreen=1)

AI-assisted product experimentation exploring a unified monitoring experience for gateways and connected devices within an existing IoT ecosystem.

This experiment illustrates how AI-enabled prototyping tools can accelerate the translation of technical product requirements into tangible product experiences.

## Confidentiality & Portfolio Scope

Due to corporate confidentiality restrictions, the original enterprise dashboard design, complete business rules, proprietary technical specifications, and actual operational data are excluded.

The business rules documentation represents a partial view of the product definition. Conceptual diagrams and synthetic data illustrate the product management approach and potential AI enablement opportunities.

---

[Back to Portfolio](../../README.md)

