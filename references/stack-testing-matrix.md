# 各技术栈分层测试映射与专属坑位

先读项目的构建文件与依赖清单确定技术栈，再按对应段落给建议；不要把某一栈的工具当默认选型。所有层共用两条原则：测试金字塔（优先低层覆盖逻辑与契约，E2E 只验证关键链路与跨端一致性）；后端集成测试保障「接口写入 → 数据库字段」，Playwright E2E 保障「接口写入 → UI 可见」，两层互补、不重复堆断言。

## 通用黑盒原则（前端单元/组件）

测组件对外表现（props 输入、emit、渲染结果、用户事件），不依赖内部实现细节；避免只靠快照断言。异步更新用 `await flushPromises()` / `nextTick` 避免竞态；依赖生命周期或 `inject` 的 composable/hook 用 wrapper 组件承载；状态库在测试中显式重置或挂载插件；异步 `setup` 用 Suspense 包装；`Teleport`/Portal 弹窗内容需查挂载目标（如 `document.body`）。

## 前端栈映射

| 栈 | 单元/组件工具 | 专属注意 |
|---|---|---|
| Vue3 + Vite | Vitest + Vue Test Utils | `setActivePinia(createPinia())`、`Teleport` 挂载目标、异步 `setup` 用 Suspense、Pinia/Teleport/异步 setup 先在组件层验证再进 E2E |
| React | Vitest 或 Jest + Testing Library | 以用户可见语义查询（`getByRole`/`getByLabelText`），避免测试内部 state；异步用 `findBy*` / `waitFor` |
| Angular | Jasmine/Karma 或 Vitest | TestBed 注入与 AsyncPipe/Zone 异步刷新；组件输入输出契约优先于 DOM 结构 |

## 后端栈映射

| 栈 | 单元 / Web 层 / 集成层 | 专属注意 |
|---|---|---|
| Java / Spring Boot | JUnit 5 + Mockito；MockMvc；Testcontainers（MySQL/Redis） | MockMvc 校验 HTTP 状态码、参数校验、错误码与响应结构；集成测试验证落库字段、权限回收后的可见性、并发与幂等 |
| Node / NestJS / Express | Vitest 或 Jest；Supertest；Testcontainers | 用 `app.getHttpServer()` 驱动 Supertest；E2E 请求封装与契约断言共用同一套鉴权头捕获逻辑 |
| Python / Django / FastAPI | pytest；pytest-django / DRF APITestCase 或 httpx ASGITransport；pytest-docker / Testcontainers | Django 用 `pytest.mark.django_db` 与 `APIClient`；FastAPI 用 `TestClient`/`httpx.AsyncClient` 配依赖覆盖； migrations 与事务回滚隔离数据 |
| Go | 标准 `testing` + testify；`httptest`；testcontainers-go | 用 `httptest.NewServer` 校验路由与中间件；集成测试通过 `t.Cleanup` 清理容器与数据 |

所有后端栈均不依赖外部测试环境的共享数据；Web 层与假定 OpenAPI 对齐，避免契约漂移。

## 与假定 OpenAPI 的协同

后端正式 Swagger/Apifox 接入后，按以下顺序校准：假定 OpenAPI 契约文件 → 后端 Web 层契约断言（如 MockMvc/Supertest/pytest+OpenAPI 校验）→ Playwright 接口用例（`API-{编号}`）与 Ajv Schema → 测试方案中的枚举/错误码说明；有产品需求口径变化按项目 `AGENTS.md` 的需求变更联动约定登记需求变更记录表。
