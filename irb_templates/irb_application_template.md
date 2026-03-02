# IRB Application Template — GlobalNeuroFoundry Digital Biomarker Study

**INSTRUCTIONS:** Replace all [PLACEHOLDER] markers with study-specific
content before IRB submission. This template follows US IRB requirements
(Common Rule, 45 CFR 46). Adapt for non-US institutions as needed.

---

## SECTION 1: STUDY IDENTIFICATION

| Field | Content |
|-------|---------|
| Protocol Title | [PLACEHOLDER — e.g., "Wearable Digital Biomarkers for Stroke Rehabilitation: Pilot Study"] |
| Protocol Number | [PLACEHOLDER — assigned by IRB] |
| Version | 1.0 |
| Date | [PLACEHOLDER] |
| Principal Investigator | [PLACEHOLDER — Name, Degree, Title, Institution] |
| Co-Investigators | [PLACEHOLDER] |
| Sponsor / Funding | [PLACEHOLDER — e.g., NIH R21 NS123456] |
| Study Sites | [PLACEHOLDER] |
| IRB Review Type | Full Board / Expedited (Category [PLACEHOLDER]) |

---

## SECTION 2: SCIENTIFIC BACKGROUND AND RATIONALE

### 2.1 Background

[PLACEHOLDER — 2-3 paragraphs covering:
- Stroke incidence and disability burden
- Limitations of current clinical assessments (FMA-UE subjectivity)
- Rationale for wearable sensors as objective biomarkers
- Gap: lack of validated digital biomarkers for UE function
- GNF platform's proposed solution]

### 2.2 Preliminary Data

[PLACEHOLDER — summarise prior work supporting feasibility.]

### 2.3 Rationale for Human Subjects Research

This study requires human subjects to acquire ecologically valid wearable
sensor data during standardised motor tasks. Simulation or animal models
cannot substitute for the kinematic complexity of human stroke motor impairment.

---

## SECTION 3: SPECIFIC AIMS

**Aim 1 (Primary):** Establish test-retest reliability (ICC >= 0.75) for
[PLACEHOLDER — N] kinematic features from wearable sensors.

**Aim 2 (Secondary):** Characterise correlation between digital biomarker
features and gold-standard clinical scales (FMA-UE, 9HPT).

**Aim 3 (Exploratory):** Evaluate feasibility and acceptability of the
wearable sensor system.

---

## SECTION 4: STUDY DESIGN AND METHODS

### 4.1 Study Design

[PLACEHOLDER — e.g., "Prospective, single-centre, observational pilot study.
Repeated measures: V0 (baseline), V1 (48-72h, test-retest), V2 (4-week)."]

### 4.2 Participants

**Sample size:** N = [PLACEHOLDER — justify with ICC sample size formula]

**Inclusion Criteria:**
1. Age >= 18 years
2. Unilateral stroke, >= 3 months post-event
3. Fugl-Meyer UE score 20-60
4. MoCA >= 18
5. Written informed consent

**Exclusion Criteria:**
1. Bilateral stroke
2. Uncontrolled seizure disorder
3. Implanted device contraindicated for sensor adhesion
4. Significant UE pain limiting participation
5. Active enrolment in another interventional trial

### 4.3 Recruitment

[PLACEHOLDER — clinic referral, flyers, registry, etc.]

### 4.4 Study Procedures

**Visit 0 (Baseline, ~90 min):**
- Consent (15 min), demographics/history (15 min)
- FMA-UE by certified OT (20 min), 9HPT bilateral (10 min)
- Sensor setup and calibration (10 min)
- Task battery T1-T8 (20 min)

**Visit 1 (Test-Retest, ~60 min, 48-72h after V0):**
- Sensor setup, task battery (identical to V0)
- Brief participant experience questionnaire

**Visit 2 (Follow-up, ~60 min, 4 weeks after V0):**
- FMA-UE, 9HPT, task battery

### 4.5 Data Collection

[PLACEHOLDER — describe devices, sampling rates, format.
Cross-reference gnf-stroke-biomarker-demo/data_collection_protocol/protocol_v1.md]

---

## SECTION 5: RISKS AND BENEFITS

### 5.1 Risks

**Physical Risks:** Minimal. Sensor adhesive may cause mild skin irritation
(low probability). No electrical stimulation. Fatigue from tasks mitigated
by rest periods; can be stopped at participant request.

**Privacy Risks:** Data breach risk mitigated by de-identification, AES-256
encryption, and access controls.

**Overall risk level:** Minimal (45 CFR 46.102)

### 5.2 Benefits

No direct clinical benefit. Indirect benefit: contribution to stroke
rehabilitation research that may improve outcome measurement for future patients.

### 5.3 Risk-Benefit Assessment

Minimal risks are outweighed by potential scientific value.

---

## SECTION 6: INFORMED CONSENT PROCESS

[PLACEHOLDER — who obtains consent, location, timing, translator availability]

The ICF is provided as a separate document (informed_consent_template.md).

Waiver of consent: not applicable.

---

## SECTION 7: SPECIAL POPULATIONS

- Cognitive impairment (MoCA <18): excluded
- Physical disability (stroke): target population; no additional vulnerability concerns

---

## SECTION 8: DATA MANAGEMENT AND CONFIDENTIALITY

### 8.1 De-identification

- Random alphanumeric participant ID assigned at enrolment
- No names, DOB, or direct identifiers in research database
- Master linkage list stored separately, PI access only

### 8.2 Data Storage

| Data Type | Storage | Encryption | Retention |
|-----------|---------|-----------|----------|
| Raw sensor data | gnf-core-foundry DataStore | AES-256 | 7 years |
| Clinical scores | Encrypted REDCap | Yes | 7 years |
| Consent forms | Physical locked storage | N/A | 7 years |
| Master linkage list | Encrypted PI laptop | Yes | 7 years |

### 8.3 Data Sharing

[PLACEHOLDER — describe planned sharing to NIMH Data Archive or equivalent.
Reference data_management_plan.md]

---

## SECTION 9: ADVERSE EVENT REPORTING

Expected adverse events: None (minimal risk study).

Reporting: unexpected AEs to IRB within [PLACEHOLDER — 5-10] business days.
Serious AEs within 24 hours.

---

## SECTION 10: RESOURCES AND QUALIFICATIONS

### 10.1 Principal Investigator

[PLACEHOLDER — training, experience, CITI certification]

### 10.2 Regulatory Compliance

- All investigators: CITI Human Subjects training completed
- GCP training: [PLACEHOLDER]
- Device regulatory status: [PLACEHOLDER — FDA 510(k) if applicable]

---

## SECTION 11: LITERATURE CITED

[PLACEHOLDER — numbered references]

1. Fugl-Meyer AR et al. (1975). Scand J Rehab Med 7:13-31.
2. [PLACEHOLDER — wearable sensor validation refs]
3. [PLACEHOLDER — digital biomarker reliability refs]

---

*Template v1.0 — GlobalNeuroFoundry. Replace all [PLACEHOLDER] before submission.*
