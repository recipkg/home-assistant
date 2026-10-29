# Home Assistant Core 来源与许可记录

## 固定上游

- 项目：[home-assistant/core](https://github.com/home-assistant/core)
- 版本：[2026.10.4 发布页](https://github.com/home-assistant/core/releases/tag/2026.10.4)
- 固定提交：[`357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b`](https://github.com/home-assistant/core/tree/357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b)
- 根许可证：[固定提交 LICENSE](https://github.com/home-assistant/core/blob/357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b/LICENSE)，Apache-2.0。第三方集成、前端资产、图标、字体、设备 SDK 和服务条款需分别核对；本记录不是法律意见。
- GitHub API 于 2026-10-29 查询：91,807 stars、仓库大小 927,570 KB。数字只是当日快照，不代表覆盖率、运行用户或质量。

## 固定提交源码入口

- [README 与项目边界](https://github.com/home-assistant/core/blob/357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b/README.md)
- [核心对象、事件总线与状态机 `homeassistant/core.py`](https://github.com/home-assistant/core/blob/357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b/homeassistant/core.py)（GitHub API blob `4887d7003281b3c7447484acd32efbe2db8d45fb`）
- [配置项与集成设置 `homeassistant/config_entries.py`](https://github.com/home-assistant/core/blob/357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b/homeassistant/config_entries.py)（blob `a1848f3dceab65aa07198deb72232af4d3271434`）
- [自动化运行与轨迹入口](https://github.com/home-assistant/core/blob/357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b/homeassistant/components/automation/__init__.py)（blob `9cf80728504bf97fe38d6865ef1a28a7ebb7b4a0`）
- [Recorder 集成入口](https://github.com/home-assistant/core/blob/357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b/homeassistant/components/recorder/__init__.py)（blob `258df520e891b7e38a07920d452e5bef354811aa`）

源码入口用于定点检查，不代表已审阅整个提交、所有组件或测试。

## 官方架构与行为文档

以下 Home Assistant 官方资料在 2026-10-29 查阅。在线文档会更新，不能自动视为与固定源码提交一致：

- [Inside Home Assistant Core：组件架构与数据流](https://contributors.home-assistant.io/architecture/core/)
- [How Core works：事件循环、事件、状态与 API](https://contributors.home-assistant.io/core/internals/)
- [配置流程与集成文档入口](https://developers.home-assistant.io/docs/creating_component_index/)
- [Events：事件总线与状态变化](https://www.home-assistant.io/docs/configuration/events/)
- [Automating Home Assistant](https://www.home-assistant.io/docs/automation/)
- [Understanding automations：触发、条件与动作](https://www.home-assistant.io/docs/automation/basics/)
- [Automation triggers](https://www.home-assistant.io/docs/automation/trigger/)
- [Areas：设备和实体的物理空间组织](https://www.home-assistant.io/docs/organizing/areas/)
- [2026.10 发布说明](https://www.home-assistant.io/blog/2026/10/07/release-202610/)

## Recipkg 依赖

| 别名 | 固定来源 | 作用与边界 |
| --- | --- | --- |
| `quality` | [Recipkg `recipes/software-quality`](https://github.com/recipkg/recipkg/tree/7f05425ae9843b7e8ce15cb80917977eedb36bdd/recipes/software-quality)，提交 `7f05425ae9843b7e8ce15cb80917977eedb36bdd` | 重建质量、数据、权限、错误恢复和性能证据合同；不是运行时服务。 |
| `design` | [recipkg/design-directions](https://github.com/recipkg/design-directions/tree/6fdba350d1effa2d50dc0185095bb91ca7a699ee)，提交 `6fdba350d1effa2d50dc0185095bb91ca7a699ee` | 形成适合家庭控制与状态浏览的界面方向；递归包含 `design-foundations` 提交 `8c5bf1f1e40719789cf51bc0dfd8f5aeecae0538`。不是 Home Assistant 运行依赖或设计验收结果。 |

未发现已核实的 Recipkg 数据库、队列或设备协议配方能直接满足目标版本所需兼容接口。具体外部设备、数据库、服务、凭据和硬件应列为待提炼依赖或独立运行前提，不要用无关配方填充 manifest。
