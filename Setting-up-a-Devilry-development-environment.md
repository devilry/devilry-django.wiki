## Note for windows users

This guide works on windows as well. You will need a working [git](http://help.github.com/win-set-up-git/) and [python](http://python.org) environment. Furthermore, you have to use ``\`` instead of ``/``, and ``python.exe`` instead of ``python``.

## Check out Devilry from git

**You should** fork the [Devilry source code](https://github.com/devilry/devilry-django) if you plan on making any changes. In that case, clone your fork instead of the read-only URL given below.

    $ git clone https://github.com/devilry/devilry-django.git devilry
    $ cd devilry

## Bootstrap buildout

Devilry has several dependencies, most notably Django. Downloading a bunch of dependencies manually takes some work, so we use buildout to avoid such unnecessary work. We have a buildout config environment set up for developers in the ``devenv/`` subdirectory of the sources. Note for Windows devs: The command seems to spawn in the background. You will know that it is ready when the line ``Generated script ... bin/buildout`` is printed.

    $ cd devenv
    $ python ../bootstrap.py

If you wish to use another version of python than the default one to run Devilry, use the executable for that version of python, such as ``/usr/bin/python2.7``, to run the bootstrap script. ``bootstrap.py`` adds files and directories to the current directory.


## Check out all Devilry dependencies

    $ bin/buildout
    
``bin/buildout`` may take some time, since it needs to download Django. Run with ``-v`` for more details. When ``bin/buildout`` is complete, you have a complete devilry development environment set up in ``devenv``.

## Check that everything works

Run a test server with an in-memory database using:

     $ bin/django_dev.py testserver dev_grandma

Visit http://localhost:8000 in a browser. Log in as user:_grandma_ password:_test_.

## What about manage.py??

``bin/django_dev.py`` is just a wrapper for ``manage.py``. All the wrapper does is to add all the local dependencies to your ``PYTHONPATH``.

## Where is settings.py??

``devilry/projects/dev/settings.py``. We have not managed to decouple all our tools from this directory into ``devenv``, so for now, you have to live with this ugly layout.

## What about exception output and logs?

``settings.py`` is configured to log to files in ``devilry/projects/dev/``. For example, you may view and track any changes to to exception output using::

    tail -f devilry/projects/dev/exception.devilry.log

## Next steps

First, [[Create test data using devilryadmin]], and then start the development server using:

    $ bin/django_dev.py runserver

## See also
- [[Advantages of buildout]]
- [[Use a global buildout config to speed up bin/buildout]]
