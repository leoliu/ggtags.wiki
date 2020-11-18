# Installation

## Manual
* Install the last version of [universal ctags](https://github.com/universal-ctags/ctags) or exuberant ctags from [trunk](http://sourceforge.net/p/ctags/code/HEAD/tree/trunk), Universal ctags is the maintained ctags implementation.
* Install GNU Global using `./configure --with-universal-ctags=PATH_TO_CTAGS_EXECUTABLE`

## [Homebrew](http://brew.sh/) on Mac OS X
* `brew install --HEAD ctags`
* `brew install global --with-universal-ctags`

> in `homebrew 1.2.1`, `--with-universal-ctags` is replace by `--with-ctags`, So global install command should be:
> * `brew install global --with-ctags`

# Configuration
* Copy `gtags.conf` to `$HOME/.globalrc`
* Create a wrapper for using `gtags` with `ctags` backend, for example [gctags](https://gist.github.com/leoliu/7314772)
