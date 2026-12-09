# Python-for-chemists
Free beginner Python notebooks for chemists and materials scientists: XRD, UV-Vis, photocatalysis, supercapacitors and machine learning.

## Lessons

| Day | Topic | Notebook | Data |
|-----|-------|----------|------|
| 1 | Plot an XRD pattern | [Python_for_Chemists_Day1_XRD.ipynb](Python_for_Chemists_Day1_XRD.ipynb) | [xrd.csv](xrd.csv) |
| 2 | Find XRD peaks automatically + crystallite size (Scherrer equation) | [Day02_XRD_peaks_Scherrer.ipynb](Day02/Day02_XRD_peaks_Scherrer.ipynb) | [MnFe2O4_xrd.csv](Day02/MnFe2O4_xrd.csv) |
| 3 | Band gap from UV-Vis DRS: Kubelka–Munk + automatic Tauc plot | [Day03_Tauc_band_gap.ipynb](Day03/Day03_Tauc_band_gap.ipynb) | [TiO2_DRS.csv](Day03/TiO2_DRS.csv) |
| 4 | Dye degradation kinetics: C/C₀ plot + rate constant k, R², half-life | [Day04_degradation_kinetics.ipynb](Day04/Day04_degradation_kinetics.ipynb) | [MB_degradation_absorbance.csv](Day04/MB_degradation_absorbance.csv) |
| 5 | Specific capacitance from GCD curves: IR-drop correction + rate capability | [Day05_GCD_specific_capacitance.ipynb](Day05/Day05_GCD_specific_capacitance.ipynb) | [GCD_sample_data.csv](Day05/GCD_sample_data.csv) |
| 6 | EIS: Nyquist + Bode plots, equivalent-circuit fitting (Rs, Rct, CPE, Warburg) with errors + in-situ EIS (Rct vs potential) | [Day06_EIS_Nyquist_fitting_insitu.ipynb](Day06/Day06_EIS_Nyquist_fitting_insitu.ipynb) | [EIS_single_spectrum.csv](Day06/EIS_single_spectrum.csv), [EIS_insitu_potentials.csv](Day06/EIS_insitu_potentials.csv) |
| 7 | CV b-value analysis + capacitive vs diffusion contribution (Dunn method) + capacity from CV | [Day07_CV_b_value_Dunn.ipynb](Day07/Day07_CV_b_value_Dunn.ipynb) | [CV_scan_rates.csv](Day07/CV_scan_rates.csv) |
| 8 | Cycling stability: capacitance retention (vs cycle 1 and vs best cycle) + coulombic efficiency | [Day08_cycling_stability.ipynb](Day08/Day08_cycling_stability.ipynb) | [cycling_data.csv](Day08/cycling_data.csv), [gcd_first_last_cycles.csv](Day08/gcd_first_last_cycles.csv) |
| 9 | Ragone plot: energy density vs power density from device GCD curves (½CV² formula vs integrated V–t curve) | [Day09_Ragone_plot.ipynb](Day09/Day09_Ragone_plot.ipynb) | [ASC_discharge_curves.csv](Day09/ASC_discharge_curves.csv) |
| 10 | FTIR: % transmittance to absorbance, automatic baseline correction (ALS), peak finding + automatic band labels (CO₂ artifact warning) | [Day10_FTIR_baseline_peaks.ipynb](Day10/Day10_FTIR_baseline_peaks.ipynb) | [MnFe2O4_FTIR.csv](Day10/MnFe2O4_FTIR.csv) |
| 11 | Raman peak fitting (deconvolution): background removal, Lorentzian multi-peak fit, residual check, AIC test (1 vs 2 A1g peaks), results table + paper figure | [Day11_Raman_peak_fitting.ipynb](Day11/Day11_Raman_peak_fitting.ipynb) | [MnFe2O4_Raman.csv](Day11/MnFe2O4_Raman.csv) |
| 12 | XPS O 1s: C 1s charge correction, Shirley vs linear background, 3-component GL(30) fit, residual check, results table + paper figure (the "531 eV = oxygen vacancies" trap) | [Day12_XPS_O1s_fitting.ipynb](Day12/Day12_XPS_O1s_fitting.ipynb) | [MnFe2O4_XPS_C1s.csv](Day12/MnFe2O4_XPS_C1s.csv), [MnFe2O4_XPS_O1s.csv](Day12/MnFe2O4_XPS_O1s.csv) |
| 13 | BET surface area: BET plot, C constant, 4 Rouquerol checks + automatic range search, total pore volume + average pore diameter, paper figure (the "0.05–0.30 range" / negative-C trap) | [Day13_BET_surface_area.ipynb](Day13/Day13_BET_surface_area.ipynb) | [MnFe2O4_N2_isotherm.csv](Day13/MnFe2O4_N2_isotherm.csv) |
| 14 | VSM magnetic hysteresis loop: Mr and Hc from both branches (interpolated), high-field slope test, law of approach to saturation (LAS) fit for true Ms, squareness, magneton number n_B, anisotropy constant K, paper figure (the "Ms = M at the highest field" trap) | [Day14_VSM_hysteresis.ipynb](Day14/Day14_VSM_hysteresis.ipynb) | [MnFe2O4_VSM_loop.csv](Day14/MnFe2O4_VSM_loop.csv) |
| 15 | Batch processing: read a whole folder of instrument files (40 UV-Vis spectra) with one loop, get sample + time from file names, baseline-corrected peak absorbance, C/C₀ and rate constant k for every catalyst, one Excel summary file + paper figure (works for FTIR, XRD, Raman, PL, GCD…) | [Day15_batch_processing.ipynb](Day15/Day15_batch_processing.ipynb) | [uvvis_data/](Day15/uvvis_data) (40 files) |
