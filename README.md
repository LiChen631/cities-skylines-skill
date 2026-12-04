# Cities: Skylines 自主城市规划技能

通过本地 Agent Bridge API 驱动 Cities: Skylines 1：读取城市真实状态（问题/设施/路网/分区/经济），规划并建造道路、划分用地、放置建筑、调整税率与速度、存档校验。不使用截图/OCR/鼠标模拟。

## 内容

共 **1** 个技能：

| 技能 | 说明 |
|---|---|
| `cities-skylines-autonomous-builder` | Operate a running Cities: Skylines 1 city through the Skylines Agent Bridge localhost API — read real city state (problems, facilities, networks, zoning, econom |

## 安装

技能是纯 Markdown + 脚本的目录（`SKILL.md` + 可选 `scripts/`），任何支持 Agent Skills 的客户端都能用。

### Codex

```bash
# 用户级（所有项目可用）
git clone https://github.com/<your-org>/cities-skylines-skill.git /tmp/cities-skylines-skill
cp -r /tmp/cities-skylines-skill/skills/* ~/.agents/skills/

# Windows PowerShell
git clone https://github.com/<your-org>/cities-skylines-skill.git $env:TEMP\cities-skylines-skill
Copy-Item $env:TEMP\cities-skylines-skill\skills\* $env:USERPROFILE\.agents\skills\ -Recurse
```

### Claude Code

把 `skills/<name>/` 复制到 `~/.claude/skills/`（或项目的 `.claude/skills/`）。

## 技能之间如何协作

技能通过 `SKILL.md` 里的 description 自动匹配触发，也可以显式点名（如 `$codex-cli-calling`）。
编排型技能（`*-orchestrator`）会调用其它技能，建议整包安装，不要只装单个。

## 许可

MIT，见 `LICENSE`。
