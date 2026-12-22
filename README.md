# automated-testing

通用自动化分层测试技能，基于 `playwright-best-practices` 与项目实测经验整理，支持 Playwright E2E、接口/契约测试，并落地到所在项目的测试输出物与归档规范。

## 核心能力

- **分层策略**：Vue3/Vite 单元与组件（Vitest 建议）、Java/Spring Boot 服务层（JUnit5/MockMvc/Testcontainers 建议）、Playwright E2E 与接口契约（Swagger Parser + Ajv）。
- **工程规范**：POM/fixtures、稳定选择器与 web-first 断言、独立数据与自清理、串行隔离、flaky 诊断、CI 报告。
- **安全门禁**：默认 `ALLOW_MUTATION=0` 只读，写操作仅在授权沙箱与专用测试数据下开启；凭证来自 `.env`，Token 仅在内存中，证据先裁剪脱敏。
- **输出物规范**：按目标项目 `docs/测试/` 目录归档方案、模块报告、xlsx 用例（保留历史版本）、证据与人工测试问题反馈表。

## 目录结构

```
automated-testing/
├── SKILL.md                              # 主流程、分层策略、写操作门禁与输出物速查
├── references/
│   ├── playwright-patterns.md            # Playwright 模式与契约校验
│   ├── project-outputs.md                # 输出物目录、xlsx 列结构与报告模板
│   └── backend-and-vue-testing.md        # Vue3 与 Java 分层补测建议
└── evals/evals.json                      # 评测提示词
```

## 使用

将该目录放入所用 Agent 的 skills 目录（如 `~/.agents/skills/automated-testing` 或项目 `.opencode/skills/automated-testing`），在涉及测试方案、用例、Playwright 自动化、契约校验、报告与问题登记的任务中自动触发。

## 许可

MIT License，见 `LICENSE`。
