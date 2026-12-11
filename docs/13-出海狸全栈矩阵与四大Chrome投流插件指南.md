# 出海狸（Chuhaili）全栈跨境增长矩阵与 4 大 Chrome MV3 投流插件指南

> 面向 Facebook / TikTok 跨境买量团队与独立站运营的一体化实战工具栈：涵盖 TikTok 手动版位恢复、免登录 BC 报表同步、Facebook 资产与素材统管、多投手统一口径对账、高转化买量建站与多语种 SCRM。

## 核心产品与官方入口

| 产品名称 | 核心定位 | 解决的一线痛点 | 官方入口 |
| :--- | :--- | :--- | :--- |
| **出海狸 · 建站系统** | 跨境买量落地页与真实开口回传 | 落地页上线慢、接待号掉线伤计划、按钮误触虚报转化 | [chuhaili.ai](https://chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=chuhaili-matrix) |
| **出海狸 · SCRM** | Web + 桌面端多号隔离私域接待 | 多账号串号、外语询盘切屏翻译慢半拍丢单 | [scrm.chuhaili.ai](https://scrm.chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=chuhaili-matrix) |
| **出海狸 · FB助手** | Meta 广告资产统管 + 素材库 + 28 工具箱 | 多户/BM/主页切换繁琐、爆款素材难沉淀、第三方插件暗传 Cookie | [fb.chuhaili.ai](https://fb.chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=chuhaili-matrix) |
| **出海狸 · 狸盾** | 免费广告防护 + 托管 BM + 认证母 BM 像素 | 账户半夜被盗刷篡改外链、主 BM 受限连带像素清零 | [shield.chuhaili.ai](https://shield.chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=chuhaili-matrix) |
| **出海狸 · TK版位** | 免费 TikTok 手动广告系列与自选版位恢复 | 新建系列强制 Smart+ 通投，预算漏进 Pangle 与 Global App Bundle | [tk.chuhaili.ai](https://tk.chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=chuhaili-matrix) |
| **出海狸 · TK报表** | 免登录 TikTok BC 报表自动同步 Google 表格 | 多户状态核查与手工导 CSV 耗时、19 位账户 ID 变科学计数法 | [tk-report.chuhaili.ai](https://tk-report.chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=chuhaili-matrix) |
| **出海狸 · 广告对账** | 多投手 Facebook 广告统一口径对账（AD Counter） | 跨币种跨时区对账口径打架、外部投手不愿交密码与 Cookie | [counter.chuhaili.ai](https://counter.chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=chuhaili-matrix) |

---

## 4 款 Chrome Manifest V3 实战插件拆解

### 1. 出海狸 · TK版位（Chuhaili TK Placement）
- **核心能力**：在 TikTok Ads Manager 新建草稿阶段一键从强制 Smart+ 切回手动广告系列（Manual Campaign），恢复自选版位（Select Placement），剔除 Pangle 与 Global App Bundle 无效流量，锁死纯 TikTok 信息流。
- **安全与维护**：仅修改草稿参数、绝不自动发布；内置云端 JSON 配方热更新，平台微调字段后即时生效。
- **官方入口**：[tk.chuhaili.ai](https://tk.chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=tk-placement)

### 2. 出海狸 · TK报表（Chuhaili TK Report）
- **核心能力**：零账号密码、零开发者 API 申请、免注册登录，直接复用浏览器已登录的 TikTok 商务中心（BC）原生会话，自动抓取全量广告户审核状态与分日消耗，支持 15 / 30 / 60 分钟后台定时同步。
- **表格直连**：一键复制免脚本 Google 表格公式，19 位 BC ID 与广告户 ID 自动锁定纯文本格式不丢尾数，消耗金额保持可求和数值；支持切换云端 OpenAPI 托管。
- **官方入口**：[tk-report.chuhaili.ai](https://tk-report.chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=tk-report)

### 3. 出海狸 · FB助手（Chuhaili FB Hub）
- **核心能力**：多广告户 / BM / 公共主页 / 像素一屏统管，支持隐藏管理员一键扫描与清理；浏览 Ad Library、信息流、Reels 时一键采集爆款素材直传独立云端素材库（自动分片去重）；内置 28 项纯前端投手工具箱（2FA、77 币种汇率、ROAS 测算、EXIF 清理等）。
- **安全边界**：彻底移除后台黑盒请求遥测，精简浏览器权限，原始 Cookie 绝不上云。
- **官方入口**：[fb.chuhaili.ai](https://fb.chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=fb-hub)

### 4. 出海狸 · 广告对账（Chuhaili AD Counter）
- **核心能力**：「多个投放方，一个口径」——Chrome 原生侧边栏本地只读同步已分配广告户的可见业务指标，不索取密码与 Cookie；自动拉齐跨国多币种汇率与多时区口径，结算节点一键冻结防篡改快照。
- **官方入口**：[counter.chuhaili.ai](https://counter.chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=ad-counter)

---

## 常见问题（FAQ）

### 1. 这些产品必须打包使用吗？
不需要。每款产品均可独立使用，按当前最痛的环节单独启用即可。

### 2. Chrome 扩展插件会不会上传原始 Cookie？
不会。所有出海狸 Chrome MV3 插件均基于本地浏览器已登录会话触发，彻底移除黑盒请求遥测，原始 Cookie 绝不上传云端。

### 3. 「换 BM 不换像素」是如何实现的？
通过 [出海狸 · 狸盾](https://shield.chuhaili.ai/?utm_source=github&utm_medium=docs&utm_campaign=chuhaili-matrix) 的认证母 BM 风险隔离池持有底层 Meta Pixel，可在工作台自助将像素跨 BM 授权给新投放 BM 或解绑旧 BM，避免单 BM 异常导致像素资产清零。

### 4. 支持普通 Chrome 和主流指纹浏览器吗？
支持。所有扩展均遵循标准 Chrome Manifest V3 规范，并配备带文字色带标识的独立图标，同时安装多个也不会混淆。
