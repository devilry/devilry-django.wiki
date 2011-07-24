Devilry is documented using the [Sphinx](http://sphinx.pocoo.org/) documentation generator. You need to learn
how to write _restructured text_ and how to use the Sphinx-specific
_restructured text_-directives. All of this is documented on the [Sphinx website](http://sphinx.pocoo.org/).

The most relevant Sphinx documentation if you are just documenting a python
module is:

* [reStructuredText Primer](http://sphinx.pocoo.org/rest.html)
* [Module-specific markup](http://sphinx.pocoo.org/markup/desc.html)
* [Include documentation from docstrings](http://sphinx.pocoo.org/ext/autodoc.html)
* [Notes, warnings, seealso ...] (http://sphinx.pocoo.org/markup/para.html)
* [Cross-references](http://sphinx.pocoo.org/markup/inline.html)
* [Showing code examples](http://sphinx.pocoo.org/markup/code.html)
* [How to cross link Python code](http://sphinx.pocoo.org/domains.html#cross-referencing-python-objects). Note that the :py domain is default, so you do not have to prefix with ``:py``.

You can find lots of examples in the [devilry sourcecode](https://github.com/devilry/devilry-django).
`docs/core.models.rst`, which documents [devilry.apps.core.models](https://github.com/devilry/devilry-django/blob/master/devilry/apps/core/models.py), is a good example.

## Guidelines
We prefer a howto/examples in addition to API-docs (see `docs/grade-plugins.rst` for an example.)

## How documentation is organized
Documentation lives `docs/`. Each topic is in a separate file. New files must
be added to both _toctree_ and the overview in `index.rst`.

## Required software

For *Python* docs: You will need a newer version of [Sphinx](http://sphinx.pocoo.org/), at least version 1. Install with:

    $ [sudo] easy_install -U Sphinx
    
For *JavaScript* docs: You will need the latest version of [JSDuck](https://github.com/nene/jsduck). Install with:

    $ [sudo] gem install --pre jsduck

## Building the documentation

### Python
Run:

    $ devilryadmin.py docs --openbrowser

to build the Python API docs and open the result in your default browser. Run devilryadmin.py without any arguments to see more docs commands.

### JavaScript
Run:

    $ devilryadmin.py docs_js --openbrowser

to build the JavaScript API docs and open the result in your default browser.
