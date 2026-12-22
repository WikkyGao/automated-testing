# 前端 Vue3+Vite 与后端 Java/Spring Boot 分层测试建议

当前项目自动化资产集中在 Playwright UI E2E 与接口契约层；以下为补齐低层测试的建议，避免所有校验都压到 E2E。

## Vue3 + Vite（前端单元/组件）

- 推荐 Vitest + Vue Test Utils；E2E 仍选 Playwright（与 `vuejs-ai/skills/vue-testing-best-practices` 一致）。
- 黑盒思路：测组件对外表现（props 输入、emit、渲染结果、用户事件），不依赖内部实现细节；避免只靠快照断言。
- 常见坑：
  - 异步更新用 `await flushPromises()` / `nextTick`，避免竞态；
  - composable 依赖生命周期或 `inject` 时用 wrapper 组件承载；
  - Pinia 在测试中显式 `setActivePinia(createPinia())` 或挂载插件；
  - 异步 `setup` 用 Suspense 包装；`Teleport` 弹窗内容需查挂载目标（如 `document.body`）。
- 与项目结合：权限、弹窗、选择器等关键交互规则可先在组件层验证，再在 E2E 验证跨页面链路。

## Java / Spring Boot（后端服务层）

- 单元测试：JUnit 5 + Mockito，覆盖权限判定、枚举校验、业务计算等核心规则。
- Web 层：MockMvc 校验业务接口与授权接口的 HTTP 状态码、参数校验、错误码与响应结构；与假定 OpenAPI 对齐，避免契约漂移。
- 集成测试：Testcontainers（MySQL/Redis 等）验证落库字段、权限回收后的数据可见性、并发与幂等；不要依赖外部测试环境的共享数据。
- 数据一致性协作：后端集成测试保障「接口写入 → 数据库字段」；Playwright E2E 保障「接口写入 → UI 可见」，两层互补，不重复堆断言。

## 与假定 OpenAPI 的协同

后端正式 Swagger/Apifox 接入后，按以下顺序校准：假定 OpenAPI 契约文件 → 后端 MockMvc 契约断言 → Playwright 接口用例（`API-{编号}`）与 Ajv Schema → 测试方案中的枚举/错误码说明；有产品需求口径变化按项目 `AGENTS.md` 的需求变更联动约定登记需求变更记录表。
