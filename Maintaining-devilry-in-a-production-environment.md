Enter the install directory of Devilry.

    $ cd /where/devilry/is/installed/for/example/var/devily/
    $ find . -name "*.pyc" -exec rm -rf {} \;
    $ cd productionenv
    $ git pull
    $ bin/django_production.py collectstatic

Now you need to restart the apache server and the FastCGI or similar servers.