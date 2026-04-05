# 禅道 Skills

> ⚠️ 说明：当前技能仍处于实验阶段。请谨慎使用，并**强烈建议对 AI 发起的 API 调用进行人工审核**。

## 这是什么

本仓库提供基于 [禅道 RESTful API v1.0](https://www.zentao.net/book/api/1397.html) 的 AI Skills。

- **当前包含**：`skills/kylinpm-skills/`（查询并操作禅道数据，如项目、执行、需求、Bug、任务、用例等，取决于接口覆盖范围）

## 技能能力说明

`kylinpm-skills` 技能深度适配了禅道 v1.0 API，支持对 **16 个核心业务模块** 的读取和操作。

**支持的模块：**
项目集 (Program)、产品 (Product)、项目 (Project)、执行 (Execution)、需求 (Story)、Bug、任务 (Task)、测试用例 (Testcase)、产品计划 (Productplan)、版本 (Build)、发布 (Release)、测试单 (Testtask)、反馈 (Feedback)、工单 (Ticket)、用户 (User) 以及部门 (Department)。

**核心操作能力：**
1. **多维度数据查询**：查询各模块详情、列表（支持分页），获取特定项目下的执行、某产品下的 Bug / 需求列表等。
2. **完整生命周期管理**：
   - **Bug**: 创建、修改、确认、解决、激活、关闭、删除。
   - **任务 (Task)**: 创建、修改、开始、暂停、继续、完成、关闭、删除。
   - **需求 (Story)**: 创建、修改、变更、关闭、删除。
3. **复杂级联创建**：遵循 v1 规范处理资源嵌套（如：在特定执行下创建任务 `POST /executions/{id}/tasks`，在产品下创建 Bug `POST /products/{id}/bugs`）。

> **注意**：由于 v1 API 官方不支持，本技能明确移除了针对 Epic (业务需求)、Requirement (用户需求)、System (应用系统) 和 File (附件) 模块的操作。

## 快速开始

你可以在 OpenClaw、Cursor、Claude Code、Codex 等工具中使用。

### 安装步骤

1. 将本仓库中的 `skills/kylinpm-skills` 目录直接拷贝合并到你本地工具的 skills 目录下。
   - **OpenClaw**: `~/.openclaw/workspace/skills/kylinpm-skills`
   - **Cursor**: `~/.cursor/skills/kylinpm-skills`
   - **Claude Code**: `~/.claude/skills/kylinpm-skills`
   - **Codex**: `~/.codex/skills/kylinpm-skills`

2. 按下文“鉴权与 Token 获取”准备好服务器地址与 Token（或账号密码）。
3. 在对话中直接提出你的需求，例如：
   - *“查询某项目本周新增 Bug 列表，并按严重程度分组”*
   - *“把某个需求状态更新为已关闭，并备注原因”*
   - *“在编号为 10 的执行下，创建一个开发任务”*

## 鉴权与 Token 获取

技能会按以下顺序尝试获取禅道服务器地址与 Token：

- **优先**：从缓存文件 `~/.zentao-token.json` 读取服务器地址与 Token，如果有用户名也会读取用户名
- **其次**：从环境变量读取服务器地址、Token 和用户名
- **再次**：若仍缺少 Token，则从环境变量读取账号密码并调用 `scripts/get-token.sh` 动态获取 Token
- **兜底**：若以上信息都缺失，会提示你提供禅道服务器地址、账号与密码以完成鉴权
- **缓存**：成功获取 Token 后会将服务器地址、Token 和用户名写入 `~/.zentao-token.json`，方便下次直接使用

## 注意事项

- **安全**：请不要将 `~/.zentao-token.json`、环境变量、账号密码粘贴到公开渠道；建议仅在本机受控环境使用。
- **Token 请求头**：调用接口时，由于采用 v1.0 API，HTTP Header 必须使用大写开头的 `Token:`，而不是小写的 `token:`。
- **状态流转方式**：禅道 v1 API 中，如解决 Bug、开始任务等状态变更动作，均强制使用 `POST` 方法。
- **Token 缓存**：禅道 Token 通常为长期有效；如 Token 失效或需要切换账号/服务器，可让 AI 清除本地缓存后重新获取。

## API 调用示例

使用 v1 路径及 `Token:` Header 发起请求的示例：

```sh
curl -X GET "http://your-zentao-server/api.php/v1/projects" \
  -H "Token: your_token_here"
```

## 常见问题

- **如何清除缓存？**：删除 `~/.zentao-token.json`（或让 AI 帮你执行清理），再重新发起一次需要鉴权的请求即可。