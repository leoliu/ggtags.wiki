GNU Global with ``universal-ctags`` and ``pygments`` plugin supports more than 40 languages including Perl.

* Install [global with ctags](https://github.com/leoliu/ggtags/wiki/Install-Global-with-support-for-universal-ctags)

* Install [pygments](https://github.com/leoliu/ggtags#install-global-and-plugins) which adds support for finding references (see the screenshot).

* Set up `cperl-mode` to enable `ggtags-mode`:
  > (defalias 'perl-mode 'cperl-mode) (add-hook 'cperl-mode-hook 'ggtags-mode)

* Now open a perl file in Emacs and type `M-.`.

* [Optional] Set `GTAGSLIBPATH` to point to system Perl @INC path. An example for bash `export GTAGSLIBPATH=$HOME/perl5/lib`. Run `gctags` (from step 1) in the directory.

![Screenshot: use ggtags.el for perl development](http://i.imgur.com/vUicT7T.png)