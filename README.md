# Hi, I'm Linwei — LocalFirst Indie Studio

Building **100% client-side, zero-backend browser utilities and Chrome MV3 extensions** (MIT open source). Everything runs locally in your browser — zero sign-up, zero tracking, zero server uploads.

- **All 30 Free Tools Hub (EN / 繁體中文):** https://wei1212wei.github.io/
- **Flagship MIT Starter Repos (All 10 Zero-Dep + Green CI):**
  - [agent-config-doctor](https://github.com/wei1212wei/agent-config-doctor) (`v1.0.0`) — all-in-one 0-dep CLI & CI auditor for `.claude/settings.json`, `.mcp.json`, `AGENTS.md` bloat, `SKILL.md`/`.mdc` & `.env`/`.gitignore` hygiene
  - [llm-rate-limit-guard](https://github.com/wei1212wei/llm-rate-limit-guard) (`v1.0.0`) — zero-dependency Node 18+ per-user LLM cost caps, automatic mini/Flash downgrade at 80% & RPM burst limiter for AI SaaS
  - [llm-structured-output-starter](https://github.com/wei1212wei/llm-structured-output-starter) (`v1.0.0`) — zero-dependency LLM JSON extractor, strict schema validator & surgical retry-with-repair harness (OpenAI/Anthropic/Gemini)
  - [mcp-ci-inspector](https://github.com/wei1212wei/mcp-ci-inspector) (`v1.1.0`) — zero-dependency stdio MCP server CI auditor catching `stdout` framing/DeprecationWarning leaks, schema drift & secret leaks + `guard-stdout.mjs` shim
  - [git-agent-hooks](https://github.com/wei1212wei/git-agent-hooks) (`v1.0.0`) — zero-Husky native Git `pre-commit` & `pre-push` guardrails blocking `.env`/secrets/conflicts & direct pushes to `main` across Claude Code, Cursor, Codex & terminals
  - [claude-code-guardrails-kit](https://github.com/wei1212wei/claude-code-guardrails-kit) (`v1.0.1`) — fail-closed `.claude/settings.json`, `guard-bash.sh`, `guard-main-push.sh`, `SKILL.md` & `AGENTS.md`
  - [mcp-server-minimal-starter](https://github.com/wei1212wei/mcp-server-minimal-starter) (`v1.0.0`) — zero-dependency Node.js 18+ stdio MCP server with end-to-end JSON-RPC tests
  - [llm-prompt-eval-starter](https://github.com/wei1212wei/llm-prompt-eval-starter) (`v1.1.0`) — zero-dependency LLM prompt regression eval runner (hard-fail `assert` vs soft `warn`)
  - [ai-context-budget-cli](https://github.com/wei1212wei/ai-context-budget-cli) (`v1.0.0`) — zero-dependency terminal & CI repo token budget, agent-rule bloat & secret-leak auditor
  - [chrome-mv3-zero-backend-starter](https://github.com/wei1212wei/chrome-mv3-zero-backend-starter) (`v1.0.0`) — review-friendly MV3 boilerplate + `privacy.html` + CWS preflight CLI
- **Downloadable Word/Excel Kits & Prompt Vaults (25% off code `LAUNCH25`):** https://weiwave3.gumroad.com/
- **Free `$0+` Starter Pack:** https://weiwave3.gumroad.com/l/dpxrvc

---

### Global Developer & AI Coding Tools (Free, MIT)

| Tool | What it does |
| :--- | :--- |
| [AI Structured Outputs JSON Schema Studio](https://wei1212wei.github.io/ai-json-schema-studio/) | Paste sample JSON once -> export OpenAI strict:true, Anthropic tool_use, Gemini responseSchema, TypeScript & Zod + live validator |
| [AI SaaS Pricing, LLM Gross Margin & Power-User Cap Calculator](https://wei1212wei.github.io/ai-saas-pricing-calc/) | Model Claude/GPT-4.1/Gemini/DeepSeek API COGS, cache savings, MoR fees, negative-margin power users & fair-use caps locally |
| [Agent SKILL.md & Cursor .mdc Studio + Linter](https://wei1212wei.github.io/ai-skill-builder/) | Export `.claude/skills/SKILL.md`, `.cursor/rules/*.mdc` & `/command` in 1 local ZIP + 10-rule trigger & bloat linter |
| [Log & Prompt Secret Redactor + .env.example Sanitizer](https://wei1212wei.github.io/env-secret-redactor/) | Scrub API keys, JWTs & DB passwords in browser RAM + catch `NEXT_PUBLIC_`/`VITE_` secret leaks |
| [Claude Code Hooks & Permissions Studio](https://wei1212wei.github.io/claude-hooks-builder/) | Visual `.claude/settings.json` builder, `PreToolUse` bash & `main/master` push guard ZIP kit + local security auditor |
| [Repo2Prompt Local — Codebase-to-XML Packer](https://wei1212wei.github.io/repo-to-prompt-local/) | Zero-upload folder-to-XML prompt packer with auto secret redaction & per-file token budget |
| [MCP Tool JSON Schema Builder & Config Linter](https://wei1212wei.github.io/mcp-schema-builder/) | Build strict MCP `inputSchema` + TS Zod / Python FastMCP stubs & lint `mcp.json` locally |
| [LLM Token Counter & API Cost Calculator](https://wei1212wei.github.io/llm-token-cost-calculator/) | Count EN/Code/CJK tokens locally, simulate 90% prompt caching & compare 8 models (Claude 4, GPT-4.1, Gemini 2.5, DeepSeek V3) |
| [AGENTS.md / CLAUDE.md Generator](https://wei1212wei.github.io/agents-md-generator/) | Generate concise (`<35`-line) stack-specific AI coding guardrails |
| [AI Bug Report Prompt Builder](https://wei1212wei.github.io/ai-bug-prompt-builder/) | Locally strip Bearer tokens, JWTs & API keys and format XML root-cause prompts |
| [CWS Icon (16-128px ZIP) & Promo Tile Generator](https://wei1212wei.github.io/chrome-store-asset-generator/) | Generate 4 extension PNG icons in 1 local ZIP + opaque 1280×800 screenshots & 440×280 / 1400×560 promo tiles |
| [Chrome MV3 & Yellow Argon Checker](https://wei1212wei.github.io/chrome-mv3-manifest-checker/) | Audit `manifest.json` before Chrome Web Store submission & copy Privacy Tab justifications |
| [CWS Privacy Policy Generator](https://wei1212wei.github.io/chrome-extension-privacy-generator/) | Generate `privacy.html` & Chrome Web Store Limited Use disclosures |

### Global Freelancer & Career Tools (Free, MIT)

| Tool | What it does |
| :--- | :--- |
| [2026–2027 US 1099 & Self-Employment Tax Calculator](https://wei1212wei.github.io/freelance-1099-tax-calc/) | Official 2026/2027 IRS brackets, 15.3% Schedule SE, 20% QBI, W-2 SS cap & 1-click `.ics` 1040-ES reminders |
| [Gumroad vs. Lemon Squeezy vs. Paddle vs. Polar vs. Stripe Fee Calc](https://wei1212wei.github.io/creator-fee-calculator/) | Compare net payout per sale, effective fee %, annual MoR savings & reverse target-net prices |
| [2027 Job Offer & Total Comp Comparator](https://wei1212wei.github.io/job-offer-comparator/) | Compare Current Job vs 2 offers by true net hourly pay after tax & commute + counter-offer email |
| [Freelance Contract Generator](https://wei1212wei.github.io/freelance-contract-generator/) | Plain-English agreement with deposit, late fee, revision cap, kill fee & IP-on-payment (print to PDF) |
| [Multi-Currency Freelance Invoice PDF](https://wei1212wei.github.io/freelance-invoice-pdf/) | Zero-watermark A4/Letter invoice PDFs in USD, EUR, GBP, CAD, AUD, TWD & JPY |
| [Freelance Hourly Rate & Quarterly Tax Calc](https://wei1212wei.github.io/freelance-rate-calculator/) | Calculate real billable rates, Q1–Q4 tax reserves & reverse-audit flat-fee offers |

### Taiwan Workplace & Freelancer Tools（繁體中文・純本機不上傳）

| 工具 | 功能說明 |
| :--- | :--- |
| [2027 台灣 ETF 配息「二代健保 2.11% 避稅張數」＆ 54C 實領計算機](https://wei1212wei.github.io/tw-etf-dividend-calc/) | 依單次 54C 達 2 萬扣 2.11% 規定精算免扣安全張數（排除收益平準金）、懸崖扣費警示與 3 檔拆單省費模擬 |
| [2027 台灣綜所稅（115 年度新制）＆ETF 股利 8.5%／28% 比較計算機](https://wei1212wei.github.io/tw-income-tax-calc/) | 115 年度免稅額 10.1 萬與新級距，自動 PK 股利退稅 vs 28% 分開計稅、18 萬租金排富與基本生活費差額 |
| [2027 台灣新制資遣費、離職預告期＆失業給付計算機](https://wei1212wei.github.io/tw-severance-calc/) | 勞動部新制資遣費公式、預告期與預告工資、2027 就保上限 50,600 失業給付與提早就業津貼＋離職範本 |
| [台灣租屋電費新制超收檢核＆18 萬省稅計算機](https://wei1212wei.github.io/tw-rent-electricity-calc/) | 依台電平均電價檢核房東超收＋禮貌對帳 LINE 話術＋18 萬特別扣除額（含 20% 排富）試算 |
| [台灣每月實領薪資、勞退自提 6% 節稅＆加班費計算機](https://wei1212wei.github.io/tw-salary-calc/) | 拆算勞健保自付、自提 6% 省稅額與勞基法第 24 條平日／休息日／國定假日加班費 |
| [台灣接案正式報價單 A4 PDF 產生器](https://wei1212wei.github.io/tw-quote-generator/) | 支援未稅／外加 5%／含稅反推，內建訂金與防改稿條款＋LINE 報價摘要 |
| [台灣勞務報酬單 A4 PDF 產生器](https://wei1212wei.github.io/tw-labor-receipt/) | 自動算 9A/9B/50 扣繳與 2.11% 二代健保、證件浮水印與無浮水印 PDF |
| [台灣身分證影本防盜浮水印工具](https://wei1212wei.github.io/tw-id-watermark/) | EXIF 自動轉正、輕量 `<500KB` JPG 與 A4 PDF 匯出 |
| [台灣年終獎金扣繳 5%＋特休折現計算機](https://wei1212wei.github.io/tw-year-end-calc/) | 試算 88,501 預扣、4 倍投保額健保差額與未休特休換現 |
| [台灣接案實拿與反推報價計算機](https://wei1212wei.github.io/tw-freelance-calc/) | 輸入目標實拿反推含扣繳／二代健保之應報價 |
| [台灣接案防殺價・催款 LINE 話術產生器](https://wei1212wei.github.io/tw-freelance-scripts/) | 6 大情境 × 3 種語氣一鍵複製 |

### Live Chrome Web Store Extensions (MV3)

- **[FixPacket](https://chromewebstore.google.com/detail/aeoneefmlabomggfjonapljhbljdmcfh)** — 1-click screenshot + console error + failed API payload packer for AI coding agents
- **[PromptSlash](https://chromewebstore.google.com/detail/jclkpgodcmhoadkmnmceokpgiacocmod)** — Local-first `/slash` prompt launcher with variables for ChatGPT, Claude & Gemini
