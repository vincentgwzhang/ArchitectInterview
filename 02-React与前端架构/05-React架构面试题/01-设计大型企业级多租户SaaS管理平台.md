# **01-设计大型企业级多租户 SaaS 管理平台**

> 所属领域：02-React与前端架构\
> 难度：Senior Software Engineer → Solution Architect\
> 题目类型：Greenfield Architecture Design\
> 核心目标：掌握大型企业级前端应用从需求分析、架构设计、技术选型、核心实现到测试验收的完整过程。

本文以一个虚构的企业 SaaS 项目作为面试场景。业务规模、KPI、技术约束均为本题设定，不代表行业统一标准。

# **1. 业务需求与成功指标（Business Requirements & Success Metrics）**

## **1.1 面试题**

假设你加入了一家提供企业资源管理软件的跨国 SaaS 公司，担任 Senior Software Engineer 或 Solution Architect。

公司计划开发一个统一的企业管理平台，向欧洲、亚洲和北美的企业客户提供以下功能：

- 员工与组织架构管理。
- 客户与供应商管理。
- 采购与订单管理。
- 财务报表与审批流程。
- 数据分析与 Dashboard。
- 租户配置与系统管理。
- 用户、角色与权限管理。

所有客户使用同一套产品，但每家企业拥有独立的数据、用户、权限、品牌主题和部分业务规则。

公司预计未来五年持续扩展产品功能，并由多个独立开发团队共同维护。

现在，公司要求你负责整个前端应用的架构设计。

你需要提交一套能够实际落地的技术方案，而不仅仅是一份技术栈清单。

## **1.2 业务规模**

| 指标       | 预期规模           |
| -------- | -------------- |
| 企业租户数量   | 5,000          |
| 注册用户数量   | 500,000        |
| 日活跃用户    | 100,000        |
| 峰值同时在线用户 | 20,000         |
| 业务模块     | 20 个           |
| 业务页面     | 300 个以上        |
| 前端开发团队   | 6 个            |
| 前端开发人员   | 40 人           |
| 支持语言     | 12 种           |
| 单个大型业务列表 | 最多 100,000 条记录 |
| 产品预期生命周期 | 10 年以上         |

## **1.3 功能需求**

### **FR-01：多租户支持（Multi-tenancy）**

每个企业客户拥有独立的 Tenant。

例如：

```plaintext
Tenant A — Germany Manufacturing GmbH
Tenant B — Spain Logistics S.L.
Tenant C — France Retail SAS
```

一个用户可以同时属于多个 Tenant，并在登录后切换当前工作空间。

系统必须保证：

- 不同 Tenant 的业务数据完全隔离。
- 切换 Tenant 后，不得显示上一个 Tenant 的缓存数据。
- 每个 Tenant 可以配置独立的 Logo、颜色、语言和时区。
- 用户在不同 Tenant 中可以拥有不同角色。
- 所有业务操作必须明确归属于当前 Tenant。

### **FR-02：复杂权限管理**

系统需要同时支持 RBAC（Role-Based Access Control）和 ABAC（Attribute-Based Access Control）。

例如：

| 用户      | 角色               | 附加条件              |
| ------- | ---------------- | ----------------- |
| Alice   | Finance Manager  | 只能审批所属部门的订单       |
| Bob     | Employee         | 只能查看自己的报销记录       |
| Charlie | Tenant Admin     | 可以管理当前 Tenant 的用户 |
| David   | Regional Manager | 只能查看欧洲地区的数据       |

权限控制需要覆盖：

- 页面访问权限。
- 菜单显示权限。
- 按钮操作权限。
- 字段级显示权限。
- 数据访问范围。
- 业务操作权限。

前端负责正确呈现用户可以执行的操作，后端负责最终的授权判定。

### **FR-03：复杂业务表单**

企业可以根据自己的业务规则配置不同的采购审批表单。

例如：

德国租户要求填写：

```plaintext
Supplier
Purchase Amount
VAT Number
Cost Center
```

西班牙租户要求填写：

```plaintext
Supplier
Purchase Amount
NIF
Department
```

当采购金额超过 10,000 欧元时，还需要填写：

```plaintext
Financial Justification
Additional Approver
```

系统应当支持配置驱动的表单渲染、条件显示、动态校验和表单版本管理，而不需要每次修改业务规则都重新发布前端应用。

### **FR-04：大型数据管理界面**

采购订单管理页面可能包含 100,000 条记录。

用户需要：

- 分页查询。
- 多条件筛选。
- 多字段排序。
- 批量选择。
- 批量修改。
- 行内编辑。
- 导出数据。
- 保存个人查询条件。

系统不得因为大量数据而导致浏览器内存耗尽或长时间无响应。

### **FR-05：多团队独立开发与交付**

六个团队分别负责：

| 团队     | 业务领域                         |
| ------ | ---------------------------- |
| Team A | Identity & Tenant Management |
| Team B | Employee Management          |
| Team C | Procurement                  |
| Team D | Finance                      |
| Team E | Analytics                    |
| Team F | Platform & Design System     |

各团队应当能够独立开发、测试和维护所属业务模块。

公司希望在条件允许时实现独立部署，但不强制所有模块都采用微前端架构。

### **FR-06：统一用户体验**

所有业务模块必须遵循统一的 Design System，包括：

- Typography。
- Button、Input、Select、Modal。
- Data Table。
- Error Message。
- Loading Indicator。
- Notification。
- Navigation。
- Accessibility。
- Theming。

用户在不同业务模块之间切换时，不应该感觉自己正在使用不同的软件产品。

## **1.4 非功能需求与量化 KPI**

以下指标不仅用于指导架构设计，也是最终的验收标准。

| 编号     | 维度     | 验收指标                     |
| ------ | ------ | ------------------------ |
| NFR-01 | 首次加载   | LCP p75 ≤ 2.5 秒          |
| NFR-02 | 交互响应   | INP p75 ≤ 200 ms         |
| NFR-03 | 布局稳定性  | CLS p75 ≤ 0.1            |
| NFR-04 | 页面切换   | 常用页面切换至可操作状态 p95 ≤ 1 秒   |
| NFR-05 | API 性能 | 常用查询接口端到端 p95 ≤ 500 ms   |
| NFR-06 | 并发规模   | 支持 20,000 个同时在线用户        |
| NFR-07 | 数据隔离   | 跨租户未授权数据泄露为零容忍事件         |
| NFR-08 | 大型列表   | 支持查询、操作 100,000 条业务记录    |
| NFR-09 | 可用性    | 核心业务用户旅程月度可用性 ≥ 99.95%   |
| NFR-10 | 故障隔离   | 非核心业务模块故障不得导致整个应用白屏      |
| NFR-11 | 发布恢复   | 前端错误版本回滚时间 ≤ 5 分钟        |
| NFR-12 | 无障碍    | 核心业务流程符合 WCAG 2.2 AA     |
| NFR-13 | 国际化    | 支持 12 种语言及对应日期、货币格式      |
| NFR-14 | 内存稳定性  | 长时间操作后不存在持续性内存泄漏         |
| NFR-15 | 草稿恢复   | 意外刷新后最多丢失 5 秒内尚未持久化的表单修改 |
| NFR-16 | 灾难恢复   | 前端交付服务 RTO ≤ 30 分钟       |
| NFR-17 | 浏览器兼容  | 支持公司规定的主流浏览器版本矩阵         |

其中，LCP、INP、CLS 应以真实用户监控数据为主要验收依据，并按照设备、地区和页面类型进行分析。

不能只在开发人员的高性能电脑上运行 Lighthouse，然后宣称系统已经满足性能要求。

## **1.5 灾难性故障场景**

架构方案必须说明以下情况如何处理。

| 故障场景                    | 预期行为                     |
| ----------------------- | ------------------------ |
| Finance 模块加载失败          | 其他业务模块仍可正常使用             |
| Analytics API 不可用       | Dashboard 局部降级，不影响采购等业务  |
| Identity Provider 暂时不可用 | 无法建立新会话；已有会话按照有效期及安全策略处理 |
| 用户访问令牌过期                | 安全刷新会话，失败后要求重新登录         |
| CDN 区域故障                | 通过备用交付路径恢复静态资源访问         |
| 新版本存在严重 Bug             | 5 分钟内启动并完成规定范围的版本回滚      |
| 用户填写表单时刷新页面             | 恢复最近一次成功持久化的草稿           |
| 用户切换 Tenant 时旧请求返回      | 丢弃旧请求结果，不污染新 Tenant 状态   |
| 用户权限被管理员撤销              | 后端拒绝后续未授权操作，前端更新权限状态     |
| 后端返回不兼容的数据结构            | 显示可控错误，不导致整个应用崩溃         |

# **2. 需求澄清与约束分析（Requirement Clarification & Constraints）**

Solution Architect 不应该在听完需求之后立即回答：

> 我会使用 React、Redux、Next.js、Micro Frontend 和 Kubernetes。

因为技术选型必须建立在需求、约束和风险分析之上。

## **2.1 需要向面试官确认的问题**

| 澄清问题                  | 本题假设答案      | 对架构的影响                  |
| --------------------- | ----------- | ----------------------- |
| 是否需要 SEO？             | 登录后的业务页面不需要 | 不必为了 SEO 引入 SSR         |
| 是否存在公开页面？             | 存在独立营销网站    | 营销网站可以独立采用 SSR 或 SSG    |
| 用户能否属于多个租户？           | 可以          | 需要明确 Tenant Context     |
| 租户能否执行自定义 JavaScript？ | 不允许         | 使用受限的声明式配置              |
| 权限是否动态变化？             | 是           | 权限缓存需要失效机制              |
| 是否必须独立部署？             | 不是强制要求      | 可以先采用模块化单体              |
| 是否需要离线执行业务操作？         | 不需要         | 不必构建完整 Offline-first 架构 |
| 是否包含敏感财务数据？           | 是           | 限制客户端持久化与日志内容           |
| 是否需要支持移动设备？           | 是           | Responsive Design       |
| 是否允许用户打开多个标签页？        | 是           | 需要考虑跨标签页会话与租户隔离         |
| 是否存在统一身份认证平台？         | 是           | 采用 OIDC 集成企业 SSO        |
| 后端 API 是否由多个团队提供？     | 是           | 需要 API Contract 和统一错误规范 |
| 是否允许使用第三方组件库？         | 允许          | 需要评估许可、安全和维护风险          |
| 是否存在数据驻留要求？           | 部分欧洲租户存在    | BFF、API、日志和草稿存储需要遵守区域策略 |

## **2.2 区分同时在线用户与请求吞吐量**

20,000 个同时在线用户并不意味着系统每秒收到 20,000 个 API 请求。

假设：

- 每个活跃用户平均每 10 秒执行一次业务操作。
- 每次业务操作平均产生 3 个 API 请求。

则：

\\[ RPS=\frac{20,000\times3}{10}=6,000 \\]

如果采用两倍峰值安全系数：

\\[ Peak\ RPS=6,000\times2=12,000 \\]

因此，可以将 12,000 RPS 作为初始 API 压力测试目标。

但需要明确，这只是基于行为模型的容量估算，并不是由在线人数直接推导出的确定事实。实际容量需要通过真实访问模式和负载测试进一步校准。

对于前端架构师，这个估算会影响：

- API 请求合并。
- 客户端缓存。
- 请求去重。
- BFF 容量。
- Dashboard 轮询频率。
- Prefetch 策略。
- CDN 与静态资源交付。

## **2.3 可用性目标的实际含义**

99.95% 的月度可用性，在一个 30 天的月份中允许的不可用时间约为：

\\[ 30\times24\times60\times0.0005=21.6 \\]

即每月约 21 分 36 秒。

但是，可用性不能仅仅定义为：

```plaintext
index.html 返回 HTTP 200
```

如果页面能够打开，但用户无法登录、查询订单或者提交审批，那么核心业务仍然不可用。

因此，本题采用用户旅程作为 SLI（Service Level Indicator）：

\\[ Availability= \frac{Successful\ Valid\ Journeys} {Total\ Valid\ Journeys} \\]

核心用户旅程包括：

- 登录并进入工作空间。
- 查询采购订单。
- 创建采购申请。
- 提交审批。
- 查询财务报表。

每条核心旅程需要单独监控，避免高流量的正常功能掩盖低流量功能的严重故障。

## **2.4 确定前端架构的责任边界**

| 前端负责       | 后端负责      |
| ---------- | --------- |
| UI 渲染      | 最终授权判定    |
| 用户交互       | 数据持久化     |
| 客户端状态管理    | 业务事务      |
| 表单初步校验     | 最终业务规则校验  |
| 请求取消与重试策略  | 服务端幂等性    |
| 权限相关 UI 展示 | 租户数据隔离    |
| 局部错误处理     | 数据一致性     |
| 客户端缓存      | 权威业务数据    |
| 用户体验与可访问性  | 审计日志的权威记录 |

例如，前端可以隐藏 Delete User 按钮，但不能以此证明系统不存在越权删除漏洞。

攻击者可以绕过 React UI，直接调用 API。

因此，前端权限控制属于用户体验和纵深防御的一部分，而不是最终安全边界。

# **3. 知识点与能力达标标准（Knowledge & Competency Criteria）**

这一部分是面试前的自我检查标准。

仅仅能够解释某个技术名词，不代表已经具备使用该技术进行架构设计的能力。

## **3.1 必须掌握的知识点**

| 知识领域                           | 必须达到的能力                                            |
| ------------------------------ | -------------------------------------------------- |
| React Application Architecture | 能够设计大型应用的模块边界、依赖方向和目录结构                            |
| React Rendering                | 能够解释组件重新渲染的原因，并定位不必要的渲染                            |
| TypeScript                     | 能够设计类型安全的领域模型、组件 API 和接口契约                         |
| Routing                        | 能够实现嵌套路由、动态路由、权限路由及按需加载                            |
| State Management               | 能够区分 Local、Global、Server、URL 和 Form State          |
| TanStack Query                 | 能够设计 Query Key、缓存失效、请求去重及租户隔离                      |
| Redux Toolkit / Zustand        | 能够判断何时需要全局状态管理，而不是默认使用                             |
| Monorepo                       | 能够设计共享库、模块依赖规则及独立构建策略                              |
| Micro Frontend                 | 能够解释独立部署、运行时集成、版本冲突及引入成本                           |
| Design System                  | 能够设计可复用组件、Design Token、主题和组件版本管理                   |
| Authentication                 | 能够解释 OIDC、OAuth 2.0、Authorization Code Flow 和 PKCE |
| Authorization                  | 能够设计 RBAC、ABAC 和前后端授权边界                            |
| Multi-tenancy                  | 能够避免租户切换、缓存、请求及会话导致的数据串扰                           |
| Web Security                   | 能够分析 XSS、CSRF、CSP、Token Storage 等安全问题              |
| Dynamic Form                   | 能够设计 Schema-driven UI 和动态校验机制                      |
| Data Table                     | 能够设计服务端分页、筛选、排序和 Virtualization                    |
| Performance                    | 能够使用 Profiler、DevTools 和 Core Web Vitals 定位问题      |
| Internationalization           | 能够处理语言、时区、货币和日期格式                                  |
| Accessibility                  | 能够实现键盘导航、焦点管理和语义化组件                                |
| Testing                        | 能够设计 Unit、Integration、Contract 和 E2E Test          |
| Observability                  | 能够监控前端错误、性能和核心业务旅程                                 |
| Deployment                     | 能够设计静态资源版本管理、渐进发布与回滚                               |

## **3.2 Senior Software Engineer 与 Solution Architect 的能力区别**

以 TanStack Query 为例：

| 能力层级               | 应达到的标准                                  |
| ------------------ | --------------------------------------- |
| Junior             | 知道如何使用 `useQuery()` 请求数据                |
| Intermediate       | 能够处理 Loading、Error 和 Cache Invalidation |
| Senior             | 能够处理并发请求、租户隔离、Optimistic Update 和缓存一致性  |
| Solution Architect | 能够制定整个应用的数据访问规范、缓存边界、故障策略和验收标准          |

以 Micro Frontend 为例：

| 能力层级               | 应达到的标准                             |
| ------------------ | ---------------------------------- |
| Junior             | 知道什么是微前端                           |
| Intermediate       | 能够配置 Module Federation             |
| Senior             | 能够处理共享依赖、模块通信、加载失败及版本兼容            |
| Solution Architect | 能够判断是否需要微前端，并评估组织结构、交付效率、性能和长期维护成本 |

## **3.3 必须能够独立解决的问题**

完成本题学习后，你应该能够不依赖参考答案，独立解释以下问题：

1. 为什么不应该把所有状态放进 Redux？
2. 为什么 Query Key 必须包含 Tenant ID？
3. 为什么切换租户时仅清空 React State 不足以保证安全？
4. 如何防止旧租户的异步请求污染新租户的界面？
5. 如何处理用户权限在运行期间发生变化？
6. 为什么隐藏按钮不能代替后端授权？
7. 如何在浏览器中高效处理十万条业务记录？
8. 如何让六个团队共享组件而不形成高度耦合？
9. 如何判断是否应该采用 Micro Frontend？
10. 如何实现动态表单，同时防止配置演变为任意代码执行？
11. 如何定位一个大型 React 应用的性能瓶颈？
12. 如何验证前端架构满足业务需求，而不只是通过 Unit Test？

# **4. 整体架构设计与技术选型（Architecture Design & Technology Selection）**

## **4.1 High-Level Architecture**

前端采用模块化应用架构，通过 BFF 访问后端业务服务。身份认证和业务授权不依赖浏览器中的可信状态。

整个系统可以划分为六个主要层次：

| 层次                | 职责                              |
| ----------------- | ------------------------------- |
| Delivery Layer    | 静态资源分发、CDN、缓存                   |
| Application Shell | 路由、布局、会话、租户上下文                  |
| Business Modules  | 各业务领域的页面、组件及业务逻辑                |
| Shared Platform   | Design System、国际化、公共工具          |
| Data Access Layer | API Client、Server State、缓存及错误处理 |
| BFF               | 会话管理、API 聚合、安全边界及接口适配           |

## **4.2 技术栈选择**

| 技术领域                 | 推荐方案                          | 选择原因           |
| -------------------- | ----------------------------- | -------------- |
| UI Framework         | React                         | 组件化、生态成熟       |
| Programming Language | TypeScript                    | 类型安全、跨团队接口契约   |
| Build Tool           | Vite                          | 适合客户端渲染应用      |
| Routing              | React Router                  | 嵌套路由、路由级加载     |
| Server State         | TanStack Query                | 请求去重、缓存、失效管理   |
| Global Client State  | Zustand                       | 轻量级客户端共享状态     |
| Form Management      | React Hook Form               | 降低复杂表单的渲染开销    |
| Schema Validation    | JSON Schema + Ajv             | 支持运行时动态表单配置    |
| Data Table           | TanStack Table                | 灵活的数据表格逻辑      |
| Virtualization       | TanStack Virtual              | 控制大型列表的 DOM 数量 |
| Monorepo             | Nx + pnpm Workspaces          | 模块边界、依赖分析、增量构建 |
| Design System        | Storybook + Shared UI Library | 组件文档、测试与复用     |
| Internationalization | i18next + Intl API            | 国际化及区域格式支持     |
| Authentication       | OIDC + BFF Session            | 减少浏览器中的令牌暴露    |
| API Contract         | OpenAPI                       | 接口契约与类型生成      |
| Unit Test            | Vitest                        | 单元测试           |
| Component Test       | React Testing Library         | 用户行为导向测试       |
| API Mock             | MSW                           | 模拟网络层行为        |
| E2E Test             | Playwright                    | 完整浏览器业务流程测试    |
| Observability        | OpenTelemetry + RUM           | 性能、错误及请求追踪     |

这些技术不是唯一正确答案。例如，Redux Toolkit 可以替代 Zustand，其他成熟表格组件也可以替代 TanStack Table。

架构设计的关键是明确每项技术解决的问题。

## **4.3 Modular Monolith 与 Micro Frontend**

本题初期采用：

**Monorepo + Modular Frontend Monolith。**

原因是虽然存在六个团队，但它们共同开发的是一个高度统一的企业 SaaS 产品。

各模块共享：

- 身份认证。
- Tenant Context。
- Design System。
- 导航体系。
- 权限模型。
- API Client。
- 国际化体系。

如果直接采用 Micro Frontend，将立即引入运行时依赖共享、版本兼容、独立发布协调和跨应用通信等复杂性。

而这些复杂性未必能够带来与之匹配的业务收益。

**Modular Monolith**

模块独立开发，统一构建和部署。

**Micro Frontend**

模块独立构建、部署，在运行时集成。

需要特别理解：

- Monorepo 是代码仓库组织方式。
- Modular Monolith 是应用架构方式。
- Micro Frontend 是前端应用拆分与集成方式。

三者不是互斥概念。

Micro Frontend 同样可以使用 Monorepo。

## **4.4 Monorepo 目录结构**

```plaintext
enterprise-saas/
├── apps/
│   └── web-shell/
│       ├── src/
│       │   ├── app/
│       │   ├── routes/
│       │   ├── providers/
│       │   └── main.tsx
│       └── project.json
│
├── libs/
│   ├── domains/
│   │   ├── identity/
│   │   ├── employee/
│   │   ├── procurement/
│   │   │   ├── feature-orders/
│   │   │   ├── feature-approval/
│   │   │   ├── data-access/
│   │   │   ├── models/
│   │   │   └── ui/
│   │   ├── finance/
│   │   ├── analytics/
│   │   └── administration/
│   │
│   ├── platform/
│   │   ├── authentication/
│   │   ├── authorization/
│   │   ├── tenant-context/
│   │   ├── api-client/
│   │   ├── observability/
│   │   └── configuration/
│   │
│   └── shared/
│       ├── design-system/
│       ├── form-engine/
│       ├── data-table/
│       ├── internationalization/
│       ├── testing/
│       └── utilities/
│
├── tools/
├── nx.json
├── pnpm-workspace.yaml
├── tsconfig.base.json
└── package.json
```

### **为什么采用 Feature-based Architecture？**

传统目录结构通常是：

```plaintext
src/
├── components/
├── hooks/
├── services/
├── reducers/
├── pages/
└── utils/
```

这种结构在小型应用中非常合理。

但当系统拥有 300 个页面时，一个 Procurement 功能可能分散在六七个目录中。

开发人员需要不断跨目录寻找相关代码，业务模块之间也容易产生隐式依赖。

Feature-based Architecture 将同一个业务领域的代码集中管理。

例如：

```plaintext
procurement/
├── feature-orders/
├── feature-approval/
├── data-access/
├── models/
└── ui/
```

这样可以使业务模块具有较高的内聚性，并降低跨领域耦合。

## **4.5 模块依赖方向**

依赖规则：

- Application Shell 可以依赖业务模块。
- 业务模块可以依赖 Platform 和 Shared Libraries。
- Shared Libraries 不得反向依赖业务模块。
- Platform 不得依赖具体业务页面。
- 不同业务领域不得直接访问彼此的内部实现。
- 跨业务模块通信应通过公开契约或明确的编排层完成。

例如，以下依赖属于架构违规：

```typescript
// finance/feature-invoices

import { OrderInternalService } from
  '@domains/procurement/internal/services';
```

Finance 模块不应该直接依赖 Procurement 的内部 Service。

更合理的方式是依赖公开的接口契约，或者通过后端 API 获取权威订单数据。

## **4.6 状态管理架构**

大型 React Application 最常见的架构错误之一，是将所有状态都放入一个全局 Store。

实际上，状态应该按照生命周期、所有权和用途进行分类。

| 状态类型                 | 示例             | 推荐管理方式           |
| -------------------- | -------------- | ---------------- |
| Local State          | Modal 是否打开     | `useState`       |
| Global Client State  | Sidebar、用户界面偏好 | Zustand          |
| Server State         | 订单、员工、财务报表     | TanStack Query   |
| URL State            | 当前页码、筛选条件      | React Router     |
| Form State           | 输入字段、校验错误      | React Hook Form  |
| Authentication State | 当前会话和用户信息      | Session Provider |
| Tenant State         | 当前租户上下文        | Tenant Provider  |
| Derived State        | 已筛选数据数量        | 根据源状态计算          |

### **状态所有权判断**

这是常用的状态归属判断顺序，而不是所有业务状态的绝对分类规则。

### **Server State 为什么不应该默认放进 Redux？**

假设需要显示订单列表。

如果使用普通 Redux Store，开发人员可能需要自行实现：

```plaintext
Fetching
Loading State
Error State
Caching
Cache Expiration
Request Deduplication
Retry
Refetch
Invalidation
Cancellation
```

这些功能并不是 Redux 无法实现，而是普通客户端状态管理并不自动提供完整的 Server State 生命周期管理。

TanStack Query 或 RTK Query 专门解决这一类问题。

因此，本题使用 TanStack Query 管理 Server State，使用 Zustand 管理少量跨组件的 Client State。

## **4.7 多租户隔离架构**

多租户隔离不能仅依靠一个全局变量：

```typescript
let currentTenantId = "tenant-a";
```

因为 Tenant Context 会影响整个应用的数据访问、缓存、权限和持久化生命周期。

不同租户的前端状态必须具有明确的隔离边界，最终数据访问权限仍由服务端验证。

需要隔离的内容包括：

| 数据              | 隔离策略                             |
| --------------- | -------------------------------- |
| API Query Cache | Query Key 包含 User ID 和 Tenant ID |
| Global State    | Tenant-scoped Store              |
| Form Draft      | 用户、租户、表单及版本维度隔离                  |
| Permission      | 根据当前用户与租户重新获取                    |
| Theme           | 根据 Tenant Configuration 加载       |
| Pending Request | 切换租户时取消或隔离结果                     |
| Navigation      | 根据当前租户权限重新生成                     |
| Browser Storage | 禁止使用无租户命名空间的业务数据 Key             |

此外，用户退出登录后，应清理属于该用户的敏感客户端缓存。

## **4.8 Authentication Architecture**

本题采用 OIDC Authorization Code Flow + PKCE，并通过 BFF 管理会话。

核心设计：

- Access Token 和 Refresh Token 由 BFF 管理。
- 浏览器仅持有不透明的 Session Cookie。
- Cookie 设置 `HttpOnly`、`Secure` 和适当的 `SameSite` 属性。
- BFF 对状态修改请求执行 CSRF 防护。
- 登录过程验证 `state`、`nonce`、PKCE 和 OIDC Token。
- 会话具有空闲超时和绝对有效期。
- 后端 API 独立验证身份和授权。

这种方式可以降低 JavaScript 直接读取 Access Token 的风险，但不能完全消除 XSS。

如果攻击者能够在页面中执行恶意 JavaScript，仍可能利用用户当前的会话发起请求。

因此还需要 CSP、输入输出安全、依赖治理和敏感操作保护。

## **4.9 大型数据表格架构**

100,000 条记录不应该全部加载到浏览器，然后交给 React 渲染。

假设每条记录包含约 2 KB 的 JSON 数据：

\\[ 100,000\times2KB\approx200MB \\]

这还没有计算：

- JavaScript 对象的内存开销。
- React Component Tree。
- DOM Node。
- 排序和筛选产生的临时对象。
- 网络传输与 JSON Parsing 成本。

因此，需要组合使用以下技术。

| 技术                     | 解决的问题          |
| ---------------------- | -------------- |
| Server-side Pagination | 避免一次性下载全部数据    |
| Server-side Filtering  | 避免浏览器处理全部筛选    |
| Server-side Sorting    | 保证全量数据排序语义     |
| Cursor Pagination      | 改善深分页性能和稳定性    |
| Virtualization         | 限制实际渲染的 DOM 数量 |
| Debouncing             | 降低连续输入产生的请求量   |
| Request Cancellation   | 避免过期查询结果       |
| Async Export           | 避免在浏览器中生成超大型报表 |

### **Virtualization 工作原理**

记录总数：100,000示意可见记录：7

移动滑块模拟滚动位置。实际实现只渲染可见区域及少量 overscan 行，而不是为所有记录创建 DOM。

需要注意，Virtualization 解决的是渲染问题，不是数据传输问题。

即使只渲染 30 行，如果仍然一次性下载 100,000 条数据，网络和内存问题依然存在。

## **4.10 前端性能预算**

为防止系统随着业务模块增加而逐渐退化，需要制定 Performance Budget。

| 指标                              | 初始预算               |
| ------------------------------- | ------------------ |
| Application Shell 初始 JavaScript | ≤ 250 KiB gzip     |
| 首个业务路由额外 JavaScript             | ≤ 150 KiB gzip     |
| 初始 CSS                          | ≤ 80 KiB gzip      |
| 普通列表每次查询                        | 50～100 条记录         |
| 普通虚拟化列表 DOM 行数                  | ≤ 100              |
| 常见交互主线程长任务                      | 尽量避免超过 50 ms       |
| 常规 API 响应体                      | ≤ 200 KiB，特殊接口单独评估 |

这些预算需要纳入 CI/CD 检查。

如果某次 PR 将 Application Shell 的 JavaScript Bundle 从 230 KiB 增加至 450 KiB，Pipeline 应阻止发布，或者要求提供经过审核的例外说明。

# **5. 架构权衡与决策（Trade-offs & Architectural Decisions）**

架构面试中，技术选型本身往往不是最重要的部分。

面试官更希望知道：为什么选择这个方案？替代方案是什么？什么条件下你会改变决定？

## **5.1 ADR-001：Modular Monolith vs Micro Frontend**

### **可选方案**

| 维度    | Modular Monolith | Micro Frontend |
| ----- | ---------------- | -------------- |
| 开发复杂度 | 较低               | 较高             |
| 独立部署  | 默认不支持            | 支持             |
| 运行时集成 | 简单               | 复杂             |
| 共享依赖  | 容易统一             | 需要版本协调         |
| 故障隔离  | 模块级逻辑隔离          | 可进一步实现部署级隔离    |
| 性能开销  | 相对较低             | 可能存在额外开销       |
| 跨模块重构 | 相对容易             | 相对困难           |
| 团队自治  | 中等               | 较高             |
| 运维成本  | 较低               | 较高             |

### **最终决策**

初期采用 Modular Monolith，通过 Monorepo、明确模块边界、CODEOWNERS 和增量构建支持多团队协作。

当以下情况持续出现时，再考虑将部分业务模块拆分为 Micro Frontend：

- 多团队发布协调成为主要交付瓶颈。
- 不同业务模块需要明显不同的发布周期。
- 单一应用的构建和回归测试成本过高。
- 模块已经具备独立的业务边界。
- 团队具备独立部署、监控和回滚能力。

不能因为开发人员数量达到 40 人，就自动认定必须采用 Micro Frontend。

## **5.2 ADR-002：CSR vs SSR**

| 维度        | CSR       | SSR  |
| --------- | --------- | ---- |
| SEO       | 相对不利      | 相对有利 |
| 服务端渲染成本   | 无         | 存在   |
| Hydration | 通常不需要     | 通常需要 |
| 私有业务页面    | 适合        | 同样可行 |
| 首屏性能      | 依赖资源与数据加载 | 可能改善 |
| 部署复杂度     | 较低        | 较高   |

本题主要是登录后的企业管理平台，SEO 不是核心需求。

因此选择：

```plaintext
React + Vite + CSR
```

通过路由级 Code Splitting、静态资源 CDN、合理的数据预加载和缓存满足性能目标。

如果未来需要面向公众的营销页面，可以独立使用 Next.js、SSR 或 SSG。

## **5.3 ADR-003：Zustand vs Redux Toolkit**

Redux Toolkit 的优势包括：

- 明确的 Action 和 Reducer 模型。
- 可追踪的状态变化。
- Middleware。
- 成熟的 DevTools。
- 适合复杂的共享状态治理。

Zustand 的优势包括：

- API 简洁。
- 样板代码较少。
- 容易建立小型领域 Store。
- 支持细粒度 Selector。

本题的大部分业务数据属于 Server State，已经由 TanStack Query 管理。

因此，没有必要为了少量 UI State 引入较复杂的全局状态体系。

选择 Zustand 管理：

```plaintext
Sidebar State
UI Preferences
Temporary Cross-component UI State
```

如果未来存在大量需要可审计、可重放的复杂客户端状态转换，可以重新评估 Redux Toolkit 或 State Machine。

## **5.4 ADR-004：浏览器 Token vs BFF Session**

| 方案                 | 优点                 | 风险与成本                      |
| ------------------ | ------------------ | -------------------------- |
| LocalStorage Token | 实现简单               | XSS 可以直接读取 Token           |
| Memory Token       | 降低持久化暴露            | 刷新与会话恢复更复杂                 |
| BFF Session        | Token 不直接暴露给浏览器 JS | 增加 BFF、Session 和 CSRF 管理成本 |

由于本题包含敏感企业财务数据，采用 BFF Session 是合理的风险与成本权衡。

但 BFF 不是天然安全的，仍然需要正确实现会话管理和 CSRF 防护。

## **5.5 ADR-005：动态表单 vs 硬编码表单**

完全硬编码的表单具有以下优势：

- TypeScript 类型明确。
- 调试容易。
- 可以自由设计交互。
- 业务逻辑直观。

但是，每次修改租户表单规则都需要重新发布前端。

完全配置驱动的表单则存在：

- Schema 复杂度增加。
- 动态配置难以调试。
- 运行时错误风险。
- 配置版本兼容问题。
- 特殊业务交互实现困难。

因此，本题采用混合模式：

```plaintext
固定业务页面
    +
Schema-driven Form
    +
受控的自定义组件注册表
```

通用字段由 Schema 驱动，复杂业务组件通过经过审核的组件注册表实现。

不允许租户通过配置注入任意 JavaScript。

## **5.6 ADR-006：客户端草稿 vs 服务端草稿**

| 方案                | 优点           | 缺点               |
| ----------------- | ------------ | ---------------- |
| LocalStorage      | 简单           | 同步阻塞、容量有限、敏感数据风险 |
| IndexedDB         | 异步、支持结构化数据   | 本地数据生命周期和安全管理复杂  |
| Server-side Draft | 跨设备恢复、集中权限管理 | 依赖网络和后端存储        |

本题包含敏感财务数据，并且不要求完整离线工作。

因此优先采用 Server-side Draft。

用户修改表单后，前端执行防抖自动保存，并设置最大保存等待时间。

保存失败时必须明确提示用户，不能显示虚假的 Saved 状态。

对于非敏感表单，可以在安全评估之后增加受限的 IndexedDB 草稿支持。

# **6. 详细技术实现（Detailed Technical Implementation）**

以下代码用于说明关键架构机制。它们是核心实现示例，不是一个已经集成、编译并完成测试的完整生产项目。

## **6.1 Application Bootstrap**

应用启动时，需要初始化：

```plaintext
Application Configuration
        ↓
Authentication Session
        ↓
Available Tenants
        ↓
Active Tenant Context
        ↓
Permission Snapshot
        ↓
Theme and Localization
        ↓
Application Routes
```

不能在 Tenant Context 尚未确定时就启动业务 API 请求。

```typescript
function App() {
  return (
    <RootErrorBoundary>
      <SessionProvider>
        <AuthenticatedApplication />
      </SessionProvider>
    </RootErrorBoundary>
  );
}

function AuthenticatedApplication() {
  const { session, status } = useSession();

  if (status === "loading") {
    return <ApplicationLoading />;
  }

  if (!session) {
    return <LoginPage />;
  }

  return (
    <TenantProvider userId={session.userId}>
      <TenantApplication userId={session.userId} />
    </TenantProvider>
  );
}

function TenantApplication({
  userId,
}: {
  userId: string;
}) {
  const { tenantId, status } = useTenant();

  if (status !== "ready" || !tenantId) {
    return <TenantSelectionOrLoading />;
  }

  return (
    <TenantScope
      key={`${userId}:${tenantId}`}
      userId={userId}
      tenantId={tenantId}
    />
  );
}
```

这里最重要的是：

```typescript
key={`${userId}:${tenantId}`}
```

当用户或租户发生变化时，React 会重新创建对应的组件子树。

这可以清理属于旧 Tenant Scope 的：

- Component Local State。
- Effect Subscription。
- Form State。
- Tenant-scoped Provider。
- Tenant-scoped Store。

但是，React 的重新挂载不能自动清除定义在模块顶层的全局变量、外部缓存或尚未完成的服务器操作。

因此，还需要进一步设计 Query Cache 和请求生命周期。

## **6.2 Tenant-scoped Query Client**

```typescript
import {
  QueryClient,
  QueryClientProvider,
} from "@tanstack/react-query";

function TenantScope({
  userId,
  tenantId,
}: {
  userId: string;
  tenantId: string;
}) {
  const [queryClient] = React.useState(
    () =>
      new QueryClient({
        defaultOptions: {
          queries: {
            staleTime: 30_000,
            gcTime: 5 * 60_000,
            retry: (failureCount, error) =>
              isTransientError(error) &&
              failureCount < 2,
          },
          mutations: {
            retry: false,
          },
        },
      }),
  );

  React.useEffect(() => {
    return () => {
      void queryClient.cancelQueries();
      queryClient.clear();
    };
  }, [queryClient]);

  return (
    <QueryClientProvider client={queryClient}>
      <TenantIdentityProvider
        userId={userId}
        tenantId={tenantId}
      >
        <PermissionProvider>
          <ThemeProvider>
            <ApplicationRouter />
          </ThemeProvider>
        </PermissionProvider>
      </TenantIdentityProvider>
    </QueryClientProvider>
  );
}
```

每个 Tenant Scope 拥有独立的 Query Client。

即使 Query Key 的设计存在局部遗漏，不同租户也不会默认共享同一个 Query Cache。

这是 Defense in Depth，而不是取消 Query Key 隔离的理由。

在生产实现中，还需要验证 React Strict Mode 下的生命周期行为，以及持久化缓存、后台任务和组件卸载后的 Mutation Callback。

## **6.3 Query Key Factory**

错误的 Query Key：

```typescript
["orders"]
```

如果 Tenant A 和 Tenant B 使用同一个 Query Cache，就可能发生缓存串扰。

正确的设计：

```typescript
type TenantIdentity = {
  userId: string;
  tenantId: string;
};

type OrderFilters = {
  status?: string;
  page: number;
  pageSize: number;
};

export const orderKeys = {
  all: (identity: TenantIdentity) =>
    [
      "user",
      identity.userId,
      "tenant",
      identity.tenantId,
      "orders",
    ] as const,

  list: (
    identity: TenantIdentity,
    filters: OrderFilters,
  ) =>
    [
      ...orderKeys.all(identity),
      "list",
      filters,
    ] as const,

  detail: (
    identity: TenantIdentity,
    orderId: string,
  ) =>
    [
      ...orderKeys.all(identity),
      "detail",
      orderId,
    ] as const,
};
```

这样可以形成明确的缓存层级：

```plaintext
user/alice/tenant/A/orders
    ├── list
    ├── detail/1001
    └── detail/1002

user/alice/tenant/B/orders
    ├── list
    └── detail/1001
```

即使两个租户拥有相同的 Order ID，也不会使用同一个缓存记录。

## **6.4 统一 API Client**

```typescript
class ApiError extends Error {
  constructor(
    public readonly status: number,
    public readonly code: string,
    message: string,
  ) {
    super(message);
  }
}

async function apiRequest<T>(
  tenantId: string,
  path: string,
  decode: (data: unknown) => T,
  signal?: AbortSignal,
): Promise<T> {
  const response = await fetch(
    `/bff/tenants/${encodeURIComponent(tenantId)}${path}`,
    {
      credentials: "same-origin",
      headers: {
        Accept: "application/json",
      },
      signal,
    },
  );

  if (!response.ok) {
    const body = await response
      .json()
      .catch(() => null);

    throw new ApiError(
      response.status,
      body?.code ?? "UNKNOWN_ERROR",
      body?.message ?? "Request failed",
    );
  }

  const data: unknown = await response.json();

  return decode(data);
}
```

这里的 `decode()` 非常重要。

TypeScript 类型在编译之后会被擦除。

以下代码不能验证真实 API 响应：

```typescript
const order = response as Order;
```

如果后端实际返回了错误的数据结构，TypeScript 不会在运行时保护应用。

因此，对于重要的 API Contract，应通过运行时 Schema Validator 或生成的验证器检查数据结构。

## **6.5 TanStack Query 数据访问**

```typescript
function useOrders(filters: OrderFilters) {
  const identity = useTenantIdentity();

  return useQuery({
    queryKey: orderKeys.list(identity, filters),

    queryFn: ({ signal }) =>
      apiRequest(
        identity.tenantId,
        `/orders?${buildQueryString(filters)}`,
        decodeOrderPage,
        signal,
      ),

    staleTime: 30_000,
  });
}
```

TanStack Query 会向 Query Function 提供 `AbortSignal`。

只有将这个 Signal 传递给 `fetch()` 等支持取消的网络客户端，才能真正利用网络请求取消机制。

### **staleTime 与 gcTime 的区别**

假设：

```typescript
staleTime: 30_000
gcTime: 300_000
```

含义是：

- 数据在成功获取后的 30 秒内被认为是 Fresh。
- 数据超过 30 秒后变成 Stale，在适当触发条件下可以重新获取。
- 当 Query 不再被组件使用时，经过 5 分钟可以被垃圾回收。

`staleTime` 并不意味着每隔 30 秒自动发送一次请求。

`gcTime` 也不代表数据只能使用 5 分钟。

这两个参数解决的是不同问题。

## **6.6 Tenant Switching 与 Race Condition**

考虑以下场景：

旧租户 A 的请求比新租户 B 的请求更晚返回。如果共用同一个状态容器，旧数据可能覆盖新数据。

错误实现：

```typescript
async function loadOrders(tenantId: string) {
  const orders = await fetchOrders(tenantId);

  setOrders(orders);
}
```

这个实现没有检查请求发起时的租户与请求完成时的租户是否一致。

对于不经过 Query Client 的手动异步操作，可以使用 Scope Generation。

```typescript
class TenantScopeGuard {
  private generation = 0;

  invalidate(): void {
    this.generation++;
  }

  async execute<T>(
    operation: () => Promise<T>,
    commit: (result: T) => void,
  ): Promise<void> {
    const capturedGeneration = this.generation;

    const result = await operation();

    if (capturedGeneration !== this.generation) {
      return;
    }

    commit(result);
  }
}
```

租户切换时：

```typescript
scopeGuard.invalidate();
```

旧请求即使返回，也不能提交结果到新 Scope。

完整的租户切换流程应该包括：

```plaintext
1. 检查是否存在未保存表单
2. 暂停旧租户的业务交互
3. 取消旧租户的 Query
4. 使旧 Scope Generation 失效
5. 清理旧租户的 UI State
6. 验证目标租户的访问权限
7. 建立新的 Tenant Scope
8. 获取新租户的权限和配置
9. 加载新租户业务页面
10. 恢复用户交互
```

需要注意：

**取消 HTTP 请求不等于取消后端已经开始执行的业务事务。**

例如，用户在提交采购订单之后立即切换租户，旧租户的订单仍可能创建成功。

对于 Mutation，需要通过幂等键、业务状态查询、明确的租户上下文和操作结果处理来保证正确性。

## **6.7 多标签页租户隔离**

一个容易被忽略的问题是：

```plaintext
Tab 1：Tenant A
Tab 2：Tenant B
```

如果 BFF 将当前 Tenant ID 存储在整个用户会话共享的可变变量中，那么 Tab 2 切换租户可能影响 Tab 1。

因此，本题采用显式租户路径：

```http
GET /bff/tenants/tenant-a/orders
```

另一个标签页使用：

```http
GET /bff/tenants/tenant-b/orders
```

BFF 和后端根据当前身份验证用户是否拥有对应租户的访问权限。

不能仅仅因为客户端传入了 `tenant-b`，就认为用户属于该租户。

跨标签页可以通过 `BroadcastChannel` 同步：

- Logout。
- Session Expiration。
- 权限失效通知。

但不应该默认强制同步每个标签页当前选择的 Tenant。

## **6.8 RBAC 与 ABAC 实现**

### **RBAC 数据模型**

```typescript
type Permission =
  | "order:read"
  | "order:create"
  | "order:approve"
  | "order:delete"
  | "user:manage";

type Role = {
  id: string;
  permissions: Permission[];
};
```

例如：

```typescript
const financeManager: Role = {
  id: "finance-manager",
  permissions: [
    "order:read",
    "order:approve",
  ],
};
```

RBAC 可以回答：

```plaintext
这个用户是否具有订单审批权限？
```

但无法单独回答：

```plaintext
这个用户是否能够审批这一张特定订单？
```

这需要 ABAC。

### **ABAC 数据模型**

```typescript
type UserContext = {
  userId: string;
  tenantId: string;
  departmentId: string;
  approvalLimit: number;
  permissions: Permission[];
};

type OrderResource = {
  id: string;
  tenantId: string;
  departmentId: string;
  amount: number;
  currency: string;
  status: string;
};
```

前端可以根据权限快照进行初步判断：

```typescript
function canDisplayApproveAction(
  user: UserContext,
  order: OrderResource,
): boolean {
  return (
    user.permissions.includes("order:approve") &&
    user.tenantId === order.tenantId &&
    user.departmentId === order.departmentId &&
    order.currency === "EUR" &&
    order.amount <= user.approvalLimit &&
    order.status === "PENDING"
  );
}
```

实际项目中，金额比较应采用明确的货币与精度模型，例如最小货币单位整数或 Decimal 类型。

对于复杂权限规则，更推荐由后端返回资源级 Capability：

```json
{
  "id": "order-1001",
  "status": "PENDING",
  "allowedActions": [
    "READ",
    "APPROVE"
  ]
}
```

这样可以避免在前后端重复维护复杂授权规则。

### **Permission Component**

```typescript
function Can({
  permission,
  children,
}: {
  permission: Permission;
  children: React.ReactNode;
}) {
  const { permissions } = usePermissions();

  if (!permissions.includes(permission)) {
    return null;
  }

  return <>{children}</>;
}
```

使用方式：

```typescript
<Can permission="order:approve">
  <ApproveOrderButton orderId={order.id} />
</Can>
```

需要明确：这个组件只能控制 UI 展示。

真正的审批 API 仍必须执行完整的授权验证。

## **6.9 权限动态失效**

假设管理员在用户操作期间撤销了该用户的审批权限。

系统不能等待用户下一次登录才更新权限。

可以采用：

- 权限快照版本号。
- 短期权限缓存。
- SSE 权限变更通知。
- 窗口重新获得焦点时重新验证。
- API 返回 403 时触发相关权限重新获取。

例如：

```typescript
function handlePermissionChanged(
  queryClient: QueryClient,
  identity: TenantIdentity,
) {
  void queryClient.invalidateQueries({
    queryKey: [
      "permissions",
      identity.userId,
      identity.tenantId,
    ],
  });
}
```

但是，即使通知丢失，后端仍然必须按照最新有效授权策略拒绝非法操作。

前端权限刷新机制不能成为安全正确性的必要前提。

## **6.10 Schema-driven Form Engine**

### **JSON Schema**

```json
{
  "type": "object",
  "required": [
    "supplier",
    "amount"
  ],
  "properties": {
    "supplier": {
      "type": "string",
      "minLength": 1
    },
    "amount": {
      "type": "number",
      "minimum": 0.01
    },
    "vatNumber": {
      "type": "string"
    },
    "justification": {
      "type": "string"
    }
  },
  "if": {
    "required": ["amount"],
    "properties": {
      "amount": {
        "exclusiveMinimum": 10000
      }
    }
  },
  "then": {
    "required": ["justification"],
    "properties": {
      "justification": {
        "minLength": 20
      }
    }
  }
}
```

JSON Schema 描述数据结构与校验规则。

UI Schema 则描述字段应该如何显示。

```json
{
  "schemaVersion": 3,
  "fields": [
    {
      "name": "supplier",
      "component": "SupplierSelect"
    },
    {
      "name": "amount",
      "component": "CurrencyInput"
    },
    {
      "name": "vatNumber",
      "component": "TextInput"
    },
    {
      "name": "justification",
      "component": "TextArea",
      "visibleWhen": {
        "field": "amount",
        "operator": "gt",
        "value": 10000
      }
    }
  ]
}
```

### **Component Registry**

```typescript
const componentRegistry = {
  TextInput,
  TextArea,
  CurrencyInput,
  SupplierSelect,
} as const;

type ComponentName =
  keyof typeof componentRegistry;

type FieldDefinition = {
  name: string;
  component: ComponentName;
};
```

Form Renderer：

```typescript
function DynamicField({
  field,
}: {
  field: FieldDefinition;
}) {
  const Component =
    componentRegistry[field.component];

  if (!Component) {
    return <UnsupportedField />;
  }

  return <Component name={field.name} />;
}
```

配置中的 Component Name 必须经过运行时白名单验证。

不能允许配置任意指定：

```typescript
eval(configuration.expression);
```

这会将动态表单配置变成任意代码执行机制。

### **动态表单交互示例**

### **Purchase Request Form**

Schema-driven UI 演示Tenant Configuration

GermanySpain

Supplier

Purchase Amount (€)

VAT Number

Schema Validation

Valid

将金额修改为 10,000 欧元以上，可以观察条件字段与校验规则的动态变化。此示例仅演示客户端规则，不执行真实采购操作。

### **Schema Versioning**

用户可能在 Schema Version 3 下创建草稿，但管理员随后发布 Version 4。

草稿数据应保存：

```json
{
  "draftId": "draft-1001",
  "tenantId": "tenant-a",
  "formType": "purchase-request",
  "schemaVersion": 3,
  "revision": 7,
  "data": {
    "supplier": "supplier-100",
    "amount": 5000
  }
}
```

恢复草稿时必须判断：

- 旧版本 Schema 是否仍然可用。
- 是否存在迁移规则。
- 是否新增必填字段。
- 是否删除了旧字段。
- 字段类型是否发生变化。
- 是否需要用户重新确认部分数据。

不能直接假设旧草稿一定符合新 Schema。

## **6.11 自动保存与并发修改**

假设用户连续修改金额：

```plaintext
Request A: amount = 100
Request B: amount = 200
```

由于网络延迟，Request B 可能先到达服务器，而 Request A 后到达。

如果服务端简单覆盖草稿，最终金额可能变回 100。

可以使用 Optimistic Concurrency Control。

```http
PUT /bff/tenants/tenant-a/drafts/draft-1001
If-Match: "revision-7"
Content-Type: application/json
```

服务端成功保存后返回：

```http
HTTP/1.1 200 OK
ETag: "revision-8"
```

如果另一个请求已经更新了草稿版本：

```http
HTTP/1.1 412 Precondition Failed
```

前端需要重新获取最新草稿，并根据业务规则处理冲突。

自动保存机制应包含：

- Debounce，例如停止输入 1 秒后保存。
- Maximum Wait，例如持续输入时每 5 秒尝试保存。
- 单个草稿的保存请求串行化。
- Revision 或 ETag。
- 保存失败提示。
- 离开页面前的未保存修改警告。

本题的 5 秒草稿恢复目标是在网络和草稿服务正常、保存延迟满足预算的条件下定义的。

如果网络已经断开，而系统又不允许本地持久化敏感数据，就不能保证所有修改均可恢复。

## **6.12 大型数据表格实现**

### **API Contract**

```http
GET /bff/tenants/tenant-a/orders
    ?status=PENDING
    &sort=createdAt:desc
    &limit=100
    &cursor=opaque-cursor
```

响应：

```json
{
  "items": [
    {
      "id": "order-1001",
      "status": "PENDING",
      "amount": 5000
    }
  ],
  "nextCursor": "next-opaque-cursor",
  "hasNextPage": true
}
```

Cursor 应由后端生成，并与当前排序及查询条件绑定。

排序还需要稳定的唯一 Tie-breaker，例如：

```sql
ORDER BY created_at DESC, id DESC
```

否则，当多条记录具有相同的 `created_at` 时，可能出现重复记录或遗漏。

对于实时变化的数据集，Cursor Pagination 本身也不保证完整快照一致性；需要严格一致的导出或批处理时，应使用服务端 Snapshot 等机制。

### **Virtualized Table**

```typescript
function OrderTable({
  rows,
}: {
  rows: Order[];
}) {
  const parentRef =
    React.useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: rows.length,

    getScrollElement: () => parentRef.current,

    estimateSize: () => 44,

    overscan: 10,

    getItemKey: (index) => rows[index].id,
  });

  return (
    <div
      ref={parentRef}
      style={{
        height: 600,
        overflow: "auto",
      }}
    >
      <div
        style={{
          height: virtualizer.getTotalSize(),
          position: "relative",
        }}
      >
        {virtualizer
          .getVirtualItems()
          .map((item) => (
            <div
              key={item.key}
              style={{
                position: "absolute",
                top: 0,
                width: "100%",
                height: item.size,
                transform:
                  `translateY(${item.start}px)`,
              }}
            >
              <OrderRow
                order={rows[item.index]}
              />
            </div>
          ))}
      </div>
    </div>
  );
}
```

如果容器高度为 600 px，每行高度为 44 px：

\\[ VisibleRows\approx\frac{600}{44}\approx14 \\]

再加上前后各 10 行 Overscan，实际需要渲染的行数通常约为 34 行。

无论已加载数据包含 100 条还是 10,000 条，都不需要同时创建所有 DOM Row。

生产实现还需要处理键盘导航、焦点管理、动态行高、表头关联和屏幕阅读器支持。

### **批量选择全部查询结果**

如果用户筛选出 80,000 条订单，并点击 Select All，不能为了记录选中状态而下载全部 80,000 个 ID。

可以使用两种选择模式：

```typescript
type Selection =
  | {
      mode: "EXPLICIT";
      selectedIds: string[];
    }
  | {
      mode: "ALL_MATCHING";
      filterSnapshot: OrderFilters;
      excludedIds: string[];
    };
```

第二种模式表示：

```plaintext
选择所有满足指定筛选条件的记录，
但排除 excludedIds 中的记录。
```

后端需要重新验证：

- 当前 Tenant。
- 用户权限。
- 筛选条件。
- 实际影响记录数量。
- 每条记录是否允许执行对应操作。

对于不可逆的批量操作，应使用明确的影响范围确认、服务端任务或快照机制。

## **6.13 Design System**

Design System 不应该只是一个包含 Button 和 Input 的组件库。

它应该包含以下层次：

### **Design Token**

```css
:root {
  --color-primary: #2563eb;
  --color-danger: #dc2626;

  --spacing-sm: 4px;
  --spacing-md: 8px;
  --spacing-lg: 16px;

  --font-size-body: 14px;
  --border-radius-md: 6px;
}
```

Tenant Theme：

```css
[data-tenant-theme="tenant-a"] {
  --color-primary: #166534;
}

[data-tenant-theme="tenant-b"] {
  --color-primary: #7c3aed;
}
```

### **Tenant Theming 演示**

Tenant ATenant BDefault

同一套组件通过 Design Token 改变品牌主题，不需要为每个租户复制 React Component。

租户主题配置必须经过验证，例如限制颜色格式、检查对比度，并限制 Logo 资源来源。

不能允许租户注入任意 CSS 或 HTML。

### **组件 API 设计**

不推荐：

```typescript
<Button
  color="#ff0000"
  fontSize="13px"
  padding="12px"
  borderRadius="4px"
/>
```

推荐：

```typescript
<Button
  variant="danger"
  size="medium"
  disabled={isSubmitting}
>
  Delete Order
</Button>
```

第二种方式表达的是组件的业务语义，而不是具体视觉实现。

这样可以集中管理：

- 颜色。
- 尺寸。
- Hover 状态。
- Focus 状态。
- Disabled 状态。
- Accessibility。
- 主题切换。

## **6.14 Routing 与 Code Splitting**

300 个业务页面不应该全部进入初始 JavaScript Bundle。

```typescript
const router = createBrowserRouter([
  {
    path: "/",
    Component: ApplicationLayout,

    children: [
      {
        path: "employees",
        lazy: () =>
          import("@domains/employee/routes"),
      },
      {
        path: "procurement",
        lazy: () =>
          import("@domains/procurement/routes"),
      },
      {
        path: "finance",
        lazy: () =>
          import("@domains/finance/routes"),
      },
      {
        path: "analytics",
        lazy: () =>
          import("@domains/analytics/routes"),
      },
    ],
  },
]);
```

每个路由模块需要导出 Router 所要求的组件、Loader 或 ErrorBoundary。

用户访问 Procurement 时，不必立即下载 Finance 和 Analytics 的全部实现。

可以进一步根据：

- 用户权限。
- 常用页面。
- 网络状况。
- 用户鼠标悬停或导航意图。

执行有选择的 Prefetch。

但不能无条件预加载所有业务模块，否则会抵消 Code Splitting 的收益。

## **6.15 React Rendering 与性能优化**

假设 Application Context 包含：

```typescript
{
  user,
  tenant,
  permissions,
  theme,
  language,
  sidebarOpen,
  notifications
}
```

如果所有组件都订阅这个 Context，那么 Sidebar 状态变化也可能导致大量无关组件重新渲染。

更合理的设计是根据状态所有权和更新频率拆分：

```plaintext
SessionContext
TenantContext
PermissionContext
ThemeContext
LocalizationContext
UIStore
```

对于 Zustand，应使用细粒度 Selector。

不推荐：

```typescript
const state = useUIStore();
```

推荐：

```typescript
const sidebarOpen = useUIStore(
  (state) => state.sidebarOpen,
);
```

这样，Notification 更新时，不依赖 Notification 的 Sidebar 组件不需要因此重新渲染。

### **Memoization**

```typescript
const OrderRow = React.memo(
  function OrderRow({
    order,
  }: {
    order: Order;
  }) {
    return (
      <div>
        {order.id} - {order.status}
      </div>
    );
  },
);
```

`React.memo` 默认通过浅比较判断 Props 是否变化。

如果父组件每次渲染都创建新的 Order 对象，即使内容相同，Memoization 也可能失效。

同样，`useMemo` 和 `useCallback` 本身具有成本。

正确的性能优化流程应该是：

```plaintext
发现性能问题
    ↓
React Profiler / Performance Recording
    ↓
定位组件与更新来源
    ↓
修改状态边界或渲染策略
    ↓
重新测量
    ↓
确认性能改善
```

不能把大量使用 `useMemo` 作为代码质量标准。

## **6.16 Error Boundary 与故障隔离**

错误的架构：

```typescript
<ErrorBoundary>
  <EntireApplication />
</ErrorBoundary>
```

虽然能够避免部分未捕获的渲染错误，但任何业务模块发生异常都可能导致整个应用进入错误页面。

推荐分层隔离：

```typescript
<RootErrorBoundary>
  <ApplicationShell>
    <Navigation />

    <ModuleErrorBoundary>
      <Suspense fallback={<ModuleLoading />}>
        <BusinessModule />
      </Suspense>
    </ModuleErrorBoundary>
  </ApplicationShell>
</RootErrorBoundary>
```

Analytics 模块发生故障时，导航、订单与审批功能仍然可以继续使用。

Error Boundary 主要处理子组件渲染和生命周期中的错误。

它不能自动捕获所有：

- Event Handler 错误。
- 普通异步回调错误。
- Error Boundary 自身的错误。
- 网络请求错误。

因此，网络请求仍需要 Query Error Handling，事件处理仍需要适当的异常处理机制。

## **6.17 API Retry 策略**

不能对所有失败请求执行自动重试。

| 错误                      | 处理方式                 |
| ----------------------- | -------------------- |
| 400 Bad Request         | 不重试，显示校验错误           |
| 401 Unauthorized        | 按会话策略刷新或重新登录         |
| 403 Forbidden           | 不重试，更新权限状态           |
| 404 Not Found           | 通常不重试                |
| 409 Conflict            | 根据业务冲突处理             |
| 412 Precondition Failed | 重新获取版本并解决冲突          |
| 429 Too Many Requests   | 遵循 Retry-After 和重试预算 |
| 502 / 503 / 504         | 对适合重试的请求执行有限重试       |
| Network Error           | 根据请求语义执行有限重试         |

例如，查询订单通常可以安全重试。

创建订单则不能仅因为请求超时就自动再次提交。

需要后端支持 Idempotency Key：

```http
POST /bff/tenants/tenant-a/orders
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
```

同一个业务操作的重试必须复用相同的 Idempotency Key。

如果用户发起了新的独立业务操作，则应该生成新的 Key。

## **6.18 前端安全防护**

### **XSS**

React 默认会对普通 JSX 文本进行转义，但以下方式仍然存在风险：

```typescript
<div
  dangerouslySetInnerHTML={{
    __html: untrustedContent,
  }}
/>
```

如果业务必须显示富文本，应使用经过安全评估的 HTML Sanitizer，并限制允许的标签和属性。

同时避免：

- `eval()`。
- 不可信的动态脚本。
- 不受限制的 URL。
- 将用户输入拼接进 HTML。
- 未经审核的第三方 Script。

### **Content Security Policy**

示例：

```http
Content-Security-Policy:
  default-src 'self';
  script-src 'self';
  object-src 'none';
  base-uri 'none';
  frame-ancestors 'none';
  connect-src 'self';
  img-src 'self' https://approved-cdn.example;
  style-src 'self';
```

这是一份需要根据实际构建产物调整的初始策略。

例如，Virtualized Table 使用动态 Inline Style，某些 UI Library 也可能依赖运行时样式。需要评估相应 CSP 指令、Nonce 或替代实现，并进行兼容性测试，而不是直接放宽所有安全限制。

### **CSRF**

BFF 使用 Cookie Session 时，浏览器可能自动携带 Cookie。

因此需要组合使用：

- `SameSite` Cookie。
- CSRF Token。
- Origin 验证。
- 状态修改操作禁止使用 GET。
- 严格的 CORS 策略。

### **敏感数据缓存**

包含用户、租户、权限和财务数据的响应通常不应该进入共享 CDN Cache。

例如：

```http
Cache-Control: private, no-store
```

静态 JavaScript 和 CSS 可以使用：

```http
Cache-Control: public, max-age=31536000, immutable
```

前提是资源文件名包含内容 Hash。

## **6.19 Internationalization**

错误实现：

```typescript
const message =
  "Order " + orderId + " has been approved";
```

这种方式难以适应不同语言的语序和语法。

推荐：

```typescript
t("orders.approved", {
  orderId,
});
```

日期：

```typescript
new Intl.DateTimeFormat("es-ES", {
  dateStyle: "medium",
  timeZone: "Europe/Madrid",
}).format(date);
```

货币：

```typescript
new Intl.NumberFormat("de-DE", {
  style: "currency",
  currency: "EUR",
}).format(12345.67);
```

### **Internationalization 演示**

EspañaGermanyUSAChina

相同金额：12345.67 EUR

# **12.345,67 €**

相同日期

## **lunes, 28 de diciembre de 2026**

Locale、Currency 和 Time Zone 是不同概念。

例如，一个西班牙用户可能使用英语界面，查看以美元计价的订单，并按照纽约时区显示业务时间。

因此不能简单地从用户语言推导所有区域配置。

## **6.20 Monorepo 模块边界检查**

Nx 可以通过 Tag 和 ESLint Rule 对模块依赖进行约束。

例如：

```javascript
{
  "@nx/enforce-module-boundaries": [
    "error",
    {
      "depConstraints": [
        {
          "sourceTag": "scope:shared",
          "onlyDependOnLibsWithTags": [
            "scope:shared"
          ]
        },
        {
          "sourceTag": "scope:platform",
          "onlyDependOnLibsWithTags": [
            "scope:platform",
            "scope:shared"
          ]
        },
        {
          "sourceTag": "scope:procurement",
          "onlyDependOnLibsWithTags": [
            "scope:procurement",
            "scope:platform",
            "scope:shared",
            "scope:contracts"
          ]
        }
      ]
    }
  ]
}
```

每个 Library 还可以增加类型维度：

```plaintext
type:feature
type:data-access
type:ui
type:model
type:utility
```

并进一步限制：

```plaintext
type:ui 不得依赖 type:feature
type:model 不得依赖 type:data-access
type:utility 不得依赖 type:feature
```

这样，架构规则不只是存在于 Confluence 文档中，而是能够在开发阶段自动执行。

## **6.21 前端部署与回滚**

前端静态资源应该采用不可变版本。

```plaintext
releases/
├── v2026.12.01/
│   ├── index.html
│   └── assets/
│       ├── main.a8d3f2.js
│       └── finance.b9e4c1.js
│
└── v2026.12.02/
    ├── index.html
    └── assets/
        ├── main.c7f2a9.js
        └── finance.d8e5b2.js
```

发布流程：

\#chatgpt-mermaid-\_r_22u\_{font-family:ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace,-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(255, 255, 255);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_22u\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_22u\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_22u\_ .error-icon{fill:rgba(255, 255, 255, 0.03);}#chatgpt-mermaid-\_r_22u\_ .error-text{fill:rgb(255, 255, 255);stroke:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_22u\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_22u\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_22u\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_22u\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_22u\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_22u\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_22u\_ .marker{fill:rgba(255, 255, 255, 0.498);stroke:rgba(255, 255, 255, 0.498);}#chatgpt-mermaid-\_r_22u\_ .marker.cross{stroke:rgba(255, 255, 255, 0.498);}#chatgpt-mermaid-\_r_22u\_ svg{font-family:ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace,-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_22u\_ p{margin:0;}#chatgpt-mermaid-\_r_22u\_ .label{font-family:ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace,-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_22u\_ .cluster-label text{fill:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_22u\_ .cluster-label span{color:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_22u\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_22u\_ .label text,#chatgpt-mermaid-\_r_22u\_ span{fill:rgb(255, 255, 255);color:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_22u\_ .node rect,#chatgpt-mermaid-\_r_22u\_ .node circle,#chatgpt-mermaid-\_r_22u\_ .node ellipse,#chatgpt-mermaid-\_r_22u\_ .node polygon,#chatgpt-mermaid-\_r_22u\_ .node path{fill:rgb(21, 32, 63);stroke:rgb(151, 179, 255);stroke-width:1px;}#chatgpt-mermaid-\_r_22u\_ .rough-node .label text,#chatgpt-mermaid-\_r_22u\_ .node .label text,#chatgpt-mermaid-\_r_22u\_ .image-shape .label,#chatgpt-mermaid-\_r_22u\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_22u\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_22u\_ .rough-node .label,#chatgpt-mermaid-\_r_22u\_ .node .label,#chatgpt-mermaid-\_r_22u\_ .image-shape .label,#chatgpt-mermaid-\_r_22u\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_22u\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_22u\_ .root .anchor path{fill:rgba(255, 255, 255, 0.498)!important;stroke-width:0;stroke:rgba(255, 255, 255, 0.498);}#chatgpt-mermaid-\_r_22u\_ .arrowheadPath{fill:rgba(255, 255, 255, 0.498);}#chatgpt-mermaid-\_r_22u\_ .edgePath .path{stroke:rgba(255, 255, 255, 0.498);stroke-width:1px;}#chatgpt-mermaid-\_r_22u\_ .flowchart-link{stroke:rgba(255, 255, 255, 0.498);fill:none;}#chatgpt-mermaid-\_r_22u\_ .edgeLabel{background-color:rgb(31, 31, 36);text-align:center;}#chatgpt-mermaid-\_r_22u\_ .edgeLabel p{background-color:rgb(31, 31, 36);}#chatgpt-mermaid-\_r_22u\_ .edgeLabel rect{opacity:0.5;background-color:rgb(31, 31, 36);fill:rgb(31, 31, 36);}#chatgpt-mermaid-\_r_22u\_ .labelBkg{background-color:rgba(31, 31, 36, 0.5);}#chatgpt-mermaid-\_r_22u\_ .cluster rect{fill:rgba(255, 255, 255, 0.03);stroke:rgba(255, 255, 255, 0.082);stroke-width:1px;}#chatgpt-mermaid-\_r_22u\_ .cluster text{fill:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_22u\_ .cluster span{color:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_22u\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace,-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgba(255, 255, 255, 0.03);border:1px solid rgba(255, 255, 255, 0.082);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_22u\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_22u\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_22u\_ .icon-shape,#chatgpt-mermaid-\_r_22u\_ .image-shape{background-color:rgb(31, 31, 36);text-align:center;}#chatgpt-mermaid-\_r_22u\_ .icon-shape p,#chatgpt-mermaid-\_r_22u\_ .image-shape p{background-color:rgb(31, 31, 36);padding:2px;}#chatgpt-mermaid-\_r_22u\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_22u\_ .image-shape .label rect{opacity:0.5;background-color:rgb(31, 31, 36);fill:rgb(31, 31, 36);}#chatgpt-mermaid-\_r_22u\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_22u\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_22u\_ .node .neo-node{stroke:rgb(151, 179, 255);}#chatgpt-mermaid-\_r_22u\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_22u\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_22u\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_22u\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_22u\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_22u\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_22u\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_22u\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_22u\_ [data-look="neo"].node .neo-line path{stroke:rgb(151, 179, 255);filter:none;}#chatgpt-mermaid-\_r_22u\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_22u\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_22u\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_22u\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_22u\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_22u\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_22u\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_22u\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(151, 179, 255);}#chatgpt-mermaid-\_r_22u\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(151, 179, 255);}#chatgpt-mermaid-\_r_22u\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_22u\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_22u\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(31, 31, 36);stroke:rgb(151, 179, 255);stroke-width:1px;}#chatgpt-mermaid-\_r_22u\_ .node rect,#chatgpt-mermaid-\_r_22u\_ .node circle,#chatgpt-mermaid-\_r_22u\_ .node ellipse,#chatgpt-mermaid-\_r_22u\_ .node polygon,#chatgpt-mermaid-\_r_22u\_ .node path{fill:rgb(21, 32, 63);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_22u\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_22u\_ .mermaid-decision .label-container{fill:rgb(31, 31, 36);stroke:rgb(151, 179, 255);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_22u\_ .edgePaths .flowchart-link{stroke:rgba(255, 255, 255, 0.498);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_22u\_ .marker{fill:rgba(255, 255, 255, 0.498);stroke:rgba(255, 255, 255, 0.498);}#chatgpt-mermaid-\_r_22u\_ :root{--mermaid-font-family:ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace,-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Build ApplicationRun TestsUpload Immutable AssetsVerify AssetsPublish New ReleasePointerCanary ValidationHealthy?Full RolloutRestore PreviousRelease PointerVerify RollbackYesNo

关键原则：

1. 先上传完整静态资源。
2. 验证资源可用性。
3. 再切换入口 HTML 或 Release Pointer。
4. 保留仍可能被活跃用户引用的旧版本资源。
5. 回滚时切换至上一个已验证版本。
6. 对 HTML 和 Release Manifest 使用短缓存或重新验证策略。

如果先删除旧版本 Chunk，那么仍在使用旧页面的用户可能遇到：

```plaintext
ChunkLoadError
```

因为他们的浏览器还在尝试加载旧版本 JavaScript 文件。

前端回滚也要求后端 API 保持兼容，否则旧前端版本恢复后仍然无法正常工作。

## **6.22 前端灾难恢复**

静态前端应用的灾难恢复可以通过：

```plaintext
Primary CDN
    ↓
Primary Static Origin
    +
Secondary Static Origin
    +
Backup Delivery Path
```

实现。

需要备份和复制的内容包括：

- 已发布的静态资源。
- Release Manifest。
- Application Configuration。
- Tenant Theme Assets。
- 基础设施配置。
- 部署与回滚记录。

本题对已发布且已确认复制完成的前端静态版本，可以将 RPO 目标设为 0，即不丢失已确认发布的版本。

但这不代表业务数据库的 RPO 也是 0。

完整用户旅程的灾难恢复还依赖 BFF、Identity Provider、业务 API 和数据存储。本题只负责定义这些依赖的前端集成要求，不替代后端和 AWS 灾难恢复架构设计。

## **6.23 Frontend Observability**

需要监控的主要指标：

| 类别              | 指标                            |
| --------------- | ----------------------------- |
| Performance     | LCP、INP、CLS                   |
| Reliability     | JavaScript Error Rate         |
| Network         | API Latency、Timeout Rate      |
| Authentication  | Login Success Rate            |
| Business        | Order Submission Success Rate |
| Deployment      | Release Error Rate            |
| Resources       | Chunk Loading Failure         |
| Tenant          | 按租户或租户群组统计的异常                 |
| User Experience | 页面切换时间、操作失败率                  |

错误事件示例：

```json
{
  "event": "frontend_error",
  "applicationVersion": "2026.12.02",
  "module": "procurement",
  "route": "/procurement/orders",
  "errorCode": "ORDER_LOAD_FAILED",
  "traceId": "trace-123456",
  "browser": "Chrome",
  "environment": "production"
}
```

禁止在日志中记录：

- Access Token。
- Session Cookie。
- 用户密码。
- 完整财务数据。
- 未经批准的个人信息。
- 完整业务表单内容。

Trace Context 可以用于关联前端请求、BFF 和后端服务。

但是，Trace ID 不是身份认证信息，也不能作为授权凭据。

# **7. 测试策略与量化验收标准（Testing Strategy & Acceptance Criteria）**

测试不能仅仅证明 React Component 能够成功渲染。

架构验收必须证明整个系统满足业务需求、安全要求、性能目标和故障恢复要求。

## **7.1 测试分层**

测试金字塔之外，还需要独立的安全、性能、无障碍和故障注入测试。

## **7.2 Unit Test**

重点测试：

- Permission Evaluation。
- Query Key Factory。
- Dynamic Form Validation。
- Currency Formatting。
- Tenant Scope Guard。
- 数据转换函数。
- 状态转换规则。

例如：

```typescript
describe("orderKeys", () => {
  it("isolates cache keys by tenant", () => {
    const tenantA = {
      userId: "alice",
      tenantId: "tenant-a",
    };

    const tenantB = {
      userId: "alice",
      tenantId: "tenant-b",
    };

    expect(
      orderKeys.detail(tenantA, "1001"),
    ).not.toEqual(
      orderKeys.detail(tenantB, "1001"),
    );
  });

  it("isolates cache keys by user", () => {
    const alice = {
      userId: "alice",
      tenantId: "tenant-a",
    };

    const bob = {
      userId: "bob",
      tenantId: "tenant-a",
    };

    expect(
      orderKeys.detail(alice, "1001"),
    ).not.toEqual(
      orderKeys.detail(bob, "1001"),
    );
  });
});
```

### **验收标准**

- 核心安全与状态转换规则必须覆盖正常和异常分支。
- 关键边界条件必须有明确测试。
- 所有已知严重缺陷必须具备 Regression Test。
- 可以设置整体 Line Coverage ≥ 80%、Branch Coverage ≥ 75% 作为初始 Quality Gate，但不能将覆盖率等同于正确性。

## **7.3 多租户隔离测试**

这是本题最重要的测试类别之一。

### **TC-01：租户缓存隔离**

**前置条件：**

```plaintext
Tenant A Order 1001: amount = 5000
Tenant B Order 1001: amount = 9000
```

测试步骤：

1. 登录同时属于 A 和 B 的用户。
2. 进入 Tenant A。
3. 打开 Order 1001。
4. 确认金额为 5000。
5. 切换 Tenant B。
6. 打开 Order 1001。
7. 检查页面、Query Cache 和持久化状态。

验收标准：

- Tenant B 页面只显示 9000。
- 不允许短暂闪现 Tenant A 的金额。
- 不允许使用 Tenant A 的权限快照。
- 不允许恢复 Tenant A 的草稿。
- 不允许旧租户数据进入新租户缓存。

### **TC-02：租户切换 Race Condition**

测试条件：

```plaintext
Tenant A API latency: 2000 ms
Tenant B API latency: 100 ms
```

执行顺序：

```plaintext
T0:   发起 Tenant A 请求
T100: 切换 Tenant B
T200: Tenant B 返回
T2000: Tenant A 返回
```

验收标准：

- Tenant B 页面始终显示 Tenant B 的数据。
- Tenant A 请求被取消，或其结果被正确隔离。
- 旧请求不能触发新租户的 Notification。
- 旧请求不能修改新租户的 Query Cache。
- 页面不会进入无限 Loading 状态。

### **TC-03：直接访问其他租户 API**

用户只属于 Tenant A。

直接发送：

```http
GET /bff/tenants/tenant-b/orders
```

验收标准：

```http
HTTP/1.1 403 Forbidden
```

或者根据资源隐藏策略返回 404。

无论使用何种响应策略，都不能返回 Tenant B 的业务数据。

### **TC-04：多标签页隔离**

```plaintext
Tab 1 → Tenant A
Tab 2 → Tenant B
```

在 Tab 2 切换至 Tenant C 后，Tab 1 继续查询 Tenant A 的订单。

验收标准：

- Tab 1 的请求仍明确归属于 Tenant A。
- Tab 2 不会改变 Tab 1 的租户授权上下文。
- 任意标签页退出登录后，其他标签页能够正确处理会话失效。

## **7.4 Playwright E2E 测试示例**

```typescript
test("tenant switch never displays old data", async ({
  page,
}) => {
  await loginAsMultiTenantUser(page);

  await page.route(
    "**/bff/tenants/tenant-a/orders*",
    async (route) => {
      await new Promise((resolve) =>
        setTimeout(resolve, 2000),
      );

      await route.fulfill({
        json: {
          items: [
            {
              id: "1001",
              reference: "TENANT-A-ORDER",
            },
          ],
        },
      }).catch(() => {
        // Request may have been cancelled.
      });
    },
  );

  await page.route(
    "**/bff/tenants/tenant-b/orders*",
    async (route) => {
      await route.fulfill({
        json: {
          items: [
            {
              id: "1001",
              reference: "TENANT-B-ORDER",
            },
          ],
        },
      });
    },
  );

  const requestStarted = page.waitForRequest(
    "**/bff/tenants/tenant-a/orders*",
  );

  await page.goto(
    "/tenants/tenant-a/procurement/orders",
  );

  await requestStarted;

  await page
    .getByRole("button", {
      name: "Switch tenant",
    })
    .click();

  await page
    .getByRole("option", {
      name: "Tenant B",
    })
    .click();

  await expect(
    page.getByText("TENANT-B-ORDER"),
  ).toBeVisible();

  await expect(
    page.getByText("TENANT-A-ORDER"),
  ).toHaveCount(0);

  // Observe the state after the delayed A response.
  await page.waitForTimeout(2100);

  await expect(
    page.getByText("TENANT-B-ORDER"),
  ).toBeVisible();

  await expect(
    page.getByText("TENANT-A-ORDER"),
  ).toHaveCount(0);
});
```

这里的固定等待用于演示延迟响应测试。生产测试更适合使用可控 Promise Barrier 或明确的请求完成事件，以减少不稳定测试。

如果需要证明切换期间从未发生数据闪现，还应记录切换后的 DOM Mutation，而不能只检查两个离散时间点。

## **7.5 权限测试矩阵**

| 测试场景                     | UI 预期       | API 预期    |
| ------------------------ | ----------- | --------- |
| 无审批权限                    | 不显示 Approve | 403       |
| 有权限且属于当前部门               | 显示 Approve  | 成功        |
| 有角色但不属于当前部门              | 不显示或禁用      | 403       |
| 超过审批金额限制                 | 不允许审批       | 拒绝操作      |
| 访问其他租户订单                 | 不显示数据       | 403 或 404 |
| 权限运行期间被撤销                | 刷新权限状态      | 拒绝后续操作    |
| 手动修改客户端 Permission State | UI 可能被篡改    | 仍然拒绝非法操作  |
| 直接调用隐藏按钮对应 API           | 不适用         | 仍然执行授权检查  |

安全测试必须使用真实后端授权链路。

仅通过 MSW Mock 返回 403，不能证明生产后端不存在越权漏洞。

## **7.6 动态表单测试**

| 测试数据                 | 预期结果                |
| -------------------- | ------------------- |
| Amount = 9,999.99    | 不强制填写 Justification |
| Amount = 10,000      | 不强制填写 Justification |
| Amount = 10,000.01   | 必须填写 Justification  |
| Amount = -100        | 校验失败                |
| Supplier 为空          | 校验失败                |
| Justification 长度为 19 | 校验失败                |
| Justification 长度为 20 | 校验成功                |
| 未知 Component Name    | 拒绝配置或显示安全错误         |
| 配置包含恶意脚本             | 不执行脚本               |
| 草稿 Schema Version 过旧 | 执行迁移或要求重新确认         |
| 两个标签页修改同一草稿          | 检测版本冲突              |
| 自动保存请求乱序             | 不允许旧版本覆盖新版本         |

验收标准还包括前后端 Schema 校验结果一致。

前端校验通过不意味着后端必须接受该业务操作。

## **7.7 大型数据表格性能测试**

测试数据：

```plaintext
Total Orders: 100,000
Page Size: 100
Viewport Height: 600 px
Row Height: 44 px
Overscan: 10
```

| 测试项目       | 验收标准                                    |
| ---------- | --------------------------------------- |
| 初次查询       | API p95 ≤ 500 ms                        |
| 页面可操作      | p95 ≤ 1 秒                               |
| 实际 DOM Row | ≤ 100                                   |
| 筛选操作       | 不下载全部 100,000 条记录                       |
| 快速连续输入     | 防抖并取消过期查询                               |
| 排序         | 全量排序语义正确                                |
| 滚动性能       | 参考 60 Hz 设备上 p95 Frame Interval ≤ 33 ms |
| 批量选择       | 不需要加载全部记录 ID                            |
| 导出         | 由后端异步生成大型文件                             |
| 键盘操作       | 支持焦点导航与选择                               |
| 长时间滚动      | 不存在持续性内存增长                              |

测试应使用固定的参考设备，例如：

```plaintext
4 vCPU
8 GB RAM
1920 × 1080
指定 Chrome 版本
```

同时增加中端移动设备或受限 CPU 环境的测试。

否则，不同机器的性能测试结果无法直接比较。

## **7.8 负载测试与容量验收**

初始容量模型：

\\[ RPS= \frac{ConcurrentUsers\times RequestsPerAction} {SecondsPerAction} \\]

### **容量估算计算器**

同时在线用户

**20,000**

每次操作 API 请求数

**3**

平均操作间隔

**10 秒**

峰值安全系数

**2.0×**

估算平均吞吐量

# **6,000**

requests/sec

设计峰值吞吐量

# **12,000**

requests/sec

该模型未单独计算缓存命中、后台轮询、登录流量及不同 API 的成本差异。

建议测试阶段：

05,00010,00015,00020,0000102040508090100110120130

| 测试阶段        | 目标                   |
| ----------- | -------------------- |
| Ramp-up     | 逐步增加流量               |
| Normal Load | 验证 6,000 RPS         |
| Peak Load   | 验证 12,000 RPS 持续运行   |
| Stress Test | 探索 18,000 RPS 下的系统极限 |
| Recovery    | 验证流量下降后系统恢复          |
| Soak Test   | 验证长时间运行稳定性           |

在设计峰值 12,000 RPS 下：

- 常用查询 API p95 ≤ 500 ms。
- 核心有效请求成功率 ≥ 99.95%。
- 无跨租户数据泄露。
- 无持续性请求队列积压。
- 无无法恢复的资源耗尽。
- 流量下降后系统恢复正常状态。

需要注意，压力测试成功率只是负载场景的验收指标，不能单独证明系统满足月度可用性 SLO。

也不应该启动 20,000 个真实 Playwright 浏览器来模拟全部 API 负载。

更合理的是：

```plaintext
k6 / Gatling
    → 模拟大规模 API 流量

Playwright
    → 在负载期间验证真实浏览器用户体验
```

## **7.9 Core Web Vitals 验收**

**LCP**

Largest Contentful Paint

≤ 2.5 s

2.5–4 s

\> 4 s

**INP**

Interaction to Next Paint

≤ 200 ms

200–500 ms

\> 500 ms

**CLS**

Cumulative Layout Shift

≤ 0.1

0.1–0.25

\> 0.25

以 p75 为主要评价分位数。SPA 内部路由切换需要额外定义 Route Transition Performance 指标。

必须区分：

- Laboratory Data：受控测试环境。
- Field Data：真实用户使用环境。

Lighthouse 适合发现问题及 CI 回归检查。

RUM 适合验证真实用户体验。

两者不能互相完全替代。

## **7.10 Memory Leak 测试**

测试流程：

```plaintext
打开 Application
    ↓
记录初始 Heap Snapshot
    ↓
重复进入和退出业务页面 100 次
    ↓
重复打开和关闭 Modal 100 次
    ↓
重复切换 Tenant 50 次
    ↓
等待异步操作结束
    ↓
在受控测试环境触发 GC
    ↓
记录最终 Heap Snapshot
```

需要检查：

- Detached DOM Nodes。
- 未清理的 Event Listener。
- 未关闭的 WebSocket。
- 未取消的 Timer。
- 未释放的 Subscription。
- 持续增长的 Query Cache。
- 已卸载组件仍然持有的大型对象。

初始验收标准可以定义为：

- 完成预热后，重复操作 5 个周期。
- 每个周期完成后在受控环境采集 GC 后的 Heap。
- 不允许出现持续单调增长。
- 最终稳定 Heap 不应超过预热基线的 120%，除非能够解释为合理缓存。
- 不存在可复现的 Detached DOM 或 Subscription 泄漏。

内存增长本身并不必然意味着 Memory Leak。

需要区分正常缓存增长、垃圾回收时机和真正无法释放的对象引用。

## **7.11 Accessibility Test**

需要覆盖：

| 项目                  | 验收标准             |
| ------------------- | ---------------- |
| Keyboard Navigation | 核心业务不依赖鼠标        |
| Focus Management    | Modal 打开与关闭时焦点正确 |
| Form Labels         | 输入字段具有可访问名称      |
| Error Message       | 错误信息可被辅助技术感知     |
| Color Contrast      | 满足 WCAG AA 对应要求  |
| Screen Reader       | 核心表单和表格可以正确读取    |
| Zoom                | 页面在规定缩放条件下可使用    |
| Dynamic Content     | 重要状态变化可被感知       |

自动化工具可以使用 axe-core。

但是，自动化测试通过不代表完全符合 WCAG。

还需要人工执行键盘导航、屏幕阅读器及复杂业务流程测试。

## **7.12 故障注入测试**

| 注入故障                            | 预期结果                    |
| ------------------------------- | ----------------------- |
| Analytics API 返回 503            | 局部错误提示，其他模块正常           |
| Finance JavaScript Chunk 返回 404 | 模块错误处理，不导致全局白屏          |
| API 延迟增加至 10 秒                  | Loading、Timeout 和取消策略生效 |
| API 返回不兼容 JSON                  | 运行时验证失败，显示可控错误          |
| Session 过期                      | 安全恢复会话或重新登录             |
| 权限服务不可用                         | 不默认授予敏感操作权限             |
| CDN Origin 不可用                  | 按灾难恢复方案切换               |
| 草稿保存失败                          | 显示未保存状态                 |
| 新版本错误率急剧上升                      | 触发发布停止或回滚               |
| 旧租户请求延迟返回                       | 不污染新租户                  |

对于安全相关故障，应采用 Fail Closed。

例如，权限服务无法确定用户是否拥有审批权限时，不应该默认允许审批。

对于非安全相关功能，可以采用 Graceful Degradation。

例如，Analytics 服务不可用时，可以隐藏图表并允许其他业务继续运行。

## **7.13 发布与回滚验收**

模拟生产发布：

```plaintext
Stable Version: V1
Candidate Version: V2
```

人为在 V2 中引入严重运行时错误。

验收流程：

1. 将 V2 发布至 5% 的 Canary 用户。
2. 监控错误率和核心用户旅程。
3. 检测异常。
4. 停止扩大流量。
5. 恢复 V1 Release Pointer。
6. 验证新进入应用的用户使用 V1。
7. 验证旧版本静态资源仍可用。
8. 对已加载 V2 的用户执行安全刷新或版本恢复策略。

验收标准：

- 从触发回滚到恢复稳定版本交付不超过 5 分钟。
- 不丢失已成功提交的业务数据。
- 不造成重复业务操作。
- 旧版本与当前后端 API 兼容。
- 不能通过简单刷新导致未保存表单被静默丢弃。

## **7.14 最终架构验收清单**

## **Architecture Acceptance Checklist**

## **0/24**

功能需求

多租户切换正确

RBAC 与 ABAC 正确执行

动态表单及版本兼容

十万条记录查询与批量操作

国际化与租户主题

安全要求

跨租户 API 授权验证

旧租户请求及缓存隔离

XSS 与 CSRF 防护

会话及权限动态失效

敏感数据不进入共享缓存和日志

性能要求

LCP p75 ≤ 2.5 秒

INP p75 ≤ 200 ms

CLS p75 ≤ 0.1

12,000 RPS 峰值负载测试

长时间运行无持续性内存泄漏

工程质量

Monorepo 依赖边界自动检查

Unit、Integration、Contract、E2E 测试

Design System 与无障碍测试

Bundle Size Quality Gate

可靠性与交付

业务模块故障隔离

核心用户旅程可用性监控

5 分钟版本回滚

30 分钟前端灾难恢复

草稿恢复与并发修改保护

重置验收清单

# **8. 面试答辩与延伸问题（Interview Defense & Follow-up Questions）**

## **8.1 面试时如何组织答案**

假设面试官给你 45 分钟完成这道 System Design Interview。

建议按照以下时间分配：

### **45 分钟架构面试**

建议时间分配

5

5

10

12

8

5

需求澄清与约束分析

5 min

容量估算与非功能需求

5 min

High-Level Architecture

10 min

核心机制详细设计

12 min

安全、性能、可靠性与测试

8 min

Trade-offs 与延伸问题

5 min

面试时不要试图在 45 分钟内复述本文的所有内容。

应该先建立整体架构，再根据面试官的追问进入对应领域的详细设计。

## **8.2 英文面试参考答案**

以下是 High-Level Architecture 阶段可以使用的英文表达。

> Before selecting the technology stack, I would clarify the business scale, tenant isolation requirements, security constraints, performance targets, and team ownership boundaries.
>
> Given that this is primarily an authenticated enterprise application without significant SEO requirements, I would initially choose a client-side rendered React application using TypeScript and Vite.
>
> I would organize the application as a modular frontend monolith within a monorepo. Each business domain would have clearly defined ownership and dependency boundaries, while shared capabilities such as authentication, authorization, internationalization, and the design system would be provided by a common platform layer.
>
> For state management, I would distinguish server state from client state. TanStack Query would manage server-side data, while Zustand would be used only for shared client-side state where necessary.
>
> Multi-tenancy would be treated as a fundamental architectural concern. Tenant identity would be included in API requests, query keys, permission snapshots, and draft storage. Switching tenants would recreate the tenant-scoped application context and prevent stale asynchronous responses from affecting the new tenant.
>
> For authentication, I would use OpenID Connect with a Backend for Frontend architecture, keeping access and refresh tokens outside browser JavaScript.
>
> Authorization would always be enforced by the backend. Frontend permission checks would improve user experience but would never be considered the final security boundary.
>
> Finally, I would establish measurable performance budgets, automated architecture checks, comprehensive testing, frontend observability, and a deployment strategy that supports controlled rollout and rapid rollback.
>
> I would not introduce micro-frontends immediately unless independent deployment became a demonstrated organizational or technical requirement.

## **8.3 Follow-up Question 01：为什么不直接使用 Micro Frontend？**

**面试官：**

> You have six development teams. Why wouldn't you use micro-frontends from the beginning?

**参考答案：**

Micro Frontend 的主要价值不是代码目录拆分，而是独立部署、运行时集成和团队自治。

六个团队并不自动意味着必须采用 Micro Frontend。

本题各模块共享大量平台能力，而且属于统一产品，因此 Modular Monolith 可以先解决：

- 团队代码所有权。
- 模块边界。
- 并行开发。
- 增量构建。
- 独立模块测试。

Micro Frontend 会增加：

- Runtime Integration。
- Shared Dependency Management。
- Version Compatibility。
- Distributed Frontend Debugging。
- Independent Deployment Coordination。

当独立发布的收益超过这些成本时，再拆分合适的模块。

## **8.4 Follow-up Question 02：如果公司强制要求独立部署怎么办？**

此时需求已经改变。

可以采用：

```plaintext
Application Shell
    ├── Identity Remote
    ├── Procurement Remote
    ├── Finance Remote
    └── Analytics Remote
```

每个 Remote 拥有：

- 独立构建产物。
- 独立部署 Pipeline。
- 独立 Release Version。
- 独立回滚机制。
- 独立监控指标。

Application Shell 负责：

- Authentication。
- Tenant Context。
- Navigation。
- Remote Discovery。
- Runtime Compatibility。
- Error Isolation。

可以通过 Module Federation 等方案加载 Remote。

React、React DOM 以及关键 Context 相关依赖需要明确共享和版本兼容策略。

但是，Micro Frontend 通常仍运行在同一个 JavaScript 环境中，并不天然提供安全隔离。

对于不可信代码，需要额外的安全边界，例如经过严格设计的跨 Origin iframe。

## **8.5 Follow-up Question 03：为什么不把所有状态放进 Redux？**

因为不同状态具有不同的所有权和生命周期。

Server State 需要缓存、重新获取、失效、请求去重和错误处理。

Form State 需要字段级校验、Dirty State 和局部更新。

URL State 需要支持浏览器历史记录和链接分享。

Local State 只服务于特定组件。

将所有状态集中到 Redux 会增加全局耦合，并可能重复实现已有工具的能力。

但如果使用 Redux Toolkit + RTK Query，同样可以形成合理架构。

重点是状态分类，而不是某个状态管理库绝对优于另一个。

## **8.6 Follow-up Question 04：如何保证跨租户数据绝对不会泄露？**

不能仅依靠前端保证绝对安全。

需要多层防护：

```plaintext
Identity Verification
        ↓
Tenant Membership Validation
        ↓
Resource-level Authorization
        ↓
Backend Data Isolation
        ↓
Tenant-scoped API Requests
        ↓
Tenant-scoped Client Cache
        ↓
Tenant-scoped UI State
```

前端负责防止缓存串扰和界面状态污染。

后端负责验证用户是否有权访问指定租户及指定资源。

测试需要同时覆盖正常 UI 流程和直接 API 调用。

零容忍安全目标不等于可以证明未来不存在任何漏洞，因此仍然需要持续的安全测试和监控。

## **8.7 Follow-up Question 05：如果用户打开两个标签页，分别操作不同 Tenant 呢？**

不能将 Active Tenant 设计为整个用户 Session 共享的唯一可变属性。

每个标签页拥有独立的 Tenant Context。

每个 API 请求明确携带目标 Tenant。

后端针对每个请求独立验证 Tenant Membership 和 Resource Permission。

跨标签页只同步确实需要共享的会话事件，例如 Logout，而不是所有 UI State。

## **8.8 Follow-up Question 06：为什么使用 Virtualization 后页面仍然卡顿？**

Virtualization 只减少实际渲染的 DOM 数量。

其他可能的性能瓶颈包括：

- 下载了过多 JSON 数据。
- JSON Parsing 占用主线程。
- 客户端排序复杂度过高。
- Context 更新导致大量重新渲染。
- 每行组件内部存在昂贵计算。
- 动态行高导致频繁 Layout。
- 大量事件处理器。
- 内存压力和频繁 Garbage Collection。

应该通过 Chrome Performance Recording 和 React Profiler 确认真正的瓶颈。

如果问题来自数据处理，可以采用服务端计算或 Web Worker。

如果问题来自 React Rendering，则应该调整状态边界和组件更新策略。

## **8.9 Follow-up Question 07：如何处理后端 API 不兼容？**

假设旧 API 返回：

```json
{
  "amount": 5000
}
```

新 API 返回：

```json
{
  "amount": {
    "value": 5000,
    "currency": "EUR"
  }
}
```

如果直接发布后端新版本，旧前端可能崩溃。

解决方案包括：

- OpenAPI Contract。
- Consumer-driven Contract Test。
- 向后兼容的字段扩展。
- API Versioning。
- BFF Adapter。
- Expand-and-Contract Migration。
- 明确的旧版本淘汰周期。

前端与后端独立发布的前提，是接口契约能够支持版本共存。

## **8.10 Follow-up Question 08：如何保证动态表单不会成为新的技术债务？**

不能将所有业务逻辑都塞进 JSON Configuration。

应当建立明确的配置语言边界：

```plaintext
Supported Field Types
Supported Validation Rules
Supported Conditional Operators
Supported Components
Schema Versioning
Migration Rules
```

复杂业务逻辑仍由受控的代码组件或后端业务服务实现。

同时需要：

- Schema Validation。
- Configuration Preview。
- Configuration Testing。
- Version History。
- Configuration Rollback。
- 审核与发布权限。

动态配置本身也是一种需要治理的软件资产。

## **8.11 Follow-up Question 09：如果某个团队违反模块边界怎么办？**

不能仅依赖 Code Review 发现问题。

应该组合使用：

- Nx Module Boundary Rules。
- ESLint。
- Public Module API。
- CODEOWNERS。
- Dependency Graph。
- CI Quality Gate。

如果 Finance 模块直接依赖 Procurement 的内部实现，CI 应当失败。

如果确实需要跨模块依赖，则需要重新评估公开契约或业务边界，而不是简单关闭检查规则。

## **8.12 Follow-up Question 10：如果用户规模扩大十倍怎么办？**

新的业务规模：

| 指标               | 原始规模    | 扩展后       |
| ---------------- | ------- | --------- |
| Tenant           | 5,000   | 50,000    |
| Registered Users | 500,000 | 5,000,000 |
| Concurrent Users | 20,000  | 200,000   |
| 估算平均 API RPS     | 6,000   | 60,000    |
| 估算峰值 API RPS     | 12,000  | 120,000   |

不应该立即重写整个 React Application。

首先分析实际瓶颈：

- CDN Bandwidth。
- BFF Capacity。
- Identity Provider Capacity。
- API Throughput。
- Database Throughput。
- Cache Hit Rate。
- Regional Latency。
- Tenant Traffic Distribution。

前端可以进一步优化：

- API Aggregation。
- Request Deduplication。
- Prefetch 策略。
- Cache Policy。
- Polling Frequency。
- Route Bundle Size。
- Regional Static Delivery。

由于 React 主要在用户设备上执行，用户数量扩大十倍不代表单个浏览器的渲染成本也扩大十倍。

这正是客户端渲染与服务端容量之间需要理解的区别。

## **8.13 Follow-up Question 11：如果一个租户占据了 50% 的流量怎么办？**

这属于 Noisy Neighbor 问题。

前端可以减少不必要的请求，但不能独立解决整个系统的资源竞争。

需要后端及基础设施支持：

- Per-tenant Rate Limiting。
- Tenant Quota。
- Resource Isolation。
- Fair Scheduling。
- Tenant-level Observability。
- 对大型租户进行独立容量规划。

前端需要正确处理 429、Retry-After 和服务降级，避免自动重试进一步放大负载。

## **8.14 Follow-up Question 12：如何证明这个架构是成功的？**

不能以使用了多少先进技术来评价架构成功。

应该从以下维度进行评估：

| 维度                   | 成功证据            |
| -------------------- | --------------- |
| Business             | 用户可以正确完成核心业务    |
| Security             | 租户隔离与授权测试通过     |
| Performance          | 真实用户性能满足 KPI    |
| Reliability          | 故障隔离和恢复目标达标     |
| Maintainability      | 模块边界明确，修改影响范围可控 |
| Scalability          | 峰值负载测试通过        |
| Developer Experience | 团队能够高效开发、测试和交付  |
| Evolvability         | 可以渐进引入新模块和架构能力  |
| Cost                 | 技术复杂度与实际业务收益匹配  |

一个采用 Modular Monolith 的系统，如果能够满足全部业务需求，可能比采用 Micro Frontend 但频繁发生版本冲突的系统更成功。

## **8.15 独立面试练习**

完成本文学习后，关闭参考答案，尝试独立完成以下任务。

**任务 A：High-Level Design**

在 10 分钟内画出完整架构图，包含 Application Shell、Business Modules、Shared Platform、State Management、BFF 和 Identity Provider。

**任务 B：Detailed Design**

在 15 分钟内详细设计 Tenant Switching，解释 Query Cache、Pending Request、Permission Snapshot、Form Draft 和多标签页隔离。

**任务 C：Architecture Decision**

在 5 分钟内解释为什么初期采用 Modular Monolith，而不是 Micro Frontend，并说明改变决定的触发条件。

**任务 D：Testing Strategy**

在 10 分钟内制定租户隔离、权限、性能、故障恢复和发布回滚的验收方案。

**任务 E：Requirement Change**

假设面试官新增以下要求：

```plaintext
1. 每个业务团队必须独立部署。
2. 用户规模扩大十倍。
3. 部分租户需要离线填写采购表单。
4. 不同租户具有不同的数据驻留要求。
5. 部分业务模块由第三方供应商开发。
```

说明原有架构的哪些部分仍然适用，哪些部分需要重新设计，以及为什么。

## **8.16 面试自我评分标准**

0 = 不会回答；1 = 了解概念；2 = 需要提示；3 = 独立解释；4 = 能够实现；5 = 能够设计、实现并应对追问。

综合自评

## **0 / 100**

练习完成度

**尚需学习**

需求澄清与容量估算

0 / 10

整体架构与模块边界

0 / 15

状态管理与数据访问

0 / 15

多租户隔离与安全

0 / 20

核心技术实现能力

0 / 15

性能与可靠性

0 / 10

测试与量化验收

0 / 10

Trade-offs 与答辩

0 / 5

重新评分这是本题的学习自评工具，不是经过验证的招聘评分模型。多租户安全等关键能力不能仅通过其他项目的高分弥补。

# **本题总结**

本题真正需要掌握的不是 React、Zustand、TanStack Query、Nx 或 Micro Frontend 的简单组合，而是如何根据业务需求建立一套完整、可实现、可验证、可持续演进的前端架构。

最终参考方案为：

```plaintext
Enterprise Multi-tenant SaaS Platform
│
├── React + TypeScript + Vite
├── Modular Frontend Monolith
├── Nx Monorepo
├── Feature-based Architecture
│
├── State Management
│   ├── TanStack Query
│   ├── Zustand
│   ├── URL State
│   └── React Hook Form
│
├── Multi-tenancy
│   ├── Tenant-scoped Context
│   ├── Tenant-scoped Query Cache
│   ├── Explicit Tenant API
│   └── Request Lifecycle Isolation
│
├── Security
│   ├── OIDC + PKCE
│   ├── BFF Session
│   ├── RBAC + ABAC
│   ├── Backend Authorization
│   └── XSS / CSRF / CSP
│
├── Business Capabilities
│   ├── Schema-driven Forms
│   ├── Large Data Tables
│   ├── Design System
│   └── Internationalization
│
├── Performance
│   ├── Code Splitting
│   ├── Virtualization
│   ├── Request Deduplication
│   └── Performance Budget
│
├── Engineering Quality
│   ├── Architecture Boundary Checks
│   ├── Automated Testing
│   ├── API Contract Testing
│   └── Accessibility
│
└── Reliability
    ├── Error Boundary
    ├── Graceful Degradation
    ├── Frontend Observability
    ├── Canary Release
    ├── Rapid Rollback
    └── Disaster Recovery
```

达到 Solution Architect 水平的标志，是你能够独立完成以下完整链路：

\\[ Requirement \rightarrow Design \rightarrow Implementation \rightarrow Verification \rightarrow Evolution \\]

既能够解释为什么这样设计，也能够写出关键实现、制定量化测试标准，并在业务约束发生变化时调整架构。

**本题方案说明：** 本文自行设定了业务规模、KPI 和技术选型，选择 Modular Monolith 而不是直接采用 Micro Frontend。代码属于教学级核心实现，未作为完整工程进行编译、部署或实际压力测试，因此文中的 KPI 是验收目标，而不是已经取得的测试结果。未修改 GitHub 仓库或 Cron Job。