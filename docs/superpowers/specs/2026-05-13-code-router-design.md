# Code Router 设计文档

> 远程控制 macOS 上的 AI Agent（Claude Code / Opencode），通过鸿蒙 APP 和 Web 客户端进行交互。

## 1. 项目概述

### 1.1 目标

在家庭 macOS 上运行一个网关服务，用户通过手机（鸿蒙 APP）或浏览器（Web）远程控制 Claude Code 或 Opencode Agent，实现完整的 Agent 开发体验。

### 1.2 核心价值

- 随时随地操控家里的 Mac 上的 AI Agent
- 完整的 Agent 体验：看到工具调用过程、文件变更、命令执行
- 多 Agent 引擎支持（Claude Code Agent SDK / Opencode SDK）
- 一套代码跨端（鸿蒙手机、鸿蒙 Pad、Web）

### 1.3 技术栈

| 层 | 技术 |
|---|------|
| 客户端 | React Native（Web + 鸿蒙） |
| 服务端 | TypeScript + Node.js |
| Agent 引擎 | Claude Code Agent SDK (TS) / Opencode SDK (TS) |
| 通信协议 | WebSocket + JSON-RPC 2.0 |
| UI 参考 | OpenCode Web (`anomalyco/opencode/packages/app`) |
| 数据持久化 | SQLite（会话元数据） |

## 2. 系统架构

### 2.1 整体架构（统一网关模式）

```
[客户端] ←WebSocket/JSON-RPC→ [macOS 网关服务]
                                    ├→ Claude Code Agent SDK（进程内调用）
                                    └→ Opencode SDK（HTTP + SSE 连接其内置服务）
```

三层结构：

1. **客户端层**（React Native 跨端）：鸿蒙 APP + Web 共用代码
2. **网关层**（macOS Node.js）：统一 Agent API、认证、会话管理、权限审批
3. **引擎层**：Claude Code Agent SDK + Opencode SDK，文件操作和对话历史由 SDK 自身管理

### 2.2 网络拓扑

- 默认局域网直连（客户端 → Mac 局域网 IP）
- 可选公网中转（Cloudflare Tunnel 等，用户自行配置）
- 网关绑定 0.0.0.0

## 3. 网关服务设计

### 3.1 模块划分

网关分为 9 个核心模块：

#### 3.1.1 连接层

- WebSocket 服务器（ws 库），监听 0.0.0.0:port
- 连接建立时校验 token，失败直接断开
- 每个连接绑定一个 userId，维护连接 → 会话的映射

#### 3.1.2 会话管理器

- 创建/恢复/删除/共享 Agent 会话
- 每个会话持有：工作目录、Agent 类型（claude/opencode）、SDK 实例、会话状态
- 会话元数据持久化到本地 SQLite（会话列表、共享关系）
- 会话生命周期：`creating → active → idle → archived`
- 多会话并发执行

#### 3.1.3 Agent 适配器（核心抽象）

统一接口 `IAgentAdapter`，屏蔽两个 SDK 的差异：

```typescript
interface IAgentAdapter {
  createSession(workDir: string): Promise<string>
  sendMessage(sessionId: string, message: string): AsyncIterable<StreamEvent>
  abort(sessionId: string): Promise<void>
}

interface StreamEvent {
  type: 'text' | 'tool_call' | 'tool_result' | 'thinking' | 'error'
  content: string
  metadata?: Record<string, unknown>
}
```

两个实现：

- **ClaudeCodeAdapter**：调用 Claude Code Agent SDK（TypeScript），进程内调用
- **OpencodeAdapter**：通过 Opencode SDK 的 `createOpencode()` 启动内置 HTTP 服务（默认端口 4096），网关为每个 Opencode 会话分配独立端口（从端口池分配），通过 SSE 订阅事件流

#### 3.1.4 权限审批队列

- Agent 适配器发出权限请求时，网关将请求推送到对应客户端的 WebSocket
- 客户端返回批准/拒绝后，网关转发给 Agent 适配器继续/中止
- 使用 Promise 实现挂起/恢复机制
- 超时自动拒绝（默认 60s，可配置）

#### 3.1.5 MCP & 技能管理器

- `mcp.list` — 查询当前会话已加载的 MCP 服务器列表
- `mcp.add` — 运行时为会话添加 MCP 服务器配置
- `mcp.remove` — 移除 MCP 服务器
- `skill.list` — 查询当前会话可用的技能列表
- `skill.invoke` — 调用指定技能
- 数据来源：SDK 本身的配置（Claude Code 的 `.claude/` 目录、Opencode 的配置文件），网关做透传查询

#### 3.1.6 补全服务

| 触发符 | 补全类型 | 数据源 |
|--------|---------|--------|
| `/` | 技能（slash commands）、内置命令 | 网关从 SDK 查询可用技能 |
| `@` | 文件路径、目录、Agent | 网关调用文件系统扫描工作目录 |

API：`complete.slash` / `complete.file`

#### 3.1.7 Stateline 状态栏

网关实时聚合并推送的状态数据：

| 数据项 | 来源 |
|--------|------|
| 当前模型 | SDK 会话配置 |
| 智能体名称/类型 | Agent 适配器 |
| 累计花费（token → 金额） | SDK 用量 API 聚合 |
| 会话持续时间 | 网关本地计时 |
| 上下文窗口用量 | SDK 会话上下文长度 |

推送事件：`stateline.update`

#### 3.1.8 模型管理

- `model.list` — 查询当前 Agent 可用的模型列表
- `model.switch` — 切换当前会话的模型
- 切换后通过 `session.updated` 事件通知客户端刷新 stateline

#### 3.1.9 认证

- 简单 token 认证
- WebSocket 连接时携带 token，网关校验
- 支持配置多个 token（多用户）

### 3.2 API 层（JSON-RPC 2.0 over WebSocket）

#### 客户端调用方法

| 方法 | 说明 |
|------|------|
| `session.create` | 创建新会话（指定工作目录 + Agent 类型） |
| `session.list` | 列出所有会话 |
| `session.get` | 获取会话详情 |
| `session.delete` | 删除会话 |
| `session.share` | 共享会话给其他用户 |
| `message.send` | 发送消息给 Agent |
| `message.list` | 获取会话历史消息 |
| `permission.respond` | 回复权限审批 |
| `workspace.list` | 列出可用工作目录 |
| `mcp.list` | 查询当前会话 MCP 服务器 |
| `mcp.add` | 添加 MCP 服务器 |
| `mcp.remove` | 移除 MCP 服务器 |
| `skill.list` | 查询当前会话技能 |
| `skill.invoke` | 调用技能 |
| `complete.slash` | `/` 补全查询 |
| `complete.file` | `@` 文件补全查询 |
| `model.list` | 查询可用模型 |
| `model.switch` | 切换模型 |

#### 服务端推送事件

| 事件 | 说明 |
|------|------|
| `stream.chunk` | Agent 输出的流式文本块 |
| `stream.tool_call` | Agent 调用工具的通知 |
| `stream.tool_result` | 工具执行结果 |
| `permission.request` | 请求用户审批 |
| `session.updated` | 会话状态变更 |
| `stateline.update` | 状态栏数据更新 |

## 4. 客户端设计

### 4.1 技术方案

- **框架**：React Native（支持 Web + 鸿蒙）
- **UI 参考**：OpenCode Web 项目的 UI 设计和交互模式
- **差异**：OpenCode 用 SolidJS，我们用 React Native；UI 模式和交互直接复刻，组件用 RN 重写

### 4.2 OpenCode 组件映射

| OpenCode 组件 | Code Router 对应 | 适配说明 |
|--------------|-----------------|---------|
| StatusPopover | Stateline 状态栏 | 增加模型名+花费，保留 MCP 状态指示 |
| SessionContextUsage | 上下文用量 | 直接复用：圆形进度条 + tooltip 详情 |
| PromptPopover (slash/at) | 补全弹窗 | 直接复用交互模式，数据源改为网关 API |
| session-turn | 消息+工具调用 | 可折叠工具调用、diff 高亮、状态标签 |
| diff-changes | 文件变更展示 | 红绿 diff + 折叠 + 行号 |
| SessionHeader | 会话顶栏 | 去掉「用编辑器打开」，保留项目名+状态 |
| FileTree / ReviewTab | 侧面板 | 移动端改为底部抽屉或全屏切换 |

### 4.3 页面结构

1. **会话列表页**：所有会话卡片，按最近活跃排序，显示工作目录/Agent 类型/模型/状态
2. **对话主页**：Stateline 顶栏 + 消息流（含工具调用详情）+ 输入框
3. **补全弹窗**：`/` 触发技能/命令列表，`@` 触发文件/路径补全
4. **权限审批弹窗**：Agent 请求敏感操作时弹出，显示操作详情，批准/拒绝按钮

### 4.4 响应式多端适配

三档断点布局：

| 断点 | 尺寸 | 布局 | 导航 | 面板 | 输入 |
|------|------|------|------|------|------|
| compact | < 600dp（手机） | 单栏全屏 | 左滑抽屉 | 底部 Tab | 单行扩展 |
| medium | 600-840dp（Pad 竖屏） | 双栏 | 窄侧边栏常驻 | 右侧覆盖 Sheet | 固定多行 |
| expanded | > 840dp（Pad 横屏/Web） | 三栏 | 完整侧边栏 | 并排面板可拖拽 | 固定多行 |

实现策略：
- 使用 React Native 的 `useWindowDimensions` + 自定义 hook 检测断点
- 组件按断点渲染不同布局结构（非简单 CSS 缩放）
- 手机：Stack Navigator 导航；Pad：侧边栏常驻
- 手机：工具调用默认折叠；Pad：默认展开

## 5. 会话管理

### 5.1 会话模型

- 私有会话：只有创建者可见
- 可选共享：创建者可将会话共享给其他用户
- 每个会话关联一个工作目录和一个 Agent 类型
- 多会话可并发执行

### 5.2 数据持久化

- 会话元数据（列表、共享关系、配置）→ SQLite
- 对话历史、文件变更 → 由 SDK 自身管理（Claude Code 的 JSONL / Opencode 的内置存储）
- 网关启动时从 SDK 恢复已有会话列表

## 6. 关键交互流程

### 6.1 对话流

1. 用户选择工作目录 + Agent 类型，创建会话
2. 用户输入消息，通过 WebSocket 发送 `message.send`
3. 网关调用对应 Agent 适配器的 `sendMessage`
4. Agent 适配器流式返回事件，网关逐个推送 `stream.chunk` / `stream.tool_call` / `stream.tool_result`
5. 客户端实时渲染消息和工具调用详情
6. Agent 完成后，网关推送 `stateline.update` 更新花费和上下文用量

### 6.2 权限审批流

1. Agent 请求执行敏感操作（文件写入、命令执行）
2. 网关挂起当前 Agent 执行，推送 `permission.request` 到客户端
3. 客户端弹出审批弹窗，显示操作类型、目标、描述
4. 用户批准或拒绝
5. 客户端发送 `permission.respond`
6. 网关转发决定给 Agent，继续执行或中止
7. 超时（默认 60s）自动拒绝

### 6.3 新建会话流

1. 用户点击「+ 新建会话」
2. 调用 `workspace.list` 获取可用工作目录
3. 用户选择目录和 Agent 类型
4. 调用 `session.create` 创建会话
5. 进入对话页面

## 7. 实施顺序

1. **Phase 1：网关核心** — 连接层 + Agent 适配器 + 会话管理 + 基础 JSON-RPC
2. **Phase 2：Web 客户端** — React Native Web，对话页 + Stateline + 补全
3. **Phase 3：权限 & MCP** — 权限审批流 + MCP 管理 + 技能管理
4. **Phase 4：鸿蒙适配** — React Native 鸿蒙适配 + 多端响应式
5. **Phase 5：公网 & 安全** — 可选公网中转 + HTTPS + token 管理
