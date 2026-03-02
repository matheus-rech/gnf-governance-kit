# Data Management Plan (NIH Format)
# GlobalNeuroFoundry

**Grant:** [PLACEHOLDER] | **PI:** [PLACEHOLDER] | **Date:** [PLACEHOLDER]

---

## 1. Types of Data

| Data Type | Format | Volume (estimate) |
|-----------|--------|------------------|
| Raw sensor signals | HDF5, CSV | ~50 MB per participant per session |
| Feature matrices | CSV, Parquet | ~1 MB per participant |
| Clinical scores | REDCap CSV | <1 MB per participant |
| Audit logs | JSON | <10 MB/year |
| Analysis code | Python (Git) | <100 MB |
| Model artefacts | ONNX, pickle | <50 MB |

**Total estimate:** [PLACEHOLDER — e.g., 10-20 GB for N=150]

---

## 2. Standards for Data and Metadata

**Data standards:**
- Sensor data: HDF5 (IEEE) with attributes (rate, sensor model, participant ID, timestamp)
- Feature data: CSV with column headers matching stroke_features.yaml IDs
- Clinical data: REDCap with NINDS CDE variable naming where applicable

**Metadata per dataset:**
- Data dictionary (variable definitions, units, allowable values)
- README (description, collection date, pipeline version)
- Provenance (gnf-core-foundry DataStore audit log)

---

## 3. Policies for Access and Sharing

### De-identification

- Direct identifiers removed (name, DOB, address, MRN)
- Random participant codes throughout
- Dates shifted by random offset or removed
- HIPAA Safe Harbor / Expert Determination method

### Timeline

- De-identified feature data and clinical scores: no later than primary
  publication or 1 year after project end, whichever comes first
- Raw sensor data: available via secure portal with DUA

### Archive

Primary: [PLACEHOLDER — NIMH Data Archive / OSF / INDI]
All datasets receive persistent DOI.

### Access Restrictions

- Raw sensor data (volume): secure portal with DUA
- LMIC site data: local IRB may restrict international transfer

---

## 4. Re-use, Redistribution, Derivatives

- De-identified data: CC BY 4.0 license
- Analysis code: MIT License
- Users must cite primary publication and acknowledge grant number

---

## 5. Archiving and Access Preservation

### Retention

7 years after project end (NIH requirements).

### Storage

| Component | System | Backup |
|-----------|--------|--------|
| Research data | gnf-core-foundry DataStore (AES-256) | Daily automated backup |
| Clinical data | REDCap ([PLACEHOLDER institution]) | IT backup |
| Code | GitHub (GlobalNeuroFoundry org) | Zenodo at each release |
| Long-term | [PLACEHOLDER — NDA/OSF] | Archive redundancy |

### Format Sustainability

HDF5 and CSV: open formats with long-term support.
ONNX: open standard.
Python with pinned requirements_lock.txt ensures computational reproducibility.

---

## 6. Responsibilities

| Role | Responsibility |
|------|---------------|
| PI | DMP compliance; annual review |
| Data Manager | Data quality, backups, archive upload |
| Engineering | DataStore infrastructure, versioning |
| IRB Coordinator | Consent records, PHI oversight |

**Budget:** [PLACEHOLDER — storage costs, archive deposit fees]
