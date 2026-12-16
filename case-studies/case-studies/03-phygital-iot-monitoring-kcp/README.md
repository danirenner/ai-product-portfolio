# Onvation — Phygital IoT Monitoring | Kimberly-Clark Professional

**Technical Product Management · IoT · Data Requirements · Business Rules**

| Project Overview | |
|---|---|
| Role | Product Owner |
| Business Area | Digital Sales Technology |
| Product | IoT Gateway Monitoring Dashboard |
| Target Users | R&D Engineers & Operational Teams |
| Core Contribution | KPI Calculation Logic & Alert Business Rules |

## Challenge

Reduce the complexity of monitoring IoT gateway health, configuration, and connectivity across two disconnected systems.

## My Contribution

- Conducted product discovery with R&D engineers and operational stakeholders.
- Mapped technical data sources and monitoring requirements.
- Defined data attributes, indicator definitions, and proposed calculation logic.
- Proposed health indicator aggregation and alert classification rules.
- Specified conditional display logic for operational and configuration data.
- Validated proposed business rules with R&D engineers.
- Translated technical requirements into actionable dashboard specifications.

## Key Product Decision

Proposed a rule-based monitoring framework that transforms multiple technical indicators into consolidated gateway health statuses, enabling engineers to prioritize investigation based on operational severity.

## Illustrative Monitoring Model

The following is a simplified conceptual representation using generic indicators and synthetic data.

```mermaid
flowchart TD
    A[IoT Gateway Data] --> B[Data Freshness]
    A --> C[Connectivity]
    A --> D[Device Discovery]
    B --> E[Business Rules and Health Aggregation]
    C --> E
    D --> E
    E --> F[Healthy]
    E --> G[Warning]
    E --> H[Error]

    style F fill:#DCFCE7,stroke:#16A34A,color:#14532D
    style G fill:#FEF3C7,stroke:#D97706,color:#78350F
    style H fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
```

### Illustrative Dashboard Data

| Gateway Health | Gateway Count | Distribution |
|---|---:|---:|
| Healthy | 84 | 84% |
| Warning | 12 | 12% |
| Error | 4 | 4% |
| Total | 100 | 100% |

This example illustrates the general product concept. It does not reproduce the original dashboard, proprietary calculation thresholds, or actual operational data.

## Expected Business Value

- Simplified gateway health monitoring.
- Reduced cognitive load for technical users.
- Faster identification of operational issues.
- More efficient technical investigation and decision-making.

## Project Documentation

### Data Requirements, KPI Calculation Logic & Business Rules

[View Proposed Business Rules — Google Sheets](https://docs.google.com/spreadsheets/d/1Yz1QhhJq7PR3mbv7W0WNVTYUGE5DgauVVrbAyHWCTvE/edit?gid=0#gid=0)

Technical product specification covering data definitions, source mapping, health indicator aggregation, alert classification, device status monitoring, and conditional information display.

Proposed business rules were reviewed and validated in collaboration with R&D engineers, with selected technical thresholds pending further definition.

---

The original dashboard design is excluded due to corporate confidentiality restrictions.

[Back to Portfolio](../../README.md)
