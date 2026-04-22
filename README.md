# 禅道 AI Skill

面向 AI 编程助手的禅道（ZenTao）RESTful API v1.0 Skill，用于查询和操作项目管理数据。

> 当前 Skill 仍处于实验阶段。建议在执行创建、修改、删除、状态流转等写操作前进行人工确认。

## 功能

`kylinpm-skills` 基于 [禅道 RESTful API v1.0](https://www.zentao.net/book/api/1397.html)，帮助 AI 助手理解禅道的认证方式、v1 端点结构、常见资源关系和状态流转规则。

支持的主要能力：

- 查询项目集、产品、项目、执行、需求、Bug、任务、用例、计划、版本、发布、测试单、反馈、用户、部门等数据
- 创建和更新需求、Bug、任务、用例、产品计划、版本、反馈等资源
- 处理 Bug、任务、需求、反馈等模块的状态流转
- 根据 v1 API 规则选择正确的嵌套路由，例如产品下创建 Bug、执行下创建任务
- 自动获取并缓存 API Token，减少重复配置

## 安装

将 `skills/kylinpm-skills` 复制到你的 AI 工具 skills 目录：

| 工具 | 目录 |
|------|------|
| Codex | `~/.codex/skills/kylinpm-skills` |
| Claude Code | `~/.claude/skills/kylinpm-skills` |
| Cursor | `~/.cursor/skills/kylinpm-skills` |
| OpenClaw | `~/.openclaw/workspace/skills/kylinpm-skills` |

## 配置

至少需要提供禅道服务器地址和访问凭证。推荐使用环境变量：

```sh
export ZENTAO_URL="https://your-zentao.example.com"
export ZENTAO_ACCOUNT="your-account"
export ZENTAO_PASSWORD="your-password"
```

也可以直接提供 Token：

```sh
export ZENTAO_URL="https://your-zentao.example.com"
export ZENTAO_TOKEN="your-token"
```

Skill 会优先读取 `~/.zentao-token.json` 中的缓存；没有缓存时，会从环境变量读取 Token，或使用账号密码调用 `/api.php/v1/tokens` 获取 Token。

## 使用示例

安装并配置后，可以直接向 AI 助手提出需求：

- 查询某个产品的 Bug 列表，并按严重程度分组
- 查看某个项目下的执行和任务进展
- 创建一个 Bug 并指派给指定负责人
- 关闭一个需求，并填写关闭原因
- 给任务追加工时日志

## API 约束

- API 基础路径为 `/api.php/v1`
- 业务接口需要使用请求头 `Token: <token>`
- 写操作需要 `Content-Type: application/json`
- v1 状态流转接口使用 `POST`，例如解决 Bug、开始任务、关闭需求
- 不支持 v1 API 未提供的 Epic、Requirement、System、File 等模块

完整端点参考见 [api-reference.md](skills/kylinpm-skills/api-reference.md)。

## 安全提示

请不要将 `~/.zentao-token.json`、账号、密码或 Token 提交到仓库，也不要粘贴到公开渠道。生产环境中的写操作建议先让 AI 输出请求内容，经人工确认后再执行。
