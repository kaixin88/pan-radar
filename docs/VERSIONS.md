# 双分支维护规则

本仓库同时维护两个版本，代码逻辑相同，差异只在「示例措辞」与「少量检索偏好词」。

| 分支 | 版本 | 用途 | 分发渠道 |
|---|---|---|---|
| `main` | 0.6.0 | 完整版，自用 / 开源分发 | GitHub |
| `skillhub` | 0.6.2 | 商店上架版，为通过平台内容审核做过收窄 | SkillHub（skillhub.cn） |

## 差异清单（共 6 处）

| # | 位置 | `main` | `skillhub` |
|---|---|---|---|
| 1 | `SKILL.md` §〇 适用边界 | 无此节 | 有，含四类禁止项与拒绝口径 |
| 2 | `SKILL.md` 主场景示例 | 用真实常见作品与软件名（教学效果更好） | 换成公版影片《摩登时代》与开源软件 VLC |
| 3 | `SKILL.md` §七 转存 | 直接执行 | 必须先 `--yes`，否则只打印核对单 |
| 4 | `SKILL.md` §十 内部备注 | 保留原始实测样本名 | 作品名匿名化为「某剧/某作品/某作者」，数据不变 |
| 5 | `radar.py` `KIND_WORDS["软件"]` | 含「绿色版 / 激活 / 免广告 / 去广告 / 纯净版」等词 | 删去这些词，换成「官方版 / 正版 / 开源 / release」+ 开源工具名 |
| 6 | `radar.py` `transfer` / `watch` | 无 `--yes` 门，无授权提示 | 有 `--yes` 门，`watch add` 打印使用边界 |

`references/verification.md` 两版完全一致；`references/sources.md` 仅第 4 项要求的样本名不同。

## 同步规则

**改代码（bug、排序、验链、新源）→ 两边都要改。**

```bash
git checkout main
# 改代码、提交、推
git checkout skillhub
git cherry-pick <main 上的 commit>
# 冲突通常只在 SKILL.md 的示例段与 KIND_WORDS 词表，按上表口径取舍
```

**改措辞、示例、词表 → 只改对应分支，不要互相 cherry-pick。**

## 发布流程

`main`（GitHub）：

```bash
git tag -a v0.6.0 -m "v0.6.0 完整版"
git push origin main --tags
```

`skillhub`（上架 SkillHub）：

```bash
# 1. 把 skillhub 分支的内容同步到 WorkBuddy 技能目录
rsync -a --delete ./ ~/.workbuddy/skills/pan-radar/   # Windows 可用 robocopy /E
# 2. 发布（版本号取 SKILL.md 的 version）
python ~/.skillhub/skills_store_cli.py publish ~/.workbuddy/skills/pan-radar \
  --version 0.6.3 --changelog "本次改了什么"
```

发布后三线审核（`reviewStatus` / `contentAuditStatus` / `securityScanStatus`）会重新排队，
`pending` 期间搜不到、也装不了，属正常。

## 版本号

两版各自递增，**不要求对齐**。SkillHub 只看包内 `SKILL.md` 的 `version` 字段，
GitHub 看 tag。发布前记得同步 `CHANGELOG` 与 `README` 里的版本说明。
