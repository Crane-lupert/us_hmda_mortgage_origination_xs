# us_hmda_mortgage_origination_xs — V4

**ID**: V4 — HMDA Mortgage Origination Database → mortgage lender XS forward CAR + 분기 EPS surprise
**Status**: Phase 0 entry (bootstrapped 2026-06-10)
**Anchor classification**: SUBSTANTIAL 4/6 (Buchak-Matvos-Piskorski-Seru 2018 JFE 130(3):453-483 PRIMARY + Bhutta-Hizmo-Ringo 2025 JF DOI 10.1111/jofi.13444 + Begley-Purnanandam 2021 JFE 141(1):48-65 [NOT RFS] + Avery-Brevoort-Canner 2007 JRER 29(4) [NOT REE])
**Bayesian prior LAYER A LOCKED**: ~30-40% (SUBSTANTIAL anchor + LDS 5/7 LIVE-DEPLOYABLE)
**Phase 0 duration**: 10-14 days, $0-100 LLM
**Rule 9 verdict**: LAUNCH-with-tag (P(HARD KILL fire) ~30-70%, WARNING bracket)

## Source-of-truth pointers
- Pre-bootstrap review: `<internal>/meta-harness/audits/2026-06-10-V4-hmda-mortgage-origination-bootstrap-review.md`
- Autopilot prompt SoT: `<internal>/meta-harness/audits/2026-06-10-V4-autopilot-prompt.txt`
- Launch SPEC SoT: `<internal>/meta-harness/audits/2026-06-10-V4-launch-spec.md`

## CRITICAL — V4 Stage 0 sub-gate (사용자 명시 2026-06-10, 4종 의무)

1. **Anchor cite-table 정정** — Day 1 evidence audit: Begley-Purnanandam 2021 JFE 141(1):48-65 (NOT 2018 RFS) + Avery 2007 JRER (NOT REE) + Hertzberg-Liberti-Paravisini cite scope 제거 (Argentine credit registry 무관)
2. **T6 FFIEC adjacent differentiation** — V4 = origination flow (loan-application level, ex-ante volume/denial); T6 = balance-sheet (LLP/NPL residual, ex-post). Lock C 안 T6 LLP/HTM/uninsured variable 사용 금지 lock
3. **U1 CFPB Consumer Complaint multiple-testing reservation** — U1 cohort 150-300 vs V4 cohort 110+ overlap ~60-80 firms; Bonferroni 사전 reservation 의무 (portfolio-level FDR control)
4. **RSSD↔CRSP PERMNO mapping ≥70% + N-power quarterly ≥19** — public bank-holding ~95% (NIC NPW), non-bank originator ~70% manual override; T6 banking pod CECL Bonferroni-fail Q1 2020-Q4 2025 lesson 직접 inheritance test

## Data source
- HMDA + LAR: ffiec.cfpb.gov/data-browser/ + CFPB HMDA Platform; 4,908 institutions 2024
- Free bulk CSV + REST API; 1990~ 현재 (post-2018 expanded fields)

## Operational guardrails (P1 anti-pattern only)
### Strict 3 binary anti-pattern (KILL)
1. **Lock F US-data deterministic violation** → KILL
2. **Lock C pre-reg sign / 12-cell post-hoc / T6 LLP/HTM variable 사용 violation** → KILL
3. **Data-validity HARD KILL** (graduated 3-tier):
   - **V4-11(a)** Lock F clean + HMDA bulk + RSSD/non-bank mapping ≥70% + N-power quarterly ≥19 → binary clean / fire
   - **V4-11(b)** Bonferroni-12 → **Bonferroni-24 ESCALATED** (Day-1 2026-06-10 audit §H lock: U1 overlap ~100/110 ≥60 → portfolio-level FDR); cells ≥3/12 |t|>**3.09** (was 2.78; α=0.05/24=0.00208 two-sided) — 3 metric [market share Δ / denial rate Δ / origination volume Z-90d] × 2 cohort × 2 forward: PASS ≥3 / BORDERLINE 2 / KILL ≤1
   - **V4-11(c)** Net Sharpe post-15bps ≥0.30: PASS / BORDERLINE 0.21-0.29 / KILL <0.21
   - **V4-11(d)** Anchor faithfulness ≥SUBSTANTIAL via Buchak 2018 JFE + Bhutta 2025 JF transfer

## 4-layer governance (mandatory)
### (a) WRDS access — local dump path only (Rule 6)
- `<wrds-dump>/output/dump/` — `crsp_a_stock.dsf_v2` + `comp_na_daily_all.funda`
- HMDA = US gov direct (FFIEC + CFPB)
### (b) LLM call — portfolio-coordination only (Rule 6)
- $0-100 (Strategy D optional)
### (c) External-API reachability (Rule 7)
- ffiec.cfpb.gov + cfpb.gov public; Day-0 CDP corroboration 권고
### (d) As-of date semantics (Rule 8 vendored asof)
- HMDA filing_date → equity event window T+1; sort-stable on (Respondent_ID/LEI, filing_date)

## Skills imported
@<internal>/meta-harness/skills/karpathy-guidelines/SKILL.md
@<internal>/meta-harness/skills/abandon-criteria/SKILL.md
@<internal>/meta-harness/skills/drift-watchdog/SKILL.md
@<internal>/meta-harness/skills/protected-long-task/SKILL.md
@<internal>/meta-harness/skills/inter-repo-autonomy/SKILL.md
@<internal>/meta-harness/skills/repo-autonomy-overnight/SKILL.md

## §0.4 Risks + Distinct value-add

### Distinct value-add (1/3 PASS marginal — anchor novelty axis Stage 0 의무)
- Post-2018 expanded fields + denial-rate-by-race + algorithmic-fairness angle = Bhutta-Hizmo-Ringo 2025 와 다른 axis 확보 (Stage 0 verify)
- 자연 cohort 110+ public mortgage lender ✓ W3 PASS

### 4 critical risks
1. **T6 banking pod CECL Bonferroni-fail inheritance** (Stage 0 sub-gate 4) — N-power quarterly ≥19 verify
2. **Anchor saturation HIGH** — Buchak/Bhutta/Begley dominant
3. **U1 CFPB cohort overlap multiple-testing FDR control**
4. **Axis 7 post-publication forward value** (Bhutta 2025 recent)

### Y1 anomaly framing (NOT applicable)
V4 = SUBSTANTIAL anchor + 사용자 origin (option A). Anchor-free 아님.

## Public push gate
- `gh push` / `git push` 금지

## Cross-reference
- `<internal>/meta-harness/CLAUDE.md` — governance hub
- `<internal>/meta-harness/docs/portfolio-research-rules.md` §1.5 + §1.5.11
- T6 FFIEC sister: `<internal>/us_bank_cecl_lossprovision_xs/` differentiability lock

**End of CLAUDE.md (≤200 lines).**
