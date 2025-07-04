This Wiki is a straightforward way to modify most contents of our [guidelines homepage](https://musicalform.github.io/guidelines/).
However, the preferred way to edit the guidelines is to clone the [guidelines repository](https://github.com/MusicalForm/guidelines)
with `--recursive` option and edit, preview, render and upload the website using [Quarto](https://quarto.org/) (see below).

> [!WARNING]
> Please be careful editing syntactic elements which may be important for rendering the website.
> In particular, do not modify labels such as `{#sec-tilia_layout}`. The way how the pages are rendered in this 
> wiki is completely irrelevant, as long as everything is showing correctly on the website.

Pages that **can** be edited here in the wiki are:

* [Intro](Intro.md): What is form? A working definition
* [Workflow](Workflow.md): Learn about the annotation tool
* [Principles](Principles.md): Basic rules that should always hold
* [Syntax](Syntax.md): Syntactic rules of how labels can be combined, enhanced, and specified
* [Examples](Examples.md): Example analysis and discussions thereof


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


