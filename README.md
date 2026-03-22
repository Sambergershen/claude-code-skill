# Claude Code Skill for OpenClaw

这是一个用于 OpenClaw 的 Claude Code 技能文件，帮助你轻松使用 Claude Code 的各种功能。

## 简介

Claude Code 是一个强大的 AI 编程助手，可以在终端、IDE、桌面应用和浏览器中使用。本技能文件包含了：

- 完整的安装指南
- 核心 CLI 命令参考
- 10+ 种常用工作流
- 高级功能（技能系统、子代理、MCP、Hook 等）
- 最佳实践和故障排除

## 安装

### 方法 1：手动复制

```bash
# 复制 skill 目录到你的 OpenClaw 技能文件夹
cp -r claude-code ~/.openclaw/skills/
```

### 方法 2：克隆仓库

```bash
cd ~/.openclaw/skills
git clone https://github.com/Sambergershen/claude-code-skill.git claude-code
```

### 方法 3：使用 ClawHub（如果可用）

```bash
npx clawhub install Sambergershen/claude-code-skill
```

## 配置 OpenClaw

确保你的 `~/.openclaw/openclaw.json` 配置了额外的技能目录：

```json
{
  "skills": {
    "load": {
      "extraDirs": [
        "~/.openclaw/skills"
      ]
    }
  }
}
```

## 使用

重启 OpenClaw 后，你可以询问任何关于 Claude Code 的问题：

```
如何安装 Claude Code？
Claude Code 的 Plan Mode 怎么用？
如何使用 Claude Code 创建 PR？
```

## 技能内容

- ✅ 安装指南（macOS、Linux、Windows）
- ✅ 核心 CLI 命令和标志
- ✅ 常用工作流（理解代码库、修复 Bug、重构、测试等）
- ✅ Plan Mode 使用
- ✅ 扩展思考模式
- ✅ 会话管理
- ✅ Git Worktrees
- ✅ 技能系统（Skills）
- ✅ 子代理（Subagents）
- ✅ Model Context Protocol (MCP)
- ✅ Hook 配置
- ✅ Chrome 集成
- ✅ 远程控制
- ✅ 最佳实践
- ✅ 故障排除

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License

## 作者

Sambergershen

## 相关链接

- [Claude Code 官方文档](https://code.claude.com/docs)
- [OpenClaw 文档](https://docs.openclaw.ai)
- [Agent Skills 规范](https://agentskills.io)
