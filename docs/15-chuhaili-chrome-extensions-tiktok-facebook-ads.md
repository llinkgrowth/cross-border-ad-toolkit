# Chuhaili Ad-Ops Toolkit: 4 Chrome MV3 Extensions for TikTok Ads, Meta Ads & Multi-Account Spend Reconciliation

> Built for performance marketers, media buyers, and cross-border ad agencies managing dozens of TikTok Ads, Facebook/Meta Ads, and Google Ads accounts daily.

## Why Media Buyers Lose Hours Inside Ad Managers

Running paid acquisition at scale rarely breaks because of strategy—it breaks on repetitive browser operations:

1. **TikTok Ads Manager forces automatic placements or hides granular placement controls** in certain campaign setups, wasting spend on low-intent audience network inventory.
2. **Exporting TikTok Ads daily performance across multiple ad accounts into Google Sheets** requires logging into Business Centers, exporting CSVs, normalizing columns, and pasting manually every morning.
3. **Managing dozens of Facebook Ads Manager accounts** means opening endless tabs to inspect account status, spend limits, billing thresholds, and active campaigns.
4. **Reconciling multi-platform ad spend (Meta + TikTok + Google)** across agency accounts, clients, and buyers is error-prone when done in disconnected spreadsheets.

The **Chuhaili (出海狸)** Chrome Manifest V3 extension suite solves these four workflow bottlenecks directly inside Chrome—with a unified SSO account (`*.chuhaili.ai`) and zero third-party browser bloat.

---

## The 4 Chrome MV3 Extensions

### 1. Chuhaili TK Placement (`tk.chuhaili.ai`)
**Regain granular TikTok Ads placement control inside TikTok Ads Manager.**

- **Target Problem**: Media buyers running TikTok conversion campaigns who need strict placement hygiene (TikTok feed vs. Pangle / Global App Bundle) without manually wrestling with UI resets on every ad group.
- **Core Capabilities**:
  - One-click placement preset application inside TikTok Ads Manager.
  - Guardrails against accidental broad/audience-network spend leakage during bulk ad group creation.
  - Lightweight Manifest V3 content script—no external proxies or credential sharing required.
- **Official Product Page**: [https://tk.chuhaili.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions](https://tk.chuhaili.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions)

### 2. Chuhaili TK Report (`tk-report.chuhaili.ai`)
**Sync TikTok Ads Manager reports directly into Google Sheets—automatically.**

- **Target Problem**: Operations teams spending 30–60 minutes every morning downloading CSVs from TikTok Ads Manager and copying them into team KPI dashboards.
- **Core Capabilities**:
  - Reads structured campaign, ad group, and ad-level metrics directly from your active TikTok Ads Manager session.
  - Pushes clean, schema-aligned rows straight into your target Google Sheet.
  - Eliminates CSV formatting errors, timezone mismatches, and stale manual snapshots.
- **Official Product Page**: [https://tk-report.chuhaili.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions](https://tk-report.chuhaili.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions)

### 3. Chuhaili FB Assistant (`fb.chuhaili.ai`)
**Unified Facebook / Meta Ads account overview and operational assistant.**

- **Target Problem**: Switching between Business Managers and ad accounts to check active status, daily spend limits, payment failures, and ad delivery health.
- **Core Capabilities**:
  - Aggregates key Meta Ads account health signals in a single clean overlay/panel.
  - Speeds up routine campaign checks and multi-account auditing for agency buyers.
  - Works natively in Chrome alongside your existing Meta Business Suite workflow.
- **Official Product Page**: [https://fb.chuhaili.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions](https://fb.chuhaili.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions)

### 4. Chuhaili AD Counter (`counter.chuhaili.ai`)
**Unified multi-platform ad spend reconciliation & accounting workspace.**

- **Target Problem**: Agencies and performance teams need an accurate daily ledger of spend across Meta, TikTok, and Google ad accounts—split by buyer, project, or client—without manual spreadsheet drift.
- **Core Capabilities**:
  - Consolidates ad spend data into a unified reconciliation dashboard.
  - Tracks daily/monthly spend variance, account-level totals, and team allocation.
  - Shares the same Chuhaili SSO session across all extensions and web workspaces.
- **Official Product Page**: [https://counter.chuhaili.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions](https://counter.chuhaili.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions)

---

## Full-Stack Chuhaili Ecosystem

Beyond the 4 Chrome extensions, the Chuhaili ecosystem connects landing pages, traffic protection, and private-domain customer follow-up under one roof:

| Module | Role in Paid Acquisition Stack | Official URL |
|---|---|---|
| **Chuhaili Site Builder** | High-speed multi-region landing pages & site hosting | [chuhaili.ai](https://chuhaili.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions) |
| **Chuhaili Shield** | Traffic filtering & campaign security rules | [shield.chuhaili.ai](https://shield.chuhaili.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions) |
| **Chuhaili SCRM** | WhatsApp / private-domain multi-agent CRM & attribution | [scrm.chuhaili.ai](https://scrm.chuhaili.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions) |
| **AIPU Landing Page Builder** | Conversion-engineered LP builder (Pixels, WA Attribution, COD, PWA) | [builder.ipcloak.ai](https://builder.ipcloak.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions) |
| **AIPU Smart Shortlink** | Multi-agent WhatsApp/TG rotator & link routing | [link.ipcloak.ai](https://link.ipcloak.ai/?utm_source=github&utm_medium=en_doc&utm_campaign=chuhaili_extensions) |

---

## Related Open-Source Offline Utilities in This Repo

Before launching campaigns, you can also run our zero-dependency Node.js CLI tools right inside this repository:

- **UTM Builder**: `node packages/utm-builder/cli.mjs --help`
- **37-Point Landing Page Pre-Launch Checker**: `node packages/landing-page-checklist/checker.mjs --help`
- **Meta / TikTok / GA4 Pixel Event Debugger**: `node packages/pixel-event-debugger/cli.mjs --help`
- **WhatsApp / Telegram Shortlink Rotator Demo**: `node packages/shortlink-rotator-demo/cli.mjs --help`

Run the full test suite (328+ tests, Node 20+, zero `npm install` required):

```bash
npm test
```
