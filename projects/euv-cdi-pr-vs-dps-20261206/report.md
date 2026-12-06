# EUV coherent diffraction imaging of a USAF chart: where diffusion beats classical phase retrieval, and where it does not

**Question.** A USAF-style chart is imaged by lensless transmission CDI at 13.5 nm with a realistic detector: Poisson photons, background, read noise, full-well saturation and an HDR exposure ladder. The same diffraction data are reconstructed by classical phase retrieval (HIO+ER, Poisson-TV) and by diffusion posterior sampling (DPS) with an ImageNet prior. Under which dose, background and saturation conditions, and at which bar sizes, does each method succeed or fail? How much does the DPS starting point ("prior freedom") change the answer, including hallucination?

**Answer in one figure.** Figure 1 classifies every chart element under every acquisition condition into four regimes: both succeed, DPS only, PR only, neither. DPS starts from the classical estimate at diffusion step $t=499$. "PR" means the better of HIO+ER and Poisson-TV.

![Regime map, best classical vs DPS t=499](assets/fig_regime_best_dps_t499.png)

**Figure 1.** Regime map, best classical vs DPS restarted at $t=499$ from the Poisson-TV estimate. Rows: bar width in object pixels (1 px = 29.3 nm). Columns: acquisition conditions (fluence Φ in photons per object pixel; "single" = one exposure without HDR; "bg10" = background 10 photons/pixel). An element passes when its contrast reaches half the reference contrast and at least 0.3. DPS passes when 2 of 3 seeds pass. White = the element carries no bar signal on the 256 grid. Red = a method shows bars there anyway (hallucinated, inverted bars included). Source: `euv-cdi-usaf/make_figures.py` (`fig_regimes`), `euv-cdi-usaf/regime.py`. Artifact: `euv-cdi-usaf/figures/fig_regime_best_dps_t499.png`. Cells: `euv-cdi-usaf/numbers.json` (`regime_cells_best_dps_t499`).

**Main findings**

0. **Going straight from HIO to DPS (no ER) improves the reconstruction, provided HIO is pixel-corrected** (Section 5.1, Figures 12–14).
   - At Φ = 100–1000, DPS restarted at $t=499$ from the HIO-only estimate reaches SSIM 0.92–0.98. HIO+ER reaches 0.28–0.57 and HIO alone 0.19–0.34.
   - At Φ = 1000, DPS at $t=149$ from HIO alone reaches 32.2 dB, against 30.6 dB for HIO+ER and 29.5 dB for HIO alone.
   - ER adds nothing to the start: DPS from HIO+ER and DPS from HIO alone agree within 0.5 dB and 0.06 SSIM at Φ = 100–1000.
   - At Φ = 300, DPS at $t=149$ from HIO alone resolves all 19 signal elements, including the 1.00 px horizontal bars that HIO and HIO+ER miss.
   - The pixel correction cannot be skipped. DPS started from uncorrected HIO+ER stays at 11–13 dB at every dose and never repairs the start.
   - At Φ = 10⁴, HIO+ER is still best (33.9 dB, SSIM 0.84 vs ≤ 32.2 dB, ≤ 0.77).
   - Four more specimens follow the same regimes (Section 5.2, Figures 15–16): DPS from HIO wins on a lithography clip and on text; it rescues a Siemens star at Φ = 1000 (15.3 → 20.5 dB); a Manhattan circuit clip fails for every method, and DPS hallucinates texture on it at Φ = 300.
1. **DPS improves image quality, not resolution.**
   - At Φ = 100–1000 with HDR, DPS at $t=499$ reaches SSIM 0.92–0.98; the classical estimates reach 0.28–0.57 (Figure 8).
   - The finest resolved bar is the same as, or coarser than, the best classical result (Figure 17).
   - The gain is a clean background and solid bars: false structure in empty regions drops from 0.016–0.026 to 0.001–0.002.
2. **Against the best classical estimate, a "DPS only" regime almost does not exist.**
   - At $t=149$, 1 of 256 element–condition cells is DPS only; at $t=499$, 3 are (Figures 1 and 6).
   - Against HIO+ER alone there are 16 DPS-only cells (Figure 7), mostly at background 10 and Φ = 100, where HIO fails (13.5 dB).
   - Poisson-TV, the DPS starting point, already recovers those elements.
3. **"PR only" appears when the prior has too much freedom or the data are rich.**
   - At $t=499$ from the Poisson-TV estimate, DPS erases the finest element that classical PR still resolves (1.00 px at Φ = 300 and 1000; 1.59 px at Φ = 100). From the HIO-only estimate it keeps the 1.00 px bars at Φ = 1000 in 2 of 3 seeds but still erases 1.59 and 1.26 px elements at Φ = 100. It also draws inverted bars on no-signal elements at Φ = 100 (Figures 9, 18, 20).
   - At Φ = 10⁴, DPS image quality falls below HIO+ER (SSIM 0.76 vs 0.84; PSNR 32.1 vs 33.9 dB). Starting DPS from HIO instead of Poisson-TV does not change this.
4. **"Neither" has two causes: too few photons, or a saturated central speckle.**
   - At Φ ≤ 30 no method recovers more than a few of the largest bars.
   - A single 10³-photon exposure loses only 38 saturated centre pixels, yet every method fails. The HDR acquisition at the same dose has none and every method succeeds (Section 8, Figures 21–22).
5. **Hallucination is controlled by prior freedom.**
   - DPS at $t=149$ from the classical estimate never exceeds the 0.3 contrast threshold on no-signal elements, and stays at or below HIO+ER above Φ = 100.
   - At $t=499$ it exceeds the threshold at Φ = 10 and Φ = 100.
   - DPS from pure noise does not recover the chart at all (SSIM 0.38–0.51, PSNR ≈ 10 dB) (Figure 20).
6. **Limiting factors, ranked by damage** (Section 9, Table 3):
   - Ignoring detector pixel integration (HIO fails even at Φ = 1000).
   - Too few HIO restarts (4 instead of 32: −14 dB).
   - Using the wrong forward model inside DPS (point model: −4 dB at Φ = 1000).
   - A loose support (−0.3 to −0.9 dB).
   - Extra ER iterations do nothing.

## 1. The experiment: a lensless EUV microscope and its measurement

### 1.1 The instrument: a lensless EUV microscope

![Lensless EUV microscope](assets/fig_optics_microscope.png)

**Figure 2.** The instrument as a microscope.
- **(a)** Schematic optics: a high-harmonic (HHG) source at 13.5 nm, two Zr filters, a Mo/Si multilayer mirror pair acting as the condenser, the sample, and a CCD in the far field. There is no objective lens. Drift lengths are compressed; the sample–detector distance (30 mm) and NA (0.225) are as simulated.
- **(b)** The computational objective on real simulated data at Φ = 1000: measured HDR pattern → HIO (pixel-corrected, no ER) → DPS restarted from that HIO estimate at $t=499$.

Source: `euv-cdi-usaf/blender_optics.py` (view `microscope`), `euv-cdi-usaf/make_optics_figure.py` (`microscope_figure`); parameters `euv-cdi-usaf/optics.py` → `optics_spec.json`. Artifact: `euv-cdi-usaf/figures/fig_optics_microscope.png`.

The instrument is an EUV microscope whose objective lens is replaced by phase retrieval. Each part is there for a reason.

- **Why 13.5 nm.** It is the EUV-lithography exposure wavelength. Some mask and pattern defects, such as multilayer phase defects, are only visible at that wavelength (actinic inspection). The short wavelength gives a 30 nm half-pitch at NA 0.225. The chart spans 15–234 nm bar widths (0.5–8 px), on both sides of that limit.
- **Why no objective (CDI).** Every material absorbs at 13.5 nm, so there are no refractive lenses. The usable objectives are zone plates (about 10 % efficiency) and multilayer-mirror objectives (R ≈ 0.6 per reflection, plus aberrations). Removing the objective removes those losses and aberrations; resolution is then set only by the detector angle. The price is the lost phase. The phase-retrieval algorithm therefore *is* the microscope's objective, and that is why HIO and DPS are compared here.
- **Why an HHG source.** CDI needs coherent illumination: $\lambda/\Delta\lambda \ge a\,\mathrm{NA}/\lambda = 117$ for this object. A single harmonic gives λ/Δλ of a few hundred and high spatial coherence, on a tabletop (22 nm CDI was shown with such a source; Seaberg et al., Opt. Express 2011). Its flux is low, which is why dose is the main axis of this study.
- **Why Zr filters and Mo/Si mirrors.** The 800 nm drive light must be blocked; Zr transmits near 13.5 nm and blocks visible and infrared light. Mo/Si multilayers are the only efficient near-normal-incidence reflectors at 13.5 nm. Their bandwidth (about 0.5 nm) is close to the harmonic spacing (0.46 nm), so the mirror pair also selects one harmonic.
- **Why this sample.** Slots milled through the membrane transmit fully. A Ni absorber blocks the rest, so the transmission is close to 0/1, matching the non-negative real object assumed by the reconstructions. The Ni thickness (100 nm) is bounded above by the thin-object condition ($2\Delta x^2/\lambda$ = 127 nm) and below by residual transmission (1.5–3.8 % amplitude, not yet simulated).
- **Why a back-illuminated CCD at 30 mm, and why HDR.** Back illumination avoids absorption in the front electrodes (QE ≈ 0.9). One photon makes 25 electrons, so read noise is 0.2 photon. The distance of 30 mm and the 1024² ROI set Δx = 29.3 nm, NA 0.225 and 2.13× oversampling together. At Φ = 1000 the central pixel expects 8.8 × 10⁴ photons and the detector edge about 0.1, a ratio near 10⁶. A pixel holds about 4,000 photons, so no single exposure covers both ends; the 1 : 1/10 : 1/100 HDR ladder does (Section 8).

![Beamline to scale](assets/fig_optics_setup.png)

**Figure 3.** The same instrument to scale.
- **(a)** Beamline with positions and angles to scale (beam width ×4).
- **(b)** Sample-to-detector region (z = 30 mm, NA cone to scale; chart drawn ×200).
- **(c)** Component specifications.

Source: `euv-cdi-usaf/blender_optics.py` (views `overview`, `closeup`), `euv-cdi-usaf/make_optics_figure.py` (`paper_figure`). Artifact: `euv-cdi-usaf/figures/fig_optics_setup.png`. Full specification and feasibility checks: `euv-cdi-usaf/OPTICS.md`.

Every geometric condition holds: Fresnel number 0.031, oversampling 2.13, temporal coherence 300 ≥ 117, illumination 50 µm ≥ 26 µm FWHM needed, Ni 100 nm ≤ 127 nm. One gap remains: the simulation treats the absorber as fully opaque. Exposure per condition depends on the source flux at the sample. At an assumed 10⁸ photons/s, Φ = 1000 takes 37 s; at 10⁷ it takes 6 min.

### 1.2 The measurement

| Item | Value |
|---|---|
| Wavelength | 13.5 nm (EUV) |
| Sample–detector distance | 30 mm (far field; Fresnel number 0.03) |
| Detector | 1024 × 1024, 13.5 µm pixels, 2 × 2 software binning → 512 × 512 |
| Object pixel | $\Delta x = \lambda z/(N p) = 29.3$ nm; 256 × 256 grid, 240 px known support |
| Numerical aperture | 0.22; half-pitch limit 30.1 nm ≈ 1.03 object px |
| Oversampling | 2.13 per axis |
| Detector physics | 25.2 e⁻ per photon; read noise 5 e⁻ (0.2 photon); full well 10⁵ e⁻ (3974 photons per physical pixel); pixel area integration |
| Exposure | HDR ladder 1 : 1/10 : 1/100. Each pixel is merged from its unsaturated frames. Pixels saturated in every frame are marked invalid and left free. |
| Chart | Opaque film with milled-through bars, transmission 1/0. Widths 8 → 0.5 px in steps of $2^{-1/3}$, horizontal and vertical sets. Elements below 1.03 px are beyond the NA on purpose. |
| Conditions | Φ = 1, 3, 10, 30, 100, 300, 10³, 10⁴, 10⁵ (HDR, background 0.1); single exposure at 10³, 10⁴, 10⁵; background 10 at Φ = 10, 100, 10³ |

![HDR diffraction pattern at Φ = 1000](assets/fig_measurement_hdr1000.png)

**Figure 4.** HDR-merged diffraction pattern at Φ = 1000 (log photons per binned pixel). No pixel is saturated in every frame. Source: `euv-cdi-usaf/make_figures.py` (`fig_measurement`); data from `euv-cdi-usaf/sim.py`. Artifact: `euv-cdi-usaf/figures/fig_measurement_hdr1000.png`.

The forward model integrates each detector pixel over its area. Pixel cells are sampled at their midpoints, with a half-cell frequency ramp so that binned pixels stay centred on DC. Against a 16× finer reference, a point-sampled model is off by 13.9 % in intensity; the integrated model is off by 0.76 %.

## 2. A detector effect that classical PR must correct

![Pixel integration](assets/fig_integration.png)

**Figure 5.** HIO+ER at Φ = 1000 without and with the classical pixel-integration correction. The correction divides the autocorrelation by the pixel window. Uncorrected: 13.6 dB, 7 of 19 signal elements. Corrected: 30.6 dB, 19 of 19. Source: `euv-cdi-usaf/make_figures.py` (`fig_integration`), correction in `euv-cdi-usaf/recon.py` (`deintegrate`). Artifact: `euv-cdi-usaf/figures/fig_integration.png`.

Pixel integration is a measurement effect, not a noise effect. Even with no noise, uncorrected HIO fails on the held-out tuning chart (11.6 dB → 36.2 dB with the correction). Every classical result below uses the correction. DPS uses the integrated forward model directly.

## 3. Reconstruction methods and how regimes are scored

- **HIO+ER.**
  - Fienup HIO (β = 0.9, 1000 iterations) plus 100 ER iterations, on pixel-corrected magnitudes; invalid pixels are left free.
  - 32 random restarts; the restart with the lowest Poisson deviance is kept. No ground truth is used.
- **Poisson-TV.** Starts from HIO+ER and minimises the Poisson deviance under the integrated forward model, plus TV (λ = 1), with values projected to [0, 1] inside the support.
- **DPS.**
  - Released DPS code with the OpenAI 256 × 256 unconditional ImageNet model.
  - Guidance is the gradient of $\sqrt{\text{Poisson deviance}}$ under the integrated forward model.
  - The sampler restarts from the Poisson-TV estimate noised to step $t$ = 149 or 499 out of 1000. This is the prior-freedom axis.
  - 3 sampling seeds per condition.
- **Hyper-parameters** (TV λ, DPS scale, DPS steps) were chosen only on two held-out tuning charts with shuffled widths and jittered positions, at Φ ≤ 1000. The evaluation chart was never used for selection.
- **Contrast.** For each element, bar-centre (b) and gap-centre (g) profiles give the modulation, normalised by the reference brightness:
  $$C' = \frac{b-g}{b_\text{ref}+g_\text{ref}}.$$
  For a reconstruction with the right mean level this equals the Michelson contrast. Michelson contrast itself was dropped after analysis: it blows up where a reconstruction is nearly black, which counted elements erased by DPS as "hallucinated". An element **passes** when $C' \ge \max(0.5\,C'_\text{ref}, 0.3)$. Elements with $C'_\text{ref} < 0.3$ carry no bar signal on the 256 grid. A reconstruction differing there by $|C'-C'_\text{ref}| \ge 0.3$ is **hallucinated**.

## 4. The regime maps

![Regime map, best classical vs DPS t=149](assets/fig_regime_best_dps_t149.png)

**Figure 6.** Regime map, best classical vs DPS restarted at $t=149$. With low prior freedom, DPS passes exactly the elements classical PR passes (one DPS-only cell at Φ = 30, 4 px) and draws nothing on no-signal elements. Source: `euv-cdi-usaf/make_figures.py` (`fig_regimes`). Artifact: `euv-cdi-usaf/figures/fig_regime_best_dps_t149.png`.

![Regime map, HIO vs DPS t=149](assets/fig_regime_hio_dps_t149.png)

**Figure 7.** Regime map, HIO+ER alone vs DPS at $t=149$. DPS-only cells appear where HIO fails: background 10 at Φ = 100 (2–4 px bars), Φ = 10–30 (large bars) and 1.00 px at Φ = 300. Poisson-TV already recovers them, so they vanish in Figure 6. Against plain HIO, the DPS chain (HIO → Poisson-TV → DPS) is a real gain, but the gain comes from the Poisson likelihood stage. Source: `euv-cdi-usaf/make_figures.py` (`fig_regimes`). Artifact: `euv-cdi-usaf/figures/fig_regime_hio_dps_t149.png`.

| Regime counts (256 cells) | both | DPS only | PR only | neither | no signal | hallucinated |
|---|---:|---:|---:|---:|---:|---:|
| best classical vs DPS t=149 | 114 | 1 | 0 | 170 | 105 | 0 |
| best classical vs DPS t=499 | 110 | 3 | 4 | 168 | 101 | 4 |
| HIO+ER vs DPS t=149 | 99 | 16 | 0 | 170 | 105 | 0 |
| HIO+ER vs DPS t=499 | 96 | 17 | 3 | 169 | 101 | 4 |

**Table 1.** Regime counts per map. Counts include both orientations and all 15 conditions. Source: `euv-cdi-usaf/numbers.json`.

## 5. Where DPS helps: noise, not resolution

![SSIM vs fluence](assets/fig_ssim_vs_fluence.png)

**Figure 8.** SSIM vs fluence (HDR, background 0.1). Dots = seeds, line = mean. At $t=499$, DPS lifts SSIM to 0.92–0.98 over Φ = 100–1000. HIO+ER reaches 0.28–0.57 and Poisson-TV 0.34–0.36. At Φ = 10⁴, HIO+ER overtakes DPS. At Φ = 10⁵ the central speckle saturates in every frame and every method collapses. Source: `euv-cdi-usaf/make_figures.py` (`fig_quality`). Artifact: `euv-cdi-usaf/figures/fig_ssim_vs_fluence.png`.

![Zoom at Φ = 300](assets/fig_zoom_300.png)

**Figure 9.** Finest column at Φ = 300 (seed 0, registered). Classical estimates resolve every element down to 1.00 px but sit in speckle noise. DPS at $t=149$ keeps the classical detail with less noise. At $t=499$ the background is clean and the bars are binary, but the 1.26–0.79 px elements turn into prior-shaped glyphs. Starting from HIO instead of Poisson-TV changes little. Source: `euv-cdi-usaf/make_figures.py` (`zoom`). Artifact: `euv-cdi-usaf/figures/fig_zoom_300.png`.

![Gallery at Φ = 100](assets/fig_gallery_100.png)

**Figure 10.** Whole chart at Φ = 100. This is the dose where the DPS noise benefit is largest: classical SSIM 0.28–0.34, DPS $t=499$ 0.92. Source: `euv-cdi-usaf/make_figures.py` (`gallery`). Artifact: `euv-cdi-usaf/figures/fig_gallery_100.png`.

| Φ (HDR, bg 0.1) | HIO+ER | Poisson-TV | DPS t=149 | DPS t=499 | DPS t=499 from HIO |
|---|---|---|---|---|---|
| 100 | 21.6 / 0.28 | 20.7 / 0.34 | 20.7 / 0.45 | 23.9 / **0.92** | 24.5 / 0.95 |
| 300 | 26.1 / 0.39 | 24.9 / 0.35 | 25.5 / 0.57 | 27.8 / **0.98** | 27.3 / 0.98 |
| 1000 | 30.6 / 0.57 | 27.9 / 0.36 | 30.7 / 0.61 | 31.1 / **0.97** | 31.2 / 0.97 |
| 10⁴ | **33.9 / 0.84** | 27.7 / 0.34 | 30.3 / 0.46 | 30.8 / 0.66 | 32.0 / 0.76 |
| 100, background 10 | 13.5 / 0.15 | 25.6 / 0.86 | 25.8 / 0.95 | 26.0 / **0.97** | – |

**Table 2.** PSNR (dB) / SSIM, means over seeds. Source: `euv-cdi-usaf/numbers.json` (`mean_by_condition`).

![PSNR vs fluence](assets/fig_psnr_db_vs_fluence.png)

**Figure 11.** PSNR vs fluence. The DPS gain in PSNR is smaller than in SSIM: +2 dB at Φ = 100–300 and +0.4 dB at Φ = 1000. Most of the SSIM gain is in flat regions. Source: `euv-cdi-usaf/make_figures.py` (`fig_quality`). Artifact: `euv-cdi-usaf/figures/fig_psnr_db_vs_fluence.png`.

### 5.1 Starting DPS at the HIO limit (no ER)

![DPS from HIO at Φ = 1000](assets/fig_hio_limit_1000.png)

**Figure 12.** DPS restarted directly from HIO at Φ = 1000 (seed 0, registered).
- **Top row:** start from HIO+ER without the pixel-integration correction. DPS cannot repair the start at either $t$.
- **Bottom row:** start from pixel-corrected HIO alone, without ER. DPS at $t=149$ and $t=499$ both exceed HIO+ER.

Source: `euv-cdi-usaf/make_figures.py` (`fig_hio_limit`); runs `dps_hioonly_t*`, `dps_hioraw_t*`, `hio_only` in `euv-cdi-usaf/run_matrix.py`. Artifact: `euv-cdi-usaf/figures/fig_hio_limit_1000.png` (also `_300`, `_100`).

The question here is whether ER is needed at all once DPS follows HIO. HIO alone leaves the bars correct but noisy (29.5 dB, SSIM 0.34 at Φ = 1000). ER cleans part of that noise (30.6 dB, 0.57). DPS from HIO alone cleans more (Figure 12).

![SSIM, DPS from HIO](assets/fig_hio_limit_ssim.png)

**Figure 13.** SSIM vs fluence for DPS started at the HIO limit. Dots are seeds; lines are means. The uncorrected start keeps a high SSIM at Φ = 100 only because its image is mostly dark; its PSNR is 11 dB (Figure 14). Source: `euv-cdi-usaf/make_figures.py` (`fig_quality`, `name="fig_hio_limit_ssim.png"`). Artifact: `euv-cdi-usaf/figures/fig_hio_limit_ssim.png`.

![PSNR, DPS from HIO](assets/fig_hio_limit_psnr.png)

**Figure 14.** PSNR vs fluence for the same runs. Source: `euv-cdi-usaf/make_figures.py` (`fig_quality`, `name="fig_hio_limit_psnr.png"`). Artifact: `euv-cdi-usaf/figures/fig_hio_limit_psnr.png`.

**Table 2b.** Mean over seeds (PSNR dB / SSIM), HDR, background 0.1. Elements passed are out of 19 signal elements (DPS: 2 of 3 seeds).

| Φ | HIO only | HIO+ER | DPS $t=149$ from HIO only | DPS $t=499$ from HIO only | DPS $t=499$ from HIO+ER | DPS $t=499$ from uncorrected HIO |
|---|---|---|---|---|---|---|
| 100 | 21.0 / 0.19 (18) | 21.6 / 0.28 (18) | 21.3 / 0.34 (18) | 24.1 / 0.92 (16) | 24.5 / 0.95 | 11.0 / 0.66 |
| 300 | 25.4 / 0.24 (18) | 26.1 / 0.39 (18) | 26.2 / 0.66 (**19**) | 27.2 / 0.98 (18) | 27.3 / 0.98 | 11.9 / 0.59 |
| 1000 | 29.5 / 0.34 (19) | 30.6 / 0.57 (19) | **32.2** / 0.88 (19) | 31.5 / **0.98** (19) | 31.2 / 0.97 | 12.6 / 0.38 |
| 10⁴ | 32.3 / 0.58 (19) | **33.9 / 0.84** (19) | 32.1 / 0.77 (19) | 31.3 / 0.65 (19) | 32.0 / 0.76 | 11.0 / 0.11 |

Three points follow.
- **ER is replaceable.** Once DPS follows, the ER stage changes nothing measurable at Φ = 100–1000 (compare the last two DPS columns). The noise ER would remove is removed better by the prior with the Poisson likelihood.
- **The HIO limit is a noise limit, not a phase limit.** HIO alone already has the bars in the right place, and DPS only needs to denoise and sharpen. A start whose phase is wrong (uncorrected) cannot be rescued; DPS stays near its start at 11–13 dB.
- **The window is Φ = 100–1000.** At Φ = 10⁴ the data alone carry more than the generic prior, and HIO+ER wins. At Φ = 100, $t=499$ buys SSIM at the cost of two fine elements.

### 5.2 Beyond the USAF chart: four more specimens

The same pipeline was run on four more binary specimens with similar open area (5.5–11.7 %): a Siemens star, an EUV-mask-like clip (lines/spaces at half-pitch 4–1.2 px, contact holes, isolated lines, L and T), a Manhattan "circuit" metal-layer clip and bold text. Each was simulated at Φ = 300 and 1000 with HDR and background 0.1, then reconstructed with HIO alone, HIO+ER, and DPS restarted from HIO alone (one DPS seed; these are example images, not a statistics run).

![Specimen gallery at Φ = 1000](assets/fig_specimens_1000.png)

**Figure 15.** Specimen gallery at Φ = 1000. Columns: ground truth, measured HDR pattern (log), HIO alone, HIO+ER, DPS from HIO alone at $t=149$ and $t=499$. Labels are PSNR (dB) · SSIM. The specimens are smaller than the 240 px support box, so the trivial CDI ambiguities (translation and 180° twin) exceed the ±12 px search used for USAF. Images and scores are therefore registered by FFT cross-correlation over all shifts and both twins; on USAF this gives exactly the logged scores. Source: `euv-cdi-usaf/specimens.py`, `euv-cdi-usaf/sim.py` (`Setup.image`), `euv-cdi-usaf/run_specimens.py`, `euv-cdi-usaf/make_specimen_figures.py`. Artifact: `euv-cdi-usaf/figures/fig_specimens_1000.png`; scores in `euv-cdi-usaf/results/specimens_scores.json`.

![Specimen gallery at Φ = 300](assets/fig_specimens_300.png)

**Figure 16.** The same at Φ = 300. Source and registration as in Figure 15. Artifact: `euv-cdi-usaf/figures/fig_specimens_300.png`.

**Table 2c.** PSNR (dB) / SSIM after registration, Φ = 1000 (Φ = 300 in parentheses).

| Specimen | HIO only | HIO+ER | DPS $t=499$ from HIO only |
|---|---|---|---|
| USAF | 29.5 / 0.34 (25.4 / 0.24) | 30.6 / 0.57 (26.1 / 0.39) | 31.4 / 0.98 (27.2 / 0.98) |
| Lithography clip | 28.9 / 0.35 (25.1 / 0.24) | 29.8 / 0.59 (25.8 / 0.41) | **32.6 / 0.98** (**30.0 / 0.99**) |
| Text | 21.2 / 0.24 (20.3 / 0.21) | 21.9 / 0.52 (20.8 / 0.40) | **23.0 / 0.94** (**22.4 / 0.95**) |
| Siemens star | 14.9 / 0.18 (13.8 / 0.13) | 15.3 / 0.42 (13.9 / 0.30) | **20.5 / 0.94** (14.4 / 0.88) |
| Circuit | 16.4 / 0.16 (15.3 / 0.15) | 16.7 / 0.39 (15.5 / 0.38) | 15.6 / 0.50 (14.8 / 0.75) |

The four specimens fall into the same regimes as the USAF elements.
- **Both work, DPS cleaner (lithography, text).** HIO alone already has the structure; DPS from HIO beats HIO+ER as on USAF. On the lithography clip all line/space gratings down to half-pitch 1.2 px and both hole arrays survive at Φ = 1000.
- **DPS only (Siemens star, Φ = 1000).** HIO and HIO+ER return a star with distorted, broken spokes. DPS at $t=499$ returns a clean star (+5 dB). At Φ = 300 the centre stays broken, so this is the dose edge of the "DPS only" regime.
- **Neither (circuit).** HIO stagnates and loses whole wires. DPS cannot add what the start lacks. At Φ = 300, $t=499$ also draws curved, texture-like strands that are not in the object: a hallucination of the ImageNet prior on a pattern it has never seen.

## 6. Where DPS loses: the finest resolvable detail and rich data

![Finest resolved bar vs fluence](assets/fig_resolution_vs_fluence.png)

**Figure 17.** Finest bar width resolved in both orientations, with every coarser element also resolved (median seed). Poisson-TV and DPS $t=149$ reach the NA limit (1.00 px) from Φ = 300, HIO+ER from Φ = 1000. DPS $t=499$ lags: 2.00 px at Φ = 100, 1.26 px up to Φ = 1000. Source: `euv-cdi-usaf/make_figures.py` (`fig_resolution`). Artifact: `euv-cdi-usaf/figures/fig_resolution_vs_fluence.png`.

![Zoom at Φ = 1000](assets/fig_zoom_1000.png)

**Figure 18.** Finest column at Φ = 1000. Classical PR and DPS $t=149$ show the 1.00 px horizontal bars. In this seed, DPS $t=499$ erases them from either start, leaving a faint smudge. Over three seeds the element is seed-dependent at $t=499$: it survives in 1 of 3 seeds from Poisson-TV (the "PR only" cell at 1.00 px in Figure 1), 2 of 3 from HIO+ER and 2 of 3 from HIO alone. Source: `euv-cdi-usaf/make_figures.py` (`zoom`). Artifact: `euv-cdi-usaf/figures/fig_zoom_1000.png`.

![Zoom at Φ = 10⁴](assets/fig_zoom_10000.png)

**Figure 19.** Finest column at Φ = 10⁴. Every method resolves every element, so all cells in Figure 1 are "both". Image quality is best for HIO+ER (SSIM 0.84). DPS from the HIO estimate reaches 0.76: with rich data, the prior's bias costs more than its denoising earns. Its held-out deviance is lower than HIO's (2.03 vs 2.64 per pixel), so the loss is not a data-fit failure. Source: `euv-cdi-usaf/make_figures.py` (`zoom`). Artifact: `euv-cdi-usaf/figures/fig_zoom_10000.png`.

## 7. Hallucination vs prior freedom

![Hallucination](assets/fig_hallucination.png)

**Figure 20.** Largest contrast error on elements that carry no bar signal (worst seed per condition). Dotted line = 0.3 threshold. Grey = ranges where every method fails, so the curve measures noise rather than hallucination. In the working range Φ = 100–10⁴, DPS $t=149$ stays at or below HIO+ER (≤ 0.17). DPS $t=499$ crosses the threshold at Φ = 100 (0.32; 0.37 from HIO), where it draws inverted bars on the 1.00 px vertical element. DPS from noise never reconstructs the chart, so its low score here means nothing. Source: `euv-cdi-usaf/make_figures.py` (`fig_hallucination`). Artifact: `euv-cdi-usaf/figures/fig_hallucination.png`.

A well-started DPS at $t=149$ does not hallucinate on this chart. The same start at $t=499$ does, and only at the lowest dose where the chart is still recoverable. Hallucination risk therefore grows with prior freedom and with lower dose, and it sits exactly where the noise benefit is largest.

## 8. Where both fail

![Single-exposure pattern at Φ = 10⁵](assets/fig_measurement_single1e5.png)

**Figure 21.** Single exposure at Φ = 10⁵: 5088 binned pixels exceed the full well (blue) and are invalid. Source: `euv-cdi-usaf/make_figures.py` (`fig_measurement`). Artifact: `euv-cdi-usaf/figures/fig_measurement_single1e5.png`.

![Reconstructions from the saturated single exposure](assets/fig_gallery_single1e5.png)

**Figure 22.** Every method fails on the saturated single exposure (PSNR 6–7 dB). Source: `euv-cdi-usaf/make_figures.py` (`gallery`). Artifact: `euv-cdi-usaf/figures/fig_gallery_single1e5.png`.

- **Saturation.** Losing a handful of central pixels is enough to break every method:

  | Acquisition | Invalid central pixels | Outcome |
  |---|---:|---|
  | Single exposure, Φ = 10³ | 38 | every method fails (PSNR ≈ 10 dB) |
  | HDR, Φ = 10³ (same photons) | 0 | every method succeeds |
  | HDR, Φ = 10⁵ | 37 | every method fails |

  The missing pixels are the lowest spatial frequencies. They set the overall transmission and the large-scale shape, and neither the support nor the ImageNet prior restores them. The fix is on the measurement side: a shorter fourth exposure, or a semi-transparent beam stop with known transmission.
- **Too few photons.** Below Φ ≈ 30, phase retrieval cannot lock onto the object. DPS does not rescue it: started from a wrong estimate, it inherits the wrong solution.

## 9. Limiting factors (ablations at Φ = 100, 300, 1000, HDR)

| Variant | Φ = 100 | Φ = 300 | Φ = 1000 | What it shows |
|---|---|---|---|---|
| HIO+ER (32 restarts, pixel-corrected) | 21.6 / 0.28 · 18/19 | 26.1 / 0.39 · 18/19 | 30.6 / 0.57 · 19/19 | reference |
| no pixel-integration correction | 12.2 / 0.17 · 0/19 | 12.6 / 0.24 · 0/19 | 13.6 / 0.30 · 7/19 | measurement model is the largest limit |
| 4 restarts instead of 32 | 13.9 / 0.23 · 7/19 | 14.5 / 0.29 · 9/19 | 15.7 / 0.38 · 13/19 | stagnation; restarts matter |
| + 2000 extra ER iterations | 21.5 / 0.28 | 26.0 / 0.38 | 30.6 / 0.56 | not convergence-limited |
| support dilated by 8 px | 20.7 / 0.24 · 16/19 | 25.8 / 0.35 | 30.0 / 0.53 | loose support costs little |
| DPS t=149 (reference DPS) | 20.7 / 0.45 · 18/19 | 25.5 / 0.57 · 19/19 | 30.7 / 0.61 · 19/19 | reference |
| DPS t=149, point forward model | 20.7 / 0.44 | 24.8 / 0.52 | 26.7 / 0.49 | model mismatch hurts at high dose |
| DPS t=149, support dilated by 8 px | 20.2 / 0.41 | 25.3 / 0.51 | 30.1 / 0.57 | small |
| DPS t=149 from HIO (no TV stage) | 20.9 / 0.38 | 25.7 / 0.59 | 32.2 / 0.94 | the start matters at Φ = 1000 |
| DPS t=149, Gaussian magnitude guidance | 24.2 / 0.88 · 18/19 | 28.3 / 0.95 · 19/19 | 34.2 / **0.99** · 19/19 | best overall (see note) |
| DPS from pure noise (150 steps) | 9.5 / 0.51 · 0/19 | 9.9 / 0.50 · 0/19 | 10.1 / 0.38 · 0/19 | prior without a start fails |

**Table 3.** PSNR (dB) / SSIM · signal elements passed (of 19). Means over seeds. Source: `euv-cdi-usaf/run_matrix.py` (`ABLATIONS`), `euv-cdi-usaf/numbers.json` (`ablation`).

Note on Gaussian guidance: this variant uses a Gaussian magnitude residual in both the TV stage and the DPS stage, with the same nominal scale as the Poisson variant. The two guidance norms differ in size, so the effective step differs too. The ablation therefore does not isolate the likelihood. What it shows is that DPS at $t=149$ can reach SSIM 0.88–0.99 while keeping every element and without hallucinating (max 0.16). The Poisson setting tuned on the tuning charts is not at its optimum.

## 10. How one experiment serves both courses

- **Advanced Optics (Project 9, inverse reconstruction).**
  - A lensless EUV microscope specified down to the components, with a reason for each (Section 1.1, Figures 2–3; `OPTICS.md`).
  - A physically complete EUV CDI measurement: Fraunhofer geometry, NA, oversampling, photon budget, detector noise, saturation and HDR.
  - Two measurement-side results: pixel integration must be modelled or corrected (Figure 5), and central-speckle saturation must be avoided (Section 8).
- **Signal Processing (Track B proposal: USAF phase retrieval, HIO+ER → DPS).**
  - The regime maps (Figures 1, 6, 7) and the hallucination axis (Figure 20) replace the planned Gaussian benchmark with a physically grounded one.
  - DPS earns its place in denoising at moderate dose. It can replace ER directly after HIO (Section 5.1, Figures 12–14).
  - Classical PR keeps the finest detail and wins at high dose.
  - Neither fixes missing data.

## 11. Limitations

- One evaluation chart, three DPS seeds, and one noise realisation per condition.
- Hyper-parameters were tuned at Φ ≤ 1000 on two tuning charts. The Φ = 10⁴ comparison uses the same settings; the Gaussian-guidance ablation shows those settings are not optimal.
- The prior is a generic ImageNet model, not one trained on lithography patterns. A domain prior could change the PR-only cells.
- The contrast metric was changed from Michelson to reference-normalised modulation after the first analysis (Section 3). The pass and hallucination thresholds were kept.
- HIO restarts were raised from 4 to 32 after the first full run showed stagnation on the evaluation chart. Those runs were discarded. Both versions use deviance-based selection without ground truth, and 4 restarts are kept as an ablation.

## 12. Reproduction

```bash
python gen_all.py                                   # simulate all conditions -> data/
CUDA_VISIBLE_DEVICES=0 python run_matrix.py --shard 0 --shards 3 --out results/main.jsonl   # one per GPU
python make_figures.py                              # figures/ + numbers.json
```

Code: `euv-cdi-usaf/` (`usaf.py` chart, `sim.py` measurement, `recon.py` reconstruction, `run_matrix.py` matrix, `regime.py` and `make_figures.py` analysis; design notes in `DESIGN.md`; optics in `optics.py`, `OPTICS.md`, `blender_optics.py`, `make_optics_figure.py`; specimens in `specimens.py`, `run_specimens.py`, `make_specimen_figures.py`). 244 matrix runs plus 32 specimen runs. Runtime per run: HIO+ER about 20 s, DPS 50–100 s on one A6000.
