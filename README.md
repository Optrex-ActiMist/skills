# Skills

个人 Agent 技能目录 · [单独安装](#单独安装) · [通用技能](#通用技能) · [Firecrawl 系列](#firecrawl-系列)

## 单独安装

以下命令会全局安装中文润色技能 `humanizer-zh-cn`，当前用户的所有项目都可使用。

```bash
npx skills add Optrex-ActiMist/skills --skill humanizer-zh-cn -g
```

去掉 `-g` 即可仅安装到当前项目。安装其他技能时，将 `--skill` 后的名称换成下表中的技能名即可。

## 通用技能

| Skill | 用途 |
|---|---|
| [be-delusional](be-delusional/SKILL.md) | 在保留关键约束的前提下，探索更大胆的方案并设计验证方法。 |
| [extract-taste](extract-taste/SKILL.md) | 从网站、图片或视频中提取配色、字体和布局，用可运行的代码展示设计风格。 |
| [humanizer-zh-cn](humanizer-zh-cn/SKILL.md) | 润色中文，去掉模板化表达，保留原意和事实。 |

## Firecrawl 系列

这三个技能可以单独使用，共用同一个 [Firecrawl CLI](https://github.com/firecrawl/cli)。首次使用前，请先准备好 Node.js 22 或更高版本和 npm，然后在终端安装 CLI、登录并检查状态。

```bash
npm install -g firecrawl-cli
firecrawl login
firecrawl --status
```

| Skill | 用途 |
|---|---|
| [firecrawl-lead-gen](firecrawl-lead-gen/SKILL.md) | 筛选潜在买家和采购决策人，区分实际采购、明确求购与推测需求，并排除已有名单。 |
| [firecrawl-crawl](firecrawl-crawl/SKILL.md) | 从一个网站或栏目发现并批量抓取关联页面，可限制路径、深度和页数。 |
| [firecrawl-scrape](firecrawl-scrape/SKILL.md) | 从已知网址或动态页面提取正文，按统一字段批量整理产品、规格等信息。 |
