# gnf-governance-kit

> **Layer 3 -- Institutional Maturity**
> IRB templates, data governance, reproducibility checklists,
> and grant appendix materials for GlobalNeuroFoundry.

---

## Status

![Status](https://img.shields.io/badge/status-active%20content-green)
![License](https://img.shields.io/badge/license-MIT-green)

**Current state:** Production-quality content ready for customisation and use.

---

## Purpose

Provides institutional maturity infrastructure:

- **IRB Templates** -- Application and informed consent for digital biomarker studies
- **Data Flow Diagrams** -- Mermaid-based data lifecycle diagrams
- **Risk Register** -- Structured risk tracking (technical, regulatory, clinical, operational)
- **Audit Logging Spec** -- Technical spec for audit trail compliance
- **Reproducibility Checklists** -- Experiment and publication checklists
- **Milestone Trackers** -- R21 and R33 grant milestone tracking
- **Grant Appendix Materials** -- NIH-style DMP and Resource Sharing Plan

---

## Structure

```
gnf-governance-kit/
+-- irb_templates/
|   +-- irb_application_template.md      <- Full IRB application structure
|   +-- informed_consent_template.md     <- Digital biomarker consent form
+-- data_flow_diagrams/
|   +-- gnf_data_flow.md                 <- Mermaid data lifecycle diagrams
+-- risk_register/
|   +-- risk_register_template.md        <- Risk table with mitigations
+-- audit_logging_specs/
|   +-- audit_spec.md                    <- Technical audit logging spec
+-- reproducibility_checklists/
|   +-- experiment_checklist.md
|   +-- publication_checklist.md
+-- milestone_templates/
|   +-- r21_milestone_tracker.md
|   +-- r33_milestone_tracker.md
+-- grant_appendix_material/
|   +-- data_management_plan.md
|   +-- resource_sharing_plan.md
+-- docs/
    +-- governance_overview.md
```

---

## Usage

1. **New study:** Customise `irb_templates/` -- replace `[PLACEHOLDER]` markers.
2. **Grant writing:** Copy `grant_appendix_material/` into NIH application sections.
3. **Risk management:** Populate `risk_register/` at project start; review monthly.
4. **Milestones:** Update `milestone_templates/` as milestones are reached.
5. **Reproducibility:** Run through `reproducibility_checklists/` before
   each experiment and before each submission.

---

## No Code Dependencies

This kit is documentation-only. No Python installation required.

---

## License

MIT (c) 2026 GlobalNeuroFoundry
