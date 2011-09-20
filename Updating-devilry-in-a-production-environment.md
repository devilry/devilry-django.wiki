Enter the install directory of Devilry.

    $ cd /where/devilry/is/installed/for/example/var/devily/
    $ git pull
    $ find . -name "*.pyc" -exec rm -f {} \;
    $ productionenv/bin/django_production.py devilry_extjs_jsmerge
    $ productionenv/bin/django_production.py collectstatic

**Important**: devilry_extjs_jsmerge must be run _before_ collectstatic.

Now you need to restart the web server serving Devilry, such as Apache (if using _mod\_wsgi_), or the FastCGI server or similar.