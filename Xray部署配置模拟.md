# Xray 部署配置模拟（设计稿，未部署）

> 2026-06-12。这是**纸面设计稿**，不是已执行的部署。所有 UUID、密钥、短 ID 均为占位符，标注了生成方式；正式部署时现场生成替换。
>
> 选型依据见《代理方案选型调研.md》。架构：香港做 Reality 入口 → 阿里云骨干网 → 美国落地；同时两台均可被单独直连。

---

## 〇、部署前须知

- 本文只描述配置长什么样、各字段什么含义，**不含真实密钥**，照抄不能直接上线。
- 与现有 Trojan **并存**：Xray 用不同端口（如 8443），Trojan 继续占 443，互不影响，验证满意后再切换。
- 占位符约定：`<UUID-xxx>`、`<PRIVATE-KEY>`、`<PUBLIC-KEY>`、`<SHORT-ID>`、`<美国IP>` 等，正式部署时替换。

### 0.1 需要现场生成的密钥（命令仅供参考，本次不执行）

```bash
# Reality 公私钥对（在任一台 Xray 上跑一次，私钥给服务器，公钥给客户端）
xray x25519
# 输出形如：
#   Private key: <PRIVATE-KEY>
#   Public key:  <PUBLIC-KEY>

# 用户 UUID（每个用户一个）
xray uuid

# 短 ID（1-16 位十六进制，可留空，建议给一个）
openssl rand -hex 8
```

### 0.2 Reality "借用"的目标站（dest / serverNames）

挑一个**国内访问稳定、支持 TLS1.3 且不属于自己**的大站作伪装。常用：`www.microsoft.com`、`www.apple.com`、`www.amazon.com`。下文用 `www.microsoft.com` 举例。要求：客户端 SNI、服务器 `serverNames`、`dest` 三处域名一致。

---

## 一、拓扑与端口规划

```
                         ┌─────────────────────────────┐
   你/技术 ──直连────────→│ 香港 43.100.120.61           │
   销售   ──直连────────→│  :8443  VLESS+Reality 入口    │
                         │  (出站1) 直接出香港            │
   你/技术 ─中转美国─┐    │  (出站2) ──→ 美国 :8443 ──┐   │
                    └───→│                          │   │
                         └──────────────────────────┼───┘
                                                    │ 阿里云骨干网
                         ┌──────────────────────────▼──┐
                         │ 美国 47.77.231.153           │
                         │  :8443  VLESS+Reality 落地    │
                         │  直接出美国                   │
                         └─────────────────────────────┘
```

| 角色 | 服务器 | 监听端口 | 协议 | 说明 |
|------|--------|---------|------|------|
| 香港入口 | 43.100.120.61 | 8443 | VLESS+Reality+Vision | 所有客户端的第一跳 |
| 美国落地 | 47.77.231.153 | 8443 | VLESS+Reality+Vision | 直连用户 + 香港中转的下一跳 |
| 现有 Trojan | 两台 | 443 | Trojan | 保持不动，过渡期并存 |

云安全组：两台放行 `8443/tcp`。美国的 8443 只需对香港 IP 和直连用户开放（可选收紧）。

---

## 二、香港服务器配置 `/usr/local/etc/xray/config.json`

```jsonc
{
  "log": { "loglevel": "warning" },          // 沿用 6-11 经验，避免日志爆炸
  "inbounds": [
    {
      "tag": "reality-in",
      "listen": "0.0.0.0",
      "port": 8443,
      "protocol": "vless",
      "settings": {
        "clients": [
          // 技术同事/自己，能走全部出站
          { "id": "<UUID-自己>",   "flow": "xtls-rprx-vision", "email": "self" },
          // 销售，下面路由里限制其只能走香港直出
          { "id": "<UUID-销售A>",  "flow": "xtls-rprx-vision", "email": "sales-a" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "show": false,
          "dest": "www.microsoft.com:443",       // 伪装目标，需与 serverNames 一致
          "xver": 0,
          "serverNames": ["www.microsoft.com"],
          "privateKey": "<PRIVATE-KEY>",          // xray x25519 的私钥
          "shortIds": ["<SHORT-ID>"]
        }
      }
    }
  ],
  "outbounds": [
    { "tag": "direct-hk", "protocol": "freedom" },         // 出站1：直接从香港出
    {
      "tag": "to-us",                                      // 出站2：转发到美国
      "protocol": "vless",
      "settings": {
        "vnext": [{
          "address": "47.77.231.153",
          "port": 8443,
          "users": [{ "id": "<UUID-链路-HK2US>", "flow": "xtls-rprx-vision", "encryption": "none" }]
        }]
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "serverName": "www.microsoft.com",
          "publicKey": "<美国的-PUBLIC-KEY>",   // 注意：这里填美国服务器的公钥
          "shortId": "<美国的-SHORT-ID>"
        }
      }
    },
    { "tag": "block", "protocol": "blackhole" }
  ],
  "routing": {
    "rules": [
      // 销售：无论访问什么，都只走香港直出，永远碰不到美国
      { "type": "field", "inboundTag": ["reality-in"], "user": ["sales-a"], "outboundTag": "direct-hk" }
      // 自己/技术：默认也走香港直出；想走美国时由"客户端中转链"控制（见第四节），
      // 服务器端不强制，所以这里不给 self 加规则，落到默认 outbound（数组第一个 direct-hk）。
    ]
  }
}
```

**要点说明**

- 销售的限制靠 `routing` 里按 `email`（user）锁死到 `direct-hk` 实现——服务器层面保证他们出不去美国。
- "走美国"这条路有两种实现：①服务器端给 self 也加一条规则指到 `to-us`（强制所有技术流量过美国）；②**推荐**由客户端选择（见第四节 4.2 中转链），平时走香港、需要时才串美国，更灵活。本配置采用②，所以香港这份不给 self 配强制美国规则。

---

## 三、美国服务器配置 `/usr/local/etc/xray/config.json`

美国这台既接受**直连用户**，也接受**香港转发过来的流量**——对它而言两者都只是"来自某个 UUID 的 VLESS 入站"，无需区分。

```jsonc
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "tag": "reality-in",
      "listen": "0.0.0.0",
      "port": 8443,
      "protocol": "vless",
      "settings": {
        "clients": [
          { "id": "<UUID-自己>",        "flow": "xtls-rprx-vision", "email": "self" },
          // 香港转发链路用的 UUID，本质也是一个普通客户端
          { "id": "<UUID-链路-HK2US>",  "flow": "xtls-rprx-vision", "email": "hk-relay" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "show": false,
          "dest": "www.microsoft.com:443",
          "xver": 0,
          "serverNames": ["www.microsoft.com"],
          "privateKey": "<美国的-PRIVATE-KEY>",   // 美国自己的私钥，与香港不同
          "shortIds": ["<美国的-SHORT-ID>"]
        }
      }
    }
  ],
  "outbounds": [
    { "tag": "direct-us", "protocol": "freedom" },   // 直接从美国出
    { "tag": "block", "protocol": "blackhole" }
  ],
  "routing": {
    "rules": [
      // 简单起见，美国不做精细分流，所有入站流量直接出美国
    ]
  }
}
```

**注意：香港和美国各有一对独立的 Reality 密钥。** 香港 `to-us` 出站里填的 `publicKey` 是**美国的公钥**；美国入站 `privateKey` 是**美国的私钥**。别填混。

---

## 四、客户端配置（Clash Verge Rev / Mihomo 格式）

Clash Verge Rev 用 YAML。下面给两份：技术全功能版、销售纯香港版。

### 4.1 技术/自己 —— 全功能（含中转链）

```yaml
proxies:
  # 节点1：直连香港
  - name: "香港直连"
    type: vless
    server: 43.100.120.61
    port: 8443
    uuid: <UUID-自己>
    network: tcp
    tls: true
    flow: xtls-rprx-vision
    servername: www.microsoft.com
    reality-opts:
      public-key: <香港的-PUBLIC-KEY>
      short-id: <香港的-SHORT-ID>
    client-fingerprint: chrome

  # 节点2：直连美国
  - name: "美国直连"
    type: vless
    server: 47.77.231.153
    port: 8443
    uuid: <UUID-自己>
    network: tcp
    tls: true
    flow: xtls-rprx-vision
    servername: www.microsoft.com
    reality-opts:
      public-key: <美国的-PUBLIC-KEY>
      short-id: <美国的-SHORT-ID>
    client-fingerprint: chrome

  # 节点3：香港中转美国（dialer-proxy 实现链式：先连香港，再从香港连美国）
  - name: "美国(经香港)"
    type: vless
    server: 47.77.231.153
    port: 8443
    uuid: <UUID-自己>
    network: tcp
    tls: true
    flow: xtls-rprx-vision
    servername: www.microsoft.com
    reality-opts:
      public-key: <美国的-PUBLIC-KEY>
      short-id: <美国的-SHORT-ID>
    client-fingerprint: chrome
    dialer-proxy: "香港直连"     # 关键：本节点的流量先经"香港直连"再出去

proxy-groups:
  - name: "选择出口"
    type: select
    proxies:
      - "香港直连"
      - "美国直连"
      - "美国(经香港)"

rules:
  - GEOIP,CN,DIRECT          # 国内直连不走代理
  - MATCH,选择出口            # 其余走选中的节点
```

> 平时点"香港直连"；要美国 IP 又怕晚高峰直连美国堵，就点"美国(经香港)"——流量先到 2.5ms 的香港，再走阿里云骨干网到美国。三者随时切。

### 4.2 销售 —— 纯香港版

```yaml
proxies:
  - name: "香港"
    type: vless
    server: 43.100.120.61
    port: 8443
    uuid: <UUID-销售A>          # 销售专属 UUID，且服务器路由已锁死只能香港出
    network: tcp
    tls: true
    flow: xtls-rprx-vision
    servername: www.microsoft.com
    reality-opts:
      public-key: <香港的-PUBLIC-KEY>
      short-id: <香港的-SHORT-ID>
    client-fingerprint: chrome

proxy-groups:
  - name: "代理"
    type: select
    proxies: ["香港"]

rules:
  - GEOIP,CN,DIRECT
  - MATCH,代理
```

销售这份里**根本没有美国服务器的地址和密钥**，配合香港服务器路由对其 UUID 的锁定（第二节），双重保证他们只用香港。

---

## 五、Xray 安装与服务（参考步骤，本次不执行）

```bash
# 官方一键安装脚本（两台都装）
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install

# 配置文件放到 /usr/local/etc/xray/config.json 后
xray -test -config /usr/local/etc/xray/config.json   # 先校验配置
systemctl restart xray
systemctl enable xray
```

systemd 服务由安装脚本自动创建（`xray.service`）。日志沿用 6-11 的 journal 限制策略，无需额外配置。

---

## 六、灰度切换与回滚

| 步骤 | 操作 | 验证 |
|------|------|------|
| 1 | 香港装 Xray，跑 8443，不动 443 的 Trojan | 自己客户端加"香港直连"，能上网 |
| 2 | 美国装 Xray，跑 8443 | 加"美国直连"，能上网 |
| 3 | 配通中转链 | "美国(经香港)"能上网，且 IP 显示为美国 |
| 4 | 晚高峰实测三条路对比测速 | 记录数据，确认中转是否真的更稳 |
| 5 | 满意后给销售发纯香港配置 | 销售实测只能香港、无法触达美国 |
| 6 | 全员迁移完成 | 下线 Trojan + MySQL + Docker，回收 ~270MB |

**回滚**：任何一步出问题，客户端切回原 Trojan 节点即可，服务器端 Trojan 全程没动过，零风险。

---

## 七、待确认/未决项

- Reality 伪装站最终选哪个（`www.microsoft.com` / `www.apple.com` / 其他），需确认国内访问稳定；
- 美国 8443 是否对公网开放，还是安全组只放行香港 IP + 已知直连用户出口 IP；
- 销售是否需要多个独立 UUID（按人区分便于单独封禁/统计）；
- 是否保留极少量 Trojan 作为 Reality 万一被封时的备用通道（参考选型文档 3.2，Shadowsocks/Trojan 可做备用协议）。
