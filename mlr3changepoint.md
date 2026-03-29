## Background

Change-point detection is an important problem in sequential data such as time series and genomic data.
There are many change-point algorithms in R, with various interfaces.

## Related work

- changepoint
- binsegRcpp
- fpop
- dust
- penaltyLearning
- rupturesRcpp
- PeakSeg packages

## Details of your coding project

Implement a new task type in mlr3 for weakly supervised change-point detection.
Task table has one row for each labeled data sequence, and two columns

- lazy tensor or list column for data sequence (10e1 to 10e7 data points)
- list column for labels, each entry a table with columns start, end, label
- support for labels for either regular change-point (0,1, 1+ labels, calc via penaltyLearning package) or peak detection (noPeaks, peakStart, peakEnd, peaks, calc via peakError package).

New measures
- error/accuracy with respect to labeled regions
- ROC curves and AUC

New Learners
- penaltyLearning::IntervalRegressionCV
- xgboost AFT
- mmit / mmif

Tests and documentation, vignettes, CRAN submission.

## Expected impact

This project will make it easier to compare different approaches for weakly supervised change-point detection in R.

## Mentors

Contributors, please contact mentors below after completing at least one
of the tests below.

- EVALUATING MENTOR: Toby Hocking <toby.hocking@r-project.org> is the
  author of R PeakSeg packages and penaltyLearning.
- Sebastian Fischer is auther of mlr3torch.

## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

- Easy: run changepoint or binsegRcpp on your data of choice, and plot the results.
- Medium: run two algos on two data sets and make a plot that shows differences between algos.
- Hard: run penaltyLearning::IntervalRegressionCV on neuroblastoma data. Code a train/test split and compute test accuracy and ROC curves.
  - comparison with constant penalty baseline, and BIC, add those as other curves on ROC plot.
  - use K-fold CV on labels, instead of a single train/test split.
  - please read my tutorial. https://tdhock.github.io/change-tutorial/Supervised.html

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST RESULTS.
- **Pratik Bangerwa**, [GitHub Profile](https://github.com/Delta17920), [Test Results](https://github.com/Delta17920/mlr3) 
- Huy Nhat Minh Nguyen | [Github](https://github.com/sleepysnorlax05) | [Solutions for all 3 tests](https://github.com/sleepysnorlax05/mlr3changepoint)
- **Mihlalidataweb** | [GitHub Profile](https://github.com/Mihlalidataweb) | [mlr3changepoint Solution](https://github.com/Mihlalidataweb/mlr3changepoint)
- **sommeraxe** | [GitHub](https://github.com/sommeraxe) | [solutions](https://github.com/sommeraxe/mlr3changepointgsoc2026)