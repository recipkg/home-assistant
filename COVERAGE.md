# 来源覆盖与验证状态

**状态：提取中。** 固定目标为 Home Assistant Core 2026.10.4；只检查了部分核心源码入口和官方资料。没有完整克隆上游仓库、启动 Core、运行上游测试或独立重建。

## 固定来源

- 上游：[home-assistant/core](https://github.com/home-assistant/core)
- 发布版：[2026.10.4](https://github.com/home-assistant/core/releases/tag/2026.10.4)
- 固定提交：[`357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b`](https://github.com/home-assistant/core/tree/357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b)
- 根许可证：[Apache-2.0](https://github.com/home-assistant/core/blob/357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b/LICENSE)
- GitHub API 元数据于 2026-10-29 查询为 91,807 stars、仓库大小 927,570 KB；这是日期快照，星数和仓库大小都不代表质量或配方覆盖。

## 已观察

- 官方 Core 架构文档将系统描述为 Python Core 应用，包含事件循环、`hass` 对象、状态机、事件总线、动作注册表、实体/设备/区域注册表、集成和 recorder。集成写入实体状态后，状态变化事件通知前端、历史与自动化订阅者。
- 固定提交 `homeassistant/core.py` 中存在 `HomeAssistant`、`EventBus` 和 `StateMachine` 实现入口；本次检查了这些类型及事件相关定义，不等于审阅了整个核心实现。
- 固定提交 `homeassistant/config_entries.py` 包含配置项加载状态与集成 `async_setup_entry` 路径；本次没有穷举所有配置流程、迁移和失败分支。
- 固定提交 `homeassistant/components/automation/__init__.py` 暴露自动化实体和触发处理入口，并关联自动化运行轨迹；本次结合官方文档核对触发、条件和动作基本语义，未覆盖所有构建块与集成扩展。
- 固定提交 `homeassistant/components/recorder/__init__.py` 包含 recorder 集成启动路径；未检查全部存储、查询、清理和数据库迁移实现。
- 官方文档说明触发器在事件发生时启动，条件检查当前状态，满足条件后动作执行；自动化支持多类目标和运行轨迹。此处是在线文档描述，不代表固定版运行已验证。
- GitHub 官方仓库元数据确认 2026.10.4 发布标签、提交、Apache-2.0 根许可证、星数和仓库规模。

## Recipkg 依赖审阅

- `quality`：Recipkg 提交 `7f05425ae9843b7e8ce15cb80917977eedb36bdd` 的 `recipes/software-quality`，为数据完整性、权限、模块边界、错误恢复和性能证据提供合同；不是 Core 运行时依赖。
- `design`：[`recipkg/design-directions`](https://github.com/recipkg/design-directions/tree/6fdba350d1effa2d50dc0185095bb91ca7a699ee)，固定提交 `6fdba350d1effa2d50dc0185095bb91ca7a699ee`，递归依赖 `design-foundations` 提交 `8c5bf1f1e40719789cf51bc0dfd8f5aeecae0538`。用于家庭状态总览、设备控制、配置流程和自动化编辑的产品化设计；不表示 UI 已实现或验收。
- 未添加数据库、队列或设备协议配方：当前标准库候选没有被核实为 Home Assistant 固定版所需接口的兼容实现。此类服务或设备属于待提炼配方或外部运行前提，不作为已解决依赖。

## 未覆盖与未知

- 未审阅所有 `homeassistant/components/` 内置集成、设备协议、发现过程、认证要求和对应测试；集成总量及支持矩阵尚未从固定提交导出。
- 未完整还原 HTTP/WebSocket API、前端资源和兼容性；未检查用户/权限、认证、令牌、会话及跨用户访问的完整矩阵。
- 未验证首次设置、YAML 与配置流程交互、配置迁移、集成卸载、网络错误、重试与恢复。
- 未验证实体/设备/区域/楼层/标签注册表全部生命周期、用户覆盖与清理语义。
- 未验证自动化所有触发器/条件/动作、脚本和场景、并发模式、等待/重启、重试和部分失败语义。
- 未验证仪表盘、前端、历史统计、Recorder 数据库、备份、升级/降级、性能、可扩展性、低资源设备和安全性。
- Home Assistant OS、Supervisor、附加组件、官方移动应用和 Home Assistant Cloud 是本配方外部产品/服务；不将其覆盖误报为 Core 行为。
- 没有真实设备、云服务凭据、外部数据库或无线电硬件的运行观察；无法据此承诺离线工作或特定协议兼容。

Recipkg 包检查只验证配方归档和依赖材料，不会填补以上缺口，也不证明软件已重建。
