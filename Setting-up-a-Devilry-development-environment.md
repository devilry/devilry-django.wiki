1. Download and install Django 1.3. See [Django's install guide](https://docs.djangoproject.com/en/1.3/intro/install/) for instructions.
2. Download the devilry source code using git, like so:
`git clone https://github.com/devilry/devilry-django.git`
(You need to have [git](http://git-scm.com/download) installed)

3. Set 
`PYTHONPATH=$PYTHONPATH:$HOME/devilry/devilry-django`

4. Add devilryadmin.py to PATH, like so:
`PATH=/Users/rebekka/devilry/devilry-django/devilry/devilryadmin/devilryadmin.py:$PATH`

5. Add devilryadmin bash completion: 
``source ~/code/devilry-django/devilry/devilryadmin/devilryadmin_bashcompletion``

6. Use devilryadmin.py to create an empty database by running
`devilryadmin.py init_exampledb`.
Load the superuser grandma:
`devilryadmin.py load_grandmauser`

7. From `devilry-django/devilry/projects/dev`, start the test server:
`python manage.py runserver` 


TODO: Explain how to:

1. download Django 1.3 and put it on PATH and PYTHONPATH
2. download the devilry source code (using git)
3. set the correct environment variables (PYTHONPATH)
4. add devilryadmin.py to PATH (symlink into a local ~/bin/ directory and add that dir to PATH). HINT: symlink: ``ln -s path/to/devilryadmin.py ~/bin/``
5. add devilryadmin bash completion. ``source ~/code/devilry-django/devilry/devilryadmin/devilryadmin_bashcompletion``
6. use devilryadmin.py to create an empty database, and how to add the grandma user using devilryadmin.py
7. start the test server (python manage.py runserver)