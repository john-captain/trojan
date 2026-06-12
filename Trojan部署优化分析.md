# Trojan 部署优化分析

> 基于 2026-06-11 美国、香港两台服务器实测诊断 + `john-captain/trojan` install.sh 代码审查。

---

## 一、诊断环境

### 美国服务器 (yy-vpn-america)

| 项目 | 值 |
|------|-----|
| 服务器 | 47.77.231.153 (阿里云 美国) |
| 实例类型 | `ecs.e-c2m1.large` (经济型 e 实例，2 vCPU，701 MB 内存) |
| 系统 | Debian 12, Linux 6.1.0-33 |
| 部署方式 | `source <(curl -sL https://raw.githubusercontent.com/john-captain/trojan/master/install.sh)` |
| 部署代码仓库 | `https://github.com/john-captain/trojan` |

### 香港服务器 (yy-vpn-hongkong)

| 项目 | 值 |
|------|-----|
| 服务器 | 43.100.120.61 (阿里云 香港) |
| 实例类型 | `ecs.e-c2m1.large` (经济型 e 实例，2 vCPU，926 MB 内存) |
| 系统 | Debian 11, Linux 5.10.0-15 |
| 部署方式 | 同美国，`install.sh` 一键部署 |

---

## 二、发现的问题（美国服务器实测）

### 问题 1：TCP 缓冲区太小 [严重]

```
当前值：
  net.core.rmem_max = 212992   (208 KB)
  net.core.wmem_max = 212992   (208 KB)

期望值（VPN 服务器）：
  net.core.rmem_max >= 16777216   (16 MB)
  net.core.wmem_max >= 16777216   (16 MB)
```

**影响分析**：

中国 -> 美国链路 RTT = 154ms。TCP 吞吐量上限受 BDP (Bandwidth-Delay Product) 约束：

```
当前：BDP = 212,992 / 0.154 = 1.38 MB/s ≈ 11 Mbps   <- 单连接理论极限
优化后：BDP = 16,777,216 / 0.154 = 108 MB/s ≈ 866 Mbps   <- 不再成为瓶颈
```

加上 cubic 拥塞控制和实际丢包，当前单连接实际吞吐仅 **1-3 Mbps**，这是用户感知"很慢"的**主要根因**。

**验证数据**：服务器到美国 CDN 单连接测速 -> 30 Mbps（说明服务器自身带宽正常），但单连接小文件并发均卡在 ~410 KB/s（~3.3 Mbps），证实瓶颈在 TCP 参数。

---

### 问题 2：未启用 BBR 拥塞控制 [严重]

```
当前：net.ipv4.tcp_congestion_control = cubic
可用：tcp_bbr 模块存在但未加载
```

**影响分析**：

- cubic 在丢包时会大幅降速（削半窗），跨太平洋链路即使丢包率低，微波干扰/队列溢出也会触发降速
- BBR 基于带宽和 RTT 建模，不为丢包而降速，高 BDP 链路上吞吐提升 **30%-50%+**
- BBR 需要配合 `fq` (Fair Queuing) qdisc 使用

**内核版本 6.1 已内置 BBR**，只需 modprobe + sysctl 即可启用，不需要编译内核。

---

### 问题 3：无 Swap，内存仅 701 MB [中等]

```
总内存：701 MB，已用 613 MB，可用 88 MB
Swap：无
```

**影响分析**：

- Trojan 进程占用 119 MB，MySQL (Docker) 占用 101 MB，Docker 占用 50 MB，阿里云盾占用 24 MB -> 合计约 294 MB
- 剩余 ~100 MB 中，内核网络缓冲/文件缓存需要内存，不足时无法有效缓冲 TCP 窗口，丢包上升
- **0 swap** -> 一旦内存耗尽，OOM Killer 会随机杀进程（可能杀死 Trojan 或 MySQL）
- 512 MB swap 文件即可解决问题，对磁盘影响极小（此服务器磁盘 I/O 极低）

---

### 问题 4：systemd journal 日志无限制，已累积 2.2 GB [低]

```
/var/log 总大小：2.2 GB
其中 journal 日志：~1.5 GB（50+ 个文件，每个 45-63 MB）
btmp 登录失败记录：246 MB
```

**影响分析**：

- 磁盘仅 30 GB，无限增长的日志会逐步蚕食空间
- journal 保留数月，对 VPN 服务器无必要
- btmp 记录了大量暴力破解尝试

---

## 三、香港服务器诊断

### 3.1 美港核心差异：延迟

| 指标 | 🇺🇸 美国 | 🇭🇰 香港 |
|------|----------|----------|
| → 中国百度 RTT | **154ms** | **2.5ms** |
| → 中国丢包率 | 0% | 0% |
| → 美国 Google RTT | 1.9ms | 2.2ms |
| 带宽 (Cloudflare CDN) | ~500 Mbps | ~952 Mbps |
| 带宽 (OVH 欧洲) | ~34 Mbps | ~22 Mbps |

**香港不需要 TCP 缓冲区优化**：2.5ms 延迟下，即使 `rmem_max=212KB`，BDP 上限也有 678 Mbps，远超服务器带宽。香港速度快的原因就是延迟低。

### 3.2 香港的问题：日志爆炸

```
Trojan log_level: 1 (INFO) ← 每条连接记录 3-4 条日志
每小时日志量: 5,800 条（Trojan 占 90%）
journal 磁盘占用: 3.0 GB（49 天）
/var/log 总计: 3.4 GB
btmp: 94 MB
systemd-journald 内存: 140 MB
```

香港用户比美国活跃，Trojan 的 INFO 级别日志每小时 5000+ 条，49 天吃掉了 3 GB 磁盘。同时 systemd-journald 因索引 3 GB 日志占用 140 MB 内存，比 Trojan 进程本身（134 MB）还大。

### 3.3 已执行修复（2026-06-11）

| 操作 | 修复前 | 修复后 |
|------|--------|--------|
| Trojan `log_level` | 1 (INFO) | **2 (WARNING)** |
| journal 磁盘 | 3.0 GB | **120 MB** |
| 磁盘使用率 | 27% (7.4 GB) | **16% (4.4 GB)** |
| journal 上限 | 无限制 | **100 MB / 7 天** |
| btmp | 94 MB | 已清理 |

命令：

```bash
# 修改日志级别
sed -i 's/"log_level": 1/"log_level": 2/' /usr/local/etc/trojan/config.json
systemctl reload trojan

# 清理旧日志
journalctl --vacuum-time=3d

# 设置上限
cat > /etc/systemd/journald.conf.d/50-trojan.conf <<EOF
[Journal]
SystemMaxUse=100M
MaxRetentionSec=7day
EOF
systemctl restart systemd-journald

# 清理 btmp
> /var/log/btmp && rm -f /var/log/btmp.1
```

---

## 四、install.sh 现存问题

文件路径：`install.sh`（194 行），通过 `curl | bash` 部署。

### 3.1 当前做了什么

| 步骤 | 代码位置 | 内容 |
|------|---------|------|
| 系统检查 | `checkSys()` | 检查 root 权限、x86_64/arm64 架构、apt/dnf/yum 包管理器 |
| 安装依赖 | `installDependent()` | socat、cron、bash-completion、xz-utils |
| 下载安装 | `installTrojan()` | 下载 trojan 管理程序和 trojan-web.service |
| 定时任务 | `setupCron()` | 设置 acme.sh 证书自动续期 |
| 卸载支持 | `removeTrojan()` | 清理 trojan 文件和 docker 容器 |

### 3.2 没做什么（缺失项）

| 缺失项 | 严重程度 | 说明 |
|--------|---------|------|
| TCP 缓冲区调优 | **严重** | 未设置 `rmem_max`/`wmem_max`，使用内核默认 212KB |
| 启用 BBR | **严重** | 未启用 BBR + fq，使用 cubic |
| 交换空间 | 中等 | 小内存机器不加 swap |
| journal 日志限制 | 低 | 未配置日志保留策略 |
| docker 安装 | 低 | 依赖 trojan 程序自身的 Docker 检测逻辑 |
| 防火墙配置 | 低 | 未自动开放 443/80 端口（可能由云安全组处理） |

---

## 五、修改方案

### 4.1 在 install.sh 新增 `optimize_system()` 函数

在 `install.sh` 文件中新增一个函数，位置建议在 `main()` 的 `checkSys` 之后、`installDependent` 之前调用。这样即使安装后续步骤失败，系统优化也已完成。

```bash
optimize_system() {
    # ---- 1. TCP 缓冲区 ----
    # 跨太平洋高延迟链路，需要大缓冲区才不会成为瓶颈
    cat >> /etc/sysctl.conf <<EOF

# Trojan VPN 优化 — TCP 缓冲区
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
EOF

    # ---- 2. BBR 拥塞控制 + fq 队列 ----
    modprobe tcp_bbr 2>/dev/null
    if [ $? -eq 0 ]; then
        echo "tcp_bbr" > /etc/modules-load.d/tcp_bbr.conf
        cat >> /etc/sysctl.conf <<EOF

# Trojan VPN 优化 — BBR 拥塞控制
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
EOF
    fi

    # ---- 3. 小内存机器加 swap ----
    # 阈值：总内存 < 1 GB 且无 swap 时，创建 512 MB swap 文件
    local mem_kb=$(grep MemTotal /proc/meminfo | awk '{print $2}')
    local swap_kb=$(grep SwapTotal /proc/meminfo | awk '{print $2}')
    if [ "$mem_kb" -lt 1000000 ] && [ "$swap_kb" -eq 0 ]; then
        fallocate -l 512M /swapfile 2>/dev/null || dd if=/dev/zero of=/swapfile bs=1M count=512 2>/dev/null
        chmod 600 /swapfile
        mkswap /swapfile >/dev/null 2>&1
        swapon /swapfile
        echo "/swapfile none swap sw 0 0" >> /etc/fstab
    fi

    # ---- 4. systemd journal 日志限制 ----
    mkdir -p /etc/systemd/journald.conf.d
    cat > /etc/systemd/journald.conf.d/50-trojan.conf <<EOF
[Journal]
SystemMaxUse=100M
MaxRetentionSec=7day
ForwardToSyslog=no
EOF
    systemctl restart systemd-journald 2>/dev/null

    # ---- 5. 应用 sysctl ----
    sysctl -p >/dev/null 2>&1
}
```

### 4.2 修改 `main()` 调用顺序

`install.sh` 第 185-194 行，当前 `main()`：

```bash
main(){
    [[ ${help} == 1 ]] && help && return
    [[ ${remove} == 1 ]] && removeTrojan && return
    [[ $update == 0 ]] && echo "正在安装trojan管理程序.." || echo "正在更新trojan管理程序.."
    checkSys
    [[ $update == 0 ]] && installDependent
    installTrojan
}
```

改为：

```bash
main(){
    [[ ${help} == 1 ]] && help && return
    [[ ${remove} == 1 ]] && removeTrojan && return
    [[ $update == 0 ]] && echo "正在安装trojan管理程序.." || echo "正在更新trojan管理程序.."
    checkSys
    [[ $update == 0 ]] && optimize_system    # <- 新增：系统优化
    [[ $update == 0 ]] && installDependent
    installTrojan
}
```

**为什么在 `checkSys` 之后、`installDependent` 之前？**
1. 需要先确认 root 权限才能写 `/etc/sysctl.conf`
2. `sysctl -p` 需要 root
3. 先优化再安装，如果安装失败系统至少已被优化

### 4.3 注意事项

| 注意点 | 说明 |
|--------|------|
| **幂等性** | `>> /etc/sysctl.conf` 会追加，重复执行会重复添加。实际实现时应先 `grep` 检查是否已有 trojan 标记行 |
| **BBR fallback** | `modprobe tcp_bbr` 失败时不中断安装，cubic 也能用，只是性能差 |
| **swap 文件位置** | 使用 `/swapfile`，btrfs 文件系统不支持 fallocate（已用 `dd` fallback） |
| **journal 重启** | `systemctl restart systemd-journald` 会短暂断开日志，安装过程中影响可忽略 |
| **更新时不优化** | `update == 1` 时不执行 `optimize_system`，避免覆盖用户自定义内核参数 |

---

## 六、验证方式

部署完成后验证优化是否生效：

```bash
# TCP 缓冲区
sysctl net.core.rmem_max net.core.wmem_max
# 应输出：16777216  16777216

# BBR
sysctl net.ipv4.tcp_congestion_control
# 应输出：net.ipv4.tcp_congestion_control = bbr

# swap
free -h | grep Swap
# 应显示 512M 左右的 Swap

# journal 限制
journalctl --disk-usage
# 应在 100M 以内

# 网速（从服务器自身测）
curl -s -o /dev/null -w "%{speed_download} bytes/s\n" https://proof.ovh.net/files/10Mb.dat --max-time 30
# 单连接速度应显著优于优化前的 410 KB/s
```

---

## 七、实测效果（2026-06-11 已执行）

### 7.1 美国 — TCP 缓冲区 + BBR

问题 1（TCP 缓冲区）和问题 2（BBR）已于 2026-06-11 在美国服务器上直接修改 `/etc/sysctl.conf` 并立即生效：

```
net.core.rmem_max = 16777216    (208 KB → 16 MB)
net.core.wmem_max = 16777216    (208 KB → 16 MB)
net.ipv4.tcp_congestion_control = bbr    (cubic → bbr)
net.core.default_qdisc = fq
```

`tcp_bbr` 模块已加入 `/etc/modules-load.d/tcp_bbr.conf`，重启自动加载。

**TC 延迟模拟测试**（loopback + 150ms 模拟中美 RTT）：

| 测试场景 | 吞吐量 | 说明 |
|----------|--------|------|
| 无延迟（本地） | 323 MB/s | 纯本地参考 |
| **150ms RTT** | **3.63 MB/s ≈ 29 Mbps** | 优化后单连接实测 |
| 优化前理论 BDP 上限 | 1.38 MB/s ≈ 11 Mbps | `rmem_max=208KB / 0.154s`，cubic 下实际更低 |

**结论**：单连接 TCP 吞吐从理论上限 ~11 Mbps（cubic 实际 1-3 Mbps）提升到 **29 Mbps**，BDP 瓶颈已消除。

**美国服务器带宽**：

| 目标 | 速度 | 说明 |
|------|------|------|
| Cloudflare CDN (美国) | ~500 Mbps | 单连接 |
| Cloudflare 4 路并发 | ~680 Mbps | 多连接合计 |
| OVH (欧洲) | ~34 Mbps | 单连接 |
| 中国百度 | 154ms / 0% 丢包 | 延迟稳定 |

### 7.2 香港 — 日志清理 + 优化

问题 3（日志爆炸）已于 2026-06-11 在香港服务器上修复：

| 操作 | 修复前 | 修复后 |
|------|--------|--------|
| Trojan `log_level` | 1 (INFO) | **2 (WARNING)** |
| journal 磁盘 | 3.0 GB | **120 MB** |
| 磁盘使用率 | 27% (7.4 GB) | **16% (4.4 GB)** |
| journal 上限 | 无限制 | **100 MB / 7 天** |
| btmp | 94 MB | 已清理 |

> ⚠️ 香港不需要 TCP 缓冲区/BBR 优化：2.5ms 延迟下 212KB BDP 上限 678 Mbps，远超实际带宽。

### 7.3 第二轮修复（2026-06-11 晚，已执行）

> 修正：3.1/7.2 早先认为"香港不需要 BBR"。实测推翻此结论——SSH 直连下载香港 65.8 kB/s vs 美国 413 kB/s（均有跨境丢包），差异就在香港当时是 cubic、美国是 bbr。**BBR 抗的是丢包，与延迟高低无关**，所以低延迟的香港同样受益。香港已补开 BBR。

| 项目 | 美国 | 香港 |
|------|------|------|
| BBR + fq | 已开（第一轮） | **已补开** |
| 1G swap + swappiness=10 | **已加** | **已加** |
| fail2ban SSH 防爆破 | **已装**（见下方坑） | **已装** |
| journal 上限 100M/7天 | 已设（56M） | 已设（120M） |

**fail2ban 在 Debian 12 的坑**：Debian 12 的 SSH 日志走 systemd journal，不再有 `/var/log/auth.log`，fail2ban 默认 jail 找不到日志文件会启动失败（报 `Have not found any log file for sshd jail`）。解决：jail 配置加 `backend = systemd`。Debian 11（香港）仍有 auth.log，默认即可。**install.sh 自动化时必须按系统版本处理这个差异。**

启用后美国立即封禁了正在爆破的 IP（94.180.250.11，已累计 51 次失败尝试）。

### 7.4 本机 Wi-Fi 断流修复（Windows 侧，2026-06-11）

"美国梯子慢"的本地主因：笔记本 Realtek RTL8852BE 网卡"空闲省电"导致间歇断流，到本地网关都丢包 90%、延迟 3 秒+。已修复：

| 设置 | 修复前 | 修复后 |
|------|--------|--------|
| 网卡空闲省电 `LpsEn` | 自动 | **Low (0)** |
| 电源计划无线节能（交流/直流） | 中等 | **最高性能 (0)** |

修复后到网关丢包 90%→0~5%，平均延迟 3.4s→23ms。提醒：拔电池办公时若 Windows 更新重置驱动可能复发。

### 7.5 尚未执行

| 项目 | 服务器 | 说明 |
|------|--------|------|
| MySQL 端口收回内网 | 美国 38366 / 香港 14128 | **当前监听 0.0.0.0，公网可达**，见第九节 |
| SSH 改密钥登录、禁 root 密码 | 两台 | 风险操作，需手动、确认有备用入口后改 |
| install.sh 自动化改动 | — | 方案见第十节，待确认力度后实施 |

---

## 八、可进一步优化的方向（未纳入）

| 方向 | 说明 |
|------|------|
| CDN 加速端口 | Trojan 可配置 Cloudflare CDN 隐藏真实 IP，但会增加延迟 |
| 多路复用协议 | 使用 Hysteria2/TUIC 等基于 QUIC 的协议，天然抗丢包 |
| 阿里云盾卸载 | AliyunDunMonitor 消耗 24 MB + 高 CPU，可考虑卸载 |
| btmp 日志清理 | 当前服务器 246 MB，可手动 `> /var/log/btmp && rm /var/log/btmp.1` |
| 延迟监控 | cron 定时 ping 检测到中国的延迟波动 |

---

## 九、代码本身的安全审查（2026-06-11，已人工核实）

> 这是对 Go 代码的审查，与服务器/系统层无关。结论经人工读源码核实，已对自动扫描的严重程度做校准。

### 9.1 严重：登录接口存在未授权 SQL 注入

- **位置**：`web/auth.go:71` 登录时调用 → `core/mysql.go:346` `GetUserByName`
- **代码**：`fmt.Sprintf("SELECT * FROM users WHERE BINARY username='%s'", name)` 裸拼接
- **为什么严重**：`/auth/login` 是**无需登录**就能访问的接口。攻击者把用户名填成 `x' OR '1'='1` 之类，注入语句会直接进 SQL。这是整份代码最该先堵的洞。
- **同类（但需管理员登录后才能触发，危害低一档）**：`CreateUser`(mysql.go:156)、`UpdateUser`(mysql.go:171)、`GetUserByPass`(mysql.go:360)、`ImportCsv`(controller/trojan.go:158)、`CleanDataByName`(mysql.go:325)、`tools.go:37/87` 全是 `fmt.Sprintf` 拼 SQL。
- **修复方向**：全部改用参数化查询（`db.Exec("...?...", args)` 占位符），不要用 `fmt.Sprintf` 拼 SQL。这是一次性、规律性的改造。

### 9.2 严重：普通代理用户可重置管理员密码（越权）

- **位置**：`web/auth.go:184` `/auth/reset_pass` + `auth.go:108 updateUser`
- **链路**：`Authorizator`(auth.go:86) 只校验"是不是登录态"，不区分角色；任何在 users 表里的代理用户都能登录拿到 JWT。`updateUser` 的用户名默认取 `admin`，且不校验调用者身份 → **任何一个代理用户登录后 POST `/auth/reset_pass` 就能把 admin 密码改掉，接管后台。**
- **修复方向**：`reset_pass` 必须校验当前登录者就是被改的那个用户（或必须是 admin），并先验证旧密码。

### 9.3 中：密码存储方式弱

- 代理用户密码用 `sha256.Sum224` 单次哈希、**无盐**（mysql.go:155、trojan/web.go:28）→ 抗不住彩虹表/字典。
- 管理员密码在 LevelDB 里**明文存储**（auth.go:77 直接取出明文比对）。
- **修复方向**：改 bcrypt/argon2 加盐哈希。注意：代理用户密码哈希方式受 trojan-gfw 协议约束，改动需同步，复杂度较高，可单独评估。

### 9.4 中：WebSocket 跨域完全放开

- `util/websocket.go:14` `CheckOrigin` 直接 `return true`，任何网站都能发起 WS 连接。
- **修复方向**：校验 Origin/Host 白名单。

### 9.5 低

| 问题 | 位置 | 说明 |
|------|------|------|
| NoRoute 打印 JWT claims 到日志 | auth.go:142 | `fmt.Printf` 把 token 信息打到 journal，删掉即可 |
| 登录无速率限制 | auth.go:163 | 面板登录可被在线爆破（fail2ban 只护 SSH，护不到这里） |
| Token 可无限续期 | auth.go:39 | `MaxRefresh == Timeout`，建议缩短 |

### 9.6 已确认没问题的项

- **CVE-2024-55215 已正确修复**：`/auth/register` 用 `checkExist=true` 守住，admin 密码已存在时拒绝重设（auth.go:114-120）。
- **JWT 密钥**：自动扫描报"15 字符太弱"，人工核实后**降级为非问题**——15 字符取自 ~95 字符集 ≈ 98 位熵，且每机随机生成存 LevelDB，暴力破解不现实。
- **无硬编码默认密码/默认 secret**。
- **go.mod 依赖**无明显已知漏洞旧版本。

### 9.7 基础设施层（非代码）：MySQL 端口对公网开放 ⚠️

- 美国 `38366`、香港 `14128` 的 MySQL 端口监听 `0.0.0.0`，公网可达。trojan 配置里数据库连的是 `127.0.0.1`，**根本不需要对外**。
- **修复方向（任选其一）**：①docker run 端口映射改 `-p 127.0.0.1:3306:3306`；②云安全组只放行 443/80/22，不放数据库端口；③本机防火墙拦截。

---

## 十、部署自动化方案（install.sh，待确认后实施）

目标：以后一键部署时自动把"该开的开、该关的关"。设计为新增 `optimizeSystem()` 函数，在 `main()` 的 `checkSys` 之后调用。

**拟自动做的（安全、低风险）：**

1. **网络优化** → 写 `/etc/sysctl.d/99-trojan.conf`：TCP 缓冲区 16M、BBR+fq、TCP Fast Open。（独立文件，不污染 sysctl.conf）
2. **小内存自动加 1G swap**（内存 <1.2G 且无 swap 时）+ swappiness=10。
3. **journal 日志限制** 100M / 7 天。
4. **fail2ban** 装好 + SSH jail；**必须按系统版本判断 backend**（Debian 12 用 `backend = systemd`，否则启动失败，见 7.3 的坑）。
5. **幂等保护**：用标记文件判断，重复执行不叠加；`update` 模式跳过，不覆盖手调参数。

**不放进一键脚本的（风险高）：**

- 禁用 SSH 密码登录 / 改密钥：`curl|bash` 无人值守时配错会被锁在门外，必须手动确认有备用入口后再改。
- MySQL 端口收回：涉及是否有跨服务器连库场景，需先确认。

**代码安全漏洞（第九节）与部署脚本无关**，属于需要改 Go 源码的工作，单独排期，优先级：9.1 登录注入 > 9.2 越权改密 > 其余。