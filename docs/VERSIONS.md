# 版本与渠道

**一条规则：所有渠道共用一个版本号，逐级递增，不出现分叉版本。** 以前按分支各自递增、版本不对齐
（`main` 0.6.0 / `skillhub` 0.6.2）的做法已经废弃——同一个技能在几个地方显示不同版本，用户分不清
自己装的是哪一版，回滚时也对不上号。

## 渠道

| 渠道 | 产物 | 发布方式 |
|---|---|---|
| 本机 skill（源） | `~/.workbuddy/skills/pan-radar/` | 改完即时生效，唯一可编辑源 |
| WorkBuddy 开放平台 | `dist/pan-radar-<版本>.zip` | 手工上传（图标是表单独立项：`dist/upload-icon.png`，不进包） |
| skillhub.cn | `pan-radar-portable/` | `python dist/channels.py publish skillhub <版本>` |
| GitHub | `gh/pan-radar/` | `python dist/channels.py publish github --message "..."` |
| ClawHub | `dist/build/intl/` | `python dist/channels.py publish clawhub <版本> --changelog "..."` |
| 豆包 / 通用包 | `pan-radar-portable/` | 解压到 agent 的技能目录即可 |

## 发一次版

```bash
# 1. 只改源目录，改完手工把 SKILL.md 的 version 加一
# 2. 一次生成全部产物（WorkBuddy zip / portable / intl）
python dist/channels.py build 1.1.9
# 3. 同一次发布内推完所有渠道，不拖到下一版
python dist/channels.py publish skillhub 1.1.9
python dist/channels.py publish github --message "chore: 同步 1.1.9"
python dist/channels.py publish clawhub 1.1.9 --changelog "改了什么"
# 4. 核对
python dist/channels.py status
```

WorkBuddy 是唯一纯手工的渠道：上传 zip + 重选图标与分类，传完在下面的表里补一行。

## 版本记录

| 版本 | 日期 | 要点 |
|---|---|---|
| 1.1.8 | 2026-12-10 | 宝库改走服务端静态索引：单页 22 条、每查询 1 个请求，D1 行读归零；429 按 `Retry-After` 退避重试 2 次 |
| 1.1.7 | 2026-12-09 | 磁力/电驴降为兜底；宝库权重 +15；组内改三层排序；验链名额优先给第 1 组；修 `--no-verify` 不排序 |
| 1.1.6 | 2026-12-09 | 验链准确性：夸克 41011 判死 + 关键词兜底；表头按实际统计；源故障可见 |
| 1.1.5 | 2026-12-09 | 删去正文开头说明段；显示名「网盘搜索」；六渠道统一到 1.1.5 |

更早的变更写在 `SKILL.md` §十 下对应的条目里。
