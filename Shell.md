Troubleshooting
===============
#### 目录判断为非目录
[ ! -d "$TRAIN_DATA_PATH" ]，语法错误  
改为[ ! -d $TRAIN_DATA_PATH ]  
