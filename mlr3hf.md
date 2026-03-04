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

## Tests

- easy: demonstrate how to use otsk() for two classification data sets.
- hard: download a HF data set and convert it to a Task. (using only R code, not python nor reticulate)

## Mentors

When you have finished at least one test, please add a link to it on
this page, then contact the following mentors:

- [Toby Dylan Hocking](https://github.com/tdhock) toby.hocking@r-project.org
- [Sebastian Fischer](https://github.com/sebffischer) sebastian.fischer@stat.uni-muenchen.de 

## Potential contributor test results (to edit)

IMPORTANT: please avoid using AI code generation tools (Copilot, ChatGPT, etc) for this project.
If your test results seem to be AI-generated, then you will probably not be selected as a contributor for this project.

- Contributor Name, links
- Kushal Chhajed - mlr3 Test Result , [Live Report](https://kushjchhajed15-creator.github.io/mlr3-easy-task/) | [GitHub Repository](https://github.com/kushjchhajed15-creator/mlr3-easy-task) Hard Task:[Live Report](https://kushjchhajed15-creator.github.io/MLR3_UPDATED_ht/HF_HardT.html ) | [GitHub Repository](https://github.com/kushjchhajed15-creator/MLR3_UPDATED_ht)
- Aksh Kaushik — mlr3 + Hugging Face GSoC 2026, Easy Task: [Live Report](https://aksh08022006.github.io/mlr3hf_submission_template/) | [GitHub](https://github.com/aksh08022006/mlr3hf_submission_template) ✅ Hard Task: [Live Report](https://aksh08022006.github.io/mlr3hf_submission_template/hard.html) | [GitHub](https://github.com/aksh08022006/mlr3hf_submission_template)
- Sachin Kumar - mlr3 Test Result , Easy Task [Live Report](https://sachin9058.github.io/easy_task/) | [GitHub Repository](https://github.com/sachin9058/easy_task) Hard Task:[Live Report](https://sachin9058.github.io/easy_task/hard.html ) | [GitHub Repository](https://github.com/sachin9058/easy_task)
- Anjani Nandan - mlr3 + Hugging Face GSoC 2026, Easy Task:[Live Report](https://github.com/anjaninandan001/mlr3hf/blob/main/TEST1.md) |Hard Task:[Live Report](https://github.com/anjaninandan001/mlr3hf/blob/main/TEST2.md)| [GitHub Repository](https://github.com/anjaninandan001/mlr3hf)
- Tripti - Easy Task: [My Journey for easy task](https://tripti-44.github.io/mlr3-easy-task/) |  [GitHub Repository with final clean r code](https://github.com/Tripti-44/mlr3-easy-task)  Hard Task: [My Journey for hard task](https://tripti-44.github.io/mlr3-hard-task/) | [GitHub Repository with final clean r code](https://github.com/Tripti-44/mlr3-hard-task)
- Wei Cao - Easy: [Live Report](https://weicaocw.github.io/mlr3hf/entry_tasks/easy/live_report/easy_task_live_report.html), [repo](https://github.com/weicaocw/mlr3hf/tree/main/entry_tasks/easy) | Hard WIP [Live Report](https://weicaocw.github.io/mlr3hf/entry_tasks/hard/live_report/hard_live_report.html), [repo](https://github.com/weicaocw/mlr3hf/tree/hard/entry_tasks/hard)
