# Trojan 面板安全审计与收拢整改建议

## Context（为什么做这件事）

你有三台生产 VPN 节点（美国 / 香港 / 东京），都跑着自己 fork 的 `john-captain/trojan` 管理面板（源自 `Jrohy/trojan`），公网暴露 443/80。你想确认：这套代码会不会让你被别人破解？有没有 bug、后门、漏洞？

本次做了三件事（全程只读）：
1. 本地 Go 代码安全审计；
2. 把 fork 和上游 `Jrohy/trojan` 逐文件对比，查有无被植入后门 / 供应链风险；
3. 用 paramiko 只读登录三台服务器巡检运行状态、后门迹象、暴露面。

**本文件只指出问题 + 给修改建议，不包含任何实际改动**。你会和朋友一起评审后再决定改哪些。方向已定：**就地修好这个面板**（暂不迁移 3X-UI），范围覆盖**代码 + 运维 + 凭据**。

---

## 总体结论

- **目前没有被入侵的迹象**：三台机器均无陌生 SSH 公钥、无可疑 cron（只有 acme.sh 续期）、无挖矿进程、无异常外连、无爆破成功记录。
- **fork 没有后门**：相对上游的每一处改动（CVE 修复、Docker 源改官方、CI 配置）都合理可信，无隐藏外连 / 硬编码凭据 / 可疑 CI。
- **但代码本身带着能让你被破解的严重漏洞，且现在活着挂在公网**：核心是**未授权 SQL 注入**和**破碎的授权模型**，二者均继承自上游、不是你引入的。数据库对外端口虽绑 `0.0.0.0`，但云安全组挡住了（外部实测 CLOSED），属"单层防线兜住"。

**一句话**：没人在你代码里埋后门，服务器暂时干净；但只要有人发现你的面板域名，就能通过未授权 SQL 注入拖走全部用户/代理凭据——这是当前最现实的被破解路径，优先级最高。

---

## 一、代码漏洞与整改建议（在 fork 内修复）

### 🔴 严重 1：未授权 SQL 注入（公网直达，可拖库）
- **位置**：`core/mysql.go:346`（`GetUserByName`）、`core/mysql.go:360`（`GetUserByPass`）——均为
  `fmt.Sprintf("SELECT * FROM users WHERE BINARY username='%s'", name)` 裸拼接。
- **触发链 A（无需登录）**：`POST /auth/login` → `web/auth.go:71` `mysql.GetUserByName(userID)`，`userID` 即登录表单 username，未转义直接进 SQL。
- **触发链 B（无需登录）**：`GET /trojan/user/subscribe?token=...` → `web/web.go:180`（在鉴权中间件 `router.Use(Auth...)` 之前注册，确认未鉴权）→ `web/controller/user.go` `ClashSubInfo`，token base64 解出的 user 字段直接进 `GetUserByName`。
- **后果**：攻击者对公网 443 发 `username=' UNION SELECT ...-- -` 即可拖走 users 表（账号、口令哈希、`passwordShow` base64 明文密码），拿到所有代理凭据。
- **建议**：`core/mysql.go` 全量改参数化查询（`db.Query("...WHERE BINARY username=?", name)`）。整个文件都是 `fmt.Sprintf` 拼接，需统一整改（见严重 2 清单）。

### 🔴 严重 2：数据库层普遍字符串拼接 SQL 注入
- **位置**（全部 `fmt.Sprintf` 无参数化）：`core/mysql.go` 的 `:156`(CreateUser)、`:171`(UpdateUser)、`:190`、`:209`、`:239`、`:258`、`:281`、`:295`、`:309`、`:323`(CleanDataByName)、`:346`、`:360`、`:379`、`:404`；`web/controller/trojan.go:157`(ImportCsv INSERT)；`core/tools.go:37/87`。
- **建议**：全部改参数化。id 类经 `strconv.Atoi` 转 int 相对安全，但所有字符串字段（username/password/expiryDate/CSV 字段）必须参数化。这是本次整改工作量最大、也最关键的一块。

### 🔴 严重 3：破碎的授权模型——任意代理用户可接管 admin
- **位置**：`web/auth.go:86-91` `Authorizator` 对任何 `*Login` 一律返回 `true`，**无任何管理员/普通用户角色判断**；`:69-84` `Authenticator` 允许任意 MySQL 代理用户（提交自己密码的 sha256 即可）登录面板。
- **后果**：所有 `/trojan/*`、`/trojan/user/*`、`/trojan/data/*`、`/common/*` 管理接口对任意已登录代理用户开放（`UserList` 仅有展示级过滤，增删改无越权校验）。
- **建议**：Web 登录仅限管理员账户；或在 `Authorizator` 中区分角色，对管理接口强制 admin。

### 🔴 严重 4：CVE-2024-55215 修复不彻底——reset_pass 提权路径仍通
- **位置**：`web/auth.go:108-127`(`updateUser`) + `:184`(`/auth/reset_pass`)。
- **说明**：`/auth/register`（`checkExist=true`）在 admin 已存在时对同名注册返回 403，这条已修好。但 `/auth/reset_pass`（`checkExist=false`）只要求"已登录"，`username` 默认取 `"admin"`（`:111 DefaultPostForm("username","admin")`）。结合严重 3，任意代理用户登录后 `POST /auth/reset_pass password=xxx` 即可改掉 admin 密码、完全接管。
- **建议**：`reset_pass` 校验"当前登录用户 == 目标 username"，或仅允许 admin 改 admin 密码；去掉让默认目标落到 admin 的 `DefaultPostForm("username","admin")`。

### 🟠 中 5：JWT 签名密钥用非加密安全随机数
- **位置**：`web/auth.go:25-32`(`getSecretKey`) → `util/string.go:47`(`RandString`) 用 `math/rand` 而非 `crypto/rand`，且密钥仅 15 字符。
- **建议**：改用 `crypto/rand` 生成 ≥32 字节密钥（首次生成后持久化到 leveldb 的做法本身是对的，只需换随机源和长度）。

### 🟠 中 6：CSRF——Cookie 承载 JWT 且无防护
- **位置**：`web/auth.go:41`(`SendCookie:true`)、`:98`(`TokenLookup` 含 `cookie: jwt`)，无 CSRF token、无 SameSite 设置。
- **后果**：管理员浏览器被诱导访问恶意页面时，可能被跨站触发删用户 / 改 admin 密码 / 重启服务等写操作。
- **建议**：Cookie 设 `SameSite=Strict`，或写接口加 CSRF token / 只走 Authorization 头。

### 🟠 中 7：ImportCsv 高破坏性 + 注入 + 无事务
- **位置**：`web/controller/trojan.go:148`（先 `DROP TABLE IF EXISTS users;` 再重建逐行 INSERT）。
- **后果**：只要通过鉴权上传任意"含 .csv 的文件名"，无论后续成败 users 表已被清空——单请求摧毁全部用户数据；INSERT 用 `fmt.Sprintf` 拼接（`:157` SQL 注入）；扩展名仅 `strings.Contains(filename, ".csv")`（`a.csv.txt` 也能过）。
- **建议**：先解析校验、成功后再在事务内替换；参数化 INSERT；严格校验扩展名。

### 🟡 低 8：Shell 命令普遍 `bash -c` 字符串拼接
- **位置**：`util/command.go`、`util/linux.go`、`trojan/install.go`、`trojan/trojan.go`。
- **现状**：**未发现公网 Web 用户可控输入直达 shell**（SetDomain 走 sjson 写 JSON、日志 param 经 `IsInteger` 校验、端口为 int），故实际风险低；但 `install.go` 里交互输入的 domain/email 直接拼进 `bash -c` 属本地 CLI 面，不稳健。
- **建议**：逐步改 `exec.Command(name, args...)` 传参数组，避免 `bash -c` 拼接。非紧急。

### 🟡 低 9：敏感信息泄露（设计性）
- **位置**：`GET /trojan/export`（`controller/trojan.go:168`）导出含口令哈希与 base64 明文密码的 CSV；`ClashSubInfo` 订阅响应回显 Trojan 明文密码。
- **建议**：export 收紧到仅 admin；订阅响应最小化字段。

---

## 二、服务器 / 运维整改建议

| # | 问题 | 位置 | 严重度 | 建议 |
|---|------|------|--------|------|
| 1 | root + 密码登录同时开启 | 美国、香港 `PermitRootLogin yes` / `PasswordAuthentication yes` | 🟠 | 改密钥登录并关闭密码认证（**东京已如此，可作范本**）。这是当前 SSH 最大暴露面。 |
| 2 | 数据库端口主机层绑 `0.0.0.0` | 美国 38366 / 香港 14128（docker-proxy → mariadb 3306） | 🟠 | docker 端口映射改 `127.0.0.1:端口:3306`，不单靠云安全组一层兜底。外部实测当前 CLOSED，属尚未被利用。 |
| 3 | 东京 3X-UI 面板 8443 公网可达 | 东京 43.153.175.197:8443（实测 OPEN） | 🟠 | 限制来源 IP / 加强面板口令与访问路径。 |
| 4 | 香港系统偏旧 | Debian 11 + 2022 年内核 5.10.0-15 | 🟡 | 规划系统与内核升级。 |
| 5 | 面板本身暴露在公网 | 三节点 `https://域名/` 返回 200 | 🟠 | 在严重 1/2 修好前，考虑把 Web 面板限制到管理员来源 IP（云安全组 / 反代白名单），减小未授权注入的攻击窗口。 |

> 已确认正常：三节点 `/auth/register` 均返回 401（注册接口已锁）；三节点 MySQL 对外端口外部实测 CLOSED；美国节点运行 fail2ban 缓解爆破；美国 trojan-web 版本 f5a65d4 与本仓库 HEAD 一致。

---

## 三、凭据卫生与供应链建议

1. **凭据明文写在仓库文档里**：`Trojan各个节点部署情况/*.md` 含 root SSH 密码、MySQL 密码、后台管理员密码。当前该目录**未被 git 跟踪、不在历史、未推 GitHub**（已核实 `git ls-files` 为空），但 `.gitignore` 只忽略 `.vscode/.idea`，**一次 `git add -A` 就可能把凭据推上公开仓库**。
   - 建议：把该目录加入 `.gitignore`；凭据文档移出仓库或改用密码管理器 / 加密存储。
2. **密码复用**：三台服务器 root 密码相同（`ZXCVpoiu888JR`）；后台管理员密码、MySQL 密码跨节点复用。
   - 建议：一机一密，全部轮换为强随机口令；轮换后同步更新离线凭据记录。
3. **供应链——install.sh 无校验**：`install.sh` 是 `source <(curl ...)` + 从 GitHub Releases 拉二进制、无 checksum / 签名校验；信任根 = 你的 `john-captain` GitHub 账号。
   - 建议：给 GitHub 账号开 2FA（信任根一旦被盗，三节点下次更新会自动拉恶意二进制并以 root 执行）；发布产物加 checksum，安装/更新时校验；`.service`、systemctl.py 等远程拉取固定到具体 commit/版本而非 `master`。

---

## 建议的整改优先级（供评审排序参考）

1. **P0 立即（止血，无需改码）**：把三节点 Web 面板限制到管理员来源 IP（云安全组白名单），直接切断未授权 SQL 注入的公网触达；给 GitHub 账号开 2FA。
2. **P1 尽快（核心代码修复）**：严重 1–4 —— 全量参数化 SQL + 重构鉴权（仅 admin 可用管理接口、reset_pass 绑定当前用户）。这是"就地修好面板"的主体工作。
3. **P2 跟进**：中危 5–7（JWT crypto/rand、CSRF SameSite、ImportCsv 事务+参数化）；运维项 1–3（SSH 密钥登录、MySQL 绑 127.0.0.1、东京 8443 收敛）；凭据轮换 + `.gitignore` 兜底。
4. **P3 有空再做**：低危 8–9；香港系统升级；install.sh checksum 校验。

---

## 验证方法（各项修复完成后如何验证，供后续实施时用）

- **SQL 注入已封**：对 `/auth/login` 与 `/trojan/user/subscribe` 发含 `'`、`UNION SELECT`、`' OR '1'='1` 的 payload，应正常拒绝且无数据回显 / 无报错泄露；代码层确认 `core/mysql.go` 已无 `fmt.Sprintf` 拼 SQL（`grep -n "Sprintf.*SELECT\|Sprintf.*INSERT\|Sprintf.*UPDATE\|Sprintf.*DELETE" core/mysql.go` 应为空）。
- **鉴权重构生效**：用普通代理用户凭据登录面板应被拒（仅 admin 可登录）；或普通用户 token 调用 `/trojan/*` 管理接口返回 403；`POST /auth/reset_pass username=admin` 用非 admin 身份应被拒。
- **JWT 密钥**：确认 `getSecretKey` 走 `crypto/rand`、长度 ≥32 字节。
- **CSRF**：确认响应 Set-Cookie 带 `SameSite=Strict`。
- **ImportCsv**：上传非法 CSV 时 users 表不被清空（先校验后事务替换）。
- **运维**：`ssh` 密码登录被拒（改密钥后）；`ss -tlnp` 显示 DB 端口绑 `127.0.0.1`；东京 8443 非白名单来源不可达。
- **端到端**：改完后在**一台**节点灰度验证面板正常登录、增删用户、订阅链接、证书续期均工作，再推其余两台。

> 说明：本次仅审计与建议，未做任何修改。实际动手前建议先在非生产或单节点灰度，改动集中在 `core/mysql.go`（参数化）与 `web/auth.go`（鉴权），这两处是承重项。
