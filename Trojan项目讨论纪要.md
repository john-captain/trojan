# Trojan 项目讨论纪要

> 2026-06-11，针对美国 / 香港两台 Trojan VPN 服务器的诊断、优化和后续规划。

---

## 一、诊断过程

### 1.1 美国服务器 (47.77.231.153)

| 问题 | 严重度 | 根因 | 修复方式 | 状态 |
|------|--------|------|---------|------|
| TCP 缓冲区 208KB | 严重 | 内核默认值，不适用于 148ms 高延迟链路 | `sysctl` 改为 16MB | ✅ 已修复 |
| 未启用 BBR | 严重 | 内核默认 cubic，跨洋链路性能差 | 加载 `tcp_bbr` + `fq` qdisc | ✅ 已修复 |
| TCP Fast Open 未开 | 中等 | Trojan config 未启用 | 内核 `tcp_fastopen=3` + config 改为 `true` | ✅ 已修复 |
| Trojan `log_level=1` | 低 | 每条连接记录 3-4 条 INFO 日志 | 改为 `log_level=2` (WARNING) | ✅ 已修复 |
| journal 日志无限制 | 低 | 累积 1.9 GB | 限制 100MB / 7 天保留 | ✅ 已修复 |
| 无 Swap | 中等 | 701 MB 内存，无 swap 兜底 | 未处理 | ⬜ 待处理 |
| 晚高峰丢包 60% | 网络层 | 电信国际出口拥堵，非服务器问题 | 无法修复 | ⬜ 需换方案 |

### 1.2 香港服务器 (43.100.120.61)

| 问题 | 严重度 | 根因 | 修复方式 | 状态 |
|------|--------|------|---------|------|
| journal 日志 3.0 GB | 中等 | Trojan `log_level=1` + 香港用户活跃 | 改为 `log_level=2` + 清理 + 限制 | ✅ 已修复 |
| vvvvv.ihuihao.cn 旧证书 | 低 | 废弃域名残留 | 删除证书 | ✅ 已修复 |
| TCP/BBR 优化 | 不需要 | 2.5ms 延迟，BDP 上限 678 Mbps 远超带宽 | 不处理 | — |

### 1.3 为什么香港快、美国慢？

```
香港 → 中国: 2.5ms RTT, BDP(212KB/0.0025s) = 678 Mbps  ← 不卡
美国 → 中国: 148ms RTT, BDP(212KB/0.148s)  = 11 Mbps   ← 卡的根本
```

BDP (Bandwidth-Delay Product) 决定了 148ms 链路上 TCP 缓冲区的吞吐上限。优化后提到 16MB，BDP 变为 866 Mbps，单连接瓶颈已消除。

---

## 二、网络诊断发现

### 2.1 晚高峰现象

```
正常时段 (13:00):  美国 ping 148ms, 0% 丢包
晚高峰 (17:30):    美国 ping 3000ms, 60% 丢包
                   香港 ping 1500ms, 40% 丢包

服务器反向测中国:   始终 148ms, 0% 丢包  ← 服务器侧正常
```

**结论**：堵塞点不在服务器，在"本地 → 电信国际出口"这一段。晚高峰电信共享国际带宽被挤爆。

### 2.2 本对话是否走代理？

是的。当前 WSL 内的 Anthropic API 调用经过 `127.0.0.1:10808`（Windows 侧 v2rayN）走美国 Trojan 节点出去的。证据：

```bash
$ curl -w "remote:%{remote_ip}" https://api.anthropic.com
remote:127.0.0.1   # 走了本地代理
```

所以每次我和你对话，你的数据都走的是那个美国梯子。

---

## 三、升级方案分析

### 3.1 项目架构

`john-captain/trojan` 由两层组成：

```
管理工具 (Go, v2.15.8, 2026-01 发布)
  ├── Web 管理面板 (Gin)
  ├── 用户管理 (MySQL via Docker)  
  ├── 证书管理 (acme.sh)
  ├── CLI 命令 (trojan add/del/restart/...)
  └── 代理内核 (嵌入安装脚本下载)
        ├── trojan-gfw/trojan (C++, TYPE=0)  ← 当前使用
        └── p4gefau1t/trojan-go (Go, TYPE=1) ← 内置支持，可一键切换
```

管理工具通过 `trojan-install.sh` 从 GitHub Release 自动下载内核二进制。

### 3.2 方案 A：切 Trojan-Go（最安全）

**优点**：
- 管理工具已内置支持（`切换为trojan-go` 菜单选项）
- 同一套 config.json，MySQL 数据库不变，用户不受影响
- 支持 Mux 多路复用，减少重复 TLS 握手

**Mux 效果**：
```
当前 Trojan:  每个请求新建 TLS → 148ms × 3 次握手 = 450ms/请求
Trojan-Go Mux: 首次建 1 条 TLS 隧道 → 后续请求复用，0 握手开销
```

50 个并发请求，省 50 × 450ms ≈ 22 秒总等待时间。

**局限性**：
- 管理工具不暴露 Mux/WebSocket 配置，需手动编辑 config.json
- 不解决晚高峰电信丢包问题（同一条物理链路）

### 3.3 方案 B：Cloudflare CDN 中转（效果最好，免费）

在 Trojan-Go 开启 WebSocket 传输，域名 DNS 挂到 Cloudflare。流量路径变为：

```
你(电信) → Cloudflare边缘节点 → Cloudflare骨干网 → 美国服务器
                   ↑                                    ↑
            偷偷走 Cloudflare 专线             不走电信国际拥堵出口
```

**好处**：
- 绕过电信晚高峰拥堵（Cloudflare 有中国优化线路）
- 隐藏服务器真实 IP
- 免费
- 用户端不需要改任何东西

**代价**：
- 域名 DNS 需迁到 Cloudflare
- 服务器要开 WebSocket + Cloudflare 回源配置
- 额外 10-20ms 延迟（CDN 跳转开销）

### 3.4 方案 C：换代理内核（效果最好，但改动大）

将底层 Trojan 换成 Xray-core (VLESS + Reality)。需要：
- 重写管理工具的代理层集成
- 迁移用户数据
- 所有客户端重新配置

**评估**：工作量大，不推荐在现有项目上改。不如另起一个新项目。

---

## 四、关于"专线"

### 4.1 专线（IPLC/IEPL）是真实存在的

你同事说的专线，指 **国际私人专线 (IPLC - International Private Leased Circuit)**：

| 类型 | 共享带宽 | 晚高峰 | 延迟(国内→美) | 价格 | 适用 |
|------|---------|--------|-------------|------|------|
| **家宽直连** | 是 | 炸 | 150-300ms | 免费 | 日常 |
| **阿里云 ECS** | 否(自用) | 略慢 | 148ms | $5/月 | 你现在的 |
| **IPLC 专线** | 否(独占) | 不炸 | 120-130ms | $100-500/月 | 企业/发烧友 |
| **CN2 GIA** | 部分共享 | 略慢 | 130-150ms | $20-50/月 | 进阶用户 |

专线的核心优势：
- **不经过 GFW**，不被 QoS
- **独占带宽**，晚高峰也满速
- 延迟更低、更稳定

很多机场（VPN 服务商）会租 IPLC 线路，所以他们的用户感觉"很快"。这不是魔法，是钱。

---

## 五、替代 v2rayN 的客户端

### 5.1 更简单的 Windows 客户端

| 软件 | 协议支持 | 操作复杂度 | TUN 模式 | 规则管理 | 推荐 |
|------|---------|-----------|---------|---------|------|
| **Clash Verge Rev** | SS/Vmess/Trojan/Socks | ⭐ 简单 | 一键 | 可视化 | ✅ 最推荐 |
| **FlClash** | 同上 | ⭐ 简单 | 一键 | 可视化 | ✅ 备选 |
| **v2rayN** | 同上 | ⭐⭐⭐ 复杂 | 需配置 | 多层菜单 | 你现在的 |
| **NekoRay** | 同上 | ⭐⭐ 中等 | 一键 | 可视化 | 可选 |

**Clash Verge Rev** 的优势：
- TUN 模式：开关按钮，点一下就开
- 规则管理：代理/直连列表可视化编辑，搜域名直接添加
- 单域名/IP 移入/移出代理：右键 → 添加到规则，10 秒搞定
- 订阅管理：支持机场订阅链接

### 5.2 Clash Verge Rev 下载

- GitHub: `https://github.com/clash-verge-rev/clash-verge-rev/releases`
- 下载 `Clash.Verge_xxx_x64-setup.exe`
- 安装后导入你的 Trojan 节点：

```yaml
proxies:
  - name: "美国"
    type: trojan
    server: america.yoyogohome.com
    port: 443
    password: zhangjian
    sni: america.yoyogohome.com
  - name: "香港"
    type: trojan
    server: hongkong.yoyogohome.com
    port: 443
    password: zhangjian
    sni: hongkong.yoyogohome.com
```

---

## 六、待办事项

| 优先级 | 事项 | 关联方案 |
|--------|------|---------|
| P0 | 美国加 512MB swap | 系统优化 |
| P1 | 试切 Trojan-Go | 方案 A |
| P1 | 试 Clash Verge Rev | 替代 v2rayN |
| P2 | Cloudflare CDN 方案调研 | 方案 B |
| P2 | install.sh 增加 optimize_system() | 自动化部署 |