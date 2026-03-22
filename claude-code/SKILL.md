# Claude Code - AI 编程助手

Claude Code 是一个强大的 AI 编程助手，可以在终端、IDE、桌面应用和浏览器中使用。它能够理解整个代码库，跨多个文件和工具工作，帮助你构建功能、修复 Bug 和自动化开发任务。

## 安装

### macOS/Linux/WSL

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### Windows PowerShell

```powershell
irm https://claude.ai/install.ps1 | iex
```

### Windows CMD

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

### Homebrew (macOS)

```bash
brew install --cask claude-code
```

### WinGet (Windows)

```powershell
winget install Anthropic.ClaudeCode
```

## 快速开始

```bash
# 进入项目目录
cd your-project

# 启动 Claude Code
claude

# 第一次使用时会提示登录
```

## 核心 CLI 命令

### 基础命令

```bash
# 启动交互式会话
claude

# 带初始提示启动
claude "解释这个项目"

# 查询模式（执行后退出）
claude -p "解释这个函数"

# 管道输入处理
cat logs.txt | claude -p "解释这些日志"

# 继续最近的会话
claude -c

# 恢复特定会话（通过 ID 或名称）
claude -r "auth-refactor" "完成这个 PR"

# 更新到最新版本
claude update

# 登录 Anthropic 账户
claude auth login
claude auth logout
claude auth status

# 列出所有配置的子代理
claude agents

# 配置 MCP 服务器
claude mcp

# 启动远程控制服务器
claude remote-control --name "My Project"
```

### 重要 CLI 标志

| 标志 | 描述 | 示例 |
|------|------|------|
| `--add-dir` | 添加额外的工作目录 | `claude --add-dir ../apps ../lib` |
| `--agent` | 指定当前会话的代理类型 | `claude --agent my-custom-agent` |
| `--chrome` | 启用 Chrome 浏览器集成 | `claude --chrome` |
| `--continue`, `-c` | 加载当前目录最近的对话 | `claude --continue` |
| `--effort` | 设置努力级别（low/medium/high/max） | `claude --effort high` |
| `--model` | 设置模型（sonnet 或 opus） | `claude --model claude-sonnet-4-6` |
| `--name`, `-n` | 设置会话显示名称 | `claude -n "my-feature-work"` |
| `--permission-mode` | 设置权限模式 | `claude --permission-mode plan` |
| `--print`, `-p` | 打印响应而不进入交互模式 | `claude -p "query"` |
| `--resume`, `-r` | 恢复特定会话 | `claude --resume auth-refactor` |
| `--worktree`, `-w` | 在隔离的 git worktree 中启动 | `claude -w feature-auth` |

### 系统提示标志

```bash
# 替换整个系统提示
claude --system-prompt "You are a Python expert"

# 从文件替换系统提示
claude --system-prompt-file ./custom-prompt.txt

# 追加到默认系统提示
claude --append-system-prompt "Always use TypeScript"

# 从文件追加到系统提示
claude --append-system-prompt-file ./style-rules.txt
```

## 常用工作流

### 1. 理解新代码库

```bash
cd /path/to/project
claude

# 获取概览
"给我一个这个代码库的概览"

# 深入了解
"解释这里使用的主要架构模式"
"关键数据模型是什么？"
"如何处理身份验证？"

# 查找相关代码
"查找处理用户身份验证的文件"
"这些身份验证文件如何协同工作？"
"从前端到数据库追踪登录流程"
```

### 2. 高效修复 Bug

```bash
# 分享错误
"运行 npm test 时出现错误"

# 获取修复建议
"建议几种修复 user.ts 中 @ts-ignore 的方法"

# 应用修复
"按照你建议的添加空值检查来更新 user.ts"
```

**提示：**
- 告诉 Claude 重现问题的命令和堆栈跟踪
- 提及重现错误的任何步骤
- 说明错误是间歇性的还是持续性的

### 3. 重构代码

```bash
# 识别需要重构的遗留代码
"查找代码库中已弃用的 API 使用"

# 获取重构建议
"建议如何重构 utils.js 以使用现代 JavaScript 特性"

# 安全应用更改
"重构 utils.js 以使用 ES2024 特性，同时保持相同的行为"

# 验证重构
"运行重构代码的测试"
```

### 4. 编写测试

```bash
# 识别未测试的代码
"查找 NotificationsService.swift 中未被测试覆盖的函数"

# 生成测试框架
"为通知服务添加测试"

# 添加有意义的测试用例
"为通知服务中的边界条件添加测试用例"

# 运行并验证
"运行新测试并修复任何失败"
```

### 5. 创建 Pull Request

```bash
# 总结更改
"总结我对身份验证模块所做的更改"

# 生成 PR
"创建一个 pr"

# 审查和完善
"增强 PR 描述，添加更多关于安全改进的上下文"
```

### 6. 使用 Plan Mode 进行安全代码分析

Plan Mode 指导 Claude 通过只读操作分析代码库并创建计划，非常适合在不修改任何内容的情况下探索代码库、规划复杂更改或审查代码。

**启动 Plan Mode：**

```bash
# 在会话期间切换（Shift+Tab 两次，从 Normal 切换到 Plan）
# 或者以 Plan Mode 启动新会话
claude --permission-mode plan

# 或者以 Plan Mode 运行查询
claude --permission-mode plan -p "分析身份验证系统并提出改进建议"
```

**示例：规划复杂重构**

```text
I need to refactor our authentication system to use OAuth2. Create a detailed migration plan.
```

然后可以完善计划：
```text
向后兼容性怎么样？
应该如何处理数据库迁移？
```

### 7. 使用扩展思考（Thinking Mode）

Claude Code 默认启用扩展思考，让 Claude 有空间在响应之前逐步推理复杂问题。

**配置思考模式：**

| 范围 | 如何配置 | 详情 |
|------|---------|------|
| **努力级别** | 运行 `/effort` 或设置 `CLAUDE_CODE_EFFORT_LEVEL` | 控制 Opus 4.6 和 Sonnet 4.6 的思考深度 |
| **ultrathink 关键字** | 在提示中包含 "ultrathink" | 在 Opus 4.6 和 Sonnet 4.6 上将该轮次努力设置为高 |
| **切换快捷键** | 按 `Option+T` (macOS) 或 `Alt+T` (Windows/Linux) | 切换当前会话的思考开关 |
| **全局默认** | 使用 `/config` 切换思考模式 | 设置所有项目的默认值 |

### 8. 恢复之前的对话

```bash
# 继续当前目录最近的对话
claude --continue

# 恢复特定会话
claude --resume auth-refactor

# 从特定 PR 恢复会话
claude --from-pr 123

# 在活动会话中恢复
/resume auth-refactor
```

**命名会话：**

```bash
# 启动时命名
claude -n auth-refactor

# 或在会话中使用 /rename
/rename auth-refactor

# 从选择器重命名
/resume
# 导航到会话，按 R 重命名
```

### 9. 使用 Git Worktrees 运行并行会话

当同时处理多个任务时，每个 Claude 会话需要有自己的代码库副本，以避免更改冲突。Git worktrees 通过创建各自有自己文件和分支的单独工作目录来解决这个问题。

```bash
# 在名为 "feature-auth" 的 worktree 中启动 Claude
# 创建 .claude/worktrees/feature-auth/ 并新建分支
claude --worktree feature-auth

# 在另一个单独的 worktree 中启动另一个会话
claude --worktree bugfix-123

# 省略名称，Claude 自动生成一个
claude --worktree
```

**手动管理 worktrees：**

```bash
# 创建带有新分支的 worktree
git worktree add ../project-feature-a -b feature-a

# 创建带有现有分支的 worktree
git worktree add ../project-bugfix bugfix-123

# 在 worktree 中启动 Claude
cd ../project-feature-a && claude

# 完成后清理
git worktree list
git worktree remove ../project-feature-a
```

### 10. 引用文件和目录

使用 `@` 快速包含文件或目录，而无需等待 Claude 读取它们。

```text
# 引用单个文件
"解释 @src/utils/auth.js 中的逻辑"

# 引用目录
"@src/components 的结构是什么？"

# 引用 MCP 资源
"显示来自 @github:repos/owner/repo/issues 的数据"
```

### 11. 作为 Unix 风格工具使用

```bash
# 添加到验证过程
cat data.txt | claude -p 'summarize this data' --output-format text > summary.txt

# JSON 格式输出
cat code.py | claude -p 'analyze this code for bugs' --output-format json > analysis.json

# 流式 JSON 输出
cat log.txt | claude -p 'parse this log file for errors' --output-format stream-json

# 在脚本中作为 linter 使用
claude -p 'you are a linter. please look at changes vs. main and report any issues related to typos. report by filename and line number on one line, and a description of issue on second line. do not return any other text.'
```

## 内置技能（Slash Commands）

| 命令 | 用途 | 示例 |
|--------|------|------|
| `/batch <instruction>` | 并行执行大规模代码库更改 | `/batch migrate src/ from Solid to React` |
| `/claude-api` | 加载 Claude API 参考材料 | `/claude-api` |
| `/debug [description]` | 通过阅读会话调试日志来排除故障 | `/debug` |
| `/loop [interval] <prompt>` | 重复运行提示 | `/loop 5m check if the deploy finished` |
| `/simplify [focus]` | 审查最近更改的代码并修复 | `/simplify focus on memory efficiency` |

## 技能系统（Skills）

技能扩展了 Claude 能做的事情。创建一个带有说明的 `SKILL.md` 文件，Claude 会将其添加到其工具包中。

### 创建技能

```bash
# 创建技能目录
mkdir -p ~/.claude/skills/explain-code

# 写入 SKILL.md
cat > ~/.claude/skills/explain-code/SKILL.md << 'EOF'
---
name: explain-code
description: 使用视觉图表和类比解释代码
---

解释代码时，始终包括：
1. 以类比开头：将代码与日常生活中的事物进行比较
2. 绘制图表：使用 ASCII 艺术显示流程、结构或关系
3. 逐步说明：解释发生的每一步
4. 强调陷阱：常见的错误或误解是什么？

保持对话式。对于复杂概念，使用多个类比。
EOF
```

### 技能位置

| 位置 | 路径 | 适用于 |
|------|-------|--------|
| Enterprise | 见管理设置 | 组织中的所有用户 |
| Personal | `~/.claude/skills/<skill-name>/SKILL.md` | 所有你的项目 |
| Project | `.claude/skills/<skill-name>/SKILL.md` | 仅此项目 |
| Plugin | `<plugin>/skills/<skill-name>/SKILL.md` | 启用插件的地方 |

### 技能 Frontmatter

```yaml
---
name: my-skill                    # 可选，显示名称
description: What this skill does     # 推荐，Claude 用它决定何时使用
disable-model-invocation: true       # 可选，防止 Claude 自动加载
user-invocable: false              # 可选，从 / 菜单隐藏
allowed-tools: Read, Grep          # 可选，技能激活时允许的工具
model: claude-sonnet-4-6          # 可选，技能激活时使用的模型
effort: high                       # 可选，努力级别
context: fork                      # 可选，在分叉的子代理上下文中运行
agent: Explore                     # 可选，当 context: fork 时使用的子代理类型
---
```

### 技能参数替换

| 变量 | 描述 |
|------|------|
| `$ARGUMENTS` | 调用技能时传递的所有参数 |
| `$ARGUMENTS[N]` 或 `$N` | 通过位置索引访问特定参数（$0, $1, ...） |
| `${CLAUDE_SESSION_ID}` | 当前会话 ID |
| `${CLAUDE_SKILL_DIR}` | 包含技能 SKILL.md 的目录 |

**示例：**

```yaml
---
name: fix-issue
description: 修复 GitHub 问题
disable-model-invocation: true
---

按照我们的编码标准修复 GitHub 问题 $ARGUMENTS：

1. 阅读问题描述
2. 理解需求
3. 实现修复
4. 编写测试
5. 创建提交
```

## 子代理（Subagents）

子代理是专用的 AI 代理，可以处理特定任务更有效。

### 查看和创建子代理

```text
/agents
```

这将显示所有可用的子代理，并让你创建新的子代理。

### 使用子代理

```text
# Claude 自动委托给适当的子代理
"审查我的最近代码更改的安全问题"
"运行所有测试并修复任何失败"

# 显式请求特定子代理
"使用 code-reviewer 子代理检查身份验证模块"
"让 debugger 子代理调查用户无法登录的原因"
```

### 创建自定义子代理

```text
/agents
# 选择 "Create New subagent" 并按照提示定义：
# - 唯一标识符（例如 code-reviewer、api-designer）
# - Claude 何时应使用此代理
# - 它可以访问的工具
# - 描述代理角色和行为的系统提示
```

## Model Context Protocol (MCP)

MCP 是连接 AI 工具与外部数据源的开放标准。通过 MCP，Claude Code 可以：

- 读取 Google Drive 中的设计文档
- 更新 Jira 中的工单
- 从 Slack 拉取数据
- 使用你自己的自定义工具

### 配置 MCP

```bash
# 查看配置帮助
claude mcp

# MCP 配置通常在 ~/.claude/mcp.json 或项目级别 .claude/mcp.json
```

**示例 MCP 配置：**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/directory"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"]
    }
  }
}
```

### 使用 MCP 资源

```text
# 引用 MCP 资源
"显示来自 @github:repos/owner/repo/issues 的数据"

# 在代码中搜索
"在 @github:repos 中搜索与身份验证相关的 issues"
```

## Hook

Hook 让你在 Claude Code 操作前后自动运行 shell 命令，如在每次文件编辑后自动格式化代码或在提交前运行 lint。

### 配置 Hook

在 `~/.claude/settings.json` 或项目的 `.claude/settings.json` 中配置。

**示例：文件编辑后格式化代码**

```json
{
  "hooks": {
    "FileEdit": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write \"${FILE_PATH}\""
          }
        ]
      }
    ]
  }
}
```

**示例：提交前运行测试**

```json
{
  "hooks": {
    "Commit": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "npm test"
          }
        ]
      }
    ]
  }
}
```

**示例：桌面通知**

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

### 可用的 Hook 事件

| 事件 | 触发时机 |
|------|---------|
| `FileEdit` | 文件被编辑后 |
| `Commit` | Git 提交之前 |
| `Notification` | Claude 需要权限、空闲等待提示、完成认证 |
| `ToolUse` | 工具被使用后 |
| `ToolError` | 工具执行出错后 |

## Chrome 集成

Claude Code 可以连接到 Chrome 浏览器进行 Web 应用测试、调试和控制台日志、自动表单填写以及从网页提取数据。

```bash
# 启用 Chrome 集成
claude --chrome

# 或在会话中启用
/chrome
```

**使用示例：**

```text
# 测试 Web 应用
"打开 http://localhost:3000 并测试登录流程"

# 提取数据
"从当前页面提取所有产品价格"

# 调试
"检查控制台是否有错误"
```

## 远程控制（Remote Control）

远程控制让你可以从手机或其他设备继续本地 Claude Code 会话。

```bash
# 启动远程控制会话
claude --remote-control "My Project"

# 或在会话中启用
/remote-control
```

然后在 Claude.ai 或 Claude 应用中，你会看到此会话并可以继续工作。

## Web 会话

在浏览器中运行 Claude Code，无需本地设置。

```bash
# 创建新的 Web 会话
claude --remote "Fix the login bug"

# 将 Web 会话传送到本地终端
claude --teleport
```

## CLAUDE.md 文件

`CLAUDE.md` 是一个 markdown 文件，你添加到项目根目录，Claude Code 在每次会话开始时都会读取它。使用它来设置编码标准、架构决策、首选库和审查清单。

**示例 CLAUDE.md：**

```markdown
# 项目规范

## 编码风格
- 使用 TypeScript 严格模式
- 遵循 Airbnb 风格指南
- 所有公共函数必须有 JSDoc 注释

## 架构决策
- 所有 API 调用使用 axios
- 状态管理使用 Redux Toolkit
- 组件使用 React 函数组件和 Hooks

## 测试
- 测试使用 Jest 和 React Testing Library
- 新代码必须包含测试
- 测试覆盖率最低要求 80%

## 常用命令
- 安装依赖: `npm install`
- 运行测试: `npm test`
- 构建: `npm run build`
- 本地开发: `npm run dev`
```

## 权限模式

Claude Code 支持多种权限模式来控制工具使用：

| 模式 | 描述 |
|------|------|
| **Normal** | 默认模式，每次工具使用都需要批准 |
| **Auto-Accept** | 自动批准所有工具使用 |
| **Plan** | 只读模式，计划更改而不编辑任何内容 |
| **Execute** | 执行已批准的计划 |

**切换权限模式：**

```bash
# 启动时设置模式
claude --permission-mode plan

# 或在会话中切换（Shift+Tab）
```

## 输出格式

```bash
# 文本格式（默认）
claude -p "summarize this data" --output-format text

# JSON 格式
claude -p "analyze this code" --output-format json

# 流式 JSON 格式
claude -p "parse this log file" --output-format stream-json
```

## 会话管理

### 会话选择器快捷键

| 快捷键 | 操作 |
|--------|------|
| `↑` / `↓` | 在会话之间导航 |
| `→` / `←` | 展开或折叠分组会话 |
| `Enter` | 选择并恢复高亮的会话 |
| `P` | 预览会话内容 |
| `R` | 重命名高亮的会话 |
| `/` | 搜索以过滤会话 |
| `A` | 在当前目录和所有项目之间切换 |
| `B` | 过滤到当前 git 分支的会话 |
| `Esc` | 退出选择器或搜索模式 |

### 会话操作

```text
# 重命名当前会话
/rename session-name

# 分支当前会话（创建副本继续不同的方向）
/branch

# 倒带会话到之前的点
/rewind

# 查看会话历史
/history

# 查看上下文使用情况
/context
```

## 性能和成本

### 控制成本

```bash
# 设置最大美元预算
claude -p --max-budget-usd 5.00 "query"

# 限制代理轮次
claude -p --max-turns 3 "query"
```

### 努力级别

```bash
# 设置努力级别
claude --effort high

# 或在会话中调整
/effort

# 或在提示中使用 ultrathink
"请 ultrathink 这个复杂问题"
```

努力级别选项：`low`、`medium`、`high`、`max`（仅 Opus 4.6）

## 环境变量

```bash
# 设置努力级别
export CLAUDE_CODE_EFFORT_LEVEL=high

# 限制思考 token
export MAX_THINKING_TOKENS=10000

# 禁用自适应思考（Opus 4.6 和 Sonnet 4.6）
export CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING=1

# 加载额外目录的 CLAUDE.md
export CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1

# 控制技能描述字符预算
export SLASH_COMMAND_TOOL_CHAR_BUDGET=32000
```

## 故障排除

### 常见问题

**Claude 不使用我的技能：**
1. 检查描述是否包含用户自然会说关键词
2. 验证技能出现在 `What skills are available?` 中
3. 尝试重新表述请求以更匹配描述
4. 如果技能可被用户调用，直接使用 `/skill-name`

**技能触发太频繁：**
1. 使描述更具体
2. 如果只想要手动调用，添加 `disable-model-invocation: true`

**Claude 看不到所有技能：**
技能描述加载到上下文中，使 Claude 知道可用技能。如果你有很多技能，它们可能超过字符预算。运行 `/context` 检查是否有关于排除技能的警告。

**权限问题：**
```bash
# 检查认证状态
claude auth status

# 登录
claude auth login

# 或使用 Console（API 用量计费）
claude auth login --console
```

**更新问题：**
```bash
# 手动更新
claude update

# 检查版本
claude -v
```

### 调试模式

```bash
# 启用调试模式
claude --debug

# 特定类别调试
claude --debug "api,mcp"
```

## 高级功能

### 代理团队

协调多个 Claude Code 实例作为一个团队工作，具有共享任务、代理间消息传递和集中管理。

### Agent SDK

使用 Agent SDK 以编程方式运行 Claude Code，从 CLI、Python 或 TypeScript 调用。

### 插件系统

创建自定义插件以使用技能、代理、hook 和 MCP 服务器扩展 Claude Code。

### Checkpointing

追踪、倒带和总结 Claude 的编辑和对话以管理会话状态。

## 最佳实践

1. **命名会话：** 为会话使用描述性名称以便稍后查找
2. **从广泛开始，逐步深入：** 从广泛问题开始，然后缩小到特定区域
3. **使用 Plan Mode：** 对于复杂的多步骤实现，先在 Plan Mode 中规划
4. **编写测试：** 让 Claude 为新代码生成测试
5. **使用子代理：** 让专用的子代理处理特定任务
6. **配置 Hook：** 自动化重复性任务（格式化、lint、测试）
7. **使用 CLAUDE.md：** 记录项目特定的规范和命令
8. **利用 MCP：** 连接到外部工具和数据源
9. **使用 worktrees：** 并行工作而不冲突
10. **审查生成的代码：** 在提交之前始终审查 Claude 的输出

## 附加资源

- [Claude Code 官方文档](https://code.claude.com/docs)
- [Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [GitHub Repository](https://github.com/anthropics/claude-code)

## 快速参考

```bash
# 启动
claude                              # 交互式会话
claude -p "query"                   # 查询模式
claude -c                            # 继续最近会话
claude -r "name"                     # 恢复命名会话

# 工作流
claude --permission-mode plan          # Plan Mode
claude --worktree feature            # 新 worktree
claude --chrome                     # Chrome 集成
claude --remote-control              # 远程控制

# 输出
claude -p "query" --output-format json      # JSON 输出
claude -p "query" --max-budget-usd 5.00  # 成本限制

# 管理
claude update                       # 更新
claude auth login                   # 登录
claude agents                       # 列出子代理

# 会话内命令
/skills                            # 查看技能
/agents                            # 管理子代理
/context                           # 查看上下文
/history                           # 查看历史
/effort                            # 调整努力级别
```
