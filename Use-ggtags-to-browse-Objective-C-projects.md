* Check if your [exuberant-ctags](http://ctags.sourceforge.net) supports ObjectiveC: `ctags --list-languages | grep ObjectiveC`

* If ObjectiveC is not supported, install exuberant-ctags from trunk. On Mac OS X `brew install --HEAD ctags` will do.

* Copy gtags.conf to `$HOME/.globalrc` and edit it to include ObjectiveC for example `:langmap=ObjectiveC\:.m:\`