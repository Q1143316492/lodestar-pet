# lodestar-pet

从 lodestar 拆出来的桌宠项目：常驻屏幕的 Electron 窗口 + Claude Code 钩子 + 本机大脑。

## 目录

| 路径 | 是什么 |
|---|---|
| [`agent/`](agent/) | 桌宠本体：`client/pet/`（界面）、`hooks/`（事件来源）、`server/pet-brain/`（大脑） |
| [`docs/workflow/verify/pet/`](docs/workflow/verify/pet/) | 回归验证手册：起隔离实例、驱动、取证、收场 |
| [`docs/workflow/formal/pet-turn/`](docs/workflow/formal/pet-turn/) | `brain.py` 回合生命周期的 TLA+ 检查 |
| [`docs/workflow/maps/`](docs/workflow/maps/) | 设计决策记录：钩子接入、仓库合并、接大脑 |

操作说明（启动 / 关闭 / 改设置 / 装钩子 / 排查）在 lodestar 技能库的 `cwl-pet` 技能里。安装与开机自启见 [`agent/README.md`](agent/README.md)。

## 关于 wo-agent

`agent/server/wo-agent` 原为 lodestar 的 git submodule（上游 `Q1143316492/wo-agent` 的 `lodestar` 分支）。拆出时保留为独立克隆（`.git` 目录在 `agent/server/wo-agent/.git`），含 `.venv` 与 `.vendor`。把本目录初始化成新仓库时，决定它继续做嵌套独立仓库还是重新登记为 submodule——后者需先移走或删除该 `.git`，再 `git submodule add`。
