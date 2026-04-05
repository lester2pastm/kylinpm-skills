# 禅道 API v1.0 端点参考

基础路径：`{ZENTAO_URL}/api.php/v1`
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
| GET | `/api.php/v1/departments` | 获取部门列表 |
| GET | `/api.php/v1/departments/id` | 获取部门详情 |

---

## 用户

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api.php/v1/user` | 获取我的个人信息 |
| GET | `/api.php/v1/users` | 获取用户列表 |
| GET | `/api.php/v1/users/id` | 获取用户信息 |
| PUT | `/api.php/v1/users/id` | 修改用户信息 |
| DELETE | `/api.php/v1/users/id` | 删除用户 |
| POST | `/api.php/v1/users` | 创建用户 |

---

## 项目集

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api.php/v1/programs` | 获取项目集列表 |
| PUT | `/api.php/v1/programs/id` | 修改项目集 |
| GET | `/api.php/v1/programs/id` | 获取项目集详情 |
| DELETE | `/api.php/v1/programs/id` | 删除项目集 |
| POST | `/api.php/v1/programs` | 创建项目集 |

---

## 产品

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api.php/v1/products` | 获取产品列表 |
| POST | `/api.php/v1/products` | 创建产品 |
| GET | `/api.php/v1/products/id` | 获取产品详情 |
| PUT | `/api.php/v1/products/id` | 编辑产品 |
| DELETE | `/api.php/v1/products/id` | 删除产品 |
| GET | `/api.php/v1/products/id/stories` | 获取产品需求列表 |
| GET | `/api.php/v1/products/id/bugs` | 获取产品Bug列表 |
| GET | `/api.php/v1/products/id/testcases` | 获取产品用例列表 |

---

## 项目

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api.php/v1/projects/id/stories` | 获取项目需求列表 |
| GET | `/api.php/v1/projects` | 获取项目列表 |
| POST | `/api.php/v1/projects` | 创建项目 |
| GET | `/api.php/v1/projects/id` | 获取项目详情 |
| PUT | `/api.php/v1/projects/id` | 修改项目 |
| DELETE | `/api.php/v1/projects/id` | 删除项目 |
| GET | `/api.php/v1/projects/id/builds` | 获取项目版本列表 |
| GET | `/api.php/v1/projects/id/executions` | 获取项目的执行列表 |
| GET | `/api.php/v1/projects/id/testtasks` | 获取项目的测试单 |

---

## 执行

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api.php/v1/executions/id/stories` | 获取执行需求列表 |
| GET | `/api.php/v1/executions/id/builds` | 获取执行版本列表 |
| POST | `/api.php/v1/projects/id/executions` | 创建执行 |
| GET | `/api.php/v1/executions/id` | 查看执行详情 |
| PUT | `/api.php/v1/executions/id` | 修改执行 |
| DELETE | `/api.php/v1/executions/id` | 删除执行 |
| GET | `/api.php/v1/executions/id/tasks` | 获取执行任务列表 |

---

## 需求

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api.php/v1/productplans/id/linkstories` | 产品计划关联需求 |
| POST | `/api.php/v1/productplans/id/unlinkstories` | 产品计划取消关联需求 |
| POST | `/api.php/v1/stories` | 创建需求 |
| GET | `/api.php/v1/stories/id` | 获取需求详情 |
| POST | `/api.php/v1/stories/id/change` | 变更需求 |
| PUT | `/api.php/v1/stories/id` | 修改需求其他字段 |
| DELETE | `/api.php/v1/stories/id` | 删除需求 |
| POST | `/api.php/v1/stories/id/close` | 关闭需求 |

---

## Bug

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api.php/v1/productplans/id/linkbugs` | 产品计划关联Bug |
| POST | `/api.php/v1/productplans/id/unlinkbugs` | 产品计划取消关联Bug |
| POST | `/api.php/v1/products/id/bugs` | 创建Bug |
| GET | `/api.php/v1/bugs/id` | 获取Bug详情 |
| PUT | `/api.php/v1/bugs/id` | 修改Bug |
| DELETE | `/api.php/v1/bugs/id` | 删除Bug |
| POST | `/api.php/v1/bugs/id/confirm` | 确认Bug |
| POST | `/api.php/v1/bugs/id/close` | 关闭Bug |
| POST | `/api.php/v1/bugs/id/active` | 激活Bug |
| POST | `/api.php/v1/bugs/id/resolve` | 解决Bug |

---

## 任务

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api.php/v1/executions/id/tasks` | 创建任务 |
| GET | `/api.php/v1/tasks/id` | 获取任务详情 |
| PUT | `/api.php/v1/tasks/id` | 修改任务 |
| DELETE | `/api.php/v1/tasks/id` | 删除任务 |
| POST | `/api.php/v1/tasks/id/start` | 开始任务 |
| POST | `/api.php/v1/tasks/id/pause` | 暂停任务 |
| POST | `/api.php/v1/tasks/id/restart` | 继续任务 |
| POST | `/api.php/v1/tasks/id/finish` | 完成任务 |
| POST | `/api.php/v1/tasks/id/close` | 关闭任务 |
| POST | `/api.php/v1/tasks/id/estimate` | 添加任务日志 |
| GET | `/api.php/v1/tasks/id/estimate` | 获取任务日志 |

---

## 用例

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api.php/v1/products/id/testcases` | 创建用例 |
| GET | `/api.php/v1/testcases/id` | 获取用例详情 |
| PUT | `/api.php/v1/testcases/id` | 修改用例 |
| DELETE | `/api.php/v1/testcases/id` | 删除用例 |
| POST | `/api.php/v1/testcases/id/results` | 执行用例 |

---

## 产品计划

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api.php/v1/products/id/plans` | 获取产品计划列表 |
| POST | `/api.php/v1/products/id/plans` | 创建计划 |
| GET | `/api.php/v1/productplans/id` | 获取计划详情 |
| PUT | `/api.php/v1/productplans/id` | 修改计划 |
| DELETE | `/api.php/v1/productplans/id` | 删除计划 |

---

## 版本

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api.php/v1/projects/id/builds` | 创建版本 |
| GET | `/api.php/v1/builds/id` | 获取版本详情 |
| PUT | `/api.php/v1/builds/id` | 修改版本 |
| DELETE | `/api.php/v1/builds/id` | 删除版本 |

---

## 发布

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api.php/v1/products/id/releases` | 获取产品发布列表 |
| GET | `/api.php/v1/projects/id/releases` | 获取项目发布列表 |

---

## 测试单

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api.php/v1/testtasks` | 获取测试单列表 |
| GET | `/api.php/v1/testtasks/id` | 获取测试单详情 |

---

## 反馈

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api.php/v1/feedbacks` | 创建反馈 |
| POST | `/api.php/v1/feedbacks/id/assign` | 指派反馈 |
| POST | `/api.php/v1/feedbacks/id/close` | 关闭反馈 |
| DELETE | `/api.php/v1/feedbacks/id` | 删除反馈 |
| PUT | `/api.php/v1/feedbacks/id` | 修改反馈 |
| GET | `/api.php/v1/feedbacks/id` | 获取反馈详情 |
| GET | `/api.php/v1/feedbacks` | 获取反馈列表 |

---

## 工单

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api.php/v1/tickets` | 获取工单列表 |
| GET | `/api.php/v1/tickets/id` | 获取工单详情 |
| PUT | `/api.php/v1/tickets/id` | 修改工单 |
| POST | `/api.php/v1/tickets` | 创建工单 |
| DELETE | `/api.php/v1/tickets/id` | 删除工单 |