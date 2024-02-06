# Structuring projects
This page provides information on how we have been structuring research projects at the Research and Learning team.
There are resources to help implement the recommendations made [at the bottom of the page](#resources).

## One project = one repository
Each project should be self-contained within one repository and include all information needed to reproduce results.
Where that is not possible (e.g. because the data is confidential), describe in as much detail as possible how people can get access to the missing files.

### Portability
This is part of a bigger onus for portability, i.e. the ability to copy the repo to a new machine and have it work.
Some steps towards that (from easiest to hardest):
1. Use relative paths instead of absolute paths. In `R` this is easiest done through R Projects and the `here` package (see [Resources](#resources)).
2. Document and (ideally) share the computational environment. The recommended way of doing this in the `R` ecosystem is with the `renv` package (see [Resources](#resources)).
3. Automate the workflow. You can do this entirely within the R ecosystem with the `targets` package (see [Resources](#resources)).

## Raw data should be read-only
Making raw data read-only is imperative for ensuring that no errors are introduced to the data in the analysis process and for reproducibility (see [Resources](#resources)).
It is especially important for primary data, as any errors introduced to the original copy could be impossible to resolve.

This principle is derived from the principle of *research compendia* according to which data, methods, and outputs should be stored separately.
As elaborated in the Turing Way, you can think of this as:
- data is not edited by anyone
- methods are created and edited by humans
- outputs are created and edited by a script during the project.

Research compendia are, arguably, the golden standard for reproducible projects and it would be great if we could incorporate as many of their principles as possible in our work (see [Resources](#resources)).

### Separation of scripts
Most of the team members tend to separate scripts based on the research cycle with separate scripts for cleaning the data and analysing the data.

## Resources
- [Project-oriented workflow by Jennie Bryan](https://www.tidyverse.org/blog/2017/12/workflow-vs-script/)
- [Introduction to `renv`](https://rstudio.github.io/renv/articles/renv.html)
- [Introduction to `targets` from the Carpentries Incubator](https://carpentries-incubator.github.io/targets-workshop/aio.html)
- [How to make a document read-only](https://support.microsoft.com/en-us/office/make-a-document-read-only-5c25909c-46d9-4eb0-9d1f-d072a560e340)
- [Research compendia on The Turing Way](https://the-turing-way.netlify.app/reproducible-research/compendia.html)