## Background

Changepoint are ubiquitous in modern data streams.  The availability of statistically appropriate techniques in open-source software directly corresponds to rigor of techniques used in application areas.  Traditional changepoint methods consider the mean, variance, and trend, with some techniques available for correlation and other processes like point processes and networks.  Traditional frequentist changepoint detection has traditionally struggled with the construction of confidence sets for the changepoint locations due to the discrete nature of this parameter.  This project seeks to make analytical confidence intervals available for the PELT and Segment Neighbourhood exact multiple changepoint algorithms through open-source software.

## Related work

Confidence sets for changepoint detection are typically constructed using bootstrapping or simulation based techniques.  This includes those in the `mosum`, `mcp`, and `segmented` packages.  All of these packages consider confidence sets for changepoint locations conditional on the number of changepoints (and often on the locations of neighbouring changepoints).  We will implement a recent confidence set approach that gives confidence sets jointly for the segmentations themselves, across both the number and location of changepoints.  

## Details of your coding project

Recent work from the mentors has developed a confidence set for both the number and locations of changepoints designed for likelihood based cost functions and the exact search strategies.  This project will take the prototype code, which is currently hardcoded for different cost functions, create a generic function which can take all cost functions (including time series), and a user interface along with post-analysis functions such as summarize, print, and plot.  These will be bundled into the `changepoint` `R` package with new documentation and testing that can be pushed in the next update to CRAN.

If time allows, adding similar style confidence sets to the Binary Segmentation algorithm would be neat.

## Expected impact

This package will fill a gap in the current provision for these popular changepoint approaches.  We see it being a valuable contribution to the community.

## Mentors

Contributors, please contact mentors below after completing at least one
of the tests below.

- EVALUATING MENTOR: Owen Li <owen.li@newcastle.ac.uk> is the
  author of several GitHub packages, and a previous GSOC mentor.
- Rebecca Killick <r.killick@lancs.ac.uk> is the author of 11 packages on CRAN, including `changepoint`,
 and a long-term GSOC mentor.


## Tests

Contributors, please do one or more of the following tests before contacting the mentors above.

Easy: Load the `changepoint` and `EnvCpt` packages, create a time series with changing AR structure, run only the change in AR1 and AR2 algorithms from `EnvCpt` NOT using the `envcpt` function (i.e. using the non-exported functions in the package) and plot the results.

Medium: Fork the [`changepoint`](https://github.com/rkillick/changepoint) or [`EnvCpt`](https://github.com/rkillick/EnvCpt) package on GitHub and write some new tests to increase the code coverage. Commit these back to the main repository.

Hard: Wrap your easy task into an `R` function that takes arguments to fit a change in AR1/AR2 with or without a trend, remembering to include checks on your code. Write a package which includes tests for your functions. Upload to GitHub and link in GitHub Actions testing and code coverage via `covr`.

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.

| **Contributor Name** | **GitHub Profile** | **Test Solution** |
| :---: | :---: | :---: |
| *Vipul Kumar* | [Link](https://github.com/damnSuryansh) | [Link](https://github.com/damnSuryansh/gsoc-changepoint-detection) |
- **Kai Zhang** || [GitHub Profile](https://github.com/KaiKz) || [Test Results (Easy, Medium, Hard)](https://github.com/KaiKz/changepoint/blob/gsoc-tests-deliverables/inst/gsoc/SUBMISSION_RESULTS.md) || [Medium PR](https://github.com/rkillick/changepoint/pull/87) || [Hard Test Package codebase](https://github.com/KaiKz/gsoc-envcpt-ar-wrapper)

- **Pratik Bangerwa** | [GitHub Profile](https://github.com/Delta17920) | [Test Solutions](https://github.com/Delta17920/chngpoint)
- **Arslan Batyrov** || [Profile](https://github.com/ArslanBatyrov) || [Test Results (Easy, Medium, Hard)](https://github.com/ArslanBatyrov/easy_test_changepoint) || [Hard Test Package codebase](https://github.com/ArslanBatyrov/hardTaskChangepoint)