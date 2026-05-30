# 贴图号内容工坊 · Image Post Builder

[English](#english) | [中文](#chinese)

---

<h2 id="english">English</h2>

Generate a complete WeChat image-post package in one shot: trending topics → user picks topic → flexible article writing → HTML card generation → auto screenshot → Xiaohongshu-style caption → archive. From idea to publish-ready folder.

### What It Does

| # | Feature | Description |
|---|---------|-------------|
| 1 | **Trending Topic Discovery** | Searches current trending topics and presents 3-5 curated picks aligned with your account positioning |
| 2 | **Flexible Article Writing** | Writes articles adapted to each topic's tone — no rigid template, structure follows the idea |
| 3 | **HTML Card Generation** | Generates WeChat image cards (750px width) with auto-matched color palette and typography |
| 4 | **Auto Screenshot** | Renders each card to PNG via Playwright for drag-and-drop publishing |
| 5 | **Caption Writing** | Produces Xiaohongshu-style captions with hook, intro, body, and hashtags |
| 6 | **Auto Archive** | Saves everything to `YYYYMMDD_topic/` under your content directory |

### Installation

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/ReiSei0824/image-post-builder.git ~/.claude/skills/image-post-builder
```

Or add it as a submodule if you already track your skills in git:

```bash
cd ~/.claude/skills
git submodule add https://github.com/ReiSei0824/image-post-builder.git image-post-builder
```

### Usage

Trigger the skill by mentioning any of these phrases in Claude Code:

**Chinese triggers:**
- 完成本周贴图号发布 / 发这周的贴图号 / 帮我写一条贴图号
- 看看本周贴图号热点 / 贴图号有什么选题
- 做一组图文卡片 / 生成贴图内容
- 看看本周热点（will ask you to clarify: image-post or skill-dev）

### Workflow

```
[Trending Topics] → [User Picks Topic] → [Write Article] → [Generate HTML Cards] → [Auto Screenshot] → [Write Caption] → [Archive]
```

1. **Step 0 — Disambiguation**: If the user says "看看本周热点" without specifying, ask whether it's for image-post content or Skill development
2. **Step 1 — Trending Topics**: WebSearch for trending topics, present 3-5 picks with angle, fit score, and source
3. **Step 2 — Write Article**: Flexible structure adapted to topic tone, 300-600 words, written in `article.md`
4. **Step 3 — Generate HTML Cards**: 5-7 cards at 750px width, auto-matched style (4 preset palettes), saved as `wechat-cards.html`
5. **Step 4 — Auto Screenshot**: Render each card via Playwright to `配图/` folder as PNGs
6. **Step 5 — Write Caption**: Xiaohongshu-style caption with title, hook, body, and hashtags
7. **Step 6 — Archive**: Save to `C:\Users\49337\OneDrive\Desktop\深度视频文案\YYYYMMDD_topic\`

### Scope

- **Does**: Topic discovery → article writing → HTML card generation → auto screenshot → caption writing → file archiving
- **Does NOT**: Topic angle design (use hook-angle-lab), actual platform publishing (use xiaohongshu-auto or manual)

---

<h2 id="chinese">中文</h2>

从选题确认到完整发布包的全链路自动化。输出一个可直接用于微信贴图号发布的文件夹，内含文章、HTML 卡片、自动截图和配文。

### 功能

| # | 功能 | 说明 |
|---|------|------|
| 1 | **热点发现** | 自动搜索本周热门话题，结合账号定位筛选 3-5 个选题 |
| 2 | **灵活写作** | 根据选题调性适配文章结构，不套固定模板，300-600 字 |
| 3 | **HTML 卡片** | 生成 750px 宽微信贴图卡片，4 套配色风格自动匹配 |
| 4 | **自动截图** | 通过 Playwright 渲染每张卡片为 PNG，直接拖拽发布 |
| 5 | **配文撰写** | 小红书风格配文，含标题、导语、正文、话题标签 |
| 6 | **自动归档** | 按 `YYYYMMDD_主题` 存入深度视频文案目录 |

### 安装

```bash
# 克隆到 Claude Code 技能目录
git clone https://github.com/ReiSei0824/image-post-builder.git ~/.claude/skills/image-post-builder
```

如果你已经在用 git 管理 skills 目录：

```bash
cd ~/.claude/skills
git submodule add https://github.com/ReiSei0824/image-post-builder.git image-post-builder
```

### 使用方式

在 Claude Code 中说以下任一关键词即可触发：

- 完成本周贴图号发布 / 发这周的贴图号 / 帮我写一条贴图号
- 看看本周贴图号热点 / 贴图号有什么选题
- 做一组图文卡片 / 生成贴图内容
- 看看本周热点（会追问：贴图号热点还是 Skill 开发热点）

### 工作流

```
[热点抓取] → [用户选题] → [写文章] → [生成HTML卡片] → [自动截图] → [写配文] → [归档]
```

1. **Step 0 — 歧义处理**：用户只说「看看本周热点」时，追问是贴图号内容热点还是 Skill 开发热点
2. **Step 1 — 热点抓取**：WebSearch 搜索热门话题，输出 3-5 个选题含角度、匹配度、来源
3. **Step 2 — 写文章**：灵活结构适配选题调性，300-600 字，写入 `article.md`
4. **Step 3 — 生成 HTML**：5-7 张 750px 宽卡片，4 套风格自动匹配，保存为 `wechat-cards.html`
5. **Step 4 — 自动截图**：Playwright 逐张渲染 PNG 至 `配图/` 文件夹
6. **Step 5 — 写配文**：小红书风格，含标题+导语+正文+话题标签
7. **Step 6 — 归档**：存入 `C:\Users\49337\OneDrive\Desktop\深度视频文案\YYYYMMDD_主题\`

### 范围界定

- **做什么**：热点发现 → 文章写作 → HTML 卡片生成 → 自动截图 → 配文撰写 → 文件归档
- **不做什么**：选题角度策划（用 hook-angle-lab），实际发布到平台（用 xiaohongshu-auto 或手动）

---

## File Structure

```
image-post-builder/
├── SKILL.md
├── README.md
```

## License

MIT
