GNU Global with its ``exuberant-ctags`` supports more than 40 languages including Perl.

* Copy `gtags.conf` to `$HOME/.globalrc`. If Global cannot find the config file, it will fail silently when using ctags backend.

* Set up `cperl-mode` to enable `ggtags-mode`:
  > (defalias 'perl-mode 'cperl-mode) (add-hook 'cperl-mode-hook 'ggtags-mode)

* Now open a perl file in Emacs and type `M-.`.

* [Optional] Make a script to generate tag files using ctags backend. Here is an example [plgtags](https://gist.github.com/leoliu/7314772)

* [Optional] Set `GTAGSLIBPATH` to point to system Perl @INC path. An example for bash `export GTAGSLIBPATH=$HOME/perl5/lib`. Run `plgtags` in the directory.