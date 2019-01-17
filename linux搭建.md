# 设置网络
## 固定IP
* hadoop1:192.168.29.150
* hadoop2:192.168.29.151
* hadoop3:192.168.29.152  
### 文件位置
/etc/sysconfig/network-scripts/
### [文件说明](https://github.com/sunfonglai/hadoop/wiki/network%E6%96%87%E4%BB%B6%E8%AF%B4%E6%98%8E)
详情查看链接
### 删除MAC地址绑定文件
rm -f /etc/udev/rules.d/70-persistent-ipoib.rules
### 重启网卡
service network restart
### 禁用防火墙
systemctl disable firewalld

## 免密通讯
### 生成密钥
ssh-keygen -t rsa  
ssh-copy-id -i hadoop1

