## Background

R users and developers commonly use LLMs for coding, as LLMs are proficient in generating R code and answering general questions about R. However, general foundational LLMs are less accurate when it comes to specifics, such as the precise API of a third party package or best practices for contributing to R itself.  As agentic IDEs have gained popularity, agent _skills_ have emerged as a way to specialize agents to particular tasks and could be a straightforward, modular way to enable LLMs to be more effective at R programming.

## Related work

The integration of R and LLMs is a rapidly evolving field. Posit has added AI features to its commercial IDEs, RStudio and Positron. They have also released some opinionated, Posit/tidyverse-centric [skills](https://github.com/posit-dev/skills). Other related work includes the [DARE system](https://arxiv.org/abs/2603.04743v1), which aims to map between data (distribution) and R functions, and some of the presentations in the [R+AI conference (2025)](https://rconsortium.github.io/RplusAI_website/).

For GSoC 2025, we implemented the ChatR system. It was quite successful, culminating in the student giving a contributed talk at the useR! 2025 conference at Duke University. For 2026, we want to distill ChatR into a more modular and reusable set of _skills_.

## Details of your coding project

The goal of the project is to progressively and iteratively develop a collection of general R _skills_ using the `SKILL.md` format that can be used across IDEs like Claude Code, Cursor, Windsurf, Codex, etc. Examples of skills would include:
 * Expert end-to-end data analyst
 * R package developer
 * R core contributor

Some features of the skills would include:
 * Introspecting the R session and its objects to understand the data and the current state of the analysis
 * Introspecting the local R package library, including code and documentation, to understand the exact capabilities of the user's installation
 * Querying an index of available CRAN packages to find new packages to help with the current task

A number of simple, MCP-wrapped tools will be developed to enable those features.

The contributor will be able to implement each skill and tool as an independent unit of work that will be easy for the mentors to test and review. As skills mature, new ones will be added to the pipeline. 

## Expected impact

We anticipate that these skills will help developers across IDEs to implement complex packages and integrative workflows involving dependencies that are highly specific to a particular domain of data or analysis and thus relatively unknown to an LLM relying solely on its weights. 

## Mentors

* Michael Lawrence: Expert R programmer, member of R core, long history of package contribution, 2025 GSoC mentor
  * **EVALUATING**
* Francisco Andrade <francisco.l.andrade@proton.me>:  R programmer, applied mathematician with experience in optimization and an interest in machine learning and LLM.

MENTORS: fill in this part. each project needs 2 mentors. One should
be an expert R programmer with previous package development
experience, and the other can be a domain expert in some other field
or application area (optimization, bioinformatics, machine learning,
data viz, etc). Ideally one of the two mentors should have previous
experience with GSOC (either as a contributor or mentor). Please provide
contact info for each mentor, along with qualifications.

## Testing

We will work with the same successful student from last year's ChatR project.

