#### 参考：
* https://jingyan.baidu.com/article/00a07f38a5c05482d128dc5f.html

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

# Gitlab & Github
```
# gitlab
ssh-keygen -o -t rsa -b 4096 -C "email@example.com"
ssh-keygen -p -o -f <keyname>           # 修改 passphrase
xclip -sel clip < ~/.ssh/id_rsa.pub     # 复制公钥
# github
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
eval "$(ssh-agent -s)"                  # ssh-agent
ssh-add ~/.ssh/id_rsa

# 测试
ssh -Tv git@10.205.56.200
```