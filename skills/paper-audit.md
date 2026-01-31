# Paper Data Audit Skill

Comprehensive audit of paper data to ensure all numerical claims are traceable to experiment results.

## When to Use

- Before paper submission
- After adding new tables/figures
- After modifying experiment results
- During peer review response preparation

## Workflow

### Phase 1: Automated Validation

Run the paper data validator script:

```bash
cd /mnt/i/VULCA\ 2.0/VULCA2.0_Project
python scripts/paper_data_validator.py --paper $PAPER_NAME
```

Where `$PAPER_NAME` is one of:
- `paper1_framework` - VLM Evaluation Framework paper
- `paper2_dataset` - VULCA-Bench Dataset paper

### Phase 2: Manual Cross-Validation

For each major data category:

1. **Table Data**: Extract all tables, verify each cell against source JSON
2. **Figure Data**: Verify all data points in plots
3. **Inline Statistics**: Check all inline numbers (p-values, effect sizes, etc.)
4. **Derived Values**: Verify calculations (e.g., percentages, differences)

### Phase 3: Source Annotation

For any unannotated data points found:

1. Identify the source experiment file
2. Add `% @SOURCE: file.json:key` annotation above the data
3. Re-run validation to confirm

### Phase 4: Generate Audit Report

Create a comprehensive report:

```markdown
# Paper Data Audit Report: {paper_name}
Date: {date}

## Summary
- Total data points: X
- Verified: Y
- Issues found: Z

## Verified Data
| Location | Value | Source |
|----------|-------|--------|
| ...      | ...   | ...    |

## Issues Found
| Location | Issue | Resolution |
|----------|-------|------------|
| ...      | ...   | ...        |

## Recommendations
- ...
```

## Source Annotation Reference

### Basic Annotation
```latex
% @SOURCE: robustness_matrix.json:model_rankings.gemini-pro.mean_score
Gemini-2.5-Pro achieves 4.02 final score.
```

### With Tolerance
```latex
% @SOURCE: calibration_results.json:overall_mae_improvement tolerance=0.5%
MAE improved by 5.2%
```

### Calculated Value
```latex
% @SOURCE: CALCULATED from robustness_matrix.json:cn_we_gap
% Formula: gap = cn_mean - we_mean = 3.611 - 3.785
Δ_{CN-WE} = -0.174
```

### External Citation
```latex
% @SOURCE: EXTERNAL cite:wang2024vlmbench
Previous work reports 78% accuracy.
```

## Key Data Sources (Verified 2025-12-23)

### Paper 1 (Framework) - Complete Mapping

| Data Category | Source File | Key Values |
|---------------|-------------|------------|
| VLM Rankings | `judge_robustness/robustness_matrix.json` | gemini=4.02, qwen3=3.99, claude=3.87 |
| Qwen3-VL Validation | `judge_robustness/qwen3_final_summary.json` | τ=1.0, n=4406 |
| Calibration (held-out) | `human_calibration/calibration_results.json` | MAE 0.457→0.433 (5.2%) |
| Calibration (in-sample) | `calibration/calibration_report.json` | MAE 47.6%↓, κ 25.4%↑ |
| Cross-Judge ICC | `cross_judge_validation/cross_judge_report.json` | overall=-0.50 |
| Human IAA | `data/human_calibration/real_annotations/iaa_report.json` | κ_w=0.39 |
| Weight Sensitivity | `robustness_analysis/weight_robustness.json` | ρ≥0.95 for w∈[0.3,0.5] |
| Adversarial Analysis | `adversarial_analysis/adversarial_analysis.json` | 4.1% rate |
| Balanced Validation | `balanced_validation/balanced_subset_report.json` | n=99/culture, 5 subsets |
| Culture Calibration | `acl_robustness/c1_culture_specific_calibration.json` | JP/CN/WE improve, IN/IS degrade |

### Paper 1 Tables

| Table | Source | Key Fields | Verified |
|-------|--------|------------|----------|
| tab:vlm_performance | robustness_matrix.json | model_rankings.*.mean_score | ✅ |
| tab:calibration | calibration_results.json | metrics_before/after.*.mae | ✅ |
| tab:culture_audit | c1_culture_specific_calibration.json | culture_specific_analysis.analysis.* | ✅ |
| tab:ranking_stability | [TO_BE_ADDED] | kendall_tau, top_k_agreement | ⚠️ |

### Paper 1 Figures

| Figure | Source | Key Fields | Verified |
|--------|--------|------------|----------|
| fig:cultural_gap | robustness_matrix.json | cn_we_gap.cn_mean, we_mean | ✅ |
| fig:tier_gap | cross_judge_report.json | agreement_metrics.*.icc | ✅ |
| fig:calibration | calibration_results.json | metrics_before/after | ✅ |
| fig:template-risk | adversarial_analysis.json | categories.fluent_but_wrong | ✅ |

### Paper 1 Inline Statistics

| Statistic | Source | JSON Path | Paper Value | Verified |
|-----------|--------|-----------|-------------|----------|
| κ_w (human-human) | iaa_report.json | overall.kappa_w | 0.39 | ✅ |
| ICC (cross-judge) | cross_judge_report.json | agreement_metrics.overall.icc | -0.50 | ✅ |
| Δ CN-WE | robustness_matrix.json | cn_we_gap.gap | -0.174 | ✅ |
| MAE improvement | calibration_results.json | improvement_summary.overall_improvement_pct | 5.2% | ✅ |
| τ (Qwen3-VL) | qwen3_final_summary.json | kendall_tau | 1.000 | ✅ |
| τ (GLM-4V) | robustness_matrix.json | correlation_metrics.claude_vs_glm4v.kendall_tau | 0.401 | ✅ |
| n evaluations | qwen3_final_summary.json | total_evaluations | 4406 | ✅ |
| adversarial_rate | adversarial_analysis.json | adversarial_rate | 4.1% | ✅ |
| n_per_culture | balanced_subset_report.json | config.n_per_culture | 99 | ✅ |

### Paper 2 (Dataset) - TO BE VERIFIED

| Data Category | Source File |
|---------------|-------------|
| Dataset Statistics | `dataset_stats.json` |
| Culture Distribution | `culture_distribution.json` |
| Quality Metrics | `quality_validation.json` |
| Annotation Agreement | `iaa_report.json` |

## Validation Checklist

### Pre-submission
- [x] All tables have @SOURCE annotations
- [x] All figures have @SOURCE annotations
- [x] All inline statistics have @SOURCE annotations
- [x] No "E004: Value mismatch" errors
- [x] No significant unannotated numbers
- [x] κ_w = 0.39 source verified (iaa_report.json)
- [x] Audit report generated and saved

### Data Source Verification
- [x] robustness_matrix.json - VLM rankings verified
- [x] calibration_results.json - MAE values verified
- [x] cross_judge_report.json - ICC values verified
- [x] qwen3_final_summary.json - τ and n verified
- [x] balanced_subset_report.json - subset config verified
- [x] adversarial_analysis.json - adversarial rate verified
- [x] iaa_report.json - human κ_w verified
- [x] c1_culture_specific_calibration.json - culture breakdown verified
- [ ] weight_robustness.json - TO BE VERIFIED

## Output

Save audit report to:
`experiments/results/audit_reports/paper{N}_audit_{date}.md`

## Last Audit

- **Date**: 2025-12-23
- **Status**: PASSED
- **Verified Data Points**: 25+
- **Issues Resolved**: κ_w=0.39 source identified
