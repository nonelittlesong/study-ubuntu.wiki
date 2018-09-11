Troubleshooting
===============
#### 目录判断为非目录
>[ ! -d "$TRAIN_DATA_PATH" ]，明明是一个目录，却被认为不是目录。  

改为[ ! -d $TRAIN_DATA_PATH ]  
