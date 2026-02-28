## Background

This project will enhance the [tourr](https://github.com/ggobi/tourr) package to equip it with new methods for projection pursuit (PP) indexes based on scagnostics functions.

## Related work

The [spinebil](https://github.com/uschiLaa/spinebil) package provides functionality to diagnose potential projection pursuit indexes. The package [ferrn](https://github.com/huizezhang-sherry/ferrn/) provides diagnostics for the projection pursuit guided tour, which is available in the [tourr](https://github.com/ggobi/tourr) package. The tourr package has some existing PP indexes, and the new functionality should follow this form. The [cassowaryr](https://numbats.github.io/cassowaryr/) package contains an implementation of scagnostics that is accessible and debuggable, and suitable for developing into PP indexes.

## Details of your coding project

The project involves

* adding functions that build on cassowaryr functionality to produce new PP indexes for the guided tour.
* document code, and possibly add a new data set
* provide examples of usage of the new functionality
* develop tests for the new functions
* prepare the package with the changes for CRAN
* write a vignette providing guidance on using the new functions
* compare results from these PP guided tours with results obtained by non-linear dimension reduction methods like tSNE and UMAP

## Expected impact

The availability of this package will provide new projection pursuit guided tours. Projection pursuit is widely used to reduce the dimension of high-dimensional data sets, to capture structure and associations that cannot be seen from principal component analysis. It is a linear dimension reduction method, so it doesn't suffer from hallucinations occurring from non-linear dimension reduction methods like t-SNE and UMAP.

## Mentors

* EVALUATING MENTOR: Di Cook [dicook@monash.edu](mailto:dicook@monash.edu) is the author of numerous R packages including tourr, nullabor, GGally, and has had extensive GSOC experience since 2012.
* Co-mentor: Jess Leung [jessica.leung@monash.edu](mailto:jessica.leung@monash.edu) is an expert in optimisation.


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
