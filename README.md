<p align="center">
  <h1 align="center">📜 Classical Chinese Skills</h1>
  <p align="center">
    汉语言文学专业 AI 技能集 · Digital Humanities
    <br>
    <img src="https://img.shields.io/badge/学科-汉语言%20%7C%20古文字%20%7C%20音韵学-blue" alt="Subject">
    <img src="https://img.shields.io/badge/平台-Qoder%20%7C%20Claude%20%7C%20Codex%20%7C%20Kimi%20%7C%20DeepSeek-green" alt="Platform">
    <img src="https://img.shields.io/badge/体系-王力《古代汉语》-orange" alt="System">
  </p>
</p>

---

## 🎯 这是什么

一套**汉语言文学专业真实可用**的 AI 技能集——把古文字学的专业方法（训诂、音韵、句读、格律）变成可复用的 AI 指令，让任何大模型都能胜任汉语言专业任务。

全部基于 **王力《古代汉语》语法体系**（虚词/词类活用/特殊句式），覆盖汉语言文学本科核心能力。**最近更新：2026-12-23**（同步新版在线工具、音韵数据口径与引证规范）。

---

## 📦 12 项核心技能

| # | 技能 | 用途 | 依据 |
|---|---|---|---|
| 1 | `/classical` | 📜 半文半白写作 | 王力《古代汉语》虚词/活用/句式 |
| 2 | `/shuowen` | 🔍 说文解字查字 | 大徐本《说文解字》540 部首 + 古文字纠正 |
| 3 | `/pingze` | 📐 诗词格律检测 | 王力《诗词格律》 |
| 4 | `/juandu` | 📖 古籍句读 | 语法断句原则、语气词 |
| 5 | `/shengyun` | 🗣 声韵学查询 | 《广韵》音系、王力上古音、《广韵形声考》 |
| 6 | `/yinyun` | 🗣 音韵学工具箱 | 《广韵》206 韵 + 王力三十韵部 |
| 7 | `/xungu` | 📚 训诂对照 | 黄侃/王力训诂学 |
| 8 | `/jingdian` | 🏛 经学引证 | 《十三经注疏》及经典整理本 |
| 9 | `/yitizi` | 🔤 异体通假字 | 王力《古代汉语》通假字表 |
| 10 | `/zhuanshu` | ✍️ 说文篆书转写 | 《说文》小篆字形 |
| 11 | `/wenxian` | 🏛 文献学工具箱 | 黄侃/王力文献学、《四库全书》经部 |
| 12 | `/hanzi` | 📜 汉字学工具箱 | 徐铉本《说文解字》《汉语大字典》 |

> 另附 `guji-tools`（古籍 OCR/批量识别/归类/字频工具）与 `guides/` 使用指南：<https://github.com/Ivan666jjj/guji-tools>

---

## 🚀 快速使用

### 方式一：复制即用（任意平台）

将 `SKILL.md` 或 `*-prompt.md` 内容粘贴给任意 AI（Qoder / Claude / Codex / Kimi / DeepSeek / ChatGPT）即可启用对应能力。

### 方式二：作为 Skill 安装

```bash
git clone https://github.com/Ivan666jjj/classical-chinese-skills.git
# 将各技能目录放入你的 skills 目录（例如 ~/.qoder-cn/skills/ 或 ~/.claude/skills/）
```

---

## 🧠 专业特色

- **依王力语法体系**：每个技能的判断标准有明确学理依据（非"感觉"）
- **覆盖本科全课程**：从《古代汉语》到《音韵学》到《文字学》
- **可迁移**：同一套技能适配主流大模型平台
- **不编造**：引文、拟音、字形结论要求标明来源与体系；上古音/中古音均为学术拟音而非历史实测音
- **实战打磨**：来自作者本人古文字专业的学习研究真实使用

---

## 🔗 配套在线工具（2026-12）

| 工具 | 地址 |
|---|---|
| 数字人文门户 | <https://digital-humanities.pages.dev/> |
| 一个字的一生（字形演变 + 现代/中古/上古三音） | <https://yigezi-life.pages.dev/> |
| 诗文古音（诗经/楚辞/唐宋） | <https://shijing-guyin.pages.dev/> |
| 篆书卡片 / 抽象画 / 表情包 | <https://zhuanshu-tools.pages.dev/> |
| 明清女性作家数据库 | <https://mingqing-women-authors.pages.dev/> |
| 秦汉简牍字形检索 · 汉简卷 | <https://jiandu-han.pages.dev/> |
| 圆明园数字复原计划 | <https://ymy-restoration.pages.dev/> |

---

## 📄 文档

- `browser-extension/` — 浏览器插件（汉典拦截等）
- 各技能目录含完整说明（what/how/example/note）

## 📜 License

MIT License. Copyright © 2026 严小焕 · 中国人民大学 汉语言文学
