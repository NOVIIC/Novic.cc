---
title: ' Easytier 配置远程组网和 ACL 访问控制'
description: '使用 Eazytier 组建虚拟局域网并控制成员权限'
pubDate: 2026-10-26
updatedDate: 2026-11-4
tags: ['Web', '小工具']
---

## 虚拟局域网是对的

最近整了台新的国内服务器，注意到可以用来远程组网，这样的好处包括但不限于：

- 可以让自己不在物理局域网的多台设备便携互访
- 在服务器整一些 24 小时在线的服务，可以不对公网开放，而是在虚拟局域网内访问，就不用操心鉴权了
- 可以方便稳定地跟朋友远程玩 MC 等局域网游戏以及一些基于 p2p 打洞的游戏

### Easytier

我之前使用的是 vnt ，但这次发现这个 Easytier ，有若干优势

首先它是 p2p 打洞似乎成功率更高，协议和打洞策略更多样

而且它还支持 ACL 访问控制，这样如果我拉很多人加入组网，可以限制每个人只能访问自己的设备（而且 Easytier 的组网是去中心化的，不存在绝对的管理员，可以保证每个人设备的权限都在他自己手里）

而且而且它还支持签发临时凭证，比如我要临时拉个人来联机，就可以只给 ta 签发一个有效期仅一天的凭证

## 配置文件模板

Easytier 的官方文档感觉写得不那么好上手，每个功能一个页面，但没有一个系统总览的流程。

所以我在这里直接列一个完整的基本配置流程出来

注意 Easytier 是有命令行版本和图形界面版本，这里使用的是命令行版本

下载完压缩包后会发现里面有 `easytier-core` 、 `easytier-cli` 、 `easytier-web` 和 `easytier-web-embed`

web 的那俩是 web 控制台，不需要。下面只会用到 core 和 cli 。

### 基本配置

Easytier 的功能核心是 core ，我们要做的是启动 `easytier-core` ，并把配置传给它

配置可以直接通过传参传给它 `./easytier-core -d --network-name abc --network-secret abc ......`  
也可以通过配置文件传递 `./easytier-core -c ./config.toml`  
还可以混合使用，冲突时命令行参数会覆盖配置文件的设置

那么具体支持哪些配置项呢？  
通过 `./easytier-core --help` 可以看到所有支持的命令行参数设置  
而 core 在启动后，会在日志开头输出当前配置的 toml 格式  
所以如果你不知道配置文件该怎么写，可以先通过传参的方式启动 core ，然后就可以在日志开头直接得到整个配置的 toml 格式，复制到配置文件里即可

下面给出一个基本的配置文件以及解释：

```toml
hostname = ""
dhcp = true
listeners = [
    "tcp://0.0.0.0:1123",
    "udp://0.0.0.0:1123",
    "quic://0.0.0.0:1123",
]

[network_identity]
network_name = ""
network_secret = ""

[[peer]]
uri = "tcp://xxx"

[[peer]]
uri = "udp://xxx"

[secure_mode]
enabled = true

[flags]
data_compress_algo = "Zstd"
enable_udp_broadcast_relay = true
latency_first = true
lazy_p2p = true
private_mode = true
```

`hostname` : 该设备在网络中的主机名，非必填项，可以留空或者不写，会使用设备默认的名字

`dhcp` : 自动分配该设备在网络中的 ipv4 地址。如果你想要固定此设备的 ipv4 地址，则去掉此行设置，改为 `ipv4 = "xxxx"` 。  
对于网络中的第一台设备（比如一台24小时在线的服务器），可以固定 ipv4 地址 [^为什么要固定地址]  
非24小时在线的设备如果要固定地址，建议设置一个高位的地址避免出现地址冲突问题 [^为什么要高位地址]

[^为什么要固定地址]:
    第一台设备使用固定地址的好处是你可以自定义该网络使用的网段（ Easytier 只支持 /24 ）  
    Easytier 默认使用 `10.126.126.0/24` 网段  
    但你如果设置了固定地址， Easytier 就会自动使用对应的网段  
    比如你设置为 `10.6.4.100` ，那么这个网络的 ip 范围就会是 `10.6.4.0/24` ，即 `10.6.4.1 - 10.6.4.255`

[^为什么要高位地址]:
    Easytier 分配 ip 的逻辑是自低向高分配未被占用的 ip  
    假如 A 设备设置了 `.1` ip ，那么当 A 设备下线时， `.1` ip 就回到了未被占用状态。接着设置了 `dhcp` 的 B 设备加入，就会自低向高自动分配 `.1` ip给它。这时如果 A 设备再重新上线，就会产生问题，因为 A 要 `.1` ，但 `.1` 已经分配给 B 了。
    而如果 A 设备设置的是 `.200` ip，那么就只有在 `.1` - `.199` 这 199 个 ip 全部都被在线设备占用时，B 设备入网才会产生上面的问题

`listeners` : 在哪些端口监听哪些协议。如果完全不设置此项则会使用默认设置。具体参考 [官方文档](https://easytier.cn/guide/network/decentralized-networking.html#two-nodes)

`[network_identity]` 下的两项: 设置网络名称和网络密钥。所有设备都必须要填这两项并且值相同（除非使用 临时凭证入网 ）

`[[peer]]` : 设置启动时连接到的节点。选择任意一个有公网的节点即可。能连接到一个网内设备后便能传递信息去连接其它网内设备  
可以设置多个节点，配置多个 peer 块即可，上面给出了示例。  
如果你没有公网服务器，可以选择利用别人提供的共享节点组网，具体 [参考官方文档](https://easytier.cn/guide/network/quick-networking.html#%E5%88%A9%E7%94%A8%E5%85%B1%E4%BA%AB%E8%8A%82%E7%82%B9%E7%BB%84%E7%BD%91)

`[secure_mode]` : 开启端到端加密、更安全的握手与密钥管理之类的

`data_compress_algo` : 数据压缩。默认为不开启

`enable_udp_broadcast_relay` : UDP 广播转发（如 MC 的局域网发现）

`latency_first` : 把连接线路选择策略从 最少中继 改为 最低延迟优先

`lazy_p2p` : 只有在与某节点开始有实际流量往来时才尝试 p2p 打洞

`private_mode` : 开启后此节点不能作为共享节点来帮助其它网络通信

### ACL 权限控制

模板，追加在上面的配置文件之后即可

详细信息参考 [官方文档](https://easytier.cn/guide/config/acl.html)

```toml
[acl.acl_v1.group]
members = ["g1", "g2"]

[[acl.acl_v1.group.declares]]
group_name = "g1"
group_secret = ""

[[acl.acl_v1.group.declares]]
group_name = "g2"
group_secret = ""

[[acl.acl_v1.chains]]
name = "inbound_whitelist"
chain_type = 1                 # 入站
enabled = true
default_action = 2             # 默认拒绝

[[acl.acl_v1.chains.rules]]
name = "allow-ping-v4"
description = "所有人可 ping (ICMP)"
priority = 100
action = 1
protocol = 3                   # ICMP
enabled = true
# source_groups 留空 = 不限来源

[[acl.acl_v1.chains.rules]]
name = "allow-g1"
description = "g1 组完全访问"
priority = 200
action = 1
protocol = 5                   # Any，全部协议
source_groups = ["g1"]
enabled = true
stateful = true
```

### 分发临时凭证

见 [官方文档](https://easytier.cn/guide/network/secure-mode.html#%E5%9C%BA%E6%99%AF%E4%B8%89-%E7%BB%99%E4%B8%B4%E6%97%B6%E8%AE%BE%E5%A4%87%E5%8F%91%E6%94%BE%E5%85%A5%E7%BD%91%E5%87%AD%E6%8D%AE)

## 安装为系统服务

见 [官方文档](https://easytier.cn/guide/network/oneclick-install-as-service.html)
