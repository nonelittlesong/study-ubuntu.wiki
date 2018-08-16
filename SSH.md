#### 安装openssh-server
```
$ sudo apt-get install openssh-server
```
#### 检查ssh服务开启状态
```
$ ps -e | grep ssh
```
#### 开启ssh服务
```
$ service ssh start # /etc/init.d/ssh start
```
#### 修改 ssh_config 文件
```
$ vim /etc/ssh/ssh_config
```
#### 关闭服务
```
$ service ssh stop
```
