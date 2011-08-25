You can speed up subsequent executions of ``bin/buildout`` by providing a global config that specifies an eggs and download cache.

## First, create the local directories

    $ mkdir -p ~/.buildout/eggs ~/.buildout/dlcache

## Next, add the following to ~/.buildout/default.cfg:

    [buildout]
    eggs-directory = /home/you/.buildout/eggs
    download-cache = /home/you/.buildout/dlcache