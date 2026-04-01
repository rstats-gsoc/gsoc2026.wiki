## Background

Simulating non-linear stochastic processes is a notoriously challenging task. The most classical example, known as the stochastic simulation algorithm, scales very poorly with the number of events. Comparatively, more complex algorithms such as tau-leaping are (by definition) approximations of the exact system.

This issue is particularly difficult in infectious diseases modelling, where the non-linear systems often involve hundreds of thousands, or millions of individuals, each with a number of transitions associated with them.

It is well-known that when the number of individuals in a given state are well above 0, then the stochastic system behaves (in expectation) identically to the mean-field equations. These mean-field equations are orders of magnitude faster to solve numerically. However, for research questions where the number of individuals is sometimes close to 0, the mean-field cannot be solely relied upon.

## Related work

The [jsf package](https://dgermano8.github.io/JSF/) was developed to link together stochastic simulation with mean-field equations, including intelligent, state-dependent switching in each state. This gives the potential for the computational speedup of mean-field systems, with the accuracy of stochastic simulations at low quantities.

There is, however, no current R implementation of this algorithm. The closest package is the SSA package, which includes only the traditional simulation algorithms.

## Details of your coding project

The jsf package in python is already well-developed. The documentation is available online [here](https://dgermano8.github.io/JSF/). It is python exclusive, and this project aims to create an R wrapper package relying on `reticulate`, with potentially R-specific functionality such as plots and diagnostics.

This will involve:

* Creation of a new R package
* Wrapping of the current python implementation using `reticulate`
* Creating R-specific unit tests to ensure data is passed successfully to and from python
* Providing examples of usage of this functionality
* Preparing the package for CRAN
* Writing a vignette providing guidance on how to use the new package
* Implementing inbuilt diagnostic and visualising functions using the S7 object system

## Expected impact

A functional jump-switch-flow package for use in simulating non-linear dynamical systems. These are ubiquitous in disease modelling, where these computational demands are frequent, and limit potential hypothesis exploration.

## Mentors

* EVALUATING MENTOR: Dr Michael Lydeamore < michael.lydeamore@monash.edu >  is the author of numerous R packages, including HospitalNetwork, blockstrap, condensor and quollr.
* Co-mentor: Dr Domenic Germano < domenic@unimelb.edu.au > is a research fellow at the University of Melbourne. He is an expert in python programming, and the creator of the jsf package for python.


## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

* Easy: Fork the [`jsf` repo](https://github.com/DGermano8/jsf) and create a Quarto file `example.qmd` in the package root which shows the usage of the package, such as that is demonstrated in the package documentation.
* Medium: Create a basic package which uses some python code using the `reticulate` package.
* Hard: In the basic package from the medium step, create a function which performs a stochastic simulation of a birth and death process, and compare this to the ` output from python. Note for this test that the jsf output does not need to come through reticulate - it can be pre-computed and loaded in as an R object. Create a plot that shows the difference in the birth and death processes as a function of the growth and death rates.

## Solutions of tests

Contributors, please post a link to your test results here.
- Nicole_love_cat | [GitHub](https://github.com/Nicole2879662076) | [Test Solutions](https://github.com/Nicole2879662076/jsf_tests)
- Devwill2 [Github](https://github.com/Devwill2) ,[live site hosted on Shiny](https://vibdev.shinyapps.io/rjsf-birth-death) 
- Oliver Vu | [Github](https://github.com/olivervu25) | [Test Solutions](https://github.com/olivervu25/jsf) 
- Vaibhav Manihar, [Github](https://github.com/vai-man), [Test Results](https://github.com/Vai-Man/jsf-tests)
- **Pratik Bangerwa** | [GitHub Profile](https://github.com/Delta17920) | [Test Solutions](https://github.com/Delta17920/jsf_py) | [Live Demo](https://delta17920.github.io/jsf_py/easy/example.html)
- shayna khan,[Github]https://github.com/shaynakhan019-sudo/jsf, [test solutions] https://github.com/shaynakhan019-sudo/jsf
- Jagna Wnuk,[Test Solution Easy](https://github.com/foggy-froggie/jsf), [Test Solution Medium, Hard](https://github.com/foggy-froggie/BnDSimulation) 
<img width="640" height="480" alt="birth_death_plot" src="https://github.com/user-attachments/assets/36de4b90-0c60-46e5-ab30-cc211a81bce9" />


 