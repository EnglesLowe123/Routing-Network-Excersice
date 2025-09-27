# 实验3 VLAN综合配置

------

# 1. 在 S1（交换机）上按 CLI 配置 VLAN、端口、SVI、trunk、默认网关、关闭未用端口

在 S1 的 CLI 执行（逐行复制）：

```
S1> enable
S1# configure terminal

! --- 创建并命名 VLAN（名称要**精确**与表一致）
vlan 10
 name Faculty/Staff
exit
vlan 20
 name Students
exit
vlan 30
 name Guest(Default)
exit
vlan 88
 name Native
exit
vlan 99
 name Management
exit

! --- 配置管理 SVI (VLAN 99)
interface vlan 99
 ip address 172.17.99.10 255.255.255.0
 no shutdown
exit

! --- 设置默认网关（switch 的管理网关）
ip default-gateway 172.17.99.1

! --- 把端口分配为 access VLAN（按题表）
interface range fastEthernet0/11 - 17
 switchport mode access
 switchport access vlan 10
 description Faculty/Staff_Ports
 no shutdown
exit

interface range fastEthernet0/18 - 24
 switchport mode access
 switchport access vlan 20
 description Students_Ports
 no shutdown
exit

interface range fastEthernet0/6 - 10
 switchport mode access
 switchport access vlan 30
 description Guest_Ports
 no shutdown
exit

! --- 配 trunk 到 Router (G0/1)
interface gigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 88
 switchport trunk allowed vlan 10,20,30,88,99
 no shutdown
exit

! --- 关闭未分配的端口（示例：假设 switch 是 24-port，则关 1-5）
interface range fastEthernet0/1 - 5
 shutdown
exit

//关掉所有没用的接口
conf t
int range fa0/1-5
shut

int g0/2
shut

! --- 保存配置
end
write memory

```

------

# 2. 在 R1（路由器）上配置 router-on-a-stick（subinterfaces）并配置 G0/0

在 R1 CLI 执行：

```
R1> enable
R1# configure terminal

! --- 物理链路到上游/Server 的接口（如果拓扑里有上游设备）
interface gigabitEthernet0/0
 ip address 172.17.25.2 255.255.255.252
 no shutdown
exit

! --- 父接口 G0/1 保持 no ip address，并启动
interface gigabitEthernet0/1
 no ip address
 no shutdown
exit

! --- 为每个 VLAN 创建 subinterface，并分配 IP（与题表一致）
interface gigabitEthernet0/1.10
 encapsulation dot1q 10
 ip address 172.17.10.1 255.255.255.0
 exit

interface gigabitEthernet0/1.20
 encapsulation dot1q 20
 ip address 172.17.20.1 255.255.255.0
 exit

interface gigabitEthernet0/1.30
 encapsulation dot1q 30
 ip address 172.17.30.1 255.255.255.0
 exit

! --- native VLAN 88：加上 "native"
interface gigabitEthernet0/1.88
 encapsulation dot1q 88 native
 ip address 172.17.88.1 255.255.255.0
 exit

interface gigabitEthernet0/1.99
 encapsulation dot1q 99
 ip address 172.17.99.1 255.255.255.0
 exit

write
end
```

**注意：**

- `encapsulation dot1q 88 native` 指定 88 为 trunk 的 native VLAN（与 S1 的 `switchport trunk native vlan 88` 配对）。
- `ip route` 那行是针对 Server 在另一个网段/上游路由的情况（题中 Server 在 172.17.50.0/24）；如果 Server 直接连到 R1 的某个接口/交换机，请根据实际拓扑调整或不加该静态路由。
- 如果你在 Packet Tracer 的拓扑中没有 172.17.25.1 的设备，上游连通会失败；这时可以把 Server 放在 R1 的一个子网中（但题表给了 172.17.50.254，建议在上游设备上配置回程路由到 172.17.25.2）。

------

# 3. 在 PC 与 Server 上设置 IP（Packet Tracer GUI）

在每台 PC / Server 的桌面 → IP Configuration：

- **PC1**:
  - IP Address: `172.17.10.21`
  - Subnet Mask: `255.255.255.0`
  - Default Gateway: `172.17.10.1`
- **PC2**:
  - IP Address: `172.17.20.22`
  - Subnet Mask: `255.255.255.0`
  - Default Gateway: `172.17.20.1`
- **PC3**:
  - IP Address: `172.17.30.23`
  - Subnet Mask: `255.255.255.0`
  - Default Gateway: `172.17.30.1`
- **Server**:
  - IP Address: `172.17.50.254`
  - Subnet Mask: `255.255.255.0`
  - Default Gateway: `172.17.50.1`

> 注意：Server 的网关 `172.17.50.1` 必须在拓扑上存在（通常是上游路由器）。如果 Server 与 R1 直接连接到同一设备且你希望 R1 与 Server 直接互通，你可以：
>
> - 把 Server 的网关改成 R1 的某个地址（不推荐改变题目地址），或
> - 在上游设备上配置回程路由把 `172.17.10.0/24`, `172.17.20.0/24`, `172.17.30.0/24`, `172.17.99.0/24` 指向 `172.17.25.2`（R1）。

------

# 4. 验证（show / ping）

**在 S1 上查看：**

```
show vlan brief
show ip interface brief
show interfaces trunk
show running-config
```

**在 R1 上查看：**

```
show ip interface brief
show ip route
show running-config interface gigabitEthernet0/1
show running-config | section interface GigabitEthernet0/1
```

**在 Packet Tracer 中用 PC 的 Command Prompt 验证连通性：**

- 从 **PC1**：
  - `ping 172.17.10.1` （默认网关）
  - `ping 172.17.20.22` （PC2）
  - `ping 172.17.30.23` （PC3）
  - `ping 172.17.99.10` （S1 管理 IP）
  - `ping 172.17.50.254` （Server） —— 如果失败，请看下述排错项
- 从 **R1**：
  - `ping 172.17.10.21`（PC1）
  - `ping 172.17.99.10`（S1 管理）
  - `ping 172.17.50.254`（Server） —— 若失败，检查 R1 到上游的静态路由 / next-hop。

------

# 5. 常见故障及排查顺序（若 ping 失败，按下面逐项检查）

1. **trunk 没起来 / native VLAN 不匹配**：在 S1 上 `show interfaces trunk`，在 R1 上确认 `G0/1` 子接口存在并 `ip address` 已配置。native 必须在两端一致（88）。
2. **SVI（interface vlan 99）状态**：`show ip interface brief` 在 S1 上看 `Vlan99` 是否 up/up；若是 down，确认 trunk 是否允许 VLAN99，或至少有该 VLAN 的物理端口 up。
3. **交换机端口分配错误**：核对 `show vlan brief`，确认 Fa0/11-17 在 VLAN10，Fa0/18-24 在 VLAN20，Fa0/6-10 在 VLAN30。
4. **父接口 G0/1 有 IP**：确保 `interface g0/1` 没有 IP（subinterfaces 才有 IP），并且 `no shutdown`。
5. **上游路由 / Server 回程路由**：Server 在 172.17.50.0/24，R1 需能到达该网段（R1 上可加 `ip route 172.17.50.0 255.255.255.0 172.17.25.1`），并且 Server 所在的上游路由器要有到 172.17.10.0/20/30/99 的回程路由指向 R1（172.17.25.2）。
6. **ACL 或 防火墙**：检查是否无意配置了 ACL 在 router 或 server 上阻挡 ICMP。
7. **保存配置**：`write memory` 后重启确认配置被保存。

------

# 6. 结尾小贴士（一步到位 checklist）

-  S1 已创建 10/20/30/88/99 且名称精确（Faculty/Staff, Students, Guest(Default), Native, Management）
-  S1 `interface vlan 99` IP = `172.17.99.10/24` 且 `ip default-gateway 172.17.99.1`
-  S1 Fa0/11-17 → VLAN10（access），Fa0/18-24 → VLAN20，Fa0/6-10 → VLAN30
-  S1 G0/1 = trunk，native VLAN 88，允许 VLAN 10,20,30,88,99
-  R1 G0/1.x 子接口：.10/.20/.30/.88(native)/.99 的 IP 与表一致；G0/0 = `172.17.25.2/30`
-  PC 的 IP 与默认网关按表填写；Server IP 与 Gateway 按表填写（并确保上游路由存在回程）
-  保存配置 `write memory` 并做 ping 验证

------

如果你愿意，我可以把上面的 **CLI 命令** 做成一个按步骤可以直接复制粘贴的“脚本版”（按设备分块）以便你在 Packet Tracer 里逐段粘贴执行；或者你把当前拓扑（截图或描述 R1 G0/0 另一端连到哪）贴出来，我可以根据你实际的连线把 `ip route` 的 next-hop 写得完全准确。你想要哪个？