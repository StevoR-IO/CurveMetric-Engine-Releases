<div align="center">
  <img src="assets/logo.png" alt="CurveMetric Engine" width="96" />
  <h1>CurveMetric Engine</h1>
  <p><strong>Data Regression, Bioassay &amp; Relative Potency Analysis Platform</strong></p>

  <p>
    <a href="https://github.com/StevoR-IO/CurveMetric-Engine-Releases/releases">
      <img src="https://img.shields.io/badge/Release-v1.0.0--beta1-0284c7?style=flat-square&logo=github" alt="Current Release" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%20x64-334155?style=flat-square&logo=windows" alt="Windows x64" />
    <a href="mailto:support@curvemetricengine.com">
      <img src="https://img.shields.io/badge/Support-support%40curvemetricengine.com-475569?style=flat-square" alt="Support" />
    </a>
  </p>
</div>

---

This repository hosts official compiled desktop builds and release notes for **CurveMetric Engine**.

> [!NOTE]
> **Pre-Release Beta Notice:** While builds are in beta and not yet code-signed, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** to launch.

---

## Downloads

> **Current Release:** **`v1.0.0-beta1`** *(2026-12-01 — Initial Beta Release)*
> Quantitation, Dose-Response, USP &lt;1034&gt; Relative Potency (PLA/SRA), Enzyme Kinetics, Peak Deconvolution, Microplate Studio, and WYSIWYG PDF Reporting.
> [**Download on Releases Page →**](https://github.com/StevoR-IO/CurveMetric-Engine-Releases/releases) · [**Full Changelog (`CHANGELOG.md`) →**](./CHANGELOG.md)

| Distribution | Recommended For | Notes |
|---|---|---|
| **Windows Installer (`.exe`)** | Most lab &amp; corporate PCs | Per-user install (`%LOCALAPPDATA%\Programs`) — no admin rights required, Start Menu shortcut, `.cme` file association |
| **Windows Portable (`.zip`)** | Zero-install / USB / restricted networks | Extract anywhere and run `CurveMetricEngine.exe` |

- **Download Current Release:** [**Releases Page →**](https://github.com/StevoR-IO/CurveMetric-Engine-Releases/releases) · [**Release History (`CHANGELOG.md`) →**](./CHANGELOG.md)

---

## Key Capabilities

- **Quantification &amp; Standard Curves:** Weighted and unweighted **4PL**, **5PL**, and **Linear** calibration curves with automatic LLOQ/ULOQ checks, `%CV`, `%Recovery`, and unknown sample interpolation.
- **Dose-Response Modeling:** Multi-curve **4PL**, **5PL**, and **Linear** regression with `EC20`/`EC50`/`EC80` reporting, replicate scatter &amp; error bars, confidence bands, residual diagnostics, and AIC model selection.
- **Relative Potency (USP &lt;1032&gt; / &lt;1034&gt; / Ph. Eur. 5.3.3.3):**
  - **Parallel Line Analysis (`PLA-4PL`, `PLA-5PL`, `PLA-Linear`)** with parallelism &amp; linearity assessments in Global or Pairwise comparison modes.
  - **Slope-Ratio Assay (`SRA`)** for arithmetic-dose linear bioassays with common-intercept potency estimation.
- **Enzyme Kinetics:** **Michaelis-Menten ($K_m$, $V_{\max}$)**, **Substrate Inhibition ($K_i$)**, and **Allosteric Sigmoidal ($K_{\text{half}}$, Hill $h$)**.
- **Peak Fitting &amp; Deconvolution:** **Gaussian**, **Bi-Gaussian**, **Lorentzian**, **Voigt**, **EMG**, **Dropline**, and **Tangential Skim** peak integration for continuous traces.
- **Microplate Studio:** 96-well and 384-well instrument CSV/TSV parser with reusable visual plate templates.
- **WYSIWYG Assay Reporting:** Multi-page interactive report designer with native vector PDF export.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit, x86_64)
- **Memory:** 4 GB RAM minimum (8 GB+ recommended for large multi-plate workspaces)
- **Disk Space:** ~400 MB free space
- **Permissions:** No administrator privileges required

---

## Evaluation, Licensing &amp; Support

- **Evaluation Trial:** New desktop installations can activate a free time-limited evaluation trial directly from the activation dialog on first launch.
- **Licensing &amp; Inquiries:** [**support@curvemetricengine.com**](mailto:support@curvemetricengine.com)
- **Bug Reports:** In the desktop app, click **Help → Report a Bug / Send Feedback…** and attach your diagnostic log from **Help → Save Runtime Log…**, or email [**support@curvemetricengine.com**](mailto:support@curvemetricengine.com).

---

## Software Disclaimer

- **Research &amp; Evaluation Use Only:** CurveMetric Engine is analytical software intended exclusively for research, evaluation, and general data analysis. It is **not** a medical device, has **not** been cleared, approved, or certified by the U.S. FDA, EMA, or any regulatory authority, and is **not** pre-validated for GxP, GMP, GLP, GCP, or 21 CFR Part 11 compliance. Do not use it for clinical diagnostics, patient treatment, or unvalidated product release. Users are solely responsible for independently verifying all calculations, curve fits, relative potency estimates, and exported reports before any scientific, regulatory, quality-control, or commercial reliance.
- **No Warranty &amp; Limitation of Liability:** This software is provided strictly **"AS IS"** and **"AS AVAILABLE"**, with all faults and without warranty of any kind, express, implied, or statutory. To the maximum extent permitted by applicable law, in no event shall the author or copyright holder be liable for any direct, indirect, incidental, special, exemplary, consequential, or punitive damages, loss of data, or corruption of research arising out of or relating to the download, installation, or use of this software. Use is governed by the End User License Agreement (`eula.txt`) included with the application.

---

<div align="center">
  <sub>© 2026 S. Radi. All rights reserved. CurveMetric Engine binaries are proprietary; source code is not distributed in this repository.</sub>
</div>
