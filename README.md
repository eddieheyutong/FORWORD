# FORWORD
登录NAT Forward Manager：

``
ssh -L 8080:127.0.0.1:8080 root@你的PVE_IP
``

``
ssh -L 8080:127.0.0.1:8080 root@你的火山云公网IP -p 端口
``

新环境必备：

``
apt update
``

``
apt install curl
``

``
apt install wget
``

一键开启BBR+FQ：

``
echo -e "\nnet.core.default_qdisc=fq\nnet.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf && sysctl -p && sysctl net.ipv4.tcp_congestion_control
``
