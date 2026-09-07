# VPS 自建邮件服务器与通信服务实战指南

> 本仓库手把手教你在 VPS 上搭建「真正能收发的邮件服务器」与「私有即时通讯」：Postfix + Dovecot 收发体系、SPF/DKIM/DMARC 三件套防进垃圾箱、反垃圾与灰名单、以及 Matrix/Element 自建聊天。适合要做独立站邮件、域名邮箱、或是拒绝大厂监控、想拥有自己通信基础设施的技术玩家。

---

## 目录

- [为什么要在 VPS 上自建邮件 / 通信](#为什么要在-vps-上自建邮件--通信)
- [两套体系：邮件 vs 即时通讯](#两套体系邮件-vs-即时通讯)
- [邮件服务器总体架构](#邮件服务器总体架构)
- [Postfix 收发实战](#postfix-收发实战)
- [Dovecot 收件与 IMAP 实战](#dovecot-收件与-imap-实战)
- [SPF / DKIM / DMARC 三件套](#spf--dkim--dmarc-三件套)
- [反垃圾与灰名单](#反垃圾与灰名单)
- [Matrix 自建即时通讯](#matrix-自建即时通讯)
- [安全加固清单](#安全加固清单)
- [性能与送达率优化](#性能与送达率优化)
- [实战脚本库](#实战脚本库)
- [经典落地案例](#经典落地案例)
- [FAQ 常见问题](#faq-常见问题)
- [精选推荐与导航](#精选推荐与导航)

---

## 为什么要在 VPS 上自建邮件 / 通信

| 动机 | 说明 |
|------|------|
| **域名邮箱** | `you@你的域名` 比免费邮箱专业，品牌感强 |
| **数据自主** | 聊天记录、邮件不经过大厂服务器 |
| **可编程** | 系统告警、注册验证邮件走自己的 SMTP，不依赖第三方 |
| **避免封号** | 第三方邮件服务突然停用 API 时，自有通道更稳 |
| **合规可控** | 企业内网通信可完全自托管，满足数据驻留要求 |

> **现实提醒**：自建邮件最大的难点不是「装」，而是「送达率」。云厂商 IP 常被列入黑名单、端口 25 常被封，所以选对 VPS（干净 IP、开放 25）与做对认证是关键。  
> 推荐导航：[nav.clashvip.net](https://nav.clashvip.net) ｜ [vpsvip.net](https://vpsvip.net) ｜ [clashvip.net](https://clashvip.net)

---

## 两套体系：邮件 vs 即时通讯

| 维度 | 邮件（Postfix/Dovecot） | 即时通讯（Matrix） |
|------|--------------------------|--------------------|
| 实时性 | 异步、秒级~分钟 | 实时 |
| 协议 | SMTP/IMAP/POP3 | Matrix（联邦、E2E 加密） |
| 客户端 | 任意邮件客户端 | Element/客户端 |
| 上手难度 | 中（认证复杂） | 低（Docker 起） |
| 典型用途 | 通知、域名邮箱 | 团队群聊、私聊 |

建议：**邮件**做通知与域名邮箱，**Matrix**做日常沟通，两者互补。

---

## 邮件服务器总体架构

```
[发件方] --SMTP(25)--> [Postfix 入站] --病毒/垃圾扫描--> [Dovecot 存盘]
[收件方] <--SMTP(25)-- [Postfix 出站] <--DKIM 签名 <-- [邮件队列]
[用户] --IMAP(993)/POP3(995)--> [Dovecot]
[DNS] SPF + DKIM + DMARC 记录（决定你能否进收件箱）
```

核心四件套：**MTA（Postfix 收发）+ MDA/IMAP（Dovecot 存与取）+ 认证（SPF/DKIM/DMARC）+ 过滤（反垃圾）**。

---

## Postfix 收发实战

### 1. 安装

```bash
# Debian/Ubuntu
apt update && apt install -y postfix postfix-mysql dovecot-core dovecot-imapd dovecot-pop3d
# 交互选「Internet Site」，填你的域名
```

### 2. 基础主配置（/etc/postfix/main.cf 要点）

```ini
myhostname = mail.yourdomain.com
mydomain = yourdomain.com
myorigin = $mydomain
inet_interfaces = all
mynetworks = 127.0.0.0/8
home_mailbox = Maildir/
smtpd_tls_cert_file = /etc/letsencrypt/live/mail.yourdomain.com/fullchain.pem
smtpd_tls_key_file = /etc/letsencrypt/live/mail.yourdomain.com/privkey.pem
smtpd_use_tls = yes
smtpd_tls_security_level = may
```

### 3. 开放端口与安全组

- 25（SMTP 收发，云厂商可能封，需工单申请解封）
- 465（SMTPS 提交）、587（STARTTLS 提交）
- 993（IMAPS）、995（POP3S）
- 防火墙：`ufw allow 25,465,587,993,995/tcp`

---

## Dovecot 收件与 IMAP 实战

Dovecot 负责把邮件存成 Maildir 并提供 IMAP/POP3 给用户客户端。

```ini
# /etc/dovecot/conf.d/10-mail.conf
mail_location = maildir:~/Maildir

# /etc/dovecot/conf.d/10-ssl.conf
ssl = required
ssl_cert = </etc/letsencrypt/live/mail.yourdomain.com/fullchain.pem
ssl_key  = </etc/letsencrypt/live/mail.yourdomain.com/privkey.pem

# /etc/dovecot/conf.d/10-auth.conf
disable_plaintext_auth = yes
```

创建用户：`useradd -m alice && echo alice:password | chpasswd`，客户端用 `alice@yourdomain.com` + 密码登录 IMAP。

---

## SPF / DKIM / DMARC 三件套

这是「不进垃圾箱」的命门。三步缺一不可：

### SPF（声明合法发件 IP）

DNS 加 TXT：`yourdomain.com. TXT "v=spf1 mx a ip4:你的VPS_IP -all"`

### DKIM（邮件签名防伪）

用 OpenDKIM 生成密钥并发布公钥：

```bash
apt install opendkim opendkim-tools
opendkim-genkey -s mail -d yourdomain.com
# 把 mail.private 配给 opendkim，把 mail.txt 内容加为 DNS TXT：mail._domainkey
```

Postfix 集成：`smtpd_milters = inet:127.0.0.1:8891`，`non_smtpd_milters = inet:127.0.0.1:8891`。

### DMARC（策略与报告）

DNS 加 TXT：`_dmarc.yourdomain.com. TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc@yourdomain.com; pct=100"`

| 记录 | 作用 | 没配的后果 |
|------|------|------------|
| SPF | 防伪造发件 IP | 进垃圾箱概率高 |
| DKIM | 防内容篡改 | 信誉低、被拦 |
| DMARC | 失败策略+报表 | 无法回收送达数据 |

**验证工具**：`mail-tester.com` 发测试信，按分数逐项修，到 9/10 分基本能进箱。

---

## 反垃圾与灰名单

- **SpamAssassin**：内容打分，超阈值标 spam。
  ```bash
  apt install spamassassin
  systemctl enable --now spamassassin
  # Postfix 通过 content_filter 接入
  ```
- **Postgrey 灰名单**：首次来信临时拒收，正规服务器会重试，垃圾发送者通常不重试。
  ```bash
  apt install postgrey
  # main.cf: smtpd_recipient_restrictions += check_policy_service inet:127.0.0.1:10023
  ```
- **RBL 黑名单**：`reject_rbl_client zen.spamhaus.org` 挡已知垃圾源（注意云环境可能误伤，谨慎开）。

---

## Matrix 自建即时通讯

Matrix 是开源、联邦化、端到端加密的聊天协议，Element 是其官方客户端。自建 `matrix-synapse` 即可拥有私有聊天服务器。

### Docker Compose 部署

```yaml
version: "3.8"
services:
  synapse:
    image: matrixdotorg/synapse:latest
    volumes: ["./data:/data"]
    ports: ["8008:8008"]
    environment:
      - SYNAPSE_SERVER_NAME=chat.yourdomain.com
      - SYNAPSE_REPORT_STATS=no
    restart: unless-stopped
```

首次运行生成配置后，反代 8008 到 `chat.yourdomain.com`（HTTPS），用 Element（element.io 或自建 element-web）连 `https://chat.yourdomain.com` 注册。

### 开启端到端加密与联邦

- 默认房间即 E2E 加密，密钥本地保存。
- 联邦默认开：可与 matrix.org 等其他服互联（不想互联可在配置设 `federation_domain_whitelist`）。

### 好处

- 群聊/私聊/语音（含 Jitsi 桥接）、文件、机器人（bot）全有。
- 数据全在你服务器，无大厂审计。

---

## 安全加固清单

| 项 | 做法 |
|----|------|
| 强制 TLS | 25/465/587/993/995 全走加密 |
| 禁用明文认证 | `disable_plaintext_auth = yes` |
| 防开放中继 | `mynetworks` 只放本地，sasl 鉴权发信 |
| DKIM 密钥权限 | `opendkim` 私钥 600，仅服务可读 |
| _fail2ban | 拦爆破 IMAP/SMTP 登录 |
| 自动更新 | `unattended-upgrades` 开安全更新 |
| 备份 | 定期打包 `/var/mail`、`/etc/postfix`、`/etc/dovecot` |

fail2ban 示例：

```ini
[postfix]
enabled = true
port = smtp,submission
filter = postfix
logpath = /var/log/mail.log
maxretry = 5
```

---

## 性能与送达率优化

1. **干净 IP**：新购 VPS 先查 IP 是否进黑名单（multirbl.valli.org），被列就换机/解封。
2. **PTR 反向解析**：把 VPS IP 反解到 `mail.yourdomain.com`，多数收件方要求。
3. **IP 信誉养成**：少量、规律发信，别一上来群发。
4. **退信处理**：监控 bounce，硬退信地址立即移除。
5. **温控**：系统告警邮件用专用子域（如 `notify.yourdomain.com`）独立 SPF，避免影响主域信誉。

---

## 进阶：多域名与虚拟用户（MySQL 后端）

个人单域名够用，但若要「一个服务器托管多个域名、多个邮箱账号」，用 MySQL 后端管理虚拟用户更清爽。

```ini
# /etc/postfix/mysql-virtual-mailbox-maps.cf
user = mail
password = db_pwd
hosts = 127.0.0.1
dbname = mailserver
query = SELECT 1 FROM users WHERE email='%s'
```

`main.cf` 引用：`virtual_mailbox_maps = mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf`，`virtual_mailbox_domains = mysql:.../mysql-virtual-domains.cf`。Dovecot 同样用 SQL 校验密码（`driver = sql` + `password_query`）。这样加用户只是 INSERT 一行，无需建系统账号，更安全。

## 邮件队列管理常用命令

| 命令 | 作用 |
|------|------|
| `postqueue -p` | 查看待发队列 |
| `postqueue -f` | 强制重试全部 |
| `postsuper -d ALL` | 清空队列（慎用） |
| `mailq` | 同 postqueue -p |
| `tail -f /var/log/mail.log` | 实时看收发日志 |

队列卡住常见原因：对端拒收（灰名单/黑名单）、DNS 解析失败、TLS 握手失败。先看日志再对症下药。

## Matrix 进阶：媒体、SSO 与桥接

- **媒体仓库**：图片/文件存本地或 S3（synapse `media_store` 可指向对象存储，呼应对象存储专题）。
- **SSO**：接 Dex/OAuth 做单点登录，适合企业内部。
- **Bridge 桥接**：mautrix 系列可把微信/Telegram/Discord「桥」进 Matrix，一个客户端看多平台（合规性自负）。
- **性能**：用户过千建议把 Postgres 当后端（默认 SQLite 会慢），并开 `cache` 配置。

## 监控与告警

- **邮件**：用 `check_mailq`（Nagios 插件）监控队列堆积，超阈值告警。
- **Matrix**：synapse 暴露 Prometheus 指标（`metrics:` 配置），看房间数、事件吞吐、媒体用量。
- **证书**：Certbot 自动续，配合 `certbot renew --dry-run` 验证。
- **磁盘**：邮件/媒体会涨，复用前文 `disk-alert.sh` 思路做阈值告警。

## 故障排查手册

| 现象 | 原因 | 解决 |
|------|------|------|
| 发不出去 | 25 端口被封 | 工单解封或换商 |
| 进垃圾箱 | 三件套缺失 | 配齐 SPF/DKIM/DMARC |
| 收件慢 | 灰名单拦截 | 正常，正规服务器会重试 |
| 客户端登录失败 | 明文认证被禁 | 客户端开 SSL/TLS |
| DKIM 校验失败 | DNS 公钥错 | 核对 TXT 记录 |
| Matrix 连不上 | 反代没配 WS | 反代开 `/_matrix` 长轮询/WebSocket |
| 磁盘爆满 | 媒体堆积 | 清媒体仓库或挂对象存储 |

---

## 实战脚本库

### PowerShell：发信连通性自测

```powershell
# test-smtp.ps1：检测 SMTP 端口与 TLS
$host="mail.yourdomain.com"
foreach ($p in @(25,465,587,993)) {
  try {
    $c=New-Object System.Net.Sockets.TcpClient($host,$p)
    Write-Host "端口 $p 可达" -ForegroundColor Green
    $c.Close()
  } catch { Write-Warning "端口 $p 不可达：$_" }
}
```

### Bash：DKIM/DNS 校验

```bash
#!/usr/bin/env bash
# check-mail-auth.sh：核查三件套 DNS
DOMAIN=yourdomain.com
echo "== SPF =="; dig +short TXT $DOMAIN | grep spf
echo "== DKIM =="; dig +short TXT mail._domainkey.$DOMAIN
echo "== DMARC =="; dig +short TXT _dmarc.$DOMAIN
```

### Python：用自有 SMTP 发告警

```python
import smtplib
from email.message import EmailMessage
m = EmailMessage()
m["From"]="notify@yourdomain.com"; m["To"]="ops@yourdomain.com"
m["Subject"]="[告警] 服务异常"
m.set_content("检测到服务离线，请检查。")
with smtplib.SMTP("mail.yourdomain.com", 587) as s:
    s.starttls(); s.login("notify@yourdomain.com", "密码")
    s.send_message(m)
```

---

## 经典落地案例

1. **独立站域名邮箱**：`hi@品牌.com`，配 SPF/DKIM 后客户邮件稳进箱。
2. **系统告警通道**：服务器宕机走自有 SMTP 发信，不依赖第三方邮件 API。
3. **团队私有聊天**：Matrix 替代某信/某钉，聊天记录自持、端到端加密。
4. **注册验证邮件**：产品注册发验证码，走自有 Postfix，零外部费用。
5. **邮件列表/Newsletter**：小批量订阅推送，配合退信清理保持信誉。

---

## FAQ 常见问题

**Q1：为什么我的邮件进垃圾箱？**  
多半是 SPF/DKIM/DMARC 没配齐或 IP 信誉低。用 mail-tester 逐项修。

**Q2：云厂商封了 25 端口怎么办？**  
提交工单申请解封；或仅用 587 提交、收件靠别家 MX（不推荐自建 inbound）。

**Q3：DKIM 私钥丢了？**  
重新生成密钥对，更新 DNS 公钥与 opendkim 配置，旧签名邮件会失败但不影响新邮件。

**Q4：Matrix 能和微信互通吗？**  
可通过 bridge 组件（如 mautrix-wechat）桥接，但稳定性取决于第三方，建议仅在需要时接。

**Q5：需要多少配置？**  
邮件服务很轻，1 核 1G 足够；Matrix 随用户量增长，建议 2G+ 内存。

**Q6：会被用于发垃圾邮件吗？**  
只要 `mynetworks` 仅本地 + SASL 鉴权，外部无法借你中继，且 fail2ban 防爆破。

---

## 合规与风险提示

- 仅发送**你有权发送**的邮件，禁止垃圾邮件（spam）、钓鱼、欺诈。
- 遵守 VPS 服务商 AUP，滥用 SMTP 会被封机并列入黑名单。
- 即时通讯内容须合法，自建不代表可规避法律监管。
- 加密通信的密钥由你保管，丢失无法恢复。

---

## 精选推荐与导航

邮件/通信服务对 IP 信誉与线路稳定要求高，选支持开放 25 端口、IP 干净的 VPS：

- **VPSVIP（强烈推荐）**：https://vpsvip.net — 多机房、线路优化，适合邮件与通信服务
- **导航站**：[nav.clashvip.net](https://nav.clashvip.net)
- **ClashVIP**：[clashvip.net](https://clashvip.net)
- **Clash 客户端与教程**：[clash-for-windows.net](https://clash-for-windows.net)
- **社区交流**：[clashhub.net](https://clashhub.net) ｜ [bbs.clashhub.net](https://bbs.clashhub.net)

---

## 容量与预算参考

| 用途 | 起步配置 | 月预算参考 |
|------|----------|------------|
| 个人域名邮箱 | 1核1G + 20GB | ¥10-20 |
| 团队邮箱+Matrix | 2核2G + 40GB | ¥20-40 |
| 企业多域 | 2核4G + 80GB | ¥40+ |

**省钱提示**：邮件与通信服务对 CPU 不敏感，瓶颈在内存（Matrix）与磁盘（媒体/邮件），按量选配即可。

---

*本仓库由 GitHub 仓库改进助手于 2026-09-07 深度扩展（差异化专题：VPS 自建邮件服务器与通信服务实战）。内容仅供技术学习，请遵守所在地法律法规与服务商条款。*
