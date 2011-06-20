* [The GIT book](http://book.git-scm.com/). A community developed book, which is _very_ good.
* [Github help pages](http://help.github.com/) are good for both github specifics and general GIT help.
* [GIT video tutorials](http://www.20papercups.net/category/git-vtm/)
* [Intro to GIT in Norwegian](http://heim.ifi.uio.no/inf1010/blog/?p=2310) (with special focus on setting it up on the University of Oslo)


# Tips

* Run ``git clean -fdx`` to clean all files not tracked by GIT. Use ``git clean -ndx`` for a dry-run (nothing is removed). This is very useful after moving code around, since we ignore ``.pyc``-files, and they get left behind when moving files (causing issues when they are loaded instead of the ``.py``-file which is at another location).