* Install exuberant ctags from http://sourceforge.net/p/ctags/code/HEAD/tree/trunk
* Install GNU Global using `./configure --with-exuberant-ctags=PATH_TO_CTAGS_EXECUTABLE`
* Copy `gtags.conf` to `$HOME/.globalrc`
* Create a wrapper for using `gtags` with `ctags` backend, for example [gctags](https://gist.github.com/leoliu/7314772)