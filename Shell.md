$PWD
====
当前的路径
变量操作符
=========
[shell 提取文件名和目录名](https://blog.csdn.net/wll_1017/article/details/80953179)  
1. 左截取
```
${var##*/}
${var#*.}
```
-----------------------
2. 右截取
```
${var%%/*}
${var%/*}
```
----------------------
3. basename 和 dirname
```
$(basename $var surfix)
$(dirname $var)
```
Troubleshooting
===============
#### 目录判断为非目录
[ ! -d "$TRAIN_DATA_PATH" ]，语法错误  
改为[ ! -d $TRAIN_DATA_PATH ]  
