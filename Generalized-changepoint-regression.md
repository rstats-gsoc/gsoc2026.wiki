## Background

Changepoint are ubiquitous in modern data streams.  The availability of statistically appropriate techniques in open-source software directly corresponds to rigor of techniques used in application areas.  Traditional changepoint methods consider the mean, variance, and trend, with some techniques available for correlation and other processes like point process and networks.  But the core building block in statistics and AI techniques is regression.  The availability of flexible regression techniques that can contain changepoints is much more limited and this project seeks to make more of these available through open-source software.

## Related work

The longstanding available package is `strucchange` which allows users to specify a model via the standard `lm` syntax.  A recent package `fastcpd` utilises an approximation to the PELT algorithm using Gradient Descent updates but also provides a regression cost function.  If a Bayesian approach is preferred then `mcp` is also available.  Whilst harder to use for practitioners, `changepointGA` can take a user-defined cost function which could be specified to be least-squares regression.

All of the above packages consider that when a changepoint occurs, it must be present in all the regression variables at the same time.  Thus one cannot, for example, have a fixed seasonal component and change in the trend.  This is challenging as all changepoint algorithms use the changepoints to break the statistical formulation of the problem into smaller pieces, this is no longer possible with non-changing components that need to be estimated.

## Details of your coding project

Recent work from the mentors has developed a changepoint approach where users can feed a changepoint algorithm both fixed and changing regression covariates.  This project will take the prototype code, which is currently hardcoded for different regression models, create a generic function which can take all regression types (including time series), and a user interface along with post-analysis functions such as summarize, print, and plot.  These will be bundled into an R package with documentation and testing that can be submitted to CRAN.

If time allows, adding mixed effects or non-parametric regression models would be neat.

## Expected impact

This package will fill a gap that practitioners have been requesting for years.  We see it being a valuable contribution to the community.

## Mentors

Contributors, please contact mentors below after completing at least one
of the tests below.

- EVALUATING MENTOR: Rebecca Killick <r.killick@lancaster.ac.uk> is the
  author of eleven CRAN packages including `changepoint`, and a previous GSOC mentor.
- Colin Gallagher <cgallag@clemson.edu> is the author of `weightedPortTest` on CRAN,
 and a previous GSOC mentor.


## Tests

Contributors, please do one or more of the following tests before contacting the mentors above.

Easy: Load the `changepoint` and `EnvCpt` packages, create a time series with changing AR structure, run only the change in AR1 and AR2 algorithms from `EnvCpt` NOT using the `envcpt` function (i.e. using the non-exported functions in the package) and plot the results.

Medium: Fork the [`changepoint`](https://github.com/rkillick/changepoint) or [`EnvCpt`](https://github.com/rkillick/EnvCpt) package on GitHub and write some new tests to increase the code coverage. Commit these back to the main repository.

Hard: Wrap your easy task into an `R` function that takes arguments to fit a change in AR1/AR2 with or without a trend, remembering to include checks on your code. Write a package which includes tests for your functions. Upload to GitHub and link in GitHub Actions testing and code coverage via `covr`.

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.
- **Pratik Bangerwa** | [GitHub Profile](https://github.com/Delta17920) | [Test Solutions](https://github.com/Delta17920/chngpoint)

- **Atharv Raskar** - Profile- (https://github.com/atharv-1511/), [Repo]- (https://github.com/atharv-1511/GCR-GSoC-2026), Easy Test [AR Changepoint Detection using EnvCpt Non-exported Functions]- (https://github.com/atharv-1511/GCR-GSoC-2026/blob/main/easy_test.R), Medium Test [EnvCpt Test Coverage - 118 Comprehensive Tests (PR #17)]- (https://github.com/rkillick/EnvCpt/pull/17), Hard Test [arcpt Package - Changepoint Detection in Regression Models (v0.2.0)]- (https://github.com/atharv-1511/arcpt)