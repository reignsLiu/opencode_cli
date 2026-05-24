# OpenCode Python-Vue 多智能体脚手架 (opencode-scaffold)

这是一个专为 Python (FastAPI/Django) 与 Vue 3 (Vite + TS/JS) 混合栈开发设计的 OpenCode 智能开发环境脚手架。

在 AI 辅助编程时代，大模型在缺乏约束时极易写出格式混乱、越界调用、甚至带有安全漏洞的代码。本项目通过一套**先进软件开发公司分工模型**和**多层级约束体系**，将 AI 的编码活动牢牢限制在规范和契约之内，实现高效率、高质量的自动化开发。

---

## 🌟 核心设计亮点

1. **先进软件公司架构分工**：在 `.opencode/agents/` 下预置了 7 个专业职能角色（产品经理、架构师、前端/后端开发、测试、安全审计、运维），打破了“全栈 AI 乱写代码”的魔咒。
2. **多模型最优性价比分流 (Model Routing)**：
   - 涉及战略规划、业务理解、架构设计等高逻辑复杂度任务（PM / Tech Lead / Auditor），默认路由至大上下文、强推理的 **`Google Gemini 3.5 Flash`**。
   - 涉及纯粹的代码编写、测试执行、配置编写等高频且目的明确的任务（BE / FE / QA / DevOps），默认路由至性价比极高的 **`DeepSeek-Chat`**。
3. **技术栈自适应与轻量化**：生成脚本支持选择：纯 Python、纯 Vue 或全栈项目。前端 Agent 具备环境自适应机制，能自动适配 Vue 3、Svelte 甚至是无构建的 HTMX + Alpine.js。
4. **文档驱动开发 (Doc-Driven Dev)**：预置空的结构化产品需求文档（PRD）与架构设计说明书（SAD），让 AI 遵循“需求先行 ➔ 接口契约 ➔ 代码编写”的工业级标准流。
5. **多层级 `AGENTS.md` 防护墙**：全局 `AGENTS.md` 约束跨目录协作，而子目录内的 `AGENTS.md`（如 `backend/AGENTS.md`）精细控制单端的技术规范（如类型安全、日志捕获、SQL 防注入）。

---

## 📂 仓库模板目录结构

```text
opencode-cli/
├── AGENTS.md               # 项目定义和约束
├── .opencode/agents/         # 智能体定义目录
    ├── backend-engineer.md  # 后端开发工程师
    ├── frontend-engineer.md # 前端开发工程师
    ├── qa-engineer.md        # 测试工程师
    ├── devops-engineer.md    # 运维工程师
    ├── product-manager.md    # 产品经理
    ├── tech-lead.md          # 技术负责人
    └── security-auditor.md   # 安全审计工程师
├── README.md                 # 本说明文件
├── docs/                     # 项目文档目录
└── .gitignore                # 仓库通用忽略配置