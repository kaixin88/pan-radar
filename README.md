# 网盘搜索神器 · pan-radar

一个 **Agent Skill**：把「帮我找 XX 的网盘链接」变成能直接点开的结果。

检索 → 去重 → 按版本归组 → 逐条验链 → 剔掉失效和缺提取码的 → 提取码拼进链接 → 只给 10 条以内真的能用的。

<p>
<img src="assets/icon-512.png" width="120" alt="icon">
</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB.svg)](https://www.python.org/)
[![Skill](https://img.shields.io/badge/SKILL.md-Agent%20Skills-1C4CE2.svg)](https://agentskills.io)

## 特性

- **多源检索**：同时打多个公开资源站，按结果质量动态调权（源清单见 [`references/sources.md`](references/sources.md)）
- **真验链，不是看字段**：夸克 / 百度 / 阿里走公开匿名接口，不用登录、不用浏览器；站点自报的 `alive` 一律不信
- **按版本归组**：同一部作品的多份分享自动并成一组，规格抽成 `1080p · 中字 · 全36集`，不再是 255 条一模一样的长标题
- **提取码自动拼**：`https://pan.baidu.com/s/xxx?pwd=wdix` 直接可点，不会给你一条要手抄码的链接
- **缺口径的宁可少给**：缺码的、失效的默认剔除；判不出来的（UC / 115 / 迅雷 / 磁力）保留但标为待确认
- **网盘偏好记忆**：说一次「以后只搜夸克」，之后每次自动生效（存在 `~/.pan-radar/prefs.json`，升级不丢）
- **可选联动**：转存到自己网盘、追更订阅（需要本机已登录的网盘 CLI，见 SKILL.md §七/§八）
- **零依赖**：纯 Python 标准库，不装包、不要 API Key、不联网传数据

## 安装

支持所有读取 `SKILL.md` 的 agent（Claude Code / Codex / Cursor / Gemini CLI / **Trae** / WorkBuddy / Copilot …）。

| 客户端 | 放置位置 |
|---|---|
| 通用（跨工具共享） | `~/.agents/skills/pan-radar/` |
| Claude Code | `~/.claude/skills/pan-radar/` |
| Trae | `~/.trae-cn/skills/pan-radar/`（Windows 为 `%userprofile%/.trae-cn/skills`） |
| WorkBuddy | `~/.workbuddy/skills/pan-radar/` |
| 项目内 | `<项目>/.agents/skills/pan-radar/` 或 `<项目>/.trae/skills/pan-radar/` |

```bash
git clone https://github.com/kaixin88/pan-radar.git ~/.agents/skills/pan-radar
```

也可以把整个目录打包成 zip，在客户端「设置 → 技能」里导入。

本仓库的 `SKILL.md` 用的是**标准写法**（脚本相对本技能目录引用，frontmatter 只有 `name` / `description` /
`license` / `allowed-tools` / `metadata`），clone 到上表任一目录即可直接运行，不需要改任何路径。

## 用法

脚本可以单独用，不依赖任何 agent。只用标准库：

```bash
python scripts/radar.py search "关键词"                    # 默认：验链 + 质检 + 最多 10 条
python scripts/radar.py search "词1" "词2" --prefer "1080p,中字"
python scripts/radar.py search "关键词" --pan quark,baidu   # 单次限定网盘
python scripts/radar.py search "关键词" --limit 20 --json   # 给模型判断用
python scripts/radar.py prefs                              # 记住「只搜/不搜哪些盘」
python scripts/radar.py verify "https://pan.quark.cn/s/xxx"  # 单独验链，可批量
python scripts/radar.py transfer "<分享链接>" --check        # 看本机通道能力，不转存
python scripts/radar.py watch add "名称" --total 36          # 追更订阅
python scripts/radar.py cats                                # 分类清单
```

输出示例：

```
### 1. 某部作品（1936） · 6 个版本

| 规格 | 网盘 | 链接 | 日期 |
|---|---|---|---|
| 1080p · 中字 · 修复版 | 夸克 | https://pan.quark.cn/s/xxx | 2026-12-08 |
| 720p · 完整版 | 夸克 | https://pan.quark.cn/s/yyy | 2026-12-07 |
```

## 目录结构

```
pan-radar/
├── SKILL.md              # 技能本体（模型读的指令）
├── scripts/radar.py      # 全部实现，约 2900 行，纯标准库
├── references/
│   ├── sources.md        # 各源接口细节与实测结论
│   └── verification.md   # 验链判定口径（各网盘的返回码含义）
└── assets/               # 图标
```

## 两个分支

| 分支 | 用途 | 说明 |
|---|---|---|
| `main`（默认） | 完整版 · 跨 agent 通用 | 示例用真实作品与软件名，词表完整；脚本相对路径引用，任何客户端可直接跑 |
| `skillhub` | 商店上架版 | 为通过平台内容审核，示例与检索偏好词做了收窄；沿用 WorkBuddy 的 `{baseDir}` 约定 |

差异清单与同步规则见 [`docs/VERSIONS.md`](docs/VERSIONS.md)。**两个分支的代码逻辑相同**，差异集中在示例文案与少量词表。

## 免责声明

本项目**不托管、不存储、不分发任何文件**，只对公开网页上已有的分享链接做检索、去重与可用性检查。

- 使用者应自行确认对获取的内容拥有合法权利（自有、已获授权，或本身属于公开许可 / 公有领域）
- 请遵守所在地法律法规与各网盘的服务条款
- 喜欢某部作品请通过官方渠道支持作者
- 项目不对第三方站点的内容与可用性负责；站点随时可能失效

## License

[MIT](LICENSE)
