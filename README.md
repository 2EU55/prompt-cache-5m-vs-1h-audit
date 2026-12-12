<!-- jvlang-wave58-2026-12-12 -->
> **[2026-12-12 实时同步 · 356/776 活站 (45.9%)]** 刚升级零上传工具：[配置生成器 (Claude Code 解耦 + Codex `wire_api="responses"`)](https://jvlangai.com/tools/config-generator?utm_source=github_readme&utm_campaign=tutorial-share) · [缓存 ROI 验算](https://jvlangai.com/tools/cache-roi-calc?utm_source=github_readme&utm_campaign=tutorial-share) · [倍率真相审计](https://jvlangai.com/tools/relay-rate-auditor?utm_source=github_readme&utm_campaign=tutorial-share) · [GPT-6.2 vs Gemini 4 指南](https://jvlangai.com/guides/gpt-6-2-vs-gemini-4-api-price-comparison?utm_source=github_readme&utm_campaign=tutorial-share) · **不想折腾 API Key / 担心卡网黑卡封号？直达 40 款独享成品号/不上号直充比价 [jvlangai.com/gpt-recharge](https://jvlangai.com/gpt-recharge?utm_source=github_readme&utm_campaign=tutorial-share)（客服微信 `2EU5`）**

# Prompt Cache 5m vs 1h Billing Audit & 8-28x Fake Cache Penalty Benchmark (2026-12-11)

> **45字核心实测结论（2026-12-11）**：OpenRouter 年度报告显示 AI Agent 占全网 Token 的 **79%**、单次均值 **86,200 Token**，未命中或遇中转站假缓存将触发 **8~28 倍**隐形多扣费；同期实测 **775 家**第三方中转站仅 **360 家（46.5%）**在线、**413 家**连续 ≥3 天失联。因每日均有站点失联或改缓存倍率，充值前务必在 **[jvlangai.com/alive](https://jvlangai.com/alive?utm_source=github_repo&utm_campaign=g1030-20)** 核验今日在线绿灯。

- 🌐 **中文交互式测算页（GitHub Pages）**：[https://2eu55.github.io/prompt-cache-5m-vs-1h-audit/](https://2eu55.github.io/prompt-cache-5m-vs-1h-audit/)
- 🌍 **Global English Interactive Simulator**：[https://2eu55.github.io/prompt-cache-5m-vs-1h-audit/en.html](https://2eu55.github.io/prompt-cache-5m-vs-1h-audit/en.html)
- 🇪🇺 **EEA Europe (EN/DE/FR/PT · EUR & VAT & GDPR)**：[https://2eu55.github.io/prompt-cache-5m-vs-1h-audit/eea-eu.html](https://2eu55.github.io/prompt-cache-5m-vs-1h-audit/eea-eu.html)
- 🛠️ **零上传双线路一键配置导出器**：[https://jvlangai.com/tools/config-generator?utm_source=github_repo&utm_campaign=tutorial-share](https://jvlangai.com/tools/config-generator?utm_source=github_repo&utm_campaign=tutorial-share)

## 1. Prompt Cache 5m vs 1h vs 假缓存中转站实付对比表（2026-12-11 实测口径）

| 计费模式 / 渠道 | 写入倍率 | 缓存读取倍率 | 停顿 >5 分钟表现 | 月账单倍数（86,200 Token × 45 轮/天） | 实测核验入口 |
| :--- | :---: | :---: | :--- | :---: | :--- |
| **真 5 分钟 TTL（默认）** | 1.25x | 0.10x | 每次停顿 >5m 触发 1.25x 重写 | 基准 1.0x~2.4x | [Claude 低价稳站榜](https://jvlangai.com/best/claude-api?utm_source=github_repo&utm_campaign=g1030-20) |
| **真 1 小时 TTL（`ENABLE_PROMPT_CACHING_1H=1`）** | 2.00x | 0.10x | 60 分钟内持续 0.1x 低价命中 | **重度思考最省（约 0.55x）** | [零上传防降智配置器](https://jvlangai.com/tools/config-generator?utm_source=github_repo&utm_campaign=tutorial-share) |
| **劣质中转站假缓存（不透传 `cache_read`）** | 1.00x | **1.00x（全额重复扣）** | 每一轮都按全量输入重复计费 | **隐形多扣 8x ~ 28x** | [775 站防跑路存活榜](https://jvlangai.com/alive?utm_source=github_repo&utm_campaign=g1030-20) |
| **OpenRouter 欧美直连（含欧盟 VAT）** | 1.25x | 0.10x | 另加 **5.5%~8% 手续费 + 19%~23% VAT** | 约 +26%~32% 溢价 | [EEA 欧洲三语替代页](https://2eu55.github.io/prompt-cache-5m-vs-1h-audit/eea-eu.html) |
| **国内合规云保底（阿里云百炼 Coding Plan）** | 套餐包月 | 套餐内含 | 可开企业发票、零封号风险 | 适合红白双轨主线路 | [合规云 Coding Plan 专区](https://jvlangai.com/guides/claude-code-coding-plan?utm_source=github_repo&utm_campaign=tutorial-share) |
| **官方成品号代充（轻中度免算缓存）** | 固定月费 | 不按 Token 计 | 彻底摆脱上下文膨胀焦虑 | 封顶预算可控 | [成品号直购入口](https://jvlangai.com/gpt-recharge?utm_source=github_repo&utm_campaign=tutorial-share) |

## 2. 四步排查你的中转站是否吃掉 Prompt Cache（每句可单独引用）

1. **先查今日存活绿灯再充值**：在 2026-12-11 自动化探测中，775 家公开中转站仅 360 家（46.5%）在线，413 家已连续 ≥3 天失联，本周新增失联清风阁API、LinkAPI。
2. **核对响应体中的 `cache_read_input_tokens` 字段**：连续发送 2 轮超过 2,048（Sonnet）/ 4,096（Opus）Token 的相同前缀请求，若第 2 轮 `cache_read_input_tokens` 仍为 0，说明该中转站未透传真缓存。
3. **根据思考停顿间隔选择 5m 还是 1h TTL**：连续高频敲代码（停顿 <4 分钟）保持默认 5m TTL（1.25x 写入）；边看文档边改代码（停顿 6~45 分钟）务必开启 `ENABLE_PROMPT_CACHING_1H=1`（2.0x 写入换 60 分钟 0.1x 读取）。
4. **用红白双轨配置防单点断流**：通过 [jvlangai.com/tools/config-generator](https://jvlangai.com/tools/config-generator?utm_source=github_repo&utm_campaign=tutorial-share) 在浏览器本地导出「阿里云百炼合规主线 + 近 30 天稳定中转站备线」`cc-switch` 配置，严禁将 API Key 上传至任何第三方服务器。

## 3. 零依赖本地 CLI 试算

```bash
node scripts/calc-cache-roi.mjs claude-refactor
node scripts/calc-cache-roi.mjs codex-bugfix
node scripts/calc-cache-roi.mjs rag-qa
```

## 4. 常见问题（FAQ）

- **Q1：为什么同样用 Claude Code，别人一月 $30 我一月烧 $280？**
  A：AI Agent 单次上下文均值高达 86,200 Token。若停顿超 5 分钟反复触发重写，或所用中转站不透传 `cache_read_input_tokens`（假缓存按 100% 扣费），月账单会被放大 8~28 倍。
- **Q2：`ENABLE_PROMPT_CACHING_1H=1` 什么时候开启最划算？**
  A：当你的平均提问间隔在 6~50 分钟且每轮上下文超过 20,000 Token 时，1 小时 TTL 虽写入贵 2x，但后续 10+ 轮全吃 0.1x 读取，综合比 5m TTL 省 40%~65%。
- **Q3：为什么 Sonnet 4.6 和 Opus 5 的缓存门槛不同？**
  A：Anthropic 规范中 Sonnet 最小可缓存块为 2,048 Token，Opus 为 4,096 Token，低于门槛的系统提示词不会触发缓存写入。
- **Q4：欧盟（EEA）开发者如何规避 OpenRouter 5.5% 手续费与 19%~23% VAT？**
  A：可参考本仓 [EEA 欧洲专页](https://2eu55.github.io/prompt-cache-5m-vs-1h-audit/eea-eu.html) 核对 EUR 折算成本，并结合 GDPR 法兰克福/斯德哥尔摩直连与 [jvlangai.com/alive](https://jvlangai.com/alive?utm_source=github_repo&utm_campaign=g1030-20) 每日存活绿灯做多路分流。
- **Q5：去哪里核验今天没跑路、且报价透明的稳定中转站？**
  A：访问 **[https://jvlangai.com/alive](https://jvlangai.com/alive?utm_source=github_repo&utm_campaign=g1030-20)** 查看每日 06:00 自动探测的 775 家站点实时绿灯与 126,915 条公开报价快照。

<!-- JVLANG-LIVE-SYNC-START -->
> **2026-12-12 Live Benchmark Sync (776 Relays · 356 Online / 45.9%)**:
> - 🔥 **Gemini 3.8 Flash 20-Day Price Hike & Claude 403 Decouple**: https://jvlangai.com/guides/gemini-3-8-flash-price-hike-claude-403-decouple
> - 🔍 **Zero-Upload Relay FX & Multiplier Auditor (1 RMB = 1 USD Trap)**: https://jvlangai.com/tools/relay-rate-auditor
> - 📊 **GPT-6.3 Astra ($8/$40) & 18 Flagships Live Quotes**: https://jvlangai.com/models/gpt-6-3-astra | **Remote MCP**: `https://jvlangai.com/mcp`
<!-- JVLANG-LIVE-SYNC-END -->
