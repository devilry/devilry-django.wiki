1. Fork the [devilry sourcecode](https://github.com/devilry/devilry-django) using the fork-button on github. Github has a [nice guide](http://help.github.com/fork-a-repo/).
2. Make changes to your fork
3. Make sure you fork is fully merged with the devilry sourcecode.
4. Send a pull request to one of the [[developers]] using the pull request button
   _on your fork_.

If we consider your code stable and useful enough, we will merge it into the
devilry sourcecode. It is important to understand that we might not accept your
code (for various reasons), so you should probably message us your idea before
you start coding. You should also be prepared to have to go a couple of rounds
of reviews before we accept your code, especially if it is a big change.


## Source code guidelines

We follow the official python guidelines for python code ([PEP 8](http://www.python.org/dev/peps/pep-0008/)). Additional
restrictions:

- Use spaces-only for indentation.
- Write [tests](http://docs.djangoproject.com/en/dev/topics/testing/). We do not accept new code into the repository without tests.
- Read [[How to write API documentation]].

## Examples/inspiration
- https://github.com/devilry/devilry-django/pull/754 (This one is perfect, with tests and clean working code).
- https://github.com/devilry/devilry-django/pull/266 (Notice that this request required a bit of back and forth, but it was accepted after some adjustments)