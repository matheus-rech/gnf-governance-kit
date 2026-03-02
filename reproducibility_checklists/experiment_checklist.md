# Experiment Reproducibility Checklist

**Use:** Complete BEFORE starting and AFTER completing any experiment.

---

## PRE-EXPERIMENT

### Environment
- [ ] Python version matches pyproject.toml requirement
- [ ] All dependencies pinned (`pip freeze > requirements_lock.txt` committed)
- [ ] Fresh virtual environment created from requirements.txt
- [ ] Docker image tag recorded (if containerised)
- [ ] GPU/CPU spec documented (if performance-sensitive)

### Code
- [ ] All code committed — `git status` clean
- [ ] Commit hash recorded: `git rev-parse HEAD`
- [ ] Branch name documented
- [ ] External data dependencies identified and versioned

### Data
- [ ] Dataset version/hash recorded (SHA-256 of input files)
- [ ] Data source documented (DataStore path, download URL)
- [ ] Train/test/validation split seeds documented
- [ ] Preprocessing steps documented and versioned

### Random Seeds
- [ ] All seeds set and documented
  (`numpy.random.seed`, `torch.manual_seed`, etc.)
- [ ] Seeds committed to config file (not hardcoded in script)

### Experiment Configuration
- [ ] All hyperparameters in config file (YAML/JSON)
- [ ] Config committed to version control
- [ ] Output directory named with experiment ID and timestamp

---

## POST-EXPERIMENT

### Results
- [ ] All outputs saved to versioned output directory
- [ ] Results summarised in `experiments/exp_YYYYMMDD_ID/README.md`
- [ ] Key metrics recorded (accuracy, AUC, ICC, energy, latency)
- [ ] Comparison to baseline documented

### Reproducibility Verification
- [ ] Re-run from scratch on clean environment
  - [ ] Identical results — reproducible
  - [ ] Discrepancy — document cause (non-determinism? data update?)

### Artefacts
- [ ] Model weights saved with training config + dataset hash
- [ ] Plots saved as vector format (PDF/SVG) where possible
- [ ] Intermediate data saved if regeneration is expensive

### Documentation
- [ ] Notebook/script cleaned up and commented
- [ ] Experiment log updated with conclusions and next steps
- [ ] Surprising findings documented for team discussion

### Version Control
- [ ] Final code and config committed
- [ ] Results tagged: `git tag exp-YYYYMMDD-description`

---

## EXPERIMENT LOG TEMPLATE

```markdown
## Experiment: [SHORT NAME]
**Date:** YYYY-MM-DD
**Experimenter:** [Name]
**Commit:** [git hash]
**Branch:** [branch]

### Objective
[What are you testing?]

### Configuration
- Config: [path]
- Dataset: [path + SHA-256]
- Seeds: [list]

### Results
| Metric | Value | Baseline |
|--------|-------|---------|
| AUC | | |
| ICC | | |
| Energy (J) | | |

### Conclusions
[What did you learn?]

### Next Steps
[Follow-on actions]
```
