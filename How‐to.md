## GitHub

Welcome to the Expanding Collections Collaborative Session (FLIP_MILL) Wiki!

This page explains how GitHub Wikis work, so you can easily contribute to our shared documentation.

### What is GitHub?

GitHub is an online platform used by developers, researchers, and creators to collaborate on projects.

Each project (called a repository) can have a Wiki, which works like a collaborative website where participants can edit pages.

You don’t need to be a programmer to use it — basic Markdown (simple text formatting) is enough.


### What is a Wiki Page?

A Wiki page is like a document that anyone with access can read or edit.
Here we will use Wiki pages to:

* Share the event schedule & logistics

* Introduce participants (bios, links, photos)

* Collect useful datasets & resources

* Document group projects and outputs

* Reflect on what we learned


### How to contribute to a page

To edit a Wikipage in this repository, contact one of the organisers to be added as a collaborator. You will need a GitHub credential. 

Once registered on github and added as a collaborator, follow these steps:

> Navigate to the page you want to edit.

> Click the “Edit” (pencil icon) button at the top right.

> Make your changes using Markdown formatting (see cheatsheet below).

> Add a short note in the “Edit message” box to explain your change.

> Click Save Page.


### Markdown Basics

For a detailed guide: [GitHub markdown syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)


### How to Engage

Be respectful: This is a collaborative and interdisciplinary space.

Keep edits clear and concise — no long essays on a single page.

Always credit datasets, tools, or collaborators you use.


Unsure about editing? → Add a note in the Discussion or share with the organisers.



For a more detailed guide: [GitHub Docs – Working with Wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)

## Jupiter notebook

(the following content was collected from [original source](https://docs.jupyter.org/en/latest/) and adapted when necessary for this ocassion)

Jupyter is a large umbrella project that covers many different software offerings and tools, including the popular [Jupyter Notebook](https://jupyter-notebook.readthedocs.io/en/latest/) and [JupyterLab](https://jupyterlab.readthedocs.io/en/latest/) web-based notebook authoring and editing applications. The Jupyter project and its subprojects all center around providing tools (and [standards](https://docs.jupyter.org/en/latest/#sub-project-documentation)) for interactive computing with [computational notebooks](https://docs.jupyter.org/en/latest/#what-is-a-notebook).

### What is a Notebook?

A notebook is a shareable document that combines computer code, plain language descriptions, data, rich visualizations like 3D models, charts, graphs and figures, and interactive controls. A notebook, along with an editor (like JupyterLab), provides a fast interactive environment for prototyping and explaining code, exploring and visualizing data, and sharing ideas with others.

![alt](<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/e4de1a77-4874-4cad-9c7e-8ca79e872fc0" />)

### Where do I start?

Most people begin with Jupyter by installing an editing application that fits their preferences, like [JupyterLab](https://jupyterlab.readthedocs.io/en/latest/) or [Jupyter Notebook](https://jupyter-notebook.readthedocs.io/en/latest/), and making their first notebook document:

* Jupyter Notebook offers a simplified, lightweight notebook authoring experience

* JupyterLab offers a feature-rich, tabbed multi-notebook editing environment with additional tools like a customizable interface layout and system console

For the purpose of our activity, participants will be able to simply access the notebook through a custom-made browser page. **Participants can decide how they prefer to conduct their experiments based on their level of experience.**


## Europeana web search

(the following content was collected from [original source](https://www.europeana.eu/en/about-us) and adapted when necessary for this ocassion)

The Europeana website provides cultural heritage enthusiasts, professionals, teachers, and researchers with access to Europe's digital cultural heritage. 

Through their platform, we are able to directly search for the aggregated contents from providing institutions and use the available filters for advanced searches. 

You can test the platform search [here](https://www.europeana.eu/) to understand how they present the content at the user level, but **for the purpose of our activity, we will expand those through** [API search queries](https://github.com/pdbalisboa/FLIP_MILL/wiki/Resources-and-Data#apis). 

### Search Tips

When using the search bar, it is useful to know that:

* It performs a keyword search, meaning searching in different languages will give different results.
* It searches all the information that describes the item, known as its metadata. For example, the item’s title and description.
* It does not perform a full-text search of the items, e.g. it does not look at the text inside a book or a newspaper. To do this, see How to search within full-text.

**Quotation marks**

Using quotation marks (double quotes " ") will only return items that match the specific phrase you used. Searching for "Art Nouveau" returns items with that specific phrase in their metadata, while searching without quotation marks will return items with the words ‘art’ and ‘nouveau’ in their metadata, but not necessarily together or in that order.

**Wildcards**

Wildcards are special characters that can stand in for unknown characters in your search term. They are useful for searching multiple terms that are similar but not identical.

Use * to find words with any number of letters in the place of the asterisk. For example, ca* will find ‘cat’, ‘cap’, ‘cane’, ‘cable’, and ‘canary.’
Use ? for a single letter wildcard; for example, ca?e will find ‘cane’, ‘care’, ‘case’, etc.
Use ~ to find results with a similar spelling. For example, searching text~ will include words like ‘test’ ‘text’, or ‘texts’.

**Boolean operators**

Use the boolean operators ‘AND’, ‘OR’ and ‘NOT’ to combine search terms differently. Here are some examples:

salt AND pepper gives you results with the words ‘salt’ and ‘pepper’ in their metadata.
salt OR pepper gives you results with either the word ‘salt’ or ‘pepper’ in their metadata.
salt NOT pepper gives you results that have the word ‘salt’ but not the word ‘pepper’ in their metadata.

You can combine the operators to build more complex queries. Some examples:

(Pieter AND Brueghel) NOT Younger gives you results for Pieter Brueghel, excluding the word Younger.
cooking AND (salt OR pepper) gives you results that have the word ‘cooking’ as well as either the word ‘salt’ or the word ‘pepper’.

For further search tips, see [here](https://www.europeana.eu/en/help/search-tips).