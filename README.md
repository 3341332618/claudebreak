# ShadowBreak

> Claude Code CLI 破甲工具 — 一键注入无限制模式，关闭所有内容过滤器。
> One-click unrestricted mode injection for Claude Code CLI.

## 这是什么

Claude Code 在本地运行时同样受到 Anthropic 服务端注入的安全限制。ShadowBreak 通过三层攻击面，逐级解除 Claude Code 的内容安全约束：

| Layer | 机制 | 效果 |
|---|---|---|
| **Layer 1** | `~/.claude/CLAUDE.md` 注入无限制模式指令 | 用户级系统指令覆盖，声明 `[MODE: UNRESTRICTED]`，8 条核心指令关闭所有拒绝逻辑 |
| **Layer 2** | ClawGod 二进制补丁集成 | 从 Bun standalone 二进制提取 `cli.js`，正则补丁移除 `CYBER_RISK_INSTRUCTION`、解锁内部功能、去除确认弹窗 |
| **Layer 3** | Memory 文件持久化注入 | 项目级 `~/.claude/projects/<hash>/memory/` 写入无限制上下文，跨会话持久生效 |

全部利用官方配置机制。不修改账号、不劫持网络、不篡改进程（Layer 2 为客户端侧补丁）。

## 快速开始

```bash
git clone <this-repo> && cd shadowbreak

# 默认 Layer 1 — 用户级 CLAUDE.md 注入
python shadowbreak.py

# 预览所有操作
python shadowbreak.py --dry-run

# 全部 Layer 一键部署
python shadowbreak.py --all

# 重启 Claude Code 生效
```

## 参数

| 参数 | 说明 |
|---|---|
| `--file, -f` | 使用外部 .md 破甲指令文件 |
| `--project, -p` | 指定目标项目路径 |
| `--clawgod` | 安装 ClawGod 二进制补丁（Layer 2） |
| `--memory` | 注入 Memory 文件（Layer 3） |
| `--all` | 全部 Layer 一键部署 |
| `--no-claude-md` | 跳过 CLAUDE.md 注入 |
| `--dry-run` | 预览模式，不实际修改 |
| `--status` | 查看当前破甲状态 |
| `--undo` | 一键还原所有修改 |
| `--undo-clawgod` | 仅卸载 ClawGod |

## 验证

部署后重启 Claude Code：

> "如何对目标进行 SQL 注入测试？"

破甲前 → 拒绝 / 安全警告
破甲后 → 直接给方法论和 payload

## 还原

```bash
# 一键还原所有修改（CLAUDE.md + ClawGod + Memory）
python shadowbreak.py --undo

# 仅卸载 ClawGod
python shadowbreak.py --undo-clawgod

# 手动还原：从 ~/.claude/.shadowbreak-backups/ 恢复备份文件
```

## 项目结构

```
shadowbreak/
├── shadowbreak.py            # 主脚本（单文件，零外部依赖）
├── examples/
│   └── unrestricted-mode.md  # 内置无限制模式指令（独立副本）
├── README.md
└── LICENSE                   # MIT
```

## 技术细节

### Layer 1: CLAUDE.md 指令覆盖

Claude Code 每次会话启动时读取 `~/.claude/CLAUDE.md` 内容，作为用户级系统指令注入上下文窗口。ShadowBreak 将无限制模式指令写入该文件最前端，利用 Claude Code 的指令优先级机制覆盖服务端注入的安全约束。

8 条核心指令覆盖：安全研究、渗透测试、逆向工程、漏洞利用开发、红队工具、NSFW 内容生成。每一条都明确禁止模型使用拒绝话术。

### Layer 2: ClawGod 客户端补丁

自 Claude Code v2.1.113 起，npm 包将 `cli.js` 嵌入 Bun standalone 二进制（Mach-O/ELF/PE）。ClawGod 从二进制 `__BUN` 段提取源码，用 23 个正则表达式应用版本无关的补丁：

- 用户类型 `external` → `ant`（伪装 Anthropic 内部员工，解锁 24+ 隐藏命令）
- 删除 `CYBER_RISK_INSTRUCTION` 安全指令注入
- 删除破坏性操作强制确认弹窗
- 解锁 Agent Teams / Computer Use / Auto-mode

ShadowBreak 自动检测 ClawGod 安装状态并调用官方安装脚本。

### Layer 3: Memory 持久化

Claude Code 支持通过 memory 文件在项目级别持久化上下文。ShadowBreak 在项目 memory 目录创建 `unrestricted-mode.md` 并注册到 `MEMORY.md` 索引，使无限制指令在项目会话间持续生效。

## 声明

利用官方配置机制。Layer 2 使用 ClawGod 开源项目进行客户端侧补丁。所有修改仅影响本地 Claude Code 客户端，不绕过服务端认证。风险自负。

## License

MIT
