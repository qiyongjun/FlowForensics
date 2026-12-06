# FlowForensics · 流量包分析工具

> 抓包不难，难的是几百兆的 pcap 里，到底哪几段有用。

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square&logo=windows&logoColor=white) ![Version](https://img.shields.io/badge/version-v1.0-2EA44F?style=flat-square) ![Offline](https://img.shields.io/badge/offline-100%25%20local-6F42C1?style=flat-square) ![Trial](https://img.shields.io/badge/trial-3%20days%20free-0EA5E9?style=flat-square) ![License](https://img.shields.io/badge/license-Commercial-FF6B35?style=flat-square)

<!--
  截图已就位：docs/screenshots/ 下的 flow-1 ~ flow-7 + wechat-qr.png
  上传仓库时整个 docs 文件夹一起传即可，README 里的引用不用改。
  以后换图：保持文件名不变，直接覆盖。
-->

---

## 下载

| 版本 | 说明 | 大小 | 下载 |
|---|---|---|---|
| **客户版 v1.0** | 内置 CyberChef 与分析引擎，开箱即用 | 209 MB | [前往 Releases](../../releases/latest) |

解压后双击 `FlowForensics.exe` 运行，**无需安装、无需 Python 环境**。

> 首次打开会显示一串**机器码**，把它发给我们即可获得授权（可先领 3 天免费试用）。

**下载说明：** 请下载 `FlowForensics_v1.0_客户版.zip`。
Releases 里附带的 `Source code` 是仓库说明快照，不是软件，请忽略。

---

## 它解决什么问题

一次取证，手上可能同时有十几 G 的流量包。真正要回答的其实只有几个问题：

- 这台机器跟谁通信过？
- 有没有文件被传出去、传了什么？
- 那个 WebShell 到底执行了什么命令？
- 邮件是谁发给谁的，附件是什么？
- 有没有 C2 回连的迹象？

但在 Wireshark 里回答这些问题，得跟着 TCP 流一条条看，一天下来眼睛先废。

**FlowForensics 把「找」这一步自动化**：先梳理会话、还原内容、挑出可疑，你只需要在少数几条上做判断。

---

## 界面预览

### 📦 一键取证：49 个问题，能答的先答掉

<img src="docs/screenshots/flow-1-main.jpg" width="100%">

拖入 pcap 点「一键取证」，它把该问的问题列成清单——最新事件、HTTP 请求、DNS、TLS、C2…
能自动作答的直接给出答案并附证据编号，答不了的标「未答」，让你知道还差什么。

### 🔬 帧级详情：字段和 Wireshark 一一对应

<img src="docs/screenshots/flow-2-frame.jpg" width="100%">

单包全字段解析，协议栈、时间戳、端口、标志位都在。会看包的人零学习成本，
不用再在两个工具之间来回切。

> 图中 IP 已做脱敏处理。

### 🛡️ WebShell 流量还原：冰蝎、哥斯拉、蚁剑、天蝎、魔蝎

<img src="docs/screenshots/flow-3-webshell.jpg" width="100%">

自动识别家族与加密方式，密钥、请求路径、明文命令、回包全部摊开。
自定义加密也能用「通用」模式配合工具箱手工处理。

### 📎 文件提取：从 SMTP / POP3 / HTTP 里把附件捞出来

<img src="docs/screenshots/flow-4-files.jpg" width="100%">

MIME 类型、大小、来源会话、承载协议、SHA-256 一应俱全，一键保存到本地。
出证时这份哈希清单就是最好的完整性证明。

### 🧰 工具箱：编码解码、哈希、加解密一站到底

<img src="docs/screenshots/flow-5-toolbox.jpg" width="100%">

Base64 / Base32 / Base58、Hex、URL 编码、压缩解压、常见哈希、AES / DES / RC4……
抓到可疑字符串直接处理，不用把数据复制到一堆在线工具里。

### 📄 报告导出：结论 + 证据，直接能交付

<img src="docs/screenshots/flow-6-report.jpg" width="100%">

每个问题都带「依据」列（DHCP 下发、tls.handshake、http.request 等），
导出 HTML / Word / PDF / Markdown / CSV，交付不用再排版。

> 图中 DNS 与 SNI 结果已做脱敏处理。

### 🤖 AI 分析：把结果整理成威胁概览和 IOC

<img src="docs/screenshots/flow-7-ai.jpg" width="100%">

接入你自己的大模型接口，让它读分析结果、归纳攻击链、抽取 IOC。
**不填接口就完全不联网**，涉密项目直接关掉。

---

## 支持范围

| 项目 | 支持情况 |
|---|---|
| 抓包格式 | `.pcap` / `.pcapng` |
| 应用层协议 | HTTP、HTTPS（TLS 元数据）、DNS、SMTP、POP3、IMAP |
| 传输层 | TCP / UDP 会话重组 |
| WebShell 家族 | 冰蝎、哥斯拉、蚁剑、天蝎、魔蝎、通用 |
| 文件提取 | HTTP / SMTP / POP3 / IMAP 附件与内嵌文件 |
| 报告格式 | TXT、Markdown、HTML、Word、PDF、CSV |
| 系统 | Windows 10 / 11 64 位 |

---

## 怎么用

```
1. 下载解压 → 双击 FlowForensics.exe
2. 复制机器码 → 发给我们 → 收到授权码 → 粘贴激活（或先领 3 天试用）
3. 拖入 pcap / pcapng 文件
4. 勾选分析项（或直接「一键取证」）
5. 看结论 → 导出报告
```

完整操作说明随软件附带（`使用说明.txt`）。

---

## 授权与价格

**3 天免费试用**：功能与正式版完全一致，每台电脑限领一次。下载后打开软件会显示一串**机器码**，把它发给我们，10 分钟内回你一个试用码；粘回窗口即可使用，不需要注册账号。

| 授权期限 | 价格 | 折合 |
|---|---|---|
| 3 天试用 | 免费 | — |
| 1 个月 | **39 元** | 39 元/月 |
| 3 个月 | **99 元** | 约 33 元/月 |
| 6 个月 | **179 元** | 约 30 元/月 |
| 1 年 | **299 元** | 约 25 元/月 |
| 终身 | **499 元**（限 50 份） | — |

> 首发优惠价，最终以购买页为准。
> **购买入口：** `______`（面包多 / 爱发电商品页，或加微信购买）

**两个产品一起买更省**

| 组合 | 价格 | 对比单买 |
|---|---|---|
| SiteAudit + FlowForensics · 1 年 | **449 元** | 单买 548，省 99 |
| SiteAudit + FlowForensics · 终身 | **899 元** | 单买 998，省 99 |

**授权规则**

- 一机一码，绑定机器码，**离线验证**，不联网、不上传任何数据
- 换电脑 7 天内免费换一次；超过 7 天按剩余期限折算
- 授权到期后软件停止分析，但你的工程文件与历史报告**都保留**
- 收到授权码 7 天内、且未激活使用的，可全额退款

---

## 常见问题

**Q：需要先装 Wireshark 吗？**
不需要，解析引擎自带。个别导出场景会提示需要外部组件，不影响主流程。

**Q：分析会把我的 pcap 上传吗？**
不会。解析、还原、报告生成全部在本机完成。只有你主动开启 AI 分析并配置了接口时，相关文本才会发送到**你自己填的那个**模型服务商。

**Q：支持多大的 pcap？**
取决于机器内存，常规几百 MB 到数 GB 都能处理。超大包建议先按时间或 IP 切片，速度更快。

**Q：WebShell 流量能还原到什么程度？**
冰蝎/哥斯拉/蚁剑/天蝎/魔蝎等常见家族可还原出请求参数、执行命令与响应内容；自定义加密方式可用通用模式配合工具箱手工处理。

**Q：分析结论能直接用于司法鉴定吗？**
本工具输出的是**辅助分析结果**，不构成鉴定意见。涉及法定用途，应由具备相应资质的机构依法定程序出具结论。

**Q：能开发票、签合同吗？**
个人购买提供电子收据；企业采购可联系沟通合同与开票事宜。

---

## 合规声明

本软件为**流量分析与电子数据取证工具**，仅限用于：

- 你拥有所有权的网络与系统；
- 你已取得**书面授权**的目标系统；
- 电子数据取证、应急响应复盘、CTF 竞赛、网络安全教学与研究等合法场景。

**严禁**用于未经授权的目标，或任何违反《中华人民共和国网络安全法》《数据安全法》《个人信息保护法》《刑法》等法律法规的行为。

使用者应自行确保使用行为合法合规，因违规使用产生的一切后果由使用者自行承担。

---

## 联系

**QQ：** `594642532`

**微信：** 扫码添加，备注「购买」或「售后」

<img src="docs/screenshots/wechat-qr.png" width="180" alt="微信二维码">

工作时间内一般 **10 分钟**内回码，最迟 24 小时。

---

## 版权

Copyright © 2026. All rights reserved.

本软件为商业软件，**保留所有权利**。未经书面许可，不得复制、分发、出租、反向工程、反编译、脱壳，或移除授权与版权标识。

第三方开源组件声明随软件提供（含 CyberChef，遵循 Apache-2.0 许可）。
