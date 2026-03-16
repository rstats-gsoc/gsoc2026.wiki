## **Background**

The RobStatTM R package, available at [https://CRAN.R-project.org/package=RobStatTM](http://Robust%20Statistic%20via%20Python%20GSOC%202026.docx), contains a wide variety of modern robust estimation methods including those for regression, covariance matrices, principal components, and time series among others. The package provides support for computing the robust estimators discussed in the 2019 2’nd edition of the book *Robust Statistics: Theory and Methods (with R)*[^1].

While RobStatTM serves the needs of a wide range of R users, it has not been used very much by those in the Data Science and Machine Learning communities whose primary programming language is Python. Successful completion of this project has the potential to considerably increase the use of modern statistical methods in those communities. Modern Data Science teams at many firms are comfortable using both R and Python, and can make use of tools which provide functionality in both languages.

## **Main Project Goal**

The main goal is to create a library of Python functions for leading robust regression, covariance matrix, and principal components estimator methods, among others, that currently exist in RobStatTM. This will be accomplished by the contributor writing Python code RPy2 wrappers of existing RobStatTM functions that compute such estimators, along with associated Python NumPy style documentation of the R “man page” documentation. This will leverage current RobStatTM core robust estimator computation capabilities, and associated documentation, which have been developed over a period of eight years since 2018 (the first release of RobStatTM on CRAN was in 2019). 

The library of Python functions should include the following current RobStatTM robust estimator functions, among others:

* lmrobdetMM

* lmrobdet.control

* lmrobdetMM.RFPE

* step.lmrobdetMM

* covRobMM

* covRobRocke

* pcaRobS

* prcompRob

Proposed development may include use of modern AI LLM coding assistance, but such use and how you intend to use and test AI should be clearly disclosed in your application. Wrapper functions should support input in at least pandas and polars, and should handle conversion to and from appropriate R types for the robStatTM functions.  The developed python package should also contain test coverage using Pytest that includes at least all of the examples from the robStatTM functions and tests from the robStatTM package in R, where available. Output of the tests should be the same from R or Python.

## **Contributor Qualifications**

The contributor should have the following qualifications:

* Strong in both R and Python coding  
* Statistics theory sufficient to understand estimators in RobStatTM  
* Experience with GitHub  
* Excellent communication skills.

## **Mentors**

Students, if interested in this Project, please contact mentor Doug Martin below, and include the results of completing at least one of the tests below.

Doug Martin: [martinrd3d@gmail.com](mailto:martinrd3d@gmail.com)  
Matias Salibian-Barrera:  [matias@stat.ubc.ca](http://Robust%20Statistic%20via%20Python%20GSOC%202026.docx)  
Brian Peterson: [brian@braverock.com](mailto:brian@braverock.com)

## **Tests**

Please do the following tests before contacting the mentors:

1. Develop and document the Python version of the RobStatTM package locScaleM.R. Confirm that the Python version produces the same results as the R version.

2. Repeat 1 above for the RobStatTM package function scaleM.R. Explain how the output of this function relates to the output of the locScaleM.R function.

## **Note on Proposals**

Students should propose a realistic project plan. Quality is more important than quantity.

[^1]:  Maronna, R., Martin, R. D., Yohai, V. J., and Salibian-Barrera, M. (2019)  *Robust Statistics: Theory and Methods (with R)*, 2nd Edition  J. Wiley.