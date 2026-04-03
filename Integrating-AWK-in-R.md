## Background

Most file reading programs in R read one file at a time with limited capabilities for variable selection and filtering.  Command line tools like AWK facilitate aggregations of multiple files, variable selections, and pre-filtering of the data.  The goal of this project is to create R functions with a simple syntax that integrate AWK commands into file reading.

## Related work

Many file reading programs (read.csv, read_csv, fread) can read delimited files.  Some of these (e.g. fread) allow for variable selections.  But none of them natively allow for pre-filtering or aggregations of multiple files.  In previous work, we developed the grepreaper package.  This offers pre-filtering based on pattern matching.  AWK offers a wider range of capabilities, so developing a package based on its syntax would expand the capabilities for file reading in R.

## Details of your coding project

The goal of this project is to develop an R package that allows for file reading and record counting.  The publicly facing functions will include:
1. A file reading function:
2. A record counting function

Under the hood, several functions will help to facilitate this work:

1. Translations of filtering logic from R syntax to awk
2. Functions to detect the user's operating system, version of AWK or gAWK, and to modify the syntax accordingly.

## Expected impact

Some data sets are distributed across many files, such as pricing data by stock or transaction records by customer.  Reading and aggregating a large number of files with a simple command is beneficial.  Pre-filtering logic can help to extra specific records in the reading process without having to read and store a large volume of unnecessary information.  While AWK can be run directly from existing tools (such as data.table's fread function), its syntax can be unfamiliar to many users of R.  Allowing users to specify filtering logic in R's syntax can facilitate greater use of these tools.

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

- EVALUATING MENTOR: David Shilane <david.shilane@columbia.edu> is the
  author of a range of R packages, including grepreaper.
- Toby Hocking <toby.hocking@r-project.org> is a prominent researcher in statistical computing and longtime GSOC mentor.


## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

- Easy: Run the following R code:

library(data.table)
library(ggplot2)
setwd("~/Downloads/")

fwrite(x = diamonds[1:5,], file = "diamonds.csv")


# Command 1
fread(cmd = "awk -F ',' '{print}' 'diamonds.csv'")

# Command 2
fread(cmd = "awk -F ',' '{if(NR > 1) print $1, $2, $7/$1}' 'diamonds.csv'", fill = T)

Note:  If using a PC, you will have to make sure that a version of AWK is installed.

Describe the functionality of the two AWK commands.  State in detail what each part of the command is doing and how it leads to the output that is produced.

- Medium: something a bit more complicated. You can encourage contributors
  to write a script or some functions that show their R coding
  abilities.

Write calls to fread() that utilize an AWK command to solve the following challenges:

1.  Read in all of the rows of data that have a color of 'E' and a price greater than 1500.  Show the output and then count the rows.

2.  Provide a modified AWK command that can count the rows for the previous command without first reading the data.

3.  Read in the diamonds data 3 times in a single AWK command.  Include only the rows with all of the following characteristics: b) carat
at least 1, b) a cut of Ideal or Premium, c) color ‘E’ or ‘F’, and d) price at least 1000.  Show the data and then count the rows.

- Hard: Write a function that translates R code to an AWK statement.  Make sure that it works properly on the diamonds data for the following test cases:

1. "price >= 1000"

2. "carat <= 1 and color == 'E'"

3. "cut %in% c('Premium', 'Ideal')"

Show the output of your translation function.  Then run fread() while feeding in the translated AWK command.  Show the resulting data.

## Solutions of tests

Contributors, please post a link to your test results here.

* Paresh Madav | [Github](https://github.com/paresh0805) | [Test Solutions](https://github.com/paresh0805/awk-r-integration-gsoc)
* Vaibhav Manihar, [Profile](https://github.com/vai-man), [Test Solutions](https://github.com/Vai-Man/awk-tests)
* Akshat Maurya | [**Github**](https://github.com/akshat09867) | [**test-results**](https://github.com/akshat09867/awkreader-tests)
* Kushal Chhajed | easy Task [Rendered Live Report](https://kushjchhajed15-creator.github.io/awk_Gsoc26/AWK_easy.html) | [GitHub Repository](https://github.com/kushjchhajed15-creator/awk_Gsoc26), Medium Task  [Rendered Live Report]( https://kushjchhajed15-creator.github.io/AWK_Gsoc_med/AWK_medium) | [GitHub Repository](https://github.com/kushjchhajed15-creator/AWK_Gsoc_med), Hard Task [Live Report](  https://kushjchhajed15-creator.github.io/AWK_Gsoc_hard/AWK_hard.html) | [GitHub Repository](https://github.com/kushjchhajed15-creator/AWK_Gsoc_hard)
* Ignacio Garbayo | [Github](https://github.com/igarbayo) | [Test Solutions](https://github.com/igarbayo/awkr-tests)


