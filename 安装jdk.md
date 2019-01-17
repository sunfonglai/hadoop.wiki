* 解压jdk  
tar -zxvf jdk-8u121-linux-x64.tar.gz

* 修改配置文件  
vim /etc/profile

* 文件后面加上  
export JAVA_HOME=/usr/java/jdk1.8.0_121  
export JRE_HOME=/usr/java/jdk1.8.0_121/jre  
export CLASSPATH=.:${JAVA_HOME}/lib/dt.jar:${JAVA_HOME}/lib/tools.jar:${JRE_HOM}E/lib:$CLASSPATH  


* 重载文件  
source /etc/profile




