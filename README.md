<div align="center">

# YYDS

### Mihomo · sing-box · Fake-IP Rules

面向 Mihomo 与 sing-box 的配置文件及规则集整理项目

<p>
  <a href="https://github.com/MinimaxFlora/YYDS/stargazers"><img src="https://img.shields.io/github/stars/MinimaxFlora/YYDS?style=flat-square&logo=github&label=Stars&color=2ea44f" alt="Stars"></a>
  <a href="https://github.com/MinimaxFlora/YYDS/network/members"><img src="https://img.shields.io/github/forks/MinimaxFlora/YYDS?style=flat-square&logo=github&label=Forks&color=181717" alt="Forks"></a>
  <a href="https://github.com/MinimaxFlora/YYDS/issues"><img src="https://img.shields.io/github/issues/MinimaxFlora/YYDS?style=flat-square&logo=github&label=Issues&color=0969da" alt="Issues"></a>
  <a href="https://github.com/MinimaxFlora/YYDS/commits/master"><img src="https://img.shields.io/github/last-commit/MinimaxFlora/YYDS?style=flat-square&logo=github&label=Last%20commit" alt="Last Commit"></a>
</p>

[配置目录](#-配置目录) &nbsp;·&nbsp; [规则说明](#-规则说明) &nbsp;·&nbsp; [使用建议](#-使用建议) &nbsp;·&nbsp; [免责声明](#-免责声明) &nbsp;·&nbsp; [问题反馈](https://github.com/MinimaxFlora/YYDS/issues)

</div>

---

## 📌 项目简介

**YYDS** 是一个围绕网络代理客户端配置与规则集整理的个人开源项目，主要收录 **Mihomo**、**sing-box** 相关配置，以及用于 Fake-IP 场景的域名过滤规则。

项目以配置实践和规则维护为基础，尝试将常用配置、规则文件进行分类整理，方便查阅、学习、复用与持续改进。

本项目并非代理服务提供商，不提供节点、订阅或网络接入服务。仓库中的配置与规则仅作为技术参考，实际使用时请结合自己的客户端版本、网络环境和使用需求进行调整。

## ✨ 项目内容

- **多核心配置**：分别整理 Mihomo 与 sing-box 相关配置，按客户端类型查阅。
- **规则集整理**：集中维护 Fake-IP 相关过滤规则，便于按需引用。
- **结构清晰**：按功能划分目录，减少不同核心配置之间的混用。
- **持续完善**：根据实际使用情况修正配置、补充说明并优化规则。
- **开放协作**：欢迎通过 Issue 反馈问题、提交建议或讨论改进方案。

## 🧭 配置目录

<table>
  <thead>
    <tr>
      <th align="center">目录</th>
      <th>内容</th>
      <th>适用场景</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><a href="./mihomo/"><strong>Mihomo</strong></a></td>
      <td>Mihomo 核心相关配置文件</td>
      <td>使用 Mihomo 内核的客户端</td>
    </tr>
    <tr>
      <td align="center"><a href="./sing-box/"><strong>sing-box</strong></a></td>
      <td>sing-box 核心相关配置文件</td>
      <td>使用 sing-box 内核的客户端</td>
    </tr>
    <tr>
      <td align="center"><a href="./fakeipfilter/"><strong>FakeIPFilter</strong></a></td>
      <td>Fake-IP 域名过滤规则文件</td>
      <td>需要配置 Fake-IP 过滤策略的场景</td>
    </tr>
  </tbody>
</table>

### 目录说明

<details>
<summary><strong>mihomo/ — Mihomo 配置</strong></summary>

存放 Mihomo 核心使用的配置文件。Mihomo 与 sing-box 在配置格式、DNS 处理及路由规则等方面存在差异，请勿直接将两种核心的配置文件交叉使用。

[进入 Mihomo 配置目录 →](./mihomo/)

</details>

<details>
<summary><strong>sing-box/ — sing-box 配置</strong></summary>

存放 sing-box 核心使用的配置文件。使用前请确认本机 sing-box 版本与配置文件所采用的配置结构兼容。

[进入 sing-box 配置目录 →](./sing-box/)

</details>

<details>
<summary><strong>fakeipfilter/ — Fake-IP 过滤规则</strong></summary>

存放 Fake-IP 相关域名过滤规则。不同格式的规则文件适用于不同的引用方式，使用时请根据客户端及配置语法选择对应文件。

[进入 Fake-IP 规则目录 →](./fakeipfilter/)

</details>

## 🧩 规则说明

Fake-IP 机制会为域名分配虚拟 IP，以配合 DNS 与路由系统完成后续连接处理。过滤规则用于指定某些域名不采用 Fake-IP 解析，具体行为取决于客户端核心及其配置。

使用规则时建议注意：

- **格式匹配**：JSON、纯文本列表等不同格式不能随意互换，应使用对应核心支持的格式。
- **规则引用**：确认规则文件路径、下载地址及配置中的规则类型一致。
- **DNS 配合**：Fake-IP 过滤策略需要与 DNS 服务器、DNS 规则及路由策略协同设计。
- **避免重复**：检查已有规则，尽量避免重复维护或相互冲突的条目。
- **按需启用**：不要未经验证就将全部规则应用到生产环境。

## 🚀 使用建议

1. **选择对应核心**：先确认客户端使用的是 Mihomo 还是 sing-box。
2. **阅读配置文件**：进入对应目录，查看文件内容及已有注释。
3. **核对版本兼容性**：以实际使用的核心版本及官方配置文档为准。
4. **备份原有配置**：修改前保留可用配置，方便出现问题时恢复。
5. **逐项验证**：修改后检查 DNS 解析、规则命中和网络连通性，不建议一次性叠加大量规则。

> [!TIP]
> 不建议直接将仓库配置原样覆盖到正在使用的客户端。请先检查节点信息、端口、路径、DNS、规则集地址及本地环境相关参数，并替换示例或占位内容。

## 📚 相关项目与文档

- [Mihomo 官方文档](https://wiki.metacubex.one/)
- [sing-box 官方文档](https://sing-box.sagernet.org/)
- [Mihomo GitHub](https://github.com/MetaCubeX/mihomo)
- [sing-box GitHub](https://github.com/SagerNet/sing-box)

以上链接用于查阅核心项目的官方说明。配置语法和功能支持情况请以对应版本的官方文档为准。

## ⚠️ 免责声明

1. 本项目仅用于技术研究、配置交流与学习参考，请遵守所在地适用的法律法规。
2. 仓库内容按现状提供，不保证适用于所有客户端、核心版本、网络环境或使用场景。
3. 使用者应在应用前自行检查配置内容、规则来源及潜在影响，并对自己的修改和使用行为负责。
4. 请勿将个人节点信息、密码、私钥、令牌及其他敏感信息提交到公开仓库。
5. 如发现配置错误、规则异常或潜在安全问题，欢迎通过 Issue 反馈。

## 🤝 问题反馈与贡献

如果你在使用过程中发现问题，或对配置结构、规则内容有改进建议，欢迎提交 Issue。

- [提交问题 / Bug](https://github.com/MinimaxFlora/YYDS/issues/new)
- [查看现有问题](https://github.com/MinimaxFlora/YYDS/issues)

提交反馈时，建议附上核心名称与版本、相关配置片段、错误日志及复现步骤。请务必提前删除节点地址、密码、UUID、密钥等敏感信息。

---

<div align="center">

**感谢关注 YYDS**

如果这个项目对你有所帮助，欢迎点亮 ⭐ Star。

<sub>由 MinimaxFlora 维护 · 持续整理与完善</sub>

</div>
