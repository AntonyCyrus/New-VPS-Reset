1.更新系统配置
```bash
sudo apt update && sudo apt upgrade -y && sudo apt full-upgrade -y && sudo apt autoremove -y && sudo apt clean
```

2.一键dd操作系统（此处使用 @bin456789 提供的脚本）
下载一键dd脚本
```bash
curl -O https://raw.githubusercontent.com/bin456789/reinstall/main/reinstall.sh || wget -O reinstall.sh $_
```
唤起指令介绍
```bash
bash reinstall.sh
```
dd系统指令为
```bash
./reinstall.sh <系统名> <版本号> [选项]
```
以Debian 13系统举例
重装系统为Debian 13同时设置SSH密码为MyNewPass123
```bash
bash reinstall.sh debian 13 --password MyNewPass123
```
以Windows为例
重装系统为Windows_Server_2022英文版本同时设置SSH密码为MyWinPass2022以及RDP端口为3389
```bash
bash reinstall.sh windows --image-name "windows 2022" --iso "https://software-download.microsoft.com/download/pr/Windows_Server_2022_English.iso" --password MyWinPass2022 --allow-ping --rdp-port 3389
```

3.使用新的SSH密码进入系统然后运行一次更新并且设置UTF-8
```bash
apt update &&
apt install -y sudo &&
apt upgrade -y &&
update-locale LANG=C.UTF-8 &&
unset LC_ALL LC_CTYPE &&
export LANG=C.UTF-8 &&
locale charmap &&
reboot
```

4.在本地生成SSH端对端加密密钥对
推荐生成ED25519类型
生成Passphrase
生成Cipher,首选chacha20-poly1305@openssh.com，其次aes-256-ctr或aes-128-ctr

5.创建并上传公钥
```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```
粘贴你的公钥进去
修改公钥文件修改权限
```bash
chmod 600 ~/.ssh/authorized_keys
```

6.禁用密码登陆
编辑配置文件（临时测试使用）
```bash
cat << 'EOF' | sudo tee /etc/ssh/sshd_config
============================================================
Debian 13 Server - OpenSSH 10.0
统一 SSH 安全加固配置
安全目标：
1. 强制 ML-KEM-768 + X25519 后量子混合密钥交换
2. 当前仅允许 Ed25519 身份认证
3. 预留未来 ML-DSA 后量子身份认证
4. 限制登录账号、暴力破解及连接资源占用
5. 支持 Termius Host Chaining
6. 禁止不必要的 SSH 转发及认证功能
7. 强化会话管理与日志审计
============================================================
============================================================
1. 网络与监听设置
============================================================
Port 12783                         # SSH 服务监听端口，使用自定义端口减少默认端口扫描噪声
AddressFamily inet                 # 仅启用 IPv4，避免不需要的 IPv6 监听
ListenAddress 0.0.0.0              # 监听所有 IPv4 网络接口，确保公网 IPv4 可以访问
============================================================
2. 服务端主机密钥
============================================================
HostKey /etc/ssh/ssh_host_ed25519_key  # 仅加载 Ed25519 主机私钥，减少不必要的主机密钥类型
============================================================
3. 身份认证与登录权限
============================================================
PermitRootLogin prohibit-password  # 允许 Root 使用公钥登录，禁止 Root 使用密码认证
PubkeyAuthentication yes           # 启用 SSH 公钥身份认证
AuthorizedKeysFile .ssh/authorized_keys  # 指定用户授权公钥文件的位置
AuthenticationMethods publickey    # 强制所有 SSH 登录必须使用公钥认证
PasswordAuthentication no          # 禁止密码认证，防止密码猜测及撞库攻击
PermitEmptyPasswords no            # 禁止空密码认证，防止错误账号配置带来的风险
KbdInteractiveAuthentication no    # 禁止键盘交互式认证，避免其他交互式认证方式介入
HostbasedAuthentication no         # 禁止基于客户端主机信任关系的认证
IgnoreRhosts yes                   # 忽略 .rhosts 等传统主机信任文件，避免非预期的主机信任登录
UsePAM yes                         # 保留 PAM 账号状态检查及会话管理，不开放密码认证
AllowUsers root                    # 只允许 Root 账号通过 SSH 登录，限制其他系统账号远程访问
StrictModes yes                    # 检查用户家目录及授权密钥文件权限和所有权，防止不安全文件被利用
LoginGraceTime 30s                 # 未完成身份认证的连接最多保留 30 秒，减少未认证连接资源占用
MaxAuthTries 2                     # 单次连接最多允许两次认证失败，减少密钥轮询及暴力尝试空间
MaxSessions 5                      # 限制单条 SSH 连接最多建立五个 Shell、登录或 SFTP 会话
PermitUserRC no                    # 禁止执行用户家目录中的 .ssh/rc 脚本，减少登录阶段的自定义执行入口
PermitUserEnvironment no           # 禁止用户通过 SSH 环境文件注入自定义环境变量
============================================================
4. 其他认证机制关闭
============================================================
GSSAPIAuthentication no            # 禁止 GSSAPI 身份认证，避免启用不需要的 Kerberos 集成认证机制
KerberosAuthentication no           # 禁止 Kerberos 密码认证，减少不必要的认证入口
============================================================
5. 暴力破解防护与连接限流
============================================================
MaxStartups 10:30:60               # 未认证连接达到 10 个后开始随机丢弃，达到 60 个后拒绝新的未认证连接
PerSourceMaxStartups 5             # 限制同一来源地址最多同时存在五个未认证连接，防止单一来源占用连接资源
PerSourcePenalties authfail:15s noauth:5s grace-exceeded:30s min:15s max:10m overflow:permissive  # 对认证失败、未认证断开及认证超时来源实施临时惩罚，最低累计 15 秒后生效，最长 10 分钟，记录溢出时优先清除旧惩罚记录
PerSourceNetBlockSize 32:64        # IPv4 按 /32、IPv6 按 /64 聚合来源地址；当前仅启用 IPv4，实际针对单个 IPv4 地址实施限制
PerSourcePenaltyExemptList 203.0.113.10  # 预留可信管理出口 IP 免惩罚名单，部署时替换为实际固定公网 IP
============================================================
6. 后量子密钥交换与对称加密
============================================================
KexAlgorithms mlkem768x25519-sha256  # 仅允许 ML-KEM-768 + X25519 后量子混合密钥交换，禁止传统密钥交换算法回退
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com  # 仅允许 ChaCha20-Poly1305 和 AES-256-GCM 两种 AEAD 认证加密算法
RekeyLimit 256M 10m                # 单方向传输或接收数据达到 256 MiB，或经过 10 分钟时重新协商会话密钥，以先达到者为准
不单独设置 MACs，因为当前允许的 Cipher 全部为 AEAD，已经内置完整性认证
============================================================
7. 用户身份认证签名算法
============================================================
PubkeyAcceptedAlgorithms ssh-ed25519  # 当前仅允许 Ed25519 用户公钥签名认证，禁止其他签名算法
---- 未来 ML-DSA 用户身份认证预留 ----
以下配置目前不生效，待 OpenSSH 正式支持、升级及部署相应密钥后再启用
PubkeyAcceptedAlgorithms ssh-ed25519,ssh-mldsa44-ed25519  # 未来同时允许 Ed25519 和 ML-DSA-44 + Ed25519 混合签名认证
PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519              # 未来仅允许 ML-DSA-44 + Ed25519 混合签名认证
============================================================
8. 服务端主机身份认证算法
============================================================
HostKeyAlgorithms ssh-ed25519       # 当前仅允许 Ed25519 服务端主机身份签名，防止使用其他主机签名算法
---- 未来 ML-DSA 服务端主机身份认证预留 ----
以下配置目前不生效，需要服务端部署相应主机密钥并确认客户端兼容
HostKeyAlgorithms ssh-ed25519,ssh-mldsa44-ed25519  # 未来同时允许 Ed25519 和 ML-DSA-44 + Ed25519 混合主机签名
HostKeyAlgorithms ssh-mldsa44-ed25519              # 未来仅允许 ML-DSA-44 + Ed25519 混合主机签名
============================================================
9. SSH 转发与攻击面限制
============================================================
X11Forwarding no                   # 禁止 X11 图形界面转发，减少不必要的功能暴露
AllowTcpForwarding local            # 允许本地 TCP 转发、动态 SOCKS 转发及 Termius Host Chaining，禁止远程 TCP 转发
AllowAgentForwarding no             # 禁止 SSH Agent 转发，避免远程主机借用客户端的密钥认证代理
AllowStreamLocalForwarding no       # 禁止 Unix Domain Socket 转发，减少额外的转发攻击面
PermitTunnel no                     # 禁止创建 TUN/TAP 虚拟网络隧道
GatewayPorts no                     # 禁止远程转发端口绑定到非回环地址，作为额外限制
PermitTTY yes                       # 允许正常分配交互式终端，保留远程 Shell 管理能力
Compression no                      # 禁止 SSH 压缩，减少不必要的处理开销及潜在压缩侧信道风险
UseDNS no                           # 禁止客户端反向 DNS 查询，减少登录延迟及 DNS 依赖
============================================================
10. TCP 与 SSH 会话保活
============================================================
TCPKeepAlive yes                    # 启用 TCP 层 Keepalive，检测底层网络连接是否存活
ClientAliveInterval 60              # 每隔 60 秒发送一次 SSH 加密层存活检测请求
ClientAliveCountMax 3               # 连续三次未收到客户端响应后断开连接，及时清理失效会话
============================================================
11. 日志审计与登录信息
============================================================
SyslogFacility AUTHPRIV             # 将 SSH 认证日志归入私有认证日志类别，便于管理日志访问权限
LogLevel DEBUG1            # 记录密钥交换及加密算法协商过程，用于安全验证
DebianBanner no                     # 隐藏 Debian 特有的 SSH 版本横幅信息，减少系统信息披露
PrintMotd no                        # 禁止显示系统默认 MOTD 登录消息
PrintLastLog yes                    # 显示上一次登录信息，便于发现异常登录
============================================================
12. SFTP 子系统
============================================================
Subsystem sftp internal-sftp        # 使用 OpenSSH 内部 SFTP 实现，减少对外部 SFTP 服务程序的依赖
============================================================
13. 客户端环境变量
============================================================
AcceptEnv LANG LC_* COLORTERM NO_COLOR  # 仅允许传递语言、区域、终端颜色及颜色显示控制变量
============================================================
EOF
```

重启SSH服务
```bash
sudo systemctl restart sshd
```
如果遇到报错可用指令排查配置文件语法
```bash
sshd -t
```
检查是否启用了密码登录
```bash
grep -i passwordauthentication /etc/ssh/sshd_config
```
输出
```bash
PasswordAuthentication no
```
即表示配置正确

7.给密钥文件上锁
```bash
sudo chattr +i ~/.ssh/authorized_keys
```
如果需要修改公钥文件则需要解锁
```bash
sudo chattr -i ~/.ssh/authorized_keys
```
验证密钥文件不可修改
```bash
echo "# test" >> ~/.ssh/authorized_keys
```
输出类似
```bash
-bash: /root/.ssh/authorized_keys: Operation not permitted
```
即表示设置成功

8.卸载qemu-guest-agent 并阻止自动安装（可选）
```bash
sudo apt purge -y qemu-guest-agent && sudo apt-mark hold qemu-guest-agent
```

9.检查语法及有效配置
```bash
sshd -T | grep -E '^(loglevel|kexalgorithms|ciphers|macs) '
```
预期输出
```bash
ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
macs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
kexalgorithms mlkem768x25519-sha256
loglevel DEBUG
```

10.实时监控日志
```bash
journalctl -u ssh.service -f -n 0 -o cat
```
建立新的SSH连接
观察原会话窗口是否出现
```bash
debug1: kex: algorithm: mlkem768x25519-sha256
```

11.恢复常用SSH配置
```bash
cat << 'EOF' | sudo tee /etc/ssh/sshd_config
============================================================
Debian 13 Server - OpenSSH 10.0
统一 SSH 安全加固配置
安全目标：
1. 强制 ML-KEM-768 + X25519 后量子混合密钥交换
2. 当前仅允许 Ed25519 身份认证
3. 预留未来 ML-DSA 后量子身份认证
4. 限制登录账号、暴力破解及连接资源占用
5. 支持 Termius Host Chaining
6. 禁止不必要的 SSH 转发及认证功能
7. 强化会话管理与日志审计
============================================================
============================================================
1. 网络与监听设置
============================================================
Port 12783                         # SSH 服务监听端口，使用自定义端口减少默认端口扫描噪声
AddressFamily inet                 # 仅启用 IPv4，避免不需要的 IPv6 监听
ListenAddress 0.0.0.0              # 监听所有 IPv4 网络接口，确保公网 IPv4 可以访问
============================================================
2. 服务端主机密钥
============================================================
HostKey /etc/ssh/ssh_host_ed25519_key  # 仅加载 Ed25519 主机私钥，减少不必要的主机密钥类型
============================================================
3. 身份认证与登录权限
============================================================
PermitRootLogin prohibit-password  # 允许 Root 使用公钥登录，禁止 Root 使用密码认证
PubkeyAuthentication yes           # 启用 SSH 公钥身份认证
AuthorizedKeysFile .ssh/authorized_keys  # 指定用户授权公钥文件的位置
AuthenticationMethods publickey    # 强制所有 SSH 登录必须使用公钥认证
PasswordAuthentication no          # 禁止密码认证，防止密码猜测及撞库攻击
PermitEmptyPasswords no            # 禁止空密码认证，防止错误账号配置带来的风险
KbdInteractiveAuthentication no    # 禁止键盘交互式认证，避免其他交互式认证方式介入
HostbasedAuthentication no         # 禁止基于客户端主机信任关系的认证
IgnoreRhosts yes                   # 忽略 .rhosts 等传统主机信任文件，避免非预期的主机信任登录
UsePAM yes                         # 保留 PAM 账号状态检查及会话管理，不开放密码认证
AllowUsers root                    # 只允许 Root 账号通过 SSH 登录，限制其他系统账号远程访问
StrictModes yes                    # 检查用户家目录及授权密钥文件权限和所有权，防止不安全文件被利用
LoginGraceTime 30s                 # 未完成身份认证的连接最多保留 30 秒，减少未认证连接资源占用
MaxAuthTries 2                     # 单次连接最多允许两次认证失败，减少密钥轮询及暴力尝试空间
MaxSessions 5                      # 限制单条 SSH 连接最多建立五个 Shell、登录或 SFTP 会话
PermitUserRC no                    # 禁止执行用户家目录中的 .ssh/rc 脚本，减少登录阶段的自定义执行入口
PermitUserEnvironment no           # 禁止用户通过 SSH 环境文件注入自定义环境变量
============================================================
4. 其他认证机制关闭
============================================================
GSSAPIAuthentication no            # 禁止 GSSAPI 身份认证，避免启用不需要的 Kerberos 集成认证机制
KerberosAuthentication no           # 禁止 Kerberos 密码认证，减少不必要的认证入口
============================================================
5. 暴力破解防护与连接限流
============================================================
MaxStartups 10:30:60               # 未认证连接达到 10 个后开始随机丢弃，达到 60 个后拒绝新的未认证连接
PerSourceMaxStartups 5             # 限制同一来源地址最多同时存在五个未认证连接，防止单一来源占用连接资源
PerSourcePenalties authfail:15s noauth:5s grace-exceeded:30s min:15s max:10m overflow:permissive  # 对认证失败、未认证断开及认证超时来源实施临时惩罚，最低累计 15 秒后生效，最长 10 分钟，记录溢出时优先清除旧惩罚记录
PerSourceNetBlockSize 32:64        # IPv4 按 /32、IPv6 按 /64 聚合来源地址；当前仅启用 IPv4，实际针对单个 IPv4 地址实施限制
PerSourcePenaltyExemptList 203.0.113.10  # 预留可信管理出口 IP 免惩罚名单，部署时替换为实际固定公网 IP
============================================================
6. 后量子密钥交换与对称加密
============================================================
KexAlgorithms mlkem768x25519-sha256  # 仅允许 ML-KEM-768 + X25519 后量子混合密钥交换，禁止传统密钥交换算法回退
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com  # 仅允许 ChaCha20-Poly1305 和 AES-256-GCM 两种 AEAD 认证加密算法
RekeyLimit 256M 10m                # 单方向传输或接收数据达到 256 MiB，或经过 10 分钟时重新协商会话密钥，以先达到者为准
不单独设置 MACs，因为当前允许的 Cipher 全部为 AEAD，已经内置完整性认证
============================================================
7. 用户身份认证签名算法
============================================================
PubkeyAcceptedAlgorithms ssh-ed25519  # 当前仅允许 Ed25519 用户公钥签名认证，禁止其他签名算法
---- 未来 ML-DSA 用户身份认证预留 ----
以下配置目前不生效，待 OpenSSH 正式支持、升级及部署相应密钥后再启用
PubkeyAcceptedAlgorithms ssh-ed25519,ssh-mldsa44-ed25519  # 未来同时允许 Ed25519 和 ML-DSA-44 + Ed25519 混合签名认证
PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519              # 未来仅允许 ML-DSA-44 + Ed25519 混合签名认证
============================================================
8. 服务端主机身份认证算法
============================================================
HostKeyAlgorithms ssh-ed25519       # 当前仅允许 Ed25519 服务端主机身份签名，防止使用其他主机签名算法
---- 未来 ML-DSA 服务端主机身份认证预留 ----
以下配置目前不生效，需要服务端部署相应主机密钥并确认客户端兼容
HostKeyAlgorithms ssh-ed25519,ssh-mldsa44-ed25519  # 未来同时允许 Ed25519 和 ML-DSA-44 + Ed25519 混合主机签名
HostKeyAlgorithms ssh-mldsa44-ed25519              # 未来仅允许 ML-DSA-44 + Ed25519 混合主机签名
============================================================
9. SSH 转发与攻击面限制
============================================================
X11Forwarding no                   # 禁止 X11 图形界面转发，减少不必要的功能暴露
AllowTcpForwarding local            # 允许本地 TCP 转发、动态 SOCKS 转发及 Termius Host Chaining，禁止远程 TCP 转发
AllowAgentForwarding no             # 禁止 SSH Agent 转发，避免远程主机借用客户端的密钥认证代理
AllowStreamLocalForwarding no       # 禁止 Unix Domain Socket 转发，减少额外的转发攻击面
PermitTunnel no                     # 禁止创建 TUN/TAP 虚拟网络隧道
GatewayPorts no                     # 禁止远程转发端口绑定到非回环地址，作为额外限制
PermitTTY yes                       # 允许正常分配交互式终端，保留远程 Shell 管理能力
Compression no                      # 禁止 SSH 压缩，减少不必要的处理开销及潜在压缩侧信道风险
UseDNS no                           # 禁止客户端反向 DNS 查询，减少登录延迟及 DNS 依赖
============================================================
10. TCP 与 SSH 会话保活
============================================================
TCPKeepAlive yes                    # 启用 TCP 层 Keepalive，检测底层网络连接是否存活
ClientAliveInterval 60              # 每隔 60 秒发送一次 SSH 加密层存活检测请求
ClientAliveCountMax 3               # 连续三次未收到客户端响应后断开连接，及时清理失效会话
============================================================
11. 日志审计与登录信息
============================================================
SyslogFacility AUTHPRIV             # 将 SSH 认证日志归入私有认证日志类别，便于管理日志访问权限
LogLevel VERBOSE                    # 记录详细 SSH 认证信息，包括公钥指纹，方便追踪异常登录
DebianBanner no                     # 隐藏 Debian 特有的 SSH 版本横幅信息，减少系统信息披露
PrintMotd no                        # 禁止显示系统默认 MOTD 登录消息
PrintLastLog yes                    # 显示上一次登录信息，便于发现异常登录
============================================================
12. SFTP 子系统
============================================================
Subsystem sftp internal-sftp        # 使用 OpenSSH 内部 SFTP 实现，减少对外部 SFTP 服务程序的依赖
============================================================
13. 客户端环境变量
============================================================
AcceptEnv LANG LC_* COLORTERM NO_COLOR  # 仅允许传递语言、区域、终端颜色及颜色显示控制变量
============================================================
EOF
```

12.重启SSH服务
```bash
sshd -t && systemctl reload ssh
```
