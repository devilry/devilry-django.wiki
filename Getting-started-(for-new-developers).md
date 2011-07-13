* [Learn Python](http://docs.python.org/tutorial/index.html)
* [Learn Django](https://docs.djangoproject.com/en/dev/intro/tutorial01/) You can skip the parts about Djangos admin site, since it's not used in Devilry.
* Additional Django knowledge that you need to understand Devilry:
    * Testing. https://docs.djangoproject.com/en/1.3/topics/testing/
    * Forms. Read the [Form overview](https://docs.djangoproject.com/en/1.3/topics/forms/) and [Forms for models](https://docs.djangoproject.com/en/1.3/topics/forms/modelforms/).
* Learn about RESTful web (TODO: links and how to integrate with Django).
    *  Read http://tomayko.com/writings/rest-to-my-wife
* Learn web standards (HTML, CSS, JavaScript):
  * [w3schools](http://w3schools.com/) has many good tutorials and references.
  * [W3C](http://www.w3.org/) is the community that develops standards for the web.
  * The [Mozilla JavaScript page](https://developer.mozilla.org/en/JavaScript) has good language reference.
  * [A list apart](http://www.alistapart.com/) has many good guides.
* Play with Devilry:
  * [Fork the Devilry source code](https://github.com/devilry/devilry-django)
  * [Read the devilry API docs](http://devilry.github.com/devilry-django/dev/)
  * Devilry is a set of Django applications, so all you really need is the [Django docs](https://docs.djangoproject.com/en/dev/).
  * [[Setting up a Devilry development environment]]
  * [[How the devilry source is organized]]


# Important extra info

In your shell configfile (.bashrc, .zshrc etc) you will need:
<pre>export DJANGO_SETTINGS_MODULE=devilry.projects.dev.settings</pre>

Devilry requires docutils. Docutils is often available in package managers (apt, port, ....). Or you can install it with:
<pre>sudo easy_install docutils</pre>