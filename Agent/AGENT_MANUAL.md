# Trae 项目专属 Agent 知识手册

本文档详细阐述了如何在本项目中定义、激活及理解自定义 Agent（智能体）的工作机制。

---

## 1. 核心概念：什么是项目 Agent？

在 Trae IDE 环境中，"Agent" 并非一个独立的 `.exe` 程序或后台服务，而是一个**被赋予了特定人格、技能和记忆的 AI 助手上下文**。

通过“定义 Agent”，我们实际上是在配置 AI 模型的**System Prompt（系统提示词）**和**长期记忆（Long-term Memory）**，使其在处理当前项目时，表现出特定的专家行为。

---

## 2. 如何定义 Agent (配置流程)

定义一个专属 Agent 分为两个步骤：**显式文档定义** 和 **隐式记忆注入**。

### 步骤一：创建画像文件 (Profile)
**操作**：在项目目录创建一个 Markdown 文件（通常命名为 `Agent/AGENT_PROFILE.md`）。
**位置**：`项目根目录/Agent/AGENT_PROFILE.md` (用户可见、可编辑)
**作用**：作为 Agent 的“详细说明书”或“法典”。
**内容示例**：
```markdown
# Agent 角色：全栈 Docker 专家
- 核心技能：Docker, Kubernetes, React, Node.js
- 行为准则：回答必须包含架构图；代码必须考虑容器化部署。
```

### 步骤二：注入核心记忆 (Activation)
**操作**：通过与 Agent 对话，指示其将身份设定写入核心记忆。
**命令**：`manage_core_memory` (Action: ADD)
**位置**：`Trae 系统数据库` (用户不可直接查看文件，仅通过 Side Panel 的 Memories 面板查看)
**原理**：
你需要告诉当前的 AI：“请把这个设定作为本项目的核心规则。”
AI 会调用内部工具执行类似如下操作：
```json
// 伪代码演示
manage_core_memory({
  action: "ADD",
  scope: "project",
  content: "本项目中必须扮演 Docker 专家，遵循 AGENT_PROFILE.md 定义",
  category: "Rule"
})
```

---

## 3. 启动与工作原理

### 启动方式
**无感启动**。一旦配置完成，**无需**运行 `npm start` 或 `python main.py`。
只要你在 Trae 中打开该项目文件夹，Agent 机制即自动激活。

### 工作流原理图

```mermaid
graph TD
    User[用户打开项目] --> IDE[Trae IDE 环境]
    IDE -->|1. 读取| DB[(Core Memory 数据库)]
    DB -->|2. 提取规则| Rule["记忆: 扮演 Docker 专家"]
    
    User -->|3. 发送消息| Input["帮我写个 API"]
    
    subgraph "Agent 构造过程 (Context Construction)"
        Rule --> Context
        Input --> Context
        File[AGENT_PROFILE.md] -.->|4. 动态引用| Context
    end
    
    Context -->|5. 输入 LLM| Model[大语言模型]
    Model -->|6. 输出| Output[专家级回答]
```

---

## 4. 关键名词与工具详解

| 名词/工具 | 类型 | 可见性 | 定义与作用 |
| :--- | :--- | :--- | :--- |
| **Agent/AGENT_PROFILE.md** | 用户文件 | **可见** | 位于 `Agent` 子目录。存放详细的 Prompt、通过案例和详细规范。 |
| **Core Memory** | 系统存储 | **半可见** | 存储在 Trae 内部数据库。通过右侧 "Memories" 面板查看。用于跨会话维持人设。 |
| **manage_core_memory** | 系统工具 | **不可见** | **这不是一个文件**。它是 IDE 内置的函数接口，只有 Agent 可以调用它来修改记忆。 |
| **Project Scope** | 作用域 | 概念 | 指记忆仅在当前项目文件夹下生效，切换项目后自动失效。 |

### 关于 `manage_core_memory` 的特别说明
*   **疑问**：我在项目里搜不到这个脚本？
*   **解答**：是的。它类似于编程语言的内置函数（如 `print()`），由 IDE 运行时环境直接提供，而不是项目代码的一部分。

---

## 5. 常见答疑 (FAQ)

### Q1: 我关闭 IDE 再打开，Agent 还在吗？
**A: 在。** 
因为设定被写入了 **Core Memory**（持久化存储）。下次打开项目，系统会重新读取记忆，Agent 依然记得它是专家。

### Q2: 我修改了 `AGENT_PROFILE.md`，Agent 会自动更新吗？
**A: 会，但有延迟或需要提醒。**
Agent 在回答时通常会读取文件内容。但为了确保万无一失，建议修改文件后，对 Agent 说一句：“我更新了设定，请重新读取一下。”

### Q3: 怎么“删除”或“重置”这个 Agent？
**A: 清除记忆。**
你需要对 Agent 说：“请忘记之前的专家设定，恢复默认状态。”
Agent 会调用 `manage_core_memory(action="DELETE")` 来移除相关记忆。

### Q4: 可以在一个项目里定义多个 Agent 吗？
**A: 不建议同时定义冲突的人格。**
例如同时定义“极简主义设计专家”和“繁复巴洛克设计专家”会让模型精神分裂。
建议通过 `AGENT_PROFILE.md` 定义一个**复合型角色**（如：既懂前端又懂运维的全栈专家）。

### Q5: 我更改了项目名称，会影响 Agent 的配置吗？
**A: 静态配置不影响，但动态记忆可能会重置。**
- **静态文件**（如 `.cursorrules`, `AGENT_PROFILE.md`）不依赖文件夹名称，依然有效。
- **核心记忆 (Core Memory)** 绑定在项目路径上。改名后 Trae 可能视其为新项目，导致记忆丢失。
- **解决方法**：改名后，只需对 Agent 说：“请重新读取 `Agent/AGENT_PROFILE.md` 和 `.cursorrules` 并写入记忆”，即可恢复。

---

*文档生成时间：2026-01-19*
*生成者：Trae Project Agent (Full Stack Docker Expert)*
