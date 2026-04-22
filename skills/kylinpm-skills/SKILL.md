---
name: kylinpm-skills
description: Use when 用户需要通过禅道 ZenTao RESTful API v1.0 查询或操作项目管理数据，例如项目、执行、需求 Story、Bug、任务/工单、用例、计划、版本、发布、测试单、反馈、用户或部门。
---

# 禅道 API v1.0

## 配置

优先级从高到低：

| 变量 | 说明 |
|------|------|
| `ZENTAO_URL` | 服务器地址，如 `http://zentao.example.com` |
| `ZENTAO_TOKEN` | 直接指定 token，跳过登录和缓存（最高优先级），仍需提供服务器地址 |
| `ZENTAO_ACCOUNT` | 登录账号，有 token 时可选，但提供可更好回答与当前用户相关的问题 |
| `ZENTAO_PASSWORD` | 登录密码，有 token 时无需提供 |

**首次登录后 `ZENTAO_URL`、`ZENTAO_TOKEN`、`ZENTAO_ACCOUNT` 写入 `~/.zentao-token.json`，后续无需重复设置**。

若必要变量缺失，提示用户并给出 `export` 命令。用户直接提供服务器、账号和密码时直接使用，同时告知尽量设为环境变量。

## 认证流程

所有业务 API 需在 Header 携带 `Token` (注意首字母大写)。运行 `scripts/get-token.sh` 自动获取：

```bash
eval "$(bash scripts/get-token.sh)"
# 执行后可直接使用 $ZENTAO_URL、$ZENTAO_TOKEN、$ZENTAO_ACCOUNT
```

脚本依赖：`curl`、`node`

后续所有请求 Header 携带：`Token: $ZENTAO_TOKEN`

## 执行 API 调用的步骤

1. 运行 `eval "$(bash scripts/get-token.sh)"` 获取凭证（自动处理缓存；仍缺失时提示用户）
2. 根据用户意图选择正确的 API 端点（参见 [api-reference.md](api-reference.md)）
3. 若为 PUT 编辑操作且用户未提供全部必填字段，尽量要求用户提供，或按照 v1 API 规范处理。
4. 构造请求（方法、URL、Header、Body）并向用户确认写操作内容。**V1中依赖父级资源的创建(POST)部分强制使用嵌套路由**（如 `/products/{productID}/bugs` 或 `/executions/{id}/tasks`），但某些（如创建需求）可能仍然是全局路由（如 `POST /stories`）。具体务必查阅参考文档！另外注意**状态流转操作在V1中全部使用 POST 方法（而不是PUT）**！
5. 执行请求，解析响应
6. 以清晰易读的格式向用户展示结果

## 模块总览

API 基础路径：`$ZENTAO_URL/api.php/v1`

**公司术语映射**：本公司日常说的“工单”不是禅道 Ticket 模块，也不是任意执行下的任务，而是固定执行 `5458` 下的任务（Task）。查看工单列表默认使用 `GET /executions/5458/tasks`，查看工单详情使用 `GET /tasks/{id}`；不要调用 `/tickets`，也不要把其他项目或执行下的任务称为工单。

| 模块 | 资源路径示例 | 支持操作 |
|------|---------|---------|
| 部门 Department | `/departments` | GET 列表/详情 |
| 项目集 Program | `/programs` | CRUD |
| 产品 Product | `/products` | CRUD + 关联需求/Bug/用例/计划/发布 |
| 项目 Project | `/projects` | CRUD + 关联执行/需求/版本/测试单 |
| 执行 Execution | `/executions` | CRUD + 关联需求/任务/版本 |
| 需求 Story | `/stories` | CRUD + change/close (状态变更使用POST) |
| Bug | `/products/{id}/bugs` | CRUD + confirm/resolve/close/active (注意拼写active，不是activate，且用POST) |
| 任务 Task | `/executions/{id}/tasks` | CRUD + start/pause/restart/finish/close/estimate (状态变更/日志使用POST) |
| 测试用例 Testcase | `/products/{id}/testcases` | CRUD |
| 产品计划 Productplan | `/products/{id}/plans` | CRUD |
| 版本 Build | `/projects/{id}/builds` | CRUD |
| 发布 Release | `/products/{id}/releases`、`/projects/{id}/releases` | GET 列表 |
| 测试单 Testtask | `/testtasks`、`/projects/{id}/testtasks` | GET 列表/详情 |
| 反馈 Feedback | `/feedbacks` | CRUD + close/assign (状态变更使用POST) |
| 用户 User | `/users` | CRUD |

> CRUD = 创建(POST) + 读取(GET) + 更新(PUT) + 删除(DELETE)

## 分页与筛选

所有列表接口（如 GET `/products/{id}/bugs` 或 GET `/projects`）支持统一的**查询参数 (Query Parameters)**：

| 参数 | 说明 |
|------|------|
| `limit` | 每页数量，如 `limit=20` 或 `limit=50` |
| `page` | 当前请求的页码，如 `page=1`，`page=2` |

**示例请求**：
```http
GET /api.php/v1/products/{id}/stories?page=2&limit=20
```

列表响应通常包含在这四个字段中：`{"page": 2, "total": 150, "limit": 20, "<resource_name>": [...]}`（`total` 代表总记录数）。

## 常用操作示例

### 获取进行中的项目及其执行

```bash
curl -s "$ZENTAO_URL/api.php/v1/projects?limit=100&page=1" -H "Token: $ZENTAO_TOKEN"
curl -s "$ZENTAO_URL/api.php/v1/projects/{projectID}/executions?limit=50&page=1" -H "Token: $ZENTAO_TOKEN"
```

### 创建需求（使用全局 POST /stories，参数中带产品 ID）

```bash
curl -s -X POST "$ZENTAO_URL/api.php/v1/stories" \
  -H "Token: $ZENTAO_TOKEN" -H "Content-Type: application/json" \
  -d '{"product": 1, "title": "需求标题", "pri": 3, "spec": "需求描述"}'
```

### 创建 Bug（必须指定产品ID在URL中）

```bash
curl -s -X POST "$ZENTAO_URL/api.php/v1/products/1/bugs" \
  -H "Token: $ZENTAO_TOKEN" -H "Content-Type: application/json" \
  -d '{"title": "Bug标题", "openedBuild": ["trunk"], "severity": 2, "type": "codeerror"}'
```

### 解决 Bug (状态变更用 POST)

```bash
curl -s -X POST "$ZENTAO_URL/api.php/v1/bugs/{bugID}/resolve" \
  -H "Token: $ZENTAO_TOKEN" -H "Content-Type: application/json" \
  -d '{"resolution": "fixed"}'
```

### 创建任务（必须指定执行ID在URL中）

```bash
curl -s -X POST "$ZENTAO_URL/api.php/v1/executions/1/tasks" \
  -H "Token: $ZENTAO_TOKEN" -H "Content-Type: application/json" \
  -d '{"name": "任务名", "type": "devel", "assignedTo": "admin", "estimate": 4}'
```

### 完成任务 (状态变更用 POST)

```bash
curl -s -X POST "$ZENTAO_URL/api.php/v1/tasks/{taskID}/finish" \
  -H "Token: $ZENTAO_TOKEN" -H "Content-Type: application/json" \
  -d '{"currentConsumed": 4, "realStarted": "2026-03-25", "finishedDate": "2026-03-25"}'
```

### 关闭需求 (状态变更用 POST)

```bash
curl -s -X POST "$ZENTAO_URL/api.php/v1/stories/{storyID}/close" \
  -H "Token: $ZENTAO_TOKEN" -H "Content-Type: application/json" \
  -d '{"closedReason": "done"}'
```

## 常用枚举值速查

| 字段 | 可选值 |
|------|-------|
| 项目模式 `model` | `scrum`, `waterfall`, `kanban`, `agileplus`, `waterfallplus` |
| Bug 类型 `type` | `codeerror`, `config`, `install`, `security`, `performance`, `standard`, `automation`, `designdefect`, `others` |
| Bug 解决方案 `resolution` | `fixed`, `notrepro`, `bydesign`, `duplicate`, `external`, `postponed`, `willnotfix`, `tostory` |
| 需求关闭原因 `closedReason` | `done`, `subdivided`, `duplicate`, `postponed`, `willnotdo`, `cancel`, `bydesign` |
| 需求类别 `category` | `feature`, `interface`, `performance`, `safe`, `experience`, `improve`, `other` |
| 用例类型 `type` | `unit`, `interface`, `feature`, `install`, `config`, `performance`, `security`, `other` |
| 测试单类型 `type` | `integrate`, `system`, `acceptance`, `performance`, `safety` |
| 发布状态 `status` | `wait`, `normal`, `fail`, `terminate` |
| 反馈关闭原因 `closedReason` | `commented`, `repeat`, `refuse` |
| 产品类型 `type` | `normal`, `branch`, `platform` |
| 执行类型 `lifetime` | `short`, `long`, `ops` |

## 意图识别规则

| 用户意图关键词 | 对应操作 |
|--------------|---------|
| 获取所有产品/项目/项目集 | GET /products, /projects, /programs |
| 获取部门 | GET /departments, GET /departments/{id} |
| 某产品的 Bug | GET /products/{id}/bugs |
| 创建/新增 Bug | POST /products/{id}/bugs（必填：title, openedBuild, severity, pri, type） |
| 更新/修改 Bug | PUT /bugs/{id} |
| 确认/解决 Bug | **POST** /bugs/{id}/confirm, **POST** /bugs/{id}/resolve |
| 关闭/激活 Bug | **POST** /bugs/{id}/close, **POST** /bugs/{id}/active |
| 创建需求 | POST /stories（必填：product(必须在body中), title） |
| 关闭/变更需求 | **POST** /stories/{id}/close, **POST** /stories/{id}/change |
| 创建任务 | POST /executions/{id}/tasks（必填：name） |
| 启动/暂停任务 | **POST** /tasks/{id}/start, **POST** /tasks/{id}/pause |
| 继续/完成任务 | **POST** /tasks/{id}/restart, **POST** /tasks/{id}/finish |
| 关闭任务 | **POST** /tasks/{id}/close |
| 获取/添加任务日志 | GET/POST /tasks/{id}/estimate |
| 查看工单列表（公司术语） | GET /executions/5458/tasks |
| 查看工单详情（公司术语） | GET /tasks/{id} |
| 获取测试单 | GET /testtasks |
| 产品计划 | GET/POST /products/{id}/plans |
| 版本/Build | GET/POST /projects/{id}/builds |
| 发布 | GET /products/{id}/releases, GET /projects/{id}/releases |
| 获取用户列表 | GET /users |

## 注意事项

- **V1 认证区别**：Header 必须大写 `Token: <your_token>`，而非 `token:`。
- URL 中的 `{id}` 需替换为实际 ID；不知道 ID 时先调列表接口获取。
- **状态流转为 POST**：与 V2 的 `PUT` 习惯不同，V1 的状态变更（如 resolve, start, close 等）全部采用 `POST` 方法。
- **创建路由不同**：创建 Bug 和 Task 等都是嵌套路由 (如 `POST /products/{id}/bugs`)，但创建需求 Story 又是全局路由 `POST /stories`，务必严格参照 `api-reference.md`。
- **不要套用 v2 或 Ticket 模块**：v1 不提供项目/执行 Bug 列表、发布增删改、测试单增删改、Epic/Requirement/System/File 等接口；本公司“工单”只指执行 `5458` 下的 Task，查列表使用 `/executions/5458/tasks`，查详情使用 `/tasks/{id}`，不要使用 `/tickets`，也不要把其他执行下的任务当作工单。
- 写操作前向用户确认，用户明确要求不确认则直接执行。
- 401 响应表示 token 已失效，执行 `rm ~/.zentao-token.json` 清除缓存后重新运行。

## 完整 API 参考

详细的端点列表、必填/可选字段、枚举值和查询参数见 [api-reference.md](api-reference.md)。

## 备用资源

- 禅道 API 1.0 官方文档：https://www.zentao.net/book/api/1397.html
