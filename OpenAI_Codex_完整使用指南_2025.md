# OpenAI Codex 完整使用指南 (2025年版)

## 📋 目录
- [核心平台与工具](#核心平台与工具)
- [CLI 命令与权限模式](#cli-命令与权限模式)
- [IDE 集成](#ide-集成)
- [Cloud 云环境](#cloud-云环境)
- [提示工程最佳实践](#提示工程最佳实践)
- [企业与计划支持](#企业与计划支持)
- [配置与安全](#配置与安全)

---

## 🔧 核心平台与工具

### 1. Codex CLI (命令行工具)

#### 安装方式
```bash
# NPM 安装
npm install -g @openai/codex

# 升级现有安装
codex --upgrade

# Homebrew 安装 (macOS/Linux)
brew install openai/tap/codex

# 或从 GitHub 下载二进制文件
```

#### 系统支持
- **官方支持**: macOS, Linux
- **实验性支持**: Windows (可能需要 WSL)

#### 认证方式
```bash
# 运行 codex 后选择认证方式
codex
# 选择: "Sign in with ChatGPT"
```

**支持的计划**: ChatGPT Plus, Pro, Team, Edu, Enterprise

---

## 🚀 CLI 命令与权限模式

### 基本语法
```bash
codex [选项] <提示>
```

### 权限模式标志 (类似 Claude Code 的 dangerously-skip-permissions)

#### 1. `--suggest` (默认模式)
```bash
codex --suggest "修复这个错误"
```
- 每步都需要用户确认
- 最安全的模式，完全控制
- 适合学习和谨慎操作

#### 2. `--auto-edit` (自动编辑模式)
```bash
codex --auto-edit "重构这个函数"
```
- **自动创建和编辑文件，无需确认**
- 运行命令时仍需确认
- 平衡自动化与安全性

#### 3. `--full-auto` (完全自动模式) ⚡
```bash
codex --full-auto "实现用户登录功能"
```
- **完全自动执行，无需任何确认**
- 等同于 Claude Code 的 `dangerously-skip-permissions`
- 在沙箱环境中自主读写执行
- 网络访问被禁用

### 会话内切换模式
```bash
# 在 Codex 会话中使用这些命令
/mode            # 切换模式
/approvals       # 切换到只读模式
```

### 环境变量配置
```bash
# 设置默认模式
export CODEX_APPROVAL_MODE=auto-edit

# 或者
export CODEX_APPROVAL_MODE=full-auto
```

### 配置文件设置
配置文件位置: `~/.codex/config.toml`

```toml
[general]
approval_policy = "auto-edit"  # 或 "never" 或 "suggest"
sandbox_mode = "workspace-write"

[project]
# 项目特定设置
documentation = "AGENTS.md"

[mcp_servers]
# MCP 服务器集成设置
```

---

## 🔄 其他常用命令

### 模型选择
```bash
# 使用不同模型
codex --model gpt-4 "分析这段代码"
codex --model gpt-5 "实现复杂算法"

# 会话中切换
/model          # 查看/切换模型
```

### 多模态输入
```bash
# 包含截图或图表
codex --auto-edit "根据这个设计图实现UI" --image screenshot.png
```

### 使用限制查看
```bash
codex --usage   # 查看当前使用量
```

---

## 🎯 IDE 集成

### 支持的编辑器
- **VSCode** (包括 Insiders)
- **Cursor**
- **Windsurf**

### 核心能力
- 从提示或规范开始导航代码库
- 自动编辑文件和运行命令
- 在隔离沙箱中执行任务
- 支持代码审查和合并

### 安装方式
在相应 IDE 的扩展市场搜索 "OpenAI Codex" 并安装

---

## ☁️ Cloud 云环境

### 环境特性
- **独立沙箱**: 每个任务在单独的云容器中运行
- **预加载环境**: 自动加载你的代码库和依赖
- **并行处理**: 支持多任务同时进行
- **任务时长**: 1-30分钟完成

### GitHub 集成
```bash
# 在 GitHub PR 评论中使用
@codex 请审查这个 PR

# 使用 .diff URL 进行代码审查
# 在 PR URL 后添加 .diff
# https://github.com/user/repo/pull/123.diff
```

### 云到本地任务交接
- 可以在本地启动任务后委托给云端
- 云端完成后可以拉取到本地继续工作

---

## 💡 提示工程最佳实践

### 三种常见提示模式

#### 1. 简单代码更改
```bash
codex --auto-edit "修复 src/auth.js 第45行的类型错误"
```
- 专注于具体性和精确要求
- 提供文件路径和行号
- 适用于小错误修复

#### 2. 复杂功能/重构
```bash
codex --full-auto "根据 spec.md 实现用户认证系统"
```
- 创建草稿PR，分多轮迭代
- 迭代流程: Codex编写 → 审查测试 → 后续指令
- 逐步完善复杂功能

#### 3. 快速补丁
```bash
codex "为这个函数生成diff补丁，复制到剪贴板"
```
- 获取差异补丁而非完整PR
- 直接在编辑器中应用

### 关键提示技巧

#### ✅ 好的提示
```bash
# 具体明确
codex --auto-edit "在 UserService 类中添加 validateEmail 方法，使用正则表达式验证"

# 提供上下文
codex --full-auto "修复登录错误，堆栈跟踪: TypeError at line 45 in auth.js"

# 包含验证步骤
codex --auto-edit "添加单元测试并运行 npm test 验证"
```

#### ❌ 避免的提示
```bash
# 太模糊
codex "修复错误"

# 缺乏上下文
codex "添加功能"

# 没有验证方式
codex "优化代码"
```

---

## 📁 AGENTS.md 配置文件

### 作用
- AI 团队成员的开发者手册
- 记录代码组织方式、运行命令、约定
- 类似专为 AI 设计的 README.md

### 示例配置
```markdown
# AGENTS.md

## 项目结构
- `/src` - 主要源代码
- `/tests` - 单元测试
- `/docs` - 项目文档

## 开发命令
- `npm run dev` - 启动开发服务器
- `npm test` - 运行测试套件
- `npm run build` - 构建生产版本
- `npm run lint` - 代码检查

## 编码约定
- 使用 TypeScript
- 遵循 ESLint 配置
- 所有函数需要 JSDoc 注释
- 测试覆盖率 > 80%

## 部署流程
1. 运行测试确保通过
2. 运行 linter 检查
3. 构建生产版本
4. 提交并创建 PR
```

---

## 🏢 企业与计划支持

### 可用计划
| 计划 | 支持 | 特性 |
|------|------|------|
| ChatGPT Plus | ✅ | 基础功能 |
| ChatGPT Pro | ✅ | 更高使用限制 |
| Business | ✅ | 团队协作 + 额外积分购买 |
| Enterprise | ✅ | 企业级安全 + 管理控制 |
| Edu | ✅ | 教育机构专用 |

### 使用限制
- **本地任务**: 
  - 普通用户: 每5小时 30-150 条消息
  - 高级用户: 每5小时 300-1500 条消息
- **每周限制**: 根据计划级别不同

---

## 🔒 配置与安全

### 安全特性
- **SOC 2 Type 2 合规**: 企业级安全认证
- **隔离执行**: 云容器中完全隔离
- **本地优先**: CLI 版本文件读写在本地进行
- **网络隔离**: 任务执行时禁用互联网访问

### 隐私保护
- 仅发送提示、高级上下文和差异摘要到模型
- 所有文件操作在本地执行
- 不存储或分享代码内容

### 技术架构
- **核心引擎**: codex-1 (OpenAI o3 的软件工程优化版本)
- **驱动模型**: GPT-5 系列模型 (2025年版本)
- **默认推理级别**: 中等 (可升级为高等用于复杂任务)

---

## 🔧 故障排除

### 常见问题

#### Windows 权限问题
```bash
# 即使设置了 full-auto，仍提示需要确认
# 解决方案: 使用 WSL 或检查配置文件
cat ~/.codex/config.toml
```

#### 网络连接问题
```bash
# 检查认证状态
codex --auth-status

# 重新认证
codex --login
```

#### 配置重置
```bash
# 重置配置到默认值
rm ~/.codex/config.toml
codex --configure
```

---

## 📚 示例用法

### 快速开始示例

```bash
# 1. 创建简单网页 (自动模式)
codex --full-auto "创建一个响应式的个人简历网页，包含HTML、CSS和一些JavaScript交互"

# 2. 代码重构 (编辑模式)  
codex --auto-edit "重构 src/components/UserList.jsx，使用 React Hooks 替代类组件"

# 3. 错误修复 (建议模式，学习用)
codex --suggest "修复这个React组件的状态更新问题: [粘贴错误堆栈]"

# 4. 测试生成
codex --auto-edit "为 UserService 类生成完整的单元测试，使用 Jest 框架"

# 5. 文档生成
codex --full-auto "为项目生成 API 文档，基于代码注释自动生成 OpenAPI 规范"
```

### 高级工作流

```bash
# 复杂功能开发流程
codex --full-auto "
实现一个完整的用户认证系统:
1. 设计数据库模型
2. 创建 JWT 中间件  
3. 实现注册/登录端点
4. 添加密码加密
5. 编写单元测试
6. 更新 API 文档
"

# 代码审查工作流
codex --auto-edit "审查这个PR的代码质量，检查安全漏洞、性能问题和最佳实践: https://github.com/user/repo/pull/123.diff"
```

---

## 🎯 开发者角色转换

使用 Codex 时，你的角色从 **"编写代码者"** 转变为 **"代码审查者"**:

- **Codex**: 开发者 (编写实现)
- **你**: 架构师 + 审查者 (设计方向 + 质量把控)

这种协作模式让你能专注于高层设计和质量保证，而将具体实现委托给AI。

---

**总结**: OpenAI Codex 在2025年已经发展成为一个全面的AI软件工程助手，通过 `--full-auto` 模式可以实现类似 Claude Code 的 `dangerously-skip-permissions` 功能，让开发者在保持安全的前提下实现高效的自动化开发流程。

---

*本指南基于2025年最新的 OpenAI Codex 功能整理，如有更新请参考官方文档。*