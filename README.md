# Home Assistant · Recipkg

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1438099275.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872253001&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

**让设备、状态、自动化和历史记录汇入一套可重建的家居平台配方。**

[![GitHub stars](https://img.shields.io/github/stars/home-assistant/core?style=social)](https://github.com/home-assistant/core)
[![上游许可证](https://img.shields.io/badge/upstream-Apache--2.0-blue)](https://github.com/home-assistant/core/blob/357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b/LICENSE)
[![Recipkg](https://img.shields.io/badge/Recipkg-recipe-5b6ee1)](https://github.com/recipkg/standard-library)

[标准库](https://github.com/recipkg/standard-library) · [重建配方](RECIPE.md) · [构建提示词](BUILD_PROMPT.md) · [验收计划](ACCEPTANCE.md) · [覆盖记录](COVERAGE.md) · [来源与许可](SOURCES.md)

## 核心链路

```mermaid
flowchart LR
    D[设备与外部服务] --> I[集成与配置流程]
    I --> E[设备与实体]
    E --> S[状态机]
    S --> B[事件总线]
    B --> A[触发器 · 条件 · 动作]
    A --> I
    S --> F[仪表盘与控制]
    B --> R[历史记录]
    F --> U[用户与客户端]
```

架构图依据 Home Assistant 官方 Core 文档整理，展示固定目标的核心数据流；它不是运行截图，也不表示本配方已完整重建。

## 固定目标

- 上游：[Home Assistant Core 2026.10.4](https://github.com/home-assistant/core/tree/357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b)
- 提交：`357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b`
- 根许可证：Apache-2.0
- 2026-10-29 星数快照：91,807；随时间变化，不代表配方完整性
- 标准库分类：家居与物联网 / 家居自动化

本仓库只保存 Markdown 配方，不包含 Home Assistant 源码、设备驱动或运行包。当前处于**提取中**：尚未运行上游、执行设备集成验收或独立重建。检查范围和缺口见 [COVERAGE.md](COVERAGE.md)。

## 依赖

| 别名 | 用途 | 边界 |
| --- | --- | --- |
| `quality` | 数据、权限、错误恢复和性能证据合同 | 不是运行时库 |
| `design` | 家庭状态、设备控制和自动化编辑的界面方向 | 递归包含设计基础，不代表 UI 已验收 |

Home Assistant OS、Supervisor、附加组件、移动应用与 Cloud 服务不属于 `home-assistant/core`。设备协议、无线电硬件、凭据和可选外部存储仍需按实际目标补充来源及验收。

## 检查配方包

```sh
out_dir="$(mktemp -d)"
recipkg pack . -o "$out_dir/home-assistant-0.1.0.recipe.tar.gz"
recipkg check "$out_dir/home-assistant-0.1.0.recipe.tar.gz"
recipkg build "$out_dir/home-assistant-0.1.0.recipe.tar.gz" --lang zh-CN --output "$out_dir/build.md"
```

这些命令检查配方材料与递归依赖，不证明 Home Assistant 已经重建或真实设备已验收。
