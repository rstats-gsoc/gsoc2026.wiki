## Background

In real-world classification problems, there is often class imbalance

* 3% autism diagnoses, 97% not, in National Survey of Children’s Health data.
* small minority of pixels with object to detect, large majority of background, in image segmentation.
* small minority of rare words, large majority of frequent words, in large language models.


## Related work

torch in R has weighted loss functions which can be useful when the test set and train set have different levels of class imbalance.
ROC curves are often used for evaluation of imbalanced binary classification.
A ROC curve can be optimized in gradient descent using [AUM loss](https://jmlr.org/papers/v24/21-0751.html),
which is included in torch since 2025, `torch::nn_aum_loss()`.

## Details of your coding project

[mlr3torchAUM](https://github.com/tdhock/mlr3torchAUM) is an R package on GitHub, with the AUM loss and some custom samplers for gradient descent in imbalanced data.
Goal is to add new functions, and submit to CRAN.

Implement several standard (and state-of-the-art) baselines for imbalanced classification, in the mlr3torch framework, so we can easily compare different learning algorithms on different data sets.

- all pairs losses like https://arxiv.org/abs/2302.11062 and https://libauc.org/
- over- and under- sampling including SMOTE
- re-weighting logistic loss

Tests and documentation, vignettes, CRAN submission.

## Expected impact


## Mentors

MENTORS: fill in this part. each project needs 2 mentors. One should
be an expert R programmer with previous package development
experience, and the other can be a domain expert in some other field
or application area (optimization, bioinformatics, machine learning,
data viz, etc). Ideally one of the two mentors should have previous
experience with GSOC (either as a contributor or mentor). Please provide
contact info for each mentor, along with qualifications.

IMPORTANT: you MUST write "EVALUATING" for one mentor, who will be
required to do the three evaluations of the contributor during the
summer. In previous years we have had issues with mentors who do not
fill in evaluations, and when this happens R project is penalized
(money is taken away), although contributors are not penalized (contributors
are passed by default if no mentor eval is submitted). Therefore one
mentor must take responsibility for doing the evaluations, and you
must indicate that here, and your contributor must indicate that as well
in the application. If it is not clear which mentor will be the
EVALUATING mentor then your project will not be accepted. Example:

Contributors, please contact mentors below after completing at least one
of the tests below.

- EVALUATING MENTOR: Toby Hocking <toby.hocking@r-project.org> is the
  author of R packages X and Y.
- Other Dev <other.dev@gmail.com> is an expert in machine learning,
  and has previous GSOC experience with
  NAME_OF_OPEN_SOURCE_ORGANIZATION in 2015-2016.


## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

MENTORS: write several tests that potential contributors can do to
demonstrate their capabilities for this particular project.  Ask some
hard questions that will give you insight about how the contributors write
code to solve problems. You'll see that the harder the questions that
you ask, the easier it will be for you to choose between the contributors
that apply for your project!  Please modify the suggestions below to
make them specific for your project.

- Easy: something that any useR should be able to do, e.g. download
  some existing package listed in the Related Work, and run it on some
  example data.
- Medium: something a bit more complicated. You can encourage contributors
  to write a script or some functions that show their R coding
  abilities.
- Hard: Can the contributor write a package with Rd files, tests, and
  vignettes? If your package interfaces with non-R code, can the
  contributor write in that other language?

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.
