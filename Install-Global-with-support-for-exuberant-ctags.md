# Installation

## Manual
* Install exuberant ctags from [trunk](http://sourceforge.net/p/ctags/code/HEAD/tree/trunk).
* Install GNU Global using `./configure --with-exuberant-ctags=PATH_TO_CTAGS_EXECUTABLE`

## [Homebrew](http://brew.sh/) on Mac OS X
* `brew install --HEAD ctags`
* `brew install global --with-exuberant-ctags`

> in `homebrew 1.2.1`, `--with-exuberant-ctags` is replace by `--with-ctags`, So global install command should be:
> * `brew install global --with-ctags`

# Configuration
* Copy `gtags.conf` to `$HOME/.globalrc`
* Create a wrapper for using `gtags` with `ctags` backend, for example [gctags](https://gist.github.com/leoliu/7314772)
