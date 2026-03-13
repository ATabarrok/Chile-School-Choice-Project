# Chile School Competition — Dataset Guide

*Last updated: 2026-03-13 | Data vintage: 2024 SIMCE + Mineduc Enrollment*

---

## Contents

1. [Source Files](#1-source-files)
2. [File Encodings & Delimiters](#2-file-encodings--delimiters)
3. [Key Variables by File](#3-key-variables-by-file)
4. [Sector Classification](#4-sector-classification)
5. [Grade → Enrollment Column Mapping](#5-grade--enrollment-column-mapping)
6. [Score Suppression Rules](#6-score-suppression-rules)
7. [Aggregation Logic](#7-aggregation-logic)
8. [Constructed Variables](#8-constructed-variables)
9. [Coverage & Missingness (2024)](#9-coverage--missingness-2024)
10. [Score Benchmarks](#10-score-benchmarks)
11. [Edge Cases & Anomalies](#11-edge-cases--anomalies)
12. [Pipeline Gotchas](#12-pipeline-gotchas)
13. [Data Gaps](#13-data-gaps)

---

## 1. Source Files

```
Chile _ Education Data _ 2024 _ SIMCE & Enrollment\
│
├── SIMCE Data\
│   ├── Simce+4to+basico+2024\4B\
│   │   ├── Archivos CSV (Planos)\simce4b2024_rbd_preliminar.csv      ← school level
│   │   ├── Archivos CSV (Planos)\simce4b2024_comuna_preliminar.csv   ← commune level (official)
│   │   └── simce4b2024_GLOSAS_web_preliminar.xlsx                    ← 3-col metadata, 1 sheet only
│   ├── Simce+6to+basico+2024\6B\  (same structure)
│   └── Simce+2do+medio+2024\2M\   (same structure)
│
└── Enrollment Data\
    └── Resumen-Matricula-UE-2024\
        ├── 20241002_Resumen_matrícula_UE_2024_20240430_PUBL.csv  ← main file
        └── Frecuencia_Resumen_Oficial_Matrícula_UE_2024.xlsx     ← frequencies only
```

**Important:** All SIMCE files are labeled `_preliminar`. Final published values may differ slightly.

---

## 2. File Encodings & Delimiters

| File | Delimiter | Encoding | Import command note |
|------|-----------|----------|---------------------|
| SIMCE RBD CSVs | `;` (semicolon) | Latin-1 | `import delimited, delim(";") encoding("latin1")` |
| SIMCE commune CSVs | `;` (semicolon) | Latin-1 | same |
| Enrollment CSV | `;` (semicolon) | UTF-8 BOM | `import delimited, delim(";") encoding("utf-8")` |
| GLOSAS XLSX | — | — | `import excel, firstrow` — only Sheet1 exists |

The enrollment file has a UTF-8 BOM; using `encoding("utf-8")` handles it. The SIMCE files must be read as Latin-1 or accented characters corrupt.

---

## 3. Key Variables by File

### SIMCE RBD files (school level)

| Variable | Description |
|----------|-------------|
| `rbd` | School ID |
| `agno` | Year (2024) |
| `cod_com_rbd` | Commune code (5-digit) |
| `cod_depe1` | Old dependency: 1=Mun, 2=PS, 3=PP, 4=Corp, 5=SLEP |
| `cod_depe2` | New SLEP-aware dependency — **use this one** |
| `noaplica` | Suppression flag (1 = excluded from SIMCE; score missing) |
| `prom_lect{grade}_rbd` | Mean reading score (e.g. `prom_lect4b_rbd`) |
| `prom_mate{grade}_rbd` | Mean math score |
| `nalu_lect{grade}_rbd` | Tested students — reading (use as weight) |
| `nalu_mate{grade}_rbd` | Tested students — math (use as weight) |
| `palu_eda_ins` | % Insuficiente (lowest level) |
| `palu_eda_ele` | % Elemental |
| `palu_eda_ade` | % Adecuado (highest public level; no "Avanzado" in 2024) |

### SIMCE commune files (official aggregates — use for validation only)

Same naming convention. Used in T4 validation to confirm RBD→commune aggregation.

### Enrollment CSV

| Variable | Description |
|----------|-------------|
| `AGNO` | Year |
| `RBD` | School ID (matches SIMCE `rbd`) |
| `COD_DEPE` / `COD_DEPE2` | Dependency codes — use `COD_DEPE2` |
| `COD_ENSE` / `COD_ENSE2` | Education level code |
| `MAT_GRA_1`–`MAT_GRA_10` | Grade-specific enrollment within a COD_ENSE row |
| `MAT_TOTAL` | Total enrollment for that row |
| `RURAL_RBD` | Rural flag |
| `NOMBRE_SLEP` | SLEP name if applicable |

One school can have **multiple rows** (one per COD_ENSE). Must aggregate across rows.

---

## 4. Sector Classification

**Always use `cod_depe2` / `COD_DEPE2`** — `cod_depe1` predates the SLEP system.

| Code | Sector | Research group |
|------|--------|----------------|
| 1 | Municipal | Public |
| 2 | Particular subvencionado (PS) | Subsidized private |
| 3 | Particular pagado (PP) | Paid private |
| 4 | Corp. adm. delegada | Public |
| 5 | SLEP | Public |

**Official 2024 national shares** (tolerance ±0.25 pp — hard-stop validation):

| Sector | Share |
|--------|-------|
| Municipal | 28.9% |
| PS | 54.1% |
| PP | 9.5% |
| Corp | 1.2% |
| SLEP | 6.3% |

> If your derived shares fall outside ±0.25 pp of these, the sector coding or enrollment join is wrong.

---

## 5. Grade → Enrollment Column Mapping

To extract grade-specific enrollment from the multi-row enrollment file:

| Grade | `MAT_GRA_*` column | Relevant `COD_ENSE` values |
|-------|--------------------|----------------------------|
| 4° básico | `MAT_GRA_4` | 110, 111, 160, 163, 165, 167, 168 |
| 6° básico | `MAT_GRA_6` | 110, 111, 160, 163, 165, 167, 168 |
| II° medio | `MAT_GRA_2` | 310 (HC), 410 (TP), 510, 560 |

Filter to these COD_ENSE values first, then sum the relevant MAT_GRA column across rows per school.

---

## 6. Score Suppression Rules

- `noaplica == 1`: school did not sit SIMCE (too small, exempted, etc.). **Score is missing and weight must be set to zero** — not missing.
- Setting weight to zero (rather than dropping the row) is critical: dropping inflates the commune denominator with enrolled-but-not-tested students, biasing the weighted mean.
- After suppression handling: a commune cell where *all* schools are suppressed gets `score_mean = .` (missing), not zero.

---

## 7. Aggregation Logic

### School → Commune (within sector)

```
score_pub_c  = Σ(score_i × n_i | sector=public)  / Σ(n_i | sector=public)
score_subv_c = Σ(score_i × n_i | sector=PS)      / Σ(n_i | sector=PS)
score_paid_c = Σ(score_i × n_i | sector=PP)      / Σ(n_i | sector=PP)
score_mean_c = Σ(score_i × n_i | all sectors)    / Σ(n_i | all sectors)
```

**Weight priority:** `n_lect` or `n_mate` (SIMCE tested count). Fall back to `enroll_grade` from enrollment file when SIMCE count is missing but score exists.

### Regression weights

Use `wt_total` (total tested students per commune-grade-subject cell) as `[aw=]` in regressions.

---

## 8. Constructed Variables

| Variable | Formula | Notes |
|----------|---------|-------|
| `share_private_broad` | `(enroll_subv + enroll_paid) / enroll_total` | Main treatment variable |
| `share_subv` | `enroll_subv / enroll_total` | PS share |
| `share_paid` | `enroll_paid / enroll_total` | PP share |
| `share_public` | `enroll_pub / enroll_total` | Implied by 1 − broad |
| `gs_fe` | `grade_std + "_" + subject` | Grade×subject FE absorb variable |

Shares sum to ≤ 1 (SLEP/corp in denominator). Small deviations from 1 are normal.

---

## 9. Coverage & Missingness (2024)

### Commune cells by grade × subject

| Grade | Subject | Cells |
|-------|---------|-------|
| 4B | Lectura | 344 |
| 4B | Matemática | 344 |
| 6B | Lectura | 345 |
| 6B | Matemática | 345 |
| 2M | Lectura | 335 |
| 2M | Matemática | 335 |
| **Total** | | **2,048** |

345 unique communes. 2M has 10 fewer cells — smaller commune coverage for secondary.

### Missingness in `panel_commune_grade_subj.dta`

| Variable | Missing | % |
|----------|---------|---|
| `score_mean` | 3 | 0.1% |
| `score_pub` | 7 | 0.3% |
| `score_subv` | 534 | **26.1%** |
| `score_paid` | 1,548 | **75.6%** |
| `share_*` | 14 | 0.7% |
| `enroll_total` | 0 | 0% |

`score_subv` and `score_paid` are heavily missing because most communes have few or no PS/PP schools at a given grade. This is expected — not a data error.

---

## 10. Score Benchmarks

### Mean SIMCE scores by sector (Lectura, commune-enrollment-weighted, 2024)

| Grade | All | Public | PS | PP |
|-------|-----|--------|----|----|
| 4B | 278.0 | 269.3 | 277.9 | 303.9 |
| 6B | 249.2 | 239.2 | 250.1 | 279.9 |
| 2M | 249.1 | 237.3 | 251.8 | 286.3 |

- PP schools score ~25–35 points above public in every grade and subject.
- PS schools score ~5–15 points above public.
- Private mean > public mean in **79.6%** of commune cells.
- Valid score range: [150, 500]. Scores outside [150, 380] are rare (3 cells) and likely reflect very small suppressed cells.

---

## 11. Edge Cases & Anomalies

### High private-share communes (4B, top 5)

| Commune | share_broad | share_subv | share_paid | score_all |
|---------|-------------|------------|------------|-----------|
| 13115 (Las Condes) | 0.940 | 0.204 | 0.736 | 302.3 |
| 1107 | 0.902 | 0.902 | 0.000 | 264.8 |
| 8103 | 0.891 | 0.777 | 0.114 | 287.8 |
| 13132 (Vitacura) | 0.862 | 0.028 | 0.834 | 310.9 |
| 13114 (Lo Barnechea) | 0.855 | 0.125 | 0.730 | 307.6 |

- 30 cells have `share_paid > 0.50` — nearly all in greater Santiago.
- High-paid communes (Vitacura, Las Condes) have dramatically different composition from high-PS communes.

### Known data quirks

- Two 2M schools have SIMCE mate scores of 422 and 426 — legitimate outliers, not suppression artifacts. Score valid range for the pipeline is [100, 500], not [100, 400].
- `score_paid` at the commune level is unreliable for communes with only 1–2 PP schools (small-cell noise). Use with caution in decomposition tables.

---

## 12. Pipeline Gotchas

Hard-won lessons from building scripts 01–09:

| Issue | Symptom | Fix |
|-------|---------|-----|
| `/*.gph` inside `/* */` block comment | All code after the comment header silently skipped; `log using` never reached | Never put `/*` inside a block comment. Use `[gph files]` instead of `*.gph` |
| `string(x, "%.1f")` | `r(198) invalid syntax` | Stata requires explicit width: `"%5.1f"`, `"%8.3f"` etc. |
| `distinct` package | `r(199) command not found` | Use `quietly tab varname` + `r(r)` instead |
| `blabel(bar, format() suffix())` | `r(198)` | `suffix()` not a valid sub-option; drop it |
| `eststo clear` mid-script | `r(111) estimation result not found` for later `coefplot`/`esttab` | Re-run and re-store estimates immediately before use |
| `sector_final` | `r(111) variable not found` | Variable is named `sector` in `panel_school_grade.dta` |
| `keepusing()` in merge | Post-merge regression fails on missing variable | Add all required variables to `keepusing()` list |
| Weight = missing for suppressed schools | Weighted mean deflated (denominator includes non-tested enrollment) | Set weight = 0, not missing, when `noaplica == 1` |
| T4 commune merge | Grade mismatch — official commune file is grade×commune | Filter to correct grade before merging on commune code alone |
| Batch mode log | Nothing in batch `.log` except code echoes | Execution output goes only to user log (`log using`). Absent user log → code never ran |

---

## 13. Data Gaps

These variables would materially improve the analysis but are unavailable:

| Variable | Why it matters |
|----------|----------------|
| SEP subvention rate per school | Key confounder — PS schools with high SEP serve poorer students |
| FICOM / fee data | Identifies pricing heterogeneity within PP sector |
| Multi-year SIMCE (2012–2023) | Needed for true commune + year panel FE identification |
| Student-level SIMCE | Restricted file; would allow individual SES controls |

**Panel identification note:** With 2024 only, commune FE absorbs cross-commune variation; identification comes from within-commune differences across grades (4B vs. 6B vs. 2M private shares). This is weaker than time-series identification. True panel requires ≥ 2 years.

---

*Generated from pipeline run 2026-03-13. Scripts: `scripts/00_setup.do` – `scripts/09_robustness.do`.*
