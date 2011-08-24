This guide assumes you have followed the [[Download and install Devilry]] guide.

## Create the database

Create an initial SQLite database using:

    ~$ cd /var/devilry/productionenv/
    ~$ bin/django_production.py syncdb

Make sure your web server user has write access to the database and the directory containing it (assumes you run the webserver as the _http_ user):

    ~$ chown http /var/devilry/productionenv/ /var/devilry/productionenv/db.sqlite3
    ~$ chmod a+rX /var