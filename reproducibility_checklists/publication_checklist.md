# Publication Reproducibility Checklist

**Use:** Complete before submitting to any journal or conference.
**Standard:** Aligned with TOP Guidelines (Transparency and Openness Promotion).

---

## DATA

- [ ] All datasets described with version/date/source in Methods
- [ ] De-identified data deposited in public archive
  - [ ] Archive name and DOI/URL documented
  - [ ] Data dictionary included
  - [ ] Access restrictions documented (if any)
- [ ] Data availability statement included in manuscript

---

## CODE

- [ ] All analysis code in public repository (GitHub/Zenodo)
  - [ ] Repository URL in manuscript
  - [ ] Repository tagged at submission version
  - [ ] DOI via Zenodo (preferred)
- [ ] README includes:
  - [ ] System requirements
  - [ ] Installation instructions
  - [ ] Step-by-step reproduction of all figures/tables
  - [ ] Expected runtime
- [ ] `requirements_lock.txt` (pinned deps) included
- [ ] Random seeds documented and set

---

## STATISTICS

- [ ] All tests pre-specified (or post-hoc labelled exploratory)
- [ ] Multiple comparison correction applied and documented
- [ ] Effect sizes reported for all primary outcomes
- [ ] Confidence intervals reported (not just p-values)
- [ ] Sample size justification included
- [ ] Missing data handling described

---

## FIGURES AND TABLES

- [ ] All figures reproducible from committed code + deposited data
- [ ] Figure source data available in supplement or archive
- [ ] No manually created figures — all programmatic
- [ ] Figure scripts committed and tested on clean environment

---

## METHODS COMPLETENESS

- [ ] Participant inclusion/exclusion fully specified
- [ ] Measurement instruments described (sensor model, rate, placement)
- [ ] Data collection protocol referenced
- [ ] Feature extraction formulas provided
- [ ] Model training fully described (architecture, hyperparameters, loss)
- [ ] Evaluation protocol specified (CV scheme, split)

---

## IRB AND ETHICS

- [ ] IRB approval statement with protocol number and institution
- [ ] Informed consent statement included
- [ ] Clinical trial registration (if applicable)
- [ ] Data sharing consent covers planned archive

---

## REPORTING GUIDELINES

- [ ] Appropriate guideline identified:
  - [ ] CONSORT (RCTs)
  - [ ] STROBE (observational)
  - [ ] STARD (diagnostic accuracy)
  - [ ] TRIPOD (prediction model)
- [ ] Checklist completed and attached as supplement

---

## FINAL REVIEW

- [ ] All authors reviewed final manuscript
- [ ] All claims supported by cited evidence or own data
- [ ] No undisclosed conflicts of interest
- [ ] ICMJE authorship criteria satisfied
- [ ] Acknowledgements include all grant numbers
