# 禅道 API v1.0 端点参考

基础路径：`{ZENTAO_URL}/api.php/v1`
除特别说明外，下列路径均为相对基础路径的路径，调用时拼接为 `{ZENTAO_URL}/api.php/v1{路径}`。
认证方式：所有接口（除 tokens 接口外）需在 Header 携带 `Token: <token值>` (注意首字母大写)
写操作需额外携带 `Content-Type: application/json`

**字段标注说明**：**粗体** = 必填，普通 = 可选

---

## 认证（Token）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/tokens` | 登录获取 token |

请求体：**account**(string), **password**(string)
响应：`{"token":"..."}`

---

## 部门

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/departments` | 获取部门列表 |
| GET | `/departments/{id}` | 获取部门详情 |

---

## 用户

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/user` | 获取我的个人信息 |
| GET | `/users` | 获取用户列表 |
| GET | `/users/{id}` | 获取用户信息 |
| PUT | `/users/{id}` | 修改用户信息 |
| DELETE | `/users/{id}` | 删除用户 |
| POST | `/users` | 创建用户 |

---

## 项目集

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/programs` | 获取项目集列表 |
| PUT | `/programs/{id}` | 修改项目集 |
| GET | `/programs/{id}` | 获取项目集详情 |
| DELETE | `/programs/{id}` | 删除项目集 |
| POST | `/programs` | 创建项目集 |

---

## 产品

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/products` | 获取产品列表 |
| POST | `/products` | 创建产品 |
| GET | `/products/{id}` | 获取产品详情 |
| PUT | `/products/{id}` | 编辑产品 |
| DELETE | `/products/{id}` | 删除产品 |
| GET | `/products/{id}/stories` | 获取产品需求列表 |
| GET | `/products/{id}/bugs` | 获取产品Bug列表 |
| GET | `/products/{id}/testcases` | 获取产品用例列表 |

---

## 项目

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/projects/{id}/stories` | 获取项目需求列表 |
| GET | `/projects` | 获取项目列表 |
| POST | `/projects` | 创建项目 |
| GET | `/projects/{id}` | 获取项目详情 |
| PUT | `/projects/{id}` | 修改项目 |
| DELETE | `/projects/{id}` | 删除项目 |
| GET | `/projects/{id}/builds` | 获取项目版本列表 |
| GET | `/projects/{id}/executions` | 获取项目的执行列表 |
| GET | `/projects/{id}/testtasks` | 获取项目的测试单 |

---

## 执行

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/executions/{id}/stories` | 获取执行需求列表 |
| GET | `/executions/{id}/builds` | 获取执行版本列表 |
| POST | `/projects/{id}/executions` | 创建执行 |
| GET | `/executions/{id}` | 查看执行详情 |
| PUT | `/executions/{id}` | 修改执行 |
| DELETE | `/executions/{id}` | 删除执行 |
| GET | `/executions/{id}/tasks` | 获取执行任务列表 |

---

## 需求

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/productplans/{id}/linkstories` | 产品计划关联需求 |
| POST | `/productplans/{id}/unlinkstories` | 产品计划取消关联需求 |
| POST | `/stories` | 创建需求 |
| GET | `/stories/{id}` | 获取需求详情 |
| POST | `/stories/{id}/change` | 变更需求 |
| PUT | `/stories/{id}` | 修改需求其他字段 |
| DELETE | `/stories/{id}` | 删除需求 |
| POST | `/stories/{id}/close` | 关闭需求 |

---

## Bug

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/productplans/{id}/linkbugs` | 产品计划关联Bug |
| POST | `/productplans/{id}/unlinkbugs` | 产品计划取消关联Bug |
| POST | `/products/{id}/bugs` | 创建Bug |
| GET | `/bugs/{id}` | 获取Bug详情 |
| PUT | `/bugs/{id}` | 修改Bug |
| DELETE | `/bugs/{id}` | 删除Bug |
| POST | `/bugs/{id}/confirm` | 确认Bug |
| POST | `/bugs/{id}/close` | 关闭Bug |
| POST | `/bugs/{id}/active` | 激活Bug |
| POST | `/bugs/{id}/resolve` | 解决Bug |

---

## 任务

公司术语：本公司“工单”只对应执行 `5458` 下的任务（Task），不是 Ticket 模块，也不是其他执行下的任务。查看工单列表使用 `/executions/5458/tasks`，查看工单详情使用 `/tasks/{id}`。

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/executions/{id}/tasks` | 创建任务 |
| GET | `/tasks/{id}` | 获取任务详情 |
| PUT | `/tasks/{id}` | 修改任务 |
| DELETE | `/tasks/{id}` | 删除任务 |
| POST | `/tasks/{id}/start` | 开始任务 |
| POST | `/tasks/{id}/pause` | 暂停任务 |
| POST | `/tasks/{id}/restart` | 继续任务 |
| POST | `/tasks/{id}/finish` | 完成任务 |
| POST | `/tasks/{id}/close` | 关闭任务 |
| POST | `/tasks/{id}/estimate` | 添加任务日志 |
| GET | `/tasks/{id}/estimate` | 获取任务日志 |

---

## 用例

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/products/{id}/testcases` | 创建用例 |
| GET | `/testcases/{id}` | 获取用例详情 |
| PUT | `/testcases/{id}` | 修改用例 |
| DELETE | `/testcases/{id}` | 删除用例 |
| POST | `/testcases/{id}/results` | 执行用例 |

---

## 产品计划

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/products/{id}/plans` | 获取产品计划列表 |
| POST | `/products/{id}/plans` | 创建计划 |
| GET | `/productplans/{id}` | 获取计划详情 |
| PUT | `/productplans/{id}` | 修改计划 |
| DELETE | `/productplans/{id}` | 删除计划 |

---

## 版本

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/projects/{id}/builds` | 创建版本 |
| GET | `/builds/{id}` | 获取版本详情 |
| PUT | `/builds/{id}` | 修改版本 |
| DELETE | `/builds/{id}` | 删除版本 |

---

## 发布

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/products/{id}/releases` | 获取产品发布列表 |
| GET | `/projects/{id}/releases` | 获取项目发布列表 |

---

## 测试单

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/testtasks` | 获取测试单列表 |
| GET | `/testtasks/{id}` | 获取测试单详情 |

---

## 反馈

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/feedbacks` | 创建反馈 |
| POST | `/feedbacks/{id}/assign` | 指派反馈 |
| POST | `/feedbacks/{id}/close` | 关闭反馈 |
| DELETE | `/feedbacks/{id}` | 删除反馈 |
| PUT | `/feedbacks/{id}` | 修改反馈 |
| GET | `/feedbacks/{id}` | 获取反馈详情 |
| GET | `/feedbacks` | 获取反馈列表 |
