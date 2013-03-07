# Vim

Essential settings

You should have these settings in your ``~/.vim/ftplugin/python.vim``:

**TODO**

# Plugins

* [Pythonhelper](http://www.vim.org/scripts/script.php?script_id=435). Shows the current class and function in the statusline.
* [Pyflakes](http://www.vim.org/scripts/script.php?script_id=2441). Shows red lines under errors, such as unused variables and name clashes.


# Project navigation
You will probably want to use something like [Command-T](http://www.vim.org/scripts/script.php?script_id=3025) to quickly navigate the file-three. Some of the files in the Devilry-repo slows down quick-finders like command-t a lot, so you will want to add something like this to your ``.vimrc``:

	set wildignore+=*.pyc
	set wildignore+=*/django_extjs4/*
	set wildignore+=buildoutcache/*
	set wildignore+=*/parts/omelette/*

Or, you could use [local.vim](http://www.vim.org/scripts/script.php?script_id=3393) and add the devilry-specific settings to ``/path/to/reporoot/.local.vimrc``.