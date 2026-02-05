## Background

Hugging face hub has a lot of data sets.

mlr3 is a machine learning framework in R in which a data set is represented by a Task, including meta-data about column roles (feature, target, group, …).

It would be nice to be able to download data from Hugging face and get a Task.

## Related work /impact

- [hfhub](https://github.com/mlverse/hfhub) is a port of the huggingface_hub python library, for downloading data sets from https://huggingface.co/datasets
- These are similar to `mlr3oml::otsk()` which also downloads meta-data on columns to use for inputs, outputs, etc. (from OpenML not Hugging Face)

## Details of your coding project

- new package `mlr3hf`
- function `htsk()` like `otsk()`
- support for classification and regression
- docs in Rd + vignettes
- tests

## Mentors/tests

Test 
- easy: demonstrate how to use otsk() for two classification data sets.
- hard: download a HF data set and convert it to a Task.

When you have finished at least one test, please add a link to it on
this page, then contact the following mentors:

- [Toby Dylan Hocking](https://github.com/tdhock) toby.hocking@r-project.org
- [Sebastian Fischer](https://github.com/sebffischer) sebastian.fischer@stat.uni-muenchen.de 

Potential contributor test results (to edit)
- Contributor Name, link to issue, link to PR

*  ### Kushal Chhajed - mlr3 + Hugging Face GSoC 2026 Tasks

* **Easy Task:** [Live Report](https://kushjchhajed15-creator.github.io/mlr3-easy-task/) | [GitHub Repository](https://github.com/kushjchhajed15-creator/mlr3-easy-task)
* **Hard Task:** [Live Report](https://kushjchhajed15-creator.github.io/mlr3-huggingface--task/gsoc_hard_task_final.html) | [GitHub Repository](https://github.com/kushjchhajed15-creator/mlr3-huggingface--task)
- **Aksh Kaushik** — mlr3 + Hugging Face GSoC 2026
  - ✅ Easy Task: [Live Report](https://aksh08022006.github.io/mlr3hf_submission_template/) | [GitHub](https://github.com/aksh08022006/mlr3hf_submission_template)
  - ✅ Hard Task: [Live Report](https://aksh08022006.github.io/mlr3hf_submission_template/hard.html) | [GitHub](https://github.com/aksh08022006/mlr3hf_submission_template)

