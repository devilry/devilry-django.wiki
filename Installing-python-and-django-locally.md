The guide assumes the install path is ${HOME}. This will create bin and lib directories in your users home directory. 

## Setting up environment variables

Put this in .bashrc

    # Important that this new bin-directory is set first
    export PATH=${HOME}/bin:$PATH  

## Setting up Python 2.7.2
99% of Devilry works on Python 2.5.x (which is the version installed globally at IFI), but the last bit only works from 2.7.2.

    $ cd /tmp
    $ wget http://www.python.org/ftp/python/2.7.2/Python-2.7.2.tar.bz2
    $ tar jxvf Python-2.7.2.tar.bz2
    $ cd Python-2.7.2
    $ ./configure --prefix=${HOME}
    $ make
    $ make install

Test it!

    $ python --version
    Python 2.7.2