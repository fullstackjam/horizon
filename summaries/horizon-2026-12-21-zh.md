# Horizon 每日速递 - 2026-12-21

> 从 18 条内容中筛选出 4 条重要资讯。

---

**本期值得读**
1. [绚丽的计算机芯片迪内织毯](#item-reading-1) ⭐️ 9.0/10
2. [1Password 2026 年 11 月安全事件技术分析](#item-reading-2) ⭐️ 8.8/10
3. [在太平洋小岛上部署一部零利润的公用电话：为好玩而复刻“打给圣诞老人”](#item-reading-3) ⭐️ 7.1/10
4. [我把 Ashy Terminal 送上 Flathub：16 天、4 个 PR，还有 Cloudflare 挡路](#item-reading-4) ⭐️ 7.0/10

---

## 本期值得读

<a id="item-reading-1"></a>
### [绚丽的计算机芯片迪内织毯](https://www.righto.com/2026/12/navajo-chip-weaving-lm100.html) ⭐️ 9.0/10

文章围绕纳瓦霍（迪内）织工玛丽露·舒尔茨以 1967 年 LM100 稳压芯片为原型创作的织毯，结合采访、实物拆解与电路图解，追溯芯片原理、模拟集成电路史及纳瓦霍女性参与半导体装配的背景。

rss · Tildes · 12月20日 19:47 · 网页正文提取

**「为什么值得读」** 作者既记录舒尔茨改用单股羊毛与苯胺染料、耗时数月织造的细节，也用天平称面粉的类比讲清稳压器如何比较参考电压与输出电压，并借拆开的金属封装与电路图讲解 12 个晶体管、金线及氧化层薄膜干涉色。罗伯特·维德拉（Robert Widlar）的模拟电路贡献和恶作剧轶事，则把技术史落回具体人物；这些一手描述与入门解释多年后仍有参考价值。

**「什么时候再读」** 想向非专业读者解释线性稳压器，或关注舒尔茨作品与纳瓦霍半导体劳动史时，可重读此文；文中展览于 2027 年 1 月 10 日结束，织毯与芯片色彩也随照明、氧化层厚度而异。

**标签**: `#semiconductor history`, `#analog circuits`, `#integrated circuits`, `#Navajo weaving`, `#chip design`

---

<a id="item-reading-2"></a>
### [1Password 2026 年 11 月安全事件技术分析](https://1password.com/blog/security-incident-technical-analysis-nov-2026) ⭐️ 8.8/10

1Password 复盘 2026 年 11 月安全事件：伪造面试窃取 GitHub 令牌，借被投毒工作流泄露密钥，再利用标签保护缺口部署未审核代码，导出部分用户数据库记录。报告称保险库内容未被访问。

rss · Tildes · 12月20日 15:21 · 网页正文提取

**「为什么值得读」** 价值在于按阶段复原攻击链，并提炼可迁移的 CI/CD 教训：合并时的人工审批不会自动约束标签触发的部署；日志脱敏识别不了编码后的密钥；仓库级密钥对任意分支工作流可见。文中的 API 调用、时间线与整改措施（按作业发证、组织级保留标签规则、限制缓存和基础镜像写入）对平台团队长期有用；AI 参与和破解成本估算则仍属推断。

**「什么时候再读」** 设计 GitHub Actions 的发布与标签保护、排查工作流密钥暴露，或判断合并审批能否约束部署时可重读；配置与时间线只代表 1Password 当时环境。

**标签**: `#security incident`, `#supply chain security`, `#CI/CD security`, `#GitHub Actions`, `#postmortem`

---

<a id="item-reading-3"></a>
### [在太平洋小岛上部署一部零利润的公用电话：为好玩而复刻“打给圣诞老人”](https://nickvsnetworking.com/deploying-a-payphone-on-a-tiny-pacific-island-for-fun-and-zero-profit/) ⭐️ 7.1/10

作者讲述在诺福克岛为好玩而复刻 Telstra 的“免费打给圣诞老人”，自行部署 Nortel Millennium 公用电话，接入 IMS/SIP，并把短码 HOHOHO 零费率转接到 AI 圣诞老人，最后登记进 Payphone Tag。

rss · Tildes · 12月20日 13:38 · 网页正文提取

**「为什么值得读」** 文章把停产 Nortel Millennium 的采购、mm\_manager 编程、非 NANP 号码修复、ATA 接入 IMS/TAS 与 SIP 转接串成一条可操作的链路，并给出零费率短码和预录问候的设计；作者提交的非北美编号补丁也已合并。对复古电话和 VoIP 改造者，这些排障线索多年后仍可参照。它只是简短的实践日记，部分配置和提示词细节被略过。

**「什么时候再读」** 当你想让老式公用电话接入 VoIP，或要处理非北美编号、零费率短码和 SIP 桥接时，可回头参考。它是 2026 年前后的个人项目记录，细节并不完整，部分 API 用法也可能过时。

**标签**: `#telephony`, `#retro-hardware`, `#VoIP`, `#hobby-project`, `#Norfolk Island`

---

<a id="item-reading-4"></a>
### [我把 Ashy Terminal 送上 Flathub：16 天、4 个 PR，还有 Cloudflare 挡路](https://feed.itsfoss.com/link/24361/17573122/getting-app-on-flathub) ⭐️ 7.0/10

作者复盘把终端应用 Ashy Terminal 移植到 Flathub 的十六天经历：先取得上游维护者同意并坚持无本地补丁，再解释沙箱权限、回应审查意见，还要面对 Cloudflare 拦截自动检查造成的构建阻塞。

rss · It&\#x27;s FOSS · 12月20日 06:09 · RSS 内容（网页获取失败）

**「为什么值得读」** 文章最扎实之处是把打包的隐性成本写具体：终端要申请主机文件系统与 flatpak-spawn 权限，文中指出应用仍被评为中等风险；另一个例子是 Unix 套接字路径约 108 字节的上限使 129 字节路径失败，改成短哈希后降到 52 字节，连不用 Flatpak 的用户也受益。这些权限取舍与排错经验仍有长期参考价值。

**「什么时候再读」** 当你准备向 Flathub 提交打包、需要解释终端类应用的宽权限，或排查 SSH 控制套接字路径过长时，可以回看；文章聚焦 Flathub 审查流程，并非通用的终端功能评测。

**标签**: `#flatpak`, `#flathub`, `#linux-packaging`, `#sandboxing`, `#open-source`

---

