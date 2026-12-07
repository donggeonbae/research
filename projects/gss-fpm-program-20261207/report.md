# GSS-FPM follow-up program (E2–E9): what breaks the λ/2 ambiguity, where the method fails, and what the 2D physics buys

**Question.** GSS-FPM recovers the height of a reflective surface (silicon with an 80 nm SiO$_2$ film, 470 nm light, objective NA 0.28) from LED-array Fourier ptychographic images. Its hardest failure is a *branch error*: in reflection the phase changes by $4\pi\Delta h/\lambda$, so a height and the same height shifted by λ/2 = 235 nm give nearly the same images. This program asked six questions on the same specimen sets:
- what breaks this ambiguity (E2);
- whether three fixes help: a rigorous edge table in 2D (E5), a per-plateau λ/2 flip search (E6), and a non-local film model (E9);
- what each part of the 2D physics contributes (E8);
- where the method stops working as height, width and sidewall vary (E7).

**Answer.** On facet-model data (F) the full model rejects every λ/2 alias, and branch selection works. On rigorous multiple-scattering data (R) in 2D it does not:
- the forward-model mismatch is larger than the alias gap, so on every 2D R specimen some alias fits as well as the truth (E2);
- a search over λ/2 flips cannot fix this, because the model's own FIT prefers the wrong branch (E6);
- the two-interface film models tested here do not make the 2D forward model better; they make bright-field images about twice too bright (E9).

Two further findings:
- **Stage B:** walls and shadows change little, on F and R data alike (E8). The branch is already set by the wall-free stage A.
- **Operating envelope (E7):** the pipeline breaks at every step height above λ/2, in 1D rigorous and 2D facet data alike, and the flip search does not rescue it. Below λ/2 it holds, except for fine lines: half-pitch ≤ 600 nm on 1D R data, 300 nm on 2D F data.

| Exp. | Question | Verdict | Key number (Section) |
|---|---|---|---|
| E2 | Does the full facet model reject λ/2 aliases? | descriptive | F: 0 aliases kept on any set. R: 17/166 (D1), 5/17 (D2), 53/113 (v5) not rejected (§2) |
| E5 | Does the 1D edge table work in 2D? | **FAIL** | best variant better on 4/6 cases, 5 needed (§3) |
| E6 | Does a per-plateau λ/2 flip search fix branch errors? | **FAIL** | 0 branch cases improved (2 needed), 1 new branch case (§4) |
| E8 | What do walls, shadows and the film contribute? | descriptive | stage B without shadows / walls within +1.5 % (v4 F, D2 R); v5 R −5.5 % without walls; no film: every case breaks (§5) |
| E9 | Does a non-local (two-interface) film model fix the 2D forward model? | **FAIL** | D2 validation BF NRMSE 0.367 vs 0.121 current (§6) |
| E7 | Where does the pipeline break as H, width and taper vary? | descriptive | every H ≥ 240 nm breaks (1D R and 2D F); flip arm keeps 0 flips (§7) |

Protocol, with every amendment in its Log: `research/gss_fpm_program_protocol_2026-12-07.md`. Outputs: `runs/gss_fpm_program_2026-12-07/<experiment>/`. Numbers in this report: `reports/gss_fpm_program_20261207/numbers.json`.

## 1. Data sets and terms

- **v4 F:** 9 fresh 2D specimens on a 13 µm field, facet-model data (the v2 pipeline's confirmation set).
- **D1:** 24 1D edge specimens (blocks, stairs, double blocks and their transposed twins) on a 6.5 µm field. **R** = rigorous FMMAX data (multiple scattering), **F** = facet-model twin.
- **D2:** 4 dense 2D cells (period 1.625 µm, tiled 4 × 4), R and F.
- **v5:** 6 non-periodic 2D phase-hard specimens, bright-field only, R and F.
- **Branch error:** more than 1 % of the evaluated field is off by more than λ/4 = 117.5 nm.
- **FIT:** the calibrated Anscombe image loss the pipeline minimises; "own FIT" is the FIT of a reconstruction under the inversion's own model.
- **Pipeline:** v2 rule (PR → λ/2 window starts → stage A without walls → stage B with walls and shadows → lowest own FIT), run with the fast engine fe-2bct.

## 2. E2: the full model rejects every alias on F data, but not on R data

For each specimen the truth and a set of λ/2 aliases were scored with the full facet model (O3) on the set's own data. Aliases are the truth re-wrapped into the 9 PR windows, and single flat regions shifted by ±λ/2. An alias is *not rejected* when its FIT is at or below the truth's.

![E2 alias rejection](assets/fig1_e2_rejection.png)

**Figure 1.** Share of λ/2 aliases the full facet model does not reject. Blue: facet data (F). Orange: rigorous data (R). The labels give aliases not rejected and cases with at least one such alias. Source: `research/build_gss_fpm_program_report_20261207.py` (`fig_e2_rejection`). Artifact: `reports/gss_fpm_program_20261207/figures/fig1_e2_rejection.png`. Data: `runs/gss_fpm_program_2026-12-07/e2/summary.json`.

- **F data:** no alias survives on any set. The median alias FIT is 15× (v4), 14× (D1) and 46× (D2) above the truth's; v5 is the closest at 1.3×.
- **R data:** 17 of 166 aliases on D1 (6 of 24 cases), 5 of 17 on D2 (4 of 4 cases) and 53 of 113 on v5 (6 of 6 cases) fit as well as the truth.
- **Why:** on R data the truth itself is far from the noise floor (median truth FIT over the floor: 12 on D1, 54 on D2, 59 on v5, against about 2 on F data). The model mismatch is larger than the gap between the truth and its aliases.

![E2 by LED NA](assets/fig2_e2_na_bands.png)

**Figure 2.** Where the discrimination comes from: the relative FIT gap between alias and truth, per LED-NA band (median over aliases of the band's mean per-LED gap; symmetric log scale). Source: `research/build_gss_fpm_program_report_20261207.py` (`fig_e2_na`). Artifact: `reports/gss_fpm_program_20261207/figures/fig2_e2_na_bands.png`. Data: `runs/gss_fpm_program_2026-12-07/e2/summary.json` (`O3.mean_rel_gap_by_led_na`).

- The largest gap sits in the bright-field band NA 0.2–0.28 on every set except v5 R. LEDs near normal incidence barely discriminate.
- On v5 R the gap is about 0.01 in every band: no LED group separates the aliases.

![E2 sweep](assets/fig3_e2_sweep.png)

**Figure 3.** A 4 µm square of height H against its alias H − λ/2 on the v4 acquisition physics: image difference over the noise, per LED (median and maximum over 93 LEDs). Source: `research/build_gss_fpm_program_report_20261207.py` (`fig_e2_sweep`). Artifact: `reports/gss_fpm_program_20261207/figures/fig3_e2_sweep.png`. Data: `runs/gss_fpm_program_2026-12-07/e2/sweep.json`.

- For H = 30–210 nm the two images differ by 2.8–3.9× the noise at the median LED.
- At H = 240 nm (alias +5 nm) the median falls to 1.1×; only a few LEDs (up to 4.1×) still separate them. A step near λ/2 is almost invisible at normal incidence; the edges and high-NA LEDs carry it.

## 3. E5: the rigorous edge table does not carry over to 2D (FAIL)

The 1D edge table (a rigorous correction that halved the D1 error) was applied to the v5 2D specimens in four variants and checked against the FFT and POL rigorous references at 1250 terms. The gate needed a variant better than the `unpolarised` model against both references on 5 of 6 cases.

![E5](assets/fig4_e5_edge_table_2d.png)

**Figure 4.** Left: the best variant (`table-nocorner`) relative to `unpolarised`, per case and reference; 4 of 6 pass, 5 needed. Right: the current model's image error on plateau and corner pixels (FFT reference). Source: `research/build_gss_fpm_program_report_20261207.py` (`fig_e5`). Artifact: `reports/gss_fpm_program_20261207/figures/fig4_e5_edge_table_2d.png`. Data: `runs/gss_fpm_program_2026-12-07/e5/g1_e2d.json`.

- Variants: `table` 3/6, `table-nospec` 3/6, `table-nocorner` 4/6, `table-clamp` 3/6. **FAIL**; the edge table stays 1D-only.
- The 2D error sits in corner pixels: geomean NRMSE 0.19 (FFT) / 0.27 (POL) on corners against 0.064 / 0.092 on plateaus. Corner pixels are 62–64 % of each checker cell.

## 4. E6: a per-plateau λ/2 flip search does not fix branch errors (FAIL)

Starting from the pipeline's pick, each flat region was flipped by ±λ/2 and screened with the flat-facet full model; flips that screened better were refitted with stage B, singly and jointly. The gate needed fewer branch-error pixels on at least 2 of the cases whose pick has a branch error, no new branch case, and a geomean change of at most +3 % on v4, D1, D2 F and v5 F.

![E6](assets/fig5_e6_flip_search.png)

**Figure 5.** Left: best single-flip screening FIT over the pick's FIT, per run (53 runs; orange = R data). Right: own FIT after the stage-B refit over the pick's own FIT, for every refit; the one kept flip is marked. Source: `research/build_gss_fpm_program_report_20261207.py` (`fig_e6`). Artifact: `reports/gss_fpm_program_20261207/figures/fig5_e6_flip_search.png`. Data: `runs/gss_fpm_program_2026-12-07/e6/summary.json`.

- Screening improves in 8 of 53 runs, all on R data (D1 R 1, D2 R 2, v5 R 5). On F data no flip screens better.
- 8 of the 9 refits end with a higher own FIT than the pick (1.13–2.39×), so they are not kept.
- The one kept flip (v5 R offset_checker_hard-03, own FIT 0.997× the pick) is worse by the evaluator: height RMSE 24.1 → 30.6 nm, branch-error fraction 0.0098 → 0.0264. That is a new branch case.
- The two branch-error picks are not reached: D2 R checker-03 has no improving flip, and D2 R rounded-03 (36 % wrong branch) has no flat region under the registered rule (85 % of its pick is near an edge).
- **Reading:** on rigorous 2D data the own FIT itself prefers wrong-branch maps (consistent with E2), so a search that trusts the own FIT cannot fix them.

## 5. E8: walls and shadows in stage B change little, on F and R data

Each arm reruns stage B with one part of the physics removed, on v4 F and on the rigorous 2D sets D2 R and v5 R; stage A and the PR starts are shared with the full pipeline. `nofilm` removes the 80 nm film from the model (the data keep it) and reruns stages A and B.

![E8](assets/fig6_e8_ablation.png)

**Figure 6.** Geometric-mean height RMSE per arm, with branch-error cases (log scale): v4 F (9 cases), D2 R (4) and v5 R (6). Source: `research/build_gss_fpm_program_report_20261207.py` (`fig_e8`). Artifact: `reports/gss_fpm_program_20261207/figures/fig6_e8_ablation.png`. Data: `runs/gss_fpm_program_2026-12-07/e8/summary.json`, `e8/summary_rarms.json`.

- Full 5.28 nm; no shadows in stage B 5.36 nm (+1.5 %); no walls in stage B 5.28 nm (−0.1 %). No branch errors in any of the three. Each ablated arm picks the same start as the full pipeline in 8 of 9 cases.
- **nofilm:** 83.8 nm with branch errors in 9 of 9 cases. Its own FIT is 1.9–2.1, against 0.002–0.011 for the full model. The pipeline has no free intensity scale, so without the film the model cannot reach the data's brightness. This arm mostly measures the film's reflectance magnitude, not its angle dependence.
- **Rigorous data.** D2 R: full 35.12 nm, no shadows 35.20 nm, no walls 35.34 nm, the same 2 branch cases in all three. v5 R: full 18.17 nm, no shadows 18.23 nm, no walls 17.17 nm (−5.5 %), mostly from staircase_hard-01 (11.4 → 8.1 nm). The extra v5 R branch case without walls is offset_checker_hard-03 crossing the 0.01 line (0.0098 → 0.0103) with the same pick. Without the film every R case breaks (83.5 and 87.8 nm), with the same brightness caveat.
- **Reading:** the branch is decided by the wall-free stage A, and walls and shadows in stage B add little accuracy on any of these sets. A wall-free stage B is much cheaper; this is descriptive and not an adoption.

## 6. E9: two-interface film models do not fix the 2D forward model (FAIL)

The current model gives every facet the planar film's reflection coefficient. E9 tested *two-interface* Kirchhoff models: outer facets with the air/SiO$_2$ term, plus a silicon surface (the conformal 80 nm erosion of the outer surface) with the in-film path phase and the Airy multiple-reflection sum. Candidates: C1 (Si on the 104 grid), C1f (Si grid 2× finer), C3 (outer surface bilinearly interpolated 4×), each with s or mean polarisation. This is a forward-only gate (G1-F): pick the candidate with the lowest pooled BF + DF image NRMSE on the D2 film training cells, then require BF and DF NRMSE at least 30 % lower on the D2 validation cells, and at most 10 % worse on D1 and on bare (no-film) cells. All five implementation checks passed first (`runs/gss_fpm_program_2026-12-07/e9/checks.json`).

![E9 gate](assets/fig7_e9_gate.png)

**Figure 7.** Pooled BF (blue) and DF (orange) image NRMSE of each variant relative to the current model, per G1-F set; dashed lines are the gate. Source: `research/build_gss_fpm_program_report_20261207.py` (`fig_e9_gate`). Artifact: `reports/gss_fpm_program_20261207/figures/fig7_e9_gate.png`. Data: `runs/gss_fpm_program_2026-12-07/e9/g1f.json`.

- **Selection:** C3-s, with a pooled training BF + DF of 1.04 (current 0.64). Every candidate is worse than the current model on the training cells. Their BF error is 0.85–1.04 against 0.26, because they make BF images 1.85–2.02× as bright as the rigorous ones (current 1.25×). Only DF improves (C1-s 0.11 against 0.38).
- **Validation:** BF 0.367 against 0.121 (3.0×), DF 0.262 against 0.262 (1.00×). The gate needs 0.70× on both.
- **D1 and bare:** BF +43 % / DF +31 % on D1, BF +47 % / DF +67 % on bare cells; the gate allows +10 %.
- **Verdict: FAIL on all six checks.** The G2-F inversion arm is not run.

![E9 diagnostics](assets/fig8_e9_diagnostics.png)

**Figure 8.** Diagnostics, relative to the current model: `C1-mean-oracle` uses the exact silicon surface; `C1-mean-nomr` drops the in-film multiple reflection; `*-interp` interpolate the outer surface but keep the current film rule. Source: `research/build_gss_fpm_program_report_20261207.py` (`fig_e9_diag`). Artifact: `reports/gss_fpm_program_20261207/figures/fig8_e9_diagnostics.png`. Data: `runs/gss_fpm_program_2026-12-07/e9/g1f.json`.

- **Exact silicon surface:** on D1 the two-interface model then beats the current model in DF (0.083 against 0.180) and nearly matches it in BF (0.039 against 0.034). On the D2 training cells BF stays 1.81× too bright (NRMSE 0.85). The 2D BF failure is in the two-interface Kirchhoff form itself, not in how the silicon surface is built.
- **No in-film multiple reflection:** D1 becomes much worse (BF 0.27, DF 0.30), so the Airy sum is needed.
- **Interpolating the outer surface alone** cuts the D2 film BF error from 0.26 to 0.067 but raises DF from 0.38 to 0.59. On bare cells it raises BF from 0.10 to 0.15 (Figure 7). It is not a general geometry gain.

## 7. E7: the pipeline breaks above λ/2, and on fine lines

E7 builds 20 specimens in three families as 1D rigorous data (R) and as 2D facet data (F), and runs the default pipeline (v2 rule + fe-2bct) on each:
- **H:** single blocks and three lines, H = 120, 180, 240, 300, 400 nm (height bound 0.5 µm for H ≥ 240 nm);
- **W:** lines and spaces with half-pitch 0.30–1.5 µm at H = 150 nm;
- **S:** a 180 nm block with sidewall taper 0–800 nm.

**Floors** (fixed in the protocol Log at ~16:32 UTC, before any production record was read; ROI height RMSE on the truth grid):
- **Band-limit floor B:** the RMSE of the truth low-pass filtered at (NA$_\text{obj}$ + max fit-LED NA)/λ = 1.59 µm$^{-1}$.
- **Noise floor N:** the RMSE of a stage-B run started from the truth (arm `truth-start`). The start passes through the same coarse surfel grid as every PR start, so N includes that resolution loss.
- **Breakdown:** branch error > 0.01, or ROI RMSE > 2·max(B, N).

![E7](assets/fig9_e7_envelope.png)

**Figure 9.** ROI height RMSE per specimen (log scale). Orange: 1D rigorous data. Blue: 2D facet data. Dotted lines: 2·max(B, N). Red rings: breakdown. Grey line: λ/2. Source: `research/build_gss_fpm_program_report_20261207.py` (`fig_e7`). Artifact: `reports/gss_fpm_program_20261207/figures/fig9_e7_envelope.png`. Data: `runs/gss_fpm_program_2026-12-07/e7/summary.json`, written by `research/gss_fpm_e7_invert.py summary`.

- **Height.** Up to H = 180 nm the pipeline holds on both data types: 1D R ROI RMSE 14–28 nm, at its floors; 2D F 2.4–12 nm. **Every specimen with H ≥ 240 nm breaks.**
  - 1D R: branch 0.40–0.50, ROI RMSE 155–171 nm, nearly independent of H. A whole plateau sits one λ/2 branch off: 235 nm × √0.40 ≈ 149 nm.
  - 2D F: branch 0.04 (blocks) and 0.19 (lines).
  - The PR window starts cover one λ/2 range, and the facet model cannot tell a step of H from H − λ/2 well enough (E2, Figure 3).
- **Registered second arm: λ/2 flip search for H > λ/2.** E6's rules were run from the production pick on the 12 broken H specimens. **0 flips were kept.** Screening improved on 5 cases, but every refit had a higher own FIT than the pick. Scored against the truth afterwards (descriptive only), none of the rejected refits would have fixed the branch.
- **Width.** 1D R breaks at half-pitch 300, 450 and 600 nm (branch 0.21, 0.048, 0.021) and holds from 900 nm. 2D F breaks only at 300 nm (branch 0.20) and holds from 450 nm. Fine lines fail earlier on rigorous data.
- **Sidewall.** 1D R breaks only at a vertical sidewall (taper 0, branch 0.025); the error falls with taper (ROI 23 → 5 nm).
  - 2D F breaks at taper 400 nm (branch 0.046), an isolated selection failure: the pick pr_w8 beat pr_w0 by 0.8 % in stage-B own FIT.
  - The other tapers hold, at 1.4–6.0 nm.

## 8. Deviations and notes

- **Servers.** The program started on rack1, moved to the NAS and rack2 at 10:07 UTC, and returned to rack1 at 15:40 UTC after rack2 became unreachable (its last write was at 11:28 UTC). Only scheduling changed; every stopped job reran from scratch or resumed from complete records.
- **E2 (10:12 UTC).** For the BF-only v5 R arm the default LED weights divided by zero; scoring now uses the v5 harness's own weight rule, as the protocol's "set's FIT weights" requires.
- **E6 gate (08:37 / 08:38 UTC).** Amended before any D2 R result, because D2 F has no branch-error cases.
- **E8 (11:08 UTC).** The first B-noshadow / B-nowall runs reproduced the full model exactly: stage B's polish operator ignored the arm's flags. The fix applies the arm's setting to every stage-B operator. It came before any valid result, and the invalid outputs are kept in `e8/invalid_noop_stageB_2026-12-07/`.
- **E8 nofilm.** There is no free intensity scale (Section 5). A nofilm arm with a free scale was not registered and is not run.
- **E9 check 2.** For dark-field LEDs (NA 0.36–0.47) the check compared the specular order, which lies outside the objective, so the error equalled |r| (0.35–0.37). The model holds exactly 0 there, and every collected order of a flat film is ≤ 3 × 10$^{-8}$, which is the correct result.
- **E9 scheduling.** The checks and phase 1 ran at the same time. Candidate numbers were used only after the checks passed.
- **E7 floors.** The protocol named the two floors but did not define them; they were defined at ~16:32 UTC (Section 7). That log entry was first stamped ~16:45 by mistake and then corrected.
- **Log corrections (~18:55 UTC).** Two counts in earlier Log entries were wrong and are corrected in the Log: E6 screening improved in 8 cases (not 9), and each E8 ablated arm picks the full pipeline's start in 8/9 cases.

## 9. Reproduce

- Figures and numbers: `python research/build_gss_fpm_program_report_20261207.py` (reads only finished artifacts).
- Experiment drivers:
  - E2: `research/gss_fpm_e2_ambiguity.py`
  - E5: `research/gss_fpm_e5_table2d.py`
  - E6: `research/gss_fpm_e6_flip.py`
  - E7: `research/gss_fpm_e7_build.py`, `research/gss_fpm_e7_invert.py`
  - E8: `research/gss_fpm_e8_ablation.py`, `research/gss_fpm_e8_rarms.py`
  - E9: `research/gss_fpm_e9_film.py`, `research/gss_fpm_e9_checks.py`, `research/gss_fpm_e9_g1f.py`
