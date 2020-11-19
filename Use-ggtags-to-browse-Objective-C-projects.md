* [Install Global](https://github.com/leoliu/ggtags/wiki/Install-Global-with-support-for-universal-ctags) 
* Check if [universal-ctags](https://ctags.io) supports ObjectiveC: `ctags --list-languages | grep ObjectiveC`
* Edit `$HOME/.globalrc` to include ObjectiveC for example `:langmap=ObjectiveC\:.m:\`
* Link the SDK to your project, for example `ln -s /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS7.0.sdk SDK`