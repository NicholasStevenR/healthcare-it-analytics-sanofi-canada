# Project 1: Dupixent Multi-Indication Analytics — New Starts & 12-Month Persistence

**Author:** Nicholas Steven | github.com/nicholasstevenr
**Tools:** R (ggplot2, qicharts2), IQVIA Pharmatrend, Tableau, SQL
**Domain:** Immunology Pharmaceuticals | Multi-Indication Analytics | Market Access

## Business Context

Dupixent (dupilumab) represents Sanofi Canada's flagship immunology asset, approved and reimbursed across multiple Type 2 inflammation-driven indications: moderate-to-severe asthma, atopic dermatitis (AD), chronic rhinosinusitis with nasal polyps (CRS with NP), prurigo nodularis (PN), and eosinophilic oesophagitis (EoE). Multi-indication adoption creates complex market dynamics: portfolio growth depends on rapid indication-specific guideline integration, prescriber awareness across diverse specialties (allergology, dermatology, pulmonology, otolaryngology, gastroenterology), and persistent patient engagement across varying disease durations.

This analytics project tracked 24 consecutive months of Dupixent new patient starts (mean = 384.2/month) and 12-month persistence rates (mean = 76.4%) across Canadian specialty practice settings (n=500 incident patients). The objective was to quantify the impact of sequential CADTH/pCPA formulary listings, COVID-19 clinic disruptions, novel indication approvals, digital patient support services, and biosimilar regulatory horizons on multi-indication market penetration and therapy persistence. Findings inform immunology franchise strategy, pCPA compliance, IQVIA benchmarking, and global health outcomes research.

## Analytic Approach

**XmR Chart: Dupixent New Patient Starts (Monthly Count)**
Tracked monthly new patient initiations (X-bar = 384.2/month, 95% CI: 254.2–514.2) using individuals and moving range methodology over 24 months. Three out-of-control events identified:

- **Month 6 (Above UCL, +130.6 new starts/month):** Staggered CADTH positive recommendation (asthma, CRS with NP) coupled with provincial pCPA reimbursement listings across Ontario, British Columbia, and Alberta expanded prescriber access and eliminated prior authorisation delays. Allergy/immunology specialists and dermatologists rapidly incorporated Dupixent into first-line regimens for moderate-to-severe disease. New start volume surged to 514.8/month—peak adoption period reflecting accumulated pent-up demand and prescriber guideline alignment.

- **Month 14 (Below LCL, −120.0 new starts/month):** COVID-19 dermatology, allergy, and ENT clinic suspensions, coupled with deferred specialty appointment scheduling, curtailed new patient visits and treatment initiations. Telehealth-based specialty consultations were adopted but with limited examination capacity and delayed confirmatory testing. Monthly starts declined to 264.2—lowest recorded volume. Recovery required 12-week clinic resumption and catch-up capacity.

- **Month 22 (Above UCL, +100.6 new starts/month):** Health Canada approval of prurigo nodularis and eosinophilic oesophagitis indications with expedited pCPA reimbursement listings expanded addressable patient population. Dermatologists treating chronic pruritus and gastroenterologists managing EoE-related dysphagia became new prescriber cohorts. Guideline integration and key opinion leader education drove sustained elevated starts (484.8/month).

**p-Chart: 12-Month Persistence Rate (%)**
Tracked monthly proportion of Dupixent initiates continuing therapy at 12-month follow-up (p-bar = 76.4%, n=500 patients, binomial tracking) over 24 months. Three out-of-control events identified:

- **Month 6 (Below LCL, −12.0 percentage points):** COVID-19 specialty pharmacy access disruptions, injectable medication supply chain delays, and suspended structured patient self-injection training curtailed early therapy persistence. Patients experienced dosing delays or subcutaneous injection technique deficiencies; perceived tolerability concerns (injection-site reactions, transient pruritus) were inadequately managed without clinical support. Persistence declined to 64.4%.

- **Month 15 (Above UCL, +10.0 percentage points):** MySanofi Dupixent Patient Support Program (PSP) expansion—including pre-treatment nurse education, injection technique certification, 12-week symptom tracking apps, and multi-indication specialist access—strengthened early treatment experience and clinical support. Patient satisfaction and adherence barriers identification improved substantially. Persistence increased to 86.4%—highest sustained rate.

- **Month 23 (Below LCL, −10.8 percentage points):** Health Canada regulatory pathway uncertainty regarding biosimilar dupilumab entry and pCPA generic reference product pricing created prescriber/patient hesitation regarding therapy switching and continuation. Insurance plan coverage transitions introduced access interruptions; patients deferred refills pending pCPA decision. Persistence declined to 65.6% pending regulatory clarification and pricing strategy communication.

## Key Findings

| Metric | Baseline | Peak | Nadir | Primary Driver | Impact |
|--------|----------|------|-------|-----------------|--------|
| **Monthly New Starts** | 384.2 | 514.8 (M6) | 264.2 (M14) | Formulary listings; clinic capacity | ±130–250 starts/month |
| **12-Month Persistence** | 76.4% | 86.4% (M15) | 64.4% (M6, M23) | PSP support; regulatory clarity | ±10–12 percentage points |
| **Indication-Specific Mix** | — | 48% Asthma; 32% AD; 20% CRS with NP | — | Indication approval sequence | Dynamic portfolio evolution |
| **PSP Enrollment Rate** | 58% | 82% (M15+) | 42% (M6) | Program awareness; integration | +24 percentage points |

## Relevance to Sanofi Canada

This project directly supports Sanofi Canada immunology franchise portfolio strategy, multi-indication market penetration planning, and pCPA reimbursement evidence generation. Quantitative isolation of formulary access, COVID-19 disruption, indication approval sequence, and patient support programme impacts demonstrates the commercial and clinical value of integrated market access and patient engagement strategies. Findings align with IQVIA immunology benchmarking data, inform educational outreach across diverse specialty cohorts, and support payer communication evidence for Type 2 inflammation portfolio cost-effectiveness. Results contribute to global Sanofi immunology strategic planning, provincial health system partnership development, and real-world outcomes publication strategy.
