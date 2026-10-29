# Home Assistant Core 家居自动化配方

```toml
format = "recipkg/1"

[package]
name = "home-assistant"
version = "0.1.0"
kind = "software"
description = "本地优先的智能家居平台：整合设备与服务，以实体状态、事件和自动化协调家庭工作流。"
entry = "BUILD_PROMPT.md"

[dependencies.quality]
git = "https://github.com/recipkg/recipkg.git"
rev = "7f05425ae9843b7e8ce15cb80917977eedb36bdd"
subdir = "recipes/software-quality"

[dependencies.design]
git = "https://github.com/recipkg/design-directions.git"
rev = "6fdba350d1effa2d50dc0185095bb91ca7a699ee"
```

固定目标是 `home-assistant/core` 的 2026.10.4，提交 `357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b`，上游根许可证为 Apache-2.0。来源、许可、依赖和观察范围记录在 `SOURCES.md` 与 `COVERAGE.md`。

目标是重建 Home Assistant Core 的用户可见行为：通过集成接入设备和服务，把它们呈现为可管理的实体；以状态机和事件总线连接仪表盘、自动化和历史记录。当前配方仍处于提取阶段；未检查的集成、权限、API、前端和恢复行为不能视为已覆盖。

`quality` 是数据完整性、权限、代码质量与性能证据合同，不是运行时库。`design` 用于选择适合家庭控制、自动化编辑和高信息密度状态浏览的产品界面方向，并递归包含设计基础。Home Assistant OS、Supervisor、附加组件、官方移动应用和 Home Assistant Cloud 不属于 `home-assistant/core` 仓库的重建范围；详见 `BUILD_PROMPT.md`。
