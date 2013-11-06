* [Install Global](https://github.com/leoliu/ggtags/wiki/Install-Global-with-support-for-exuberant-ctags)) with ctags (trunk version required for ObjectiveC)
* Check if your [exuberant-ctags](http://ctags.sourceforge.net) supports ObjectiveC: `ctags --list-languages | grep ObjectiveC`
* Edit `$HOME/.globalrc` to include ObjectiveC for example `:langmap=ObjectiveC\:.m:\`