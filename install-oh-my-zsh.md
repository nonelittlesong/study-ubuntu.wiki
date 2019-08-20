参考
* https://blog.csdn.net/a464057216/article/details/52070922  

查看当前的shell
--------------
```
$ echo $SHELL
```
查看系统中可使用的shell
---------------------
```
$ cat /etc/shells
```
安装zsh
-------
```
$ sudo apt-get update
$ sudo apt-get install zsh -y
```
安装[oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh)  
-------------
```
# 手动
curl -Lo install.sh https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh
sh install.sh
# 使用curl
$ sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
# 使用wget
$ sh -c "$(wget https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh -O -)"
```
zsh配置
-------
* [powerlevel9k](https://github.com/bhilburn/powerlevel9k)  
* [nerd fonts](https://github.com/ryanoasis/nerd-fonts)

# [autojump](https://github.com/wting/autojump) 
https://www.cnblogs.com/westfly/p/3283525.html  
https://www.jianshu.com/p/15f0ffaa88d7  