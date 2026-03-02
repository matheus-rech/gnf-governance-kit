# Audit Logging Specification — GlobalNeuroFoundry

**Version:** 1.0 | **Date:** 2026-03-01

---

## 1. Purpose

Supports: regulatory compliance (HIPAA, IRB, FDA 21 CFR Part 11),
research reproducibility, security incident response, and data integrity.

---

## 2. Audit Event Categories

| Category | Code | Description |
|----------|------|-------------|
| Data Access | DA | Any read of participant data |
| Data Write | DW | Any write of participant data |
| Data Export | DE | Any export outside the platform |
| User Authentication | AU | Login, logout, failed login |
| Configuration Change | CC | Changes to pipeline config/thresholds |
| Pipeline Run | PR | Start/stop of processing pipelines |
| Model Inference | MI | Invocation of any ML model |
| Sync Event | SE | Cloud sync start/success/failure |
| Privacy Budget | PB | Differential privacy epsilon updates |
| IRB/Governance | IG | Consent recorded, deviation, adverse event |

---

## 3. Required Fields per Audit Record

```json
{
  "event_id": "uuid-v4",
  "timestamp_utc": "ISO 8601",
  "event_category": "DA|DW|DE|AU|CC|PR|MI|SE|PB|IG",
  "event_type": "string",
  "user_id": "anonymised",
  "participant_id": "anonymised code (if applicable)",
  "resource_id": "dataset/model/file identifier",
  "action": "read|write|delete|execute|login|logout",
  "outcome": "success|failure|partial",
  "source_ip": "IPv4/IPv6 (hashed)",
  "pipeline_version": "semver",
  "details": {}
}
```

---

## 4. Retention

- Retained for 7 years (NIH data retention requirements)
- Append-only storage (no update/delete)
- Monthly SHA-256 integrity check

---

## 5. Access Control

- Readable by: PI, IRB coordinator, IT security (read-only)
- Not writable by any application process (append-only filesystem)
- Log access itself logged

---

## 6. Implementation Notes (gnf-core-foundry)

Implement `AuditLogger` class with:
- `log(event: AuditEvent) -> None` — append-only write
- `query(filters: dict) -> list[AuditEvent]` — compliance reporting
- `verify_integrity() -> bool` — SHA-256 chain verification

All gnf-* repos: `from gnf_core_foundry.audit import AuditLogger`
