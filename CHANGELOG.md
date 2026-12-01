# Changelog

All notable user-facing changes to **CurveMetric Engine** are documented in this file.

This project follows the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format and adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Future beta updates and improvements will be listed here prior to release.

---

## [v1.0.0-beta1] - 2026-12-01 — Initial Beta Release

### Added
- **Quantification & Standard Curves:** Weighted (`None`, `1/y`, `1/y²`, `1/yⁿ`, `1/S²`) and unweighted **4PL**, **5PL**, and **Linear** calibration curves with automatic LLOQ/ULOQ and calibrator recovery validation, plus a unified editable `Interpolate Unknowns` table with automatic QC role detection and `% Recovery` / `Pass`/`Fail` evaluation.
- **Dose-Response Modeling:** Multi-curve **4PL**, **5PL**, and **Linear** regression with `EC20`/`EC50`/`EC80` reporting, replicate scatter & error bars, confidence bands, residual diagnostics, AIC model advisor, and flexible parameter constraints (`Fixed`, `≥`, `≤`, `Between`, `Global`).
- **Relative Potency (USP &lt;1032&gt; / &lt;1034&gt; / Ph. Eur. 5.3.3.3):** **Parallel Line Analysis (`PLA-4PL`, `PLA-5PL`, `PLA-Linear`)** with parallelism and linearity assessments in Global or Pairwise comparison modes, plus **Slope-Ratio Assay (`SRA`)**.
- **Enzyme Kinetics:** **Michaelis–Menten** ($K_m$, $V_{\max}$), **Substrate Inhibition** ($K_i$), and **Allosteric Sigmoidal** ($K_{\text{half}}$, Hill $h$) fitting with full single-curve and global (shared) parameter constraints.
- **Peak Fitting & Deconvolution:** **Gaussian**, **Bi-Gaussian**, **Lorentzian**, **Voigt**, **EMG**, **Dropline**, and **Tangential Skim** peak integration for continuous chromatographic and electropherogram traces.
- **Microplate Studio:** 96-well and 384-well instrument CSV/TSV parser with reusable visual plate templates.
- **WYSIWYG Assay Reporting:** Multi-page interactive report designer with native vector PDF export.
- **Windows x64 Distributions:** Per-user Installer (`CurveMetricEngine-Setup-v1.0.0-beta1.exe`, no admin privileges required) and Portable archive (`CurveMetricEngine-Portable-v1.0.0-beta1.zip`).

### Known Beta Notes
- While builds are in beta and not yet code-signed, Windows SmartScreen may display *"Windows protected your PC"* on first launch—click **More info → Run anyway** to proceed.
