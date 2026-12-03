# Applied Machine Learning & Statistical Modeling

**DS 6400 — Advanced Machine Learning I | University of Virginia**

A computational data science portfolio developed during my PhD, combining statistical learning, mathematical modeling and reproducible R implementations.

The portfolio connects statistical learning methods with research questions in exercise physiology, wearable technology, biomedical research and human-performance analytics, with an emphasis on model development, validation and interpretation.

**11 chapters · 4 applied research examples · 2 Monte Carlo studies · 1,200 simulation repetitions**

📖 **[Explore the Interactive Portfolio](https://christinakosti.github.io/ds6400-portfolio/)**

## Technical highlights

- **Algorithm implementation:** Custom regularization penalties and constrained convex optimization in R.
- **Applied predictive modeling:** Random Forest modeling using 2,240 simulated person-days of wearable data.
- **High-dimensional modeling:** Feature selection across 243 correlated physiological features in a simulated dataset.
- **Nonlinear modeling:** Restricted cubic splines, basis orthonormalization and functional fusion.
- **Statistical validation:** Parallelized Monte Carlo simulations, cross-validation, independent test-set evaluation and numerical sensitivity analysis.

## Featured applied examples

| Application | Where to look | What the analysis demonstrates |
|---|---|---|
| **Wearables → next-day performance** | **Chapter 4** · [Case study](https://christinakosti.github.io/ds6400-portfolio/04-random-forests.html#case-study-predicting-next-day-performance) · [Sleep × training-strain interaction](https://christinakosti.github.io/ds6400-portfolio/04-random-forests.html#do-sleep-and-training-strain-interact) | A **simulated longitudinal wearable dataset** with 160 individuals and 2,240 person-days. Random Forest predicts next-day performance from sleep, HRV, resting heart rate, training strain, and other features. The analysis examines out-of-bag error, permutation importance, nonlinearities, and interactions. |
| **Muscle strength → nonlinear modeling** | **Chapter 5** · [Muscle-strength example](https://christinakosti.github.io/ds6400-portfolio/05-polynomial-regression.html#applied-research-example-muscle-strength-assessment) · [Polynomial basis comparison](https://christinakosti.github.io/ds6400-portfolio/05-polynomial-regression.html#comparison-of-polynomial-bases) | Compares **natural/raw, Bernstein, and orthogonal polynomial bases** using simulated age–strength data. The chapter also connects polynomial modeling to my published research involving knee-joint angles and isokinetic strength assessment. |
| **Electrical impedance myography → handgrip strength** | **Chapter 7** · [Physiological example](https://christinakosti.github.io/ds6400-portfolio/07-regularization-elastic-net.html#computational-exploration-a-physiological-example) · [Feature selection](https://christinakosti.github.io/ds6400-portfolio/07-regularization-elastic-net.html#variable-selection-and-the-grouping-effect) | Compares **Ridge, LASSO, and Elastic Net** for predicting handgrip strength using **243 correlated, simulated EIM features**. Includes coefficient paths, cross-validation, correlated-feature selection, and independent test-set evaluation. |
| **Physical activity, sedentary behavior → HDL cholesterol** | **Chapter 8** · [Information-sharing models](https://christinakosti.github.io/ds6400-portfolio/HW9.html#comparing-information-sharing-models) · [Nonlinear response surfaces](https://christinakosti.github.io/ds6400-portfolio/HW9.html#group-specific-nonlinear-response-surfaces) · [Contrast coding](https://christinakosti.github.io/ds6400-portfolio/HW9.html#sensitivity-to-contrast-coding) | Uses **NHANES data** to examine how age and BMI relate to HDL cholesterol across physical-activity and television-viewing groups. Compares shared and group-specific regression models, nonlinear spline relationships, selective regularization, and sensitivity to contrast coding. |

**Data transparency:** The wearable-performance, age–strength, and EIM datasets are **simulated teaching examples**, not clinical validation studies. Chapter 8 uses observational NHANES survey data. The examples illustrate statistical methods and should not be interpreted as evidence of causal relationships.

## Featured final project — Structured Regularization

Two Monte Carlo simulation studies investigating variable selection, categorical structure recovery, and predictive performance using structured regularization.

- **[Simulation 1: Categorical Variable Selection and Fusion](https://christinakosti.github.io/ds6400-portfolio/10-final-project-sim1.html)** — Comparison of LASSO, Group LASSO, and Adaptive Categorical Fusion.
- **[Simulation 2: Nonlinear Relationships](https://christinakosti.github.io/ds6400-portfolio/11-final-project-sim2.html)** — Extension to category-specific nonlinear functions using orthonormalized restricted cubic splines and whole-function fusion.

The project includes custom penalty implementations, constrained convex optimization (CVXR and CLARABEL), cross-validation, 1,200 Monte Carlo repetitions across both studies, paired performance comparisons and numerical sensitivity analyses.

## Explore the full portfolio

| Chapter | Topics / techniques | Key sections |
|---|---|---|
| [**1. Cross-Validation Selection Bias**](https://christinakosti.github.io/ds6400-portfolio/01-cross-validation-selection-bias.html) | Selection bias in model evaluation, nested cross-validation, k-nearest neighbors, held-out testing, and repeated simulation | [Computational exploration](https://christinakosti.github.io/ds6400-portfolio/01-cross-validation-selection-bias.html#computational-exploration) |
| [**2. The .632+ Bootstrap Method**](https://christinakosti.github.io/ds6400-portfolio/02-632-plus-bootstrap.html) | Bootstrap estimation of prediction error, apparent and out-of-bag error, .632 and .632+ estimators, and the bias–variance tradeoff | [Computational exploration](https://christinakosti.github.io/ds6400-portfolio/02-632-plus-bootstrap.html#computational-exploration) |
| [**3. Partial Dependence Plots**](https://christinakosti.github.io/ds6400-portfolio/03-pdp-visualizing-the-model.html) | Model interpretation, nonlinear relationships, Random Forest and spline-regression PDPs, and limitations with correlated predictors | [Simulation and PDPs](https://christinakosti.github.io/ds6400-portfolio/03-pdp-visualizing-the-model.html#computational-exploration) |
| [**4. Random Forests**](https://christinakosti.github.io/ds6400-portfolio/04-random-forests.html) | Ensemble learning, bagging, random predictor selection, out-of-bag evaluation, variable importance, and interactions | [Wearable-performance case study](https://christinakosti.github.io/ds6400-portfolio/04-random-forests.html#computational-demonstration) |
| [**5. Polynomial Regression**](https://christinakosti.github.io/ds6400-portfolio/05-polynomial-regression.html) | Polynomial basis expansions, numerical stability, natural/Bernstein/orthogonal polynomials, and nonlinear muscle-strength relationships | [Research application](https://christinakosti.github.io/ds6400-portfolio/05-polynomial-regression.html#applied-research-example-muscle-strength-assessment) · [Basis comparison](https://christinakosti.github.io/ds6400-portfolio/05-polynomial-regression.html#comparison-of-polynomial-bases) |
| [**6. HW7: Regularization**](https://christinakosti.github.io/ds6400-portfolio/HW7.html) | High-dimensional regression using the riboflavin dataset; Ridge, LASSO, Elastic Net, principal component regression, and cross-validated model comparison | [Regularization methods](https://christinakosti.github.io/ds6400-portfolio/HW7.html#ridge-regression) · [Model comparison](https://christinakosti.github.io/ds6400-portfolio/HW7.html#model-comparison) |
| [**7. Regularization — Elastic Net**](https://christinakosti.github.io/ds6400-portfolio/07-regularization-elastic-net.html) | Elastic Net development, mathematical formulation, correlated predictors, the grouping effect, and physiological feature selection | [EIM and handgrip-strength example](https://christinakosti.github.io/ds6400-portfolio/07-regularization-elastic-net.html#computational-exploration-a-physiological-example) |
| [**8. HW9: Interactions and Information Sharing**](https://christinakosti.github.io/ds6400-portfolio/HW9.html) | NHANES, group-specific regression, information sharing, restricted cubic splines, Ridge/LASSO regularization, and contrast transformations | [Information sharing](https://christinakosti.github.io/ds6400-portfolio/HW9.html#comparing-information-sharing-models) · [Regularization](https://christinakosti.github.io/ds6400-portfolio/HW9.html#regularizing-group-specific-relationships) · [Contrast matrix](https://christinakosti.github.io/ds6400-portfolio/HW9.html#deriving-the-contrast-transformation-matrix) |
| [**9. Group LASSO and Fusion**](https://christinakosti.github.io/ds6400-portfolio/09-group-lasso-and-fusion.html) | Structured regularization, Group LASSO penalties and group selection, Fused LASSO, categorical-effect fusion, and comparison of penalties | [Group LASSO mathematics](https://christinakosti.github.io/ds6400-portfolio/09-group-lasso-and-fusion.html#why-can-an-entire-group-become-zero) · [Categorical fusion](https://christinakosti.github.io/ds6400-portfolio/09-group-lasso-and-fusion.html#fusion-of-categorical-effects) · [Method comparison](https://christinakosti.github.io/ds6400-portfolio/09-group-lasso-and-fusion.html#comparison-and-practical-considerations) |
| [**10. Categorical Variable Selection and Fusion**](https://christinakosti.github.io/ds6400-portfolio/10-final-project-sim1.html) | Adaptive categorical fusion, structured penalties, constrained optimization, Monte Carlo simulation, and structural recovery | [Monte Carlo results](https://christinakosti.github.io/ds6400-portfolio/10-final-project-sim1.html#monte-carlo-simulation) |
| [**11. Nonlinear Relationships**](https://christinakosti.github.io/ds6400-portfolio/11-final-project-sim2.html) | Restricted cubic splines, basis orthonormalization, functional fusion, category-specific nonlinear regression, and numerical sensitivity analysis | [Monte Carlo results](https://christinakosti.github.io/ds6400-portfolio/11-final-project-sim2.html#monte-carlo-simulation) |

## Technical skills

**Programming & tools:** R · Quarto · Git/GitHub · ggplot2 · Plotly · glmnet · CVXR · CLARABEL

**Statistical learning:** Regression · Random Forests · Structured regularization · Nonlinear modeling · Feature selection

**Computational methods:** Convex optimization · Custom penalty implementation · Basis transformations · Parallel computing

**Model validation & interpretation:** Cross-validation · Bootstrapping · Monte Carlo simulation · Sensitivity analysis · Permutation importance · Partial dependence plots