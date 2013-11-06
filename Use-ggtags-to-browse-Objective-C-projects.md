* [Install Global](https://github.com/leoliu/ggtags/wiki/Install-Global-with-support-for-exuberant-ctags) with ctags (trunk version required for ObjectiveC)
* Check if [exuberant-ctags](http://ctags.sourceforge.net) supports ObjectiveC: `ctags --list-languages | grep ObjectiveC`
* Edit `$HOME/.globalrc` to include ObjectiveC for example `:langmap=ObjectiveC\:.m:\`
* Link the SDK to your project, for example `ln -s /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS7.0.sdk SDK`