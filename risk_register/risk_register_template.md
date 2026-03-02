# Risk Register — GlobalNeuroFoundry

**Version:** 1.0 | **Date:** 2026-03-01
**Owner:** [PLACEHOLDER — PI / Programme Manager]
**Review Frequency:** Monthly

---

## Risk Rating Matrix

| Likelihood \ Impact | Low (1) | Medium (2) | High (3) | Critical (4) |
|---------------------|---------|-----------|---------|-------------|
| Almost Certain (4) | 4 | 8 | 12 | 16 |
| Likely (3) | 3 | 6 | 9 | 12 |
| Possible (2) | 2 | 4 | 6 | 8 |
| Unlikely (1) | 1 | 2 | 3 | 4 |

Score = Likelihood x Impact: 1-3 Low | 4-6 Medium | 8-12 High | 12-16 Critical

---

## Technical Risks

| ID | Risk | L | I | Score | Status | Mitigation | Owner |
|----|------|---|---|-------|--------|------------|-------|
| T-01 | gnf-core-foundry API changes break dependent repos | 2 | 3 | 6 | Open | Semantic versioning; pin deps; integration tests | Engineering |
| T-02 | Sensor signal quality insufficient (SNR < target) | 2 | 4 | 8 | Open | Pre-study validation; backup sensor; quality check | Engineering |
| T-03 | Edge latency exceeds 100ms budget | 2 | 2 | 4 | Open | Early hardware benchmarking; quantisation | Engineering |
| T-04 | Bluetooth drops during data collection | 3 | 2 | 6 | Open | Local buffering; reconnect logic; manual export | Engineering |
| T-05 | Differential privacy degrades accuracy | 2 | 3 | 6 | Open | Privacy-accuracy tradeoff analysis; adjustable epsilon | Engineering |
| T-06 | Edge device failure / theft | 1 | 4 | 4 | Open | Encrypted backup; MDM remote wipe; offline queue | Engineering |

---

## Regulatory Risks

| ID | Risk | L | I | Score | Status | Mitigation | Owner |
|----|------|---|---|-------|--------|------------|-------|
| R-01 | IRB delays > 3 months | 3 | 3 | 9 | Open | Pre-submission meeting; expedited review eligibility | PI |
| R-02 | HIPAA breach | 1 | 4 | 4 | Open | De-identification; AES-256; access controls; BAA | PI/IT |
| R-03 | Sensor classified as SaMD Class II | 2 | 3 | 6 | Open | Early FDA pre-Sub meeting; research exemption docs | PI/Legal |
| R-04 | GDPR/international transfer restrictions | 2 | 3 | 6 | Open | DPA; Standard Contractual Clauses; local IRB | PI/Legal |
| R-05 | Protocol deviation triggers IRB suspension | 1 | 4 | 4 | Open | Staff training; deviation SOP; prompt reporting | Coordinator |

---

## Clinical Risks

| ID | Risk | L | I | Score | Status | Mitigation | Owner |
|----|------|---|---|-------|--------|------------|-------|
| C-01 | Pilot ICC < 0.75 for primary features | 2 | 3 | 6 | Open | Pre-specified analysis; feature refinement protocol | PI |
| C-02 | Low enrolment (< 15 in 6 months) | 2 | 3 | 6 | Open | Multiple channels; referral incentive; extend window | Coordinator |
| C-03 | High dropout between V0 and V1 | 2 | 2 | 4 | Open | Short interval (48-72h); reminder calls; flexibility | Coordinator |
| C-04 | Adverse skin reaction to adhesive | 2 | 1 | 2 | Open | Hypoallergenic tape alternative; patch test option | Clinician |
| C-05 | Features don't discriminate severity groups | 2 | 3 | 6 | Open | Broader FMA-UE range; additional sensor modalities | PI |

---

## Operational Risks

| ID | Risk | L | I | Score | Status | Mitigation | Owner |
|----|------|---|---|-------|--------|------------|-------|
| O-01 | Key engineer leaves project | 2 | 3 | 6 | Open | Documentation standards; knowledge transfer sessions | PI |
| O-02 | R21 not funded | 2 | 4 | 8 | Open | Alternative funding (NSF, foundations, industry) | PI |
| O-03 | Sensor vendor discontinues SDK | 1 | 3 | 3 | Open | Modular sensor interface; evaluate 2+ hardware options | Engineering |
| O-04 | LMIC partner withdraws | 2 | 3 | 6 | Open | 2 backup partners; MOU before pilot begins | PI |
| O-05 | IP conflict with clinical partner | 1 | 3 | 3 | Open | Publication rights clause; IP assignment agreement | PI/Legal |

---

## Review Log

| Date | Reviewer | Risks Updated | Notes |
|------|---------|--------------|-------|
| 2026-03-01 | [PLACEHOLDER] | All (initial) | Initial register established |

---

*Review monthly. Update Status, Score, and Mitigation as project evolves.*
