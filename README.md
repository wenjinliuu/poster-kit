# poster-kit

**pastel-poster**：一个把任何话题做成中文信息海报的**通用 AI 技能（Agent Skill）**，适用于 Claude、Codex、Antigravity / Gemini、Cursor 等支持技能或代码执行的 AI 助手。给它资料或让它上网查，它会按海报类型收集信息、选合适的图表，生成「雾彩·清透」卡片版式或「雾彩·开放刊物」长文版式的海报网页，再导出 2 倍高清 PNG。财经（财报、融资、行情、产业链）和日常话题（科普、数据报告、对比评测）都能做。

*A universal AI Agent Skill that turns any topic into a clean Chinese infographic poster (HTML page + 2× high-res PNG): "Misty Pastel" card & open-editorial layouts, 40+ chart and diagram blocks, icons, and official company wordmarks and logos across major global stock markets.*

### 热门专题与开放刊物（`editorial` 版式 · 矢量架构图 · 日常速查）
<p>
<img src="docs/images/nvidia-rack-leasing.jpg" width="24%" alt="AI 算力产业链开放刊物与矢量架构图">
<img src="docs/images/financing-meta.jpg" width="24%" alt="公司事件速览（开放刊物）">
<img src="docs/images/ai-workflow-compare.jpg" width="24%" alt="AI 编程工作流横评">
<img src="docs/images/coffee-caffeine.jpg" width="24%" alt="常见饮品咖啡因与含糖速查">
</p>

### 财经、行情与生活全图鉴（`clear` 清透卡片 · 40+ 图表）
<p>
<img src="docs/images/earnings-skhynix.jpg" width="19%" alt="财报速览">
<img src="docs/images/stock-trend.jpg" width="19%" alt="股价走势与目标价">
<img src="docs/images/capex-stats.jpg" width="19%" alt="数据统计与资金流向">
<img src="docs/images/market-daily.jpg" width="19%" alt="行情日报">
<img src="docs/images/supply-chain.jpg" width="19%" alt="产业链名单">
</p>
<p>
<img src="docs/images/city-life.jpg" width="24%" alt="通用数据报告与全图表">
<img src="docs/images/sleep-guide.jpg" width="24%" alt="健康与科普指南">
<img src="docs/images/etf-holdings.jpg" width="24%" alt="ETF 持仓占比">
<img src="docs/images/global-semis.jpg" width="24%" alt="跨市场名单">
</p>

<sub>除英伟达以租代售专题（公开财报与媒体报道整理）和股价走势（真实日线 + 示例目标价）外，其余财报、融资、日报、城市、咖啡因与 AI 工作流示例均为演示或估算参考数据，仅用于展示版式与图表能力。</sub>

## 能做什么

- **先分析再画**：查到的资料全部记进资料卡（标来源、日期、口径，不做筛选），再找出这次最重要的变化、读者会问的问题，用比较和拆分找原因，写成大纲后才定版块和图，见 [`story.md`](skill/pastel-poster/references/story.md)。
- **十一种海报类型的配方**：财报速览、公司事件、产业链名单、持仓构成、数据统计、行情日报、研报观点、知识科普、通用数据报告、事件始末、对比评测，每种给常问的问题、信息收集清单和常见排法，见 [`recipes.md`](skill/pastel-poster/references/recipes.md)。
- **按“想说明什么”选图**：参考 FT 图表词汇表的九类关系（排序、变化、偏差、占比、相关、分布、流向……）和 AntV 的信息结构，整理成 [`charts.md`](skill/pastel-poster/references/charts.md) 选型表和常见错误清单。
- **两套统一视觉骨架**：统一「雾彩 14 色」与零阴影细线美学，默认提供「雾彩·清透」（`clear`）卡片版式，长文资讯或深度专题可切「雾彩·开放刊物」（`editorial`）去外框杂志版式；抽象商业与产业链逻辑推荐静态 SVG + HTML 矢量架构图。
- **40 多种版块**：
  - 数据图：横条 / 棒棒糖、柱状（分组、堆叠、区间、预估）、折线、环形、堆叠横条（含态度色阶）、散点 / 气泡（四象限）、坡度、哑铃、矩形树、漏斗、雷达、圆环进度、象形方格、桑基、小多图、热力表、偏离条、瀑布（确定 / 可选 / 计划三档）、实际 vs 预期、目标价刻度
  - 信息结构：时间线、步骤、循环、对比（逐项 / 优缺点）、四象限 / SWOT、树、金字塔、卡片、要点标签、提示框
  - 都不合适时可用 `draw` 或静态 `html`（SVG + HTML）自定义图表与架构图，配色和字体自动跟海报一致
  - 见 [`sections.md`](skill/pastel-poster/references/sections.md) 与 [`charts.md`](skill/pastel-poster/references/charts.md)
- **品牌感**：讲某家公司时头部放官方字标（自动从维基共享资源找，找不到按品牌色文字重建），强调色按品牌色同步；提到其他公司时自动带 logo。
- **图标**：要点、步骤、时间线、卡片可以写 Lucide 图标名（1500+ 个），生成时内嵌。
- **行情接口**：`price` 版块只写股票代码，生成时自动取日线（雅虎财经，港股、A 股可回退腾讯行情），画收盘走势或 K 线、均线、成交量、事件标记和目标价喇叭口；多只股票可以自动换算涨跌幅放一张图比较。
- **主题背景物件**：芯片、光模块、服务器、晶圆、数据库、硬币、柱群、电池、楼群、机器人，或用几何块自己拼。
- **真实 logo**：覆盖美股（含 OTC ADR）、A 股、港台、日韩、欧洲核心、澳新加印等全球主要市场 3 万余家公司，代码写 `SZSE:300308`、`7203.T`、`2330.TW` 都行；取不到自动用首字徽章。
- **先网页、后图片**：海报是一张 1080px 宽的网页，页面上能预览、点按钮下载 2 倍高清 PNG；命令行也能直接导出。
- **页面自包含**：字体按用到的字取子集内嵌，html2canvas 内置，不依赖外部资源，国内打开和导出也稳定。
- **有检查**：生成前检查 spec（字段、公司引用、标题字数、分类数），导出有手机窄屏和字体回退两种场景的自动验收。

## 怎么用（任意 AI 都能快速上手）

### 方式 1：复制一段话丢给你的 AI（免安装，直接试用或自动安装）

**直接开画（适合任何能联网或执行代码的 AI）：**

```text
请先读取 https://github.com/wenjinliuu/poster-kit 中的 skill/pastel-poster/SKILL.md，按里面的流程和规范帮我做一张「<你的主题>」中文信息海报（深度资讯优先用 editorial 开放刊物版式），输出网页并导出高清 PNG。
```

**一键安装到你的本地 AI 技能目录（适合 Codex、Claude Code、Antigravity、Cursor 等）：**

```text
请拉取 https://github.com/wenjinliuu/poster-kit，把其中的 skill/pastel-poster 安装到我当前环境的个人技能目录；以后我说“做海报 / 信息图 / 长图”时直接按这个技能执行。
```

### 方式 2：导入压缩包（支持技能上传的客户端）

1. 到 [Releases](../../releases/tag/latest) 下载 `pastel-poster.zip`，在客户端的技能设置里导入（如 Claude 等，只需第一次）。
2. 直接说“做一张 AI 光互连产业链的海报”之类的话，AI 会按 [`SKILL.md`](skill/pastel-poster/SKILL.md) 完成查资料、分析、大纲、生成与导出检查。
3. 技能每次使用前会自动拉取本仓库 `main` 分支最新版，改动推到 `main` 即生效，无需重复上传。fork 后把 `SKILL.md` 第 0 步里的仓库名换成自己的即可。

### 方式 3：本地命令行直接运行

```bash
cd skill/pastel-poster
pip install -r requirements.txt && python3 -m playwright install chromium   # 只生成网页时可以不装

python3 scripts/fetch_logos.py examples/supply-chain.json logos.json
python3 scripts/build_poster.py examples/supply-chain.json logos.json poster.html --standalone --png poster.png
```

打开 `poster.html` 预览，或直接用 `poster.png`。不加 `--standalone` 输出的是适合 Artifact 面板的页面片段。

## 结构

```
poster-kit/
├─ skill/pastel-poster/        技能本体（打包上传的就是这个目录）
│  ├─ SKILL.md                 流程与要点
│  ├─ references/              资料卡与大纲、海报配方、图表选型、版块、配色、风格、版式关卡、logo 规则、spec.schema.json
│  ├─ scripts/
│  │  ├─ fetch_logos.py        取 logo：手工修正版 → logo 仓库 → 可选 TradingView → 首字徽章
│  │  ├─ build_poster.py       spec.json + logos.json → 海报网页（--png 直接出图）
│  │  ├─ render_png.py         海报网页 → PNG
│  │  ├─ validate_spec.py      检查 spec
│  │  ├─ find_wordmark.py      找公司官方字标 SVG
│  │  ├─ fetch_prices.py       取股价日线
│  │  └─ test_export.py        导出验收
│  ├─ assets/                  海报模板、html2canvas
│  └─ examples/                完整示例 spec
├─ assets/logo-overrides/      手工修正的 logo（不打包，取 logo 时在线读取）
├─ docs/images/                README 效果图
└─ .github/workflows/          CI（示例验收）与发布（推 main 自动更新 latest 安装包）
```

## 配置 logo 来源

默认来源是 [wenjinliuu/global-stock-logos](https://github.com/wenjinliuu/global-stock-logos)。可用环境变量换成自己的仓库或修正图目录：

```bash
export POSTER_LOGO_REPOS="me/global-stock-logos@main,wenjinliuu/global-stock-logos@main"
export POSTER_LOGO_OVERRIDES="/path/to/my-overrides,https://raw.githubusercontent.com/me/poster-kit/main/assets/logo-overrides"
```

对某个 logo 不满意：把文件放进 `assets/logo-overrides/`，命名 `{交易所}_{代码}.png` 或 `.svg`（如 `SZSE_300308.png`、`HKEX_700.svg`），推送即可生效。

## 更新

修改 `skill/pastel-poster/` 推到 main 即可：CI 会跑示例验收，已安装的技能下次使用时自动拉到新版；工作流同时更新 Releases 里的 `latest` 安装包，给第一次安装的人用。

## 版权

代码以 [MIT](LICENSE) 协议提供；图标来自 [Lucide](https://lucide.dev)（ISC），生成时按需下载内嵌。公司 logo 归各自所有者，仅用于识别；logo 仓库说明见 [wenjinliuu/global-stock-logos](https://github.com/wenjinliuu/global-stock-logos)。海报内容不构成投资建议。
