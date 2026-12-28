# **03-设计遗留React系统现代化迁移与质量治理方案**

本题属于 **Architecture Modernization（架构现代化）与 Evolutionary Architecture（演进式架构）** 类型的 Solution Architect 综合设计题。

与从零设计一个 React 系统不同，本题最重要的约束是：**在现有生产系统持续提供业务服务的情况下，完成技术架构升级、历史技术债治理和工程质量体系建设。**

按照之前确定的八阶段架构训练框架展开。所有架构图均使用纯文本，不使用图片、交互式组件或需要额外渲染的脚本。案例中的公司、业务规模和 KPI 均为教学设定。

# **第一阶段：业务背景、业务需求与成功标准**

## **1.1 公司背景**

你正在面试一家欧洲大型零售企业的 Solution Architect 职位。

该企业拥有一个已经运行八年的电商管理平台，主要供内部运营人员、仓库管理人员、客服人员及第三方供应商使用。

系统包含以下业务模块：

| 业务模块                 | 主要功能        |
| -------------------- | ----------- |
| Product Management   | 商品管理、分类、上下架 |
| Order Management     | 订单查询、修改、取消  |
| Inventory Management | 库存管理、库存调整   |
| Customer Management  | 客户资料及历史记录   |
| Promotion Management | 优惠券、促销活动    |
| Supplier Management  | 供应商及采购管理    |
| Reporting            | 业务报表、数据可视化  |
| Administration       | 用户、角色、权限管理  |

这个平台不是一个可以随时停止服务的普通内部应用，而是企业日常运营的重要组成部分。

一旦订单管理、库存管理等模块不可用，将直接影响企业的业务运营。

## **1.2 现有技术架构**

公司提供了以下技术调查结果。

| 技术领域              | 当前实现                  |
| ----------------- | --------------------- |
| React             | React 16.8            |
| JavaScript        | ES6，部分历史 ES5          |
| TypeScript        | 尚未引入                  |
| Component         | 大量 Class Component    |
| State Management  | Redux 4、Redux Thunk   |
| Routing           | React Router 5        |
| Build Tool        | Webpack 4、Babel       |
| UI Framework      | Material-UI v4        |
| HTTP Client       | Axios                 |
| Styling           | CSS、SCSS、CSS-in-JS 混用 |
| Unit Testing      | Jest                  |
| Component Testing | Enzyme                |
| E2E Testing       | 少量 Selenium           |
| Deployment        | Jenkins、Nginx         |
| Monitoring        | 基础服务器日志               |
| Architecture      | Frontend Monolith     |

现有架构：

```plaintext
                    Browser
                       |
                       v
                  Nginx Server
                       |
                       v
              React 16 Application
                       |
       +---------------+---------------+
       |               |               |
   Components       Redux Store     Router
       |               |               |
       +---------------+---------------+
                       |
                  Axios Client
                       |
                       v
                   API Gateway
                       |
       +---------------+---------------+
       |               |               |
   Order API       Product API     Inventory API
```

这里的 Frontend Monolith 并不意味着后端也是 Monolith。

实际上，后端已经完成了部分 Microservices 改造，但前端仍然维持一个高度耦合的单体应用。

## **1.3 当前系统规模**

| 指标               | 当前规模                |
| ---------------- | ------------------- |
| 注册用户             | 50,000              |
| 日活跃用户            | 12,000              |
| 峰值同时在线用户         | 3,000               |
| 前端页面             | 180                 |
| React Components | 约 1,200             |
| JavaScript 代码    | 约 250,000 行         |
| Redux Reducers   | 85                  |
| Redux Actions    | 600+                |
| 第三方依赖            | 180+                |
| 前端开发团队           | 24 人                |
| 业务开发小组           | 4 个                 |
| 支持浏览器            | Chrome、Edge、Firefox |

系统仍然每周收到新的业务需求。

公司不能停止功能开发一年，然后等待架构团队完成重写。

这构成了本题最重要的现实约束。

## **1.4 当前系统存在的问题**

### **问题一：组件高度耦合**

许多组件同时承担：

- UI Rendering
- Business Logic
- API Communication
- State Management
- Data Transformation
- Permission Checking

例如，一个 OrderDetail Component 可能拥有超过 1,500 行代码，并且直接依赖多个 Redux Reducer。

修改订单状态的展示逻辑，有可能意外影响订单取消、客户信息或库存展示。

这不仅是代码可读性问题，更是 **Change Risk（变更风险）** 问题。

### **问题二：Redux Store 被过度使用**

几乎所有状态都被放入 Redux：

- 用户信息
- API Response
- Modal 开关状态
- Form Input
- Loading State
- Validation Error
- Dropdown Options
- Pagination
- Selected Row

系统无法清晰区分：

- Local UI State
- Global Client State
- Server State
- URL State
- Form State

结果是 Redux Store 成为整个应用的共享依赖，业务模块之间通过 Store 产生隐式耦合。

### **问题三：前端性能下降**

现有生产环境测量结果如下：

| 性能指标                             | 当前 P75  |
| -------------------------------- | ------- |
| LCP                              | 5.2 秒   |
| INP                              | 420ms   |
| CLS                              | 0.18    |
| Initial JavaScript Transfer Size | 2.8 MiB |
| 首次加载关键业务页面                       | 6.5 秒   |

Initial JavaScript Transfer Size 指首次加载所需 JavaScript 的压缩后网络传输大小，不是源代码文件大小。

即使用户只需要访问订单管理模块，浏览器也会下载大量其他业务模块的代码。

### **问题四：测试体系无法支撑重构**

| 测试指标               | 当前状态       |
| ------------------ | ---------- |
| Statement Coverage | 28%        |
| Branch Coverage    | 19%        |
| Component Tests    | 大量依赖组件内部实现 |
| Integration Tests  | 极少         |
| E2E Tests          | 12 个       |
| E2E Flaky Rate     | 15%        |
| Regression Testing | 主要依赖人工测试   |

开发人员不敢重构代码，因为无法判断重构是否破坏现有行为。

这里存在一个典型的恶性循环：

```plaintext
技术债增加
    |
    v
代码越来越难以理解
    |
    v
修改风险增加
    |
    v
开发人员避免重构
    |
    v
采用临时解决方案
    |
    v
技术债进一步增加
```

### **问题五：交付效率下降**

| 指标                                       | 当前状态      |
| ---------------------------------------- | --------- |
| CI Pipeline Duration                     | P95 35 分钟 |
| Deployment Frequency                     | 每周约 1 次   |
| Change Failure Rate                      | 22%       |
| Failed Deployment Recovery Time          | 中位数 90 分钟 |
| Production JavaScript Error Session Rate | 2.5%      |

四个业务开发小组虽然负责不同业务模块，但仍然需要频繁协调同一个前端代码库中的修改。

### **问题六：依赖和安全风险**

系统存在：

- 已停止维护的第三方依赖。
- 与新版 React 不兼容的组件库。
- 缺乏统一的依赖升级策略。
- 缺乏自动化漏洞扫描。
- 部分历史代码直接渲染未经充分处理的 HTML。
- 缺乏统一的权限检查机制。
- 缺乏完善的前端错误监控。

公司担心继续维持现有架构，会使未来的升级成本越来越高。

## **1.5 公司提出的业务需求**

CTO 要求你在九个月内制定并实施一套现代化迁移方案。

但他明确提出：

1. 不允许进行一次性全量重写。
2. 不允许长时间冻结业务功能开发。
3. 迁移期间必须维持生产系统可用性。
4. 新旧代码必须能够在一定时期内共存。
5. 每个迁移阶段必须能够独立部署和回滚。
6. 必须建立可持续的工程质量治理体系。
7. 必须降低未来技术升级的成本。
8. 不允许为了架构现代化而引入不必要的复杂度。

## **1.6 最终验收标准**

| 编号     | 验收指标                                | 当前值     | 目标值       |
| ------ | ----------------------------------- | ------- | --------- |
| KPI-01 | LCP P75                             | 5.2s    | ≤ 2.5s    |
| KPI-02 | INP P75                             | 420ms   | ≤ 200ms   |
| KPI-03 | CLS P75                             | 0.18    | ≤ 0.1     |
| KPI-04 | Initial JS Transfer Size            | 2.8 MiB | ≤ 700 KiB |
| KPI-05 | 关键业务页面首次加载 P75                      | 6.5s    | ≤ 3s      |
| KPI-06 | TypeScript 业务源码覆盖率                  | 0%      | ≥ 90%     |
| KPI-07 | 关键业务逻辑 Branch Coverage              | 19%\*   | ≥ 85%     |
| KPI-08 | CI Pipeline P95                     | 35min   | ≤ 12min   |
| KPI-09 | Deployment Frequency                | 1 次/周   | ≥ 5 次/周   |
| KPI-10 | Change Failure Rate                 | 22%     | ≤ 10%     |
| KPI-11 | Failed Deployment Recovery Time 中位数 | 90min   | ≤ 15min   |
| KPI-12 | Production JS Error Session Rate    | 2.5%    | ≤ 0.5%    |
| KPI-13 | 未处置的可利用 Critical 漏洞                 | 待审计     | 0         |
| KPI-14 | E2E Flaky Rate                      | 15%     | ≤ 1%      |
| KPI-15 | 核心业务流程迁移验收率                         | 0%      | 100%      |

\*19% 是当前全局 Branch Coverage。关键业务逻辑的实际基线需要重新测量，不能直接认为两者相等。

### **现代化迁移核心性能目标**

目标值相对于当前基线的比例

**LCP**

5.2s → 2.5s

**INP**

420ms → 200ms

**Initial JavaScript**

2.8 MiB → 700 KiB

**CI Pipeline**

35min → 12min

**Deployment Recovery**

90min → 15min

**JavaScript Error Rate**

2.5% → 0.5%

灰色完整长度代表当前值，绿色代表目标值。目标尚未经过实际系统验证。

这些指标不是简单的技术愿望，而是后续架构设计、实施和验收的依据。

# **第二阶段：需求澄清与约束分析**

## **2.1 面试官希望你首先思考的问题**

在阅读参考方案之前，你应该尝试独立回答：

- 为什么公司需要现代化迁移？真正需要解决的是版本老旧，还是业务交付能力下降？
- 是否必须将所有 Class Components 转换成 Function Components？
- 是否必须彻底删除 Redux？
- 是否必须引入 Micro Frontends？
- 是否必须使用 Next.js？
- 是否必须将所有代码转换成 TypeScript？
- 如何保证迁移前后的业务行为一致？
- 如果新旧模块需要共享用户身份和业务状态，如何处理？
- 如何证明性能改善来自架构调整，而不是测试环境变化？
- 如果迁移完成后开发效率反而下降，应该如何判断？

一个合格的 Solution Architect 不应该立即开始选择技术栈。

首先需要确定问题的性质和边界。

## **2.2 明确现代化迁移的真正目标**

React 版本升级不是业务目标。

TypeScript 覆盖率也不是最终业务价值。

这些都是实现业务目标的手段或者中间质量指标。

真正的目标是：

```plaintext
Business Objective
        |
        v
降低业务变更成本和生产风险
        |
        v
Architecture Quality Attributes
        |
        +-- Maintainability
        +-- Modifiability
        +-- Testability
        +-- Performance
        +-- Reliability
        +-- Security
        +-- Deployability
        |
        v
Technical Solutions
        |
        +-- React Upgrade
        +-- TypeScript
        +-- Modular Architecture
        +-- Automated Testing
        +-- CI/CD Governance
        +-- Observability
```

如果升级 React 后，系统仍然高度耦合、难以测试、无法安全发布，那么现代化迁移仍然失败。

## **2.3 需求澄清清单**

| 澄清问题                    | 为什么重要                 | 本题参考假设         |
| ----------------------- | --------------------- | -------------- |
| 是否需要 SEO？               | 决定是否考虑 SSR            | 不需要            |
| 是否存在公开访问页面？             | 影响渲染和安全架构             | 主要为登录后的内部应用    |
| 是否支持 IE？                | 影响构建目标和依赖升级           | 不支持            |
| 后端 API 是否允许修改？          | 影响 Contract Migration | 允许协调，但不能要求全部重写 |
| 是否必须独立部署每个业务模块？         | 影响 Micro Frontends 决策 | 当前不强制          |
| 是否允许短期增加基础设施成本？         | 影响并行运行方案              | 允许有限增加         |
| 是否存在长期未提交表单？            | 影响版本切换和回滚             | 存在             |
| 是否存在跨模块事务？              | 影响状态和模块边界             | 存在跨模块业务流程      |
| 是否允许改变用户操作流程？           | 影响行为兼容测试              | 未经批准不得改变       |
| 是否需要满足 GDPR？            | 影响日志和遥测               | 需要             |
| 迁移期间是否继续开发新功能？          | 决定迁移策略                | 必须继续           |
| 是否允许替换所有 UI Components？ | 影响视觉兼容性               | 允许渐进替换         |

这些假设需要在真实项目中由业务方和相关技术负责人确认。

## **2.4 定义业务不变量 Business Invariants**

现代化迁移期间，以下业务规则不得被破坏。

| 业务不变量  | 示例                     |
| ------ | ---------------------- |
| 权限不变量  | 无订单取消权限的用户不得取消订单       |
| 数据不变量  | 迁移前后同一订单的金额、状态必须一致     |
| 操作不变量  | 同一业务操作不得因新旧页面切换而重复执行   |
| 路由不变量  | 已保存的有效业务 URL 必须继续可访问   |
| 审计不变量  | 关键操作必须继续产生后端审计记录       |
| 会话不变量  | 用户身份不得因模块切换而错误改变       |
| 表单不变量  | 未保存的数据不得被版本切换静默丢弃      |
| 可用性不变量 | 单个迁移模块故障不应无条件导致整个系统不可用 |

尤其要注意：

前端不是订单、库存、权限等业务规则的最终权威。

真正的业务不变量必须由后端服务进行强制验证。前端迁移需要确保不会绕过、误用或者破坏这些约束。

## **2.5 明确迁移边界**

本次项目包含：

- React Runtime 升级。
- 构建工具现代化。
- JavaScript 向 TypeScript 渐进迁移。
- Component Architecture 重构。
- State Management 治理。
- Routing 治理。
- UI Design System 治理。
- 测试体系重建。
- 性能优化。
- 安全治理。
- CI/CD 改造。
- Observability。
- 技术债管理。

本次项目不默认包含：

- 全量后端 Microservices 重构。
- 数据库迁移。
- 全新业务流程设计。
- 全量 UI/UX 重新设计。
- 强制引入 Micro Frontends。
- 强制迁移至 Server-Side Rendering。

架构师必须控制 Scope。

否则，一个原本九个月的前端现代化项目，很容易演变成一个持续数年的企业系统重写项目。

# **第三阶段：知识点与能力达标标准**

这一阶段不是要求你记住技术名词，而是要求你真正理解后续架构决策所依赖的机制。

## **3.1 React Runtime 与 Rendering Model**

必须掌握：

- Render Phase
- Commit Phase
- Reconciliation
- Component Identity
- State Preservation
- React Hooks
- Effect Lifecycle
- Automatic Batching
- Concurrent Rendering
- Strict Mode
- Error Boundary

### **为什么必须掌握**

React 版本升级并不只是修改 package.json。

例如，React 18 引入更广泛的 Automatic Batching，并通过新的 Root API 启用相应的现代渲染能力。

历史代码可能隐式依赖：

- 某次 setState 之后立即读取 DOM。
- 多次状态更新分别触发渲染。
- Effect 只执行一次。
- Render Phase 中执行副作用。
- Class Component 的特定生命周期行为。

这些假设可能在现代 React 中暴露问题。

### **达标标准**

你必须能够解释：

- 为什么 Render Phase 必须保持纯净？
- 为什么一次 Render 不一定对应一次 Commit？
- 为什么 Strict Mode 在开发环境中可能额外执行 Effect 的 setup 和 cleanup？
- 为什么不能依赖 Effect 只执行一次？
- 为什么 Component 的 key 改变可能导致 State 被重置？
- 为什么 Function Component 并不天然比 Class Component 性能更好？

## **3.2 Incremental Migration 与 Strangler Fig Pattern**

必须掌握：

- Big Bang Migration
- Incremental Migration
- Strangler Fig Pattern
- Branch by Abstraction
- Compatibility Layer
- Anti-Corruption Layer
- Feature Flag
- Canary Release
- Rollback

### **核心机制**

Strangler Fig Pattern 的核心思想不是简单地建立一个新系统。

而是逐步将旧系统承担的职责转移到新实现，直到旧实现不再需要存在。

```plaintext
阶段一：

Users --> Legacy Application


阶段二：

Users --> Routing Layer
              |
              +--> Legacy Module A
              +--> Modern Module B


阶段三：

Users --> Routing Layer
              |
              +--> Modern Module A
              +--> Modern Module B


阶段四：

Users --> Modern Application
```

### **达标标准**

你必须能够解释：

- 为什么渐进式迁移通常比一次性重写风险更低？
- 为什么渐进式迁移也可能增加短期复杂度？
- 如何定义新旧系统之间的边界？
- 如何防止 Compatibility Layer 永久存在？
- 哪些情况下回滚旧实现仍然安全？
- 哪些情况下业务数据变化会使回滚失效？

## **3.3 Frontend Modular Architecture**

必须掌握：

- High Cohesion
- Low Coupling
- Separation of Concerns
- Feature-Based Architecture
- Dependency Inversion
- Public Module API
- Circular Dependency
- Domain Boundary
- Modular Monolith
- Micro Frontends

### **达标标准**

不能只会创建如下目录：

```plaintext
components/
hooks/
services/
utils/
```

你必须能够解释为什么这种按技术类型组织的目录结构，在大型业务系统中可能造成业务代码分散和跨模块耦合。

还必须能够定义：

- 一个业务模块拥有哪些职责。
- 哪些代码可以对其他模块公开。
- 哪些依赖方向是允许的。
- 如何通过自动化工具强制执行模块边界。

## **3.4 State Management**

必须掌握五种不同的状态类型。

| 状态类型                | 示例                | 推荐管理位置                     |
| ------------------- | ----------------- | -------------------------- |
| Local UI State      | Modal 是否打开        | useState                   |
| Global Client State | 跨模块 UI Preference | Redux Toolkit 或 Context    |
| Server State        | 订单列表、库存信息         | TanStack Query 或 RTK Query |
| URL State           | 搜索条件、分页           | Router / URLSearchParams   |
| Form State          | 输入值、校验错误          | React Hook Form 或局部状态      |

### **达标标准**

你必须能够解释：

- Server State 为什么不是普通的 Global State？
- Query Cache 与 Redux Store 有什么区别？
- staleTime 与 Cache Retention 有什么区别？
- 如何处理 Mutation 后的缓存失效？
- 如何避免新旧状态系统出现两个 Source of Truth？
- 为什么不应该把所有状态都放入 Context？
- 为什么 TanStack Query 不能替代所有 Redux 使用场景？

## **3.5 TypeScript Migration**

必须掌握：

- Structural Typing
- Type Inference
- Union Types
- Discriminated Unions
- Generics
- unknown 与 any
- Type Narrowing
- Strict Mode
- Runtime Validation
- API Contract Typing

### **达标标准**

你必须能够解释：

- 为什么 TypeScript 无法保证后端返回的数据一定正确？
- 为什么将所有 JavaScript 文件改成 .tsx 并使用 any，不代表完成了类型安全迁移？
- 如何允许 JavaScript 与 TypeScript 共存？
- 如何逐步提高类型检查严格程度？
- 如何在 API 边界验证不可信的数据？

## **3.6 Frontend Performance Engineering**

必须掌握：

- Critical Rendering Path
- JavaScript Parsing
- Main Thread
- Long Task
- Code Splitting
- Tree Shaking
- Lazy Loading
- Bundle Analysis
- Memoization
- Virtualization
- Browser Cache
- Core Web Vitals
- Real User Monitoring

### **达标标准**

你必须能够从以下现象推导出合理的调查方向：

| 现象        | 应优先调查                                 |
| --------- | ------------------------------------- |
| LCP 很高    | 网络、关键资源、渲染阻塞、API 延迟                   |
| INP 很高    | Main Thread、事件处理、Long Tasks           |
| CLS 很高    | 布局尺寸、动态内容、字体加载                        |
| Bundle 很大 | 依赖、静态导入、重复代码                          |
| 页面频繁渲染    | State Subscription、Component Identity |
| 大列表滚动卡顿   | DOM 数量、布局、绘制、Virtualization           |

不能看到性能问题就立即使用 useMemo 和 useCallback。

## **3.7 Testing Architecture**

必须掌握：

- Unit Testing
- Component Testing
- Integration Testing
- Contract Testing
- End-to-End Testing
- Characterization Testing
- Regression Testing
- Visual Regression Testing
- Mutation Testing
- Accessibility Testing

其中，本题最重要的是 **Characterization Testing（特征测试）**。

它用于记录遗留系统当前可观察的行为，从而在重构过程中判断行为是否发生变化。

### **达标标准**

你必须能够解释：

- 为什么迁移前需要先建立 Characterization Tests？
- 为什么测试组件内部 State 可能使重构更加困难？
- 为什么高 Coverage 不代表测试质量高？
- 为什么 E2E Tests 不应该承担全部业务逻辑测试？
- 如何区分已知历史 Bug 与需要保留的业务行为？

## **3.8 Frontend Security**

必须掌握：

- XSS
- CSRF
- Content Security Policy
- Authentication
- Authorization
- OAuth 2.0 / OIDC
- Dependency Vulnerability
- Supply Chain Security
- Secret Management
- Sensitive Data Redaction

### **达标标准**

必须能够解释：

- 为什么 React 默认转义文本不代表应用不存在 XSS？
- 为什么前端隐藏按钮不等于实现 Authorization？
- 为什么 TypeScript 不能提供运行时安全保证？
- 为什么 Feature Flag 不能作为权限控制？
- 为什么浏览器 Bundle 中不能保存真正的 Secret？

## **3.9 Engineering Quality Governance**

必须掌握：

- Quality Gate
- Technical Debt Register
- Architecture Decision Record
- Dependency Governance
- Definition of Done
- Code Ownership
- Static Analysis
- Fitness Function
- DORA Metrics
- SLO
- Error Budget

### **达标标准**

你必须能够设计一套机制，使系统在迁移项目结束后仍然保持可维护性。

而不是九个月后重新开始积累同样的技术债。

# **第四阶段：架构设计与技术选型**

## **4.1 总体架构决策**

本题参考方案采用：

**Modular Frontend Monolith + Incremental Migration + Route-Level Strangler Fig + Automated Quality Governance。**

暂时不引入 Micro Frontends。

原因不是 Micro Frontends 不好，而是目前业务需求没有证明必须承担其额外的分布式前端复杂度。

## **4.2 目标技术栈**

| 技术领域                     | 当前技术           | 目标技术                            |
| ------------------------ | -------------- | ------------------------------- |
| React                    | React 16.8     | React 19.x 兼容稳定版本               |
| Language                 | JavaScript     | TypeScript                      |
| Component Model          | Class 为主       | Function Components 为主          |
| Build Tool               | Webpack 4      | Vite                            |
| State Management         | Redux + Thunk  | Redux Toolkit                   |
| Server State             | Redux          | TanStack Query                  |
| Routing                  | React Router 5 | React Router 7                  |
| Form Management          | 手工管理           | React Hook Form                 |
| Runtime Validation       | 分散实现           | Zod                             |
| UI Framework             | Material-UI v4 | 受支持的 MUI 版本                     |
| Unit Testing             | Jest           | Vitest                          |
| Component Testing        | Enzyme         | React Testing Library           |
| API Mocking              | 手工 Mock        | MSW                             |
| E2E Testing              | Selenium       | Playwright                      |
| Static Analysis          | 基础 ESLint      | ESLint + TypeScript             |
| Architecture Enforcement | 无              | Dependency Rules                |
| CI/CD                    | Jenkins        | 保留并优化 Jenkins                   |
| Observability            | Server Logs    | RUM + Error Tracking            |
| Deployment               | Nginx          | Nginx + Versioned Static Assets |

这里列出的是目标技术方向，而不是要求第一阶段同时升级全部依赖。

具体版本必须根据实际依赖兼容矩阵、安全维护状态和试点结果确定。

## **4.3 目标逻辑架构**

```plaintext
                         Browser
                            |
                            v
                    Application Shell
                            |
       +--------------------+--------------------+
       |                    |                    |
 Authentication         Routing          Global Providers
       |                    |                    |
       +--------------------+--------------------+
                            |
          +-----------------+-----------------+
          |                 |                 |
       Orders            Products          Inventory
       Feature           Feature            Feature
          |                 |                 |
          +-----------------+-----------------+
                            |
                  Shared Infrastructure
                            |
          +-----------------+-----------------+
          |                 |                 |
      API Client       Design System     Observability
          |                                   |
          v                                   v
      API Gateway                       Monitoring System
```

## **4.4 Application Shell**

Application Shell 负责整个应用的公共基础设施：

- Authentication Bootstrap
- Application Routing
- Navigation
- Global Layout
- Theme
- Internationalization
- Error Boundaries
- Feature Flags
- Global Providers
- Observability Initialization

它不应该承担：

- Order Business Logic
- Product Business Logic
- Inventory Business Logic
- 具体业务页面的数据转换

Application Shell 的职责是提供运行环境，而不是成为另一个巨大业务组件。

## **4.5 Feature-Based Architecture**

推荐目录结构：

```plaintext
src/
├── app/
│   ├── providers/
│   ├── router/
│   ├── layout/
│   └── bootstrap/
│
├── features/
│   ├── orders/
│   │   ├── api/
│   │   ├── model/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── tests/
│   │   └── index.ts
│   │
│   ├── products/
│   ├── inventory/
│   └── customers/
│
├── shared/
│   ├── api/
│   ├── ui/
│   ├── auth/
│   ├── config/
│   ├── observability/
│   └── utils/
│
└── legacy/
    ├── orders/
    ├── products/
    └── inventory/
```

### **为什么按 Feature 划分**

传统结构：

```plaintext
components/OrderTable
hooks/useOrders
services/orderService
reducers/orderReducer
pages/OrderPage
```

一个订单功能的实现分散在整个项目中。

当系统拥有几十个业务模块时，开发人员很难判断：

- 修改范围。
- 业务归属。
- 依赖关系。
- 模块的公共接口。
- 删除功能时需要删除哪些代码。

Feature-Based Architecture 将相关职责组织在同一个业务边界内。

但这并不意味着 Feature 内部不能进一步分层。

## **4.6 模块依赖规则**

允许的依赖方向：

```plaintext
app
 |
 v
features
 |
 v
shared
```

禁止的依赖方向：

```plaintext
shared --> features
shared --> app
features --> app
```

业务模块之间原则上不能直接访问对方的内部实现。

例如：

```plaintext
orders --> inventory/internal/InventoryReducer
```

这种依赖必须禁止。

如果订单模块确实需要库存能力，应通过明确的公共接口、后端 API 或上层业务流程进行协调。

### **Public Module API**

每个 Feature 可以通过自己的 index.ts 暴露有限的公共接口。

```plaintext
features/orders/index.ts
```

例如：

- OrderSummary Component
- OrderIdentifier Type
- Orders Route Definition

而不是暴露整个 Feature 的所有 Reducers、Hooks 和内部工具。

### **Architecture Fitness Function**

Architecture Fitness Function 是用于自动检查架构特征是否仍然成立的机制。

例如：

- 禁止 shared 依赖 features。
- 禁止跨 Feature 深层导入。
- 禁止循环依赖。
- 禁止现代模块直接依赖 Legacy 内部实现。
- 禁止新增未经批准的全局状态。

这些规则可以通过 ESLint Import Restrictions、Dependency Cruiser 等工具进入 CI。

如果模块边界只存在于 Confluence 文档中，却没有自动化检查，那么它很容易随着业务开发逐渐失效。

## **4.7 State Management 目标架构**

```plaintext
                  React Application
                         |
       +-----------------+-----------------+
       |                 |                 |
  Local State       Client State      Server State
    useState       Redux Toolkit     TanStack Query
       |
       +---------- Form State
       |           React Hook Form
       |
       +---------- URL State
                   React Router
```

### **Server State 与 Client State 的根本区别**

假设用户打开订单列表。

订单数据的真正所有者是后端 Order Service，而不是 Redux Store，也不是 TanStack Query。

前端只是维护后端数据的一个临时副本。

Server State 具有以下特征：

- 数据可能被其他用户修改。
- 本地副本可能过期。
- 网络请求可能失败。
- 数据需要重新获取。
- 多个组件可能同时请求相同资源。
- Mutation 之后可能需要刷新缓存。

因此 Server State Management 实际上需要处理的是：

```plaintext
Remote Data
    |
    v
Fetching
    |
    v
Caching
    |
    v
Freshness
    |
    v
Invalidation
    |
    v
Synchronization
```

这些职责如果全部通过 Redux Thunk 手工实现，将产生大量重复代码。

TanStack Query 提供这些机制，但它并不保证数据永远最新，也不能替代后端的一致性控制。

## **4.8 新旧状态共存策略**

迁移期间最危险的设计之一是：

```plaintext
Legacy Redux Store
        |
        v
   Order Data

Modern Query Cache
        |
        v
   Order Data
```

两个系统都认为自己拥有订单数据。

可能发生：

```plaintext
1. Legacy Page 获取订单状态 PENDING。
2. Modern Page 获取同一个订单状态 PENDING。
3. Modern Page 将订单取消。
4. Modern Query Cache 刷新为 CANCELLED。
5. Legacy Redux Store 仍然保存 PENDING。
6. 用户返回 Legacy Page。
7. 页面展示过期状态。
```

这不是 React 的问题，而是状态所有权和缓存一致性问题。

### **参考解决方案**

在迁移期间：

- 后端始终是业务数据的最终 Source of Truth。
- 每个业务流程明确指定当前的前端数据访问路径。
- Legacy Module 暂时保留 Redux。
- Modern Module 使用 Query Cache。
- 跨新旧模块发生 Mutation 时，通过受控的 Invalidation Adapter 通知相关缓存重新获取。
- 不建立双向持续同步机制。
- 当 Legacy Module 被移除后，删除对应 Adapter。

不建议构建一个永久性的 Redux 与 Query Cache 双向同步框架。

那会引入新的状态一致性问题。

## **4.9 Routing Migration**

推荐以 Route 或完整业务流程作为迁移边界。

```plaintext
/orders                  --> Modern Orders
/orders/:id              --> Modern Order Detail
/products                --> Legacy Products
/inventory               --> Legacy Inventory
/customers               --> Legacy Customers
```

不建议以单个随机 Component 作为主要迁移单位。

因为业务页面通常包含：

- Routing
- Data Fetching
- Permission
- Form State
- Error Handling
- Navigation
- Business Workflow

如果这些职责被拆散到新旧架构中，迁移期间的协调成本可能非常高。

### **兼容策略**

同一个 URL 应当保持相同的业务含义。

例如：

```plaintext
/orders/123
```

迁移前后都表示查看编号为 123 的订单。

不应该因为迁移而要求用户更新所有书签和外部链接。

## **4.10 Error Isolation**

目标架构应提供多个 Error Boundary。

```plaintext
Application Error Boundary
            |
            v
       Application Shell
            |
       +----+----+
       |         |
   Orders      Products
   Boundary    Boundary
```

如果 Orders Module 出现 Render Error，系统可以显示订单模块的错误页面，而不是整个 Application Shell 崩溃。

但是 Error Boundary 不是万能的。

它通常不能自动捕获：

- Event Handler 中的异常。
- 任意异步回调中的异常。
- 所有网络请求错误。
- Error Boundary 自身的异常。

因此仍然需要独立的 API Error Handling 和 Observability。

# **第五阶段：架构权衡、替代方案与决策**

## **5.1 为什么不进行 Big Bang Rewrite**

| 维度       | Big Bang Rewrite | Incremental Migration |
| -------- | ---------------- | --------------------- |
| 初期架构一致性  | 高                | 较低                    |
| 短期共存复杂度  | 较低               | 较高                    |
| 业务中断风险   | 高                | 较低                    |
| 反馈速度     | 慢                | 快                     |
| 回滚粒度     | 粗                | 细                     |
| 持续交付能力   | 容易受影响            | 较容易维持                 |
| 历史行为遗漏风险 | 高                | 可逐步控制                 |

Big Bang Rewrite 最大的问题不是开发时间长。

而是无法充分识别旧系统中隐藏的业务知识。

八年历史代码可能包含：

- 未记录的业务规则。
- 特殊客户行为。
- 历史兼容逻辑。
- 复杂权限条件。
- 某些 API 的特殊处理。
- 特定业务流程中的异常情况。

如果没有完整的行为测试，重写团队很可能只实现了文档中的需求，而遗漏实际生产系统的行为。

## **5.2 为什么暂时不引入 Micro Frontends**

Micro Frontends 可以提供：

- Independent Deployment
- Team Autonomy
- Independent Release Lifecycle
- Technology Isolation

但也会引入：

- Runtime Integration Complexity
- Shared Dependency Management
- Cross-Application Routing
- Authentication Coordination
- Version Compatibility
- Distributed Observability
- UI Consistency Problems
- Increased Operational Overhead

### **决策比较**

| 决策因素    | Modular Monolith | Micro Frontends |
| ------- | ---------------- | --------------- |
| 代码模块隔离  | 支持               | 支持              |
| 独立团队所有权 | 支持               | 支持              |
| 独立运行时部署 | 通常不支持            | 支持              |
| 共享依赖管理  | 相对简单             | 更复杂             |
| 跨模块交互   | 相对简单             | 更复杂             |
| 初期迁移成本  | 较低               | 较高              |
| 故障隔离    | 组件和模块级           | 可进一步扩展          |
| 当前需求匹配度 | 高                | 尚未证明必要          |

本题拥有四个业务开发小组，并不意味着一定需要四个 Micro Frontends。

团队数量只是决策因素之一。

真正需要判断的是：

- 是否存在无法解决的发布协调瓶颈？
- 是否必须拥有独立部署周期？
- 是否存在独立运行时隔离需求？
- 是否拥有成熟的平台工程能力？

如果经过 Modular Monolith 治理后，独立部署仍然是主要瓶颈，再考虑 Micro Frontends。

这属于 Evolutionary Architecture。

## **5.3 为什么不选择 Next.js**

Next.js 可以提供：

- SSR
- Static Generation
- React Server Components
- Framework-Level Routing
- Server-Side Integration

但本题系统主要是经过身份认证的内部管理平台。

目前没有明确的 SEO 需求，也没有证据表明必须引入 React Server Components。

引入 Next.js 可能同时改变：

- Routing Model
- Deployment Model
- Rendering Model
- Caching Model
- Infrastructure Requirements

这会扩大迁移范围。

因此当前选择 React SPA + Vite。

如果未来出现明确的 SSR、公开页面或者 Server-Side Rendering 需求，可以重新评估。

## **5.4 为什么不强制删除 Redux**

Redux 本身不是技术债。

不合理的状态设计才是技术债。

Redux Toolkit 仍然适用于：

- 复杂的跨组件 Client State。
- 需要明确状态转换的业务 UI。
- 多模块共享的客户端状态。
- 需要可追踪状态变更的场景。

应该移除的是 Redux 中不合理的职责，而不是因为 Redux 是旧技术栈的一部分就全部删除。

## **5.5 为什么不立即转换全部 Class Components**

Class Component 不等于错误架构。

如果某个组件：

- 行为稳定。
- 测试充分。
- 没有兼容问题。
- 不存在明显维护困难。
- 不阻碍其他迁移任务。

那么仅为了改成 Function Component 而重写它，可能没有足够的业务价值。

推荐优先级：

| 组件类型        | 迁移优先级    |
| ----------- | -------- |
| 阻碍 React 升级 | 最高       |
| 使用不安全生命周期   | 高        |
| 经常发生 Bug    | 高        |
| 业务逻辑高度耦合    | 高        |
| 经常需要修改      | 高        |
| 稳定且低复杂度     | 低        |
| 即将下线        | 不迁移，直接淘汰 |

## **5.6 ADR：记录关键架构决策**

每个重要决策应记录为 Architecture Decision Record。

例如：

**ADR-001：采用 Modular Frontend Monolith**

- Status：Accepted
- Context：现有前端高度耦合，四个业务小组共享一个发布流程。
- Decision：首先建立 Feature-Based Modular Monolith。
- Alternatives：Micro Frontends、Big Bang Rewrite。
- Positive Consequences：降低迁移风险，减少运行时复杂度。
- Negative Consequences：仍然共享部署单元，短期无法实现完全独立发布。
- Revisit Criteria：模块边界治理完成后，发布协调仍然成为主要交付瓶颈。

ADR 的价值不是证明架构师当初永远正确。

而是保存决策时的事实、假设和权衡，使未来团队知道在什么条件下应该重新评估。

# **第六阶段：详细迁移与实施方案**

## **6.1 九个月迁移路线图**

| 阶段      | 时间      | 主要目标                    |
| ------- | ------- | ----------------------- |
| Phase 0 | 第 1 月   | Discovery、Baseline、风险调查 |
| Phase 1 | 第 2 月   | 测试保护网、CI、兼容性准备          |
| Phase 2 | 第 3 月   | React 与构建基础设施升级         |
| Phase 3 | 第 4 月   | 新架构试点                   |
| Phase 4 | 第 5–7 月 | 业务模块批量渐进迁移              |
| Phase 5 | 第 8 月   | Legacy Retirement       |
| Phase 6 | 第 9 月   | 最终验收与治理移交               |

这些时间是规划假设，不是未经调查就能够保证实现的交付承诺。

## **6.2 Phase 0：Architecture Discovery**

迁移之前必须建立系统现状模型。

### **Dependency Inventory**

对全部依赖进行分类：

| 分类                      | 处理方式         |
| ----------------------- | ------------ |
| Active and Compatible   | 保留           |
| Active but Incompatible | 升级           |
| Deprecated              | 替换           |
| Unmaintained            | 风险评估后替换      |
| Unused                  | 删除           |
| Duplicate               | 合并           |
| Vulnerable              | 根据可利用性和严重度处理 |

重点调查：

- React Peer Dependencies。
- Material-UI 版本兼容性。
- Enzyme 对 React 新版本的支持。
- Webpack Plugin 替代方案。
- Node.js Runtime 兼容性。
- Babel Transforms。
- Browser Polyfills。
- CommonJS 与 ESM 混用。
- 动态资源导入。
- CSS Processing。

### **Architecture Inventory**

需要识别：

- 所有业务 Route。
- 各 Route 所依赖的 Redux Reducer。
- 共享组件及其调用者。
- Circular Dependencies。
- 跨业务模块调用。
- Authentication Flow。
- Permission Flow。
- API Endpoint 使用情况。
- 高风险业务操作。
- 历史兼容逻辑。

最终应得到一个 Migration Inventory，而不是仅仅得到一份 npm outdated 的输出。

## **6.3 Migration Prioritization**

不能只按照代码行数决定迁移顺序。

可以使用一个教学性的优先级模型：

\\[ Priority = \frac{BusinessValue+RiskReduction+ChangeFrequency+DependencyUnlock}{MigrationEffort} \\]

其中各因素可以采用 1–5 分评估。

| 模块             | 业务价值 | 风险降低 | 变更频率 | 依赖解锁 | 工作量 | 优先级  |
| -------------- | ---- | ---- | ---- | ---- | --- | ---- |
| Reporting      | 3    | 2    | 3    | 2    | 2   | 5.0  |
| Products       | 4    | 3    | 4    | 3    | 3   | 4.67 |
| Orders         | 5    | 5    | 5    | 3    | 5   | 3.6  |
| Administration | 3    | 4    | 2    | 3    | 4   | 3.0  |
| Inventory      | 5    | 5    | 4    | 3    | 5   | 3.4  |

该模型仅用于辅助排序。

例如 Authentication 虽然可能工作量很大，但如果它阻碍全部模块迁移，就需要提前处理。

不能让简单的数学评分取代依赖分析和业务风险判断。

## **6.4 Phase 1：建立 Characterization Tests**

假设旧订单模块具有以下行为：

当订单状态为 PENDING，并且用户拥有 ORDER_CANCEL 权限时，页面显示 Cancel Order 按钮。

但是历史代码还包含额外条件：

- 某些订单类型不能取消。
- 某些订单已进入仓库处理流程。
- 某些用户只能取消所属区域的订单。
- 后端可能返回特定的业务错误。

迁移之前，需要把这些行为转化为测试场景。

| 场景    | 输入条件          | 预期行为          |
| ----- | ------------- | ------------- |
| CT-01 | PENDING + 有权限 | 允许发起取消        |
| CT-02 | SHIPPED       | 不允许取消         |
| CT-03 | PENDING + 无权限 | 不允许取消         |
| CT-04 | 不可取消订单类型      | 不允许取消         |
| CT-05 | 后端拒绝取消        | 显示业务错误        |
| CT-06 | 请求超时          | 显示未知结果并允许安全恢复 |
| CT-07 | 重复点击          | 不产生重复业务操作     |
| CT-08 | 订单状态被其他用户修改   | 重新获取状态并正确展示   |

### **Characterization Test 的重要原则**

记录的是可观察行为，而不是内部实现。

例如，不应该要求：

```plaintext
调用某个 Redux Action 恰好三次。
```

更应该要求：

```plaintext
用户发起取消后，页面展示正确结果，
并且后端订单状态符合业务契约。
```

这样，当 Redux 被 TanStack Query 替代时，测试仍然能够验证业务行为。

如果测试发现旧系统存在 Bug，需要由业务方决定：

- 作为迁移兼容行为暂时保留。
- 作为单独 Bug 修复。
- 在迁移中进行经过批准的行为变更。

不能把所有旧行为无条件视为正确需求。

## **6.5 Phase 2：React Runtime Upgrade**

推荐采用分阶段升级。

```plaintext
React 16.8
    |
    v
Compatibility Preparation
    |
    v
React 18.3
    |
    v
React 19.x
```

是否需要经过 React 17，取决于实际依赖兼容性和升级调查结果。

React 18.3 可以作为迁移检查点，用于发现后续升级相关的弃用警告。

### **重点检查项目**

| 检查项                  | 风险                  |
| -------------------- | ------------------- |
| Legacy Root API      | 新版 Root API 兼容      |
| Deprecated Lifecycle | 生命周期行为问题            |
| Legacy Context       | 现代版本兼容问题            |
| findDOMNode          | 新版本移除相关 API         |
| String Refs          | 历史 Ref 机制           |
| Effect Cleanup       | 重复订阅或资源泄漏           |
| Automatic Batching   | 状态更新时间假设            |
| Enzyme               | 测试框架兼容性             |
| UI Library           | Peer Dependency 不兼容 |

### **Effect 生命周期治理**

假设某个组件进入页面时订阅一个事件。

错误设计：

```plaintext
Component Mount
      |
      v
Subscribe Event
      |
      v
Component Unmount
      |
      v
Subscription Still Exists
```

当组件重新挂载时，会产生重复订阅。

正确设计：

```plaintext
Effect Setup
      |
      v
Subscribe Event
      |
      v
Effect Cleanup
      |
      v
Unsubscribe Event
```

Strict Mode 的额外开发环境检查有助于发现这类问题。

但不能简单认为所有重复请求都是 React Bug，也不能通过永久关闭 Strict Mode 来掩盖副作用生命周期缺陷。

## **6.6 Build Tool Migration：Webpack 到 Vite**

迁移构建工具之前，需要理解现有 Webpack 实际承担的职责。

| Webpack 功能       | Vite 迁移关注点               |
| ---------------- | ------------------------ |
| Babel Loader     | JSX、TypeScript Transform |
| CSS Loader       | CSS、CSS Modules          |
| Sass Loader      | SCSS                     |
| DefinePlugin     | Environment Variables    |
| Asset Loader     | Static Assets            |
| Dynamic Import   | Code Splitting           |
| Alias            | Path Resolution          |
| Dev Server Proxy | Development Proxy        |
| Custom Plugins   | 替代实现                     |
| Source Maps      | 调试与错误追踪                  |

### **为什么 Vite 可能改善开发体验**

传统 Webpack 开发流程通常需要构建一定范围的模块依赖图并生成 Bundle。

Vite 开发模式利用现代浏览器的 ESM 能力，按需提供模块，并对依赖进行相应的预处理。

因此在大型项目中，开发服务器启动和部分 HMR 场景可能更快。

但需要注意：

- 开发服务器速度不等于生产页面性能。
- 更换构建工具不自动减少业务代码体积。
- Vite 的 TypeScript 转换不等于完整 Type Checking。
- 自定义 Webpack Plugin 可能需要重新实现。

### **验收标准**

构建工具迁移必须验证：

- 所有业务 Route 可访问。
- Static Assets 正常加载。
- Environment Variables 正确。
- Dynamic Imports 正常。
- Source Maps 与 Release Version 对应。
- 浏览器兼容性满足要求。
- API Proxy 行为一致。
- Production Build 可独立部署。
- Type Checking 进入独立 CI Gate。

## **6.7 TypeScript Incremental Migration**

推荐迁移顺序：

```plaintext
Shared API Contracts
         |
         v
Domain Models
         |
         v
Business Logic
         |
         v
Hooks
         |
         v
Components
         |
         v
Legacy Utilities
```

优先迁移 API 边界和业务模型，而不是随机选择大量简单 UI 文件。

### **为什么 API Boundary 优先**

TypeScript 的类型系统只在编译阶段提供约束。

例如，前端声明：

```plaintext
Order:
    id: string
    status: PENDING | CANCELLED | SHIPPED
    totalAmount: number
```

后端仍然可能返回：

```plaintext
id: null
status: UNKNOWN
totalAmount: "100"
```

TypeScript 无法在运行时自动阻止这些数据进入应用。

因此目标架构需要：

```plaintext
HTTP Response
      |
      v
Runtime Validation
      |
      +--> Invalid Data --> Error Handling
      |
      v
Validated Domain Model
      |
      v
Business Logic
      |
      v
React Component
```

可以使用 Zod 等 Runtime Validation Library 在关键外部数据边界执行验证。

### **TypeScript Quality Governance**

迁移初期允许 JavaScript 与 TypeScript 共存。

但需要制定规则：

| 规则                     | 迁移初期    | 最终状态    |
| ---------------------- | ------- | ------- |
| 允许历史 JavaScript        | 是       | 仅批准的例外  |
| 新增业务代码使用 TypeScript    | 必须      | 必须      |
| 新模块 Strict Mode        | 必须      | 必须      |
| Explicit any           | 需要说明    | 严格限制    |
| ts-ignore              | 需要登记    | 严格限制    |
| API Runtime Validation | 关键边界    | 按风险覆盖   |
| Type Checking          | CI 必须执行 | CI 必须执行 |

TypeScript 覆盖率不能只统计文件数量。

建议同时监控：

- 业务源码 TypeScript 行数占比。
- 未解决 Type Errors。
- Explicit any 使用情况。
- 类型检查豁免数量。
- API Contract Validation 覆盖情况。

否则团队可能通过大量 any 人为达到 90% 的迁移指标。

## **6.8 Redux Migration**

Redux 的迁移可以分为两个相互独立的方向。

### **方向一：Redux Toolkit Modernization**

将现有：

```plaintext
Actions
Action Types
Reducers
Thunk
Manual Immutable Updates
```

逐步转化为：

```plaintext
Redux Toolkit
Slices
Selectors
Structured Async Logic
```

对于真正需要 Redux 的 Client State，继续保留。

### **方向二：Server State Extraction**

将原本用于保存 API Response 的 Reducer 逐步迁移到 TanStack Query。

例如：

```plaintext
Legacy Orders Reducer
    |
    +-- orders
    +-- loading
    +-- error
    +-- lastFetched
    +-- selectedOrder
```

迁移后：

```plaintext
TanStack Query
    |
    +-- orders
    +-- fetching status
    +-- error
    +-- freshness
    +-- cache lifecycle

Local UI State / URL State
    |
    +-- selectedOrder
```

### **Query Key 设计**

Query Key 必须包含能够影响返回结果的业务参数。

例如：

```plaintext
orders
  tenantId
  page
  pageSize
  filters
  sorting
```

如果不同租户的订单使用相同 Query Key，可能产生错误的数据缓存复用。

需要注意：

Query Key 隔离不是安全边界。

后端仍然必须验证租户和用户权限，并且用户身份切换时需要正确清理或隔离客户端缓存。

### **Mutation 处理**

取消订单的参考流程：

```plaintext
User Clicks Cancel
        |
        v
Validate UI Preconditions
        |
        v
Send Mutation Request
        |
        v
Backend Authorization
        |
        v
Backend Business Validation
        |
        v
Persist Business Result
        |
        v
Invalidate Related Queries
        |
        v
Fetch Updated Order State
        |
        v
Render Result
```

对于订单取消等重要业务操作，不建议默认使用 Optimistic Update。

因为操作可能涉及：

- 后端业务校验。
- 并发状态变化。
- 仓库处理流程。
- 审计。
- 不可逆操作。

只有业务允许，并且能够正确处理失败恢复时，才考虑 Optimistic Update。

## **6.9 UI Design System Migration**

目标不是建立一个拥有数百个通用组件的巨大组件库。

而是统一基础视觉和交互契约。

```plaintext
Design Tokens
      |
      v
Primitive Components
      |
      v
Composite UI Components
      |
      v
Business Components
      |
      v
Business Pages
```

### **Design Tokens**

包括：

- Colors
- Typography
- Spacing
- Border Radius
- Shadows
- Breakpoints
- Z-Index

### **Primitive Components**

包括：

- Button
- Input
- Select
- Checkbox
- Dialog
- Tooltip

### **Business Components**

包括：

- OrderStatusBadge
- InventoryAdjustmentForm
- CustomerSummary

Business Components 应当留在相应 Feature 中，而不是全部放入 Shared UI。

### **新旧 UI Library 共存**

迁移期间可能同时存在旧 Material-UI 和新版 MUI。

需要特别检查：

- Theme Provider。
- CSS Injection Order。
- 全局 CSS Reset。
- Dialog Portal。
- Z-Index。
- Font。
- Accessibility。
- Bundle Size。

如果新旧组件库长期共存，会增加 Bundle Size 和维护成本。

因此必须为旧 UI Library 定义退出条件。

## **6.10 Route-Level Code Splitting**

当前应用可能采用如下加载方式：

```plaintext
Initial Bundle
    |
    +-- Orders
    +-- Products
    +-- Inventory
    +-- Customers
    +-- Reporting
    +-- Administration
```

目标架构：

```plaintext
Initial Application Shell
    |
    +-- Shared Runtime
    +-- Authentication
    +-- Navigation
    |
    +-- Orders Chunk        (on demand)
    +-- Products Chunk      (on demand)
    +-- Inventory Chunk     (on demand)
    +-- Reporting Chunk     (on demand)
```

用户访问订单管理页面时，不应该下载报表模块中庞大的图表库。

但 Code Splitting 也不能无限细分。

如果一个页面需要依次加载大量相互依赖的 Chunk，可能形成网络瀑布：

```plaintext
Load Route
    |
    v
Load Component
    |
    v
Load Dependency
    |
    v
Fetch API
    |
    v
Render Content
```

因此需要根据真实访问路径决定：

- Route-Level Splitting。
- Shared Chunk。
- Prefetch。
- Preload。
- API Request Parallelization。
- 高频模块的加载策略。

## **6.11 性能预算 Performance Budget**

目标 Initial JavaScript Transfer Size 为 700 KiB。

可以建立如下预算：

| 资源                         | 压缩后预算   |
| -------------------------- | ------- |
| React Runtime 与基础依赖        | 120 KiB |
| Application Shell          | 80 KiB  |
| Authentication 与 Routing   | 50 KiB  |
| Shared UI                  | 140 KiB |
| State 与 API Infrastructure | 60 KiB  |
| 首个业务 Route                 | 180 KiB |
| 预留空间                       | 70 KiB  |
| 合计                         | 700 KiB |

这些数字是设计预算，而不是对具体库实际体积的测量结果。

需要通过生产构建产物验证。

从 2.8 MiB 降低到 700 KiB：

\\[ Reduction = 1-\frac{700}{2.8\times1024} \approx75.6\\% \\]

假设网络有效吞吐量为 10 Mbps，仅计算 JavaScript 的理论传输时间：

旧系统：

\\[ T\_{old}= \frac{2.8\times1024^2\times8}{10,000,000} \approx2.35s \\]

目标系统：

\\[ T\_{new}= \frac{700\times1024\times8}{10,000,000} \approx0.57s \\]

理论传输时间减少约 1.78 秒。

但这不意味着 LCP 必然减少 1.78 秒。

因为实际页面加载还受到以下因素影响：

- RTT。
- HTTP Cache。
- 并行请求。
- JavaScript Parsing。
- JavaScript Execution。
- API Latency。
- Main Thread。
- CSS。
- Rendering。

架构师必须区分容量估算与实际性能测量。

## **6.12 静态资源容量估算**

假设：

- 3,000 名用户在十分钟内集中登录。
- 每人首次加载 700 KiB JavaScript。
- 所有用户均为 Cold Cache。

总传输量：

\\[ 3000\times700KiB\approx2.0GiB \\]

平均 JavaScript 网络吞吐需求：

\\[ \frac{3000\times700\times1024\times8}{600} \approx28.7Mbps \\]

旧系统同样条件下：

\\[ \frac{3000\times2.8\times1024^2\times8}{600} \approx117.4Mbps \\]

因此 JavaScript 资源优化不仅影响用户体验，也会降低静态资源传输需求。

但生产容量设计还需要考虑：

- 流量是否均匀。
- 实际缓存命中率。
- CSS 和图片。
- API Traffic。
- CDN 或代理缓存。
- 峰值安全余量。

## **6.13 Feature Flag 与渐进发布**

Feature Flag 可以决定用户访问旧模块还是现代化模块。

```plaintext
User Requests /orders
          |
          v
Evaluate Migration Flag
          |
      +---+---+
      |       |
     OFF      ON
      |       |
      v       v
   Legacy   Modern
   Orders   Orders
```

### **推荐发布顺序**

| 阶段                   | 用户范围     | 主要目的     |
| -------------------- | -------- | -------- |
| Internal             | 开发与测试人员  | 初步验证     |
| Pilot                | 指定业务人员   | 验证真实工作流程 |
| Canary 1             | 5% 合格用户  | 观察生产风险   |
| Canary 2             | 25% 合格用户 | 扩大样本     |
| Canary 3             | 50% 合格用户 | 验证规模     |
| General Availability | 100%     | 正式切换     |
| Retirement           | 删除旧实现    | 清理技术债    |

用户分组应保持稳定，避免同一个用户在连续操作中不断切换新旧实现。

Feature Flag 不应该在用户正在填写表单时立即替换页面。

对于存在未保存数据的业务流程，需要：

- 在安全导航边界应用新 Flag。
- 提示用户保存。
- 必要时延迟切换。
- 保证业务请求不会被重复提交。

## **6.14 Rollback Architecture**

需要区分三种回滚。

| 回滚类型                | 处理对象                   |
| ------------------- | ---------------------- |
| Feature Rollback    | 将用户重新路由至 Legacy Module |
| Deployment Rollback | 恢复上一版本前端发布             |
| Business Recovery   | 处理已经发生的业务数据变化          |

前两种回滚并不能撤销第三种。

例如：

用户通过 Modern Orders 成功取消订单。

此时关闭 Feature Flag，只会让用户回到 Legacy Orders。

订单仍然处于 CANCELLED 状态。

因此回滚必须建立在新旧模块都能够理解当前后端业务状态的基础上。

### **Versioned Static Assets**

每次构建产生带版本或 Content Hash 的静态资源。

```plaintext
Release A
    index.html
    app-a123.js
    orders-b456.js

Release B
    index.html
    app-c789.js
    orders-d012.js
```

部署 Release B 后，不能立即删除 Release A 的所有资源。

否则已经打开 Release A 的用户，在稍后进入某个 Lazy Route 时，可能遇到 Chunk Load Error。

推荐策略：

- 先发布新的静态资源。
- 验证资源可访问。
- 原子切换入口 HTML。
- 保留旧版本资源一段经过验证的时间。
- HTML 使用适当的重新验证策略。
- Content-Hashed Assets 使用长期缓存。
- 监控 Chunk Load Errors。
- 支持快速恢复上一版本入口。

旧资源保留时间应结合用户会话长度、缓存策略和存储成本确定。

## **6.15 CI/CD Pipeline Modernization**

目标流水线：

```plaintext
Pull Request
     |
     v
Dependency Installation
     |
     +-------------------------+
     |            |            |
 Type Check     Lint       Unit Tests
     |            |            |
     +-------------------------+
                  |
                  v
       Architecture Validation
                  |
                  v
          Production Build
                  |
       +----------+----------+
       |          |          |
    Security    Bundle    Component
     Scan       Budget      Tests
       |          |          |
       +----------+----------+
                  |
                  v
          Preview Deployment
                  |
                  v
             E2E Tests
                  |
                  v
            Quality Gate
                  |
                  v
                 Merge
```

### **CI 时间优化推导**

假设原有 Pipeline 串行执行：

| 步骤         | 耗时    |
| ---------- | ----- |
| Install    | 5min  |
| Lint       | 3min  |
| Type Check | 3min  |
| Unit Tests | 8min  |
| Build      | 6min  |
| E2E Tests  | 10min |
| 总计         | 35min |

如果通过依赖缓存、测试并行和构建优化得到：

| 阶段                                  | 关键路径耗时 |
| ----------------------------------- | ------ |
| Cached Installation                 | 1min   |
| 并行 Lint、Type Check、Unit Tests、Build | 4min   |
| Preview Deployment                  | 1min   |
| 并行 E2E Shards                       | 4min   |
| Quality Gate                        | 1min   |
| 理论关键路径                              | 11min  |

这说明 12 分钟目标在合理条件下具有实现可能性。

但必须进一步验证：

- CI Worker 数量。
- Queue Waiting Time。
- Cache Hit Rate。
- 测试数据隔离。
- 并行执行资源成本。
- P95 实际耗时。

不能通过删除必要测试来达到 CI 性能目标。

## **6.16 Security Governance**

### **XSS 防护**

React 默认会转义普通文本渲染中的内容。

但是以下场景仍然需要特别处理：

- dangerouslySetInnerHTML。
- 第三方 HTML Editor。
- 用户提供的 URL。
- DOM API 直接操作。
- 不可信 SVG。
- 第三方脚本。

推荐：

- 避免不必要的 HTML 注入。
- 必须渲染 HTML 时采用经过验证的 Sanitization。
- 建立 CSP。
- 限制第三方脚本。
- 对敏感渲染入口进行 Security Review。

### **Authentication 与 Authorization**

```plaintext
Browser
   |
   v
Authentication
   |
   v
User Identity
   |
   v
Frontend Permission Presentation
   |
   v
Backend Authorization
   |
   v
Business Operation
```

Frontend Permission Presentation 主要改善用户体验。

Backend Authorization 才是真正的安全控制。

即使用户通过浏览器开发工具显示隐藏按钮，后端也必须拒绝未经授权的请求。

### **Dependency Governance**

每个新增依赖都需要考虑：

- Maintenance Status。
- Security History。
- License。
- Bundle Size。
- Transitive Dependencies。
- 替代方案。
- 退出成本。

不是所有功能都需要安装一个第三方 Package。

但也不能为了减少依赖而自行实现复杂且安全敏感的基础设施。

## **6.17 Observability Architecture**

```plaintext
Browser Application
        |
        +-- JavaScript Errors
        +-- Core Web Vitals
        +-- API Latency
        +-- Route Performance
        +-- Chunk Load Errors
        +-- Release Version
        +-- Migration Cohort
        |
        v
Telemetry Collector
        |
        v
Monitoring Platform
        |
        +-- Dashboard
        +-- Alerting
        +-- Release Comparison
        +-- Incident Investigation
```

每个错误事件应该能够关联：

- Release Version。
- Route。
- Legacy 或 Modern 实现。
- Browser。
- Error Type。
- Correlation ID。
- Migration Cohort。

这样才能回答：

某次订单模块迁移后，错误率增加究竟来自新版模块，还是整个后端服务出现问题？

### **GDPR 与隐私**

前端遥测不能无条件收集：

- 客户姓名。
- 订单完整内容。
- Access Token。
- Password。
- 敏感表单数据。
- 完整 API Response。

需要建立数据最小化、脱敏、访问控制和保留期限策略。

## **6.18 团队容量规划**

假设拥有 24 名开发人员，每个月平均 20 个工作日。

九个月理论总容量：

\\[ 24\times20\times9=4320 \\]

即 4,320 Person-Days。

假设扣除假期、会议、支持工作等因素后，可规划交付容量为 75%：

\\[ 4320\times0.75=3240 \\]

如果将其中 40% 分配给现代化迁移：

\\[ 3240\times0.4=1296 \\]

剩余业务开发容量：

\\[ 3240-1296=1944 \\]

即平均约 7.2 名全职工程师的有效工作容量用于迁移。

### **参考工作量估算**

| 工作领域                      | Person-Days |
| ------------------------- | ----------- |
| Discovery 与 Baseline      | 80          |
| 测试保护网                     | 140         |
| Runtime 与 Build Migration | 140         |
| Architecture Foundation   | 120         |
| Business Module Migration | 450         |
| Quality Governance        | 100         |
| Security 与 Observability  | 80          |
| Legacy Retirement         | 70          |
| 风险预留                      | 116         |
| 合计                        | 1,296       |

这份估算恰好使用全部规划容量。

因此架构师不能直接承诺九个月一定完成。

必须通过试点验证：

- 单个模块迁移速度。
- 历史代码复杂度。
- 依赖阻塞。
- 测试建设成本。
- 业务需求变化。
- 实际可用团队容量。

如果试点证明迁移工作量明显超过估算，需要调整 Scope、资源或者交付时间。

不能通过降低测试质量来掩盖容量不足。

# **第七阶段：测试与可量化验收**

## **7.1 测试体系设计**

推荐采用 Testing Trophy 与风险驱动测试相结合的方式。

```plaintext
               E2E Tests
                   |
          Integration Tests
                   |
           Component Tests
                   |
              Unit Tests
                   |
            Static Analysis
```

各层承担不同职责。

| 测试层                | 主要职责         |
| ------------------ | ------------ |
| Static Analysis    | 类型、依赖、代码规则   |
| Unit Test          | 纯业务逻辑        |
| Component Test     | 用户可观察的组件行为   |
| Integration Test   | 页面、状态、API 交互 |
| Contract Test      | 前后端接口契约      |
| E2E Test           | 完整关键业务流程     |
| Visual Regression  | 视觉兼容性        |
| Performance Test   | 性能预算         |
| Security Test      | 安全控制         |
| Accessibility Test | 可访问性         |

## **7.2 Test Case：新旧模块行为一致性**

**测试编号：MIG-001**

目标：

证明订单模块迁移没有改变已确认的业务行为。

测试条件：

- 使用相同的用户角色。
- 使用等价的订单测试数据。
- 使用相同的后端 API 契约。
- 分别执行 Legacy 和 Modern 流程。

验证内容：

| 操作    | 验证结果       |
| ----- | ---------- |
| 查询订单  | 数据一致       |
| 分页    | 结果符合相同查询语义 |
| 排序    | 排序规则一致     |
| 查看详情  | 业务字段一致     |
| 取消订单  | 后端业务结果一致   |
| 无权限操作 | 后端拒绝       |
| 网络异常  | 符合约定的恢复行为  |

对于会改变数据的操作，应使用独立且等价的测试记录。

不能让 Legacy 和 Modern 流程同时对同一个真实订单执行取消操作。

## **7.3 Test Case：重复提交与网络超时**

**测试编号：MIG-002**

场景：

用户点击 Cancel Order 后，由于网络延迟，前端尚未收到响应。

用户再次点击，或者刷新页面后重新提交。

预期结果：

- 前端避免不必要的重复请求。
- 后端通过业务约束或幂等机制避免重复业务操作。
- 请求超时后不能直接认定业务操作失败。
- 前端重新获取真实订单状态。
- 用户看到明确的最终结果。

这里需要特别注意：

Disable Button 只能减少重复点击，不能提供真正的业务幂等保证。

浏览器刷新、多标签页、网络重试仍然可能产生重复请求。

## **7.4 Test Case：新旧缓存一致性**

**测试编号：MIG-003**

测试步骤：

1. Legacy Page 获取订单状态。
2. 用户进入 Modern Page。
3. Modern Page 修改订单状态。
4. 用户返回 Legacy Page。
5. 检查 Legacy Page 是否正确刷新。

验收标准：

- 不展示超过业务允许时限的过期数据。
- 不因缓存不同步允许非法业务操作。
- 后端始终保持正确业务状态。
- 不产生持续的双向缓存同步循环。

## **7.5 Test Case：React Effect Resource Leak**

**测试编号：MIG-004**

测试条件：

重复进入和退出同一个页面 100 次。

观察：

- Event Listener 数量。
- WebSocket Subscription 数量。
- Timer。
- Pending Request。
- Retained Component。
- JavaScript Heap。

预期结果：

- 已卸载组件不应继续持有不必要的订阅。
- 不应出现持续增加的重复 Timer。
- 不应出现持续增长的不可回收对象。
- 同一事件不会因为历史订阅残留而被重复处理。

不能只观察某一次 Heap Size。

浏览器 Garbage Collection 并不保证在每次组件卸载后立即执行。

应结合 Heap Snapshot、Retained Objects 和重复操作后的长期趋势进行分析。

## **7.6 Test Case：Feature Flag Rollback**

**测试编号：MIG-005**

场景：

Modern Orders 已经向 25% 用户开放，随后发现严重问题。

执行：

- 停止扩大 Canary。
- 将相关用户重新切换到 Legacy Module。
- 验证已打开页面的处理策略。
- 验证未保存表单。
- 验证已提交业务操作。
- 验证用户身份和权限。
- 检查错误率恢复情况。

验收标准：

- 新的安全导航请求在规定时间内进入 Legacy Module。
- 已提交业务数据不被错误撤销。
- 未保存数据不被静默丢弃。
- 无需完整重新构建整个应用即可执行 Feature Rollback。
- 回滚操作可审计。

## **7.7 Test Case：Chunk Load Failure**

**测试编号：MIG-006**

场景：

用户在 Release A 打开应用。

随后部署 Release B。

用户在旧页面中进入一个尚未加载的 Lazy Route。

预期结果：

- Release A 的相关资源仍然可访问。
- 或者系统能够执行受控恢复。
- 不出现无限刷新循环。
- 不丢失未保存的业务数据。
- 错误监控记录 Release Version 和失败 Chunk。

进一步测试：

- 静态资源返回 404。
- 网络暂时不可用。
- 浏览器缓存异常。
- 新旧版本 API 兼容问题。

## **7.8 Test Case：Frontend Performance**

**测试编号：PERF-001**

性能测试需要区分 Lab Data 与 Field Data。

### **Lab Data**

在可重复的受控环境中测量：

- 固定设备配置。
- 固定 CPU Throttling。
- 固定网络条件。
- 固定测试数据。
- 固定浏览器版本。
- Cold Cache 与 Warm Cache 分别测量。

### **Field Data**

使用真实用户监控收集：

- LCP。
- INP。
- CLS。
- Route Performance。
- Browser Distribution。
- Device Distribution。
- Network Conditions。

最终 KPI 应以约定的真实用户统计口径为主。

Lab Data 用于持续回归检测和问题诊断。

### **验收表**

| 指标                   | 测量口径             | 目标        |
| -------------------- | ---------------- | --------- |
| LCP                  | 关键页面真实访问 P75     | ≤ 2.5s    |
| INP                  | 有有效交互的页面访问 P75   | ≤ 200ms   |
| CLS                  | 页面访问 P75         | ≤ 0.1     |
| Initial JS           | Cold Cache 压缩传输量 | ≤ 700 KiB |
| Business Route Ready | 导航至关键内容可操作 P75   | ≤ 3s      |

对于 SPA 内部 Route Navigation，需要额外建立业务页面性能指标。

不能认为传统页面级 Core Web Vitals 已经完整覆盖所有 SPA 路由切换体验。

## **7.9 Test Case：Large Data Rendering**

**测试编号：PERF-002**

场景：

订单查询返回大量数据，用户执行：

- 滚动。
- 排序。
- 搜索。
- 选择订单。
- 打开详情。
- 返回列表。

需要比较：

| 方案                | 验证重点                |
| ----------------- | ------------------- |
| 全量 DOM Rendering  | DOM 数量与 Main Thread |
| Client Pagination | 初始数据量               |
| Server Pagination | API 与查询成本           |
| Virtualization    | 可见区域渲染              |
| Server Filtering  | 网络与数据库负载            |

不能因为 Virtualization 可以减少 DOM 数量，就认为所有大数据问题都已解决。

如果浏览器仍然需要下载、解析和保存十万条订单数据，内存与网络问题仍然存在。

因此通常需要结合 Server Pagination、Server Filtering 和必要的 Virtualization。

## **7.10 Test Case：Authorization Regression**

**测试编号：SEC-001**

测试矩阵：

| 用户角色          | 查看订单  | 取消订单  | 修改权限 |
| ------------- | ----- | ----- | ---- |
| Viewer        | 允许    | 拒绝    | 拒绝   |
| Operator      | 允许    | 条件允许  | 拒绝   |
| Administrator | 按业务规则 | 按业务规则 | 条件允许 |

测试必须同时覆盖：

- UI 是否正确展示操作入口。
- 直接调用 API 是否被正确授权。
- 跨租户资源访问。
- 用户角色变化。
- Session Expiration。
- Logout 后缓存清理。

如果 UI 隐藏按钮，但直接调用 API 可以成功执行未授权操作，测试仍然失败。

## **7.11 Test Case：Accessibility**

**测试编号：A11Y-001**

重点验证：

- Keyboard Navigation。
- Focus Management。
- Accessible Name。
- Form Labels。
- Error Announcement。
- Dialog Focus Trap。
- Color Contrast。
- Screen Reader Compatibility。

目标参考 WCAG 2.2 AA，并根据企业实际适用要求确认范围。

自动化 Accessibility Scan 只能发现部分问题。

关键业务流程仍需要人工键盘和辅助技术验证。

## **7.12 Quality Gate 设计**

| Quality Gate       | 阻断条件                 |
| ------------------ | -------------------- |
| Type Checking      | 新代码存在未批准的 Type Error |
| Unit Tests         | 测试失败                 |
| Component Tests    | 关键行为测试失败             |
| Contract Tests     | 不兼容 API Contract     |
| E2E Tests          | 核心业务流程失败             |
| Architecture Rules | 新增禁止的模块依赖            |
| Security Scan      | 未处置的可利用 Critical 漏洞  |
| Bundle Budget      | 超出批准的性能预算            |
| Coverage           | 关键业务逻辑未达到约定门槛        |
| Accessibility      | 新增阻断性可访问性问题          |
| Code Review        | 缺少必要审批               |

### **为什么不能立即要求整个旧系统达到 85% Coverage**

如果现有系统只有 19% Branch Coverage，立即将全局门槛设置为 85%，将导致所有正常业务开发被阻塞。

推荐采用 Ratchet Mechanism（棘轮式治理）。

```plaintext
Existing Quality Baseline
           |
           v
Prevent Further Degradation
           |
           v
Apply Higher Standards to New Code
           |
           v
Improve Migrated Modules
           |
           v
Gradually Raise Global Threshold
```

其核心原则是：

**允许历史技术债暂时存在，但不允许无控制地继续增加。**

## **7.13 Canary Release 验收**

Canary 不能只看部署是否成功。

必须观察真实业务和技术指标。

| 指标                           | 继续扩大 Canary 的参考条件 |
| ---------------------------- | ----------------- |
| Critical Business Invariant  | 无已确认违反            |
| Authorization                | 无已确认回归            |
| JS Error Session Rate        | 未出现超出约定容忍范围的恶化    |
| API Error Rate               | 未出现显著回归           |
| LCP                          | 不超过约定回归预算         |
| INP                          | 不超过约定回归预算         |
| Order Operation Success Rate | 不低于约定基线           |
| Support Tickets              | 无迁移相关重大异常         |

### **样本量问题**

假设 Canary 只有 20 个用户，没有发生错误。

不能据此证明错误率低于 0.5%。

在独立样本且零次失败的简化条件下，可以使用 Rule of Three 估算 95% 置信水平的失败率上界：

\\[ UpperBound\approx\frac{3}{n} \\]

如果希望零次失败的观测结果支持失败率低于约 0.5%：

\\[ n\geq\frac{3}{0.005}=600 \\]

因此至少需要约 600 个有效独立观测样本。

真实生产会话可能存在用户、设备和业务场景相关性，不能机械套用独立样本假设。

Canary 的扩大需要结合：

- 样本数量。
- 业务场景覆盖。
- 观察时间。
- 指标置信度。
- 故障严重程度。

## **7.14 DORA Metrics 验收**

迁移项目需要证明交付能力确实改善。

| 指标                              | 测量方式             |
| ------------------------------- | ---------------- |
| Deployment Frequency            | 单位时间成功生产发布次数     |
| Change Lead Time                | 代码提交到生产运行的时间     |
| Change Failure Rate             | 导致生产问题并需要干预的发布占比 |
| Failed Deployment Recovery Time | 失败发布至服务恢复的时间     |

假设某个统计周期共有 40 次生产发布，其中 3 次导致需要回滚或紧急修复的生产故障：

\\[ ChangeFailureRate=\frac{3}{40}\times100\\%=7.5\\% \\]

达到本题 10% 的目标。

但需要避免通过以下方式人为优化指标：

- 将失败发布从统计中删除。
- 将一次发布拆成多个无意义发布。
- 不登记 Hotfix。
- 在业务尚未恢复时提前宣布 Incident Resolved。

## **7.15 Legacy Retirement 验收**

一个模块只有满足以下条件，才算真正完成迁移。

| 验收条件                  | 要求            |
| --------------------- | ------------- |
| Modern Module         | 已完成生产发布       |
| Business Tests        | 全部通过          |
| Performance           | 达到约定指标        |
| Security              | 无阻断性问题        |
| Observability         | 完整接入          |
| Legacy Traffic        | 在约定观察期内归零     |
| Rollback Window       | 已结束或替代恢复机制已确认 |
| Legacy Code           | 已删除           |
| Compatibility Adapter | 已删除或有明确保留理由   |
| Feature Flag          | 已清理           |
| Documentation         | 已更新           |
| Ownership             | 已明确           |

**Modernization 的完成标准不是新代码已经上线，而是旧代码及其相关维护成本已经被安全移除。**

否则企业只是从一个遗留系统变成了两个遗留系统。

# **第八阶段：架构面试答辩**

以下内容用于独立练习。

建议在阅读参考答辩要点之前，先尝试完整回答每一道问题。

## **8.1 第一轮：完整架构设计题**

面试官：

> 我们拥有一个运行八年的 React 16 管理平台，代码规模约 25 万行，包含 180 个页面，由四个业务团队共同维护。
>
> 目前系统性能较差、Redux 被过度使用、测试覆盖率低、技术债严重。
>
> 公司要求在九个月内完成现代化迁移，但不能停止业务开发，也不能进行一次性重写。
>
> 请设计完整的架构迁移与工程质量治理方案。

你的回答应该包含：

1. Business Objectives。
2. Requirement Clarification。
3. Current Architecture Assessment。
4. Business Invariants。
5. Target Architecture。
6. Technology Selection。
7. Migration Strategy。
8. State Management Strategy。
9. Performance Engineering。
10. Testing Strategy。
11. Security Governance。
12. CI/CD Governance。
13. Rollback Strategy。
14. Capacity Planning。
15. Acceptance Criteria。
16. Legacy Retirement。

## **8.2 第二轮：架构决策追问**

### **Question 1**

为什么不直接使用 React 19 重写整个系统？

参考答辩要点：

一次性重写无法充分降低历史业务规则遗漏风险，而且会形成长时间的并行开发和大规模切换风险。

应该首先建立行为保护网，再以完整业务边界逐步迁移，并通过生产反馈不断校准方案。

### **Question 2**

为什么不直接采用 Micro Frontends？

参考答辩要点：

当前问题首先是代码耦合、状态混乱、测试不足和发布风险。

这些问题可以通过 Modular Monolith 解决。

Micro Frontends 主要增加独立部署和运行时组合能力，并不会自动解决业务边界不清晰的问题。

如果业务边界本身错误，将其拆成多个独立部署单元只会把代码耦合转化为运行时耦合。

### **Question 3**

如果四个团队都需要独立部署，你是否会改变架构？

参考答辩要点：

会重新评估。

需要先确认独立部署是明确业务要求，而不是团队偏好。

如果独立部署确实具有重要价值，并且团队具备相应平台能力，可以将已经建立良好边界的 Feature 演进为 Micro Frontends。

原有 Modular Architecture 并不会因此失去价值。

### **Question 4**

为什么同时使用 Redux Toolkit 和 TanStack Query？

参考答辩要点：

两者管理不同类型的状态。

Redux Toolkit 主要负责复杂 Client State。

TanStack Query 主要负责远程数据的获取、缓存、新鲜度和失效。

不应该将同一份业务数据无控制地复制到两个系统中。

### **Question 5**

为什么不把所有状态都放到 React Context？

参考答辩要点：

Context 主要提供跨组件传递值的机制。

它并不自动提供：

- Server State Cache。
- Request Deduplication。
- Query Invalidation。
- 复杂状态转换管理。
- 细粒度状态订阅优化。

对于低频变化的 Theme、Locale 等数据，Context 很合适。

对于高频变化或复杂的共享状态，需要根据实际订阅和更新行为选择方案。

## **8.3 第三轮：React 底层机制追问**

### **Question 6**

React 升级后，为什么某些 Effect 在开发环境中执行两次？

参考答辩要点：

Strict Mode 会执行额外的开发环境检查，以发现不纯渲染、缺少 Cleanup 等问题。

正确的解决方式是使 Effect 的 Setup 与 Cleanup 对称，并确保外部操作具有正确的生命周期和幂等语义。

不能简单依赖一个 Ref 阻止所有 Effect 再次执行。

### **Question 7**

为什么使用 useMemo 后页面仍然卡顿？

参考答辩要点：

useMemo 只能在依赖不变时帮助复用特定计算结果。

它无法自动解决：

- 网络延迟。
- 巨大的 Bundle。
- 大量 DOM。
- Long Tasks。
- Layout Thrashing。
- 昂贵的第三方组件。
- 不合理的状态订阅。

必须先使用 Profiler 和浏览器性能工具识别真正瓶颈。

### **Question 8**

为什么修改一个 Redux 字段可能导致大量组件重新渲染？

参考答辩要点：

需要检查：

- Selector 是否返回新的对象引用。
- 是否订阅了过大的 State Slice。
- Reducer 是否进行了不必要的对象重建。
- 父组件是否频繁渲染。
- Component Props 是否保持稳定。

Redux Store 更新不代表所有订阅组件必然重新渲染。

具体行为取决于订阅、Selector 结果及相等性判断。

## **8.4 第四轮：故障场景追问**

### **Question 9**

现代订单模块上线后，JavaScript Error Rate 从 0.5% 上升到 3%，你会怎么做？

参考答辩要点：

首先停止扩大 Canary。

然后按照 Release Version、Route、Migration Cohort、Browser 和 Error Type 对错误进行分组。

判断问题是否集中于新模块。

如果达到回滚条件，执行 Feature Rollback 或 Deployment Rollback。

之后验证：

- 错误率是否恢复。
- 核心业务是否恢复。
- 已提交业务数据是否正确。
- 是否存在未完成的用户操作。

最后进行 Root Cause Analysis，而不是仅仅回滚后关闭 Incident。

### **Question 10**

新版模块已经产生旧模块无法理解的订单状态，此时还能回滚吗？

参考答辩要点：

不能保证。

这说明迁移违反了 Backward Compatibility。

需要提前使用 Expand-and-Contract 策略：

```plaintext
Expand Backend Contract
          |
          v
Old and New Clients Compatible
          |
          v
Migrate Frontend Clients
          |
          v
Retire Old Clients
          |
          v
Contract Cleanup
```

在旧模块仍然承担回滚职责期间，后端不能产生它完全无法安全处理的数据语义。

如果已经产生不兼容状态，需要采用经过验证的兼容修复或 Forward Recovery，而不是盲目回滚。

### **Question 11**

如果 Feature Flag 服务不可用怎么办？

参考答辩要点：

Feature Flag 服务不能成为整个应用的无条件单点故障。

应当设计：

- 本地或服务端缓存的 Last Known Good Configuration。
- 明确的 Default Behavior。
- 请求超时。
- 配置版本。
- 配置审计。
- 安全回退策略。

但不能统一规定所有 Flag 故障时都回退到 Legacy。

某些模块可能已经不再具备安全回退条件。

## **8.5 第五轮：测试与治理追问**

### **Question 12**

为什么不先将整个系统测试覆盖率提高到 90%，再开始迁移？

参考答辩要点：

这可能需要大量时间，而且许多即将被删除的历史实现并不值得投入高成本的内部测试。

应该根据风险优先建立关键业务行为的 Characterization Tests。

在模块迁移过程中，再提高新实现的测试质量。

### **Question 13**

如果开发人员为了达到 Coverage 要求，编写大量没有实际断言价值的测试怎么办？

参考答辩要点：

Coverage 只能说明代码是否被执行，不能证明测试能够发现错误。

需要结合：

- 有意义的业务断言。
- Branch Coverage。
- Negative Test Cases。
- Mutation Testing。
- Code Review。
- 缺陷逃逸情况。

质量治理不能依赖单一指标。

### **Question 14**

如何保证团队以后不会重新破坏模块边界？

参考答辩要点：

需要将架构规则转化为可执行的 Quality Gates。

包括：

- Dependency Rules。
- Public Module API。
- Circular Dependency Detection。
- CODEOWNERS。
- ADR。
- Architecture Review。
- 新代码质量门槛。

架构不能只依赖开发人员阅读文档后的自觉。

### **Question 15**

如何证明现代化迁移为公司创造了价值？

参考答辩要点：

不能只展示：

- React 已经升级。
- TypeScript 已经达到 90%。
- 删除了多少 Redux Reducer。

应该展示：

- Change Lead Time 降低。
- Change Failure Rate 降低。
- Recovery Time 降低。
- 用户页面响应改善。
- 生产错误率降低。
- 安全风险减少。
- 业务开发效率改善。
- Legacy Maintenance Cost 降低。

技术指标必须与业务价值建立可解释的关系。

## **8.6 第六轮：需求变更 Scenario**

### **Scenario A：迁移预算减少 50%**

原本九个月的迁移预算被削减一半。

你需要重新设计迁移优先级。

参考方向：

优先保护：

- Security。
- React 兼容性。
- 关键业务测试。
- Observability。
- Rollback。
- 高风险模块治理。

延后：

- 稳定 Class Components 转换。
- 低价值 UI 重构。
- 非关键模块 TypeScript 全量迁移。
- 不必要的框架替换。

架构现代化的目标不是完成技术清单，而是在资源约束下最大化风险降低和业务价值。

### **Scenario B：公司要求三个月内完成 React 升级**

你需要将 Runtime Upgrade 与 Architecture Modernization 分离。

```plaintext
Track A
    React Compatibility
    Dependency Upgrade
    Runtime Migration
    Regression Testing

Track B
    Modular Architecture
    State Governance
    TypeScript Migration
    Legacy Retirement
```

先完成必要的 Runtime Compatibility 工作，再继续长期架构演进。

不应该因为 React 升级存在紧急期限，就要求所有业务模块同时完成全面重构。

### **Scenario C：迁移期间新增一个重要业务模块**

新模块应该直接遵循目标架构。

不应该为了与旧系统保持形式一致，而继续采用已经明确淘汰的技术模式。

但是它需要通过受控接口与 Legacy 系统集成。

这相当于在旧系统中建立新的架构增长区域。

### **Scenario D：后端团队拒绝修改 API**

此时需要重新评估：

- 现有 API 是否能够支持目标业务流程。
- 是否可以通过 Frontend Adapter 完成数据转换。
- 是否需要 API Gateway Transformation。
- 是否确实存在引入 BFF 的必要性。

不能为了掩盖所有后端问题而建立一个巨大的 Frontend Adapter Layer。

如果问题属于业务一致性、权限或事务语义，前端无法独立解决，必须将其登记为跨团队架构约束。

### **Scenario E：现代化迁移完成后 Bundle 反而增加**

可能原因包括：

- 新旧 UI Library 长期共存。
- 重复依赖。
- 新旧 State Management 同时加载。
- Shared Module 引入过多代码。
- Tree Shaking 失效。
- Code Splitting 不合理。
- 新增 Runtime Validation Library。
- Legacy Code 尚未删除。

正确处理方式是进行 Bundle Analysis，识别实际增长来源。

不能假设使用更新的技术栈一定会获得更小的 Bundle。

# **第九部分：最终 Solution Architect 能力自我验收**

这一部分作为八阶段学习完成后的综合检查，不是额外的架构设计阶段。

## **Solution Architect 能力检查**

## **0/15**

**需求分析**

能够区分技术升级目标与真实业务目标。

**架构设计**

能够独立设计支持渐进迁移的目标架构。

**技术选型**

能够解释为什么选择 Modular Monolith 而不是直接使用 Micro Frontends。

**React 机制**

能够解释 Rendering、Effect、Batching 和 Component Identity。

**状态管理**

能够正确区分五种状态，并设计新旧状态共存策略。

**TypeScript**

能够设计渐进式类型迁移及 Runtime Validation。

**性能工程**

能够从 Bundle、Main Thread、Network 和 Rendering 推导性能优化方案。

**容量规划**

能够估算静态资源传输需求、团队容量和迁移成本。

**测试架构**

能够设计 Characterization Tests 和业务回归保护网。

**发布治理**

能够设计 Feature Flag、Canary Release 和 Versioned Assets。

**故障恢复**

能够区分 Feature Rollback、Deployment Rollback 与 Business Recovery。

**安全治理**

能够区分前端权限展示与后端安全控制。

**质量治理**

能够设计 Quality Gates、Architecture Fitness Functions 和技术债治理。

**迁移验收**

能够通过量化指标证明现代化迁移的实际价值。

**架构演进**

能够在预算、业务需求和组织约束改变时重新评估方案。

&#x20;复制 Markdown 能力检查清单

# **总结**

本题真正考察的不是你是否知道 React、TypeScript、Vite、Redux Toolkit 或 TanStack Query。

而是你是否能够将这些技术组织成一套具有以下特征的架构现代化方案：

- 业务连续性得到保护。
- 架构能够渐进演进。
- 技术风险能够被识别和控制。
- 每个迁移阶段能够独立验证。
- 生产发布具备恢复能力。
- 技术决策具有明确的权衡依据。
- 工程质量能够持续得到治理。
- 最终业务价值能够被量化证明。

整个现代化迁移过程可以概括为：

```plaintext
Understand
    |
    v
Protect Existing Behavior
    |
    v
Establish Architecture Boundaries
    |
    v
Modernize Incrementally
    |
    v
Measure and Validate
    |
    v
Retire Legacy
    |
    v
Govern Continuously
```

**真正的 Solution Architect 不是能够设计一个全新的现代 React 系统，而是能够在业务持续运行、历史技术债存在、资源有限、需求不断变化的现实条件下，将遗留系统安全地演进为一个可维护、可测试、可扩展、可持续交付的现代化系统。**