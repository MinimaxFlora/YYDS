# sing-box 多协议服务端部署指南

**适用版本：** sing-box 1.14.0 及以上  
**运行环境：** Debian 12 / Debian 13 / Ubuntu  
**服务协议：** VLESS + Vision + REALITY、AnyTLS、Hysteria2  
**证书管理：** ACME + Cloudflare DNS-01  
**服务管理：** systemd

---

## 1. 方案概述

本指南介绍如何在 Linux 服务器上部署 sing-box 多协议代理服务。通过统一的配置文件管理多个入站协议，并使用 sing-box 内置的 ACME 证书管理功能自动申请和续签 TLS 证书。

### 1.1 协议与端口规划

| 协议 | 传输层 | 监听端口 | TLS 类型 |
|---|---|---:|---|
| VLESS + Vision | TCP | 443 | REALITY |
| AnyTLS | TCP | 8443 | 标准 TLS |
| Hysteria2 | UDP | 443 | 标准 TLS |

**端口说明：**

- VLESS 与 Hysteria2 可以同时使用 443 端口，因为两者分别使用 TCP 和 UDP。
- AnyTLS 使用独立的 TCP 8443 端口。
- REALITY 使用独立的密钥体系，不需要申请普通 TLS 证书。
- AnyTLS 和 Hysteria2 共用同一个 ACME 证书提供程序，避免重复申请证书。

### 1.2 工作原理

```text
                    Internet
                        |
                 Linux Server
                        |
                   sing-box
                        |
          +-------------+-------------+
          |             |             |
       VLESS          AnyTLS       Hysteria2
       TCP 443       TCP 8443       UDP 443
          |             |             |
       REALITY       TLS/ACME      TLS/ACME
                        |
                 Certificate Provider
                        |
                 Cloudflare DNS-01
                        |
                  Let's Encrypt
```

---

## 2. 部署前准备

### 2.1 环境要求

部署前请确认：

- 已安装 sing-box 1.14.0 或更新版本。
- sing-box 构建版本包含 `with_acme` 编译标签。
- 服务器具有正常的互联网连接。
- 已拥有一个托管在 Cloudflare 的域名。
- 域名 DNS 记录已经指向服务器公网 IP。
- 服务器防火墙允许对应 TCP 和 UDP 端口。

检查版本：

```bash
sing-box version
```

注意：并非所有第三方编译版本都包含 ACME 功能。如果构建时没有启用 `with_acme`，即使配置正确，也无法使用 ACME 证书提供程序。

### 2.2 配置 Cloudflare API Token

进入 Cloudflare 控制台：

https://dash.cloudflare.com/profile/api-tokens

创建一个自定义 API Token，设置以下权限：

| 权限类型 | 操作 | 资源 |
|---|---|---|
| Zone | DNS | Edit |
| Zone | Zone | Read |

资源范围建议限制为需要签发证书的具体域名所在 Zone。

创建完成后复制 Token，后续填写到配置文件的 `api_token` 字段。

**安全建议：** API Token 具有 DNS 修改权限，请勿将其公开上传至 GitHub、论坛或其他公开平台。

### 2.3 DNS 解析配置

在 Cloudflare DNS 中添加服务器解析记录：

| 类型 | 名称 | 内容 |
|---|---|---|
| A | node | 服务器 IPv4 地址 |
| AAAA | node | 服务器 IPv6 地址（可选） |

例如：

```text
node.example.com
```

如果使用 Cloudflare 代理，建议将代理状态设置为 **仅 DNS（灰色云朵）**，因为这里需要客户端直接连接服务器，尤其是 Hysteria2 的 UDP 流量不能依赖普通 Cloudflare 橙云代理。

---

## 3. 配置 ACME 证书存储目录

sing-box 官方软件包通常使用独立的系统用户 `sing-box` 运行服务。

ACME 需要持久化保存账户信息、证书和私钥，因此必须确保运行用户具有目标目录的读写权限。

创建目录：

```bash
sudo mkdir -p /etc/sing-box/acme
```

设置目录所有权：

```bash
sudo chown -R sing-box:sing-box /etc/sing-box/acme
```

设置目录权限：

```bash
sudo chmod 750 /etc/sing-box/acme
```

检查目录权限：

```bash
ls -ld /etc/sing-box/acme
```

预期结果：

```text
drwxr-x--- sing-box sing-box ... /etc/sing-box/acme
```

**为什么需要提前创建？**

ACME 证书提供程序需要在 `data_directory` 中保存账户密钥、证书申请状态及签发后的证书文件。

由于服务使用非 root 用户运行，不能默认认为它具有 `/etc/sing-box` 下任意位置的写入权限。

提前创建目录并设置正确的所有权，可以避免首次申请证书时出现 `permission denied`。

---

## 4. 生成协议认证参数

在配置服务端之前，需要生成 UUID、REALITY 密钥对、Short ID 和用户密码。

### 4.1 生成 VLESS UUID

```bash
sing-box generate uuid
```

### 4.2 生成 REALITY 密钥对

```bash
sing-box generate reality-keypair
```

命令会生成：

- PrivateKey：填写在服务端。
- PublicKey：填写在客户端。

**注意：** PrivateKey 属于服务端敏感信息，不要发送给客户端或公开分享。

### 4.3 生成 REALITY Short ID

生成 8 位十六进制字符：

```bash
openssl rand -hex 4
```

### 4.4 生成 AnyTLS 密码

```bash
openssl rand -base64 16
```

### 4.5 生成 Hysteria2 密码

```bash
openssl rand -base64 16
```

建议为 AnyTLS 和 Hysteria2 分别生成独立密码，不要重复使用同一组认证凭据。

---

## 5. 完整服务端配置

编辑配置文件：

```bash
sudo nano /etc/sing-box/config.json
```

将以下模板保存为配置文件，并替换所有示例域名、密钥、密码及 API Token。

### 5.1 config.json

```json
{
  "$schema": "https://sing-box.sagernet.org/schema.json",
  "log": {
    "level": "info",
    "timestamp": true
  },
  "certificate_providers": [
    {
      "type": "acme",
      "tag": "cert",
      "domain": [
        "node.example.com"
      ],
      "data_directory": "/etc/sing-box/acme",
      "email": "admin@example.com",
      "provider": "letsencrypt",
      "dns01_challenge": {
        "provider": "cloudflare",
        "api_token": "YOUR_CLOUDFLARE_API_TOKEN"
      }
    }
  ],
  "dns": {
    "servers": [
      {
        "tag": "dns-direct",
        "type": "udp",
        "server": "1.1.1.1"
      },
      {
        "tag": "dns-backup",
        "type": "udp",
        "server": "8.8.8.8"
      }
    ],
    "final": "dns-direct",
    "strategy": "prefer_ipv4"
  },
  "inbounds": [
    {
      "type": "vless",
      "tag": "vless-reality-in",
      "listen": "::",
      "listen_port": 443,
      "users": [
        {
          "name": "zhao",
          "uuid": "YOUR_VLESS_UUID",
          "flow": "xtls-rprx-vision"
        }
      ],
      "tls": {
        "enabled": true,
        "server_name": "www.example.org",
        "reality": {
          "enabled": true,
          "handshake": {
            "server": "www.example.org",
            "server_port": 443
          },
          "private_key": "YOUR_REALITY_PRIVATE_KEY",
          "short_id": [
            "YOUR_REALITY_SHORT_ID"
          ]
        }
      }
    },
    {
      "type": "anytls",
      "tag": "anytls-in",
      "listen": "::",
      "listen_port": 8443,
      "users": [
        {
          "name": "zhao",
          "password": "YOUR_ANYTLS_PASSWORD"
        }
      ],
      "padding_scheme": [
        "stop=8",
        "0=30-30",
        "1=100-400",
        "2=400-500,c,500-1000,c,500-1000,c,500-1000,c,500-1000",
        "3=9-9,500-1000",
        "4=500-1000",
        "5=500-1000",
        "6=500-1000",
        "7=500-1000"
      ],
      "tls": {
        "enabled": true,
        "server_name": "node.example.com",
        "certificate_provider": "cert"
      }
    },
    {
      "type": "hysteria2",
      "tag": "hy2-in",
      "listen": "::",
      "listen_port": 443,
      "users": [
        {
          "name": "zhao",
          "password": "YOUR_HYSTERIA2_PASSWORD"
        }
      ],
      "tls": {
        "enabled": true,
        "server_name": "node.example.com",
        "certificate_provider": "cert"
      }
    }
  ],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct",
      "domain_resolver": "dns-direct"
    }
  ],
  "route": {
    "default_domain_resolver": "dns-direct",
    "rules": [
      {
        "action": "sniff"
      },
      {
        "ip_is_private": true,
        "action": "reject"
      }
    ],
    "final": "direct",
    "auto_detect_interface": true
  }
}
```

### 5.2 必须修改的配置字段

| 配置字段 | 所属模块 | 填写内容 |
|---|---|---|
| `domain` | certificate_providers | 需要申请证书的实际域名 |
| `email` | certificate_providers | ACME 账户邮箱 |
| `api_token` | dns01_challenge | Cloudflare API Token |
| `uuid` | VLESS | 生成的 UUID |
| `private_key` | REALITY | REALITY 私钥 |
| `short_id` | REALITY | 生成的 Short ID |
| `server_name` | REALITY | REALITY 伪装域名 |
| `handshake.server` | REALITY | REALITY 握手目标 |
| `password` | AnyTLS | AnyTLS 用户密码 |
| `password` | Hysteria2 | Hysteria2 用户密码 |

**特别注意：**

1. `node.example.com` 是需要申请证书的实际服务域名，必须替换为自己的域名。
2. REALITY 的 `server_name` 和 `handshake.server` 应使用真实可访问、支持 TLS 的目标站点，不能直接照搬示例。
3. REALITY 不使用上面的 ACME 证书，不能将两种 TLS 机制混为一谈。
4. AnyTLS 和 Hysteria2 的 `server_name` 必须与证书覆盖的域名匹配。
5. `certificate_provider` 的值 `cert` 必须与证书提供程序的 `tag` 一致。

---

## 6. 防火墙与网络配置

本方案需要开放以下端口：

| 端口 | 协议 | 用途 | 是否必须 |
|---|---|---|---|
| 443 | TCP | VLESS + REALITY | 是 |
| 443 | UDP | Hysteria2 | 是 |
| 8443 | TCP | AnyTLS | 是 |
| 53 | UDP | DNS 查询 | 按需 |
| 80 | TCP | HTTP-01 验证 | 否，DNS-01 不需要 |

由于本方案采用 Cloudflare DNS-01 验证，不需要开放 80 端口完成证书签发。

如果使用 UFW：

```bash
sudo ufw allow 443/tcp
sudo ufw allow 443/udp
sudo ufw allow 8443/tcp
```

查看防火墙状态：

```bash
sudo ufw status
```

此外，还需要检查云服务商的安全组规则，确保 TCP 和 UDP 端口均已开放。

---

## 7. 配置检查与服务启动

### 7.1 检查配置语法

执行：

```bash
sudo sing-box check -c /etc/sing-box/config.json
```

如果配置正确，命令将通过检查。

如果出现配置字段错误，请根据错误提示检查对应配置项。

### 7.2 启动服务并设置开机自启

```bash
sudo systemctl enable --now sing-box
```

检查运行状态：

```bash
sudo systemctl status sing-box
```

### 7.3 查看实时日志

```bash
sudo journalctl -u sing-box -f
```

查看最近 100 行日志：

```bash
sudo journalctl -u sing-box -n 100 --no-pager
```

### 7.4 检查端口监听状态

```bash
sudo ss -lntup | grep -E ':(443|8443)\b'
```

注意：443 端口应该分别出现 TCP 和 UDP 监听记录，8443 应出现 TCP 监听记录。

---

## 8. ACME 证书自动签发与续期

首次启动后，sing-box 会调用 Cloudflare API 创建 DNS-01 验证所需的 TXT 记录。

验证流程：

1. sing-box 创建 ACME 账户或读取已有账户信息。
2. 向 Cloudflare 添加 `_acme-challenge` TXT 记录。
3. ACME 证书颁发机构检查 DNS 验证记录。
4. 验证通过后签发 TLS 证书。
5. sing-box 保存证书及私钥至指定的数据目录。
6. 后续由 ACME 管理逻辑自动检查并续期证书。

证书数据目录：

```text
/etc/sing-box/acme/
```

不建议手动修改或删除该目录中的文件。

**注意：** 首次签发耗时取决于 DNS 传播、ACME 服务和网络状况，不应将固定的 15～60 秒作为签发成功的保证。应以实际日志为准。

---

## 9. 常见问题排查

### 9.1 ACME 出现 permission denied

原因：sing-box 运行用户无法写入 ACME 数据目录。

修复：

```bash
sudo chown -R sing-box:sing-box /etc/sing-box/acme
sudo chmod 750 /etc/sing-box/acme
sudo systemctl restart sing-box
```

如果仍然失败，还需要检查 systemd 的文件系统隔离策略。

### 9.2 Cloudflare DNS-01 验证失败

重点检查：

- API Token 是否有效。
- 是否拥有目标 Zone 的 DNS Edit 权限。
- 域名是否属于对应的 Cloudflare Zone。
- 服务器是否能够访问 Cloudflare API。
- DNS 记录是否成功创建及传播。

### 9.3 AnyTLS 连接失败

检查：

- 8443/TCP 是否开放。
- 域名是否正确解析。
- 客户端和服务端密码是否一致。
- TLS 证书是否成功签发。
- 客户端 SNI 是否与服务端证书域名一致。

### 9.4 Hysteria2 无法连接

检查：

- 443/UDP 是否开放。
- 云服务器安全组是否允许 UDP。
- 客户端与服务端密码是否一致。
- TLS 证书是否有效。
- 服务器是否存在 UDP 限速或运营商限制。

### 9.5 VLESS REALITY 握手失败

检查：

- UUID 是否一致。
- 服务端 PrivateKey 和客户端 PublicKey 是否配对。
- Short ID 是否一致。
- 客户端和服务端的 REALITY Server Name 是否一致。
- 握手目标是否能够正常访问。

---

## 10. 服务维护命令

| 操作 | 命令 |
|---|---|
| 启动服务 | `sudo systemctl start sing-box` |
| 停止服务 | `sudo systemctl stop sing-box` |
| 重启服务 | `sudo systemctl restart sing-box` |
| 查看状态 | `sudo systemctl status sing-box` |
| 实时日志 | `sudo journalctl -u sing-box -f` |
| 最近日志 | `sudo journalctl -u sing-box -n 100` |
| 检查配置 | `sudo sing-box check -c /etc/sing-box/config.json` |
| 开机自启 | `sudo systemctl enable sing-box` |
| 取消自启 | `sudo systemctl disable sing-box` |

修改配置文件后，先执行配置检查，再重启服务。

---

## 11. 安全建议

1. 不要公开 REALITY PrivateKey、用户 UUID、协议密码和 Cloudflare API Token。
2. Cloudflare API Token 应遵循最小权限原则。
3. 定期更新 sing-box 至受支持的稳定版本。
4. 限制 SSH 登录和系统管理权限。
5. 定期备份 `/etc/sing-box/config.json` 和 ACME 数据目录。
6. 不要随意删除 ACME 账户数据，否则可能导致重复注册或证书申请状态丢失。
7. 确保系统时间准确，避免 TLS 证书验证异常。

---

## 12. 官方参考文档

以下链接均指向 sing-box 官方文档：

- [sing-box 官方配置说明](https://sing-box.sagernet.org/configuration/)
- [ACME 证书提供程序](https://sing-box.sagernet.org/configuration/shared/certificate-provider/acme/)
- [DNS-01 验证配置](https://sing-box.sagernet.org/configuration/shared/dns01_challenge/)
- [TLS 配置](https://sing-box.sagernet.org/configuration/shared/tls/)
- [VLESS 入站配置](https://sing-box.sagernet.org/configuration/inbound/vless/)
- [AnyTLS 入站配置](https://sing-box.sagernet.org/configuration/inbound/anytls/)
- [Hysteria2 入站配置](https://sing-box.sagernet.org/configuration/inbound/hysteria2/)

---

**文档说明**

本指南基于 sing-box 1.14.0 及以上版本的配置结构编写。不同版本、不同编译选项及不同 Linux 发行版可能存在差异。部署时应以实际运行版本对应的官方文档和配置检查结果为准。
