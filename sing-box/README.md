# sing-box 多协议服务端配置指南 (VLESS-REALITY / AnyTLS / Hysteria2)

本配置适用于 **sing-box 1.14+** 服务端部署，集成了 **VLESS + Vision + REALITY**、**AnyTLS** 与 **Hysteria2** 三种入站协议，并通过内置的 `certificate_providers`（ACME + Cloudflare DNS-01）实现 TLS 证书的自动化申请与续签。

---

## 一、 前置准备：ACME 证书存储目录与权限配置

在启动 `sing-box` 服务之前，必须手动创建证书持久化目录，并将目录所有权移交给 `sing-box` 进程运行用户：

sudo mkdir -p /etc/sing-box/acme
sudo chown -R sing-box:sing-box /etc/sing-box/acme
sudo chmod 750 /etc/sing-box/acme

**为什么必须执行此步骤（权限机制说明）：**

* **非特权用户隔离机制**：通过官方包管理器（APT/YUM/DEB/RPM）安装 `sing-box` 后，其默认的 `systemd` 守护进程通常以受限的系统用户 `sing-box`（而非 `root`）运行。
* **默认权限限制**：`/etc/sing-box` 父目录默认归属 `root:root`（权限通常为 `755`），`sing-box` 用户对该目录**仅有读取权限，没有写入与创建子目录的权限**。
* **ACME 状态持久化需求**：当配置中启用 `"data_directory": "/etc/sing-box/acme"` 时，`sing-box` 需要在首次启动时自动创建该目录，并在其中写入 ACME 账户私钥、注册信息以及签发后的 TLS 证书与私钥文件。
* **缺失权限的后果**：若未预先创建该目录并赋予 `sing-box` 用户写权限，服务启动后在执行 ACME 签发流程时会触发 `permission denied`（权限拒绝）错误，导致 AnyTLS 与 Hysteria2 无法加载有效证书而握手失败。

---

## 二、 密钥与参数生成

请使用 `sing-box` 内置工具或 `openssl` 生成配置所需的各项密钥，并替换配置文件中的占位符：

# 1. 生成 VLESS 用户 UUID
sing-box generate uuid

# 2. 生成 REALITY 密钥对（服务端填写 PrivateKey，客户端填写 PublicKey）
sing-box generate reality-keypair

# 3. 生成 REALITY Short ID（8 位十六进制字符）
openssl rand -hex 4

# 4. 生成 AnyTLS / Hysteria2 连接密码
openssl rand -base64 16

---

## 三、 配置文件模板与关键字段说明

将以下内容保存为 `/etc/sing-box/config.json`，并根据实际情况替换域名、邮箱、API Token 及生成的密钥：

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
        "需要签名的域名"
      ],
      "data_directory": "/etc/sing-box/acme",
      "email": "ACME 证书通知的联系邮箱",
      "dns01_challenge": {
        "provider": "cloudflare",
        "api_token": "CloudFlare API Token"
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
          "uuid": "使用 sing-box generate uuid 生成",
          "flow": "xtls-rprx-vision"
        }
      ],
      "tls": {
        "enabled": true,
        "server_name": "one-piece.com",
        "reality": {
          "enabled": true,
          "private_key": "使用 sing-box generate reality-keypair 生成公钥私钥",
          "short_id": [
            "使用 openssl rand -hex 4 生成"
          ],
          "handshake": {
            "server": "one-piece.com",
            "server_port": 443
          }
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
          "name": "用户名",
          "password": "使用 openssl rand -base64 16 生成"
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
        "server_name": "你的域名",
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
          "name": "你的域名",
          "password": "使用 openssl rand -base64 16 生成"
        }
      ],
      "ignore_client_bandwidth": false,
      "tls": {
        "enabled": true,
        "server_name": "你的域名",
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

| 配置项 | 路径位置 | 说明 |
| :--- | :--- | :--- |
| **`domain`** | `certificate_providers[0].domain` | 填写已托管至 Cloudflare 的实际域名（支持单域名或通配符域名如 `*.example.com`）。 |
| **`email`** | `certificate_providers[0].email` | 用于接收 Let's Encrypt / ZeroSSL 证书到期或状态变更通知的邮箱。 |
| **`api_token`** | `certificate_providers[0].dns01_challenge.api_token` | 需在 Cloudflare 后台创建的 API Token，权限需包含目标域名的 **`Zone - DNS - Edit`** 与 **`Zone - Zone - Read`**。 |
| **`listen_port`** | `inbounds` | `vless-reality-in` 监听 `443/TCP`，`hy2-in` 监听 `443/UDP`（两者协议栈独立，可安全复用 `443` 端口），`anytls-in` 监听 `8443/TCP`。 |
| **`server_name`** | `anytls-in` / `hy2-in` 的 `tls` 块 | 必须与 `certificate_providers` 中申请证书的域名保持一致。 |

---

## 四、 校验与启动服务

完成参数替换后，按顺序执行配置语法检查与服务重启：

# 1. 检查配置文件语法与字段兼容性
sudo sing-box check -c /etc/sing-box/config.json

# 2. 重载 systemd 并启动服务（设置开机自启）
sudo systemctl enable --now sing-box
sudo systemctl restart sing-box

# 3. 查看运行日志，确认 ACME 证书签发成功
sudo journalctl -u sing-box -f

> **提示**：首次启动时，`sing-box` 会自动向 Cloudflare 添加 `_acme-challenge` TXT 记录以完成 DNS-01 校验，整个签发过程通常需要 **15 ~ 60 秒**。日志中出现证书签发成功记录后，即可使用客户端连接 AnyTLS 与 Hysteria2 节点。
