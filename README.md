# Cross-border ad toolkit

一个仓库，十条公开工具线。不要拆成十个仓库——star、更新和搜索权重都堆在这一页上。

One repo. Ten public tools. Stars, commits, and search authority stay on this page instead of being split across thin repositories.

## English Overview (For Global Media Buyers & Performance Marketers)

Zero-dependency offline CLI tools and engineering guides for **Facebook/Meta Ads, TikTok Ads, Google Ads, WhatsApp lead generation, and COD e-commerce**:

- **AIPU Landing Page Builder** ([builder.ipcloak.ai](https://builder.ipcloak.ai/?utm_source=github&utm_medium=readme_en)) — Button-level multi-pixel binding, real WhatsApp inbound attribution & CAPI postback diagnostics, COD order workbenches, and PWA home-screen retention ([Guide 16](docs/16-aipu-landing-page-builder-performance-marketing.md)).
- **IPLink Smart Shortlink** ([link.ipcloak.ai](https://link.ipcloak.ai/?utm_source=github&utm_medium=readme_en)) — Multi-agent WhatsApp / Telegram weighted rotation, round-robin, and geo routing.
- **IPCloak Access Rules** ([cloak.ipcloak.ai](https://cloak.ipcloak.ai/?utm_source=github&utm_medium=readme_en)) — Edge traffic filtering, PHP/WordPress integration, and reviewer/ASN inspection ([Guide 17](docs/17-广告斗篷系统新手实战教程-建链安全页域名与排错指南.md)).

## 这个仓库是什么

给自己投 Facebook / TikTok / Google 的人用的离线小工具：UTM、落地页自检、短链分流、像素对照、多语言校验、PWA / 回流页、问答漏斗、进粉归因。

全部零第三方依赖，`node --test` 能跑。判定引擎、成品模板源码、桌面客户端不在这里。

## 工具

| 目录 | 干什么 | 对应产品 | 怎么试 |
|---|---|---|---|
| [packages/utm-builder](packages/utm-builder/) | 离线 UTM 链接 | [builder.ipcloak.ai](https://builder.ipcloak.ai) | `node packages/utm-builder/cli.mjs --help` |
| [packages/landing-page-checklist](packages/landing-page-checklist/) | 37 项上线自检 + HTML 检查器 | [builder.ipcloak.ai](https://builder.ipcloak.ai) | `node packages/landing-page-checklist/checker.mjs --help` |
| [packages/awesome-cross-border-marketing](packages/awesome-cross-border-marketing/) | 出海工具清单（数据生成 README） | [ipcloak.ai](https://ipcloak.ai) | `node packages/awesome-cross-border-marketing/scripts/build.mjs --check` |
| [packages/cloak-integration-kit](packages/cloak-integration-kit/) | 斗篷 / 访问规则对接：PHP 安装脚本、WP 插件、`ipcheck`、`utmcheck` | [cloak.ipcloak.ai](https://cloak.ipcloak.ai) | `node packages/cloak-integration-kit/cli.mjs --help` |
| [packages/shortlink-rotator-demo](packages/shortlink-rotator-demo/) | 4 种分流 + WhatsApp / Telegram 链接拼接 | [link.ipcloak.ai](https://link.ipcloak.ai) | `node packages/shortlink-rotator-demo/cli.mjs --help` |
| [packages/pixel-event-debugger](packages/pixel-event-debugger/) | Meta / TikTok / GA4 事件对照与去重 | [builder.ipcloak.ai](https://builder.ipcloak.ai) | `node packages/pixel-event-debugger/cli.mjs --help` |
| [packages/landing-page-starter-demos](packages/landing-page-starter-demos/) | COD / 私域 / PWA 三套骨架 + 多语言校验 | [builder.ipcloak.ai](https://builder.ipcloak.ai) | `node packages/landing-page-starter-demos/cli.mjs list` |
| [packages/pwa-return-retention-kit](packages/pwa-return-retention-kit/) | 回流页（弹窗 / 信息流）+ PWA manifest | [pwa.ipcloak.ai](https://pwa.ipcloak.ai) | `node packages/pwa-return-retention-kit/cli.mjs --help` |
| [packages/quiz-wheel-funnel-demos](packages/quiz-wheel-funnel-demos/) | 问答分流 + 本地转盘 + 内置浏览器跳出 | [builder.ipcloak.ai](https://builder.ipcloak.ai) | `node packages/quiz-wheel-funnel-demos/cli.mjs --help` |
| [packages/scrm-webhook-attribution-kit](packages/scrm-webhook-attribution-kit/) | 进粉短码归因 + Webhook 验签 + 防重发 | [builder.ipcloak.ai](https://builder.ipcloak.ai) | `node packages/scrm-webhook-attribution-kit/cli.mjs --help` |

长文在 [docs/](docs/)。

## 一次跑完测试

```bash
npm test
```

Node 20+。不需要 `npm install`。

## 公开工具与产品导航

| 产品 | 定位 | 地址 |
|---|---|---|
| 爱普出海官网 | 跨境流量过滤与增长工具矩阵 | [ipcloak.ai](https://ipcloak.ai/?utm_source=github&utm_medium=footer_table) |
| 爱普落地页 | 多像素按按钮绑定、开口归因与 COD 建站 | [builder.ipcloak.ai](https://builder.ipcloak.ai/?utm_source=github&utm_medium=footer_table) |
| 智能分流短链 | 多号权重轮询与地区路由短链 | [link.ipcloak.ai](https://link.ipcloak.ai/?utm_source=github&utm_medium=footer_table) |
| 访问规则与斗篷 | 边缘流量过滤与安全页分流 | [cloak.ipcloak.ai](https://cloak.ipcloak.ai/?utm_source=github&utm_medium=footer_table) |
| 投手免费环境检测 | IP / ASN 机房属性与浏览器指纹检测 | [tools.ipcloak.ai](https://tools.ipcloak.ai/?utm_source=github&utm_medium=footer_table) |
| 出海实战技术博客 | 落地页、像素去重与投放实战指南 | [blog.ipcloak.ai](https://blog.ipcloak.ai/?utm_source=github&utm_medium=footer_table) |

## License

各子目录自带 LICENSE（MIT 或 CC0）。未单独声明的代码按 MIT。
