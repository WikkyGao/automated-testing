# Playwright 模式速查（基于 playwright-best-practices）

## 决策树：选什么模式

| 场景 | 建议 |
|---|---|
| 多页面复用交互、业务语义强 | Page Object Model（POM），页面类暴露动作与断言，不暴露裸定位器 |
| 单页/少量场景、需要按角色注入登录态 | Playwright fixtures（`test.extend`），用 fixture 提供已登录 page/APIContext |
| 跨角色权限矩阵（管理员/业务方/只读/未授权） | 每角色一个 storageState 或匿名上下文 + 参数化测试，禁止在单用例中反复切换登录 |
| 接口契约/越权校验 | Playwright `request` + Ajv(Schema 2020-12) + Swagger Parser，登录后从业务接口响应捕获 `Authorization`（仅内存） |
| 写操作/状态变更用例 | 默认关闭（`ALLOW_MUTATION=0`）；仅授权沙箱下开启，自建数据、结束清理 |

## 稳定选择器与等待

- 优先：`getByRole`、`getByLabel`、`getByText`、稳定的 `data-testid`；其次是页面语义文案。
- 避免：动态 UI 框架类名（如 `.xxx-modal-*`）、索引位置、CSS 路径依赖 DOM 层级。若因现状不得不用框架类名，集中封装在 `helpers/` 的 UI 封装模块，UI 改版只改一处。
- 等待：优先 `expect(locator).toBeVisible()/toHaveText()` 等 web-first 断言；`waitForURL`、`waitForResponse` 处理异步；避免 `waitForTimeout` 与 `networkidle` 硬等。
- 超时：按项目配置设定测试、断言、动作与导航超时；单条用例超时先查前置与等待策略，不要盲目放大。

## 用例组织与独立性

- 编号与手工用例一一对应：`TC-{编号}`（UI）、`API-{编号}`（接口）、`ENV-xx`（预检）；每条 test 只测一个点。
- 用例独立：前置条件在数据准备或前置 fixture 中创建；结束清理（按项目约定调用删除/恢复类接口或 UI 操作还原数据）；即使失败也尽量在 `afterEach` 尝试恢复。
- 串行原因：`workers=1`、`fullyParallel=false`，写操作用例存在数据依赖（如授权前置）；不要为了提速改成并行而破坏数据依赖。
- 禁止 `test.only` 残留；CI/正式运行用 `forbidOnly: true` 守卫。

## 接口与契约校验（假定 OpenAPI 场景）

1. 静态校验：`SwaggerParser.validate(openapiFile)` 保证 OpenAPI 3.1 文档合法、关键 operationId 齐全。
2. 响应校验：Ajv 按 `operationId` 取 `responses.<status>.content.application/json.schema`，校验真实响应；失败输出字段路径与错误详情。
3. 鉴权：Bearer Token 从页面登录后的业务接口请求头捕获，仅存内存；匿名上下文用于 401/403 负向用例。
4. 拒绝判定：兼容「HTTP 4xx/5xx」与「HTTP 200 + 业务 code 非 0」两种形式；正式接口文档确认后收紧到一致口径。
5. 契约漂移：正式 Swagger/Apifox 接入后，先校准字段、枚举与错误码，再同步更新契约文件、用例与脚本；不要把假定契约当正式基线。

## 常见失败诊断

| 现象 | 先查 |
|---|---|
| 全量 skip | 环境文件、账号、专用测试目录与 `ALLOW_MUTATION`、`test.skip` 前置提示 |
| 选择器超时 | 页面实际文案/弹窗层级、`helpers/` 中封装的定位器 |
| 偶发 flaky | trace 回放、异步加载与等待条件、测试间数据污染 |
| 接口 500/不友好错误 | 参数枚举与必填项，记录为缺陷并同步问题反馈表 |
| 写操作影响他人数据 | 立即停止写操作，确认测试目录与账号边界，回报用户 |

## CI 与报告

- 命令：按工程约定运行预检、接口契约、UI 主套件与 HTML 报告脚本。
- 报告产物：运行态产物目录（已 gitignore）下的报告、`last-run.json`、`artifacts/`。
- 结果回填：用例 xlsx 的「本轮状态」「实际结果/阻塞原因」、执行统计工作簿、测试报告摘要、证据目录；人工测试发现的问题写入问题反馈表。
