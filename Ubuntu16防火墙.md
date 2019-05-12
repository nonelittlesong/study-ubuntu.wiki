参考资源：  
* http://www.cnblogs.com/sxwailyc/archive/2010/07/10/1774909.html

# 安装
```
sudo apt install ufw
```
# 启用
```
sudo ufw enable
sudo ufw default deny
```
运行以上两条命令后，开启了防火墙，并在系统启动时自动开启。**关闭所有外部对本机的访问，但本机访问外部正常。**  

# 允许/禁用
```
sudo ufw allow|deny [service]
```
打开或关闭某个端口，例如：  
sudo ufw allow smtp　允许所有的外部IP访问本机的25/tcp (smtp)端口  
sudo ufw allow 22/tcp 允许所有的外部IP访问本机的22/tcp (ssh)端口  
sudo ufw allow 53 允许外部访问53端口(tcp/udp)  
sudo ufw allow from 192.168.1.100 允许此IP访问所有的本机端口  
sudo ufw allow proto udp 192.168.0.1 port 53 to 192.168.0.2 port 53  
sudo ufw deny smtp 禁止外部访问smtp服务  
sudo ufw delete allow smtp 删除上面建立的某条规则  

# 查看防火墙状态
```
sudo ufw status
```

# 开启/关闭防火墙 (默认设置是’disable’)  
```
sudo ufw enable|disable
```

# 转换日志状态
```
sudo ufw logging on|off
```

# 显示所有ufw应用的配置：
```
sudo ufw app list
```