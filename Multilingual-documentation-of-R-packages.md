## Background

English is the de-facto international language and this is reflected in R by the use of English for function and argument names (e.g. `mean()` instead of `promedio()` or `Mittelwert()`) and documentation language. And while contributed packages can be documented in other languages, the vast majority are documented in English.

There is [a small number of packages documented in other languages](https://cderv.rbind.io/2018/03/11/non-english-pkg-in-cran/), seemingly tailored to their target audience.
For example, the [labstatR](https://cran.r-project.org/web/packages/labstatR/index.html) package serves as a companion to the Italian book "Laboratorio Di Statistica Con R" and is documented in Italian.
Similarly, the [chilemapas](https://cran.r-project.org/web/packages/chilemapas/chilemapas.pdf) package provides simplified maps for Chile, with documentation and function names in Spanish.

Although these packages are more accessible for their intended users, they are much less accessible to the wider community.
Users who do not speak the language may find it difficult to discover and use the functions that these packages provide.
Package authors face the dilemma of either making their package inaccessible to their target demographic or isolating it from the wider R ecosystem.

## Related work

The [rhelpi18n](https://github.com/eliocamp/rhelpi18n) package is an attempt to solve this problem by allowing installation of "translation modules" and displaying help pages in the user's language if an appropriate module is installed. 
Translation modules take advantage of the structured nature of R documentation by storing translations of each section of each help page. This is done to support partial translations and partially-outdated help page. 

However, the approach has run into the issue of dynamically-generated content and macros. The Rd format allows packages to define macros that can modify documentation at build time, install time or run time, and these are impossible to capture in the current implementation. 

## Details of your coding project

This project aims to implement an alternative implementation that supports dynamic documentation. This will involve: 

1. Modifying the `help()` function to find the correct documentation.
2. Implementing section-level translation.  
2. Modifying the rendered documentation to include a notice that the documentation has been translated and UI elements to switch sections between the translated and original documentation. 
4. Testing the outcome with a dummy package using macros. 


## Expected impact

After the end of this project there will be a working implementation of multilingual documentation that we can use to start testing by translating popular packages. 

## Mentors

Contributors, please contact mentors below after completing at least one of the tests below.

- EVALUATING MENTOR: Heather Turner <ht@heatherturner.net> 
- Elio Campitelli <eliocampitelli@gmail.com> 


## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

**Easy**

1. Create a package that ostensibly submits proposals to GSOC with a mock function `submit_proposal()`. The function should take no argument and return `TRUE` if it's run before the deadline (31st of March) and `FALSE` if it's run after.

**Medium**

1. Document the function using roxygen2. Add title, description, return object and an example. 
Ensure that the deadline for submissions in the documentation. 

2. Now we want the package to be easily updated, so instead of hard-coding the deadline everywhere, we want to store the submission deadline in a global variable in the package environment and use it within `submit_proposal()`. 

**Hard**

1. Change the documentation so that the deadline is fetched from the global variable in the package. 
It should not be hardocded in the Rd files, but instead the documentation should be updated to include the correct date when they install the package. 
This is because we don't want to have to re-document with roxygen2 every time. 

2. Change the documentation to include a string to tell the user how much time the user has to submit when they check the documentation, (e.g. "The deadline is in 2 days." or "The deadline has passed, try next year!".). This means that the computation needs to be performed when the user searches the documentation.


## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST RESULTS.
* Aditya Karki, https://github.com/Aditya-karki1, https://github.com/Aditya-karki1/gsocprop
* Pratish, https://github.com/pratishrai, https://github.com/pratishrai/prop
* Mahjabin Siddika Oyshi,https://github.com/mahjabinoyshi , https://github.com/mahjabinoyshi/gsocprop
* Abhishek Kumar, https://github.com/abh236, https://github.com/abh236/gsocProp-R-
* Aditya Bansal, [github profile](https://github.com/adit-0132), [Test results repo](https://github.com/adit-0132/multilingual-docs), [Write up](https://adit-0132.github.io/multilingual-docs/gsocproposal-process.html)
* Raina Ajit John, https://github.com/rainaajitjohn1-del, https://github.com/rainaajitjohn1-del/gsocprop
* Sai Parate, https://github.com/paratesai316/ , https://github.com/paratesai316/gsocprop-R