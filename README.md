# us_hmda_mortgage_origination_xs (V4)

HMDA Mortgage Origination Database → 미국 mortgage lender XS forward CAR + 분기 EPS surprise (lender market share Δ + denial rate by race XS).

## Status
Phase 0 entry — bootstrapped 2026-06-10. iter 14 V-batch. Rule 9 LAUNCH-with-tag P(fail) 30-70%, LDS LIVE-DEPLOYABLE 5/7.

## Quick links
- SoT: `<internal>/meta-harness/audits/2026-06-10-V4-*.md`
- Spec: SPEC.md / CLAUDE.md

## Anchors (cite-table 정정 의무)
- **Primary**: Buchak-Matvos-Piskorski-Seru 2018 *JFE* 130(3):453-483
- **Secondary**: Bhutta-Hizmo-Ringo 2025 *JF* (DOI 10.1111/jofi.13444)
- **Adjacent**: Begley-Purnanandam 2021 *JFE* 141(1):48-65 (NOT RFS) + Avery-Brevoort-Canner 2007 *JRER* 29(4) (NOT REE)

## Stage 0 sub-gate (4종)
1. Anchor cite-table 정정
2. T6 FFIEC differentiation (origination vs balance-sheet, LLP/HTM lock)
3. U1 CFPB cohort overlap Bonferroni reservation
4. RSSD↔CRSP PERMNO mapping ≥70% + N-power quarterly ≥19

## Cohort
110+ public mortgage lender parents ✓ W3 PASS.
