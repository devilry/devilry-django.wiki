**THIS GUIDE IS UNDER DEVELOPMENT**

This guide assumes you have followed the [[Download and install Devilry]] guide.

## Setup apache

If you installed in ``/var/devilry`` as the install guide recommends, you can just add the following line to the apache config:

    Include /var/devilry/productionenv/server-conf/apache-vhost.conf

and adjust ``/var/devilry/productionenv/server-conf/apache-vhost.conf`` to your environment.

## Update your settings to work with Apache

You must also update your ``/var/devilry/productionenv/settings/settings.py`` to work with Apache. Enable (uncomment) DEVILRY_MAIN_PAGE, DEVILRY_LOGOUT_URL, LOGIN_URL, DEVILRY_STATIC_URL and DEVILRY_THEME_URL.

You will need to install the modwsgi module for Apache. On Ubuntu, install the package named libapache2-mod-wsgi.

## Want to use FastCGI or SGCI?

You can use other install methods than mod\_wsgi with Apache. The only difference in the config would be to replace the _WSGI_ settings. See [the django docs](https://docs.djangoproject.com/en/1.3/howto/deployment/) for more information.

## Set up a database

- [[Set up SQLite for production use]]
- [[Set up PostgreSQL for production use]]

## Disable DEBUG mode

When everything is working, you should disable the ``DEBUG`` setting in ``/var/devilry/settings/settings.py``. by changing it to:

```python
DEBUG = False
```