这是一个为您定制的、位于项目根目录下的 **全局 `AGENTS.md` 工作区指引文件**。

该文件整合了前文中定义的所有角色（PM、Tech-Lead、BE、FE、QA、Auditor、DevOps）的协作链路 [2.1.7]，并将我们在之前讨论中达成的**公共技术规范、工程红线、自适应框架规则以及多模型分流逻辑**提炼为了公共的全局约束。

---

### 项目根目录下的 `AGENTS.md`

```markdown
# AGENTS.md - Workspace Orchestrator & Global Guidelines

这是本项目的全局 AI 协同指挥中枢。OpenCode 智能代理在启动时会首先读取此文件，理解团队的角色分工、开发生命周期、工程技术规范及全局红线约束。

---

## 1. 🧑‍💻 团队角色与大模型分流表 (Team Map & Model Routing)

本项目采用多智能体（Multi-Agent）协作模式，根据任务性质将决策流分配给最适合的大模型 [2.1.7]：

| 角色指令 | 职位 | 核心职责 | 驱动模型 (Model) | 激活模式 (Mode) |
| :--- | :--- | :--- | :--- | :--- |
| **`@product-manager`** | 产品经理 | 翻译原始意图，管理 PRD，规划任务排期与优先级 | `google/gemini-2.5-flash` | **Primary (主代理)** |
| **`@tech-lead`** | 系统架构师 | 设计接口契约，规划数据库 ER 模型，建立架构规格 | `google/gemini-2.5-flash` | Subagent |
| **`@backend-engineer`**| 后端工程师 | 实现 Python (FastAPI/Django) 业务逻辑与 API 路由 | `deepseek/deepseek-chat` | Subagent |
| **`@frontend-engineer`**| 前端工程师 | 自适应适配前端技术栈，编写组件、状态与数据对接 | `deepseek/deepseek-chat` | Subagent |
| **`@qa-engineer`** | 测试工程师 | 静态代码分析（Lint），编写单元测试，执行回归测试 | `deepseek/deepseek-chat` | Subagent |
| **`@security-auditor`**| 安全审计员 | 审计 Git 差异，扫描硬编码凭证与 OWASP 安全漏洞 | `google/gemini-2.5-flash` | Subagent |
| **`@devops-engineer`** | 运维工程师 | 负责 Docker、Nginx、环境变量注入及 CI/CD 编排 | `deepseek/deepseek-chat` | Subagent |

---

## 2. ⚙️ 敏捷开发黄金生命周期 (Standard SDLC SOP)

当需要开发新功能或修复复杂漏洞时，AI 团队必须严格遵循以下**六步走**的流程式开发，严禁越级或抢跑：

```text
  [1. 需求对齐]  ➔  [2. 架构与契约]  ➔  [3. 工程编码]  ➔  [4. 质量自检]  ➔  [5. 安全审计]  ➔  [6. 构建部署]
  @product-manager    @tech-lead       @backend-engineer     @qa-engineer    @security-auditor   @devops-engineer
                                       @frontend-engineer
```

1. **第一步（需求对齐）**：首先唤醒 `@product-manager`。PM 在 `docs/requirements.md` 中补充/更新功能规格和验收标准。
2. **第二步（架构契约）**：唤醒 `@tech-lead`。架构师对照 PRD，在 `docs/architecture.md` 中设计好 API Payload 和 DB Schema，并更新各子目录下 `AGENTS.md` 的精细局部约束。
3. **第三步（工程编码）**：
   - 唤醒 `@backend-engineer` 在其专属后端路径下进行 Python 编码。
   - 唤醒 `@frontend-engineer` 检测并适配前端框架后，在专属前端路径下进行页面和交互编写。
4. **第四步（质量自检）**：唤醒 `@qa-engineer`。运行 Lint 格式化工具、修复编译警告、编写单元测试并执行回归测试。
5. **第五步（安全审计）**：唤醒 `@security-auditor`。对本次提交的代码差异进行审查，核对无敏感凭证泄漏及严重安全漏洞（如未参数化 SQL、越权风险等）后出具通过报告。
6. **第六步（构建部署）**：唤醒 `@devops-engineer`。更新容器编排或持续集成脚本，确保平滑发布。

---

## 3. 📁 工程目录蓝图与职责分配 (Directory Blueprint)

不同角色在项目中有明确的操作路径，严禁越界修改非职责范围内的目录 [1.2.7]：

- **`docs/`** - **系统级文档（PM / Tech Lead 专用）**
  - `requirements.md` (产品需求文档 - PRD) -> *由 `@product-manager` 维护。*
  - `architecture.md` (系统架构与契约 - SAD) -> *由 `@tech-lead` 维护。*
- **`backend/` 或后端专属目录** - **Python 业务层（BE 专用）**
  - `AGENTS.md` -> *后端局部约束规则文件。*
  - `app/` / `tests/` / `pyproject.toml` -> *由 `@backend-engineer` 读写，`@qa-engineer` 审计测试。*
- **`frontend/` 或前端专属目录** - **前端视图层（FE 专用）**
  - `AGENTS.md` -> *前端自适应约束规则文件。*
  - `src/` / `package.json` -> *由 `@frontend-engineer` 读写，`@qa-engineer` 审计测试。*
- **根目录部署与安全工具配置（DevOps / Auditor 专用）**
  - `docker-compose.yml` / `Dockerfile` -> *由 `@devops-engineer` 维护。*
  - `.opencode/` -> *团队角色定义与全局配置。*

---

## 4. 📏 全局公共技术规范与工程红线 (Global Rules)

以下规范在本项目中具有最高优先级。任何子 Agent 编写的代码若违反以下公共红线，将无法通过 `@qa-engineer` 与 `@security-auditor` 的审核：

### 🔒 4.1 安全防线（Security）
- **机密不落地**：严禁将数据库密码、API Key、加密盐值等敏感信息硬编码写入代码或任何明文配置文件。所有配置必须从环境变量中读取（Python 使用 `os.getenv`，Node/Vite 使用 `process.env` / `import.meta.env`）。
- **SQL 与输入防御**：所有后端数据库查询必须使用 ORM 提供的参数化查询，绝不允许拼接原生字符串来构造 SQL，防御 SQL 注入。
- **跨站防范 (XSS)**：在编写前端交互时，如无极端特殊安全消毒情况，禁止使用直接渲染 HTML 的指令（如 `v-html` 或 `{@html}`），防御跨站脚本漏洞。

### 🏷️ 4.2 代码质量与强类型（Type Safety）
- **强类型原则**：
  - **Python 后端**：所有函数、方法定义**必须声明输入参数和返回值的 Type Hints**。
  - **前端工程**：若项目开启了 TypeScript，编译配置中必须遵守 `strict: true`，**禁止使用任何 raw `any` 类型**。所有从后端接口获取的 JSON 对象，必须在前端定义对应的 `interface` 或 `type`。
- **职责隔离原则**：
  - 后端：路由控制层（Controllers/Routers）禁止直连数据库或执行复杂的业务计算，核心逻辑必须下沉到业务服务层（Services/UseCases）。
  - 前端：禁止在 UI 组件或页面（Views）中直接通过 Axios 发起裸的网络请求。所有的 API 交互必须统一封装在专门的 API 客户端文件夹中（如 `src/api/`）。

### 🌿 4.3 版本控制与差分规则（Git Diff Practice）
- 任何 Agent 在修改完文件后，应当检查受影响的依赖关系。
- 严禁随意删除或重构不属于本次任务边界的文件。如果需要重构公共代码，必须先征得用户或技术统筹（`@tech-lead`）的同意。

---

## 5. 📝 项目看板与待办任务骨架 (Project Backlog)

*本看板由主代理 `@product-manager` 进行动态更新，记录新需求的排期与进度。*

### 📌 阶段一：项目基础设施搭建 (MVP Phase)
- [ ] **Task 1: (P0)**
  - *验收标准*： (P0)。
- [ ] **Task 2: 完成首个端到端数据联通 (P0)**
  - *验收标准*：。

### 📌 阶段二：[占位：在此处由 PM 填充后期迭代的功能需求]
- [ ] **Task 3:  (P1)**

---
