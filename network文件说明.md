TYPE=Ethernet  
PROXY_METHOD=none  
BROWSER_ONLY=no  
DEFROUTE=yes  
IPV4_FAILURE_FATAL=no  
IPV6INIT=yes  
IPV6_AUTOCONF=yes  
IPV6_DEFROUTE=yes  
IPV6_FAILURE_FATAL=no  
IPV6_ADDR_GEN_MODE=stable-privacy  
NAME=ens33  
DEVICE=ens33  
ONBOOT=yes  

***
### 以下是修改部分   
 #删除  由于虚拟机是复制生成的，每一张网卡绑定一个MAC地址，要变换虚拟机的MAC
 #UUID=d1e27b7b-01b2-419e-8f7b-3172f32ada67  
 #修改问静态  
BOOTPROTO=static  
 #新增部分  
IPADDR=192.168.29.150  
GATEWAY=192.168.29.1  
NETMASK=255.255.255.0  
 #修改MAC地址
MACADDR=00:50:56:26:52:92
