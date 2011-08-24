## Check out Devilry from git

    ~$ git clone https://github.com/devilry/devilry-django.git devilry
    ~$ cd devilry

## Bootstrap buildout

Devilry has several dependencies, most notably Django. Downloading a bunch of dependencies manually takes some work, so we use buildout to avoid such unnecessary work. We have a buildout config environment set up for developers in the ``devenv/`` subdirectory of the sources.

    ~$ cd devenv
    ~$ python ../bootstrap.py
     
If you wish to use another version of python than the default one to run Devilry, use the executable for that version of python, such as ``/usr/bin/python2.7``, to run the bootstrap script. ``bootstrap.py`` adds files and directories to the current directory.


## Check out all Devilry dependencies

    ~$ bin/buildout
    
``bin/buildout`` may take some time, since it needs to download Django. Run with ``-v`` for more details. When ``bin/buildout`` is complete, you have a complete devilry development environment set up in ``devenv``.

## Check that everything works

Run a test server with a in-memory database using:

     ~$ bin/django_production.py testserver ../devilry/devilryadmin/fixtures/grandma.json

Visit http://localhost:8000 in a browser. Log in as user:_grandma_ password:_test_. If you need to try the testserver from another machine, add ``--addrport 0.0.0.0:8000`` to the command above.

## What about manage.py??

``bin/django_dev.py`` is just a wrapper for ``manage.py``. All the wrapped does is to add all the local dependencies to you ``PYTHONPATH``.

## Advantages of buildout

- Easy to get started on a new machine. Only a working Python is required. Manages your PYTHONPATH through wrappers in ``bin/``.
- You can reset ``devenv`` at any time using ``git clean -dfx devenv/``, and re-run bootstrap and buildout to get a clean development environment.
- You can copy ``devenv`` to set up multiple configurations of devilry with different settings. An example of this is ``example-productionenv/``, which is detailed in [[Download and install Devilry]].
