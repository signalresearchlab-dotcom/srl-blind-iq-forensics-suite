# SRL Blind IQ Forensics, Sub-Hz CFO Recovery & Parseval Spectral Auditor

An industrial-grade **RF & Baseband Signal Forensics Toolkit** built in **Python & NumPy** for blind complex IQ auditing, adaptive envelope burst segmentation, sub-Hz Carrier Frequency Offset (CFO) centering, and Parseval-verified spectral leakage analysis.

## Visual Diagnostic Outputs

### 1. Adaptive Time-Domain Envelope & Baseband I/Q Trajectory
![IQ Envelope and Constellation](results/01_iq_envelope_burst_segmentation.png)

### 2. Blind Sub-Hz Carrier Frequency Offset (CFO) Recovery & Spectral Comb Alignment
![CFO Recovery and Baseband Centering](results/02_cfo_recovery_baseband_centering.png)

### 3. Window Sidelobe Leakage, ENBW & Parseval Energy Conservation Audit
![Parseval and Window ENBW Benchmark](results/03_parseval_41window_enbw_benchmark.png)

## Key Engineering Capabilities
* **Machine-Precision Parseval Verification:** Validates time-domain vs. frequency-domain energy conservation down to IEEE-754 floating-point precision (`~1.6e-16` relative error).
* **Blind Sub-Hz CFO Estimation & Removal:** Recovers carrier frequency offsets via spectral-centroid tracking and complex exponential mixing, aligning fine multi-tone combs (`20 Hz` spacing) to `0.00 Hz` baseband reference.
* **Adaptive Burst Segmentation & Window ENBW Profiling:** Separates active signal bursts from background noise floors and benchmarks Equivalent Noise Bandwidth (ENBW) vs. sidelobe suppression across rectangular, cosine-sum, and Kaiser window families.

## Repository Structure

* `scripts/srl_blind_iq_auditor.py` — End-to-end IQ forensic auditor and 3-figure visual report generator.
* `results/01_iq_envelope_burst_segmentation.png` — Time-domain envelope gate and baseband I/Q trajectory plot.
* `results/02_cfo_recovery_baseband_centering.png` — Before/after CFO spectral alignment plot.
* `results/03_parseval_41window_enbw_benchmark.png` — Sidelobe leakage and ENBW benchmark plot.
* `results/srl_blind_iq_audit_report.json` — Quantitative RF audit metrics.

---

## Author & License

- **Author:** Shahnawaz Khurram — Principal RF & DSP Engineer
- **Organization:** [Signal Research Lab](https://github.com/signalresearchlab-dotcom)
- **License:** MIT License (`Copyright (c) 2026 Shahnawaz Khurram — Signal Research Lab`)

## Consulting, Custom R&D & Collaboration

![Signal Research Lab — Consulting & Collaboration](https://raw.githubusercontent.com/signalresearchlab-dotcom/srl-blind-iq-forensics-suite/main/SIGNAL_RESEARCH_LAB_SERVICES.png)
