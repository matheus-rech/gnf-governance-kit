# R21 Milestone Tracker — GlobalNeuroFoundry

**Grant:** NIH R21 NS[PLACEHOLDER]
**PI:** [PLACEHOLDER]
**Period:** [PLACEHOLDER — e.g., 09/01/2026 – 08/31/2028]
**Budget:** $[PLACEHOLDER] direct costs

**Status:** Not started | In progress | Complete | At risk

---

## AIM 1: Validate Digital Biomarker Signal Stability

**Target:** ICC >= 0.75 for >= 10/13 kinematic features (test-retest, 48-72h)

### Milestone 1.1 — IRB Approval

| Field | Content |
|-------|---------|
| Target Date | Month 3 (Nov 2026) |
| Status | Not started |
| Criterion | IRB approval received; protocol v1.0 signed |
| Evidence | IRB letter; signed protocol |
| Responsible | PI + Coordinator |

Sub-tasks:
- [ ] Submit IRB application (Month 1)
- [ ] Respond to IRB queries (Month 2)
- [ ] Receive approval (Month 3)
- [ ] Train study staff (CITI, GCP, sensor protocol)

### Milestone 1.2 — Sensor Validation

| Field | Content |
|-------|---------|
| Target Date | Month 4 (Dec 2026) |
| Status | Not started |
| Criterion | SNR > 20 dB confirmed; N=3 healthy volunteer pilot complete |
| Evidence | Sensor validation report; QC report |
| Responsible | Engineering + Coordinator |

Sub-tasks:
- [ ] Hardware received and configured
- [ ] gnf-core-foundry pipeline integration test
- [ ] N=3 healthy volunteer dry run
- [ ] QC report: SNR, BT connectivity, timestamp alignment

### Milestone 1.3 — Enrolment Complete

| Field | Content |
|-------|---------|
| Target Date | Month 10 (Jun 2027) |
| Status | Not started |
| Criterion | N >= [PLACEHOLDER] completed V0 + V1 |
| Evidence | CONSORT diagram; enrolment log |
| Responsible | Coordinator |
| Risk | Medium (recruitment) |

Sub-tasks:
- [ ] Recruitment begins (Month 4)
- [ ] Rate review at Month 6 — activate backup if <50%
- [ ] V0 QC: >=85% windows pass quality check
- [ ] V1: >=85% enrolled complete test-retest

### Milestone 1.4 — ICC Analysis (Go/No-Go)

| Field | Content |
|-------|---------|
| Target Date | Month 12 (Aug 2027) |
| Status | Not started |
| Go Criterion | ICC >= 0.75 for >= 10/13 features -> proceed to Aim 2 |
| No-Go Action | Revise feature set; consult SAB; protocol amendment |
| Evidence | ICC report; Bland-Altman plots |
| Responsible | PI + Data Analyst |

Sub-tasks:
- [ ] Feature extraction pipeline validated
- [ ] ICC(2,1) for all 13 features
- [ ] Bland-Altman plots generated
- [ ] Go/No-Go decision documented
- [ ] Year 1 NIH progress report submitted

---

## AIM 2: Clinical Correlation + Adaptive Resolution

**Target:** (a) >= 5 features correlated with FMA-UE |r| >= 0.5;
(b) Adaptive saves >= 40% energy vs. static

### Milestone 2.1 — Clinical Correlation

| Field | Content |
|-------|---------|
| Target Date | Month 16 (Dec 2027) |
| Status | Not started |
| Criterion | Spearman rho computed; FDR correction applied |
| Evidence | Correlation table; scatter plots |
| Responsible | PI + Data Analyst |

Sub-tasks:
- [ ] V2 (4-week) data collection complete
- [ ] Correlation analysis run; FDR correction applied
- [ ] Results summary table drafted

### Milestone 2.2 — Adaptive Resolution Benchmark

| Field | Content |
|-------|---------|
| Target Date | Month 18 (Feb 2028) |
| Status | Not started |
| Criterion | Adaptive saves >= 40% energy with < 5% accuracy loss |
| Evidence | Benchmark report; tradeoff plots |
| Responsible | Engineering |

Sub-tasks:
- [ ] RiskEstimator trained on pilot data
- [ ] AdaptiveSampler + ModelScaler integrated
- [ ] Static vs. adaptive benchmark: 100 episodes + real data
- [ ] Energy-vs-accuracy plots generated

### Milestone 2.3 — Manuscript Submitted

| Field | Content |
|-------|---------|
| Target Date | Month 22 (Jun 2028) |
| Status | Not started |
| Criterion | >= 1 manuscript submitted |
| Evidence | Submission confirmation |
| Responsible | PI + Co-investigators |

Sub-tasks:
- [ ] Reproducibility checklist completed
- [ ] Data deposited; code DOI assigned
- [ ] Manuscript submitted to: [PLACEHOLDER journal]

### Milestone 2.4 — R33 Application Submitted

| Field | Content |
|-------|---------|
| Target Date | Month 24 (Aug 2028) |
| Status | Not started |
| Criterion | R33 submitted via NIH eRA Commons |
| Evidence | Submission confirmation |
| Responsible | PI |

Sub-tasks:
- [ ] R33 specific aims drafted (Month 20)
- [ ] Letters of support obtained
- [ ] Application complete and submitted

---

## Summary Dashboard

| Milestone | Target | Status | Risk |
|----------|--------|--------|------|
| 1.1 IRB | Month 3 | Not started | Medium |
| 1.2 Sensors | Month 4 | Not started | Low |
| 1.3 Enrolment | Month 10 | Not started | Medium |
| 1.4 ICC (Go/No-Go) | Month 12 | Not started | Medium |
| 2.1 Correlation | Month 16 | Not started | Low |
| 2.2 Adaptive Bench | Month 18 | Not started | Low |
| 2.3 Manuscript | Month 22 | Not started | Low |
| 2.4 R33 | Month 24 | Not started | Low |
