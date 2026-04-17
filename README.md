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

改高位ssh端口：
```
# --- 自动化配置脚本开始 ---
# 1. 定义新端口（在此修改为你喜欢的数字）
NEW_PORT=56789

# 2. 更新索引并安装最小依赖 (nftables 用于防火墙)
apt update && apt install -y nftables sed

# 3. 备份原始配置
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

# 4. 修改 SSH 端口配置
# 删除所有 Port 开头的行，并添加新端口
sed -i '/^#\?Port /d' /etc/ssh/sshd_config
echo "Port $NEW_PORT" >> /etc/ssh/sshd_config

# 5. 配置本地防火墙 (nftables) 
# 创建基础规则集以防万一，并放行新端口
if [ -f /etc/nftables.conf ]; then
    # 在现有配置中查找 input 链并添加规则（简单处理）
    nft add rule inet filter input tcp dport $NEW_PORT accept 2>/dev/null || true
fi

# 6. 重启服务
systemctl restart ssh

# 7. 输出结果
echo "------------------------------------------------"
echo "SSH 端口已成功更改为: $NEW_PORT"
echo "请使用新端口尝试连接，成功前【切勿】断开当前窗口！"
echo "连接命令示例: ssh -p $NEW_PORT root@$(hostname -I | awk '{print $1}')"
echo "------------------------------------------------"
# --- 自动化配置脚本结束 ---

```
