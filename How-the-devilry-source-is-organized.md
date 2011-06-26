The devilry source code lives in the `devilry/` directory.

## devilry/apps/
All python code for Devilry except for client side code. Devilry is organized as a set of Django applications, and each subdirectory is such an application.

### devilry/apps/core/
The devilry core data model. Currently maintained by [bendikro](https://github.com/bendikro).

## devilry/utils/
General python modules that does not belong naturally within an app.

## devilry/projects/
Each subdirectory is a Django project, which configures the devilry applications into a usable Devilry instance. Some projects may contain many files, however the only required files are `settings.py`, `manage.py` and `urls.py`.

## devilry/static/
Static files required by Devilry, such as JavaScript, CSS and images. These files are usually served using a webserver, such as apache or lighttpd, however during development, the far less efficient django webserver is used. The _static_-directory is organized as follows:

    devilry/static/
        apps/
            // Static files organized with one directory per app
        extjs_classes/devilry/
            // ExtJS classes organized with one directory per app
        jslibs/
            // The javascripts libraries we are using
        superadminmedia/
            // Media for the django admin interface



## devilry/_(other dirs not explicitly mentioned here)_
The devilry directory is our python module. Here we add everything that is not a django application. See the respective __init__.py (or ``pydoc devilry.(modulename)``) of each submodule for their details.
