# Uncertainty Quantification in AI Models: A Framework for Predictive Maintenance and Risk Analysis

> This repository implements an Uncertainty Quantification (UQ) framework for predictive maintenance of industrial systems, developed as a **BSc thesis** at the Faculty of Electrical Engineering, University of Sarajevo.

> **Author:** Muhamed Džafić &nbsp;·&nbsp; Department of Computer Science and Informatics

---

## Motivation

Deterministic predictive maintenance models give only a point prediction:

> *"The engine will fail in 47 cycles."*

That is not enough for safety-critical industrial applications such as aviation and energy. An engineer deciding whether to shut down a system needs to know *what* the model predicts and also *how confident* it is in that prediction. They also need to know whether the uncertainty comes from noise in the data or from the model not having seen similar cases.

This work develops a framework that provides a measure of confidence with every prediction:

> *"Remaining useful life: 50 ± 13 cycles."*

---

## Problem and hypothesis

**Problem:** Deterministic models predict RUL (Remaining Useful Life) without any measure of confidence. This is not sufficient for safety-critical industrial applications, and it does not allow distinguishing data noise from the model's lack of knowledge.

**Hypothesis:** UQ methods based on different probabilistic principles (MC Dropout, Deep Ensemble, Hybrid BNN) produce qualitatively different uncertainty profiles and different calibration quality. At the same time, their point-prediction accuracy is statistically comparable to a deterministic baseline. Accuracy and uncertainty calibration are therefore two independent dimensions of model quality.

MC Dropout and the Hybrid BNN generate uncertainty through stochastic sampling. Unlike Deep Ensemble, they therefore allow an approximate decomposition into epistemic and aleatoric components. Conformal prediction, as a post-hoc technique, can calibrate all models to a target statistical coverage of 95%.

---

## Dataset

**NASA CMAPSS FD001**: simulated run-to-failure data of turbofan engines (one operating condition, one fault mode).

- 100 engines in the training set (run-to-failure), 100 engines in the test set
- 21 sensor channels + 3 operational settings
- After EDA, 7 constant sensors were removed, reducing the feature set from 24 to 17 variables
- RUL clipped at 125 cycles (piecewise linear degradation model: in early stages, the engine shows no measurable signs of degradation)
- Input sequence length of 40 cycles, chosen by sensitivity analysis
- After filtering out engines with too few cycles for W=40, the final test set contains 96 engines

---

## Implemented methods

All four methods share the same LSTM backbone. The architecture is a controlled variable, and the only difference is the UQ mechanism.

| Method | Architecture | Output |
|---|---|---|
| **Baseline LSTM** | LSTM(64) → Drop(0.3) → LSTM(32) → Drop(0.3) → Dense(32) → Dense(1) | RUL (point prediction) |
| **MC Dropout** | Same backbone, dropout **active at inference** (T=100 stochastic passes) | mean ± std |
| **Deep Ensemble** | K=5 independently trained instances, each giving M=20 passes (100 samples total) | mean ± std |
| **Hybrid BNN** | Deterministic LSTM layers (dropout 0.4), dense layers are **DenseVariational** (reparameterization trick, T=100 passes) | mean ± std |

### Conformal prediction

Implemented as a *post-hoc* calibration technique. It calibrates all models to a target coverage of 95% without retraining, with a theoretical coverage guarantee.

---

## Experimental setup

- 50 training epochs (EarlyStopping, patience=10), batch size 64, Adam
- All hyperparameters (window length W, dropout rate p, number of epochs) chosen by OFAT sensitivity analysis on the validation set
- Results come from 10 independent runs of the full experiment, each with a different random seed, and are reported as mean ± std. This avoids drawing conclusions from a single, possibly unrepresentative run.
- Visualizations that need the full set of per-engine predictions were made on one representative run: scatter plots, uncertainty profiles, decomposition, calibration diagram, conformal and bootstrap analyses. That run was chosen as the one where the coverage of all three UQ models was closest to the average across all 10 runs.

---

## Results (10 independent runs, mean ± std)

| Model | RMSE | MAE | Coverage (95%) | NLL | MIW | MACE |
|---|---|---|---|---|---|---|
| Baseline LSTM | 14.42 ± 0.28 | 10.24 ± 0.27 | — | — | — | — |
| MC Dropout | 14.35 ± 0.18 | 10.33 ± 0.21 | 0.80 ± 0.03 | 4.34 ± 0.20 | 31.12 ± 1.47 | 0.14 ± 0.03 |
| Deep Ensemble | 14.17 ± 0.11 | 9.99 ± 0.10 | 0.82 ± 0.02 | 4.16 ± 0.14 | 32.26 ± 1.53 | 0.09 ± 0.02 |
| Hybrid BNN | 14.46 ± 0.23 | 10.35 ± 0.22 | 0.85 ± 0.04 | 4.19 ± 0.29 | 37.20 ± 3.61 | 0.09 ± 0.03 |

Bootstrap 95% confidence intervals for RMSE (1000 iterations, representative run) fully overlap for all four models, so the differences in accuracy are not statistically significant.

### Effect of conformal prediction (representative run, 77 test engines after setting aside the calibration set)

| Model | Coverage (before) | Coverage (after CP) | Width (before) | Width (after CP) |
|---|---|---|---|---|
| MC Dropout | 0.792 | 0.948 | 30.12 | 63.75 |
| Deep Ensemble | 0.818 | 0.922 | 31.71 | 55.57 |
| Hybrid BNN | 0.831 | 0.961 | 38.52 | 68.43 |

Conformal calibration brings coverage close to the nominal target for all methods, but it does not equalize interval width. Deep Ensemble keeps the narrowest, and therefore most informative, calibrated intervals.

### Uncertainty decomposition (aleatoric vs. epistemic, approximate heuristic)

| Model | Aleatoric (std, cycles) | Epistemic (std, cycles) | Epistemic share |
|---|---|---|---|
| MC Dropout | 6.30 | 1.47 | 19.10% |
| Hybrid BNN | 8.34 | 1.64 | 16.64% |

The aleatoric component (inherent data noise and variability of degradation) consistently dominates in both models, which matches the physical nature of engine degradation. Deep Ensemble is excluded from the decomposition. Its variance comes from a hierarchical mixture of disagreement between models and internal dropout sampling, so the simple heuristic has no clear conceptual meaning for it.

---

## Key findings

- **Accuracy and calibration are independent dimensions of model quality.** Bootstrap analysis confirms that the four models do not differ statistically in RMSE, so adding probabilistic treatment does not hurt predictive accuracy. The models do, however, differ clearly in the quality of their uncertainty calibration.
- **No method dominates on all metrics at once:**
  - **Deep Ensemble** has the most stable accuracy across runs (RMSE std = 0.11) and the narrowest, most informative intervals, both before and after conformal calibration. The cost is about 5× higher training compute.
  - **Hybrid BNN** reaches the highest prediction interval coverage (0.85) and, with conformal calibration, stays closest to the nominal 95% target (0.961). On NLL and MACE it is statistically tied with Deep Ensemble.
  - **MC Dropout** is the simplest to implement, with no changes to the architecture or training. However, it is consistently the worst calibrated method on all three calibration metrics (coverage, NLL, MACE).
- **MC Dropout and Hybrid BNN** allow an approximate decomposition of uncertainty into epistemic and aleatoric components. Deep Ensemble does not, because of the mixed nature of its variance. This helps interpretability in industrial applications. High epistemic uncertainty signals that the model has not seen enough similar cases, while high aleatoric uncertainty points to inherent unpredictability of the engine itself.
- **Conformal prediction** successfully calibrates all three methods to coverage close to 95%, but it does not solve interval sharpness (width). The choice of UQ method still matters after calibration.

> **Conclusion:** The "best" model depends on the priority of the application. Deep Ensemble offers stable accuracy and narrow intervals, Hybrid BNN the highest coverage, and MC Dropout the simplest implementation with the possibility of uncertainty decomposition. This is consistent with the broader literature, which shows that there is no universally superior UQ method for remaining useful life prognostics.

---

## Evaluation metrics

- **RMSE / MAE**: point prediction accuracy
- **Coverage Probability (CP)**: share of true values that fall inside the prediction interval
- **Mean Interval Width (MIW)**: average width of the prediction interval (narrower = sharper)
- **Negative Log-Likelihood (NLL)**: a proper scoring rule that evaluates accuracy and calibration together
- **Mean Absolute Calibration Error (MACE)**: average deviation of observed from nominal coverage across the full range of confidence levels

## Tech stack

Python, TensorFlow/Keras 2.20 (including a custom implementation of the `DenseVariational` layer), scikit-learn, SciPy, NumPy, pandas. Developed and tested in Google Colab.

## Repository structure

```
/code        Jupyter notebooks:
               - full implementation (EDA, training, evaluation, 10 runs)
               - hyperparameter sensitivity analysis (W, dropout rate p, number of epochs)
/data        CMAPSS FD001 dataset
/docs        Written thesis, literature and related documents
README.md    Project description
```

## References

Key literature the work is based on: Gal & Ghahramani (2016), MC Dropout; Lakshminarayanan et al. (2017), Deep Ensembles; Blundell et al. (2015), Bayes by Backprop; Kendall & Gal (2017), aleatoric/epistemic decomposition; Saxena et al. (2008), CMAPSS; Basora et al. (2023), benchmark of UQ methods in prognostics.
