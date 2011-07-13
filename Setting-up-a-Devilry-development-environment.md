## Download the necessary software

### Django
Download and install Django 1.3. See [Django's install guide](https://docs.djangoproject.com/en/1.3/intro/install/) for instructions.

### Devilry
 Download the devilry source code using git, like so:
`git clone git://github.com/devilry/devilry-django.git`
(You need to have [git](http://git-scm.com/download) installed)

**For convenience, we expect the git command was executed in ``~/devilry`` so you should now have a directory ``~/devilry/devilry-django/``**

## Set up environment variables

### Add devilry to the PYTHONPATH
Add ``devilry-django`` directory to the ``PYTHONPATH``:
`export PYTHONPATH=$PYTHONPATH:$HOME/devilry/devilry-django`

### Add devilryadmin.py to the PATH, like so:
`export PATH=$HOME/devilry/devilry-django/devilry/devilryadmin:$PATH`

Alternatively, create a symlink like this ``ln -s $HOME/devilry/devilry-django/devilry/devilryadmin ~/bin/`` where `~/bin` must be a directory on the PATH.

### Add devilryadmin bash completion
``source ~/devilry/devilry-django/devilry/devilryadmin/devilryadmin_bashcompletion``

## Ready to test devilry 
## Create database
Use devilryadmin.py to create an empty database by running
`devilryadmin.py init_exampledb`.
Load the superuser grandma:
`devilryadmin.py load_grandmauser`

### Start the server
From `~/devilry/devilry-django/devilry/projects/dev`, start the test server:
`python manage.py runserver` 


TODO: Explain how to:

1. download Django 1.3 and put it on PATH and PYTHONPATH
2. download the devilry source code (using git)
3. set the correct environment variables (PYTHONPATH)
4. add devilryadmin.py to PATH (symlink into a local ~/bin/ directory and add that dir to PATH). HINT: symlink: ``ln -s path/to/devilryadmin.py ~/bin/``
5. add devilryadmin bash completion. ``source ~/code/devilry-django/devilry/devilryadmin/devilryadmin_bashcompletion``
6. use devilryadmin.py to create an empty database, and how to add the grandma user using devilryadmin.py
7. start the test server (python manage.py runserver)