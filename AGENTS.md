# Home Assistant · Recipkg 配方维护

- 固定目标为 Home Assistant Core 2026.10.4、提交 `357cae5c598dfcd7a0ea7dc5b1facccd4ec6037b`。新主张必须注明固定来源、版本及观察方法。
- 先读 `RECIPE.md`、`BUILD_PROMPT.md`、`ACCEPTANCE.md`、`COVERAGE.md` 与 `SOURCES.md`。
- `COVERAGE.md` 中的缺口是当前工作范围；不能删除未覆盖项或将计划写成结果。
- 区分源码检查、在线文档、上游运行、独立重建、浏览器/设备验收和性能测量。
- 本配方归档只提交 UTF-8 Markdown；不得添加 Home Assistant 实现源码、设备固件、二进制、真实凭据、网络配置或安装钩子。
- 设计和质量依赖是重建合同，不是 Home Assistant 的运行时服务。
- 设备控制测试应使用隔离模拟器；未经用户明确要求，不操作真实门锁、开关或住宅设备。
