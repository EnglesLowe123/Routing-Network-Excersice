# 路由交换实验操作

## 实验 1 IPv4 和 IPv6 编址实验操作教程

## 一、实验准备

在开始实验操作前，需完成环境检查与拓扑搭建，确保硬件、软件及设备连接符合要求：

1. **硬件环境确认**：确保所用 PC 满足处理器（Pentium III 及以上，≥450MHz）、硬盘（≥10GB）、内存（≥128MB）、网络适配器（10/100Mb/s）等配置，操作系统为 Windows 98 及以上版本。

2. **软件环境安装**：安装并启动 Cisco TFTP Server 软件、Packet Tracer 模拟器，准备好初始配置说明文档与 Windows 系统安装光盘，同时确认 Windows 自带的超级终端工具可正常使用。

3. 拓扑搭建

   ：在 Packet Tracer 中按照实验要求添加设备，包括路由器 R1、Central，交换机 S1、S2、S3，以及 PC（Staff、Sales、IT）和 Web 服务器，按如下要求完成设备连接：

   - R1 的 S0/0/1 接口与 Central 的 S0/0/1 接口相连
   - R1 的 G0/0、G0/1、G0/2 接口分别与 S1、S2、S3 相连
   - S1、S2、S3 分别与 Staff、Sales、IT PC 相连
   - Central 的 S0/0/0 接口与 Web 服务器相连

## 二、IPv4 子网划分（基于 192.168.0.0/24）

根据各部门主机需求，需先完成子网划分，确保每个子网满足主机数量要求，同时预留 Guest 子网：

1. 需求分析

   - Staff：100 台主机，需子网掩码支持至少 102 个可用 IP（2^7 - 2 = 126），子网掩码取 255.255.255.128（/25）

   - Sales：50 台主机，需子网掩码支持至少 52 个可用 IP（2^6 - 2 = 62），子网掩码取 255.255.255.192（/26）

   - IT：25 台主机，需子网掩码支持至少 27 个可用 IP（2^5 - 2 = 30），子网掩码取 255.255.255.224（/27）

   - Guest（预留）：25 台主机，子网掩码同 IT，取 255.255.255.224（/27）

   - **子网划分结果**
     | 部门 | 子网网络地址 | 子网掩码 | 可用 IP 范围 | 广播地址 | 默认网关（R1 对应接口 IP） |
     | ---- | ---- | ---- | ---- | ---- | ---- |
     | Staff | 192.168.0.0/25 | 255.255.255.128 | 192.168.0.1 - 192.168.0.126<br />**#可以192.168.0.8** | 192.168.0.127 | 192.168.0.1（R1 的 G0/0） |
     | Sales | 192.168.0.128/26 | 255.255.255.192 | 192.168.0.129 - 192.168.0.190  <br />**#可以192.168.0.130** | 192.168.0.191 | 192.168.0.129（R1 的 G0/1） |
     | IT | 192.168.0.192/27 | 255.255.255.224 | 192.168.0.193 - 192.168.0.222<br />**#可以192.168.0.196** | 192.168.0.223 | 192.168.0.193（R1 的 G0/2） |
     | Guest（预留） | 192.168.0.224/27 | 255.255.255.224 | 192.168.0.225 - 192.168.0.254 | 192.168.0.255 | - |

## 三、PC 配置（Staff、Sales、IT）

分别对三台 PC 进行 IPv4 和 IPv6 地址配置，确保网络参数正确：

### （一）Staff PC 配置

1. 右键点击 Staff PC，选择 “Desktop”→“IP Configuration”。

2. IPv4 配置

   - IP Address：输入 192.168.0.8（在 Staff 子网可用 IP 范围内，避开网关 192.168.0.1）
   - Subnet Mask：255.255.255.128
   - Default Gateway：192.168.0.1（R1 的 G0/0 接口 IP）
   
3. IPv6 配置（直接复制题目给的）

   - IPv6 Address：2001:db8:acad::2/64（按 Addressing Table 要求）
   - Link-Local Address：fe80::2
   - Default Gateway：fe80::1（R1 的 G0/0 接口链路本地地址）
   
4. 点击 “Save” 保存配置。

### （二）Sales PC 配置

1. 右键点击 Sales PC，选择 “Desktop”→“IP Configuration”。

2. IPv4 配置

   - IP Address：192.168.0.130（在 Sales 子网可用 IP 范围内，避开网关 192.168.0.129）
   - Subnet Mask：255.255.255.192
   - Default Gateway：192.168.0.129（R1 的 G0/1 接口 IP）
   
3. IPv6 配置（直接复制题目给的）

   - IPv6 Address：2001:db8:acad:1::2/64（按 Addressing Table 要求）
   - Link-Local Address：fe80::2
   - Default Gateway：fe80::1（R1 的 G0/1 接口链路本地地址）
   
4. 点击 “Save” 保存配置。

### （三）IT PC 配置

1. 右键点击 IT PC，选择 “Desktop”→“IP Configuration”。

2. IPv4 配置

   - IP Address：192.168.0.196（在 IT 子网可用 IP 范围内，避开网关 192.168.0.193）
   - Subnet Mask：255.255.255.224
   - Default Gateway：192.168.0.193（R1 的 G0/2 接口 IP）
   
3. IPv6 配置（直接复制题目给的）

   - IPv6 Address：2001:db8:acad:2::2/64（按 Addressing Table 要求）
   - Link-Local Address：fe80::2
   - Default Gateway：fe80::1（R1 的 G0/2 接口链路本地地址）
   
4. 点击 “Save” 保存配置。

## 四、路由器 R1 配置（通过 Console 口或 SSH）

### （一）基础配置（进入全局配置模式）

1. 输入以下命令完成基础配置R1：

```plaintext
// 进入特权模式
enable
// 进入全局配置模式
configure terminal
// 设置设备名为R1
hostname R1
// 禁用DNS查找（避免输入错误命令时触发DNS查询）
no ip domain-lookup
// 设置加密的特权模式密码（Ciscoenpa55）
enable secret Ciscoenpa55
// 配置Console口密码（Ciscoconpa55）并启用登录
line console 0
password Ciscoconpa55
login
// 设置密码最小长度为10字符
security passwords min-length 10
// 退出Console口配置模式
exit
// 加密所有明文密码
service password-encryption
// 创建警告横幅（禁止未授权访问）
banner motd #Unauthorized access is prohibited!#
// 退出全局配置模式，保存配置
exit
write memory （或copy running-config startup-config）
```

### （二）接口 IP 配置（IPv4 与 IPv6）

1. 进入全局配置模式，依次配置 R1 的 G0/0、G0/1、G0/2、S0/0/1 接口：

   ```plaintext
   configure terminal
   // 配置G0/0接口（连接Staff子网）
   interface GigabitEthernet0/0
   // 启用接口
   no shutdown
   // 配置IPv4地址（Staff子网网关）
   ip address 192.168.0.1 255.255.255.128
   // 配置IPv6地址（按Addressing Table）
   ipv6 address 2001:db8:acad::1/64
   ipv6 address fe80::1 link-local
   // 退出接口配置模式
   exit
   
   // 配置G0/1接口（连接Sales子网）
   interface GigabitEthernet0/1
   no shutdown
   ip address 192.168.0.129 255.255.255.192
   ipv6 address 2001:db8:acad:1::1/64
   ipv6 address fe80::1 link-local
   exit
   
   // 配置G0/2接口（连接IT子网）
   interface GigabitEthernet0/2
   no shutdown
   ip address 192.168.0.193 255.255.255.224
   ipv6 address 2001:db8:acad:2::1/64
   ipv6 address fe80::1 link-local
   exit
   
   // 配置S0/0/1接口（连接Central）
   interface Serial0/0/1
   no shutdown
   ip address 172.16.1.2 255.255.255.252（/30）
   ipv6 address 2001:db8:2::1/64
   ipv6 address fe80::1 link-local
   exit
   ```

### （三）SSH 配置（远程访问）

1. 在全局配置模式下，输入以下命令配置 SSH：

   ```plaintext
   // 设置域名
   ip domain-name CCNA-lab.com
   // 生成1024位RSA密钥
   crypto key generate rsa
   #弹出modules=几，输入1024
   // 创建本地用户Admin1，权限等级15，加密密码Admin1pa55
   username Admin1 privilege 15 secret Admin1pa55
   // 配置VTY线路（0-15），支持SSH访问
   line vty 0 15
   // 仅允许SSH连接
   transport input ssh
   // 使用本地用户数据库认证
   login local
   // 设置会话5分钟无操作自动登出
   exec-timeout 5 0
   // 配置4次登录失败后，锁定3分钟
   login block-for 180 attempts 4 within 120
   exit
   // 保存配置
   exit
   write memory
   ```

## 五、交换机 S1、S2、S3 配置

以 S1 为例（S2、S3 配置步骤相同，仅 IP 地址需对应各自子网）：

1. 输入以下命令完成配置S1：

```plaintext
enable
configure terminal
// 设置设备名为S1
hostname S1
// 禁用DNS查找
no ip domain-lookup
// 配置SVI接口（VLAN 1）的IPv4地址（Staff子网，避开网关）
interface Vlan1
ip address 192.168.0.3 255.255.255.128
// 设置默认网关（R1的G0/0接口IP）
ip default-gateway 192.168.0.1
// 启用SVI接口
no shutdown
exit
// 配置特权模式密码（Ciscoenpa55）
enable secret Ciscoenpa55
// 配置Console口密码（Ciscoconpa55）并启用登录
line console 0
password Ciscoconpa55
login
exec-timeout 5 0
exit
// 加密所有明文密码
service password-encryption
// 保存配置
exit
write memory
```

1. S2 配置：hostname S2，SVI 接口 IP 设为 192.168.0.131 255.255.255.192，默认网关 192.168.0.129。
2. S3 配置：hostname S3，SVI 接口 IP 设为 192.168.0.195 255.255.255.224，默认网关 192.168.0.193。

## 六、连通性测试

完成所有配置后，需验证网络连通性，确保 PC 能访问 Web 服务器及互相通信：

1. PC 间 ping 测试

   - 在 Staff PC 的 “Command Prompt” 中，输入`ping 192.168.0.130`（Sales PC 的 IPv4 地址）和`ping 2001:db8:acad:1::2`（Sales PC 的 IPv6 地址），查看是否能成功通信。
   - 同理，在 Sales PC ping IT PC（192.168.0.194、2001:db8:acad:2::2），IT PC ping Staff PC，确认所有 PC 间 IPv4 和 IPv6 通信正常。
2. Web 服务器访问测试

   - 在 Staff、Sales、IT PC 的 “Desktop” 中打开 “Web Browser”，分别输入`http://www.cisco.pka`和`http://www.cisco6.pka`，查看是否能正常打开网页（Web 服务器 IPv4：64.100.0.3/29，IPv6：2001:db8:cafe::3/64，默认网关 64.100.0.1、fe80::1）。