## Create a postgresql user

    ~$ createuser --echo --password --no-superuser --no-createrole --no-createdb devilryuser

## Create the database

    ~$ createdb devilry

## Update settings

Make sure ``DATABASES["default"]`` in ``settings/settings.py`` is configured for PostgreSQL, and that any other database config is commented out or removed.