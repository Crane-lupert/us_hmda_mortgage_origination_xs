# V4 us_hmda_mortgage_origination_xs — Launch SPEC

- Date: 2026-06-10
- Batch: Iter 14 V-batch CLEAN LAUNCH-WITH-TAG
- Repo (예정): `<internal>/us_hmda_mortgage_origination_xs/`
- Verdict: **LAUNCH-with-tag** (Rule 9 P(fail) 30-70%, LDS 5/7 LIVE-DEPLOYABLE, SUBSTANTIAL 4/6)
- Pod 후보: Banking / Mortgage Origination XS (post-2018 HMDA expanded fields)

## §0 정체

### §0.1 Identity
- ID: V4
- Repo: `us_hmda_mortgage_origination_xs`
- Class: discovery (Gate G)
- Data jurisdiction: US (HMDA 공개 + WRDS Compustat/CRSP dump)
- Cost floor: T7 PASS

### §0.2 Cohort
- 110+ publicly-traded mortgage lender parents
  - Non-bank originators: UWMC / RKT / PFSI / MR / LDI / NMRH + small-cap
  - Bank-holdings: top 80 mortgage-active (Compustat × HMDA RSSD 매칭)

### §0.3 HARD KILL gates ({ID}-11)

- **V4-11(a) 데이터 무결성** (graduated 3-tier):
  - Lock F PASS (§8 grep clean)
  - HMDA LAR bulk CSV reachable (urllib + Real-browser corroboration via `templates/external-api-reachability-corroboration.py` 양식 양식 fallback)
  - RSSD↔PERMNO mapping ≥70% (BORDERLINE 49-70%, KILL <49%)
  - N-power quarterly ≥19 (BORDERLINE 13-19, KILL <13)
  - WRDS dump-inspection snapshot (Day-0): `comp_na_daily_all.funda` + `crsp_a_stock.dsf` REAL ≥1KB stub-detect
  - **PROHIBITION (4-layer)**: `wrds.Connection()` 금지 + `OPENROUTER_API_KEY` direct lookup 금지 (shared_utils 경유 의무) — autopilot PROHIBITIONS + 외부 CLAUDE.md guardrails + `.claude/settings.json` deny list 동시 명시
- **V4-11(b) Bonferroni-12 → Bonferroni-24 ESCALATED** (Day-1 audit 2026-06-10 sub-gate 3 reservation 활성화):
  - 3 metric: market share Δ / denial rate Δ (race-controlled) / origination volume Z-90d
  - 2 cohort: bank-holdings / non-bank originators
  - 2 forward: 30d CAR / 90d CAR
  - Base cells = 12; portfolio-level FDR escalation = 24 (V4 12 + U1 12 joint)
  - U1 cohort overlap ~100/110 (≈91%) > 60 floor → Bonferroni-24 LOCKED
  - **t-critical revised: |t| > 3.09** (α=0.05/24=0.00208, two-sided; was 2.78)
  - V4-alone PASS gate: ≥3/12 cells |t|>3.09 / BORDERLINE 2/12 / KILL ≤1/12
  - Joint V4+U1 PASS gate: ≥3/24 cells |t|>3.09 / BORDERLINE 2/24 / KILL ≤1/24
  - SoT: `audits/v4_day1_evidence.md` §H
- **V4-11(c) Net Sharpe** post-15bps ≥0.30 (BORDERLINE 0.21-0.30, KILL <0.21)
- **V4-11(d) Anchor faithfulness** ≥SUBSTANTIAL via Buchak 2018 JFE + Bhutta 2025 JF mechanism transfer; PARTIAL/MECHANICAL → FROZEN-TWO-LAYER

### §0.4 Bayesian prior + risks (Rule 9 P(fail))
- Prior: 30-70% LAUNCH-with-tag
- 위험 노드:
  1. RSSD↔PERMNO non-bank mapping 70% floor (T6 banking pod CECL fail 직접 inheritance)
  2. U1 cohort overlap → portfolio-level FDR escalation 가능
  3. Anchor novelty axis 1/3 marginal (Bhutta 2025 axis 충돌 risk)
  4. HMDA reporting threshold 변경 (2018-2022 institutional coverage drift)

## §1 Anchor verification (cite-table 정정 의무)

| # | Author-Year | Venue | DOI/ID | Status |
|---|---|---|---|---|
| A1 | Buchak-Matvos-Piskorski-Seru 2018 | *JFE* 130(3):453-483 | 10.1016/j.jfineco.2018.03.011 | VERIFIED PRIMARY |
| A2 | Bhutta-Hizmo-Ringo 2025 | *Journal of Finance* | 10.1111/jofi.13444 | VERIFIED (2024 WP → 2025 JoF) |
| A3 | Begley-Purnanandam 2021 | *JFE* 141(1):48-65 | (정정) | VERIFIED (사용자 RFS 2018 오류 → JFE 2021) |
| A4 | Avery-Brevoort-Canner 2007 | *Journal of Real Estate Research* 29(4):351-380 | (정정) | VERIFIED (사용자 REE 오류 → JRER) |

**Hertzberg-Liberti-Paravisini scope 제거**: Argentine credit registry 무관 (HMDA US mortgage 와 별 mechanism). cite-table 명시 의무.

- Anchor faithfulness: **SUBSTANTIAL 4/6** (HMDA-finance literature dense; venue cite-table 정정 의무)

## §2 Mechanism

- 가설: Lender (Respondent ID/LEI) market share Δ + denial-rate-by-race XS + origination volume Z-90d → 분기 EPS surprise + 다음 30d/90d CAR XS
- 경로:
  1. HMDA LAR annual full → 분기 close-form 추정 (CFPB Dynamic data)
  2. lender level aggregate → RSSD/LEI → CRSP PERMNO via NIC NPW + manual non-bank override
  3. cross-section forward CAR (Fama-French 5 + momentum control)
- 새 layer: post-2018 HMDA expanded fields (debt-to-income / loan-to-value / property type / age) + denial-rate-by-race + algorithmic-fairness angle

## §3 Novelty 3-axis

- 방법론 N / 데이터 N / layer **Y** (post-2018 expanded fields + fairness axis = Bhutta 2025 와 다른 axis)
- 종합: 1/3 marginal → Stage 0 anchor novelty axis verification 의무 (Stage 0 sub-gate 1-4)

## §4 Stage 0 sub-gate (4종 CRITICAL — Phase 0 진입 전 모두 PASS)

상세는 `<internal>/meta-harness/audits/2026-06-10-V4-hmda-mortgage-origination-bootstrap-review.md` §4 참조.

1. **V4-Stage0-1** Anchor cite-table 정정 (Begley 2021 JFE / Avery 2007 JRER / Hertzberg scope 제거)
2. **V4-Stage0-2** T6 FFIEC differentiation (origination flow vs balance-sheet 분리; T6 변수 사용 0건)
3. **V4-Stage0-3** U1 cohort overlap reservation (≥60 overlap 시 Bonferroni-24 escalation)
4. **V4-Stage0-4** RSSD↔PERMNO mapping ≥70% + N-power quarterly ≥19

## §5 Data layout

```
<internal>/us_hmda_mortgage_origination_xs/
  ├─ data/
  │   ├─ hmda_lar/                 # CFPB bulk CSV (annual 2018-2024)
  │   ├─ hmda_dynamic/             # CFPB Dynamic snapshot (quarterly proxy)
  │   ├─ rssd_permno_mapping.csv   # NIC NPW + manual non-bank override
  │   └─ asof-manifest/            # vendored bootstrap (per CLAUDE.md)
  ├─ _vendored/
  │   ├─ asof.py
  │   └─ asof_manifest/
  ├─ src/
  │   ├─ hmda_etl.py
  │   ├─ lender_xs_signal.py
  │   ├─ forward_car.py
  │   └─ bonferroni_12.py
  ├─ audits/
  │   ├─ v4_day1_evidence.md
  │   └─ v4_phase0_results.md
  └─ CLAUDE.md
```

## §6 LDS 7-axis (preliminary 5/7 LIVE-DEPLOYABLE)

| Axis | Verdict |
|---|---|
| 1 Signal freq ≥12/yr | PASS (annual + dynamic quarterly proxy) |
| 2 Alpha decay 1d/20d CAR <70% | BORDERLINE |
| 3 Daily-intraday match | PASS |
| 4 Cohort ≥30 diverse | PASS (110+) |
| 5 Cost regime realistic | PASS (15bps post-cost) |
| 6 Regulatory stability | PASS (federal HMDA stable 2018-) |
| 7 Post-pub forward value | BORDERLINE (Buchak 2018 cite high but lender-XS forward CAR axis fresh) |

**Verdict: 5/7 LIVE-DEPLOYABLE LAUNCH OK**

## §7 Inheritance / cross-portfolio

- **T6 banking pod CECL Bonferroni-fail Q1 2020-Q4 2025**: N-power quarterly 사전 검증 의무 (Stage 0 sub-gate 4)
- **U1 CFPB Consumer Complaint cohort overlap**: portfolio-level FDR escalation (Stage 0 sub-gate 3)
- **T6 FFIEC variable scope 분리**: origination flow vs balance-sheet (Stage 0 sub-gate 2)

## §8 Outcome taxonomy

- Stage 0 4 sub-gate 모두 PASS + Gate A-D 모두 PASS → **LAYER A LOCKED**
- Stage 0 1+ FAIL → **ABANDONED-pre-Phase0**
- Gate A FAIL → **ABANDONED-pre-Phase0**
- Gate B/C/D 1 FAIL → **FROZEN-TWO-LAYER**
- Gate B+C 모두 KILL → **CONFIRMED-FAIL-TRADING**

## §9 Deliverables

1. `audits/v4_day1_evidence.md` (Day 1)
2. `audits/v4_phase0_results.md` (Gate A-D + Bonferroni-12 cell table)
3. `<internal>/meta-harness/audits/{date}-V4-{outcome}-close-report.md` (autopilot 자동 §1-6)

## §10 Budget

- LLM ≤ $20 / Wall-clock ≤ 72h / Halt-and-reflect Stage 0 sub-gate fail 즉시

## §11 Cross-reference

- Bootstrap review: `<internal>/meta-harness/audits/2026-06-10-V4-hmda-mortgage-origination-bootstrap-review.md`
- Autopilot prompt SoT: `<internal>/meta-harness/audits/2026-06-10-V4-autopilot-prompt.txt`
- Close-report 위치 (mandatory): `<internal>/meta-harness/audits/{date}-V4-{outcome}-close.md`
