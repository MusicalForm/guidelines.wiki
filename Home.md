This Wiki is a straightforward way to modify most contents of our [guidelines homepage](https://musicalform.github.io/guidelines/).
However, the preferred way to edit the guidelines is to clone the [guidelines repository](https://github.com/MusicalForm/guidelines)
with `--recursive` option and edit, preview, render and upload the website using [Quarto](https://quarto.org/) (see below).

> [!WARNING]
> Please be careful editing syntactic elements which may be important for rendering the website.
> In particular, do not modify labels such as `{#sec-tilia_layout}`. The way how the pages are rendered in this 
> wiki is completely irrelevant, as long as everything is showing correctly on the website.

This documentation applies the [Diátaxis](https://diataxis.fr/) approach to documentation.

[![This documentation applies the [Diátaxis](https://diataxis.fr/) approach to documentation.](figs/diataxis.webp "Diátaxis schema")](figs/diataxis.webp){#fig-diataxis}

Pages that **can** be edited here in the wiki are:

* Tutorial (ToDo)
  * [Intro](Intro.md): What is form? A working definition
  * [Principles](Principles.md): Basic rules that should always hold
* How-To (ToDo): Instructions for analysing individual styles and particular tasks
  * [Workflow](Workflow.md): Learn about the annotation tool
* Reference:
  * [Syntax](Syntax.md): Syntactic rules of how labels can be combined, enhanced, and specified (glossary with short 
    definitions)
  * Vocabulary (not editable in the wiki)
  * Vignettes (ToDo): One sub-page per thing, e.g. one for the sentence, one for binary forms, one for syntax, etc.
* Explanations (ToDo): Our rationales for modelling things a certain way; sub-pages should correspond to vignette pages
  * [Examples](Examples.md): Example analyses and discussions thereof


Pages that **cannot** be edited here (only in the [guidelines repo](https://github.com/MusicalForm/guidelines)) are:

* **index.qmd**: Start page called "Home" on the website.
* **Vocabulary.ipynb**: Collection and explanation of possible form annotation labels (the notebook renders a CSV export of [this spreadsheet](https://cloud.bruckneruni.at/index.php/s/awFF9yZE3reSxoG))
* **about.qmd**: About the form project

# Markdown syntax

The website is rendered using [Quarto](https://quarto.org/). 
Please refer to its [Markdown documentation](https://quarto.org/docs/authoring/markdown-basics.html) to learn about 
its extended Markdown syntax.
Github uses its own Markdown flavour and will not correctly render some of the Quarto syntax.
This does not matter: What matters is that things are correctly rendered on the website.


