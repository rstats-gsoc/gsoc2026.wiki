## Background

The [`gamboostLSS`](https://cran.r-project.org/web/packages/gamboostLSS/index.html) package provides a powerful framework for fitting distributional regression models (GAMLSS) via model-based boosting, enabling flexible modelling of all distribution parameters (location, scale, shape) as function of covariates. However, it is currently limited to univariate responses.
In many applications, researchers measure multiple correlated outcomes simultaneously: systolic and diastolic blood pressure in cardiology, temperature and precipitation in climate science, or income and consumption in economics.

## Related work

While several `R` packages support bivariate distributional regression (`gamlss` with specific bivariate families, `VGAM` with copula support), none combine the key features needed for modern high-dimensional applications: flexible mixing of arbitrary marginal distributions, covariate-dependent copula parameters, and automatic variable selection via boosting. When dozens of potential predictors exist and it's unclear which covariates affect which distribution parameters, manual variable selection becomes impractical and data-driven approaches are essential.

## Details of your coding project

The contributor will extend the `gamboostLSS` package to support bivariate copula regression. This requires implementing new copula family infrastructure while maintaining full backward compatibility with existing functionality.

**CopulaFamily() constructor**

Implement a new family constructor that combines two marginal gamboostLSS families with a copula, e.g.:
```r
CopulaFamily(
  copula = c("gaussian", "clayton", "gumbel", "frank"),
  marginal1 = GaussianLSS(),
  marginal2 = PoissonLSS(),
  stabilization = c("none", "MAD", "L2")
)
```
This must return an object compatible with the existing `Families()` interface, including loss functions, negative gradients for all parameters (marginals + copula), risk computation, proper initialization, and parameter transformations ensuring valid ranges. The key design principle: marginal distributions are not hard-coded but freely combinable from existing gamboostLSS families.

The existing `glmboostLSS()` and `gamboostLSS()` must support copula families through iterative boosting over marginal and copula parameters. The implementation should follow the existing `gamboostLSS` design patterns for prediction, coefficient extraction, cross-validation output, and visualization via `plot()`. 

## Expected impact
This project extends `gamboostLSS` to support bivariate distributional copula regression following [Hans et al. (2023)](https://onlinelibrary.wiley.com/doi/10.1111/biom.13765) and [Briseño Sanchez et al. (2025)](https://journals.sagepub.com/doi/full/10.1177/09622802241313294), making these methods accessible to practitioners beyond the statistical methodology developers.

**Key impacts include:**

- First open-source implementation of boosting copulas
- Flexible combination of arbitrary marginal distributions (continuous, count, binary)
- Modular design enabling future extensions (new copula families and margins)
- Applicable across several areas

By providing an accessible implementation of recent methodological advances, this project expands bivariate regression modelling options in R.

## Mentors
Contributors, please contact the evaluating mentor below after completing at least one of the tests.

EVALUATING MENTOR: [Annika Strömer](https://www.uni-marburg.de/en/fb20/departments/cmh/imbs/team/annika-stroemer), annikastroemer@gmail.com, is an early career researcher (PostDoc) specializing on methodological developments on distributional copula regression and boosting methods at the University of Marburg. She also provided code for the statistical boosting packages mboost and gamboostLSS. She has authored different relevant publications on advanced statistical modelling for medical data (multivariate distributional regression, copula regression, dependent censoring) and is also co-author from multiple biomedical research papers. 

[Thomas Kneib](https://www.uni-goettingen.de/en/prof.+dr.+thomas+kneib/264255.html), tkneib@uni-goettingen.de, is Professor of Statistics at the University of Göttingen and one of the most prominent researchers in the field of distributional regression, Bayesian modelling and also boosting approaches. He has published multiple textbooks and landmark publications on Statistical Modelling and is also one of the two lead Editors of JRSS-C (Applied Statistics). He was also involved in the most prominent statistical boosting packages in `R` (`mboost` and `gamboostLSS`) and is also responsible for the `BayesX` software as well as its `R2BayesX` sibling. Furthermore he was involved in Software as `AuDoLab` (automated document labelling and classification), the `R` package `cAIC4` (automated model selection in mixed effect models) and also the `R` packages `gamlss` and `gamlss2` for distributional regression. 



## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

**Easy:** Install `gamboostLSS` and fit a univariate `GaussianLSS()` 
model on a publicly available dataset of your choice. Report the 
selected variables and the optimal `mstop` via cross-validation. 
Submit a short R script with comments.

**Hard:**  Simulate bivariate data (n=500) from a Gaussian copula with normally distributed margins and the following covariate-dependent parameters:
- Margin 1 for Y1: mean `μ1 =  1 + 2*X1 - 0.5*X2` and 
  standard deviation `σ1 = exp(0.5*X5)`
- Margin 2 for Y2: mean `μ2 = 0.5 - 1.5*X3 + X4` and 
  standard deviation `σ2 = exp(0.5 - 0.3*X6)`
- Copula dependence parameter: `ρ = tanh(1 + 1.5*X7)`
- p=20 covariates total (X1–X7 informative, X8–X20 noise)

1. Fit each margin separately using `glmboostLSS()` and optimize the stopping iterations
   `mstop` via 10-fold cross-validation
2. Fit a Gaussian copula model using the implementation from 
   [Hans et al. (2023) supplementary materials](https://academic.oup.com/biometrics/article/79/3/2298/7513798#supplementary-data)
3. Report the selected covariates for μ1, σ1, μ2, σ2, ρ, estimated coefficients for selected variables and the optimal `mstop`
4. Create a scatterplot of Y1 vs Y2 (observed data) and coefficient path plots for all parameters
   via `plot()`

Submit an R script with comments explaining each step and a short 
paragraph summarising your observations. testing

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.

* Aditya Karki, https://github.com/Aditya-karki1, https://github.com/Aditya-karki1/gsoc-gamboostLSS-test

* Bjarne Herbst, https://github.com/bjarneh22, https://github.com/bjarneh22/gamboostLSS_tests

* Mankameshwar Mishra, https://github.com/mankameshwarmishra5-cmd, https://github.com/mankameshwarmishra5-cmd/gamboostLSS-project
