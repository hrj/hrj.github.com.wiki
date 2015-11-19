### Zsh suffix alias
```
alias -s jar='java -jar'
```

### binfmt-misc
* Very low level, but very effective
* Details on [arch wiki](https://wiki.archlinux.org/index.php/Binfmt_misc_for_Java)

### GUI based solution
* This apparently works automatically when openjdk packages are installed. There was a regression in ubuntu packages but has [now been fixed](https://bugs.launchpad.net/ubuntu/+source/openjdk-8/+bug/1448548).
* Might also work with command line, need to check.
* [SO Answer](http://askubuntu.com/questions/192914/how-run-a-jar-file-with-a-double-click)
* [Ask ubuntu answer](http://askubuntu.com/a/617482)