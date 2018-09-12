参考：
* [centos添加/删除用户和工作组](https://www.cnblogs.com/nyfz/p/8557137.html)

#### 1. 新建用户
```
useradd username
passwd username
```
#### 2. 新建工作组
```
groupadd groupname
```
#### 3. 新建用户的同时加入工作组
```
groupadd groupname
useradd -g groupname username # 可登录
useradd -g groupname -s /sbin/nologin username #不可登录
```
#### 4. 给已有用户增加用户组
```
usermod -G groupname username
# 或者
gpasswd -a username groupname
```
#### 5. 临时关闭