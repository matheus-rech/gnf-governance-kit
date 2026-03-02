# Governance Overview — gnf-governance-kit

## Purpose

Provides the institutional infrastructure for GlobalNeuroFoundry to operate
as an IRB-compliant, reproducible, and NIH-fundable research programme.

## Kit Components

```mermaid
flowchart TD
    subgraph IRB
        A[irb_application_template.md]
        B[informed_consent_template.md]
    end

    subgraph Data
        C[gnf_data_flow.md]
        D[audit_spec.md]
    end

    subgraph Risk
        E[risk_register_template.md]
    end

    subgraph Repro
        F[experiment_checklist.md]
        G[publication_checklist.md]
    end

    subgraph Grant
        H[data_management_plan.md]
        I[resource_sharing_plan.md]
        J[r21_milestone_tracker.md]
        K[r33_milestone_tracker.md]
    end

    A & B --> Study[Research Study]
    C & D & E --> Study
    F & G --> Study
    H & I & J & K --> NIH[NIH Application]
```

## Usage by Lifecycle Stage

### Starting a New Study
1. Customise `irb_templates/irb_application_template.md` → submit to IRB
2. Customise `irb_templates/informed_consent_template.md` → IRB review
3. Populate `risk_register/risk_register_template.md`
4. Set up `milestone_templates/r21_milestone_tracker.md`

### Writing a Grant Application
1. `grant_appendix_material/data_management_plan.md` → NIH DMP section
2. `grant_appendix_material/resource_sharing_plan.md` → Resource Sharing section
3. `milestone_templates/` → Milestone Section of NIH application

### Ongoing Research
- Run `reproducibility_checklists/experiment_checklist.md` before/after each experiment
- Review `risk_register/` monthly; update Status column
- Update `milestone_templates/` as milestones are achieved

### Before Publication
- Complete `reproducibility_checklists/publication_checklist.md`
- Verify data deposited and DOI assigned
- Verify code repository tagged and Zenodo DOI assigned

## Relationship to Other GNF Repos

| Repo | Uses Governance Kit For |
|------|------------------------|
| gnf-core-foundry | Audit logging spec; data flow |
| gnf-stroke-biomarker-demo | IRB templates; reproducibility |
| gnf-adaptive-resolution | IP claim; reproducibility |
| gnf-rehab-lmic-prototype | LMIC IRB adaptation; data flow |
| gnf-surgical-skill-edge | OR privacy; IRB consent |
