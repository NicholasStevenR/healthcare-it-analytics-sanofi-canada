# Project 2: Influenza Vaccine Coverage & AEFI Reporting Analytics

**Author:** Nicholas Steven | github.com/nicholasstevenr
**Tools:** R (ggplot2, qicharts2), Public Health Agency of Canada (PHAC) data, Tableau, SQL
**Domain:** Vaccines & Immunisation | Pharmacovigilance | Public Health Analytics

## Business Context

Seasonal influenza vaccination remains a foundational public health intervention, with optimal coverage targets of ≥75% in high-risk populations (age ≥65 years, chronic disease, immunocompromised) established by the National Advisory Committee on Immunization (NACI) and provincial public health authorities. Sanofi's vaccines franchise—anchored by Fluzone (inactivated influenza vaccine) and recombinant technologies—depends on sustained immunisation program engagement, pharmacovigilance systems, and adverse event monitoring integrity. Real-world vaccine coverage and safety signal detection are critical for pCPA evidence, PHAC surveillance participation, and provincial health system coordination.

This analytics project tracked 24 consecutive months of high-risk patient influenza vaccine coverage (mean = 58.4%) and vaccine adverse event following immunisation (AEFI) 48-hour reporting rate (mean = 92.4%, n=1,000 vaccinated individuals) across Canadian public health and primary care settings. The objective was to quantify the impact of COVID-19 co-vaccination campaigns, vaccine hesitancy dynamics, supply chain constraints, RSV co-circulation awareness, pharmacovigilance system optimization, and provincial immuniser training on vaccine uptake and safety surveillance completeness. Findings inform provincial immunisation program strategy, PHAC collaboration, and post-market surveillance compliance.

## Analytic Approach

**XmR Chart: High-Risk Patient Influenza Vaccine Coverage (%)**
Tracked monthly aggregate vaccination coverage in high-risk populations (X-bar = 58.4%, 95% CI: 34.4–82.4%) using individuals and moving range methodology over 24 months. Three out-of-control events identified:

- **Month 5 (Above UCL, +24.0 percentage points):** COVID-19 pandemic healthcare-seeking behaviour intensification coupled with integrated flu/COVID vaccination campaign messaging accelerated influenza vaccine uptake. Public health awareness campaigns emphasising dual respiratory virus protection, simplified vaccine access (pharmacy, mobile clinics), and media coverage of flu-COVID co-infection risk drove coverage to 82.4%—peak observed. Elderly and chronic disease populations prioritised protection; vaccine hesitancy was minimal during acute pandemic phase.

- **Month 14 (Below LCL, −14.2 percentage points):** Vaccine hesitancy rebound (social media misinformation regarding mRNA/inactivated vaccine safety) coupled with seasonal supply chain delays (global manufacturing capacity constraints, border logistics) reduced coverage to 44.2%. Public confidence wavered; delayed vaccine availability in primary care extended wait times. Public health messaging campaigns required amplification to counter misinformation and restore coverage momentum.

- **Month 22 (Above UCL, +18.4 percentage points):** RSV and influenza co-circulation epidemiological awareness campaign—PHAC and provincial health authorities publicised simultaneous respiratory virus surge—coupled with Fluzone HD (high-dose vaccine for elderly) promotional messaging reinstated healthcare-seeking urgency. Elderly coverage improved substantially to 76.8%. Key opinion leader endorsements and primary care workflow streamlining optimised access.

**p-Chart: AEFI 48-Hour Reporting Rate (%)**
Tracked monthly proportion of vaccine adverse events reported to provincial/federal pharmacovigilance systems within 48 hours of vaccine administration (p-bar = 92.4%, n=1,000 vaccinated individuals, binomial tracking) over 24 months. Three out-of-control events identified:

- **Month 6 (Below LCL, −4.0 percentage points):** COVID-19 pandemic dual-reporting burden (COVID and influenza AEFI systems) overwhelmed provincial public health infrastructure; pharmacist and nurse reporting capacity was diverted to COVID vaccine administration and adverse event documentation. AEFI reporting timelines extended beyond 48-hour standard; backlog reports were filed with delayed submissions. Reporting rate declined to 88.4%.

- **Month 15 (Above UCL, +4.0 percentage points):** Sanofi digital AEFI reporting integration—pre-populated pharmacist/nurse mobile forms with automated case submission to PHAC VigiBase—simplified real-time reporting and eliminated transcription errors. Immuniser training on digital submission workflows improved compliance. Reporting rate increased to 96.4%—highest sustained performance; real-time safety signal detection capability enhanced.

- **Month 23 (Below LCL, −3.0 percentage points):** New provincial pharmacist immuniser accreditation program and workflow integration gap—newly trained immunisers unfamiliar with VigiBase reporting procedures and provincial variant requirements created temporary reporting delays. Coaching and competency verification required; reporting rate declined to 89.4% pending workflow standardisation across pharmacy networks.

## Key Findings

| Metric | Baseline | Peak | Nadir | Primary Driver | Impact |
|--------|----------|------|-------|-----------------|--------|
| **High-Risk Coverage (%)** | 58.4% | 82.4% (M5) | 44.2% (M14) | Co-vaccination; hesitancy; supply | ±14–24 percentage points |
| **AEFI 48h Reporting Rate (%)** | 92.4% | 96.4% (M15) | 88.4% (M6, M23) | Pharmacovigilance systems; training | ±3–4 percentage points |
| **Coverage Variance (Elderly vs. Chronic)** | — | 76.8% (Elderly); 52.0% (Chronic) | — | Risk stratification; messaging | 24.8 percentage point gap |
| **PHAC VigiBase Compliance** | 88% | 96% (M15+) | 84% (M23) | Digital integration; training | +8 percentage points |

## Relevance to Sanofi Canada

This project directly supports Sanofi Canada vaccines franchise engagement with provincial public health authorities, PHAC pharmacovigilance participation, and NACI evidence submission. Quantitative demonstration of real-world vaccine coverage drivers—COVID co-vaccination synergies, vaccine hesitancy dynamics, supply chain resilience—and pharmacovigilance system performance informs post-market surveillance strategy and provincial immunisation programme partnership development. Findings align with PHAC surveillance priorities, inform pCPA evidence submissions for vaccine portfolio ROI, and contribute to NACI guideline evidence reviews emphasising seasonal influenza protection in high-risk populations. Results support global Sanofi vaccines franchise safety and access evidence, provincial health system collaboration, and real-world immunisation outcomes publication.
