An administrator with access to the machine where devilry is installed (see [[Download and install Devilry]]), can _add_, _modify_ and _search_ for users.

For this purpose, you should use:

    $ cd /to/where/i/installed/devilry/for/example/var/devily/
    $ bin/django_production.py useradd
    $ bin/django_production.py usermod
    $ bin/django_production.py usersearch

Run them with ``--help`` for more information.

## Examples

### Create a student

    $ bin/django_production.py useradd somestudent --email=stuff@example.com

### Modify a students email

    $ bin/django_production.py usermod somestudent --email=changedemail@changemyemail.com

### Search for all superadmin users, and only show their usernames

    $ bin/django_production.py usersearch --superusers --username-only