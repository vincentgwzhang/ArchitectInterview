# ArchitectInterview 内容编写与验收规则（机制与 Scenario 驱动 V2）

## 0. 当前任务及执行顺序（2026-12-27 更新）

目标：读者仅凭仓库正文即可独立学习本主题、解释机制、操作、推演结果、解决实际工程问题，应对 Senior Software Engineer 与 Solution Architect 面试和连续追问。Solution Architect 的决策基于技术机制；不把架构高度写成抽象治理、白皮书、泛泛 Best Practices 或术语堆积。

用户最新指令（2026-12-27）：当前 Automation 专注技术知识学习章节。按 **04 → 05 → 06 → 03 → 02 → 07** 的编号顶层章节顺序处理有效队列。04 的当前范围已经完成，下一步进入 05；六章范围内全部符合 V2 后实际暂停本 Automation，报告并等待用户指令。

本次范围调整优先于此前的排序、章节范围与完成口径：

- 整章暂缓 `01-架构师基础能力` 和 `08-端到端系统设计案例`，保留文件，等待用户另行安排。
- 02–07 以下独立综合架构面试题目录及其所有子文件全部暂缓，由用户另行分配 Token 专项处理。保留现有正文及历史：
  - `02-React与前端架构/05-React架构面试题`
  - `03-AI全栈架构/07-AI架构面试题`
  - `04-Java后端架构/06-Java架构面试题`
  - `05-微服务架构/06-微服务架构面试题`
  - `06-CICD与DevOps/06-CICD架构面试题`
  - `07-AWS云架构/09-AWS架构面试题`
- 用户明确授权从默认分支删除 `09-行为面试与项目经验`、`10-面试冲刺与检查清单` 整章及 README 中对应章节导航。保留 Git 历史及旧进度记录作为历史证据；后续运行不得恢复或重建这两章。
- 队列筛选必须同时应用当前六章顺序、参考文件排除、整章暂缓和上述精确目录前缀排除。暂缓范围的既有 V2 记录保留，但仅按历史记录展示，不计入当前范围完成数量；暂缓文件不得认领、重写、复审或当作待完成技术章节。普通技术章节内部围绕具体知识机制的面试练习、自测与 follow-up questions 仍按完整 V2 标准执行。

- 每次运行至多处理一个 Markdown 学习文件（可跨多次运行）；优先恢复唯一在途文件。一次运行完成该文件后立即结束，不擅自开始另一文件。规范、进度与 WIP checkpoint 允许随同修改。
- 无在途文件时，在上述顺序中取首个存在待处理文件的顶层章节；**章节内先复审旧版已完成、再处理从未扩写的文件，两组各按 Unicode 码点路径升序**。完成该章节全部有效队列文件后再进入下一章，即使后续章仍有旧文件待复审。
- 排除导航/README、AGENTS、任务管理文件以及原用户指定参考文件 `04-Java后端架构/01-Java核心与JVM/01-集合、泛型、反射、注解与异常体系.md`；参考文件每次完整阅读，用作机制讲解参考，但 V2 标准优先。发现其他已独立通过 V2 的文件不重复重写。必须把新旧完成状态分开。
- 每次使用已连接 GitHub 工具获取默认分支最新 ref/目录、根及适用目录的 AGENTS.md、进度 JSON。不要依赖聊天记忆、旧本地文件或上次文字报告。审查当前文件全文、目录前后章节及仓库相关章节标题；必要时读相关段落核对边界。队列以实际编号目录下现有学习文件为准，不机械扩写非学习文件。常规单文件整改不得改路径、删文件或覆盖他人变化，保留正确细节、Git 历史及旧进度。用户明确授权的独立范围调整按第 0 节执行。
- 试验章 `06-CICD与DevOps/01-持续集成/01-Git-Flow、Trunk-based-Development与分支策略.md` 已重写且有实验验证，人工评价仍待反馈。其 `v2_pilot` 是候选历史记录，不能未经复审就计算为 V2 正式完成；走到 06 时依据最新标准及用户反馈复审，避免重做已达标机制。04 当前技术知识范围已完成，下一步按队列进入 05。

## 1. 内容颗粒度与知识链

写中文，关键技术名词附英文。将当前主题拆为可以独立学习、理解、考察的 **知识单元（Knowledge Unit）**，围绕知识链组织，而非大纲。以具体技术事实优先：

1. 是什么、为何存在，定义及必要前置知识在本章就地讲清。
2. 核心对象、数据结构、状态、所有权、引用和相互关系。
3. 实际 API、命令、参数、配置与返回值、异常/失败行为，解释操作内部怎样发生。
4. 具体初始状态、输入、操作/时序、状态变化、输出与推导过程。改变关键参数、初始状态、执行顺序或并发/故障条件后解释不同结果。
5. 有价值的反例、边界、不可能行为、常见误解、Interview Trap；说明为什么。
6. 从机制推导实践、工程选型、适用/不适用条件和替代方案；根据主题具体考虑正确性、性能、容量、可靠性、安全、可维护性、成本与演进。

按主题选择需要的维度，不机械地给每小节套固定十项栏目。不能只给结论、术语、优缺点、抽象治理或“视情况而定”。不能把知识点应讲清的行为用一句链接代替，也不能从标题广度掩盖技术深度。主动模拟技术专家一对一的第二、三、四层追问：为什么？换参数？并发？崩溃？已发布？为何不可能？直到核心机制自洽，不追逐无关冷门细节。

原文件可能已写得很详细：逐节阅读质量审查后，达标的原位保留；部分达标只重写薄弱单元；系统性问题重新组织全文。禁止保留提纲式原章再在末尾堆详解。不以篇幅、字数、标题数、代码块数衡量质量；删除/压缩重复抽象段落，不丢正确原主题，不跨章复制。

## 2. 具体 Scenario 与验证

每个能推演的核心机制至少要有必要的具体 Scenario，而不是只虚构业务名称。声明初始状态、具体对象/输入/参数、操作顺序或可能执行顺序、状态变化、结果及理由；有意义时改变条件作反例。优先短代码/CLI、状态表、时序图、ASCII/Mermaid、输入输出和具体决策过程。示例须与解释一致，且标注教学/假设；不虚构测量成绩、基准、项目、用户经历或官方真题。

- Java 并发：指定线程数量、共享状态、执行顺序、同步、可能/不可能的结果、happens-before 关系。比如 CountDownLatch 的构造/await/countDown、0/超时/中断等正确边界、FixedThreadPool 饥饿死锁与 CachedThreadPool 差别；ThreadPoolExecutor 用 core=2/max=4/queue=3/AbortPolicy、长任务 1–8 步推演，再换队列。
- Git：具体 C1–C5、Branch/Tag/HEAD/Index/Working Tree 与操作前后状态、可达性、历史恢复和远端行为。
- Kafka/消息：具体 partition/consumer/group、offset、ack、rebalance、消费者崩溃与提交时机，推导重复/丢失和交付语义。
- 数据库：表/数据/SQL、执行计划、索引、T1/T2 锁获取/释放、隔离、提交/回滚、死锁与结果，准确标明数据库产品和版本。
- 云：具体资源、策略、Principal/Action/Resource 与 Allow/Deny 求值、请求路径、配置及失败；例如 SQS visibility timeout、消息处理、DeleteMessage 时机。
- AI：Token/向量、相似度、Attention 的计算、Prompt 输入输出、RAG 检索结果、Chunk/Token budget、KV Cache 容量、Tool Calling/Pipeline 状态与失败，标明条件和模型边界。
- 架构/项目管理主题：具体业务约束、数字、决策/替代方案与变更条件，不强造代码。个人介绍/项目经历给可填写模板与明确虚构示例，不编造用户经历和指标。

严格章节边界：读前后章/相关目录，不抢跑后续独立主题。必要前置在本章自足解释，交叉引用实际存在的 Markdown 路径，可供扩展而不代替核心解释。性能、安全、可靠性、成本不套空话；若重要，给出如何、为何、不同条件的结果。

适宜的代码/命令尽量在隔离安全实验环境实际运行，并说明工具/版本、测试输入、预期/实际结果、范围。未运行的代码、只做静态检查、不能执行的云/外部资源等明确区分，不声称实测。版本敏感事实查一手官方/规范/源代码，附正文普通 Markdown 来源链接及适用版本。不把某实现的细节当规范保证；不为了验证而使用真实生产、破坏用户资产、调用额外付费 API 或写入无关仓库。

## 3. 面试与逐节验收

面试部分须包含有具体考察目标的基础概念、机制、API/配置行为、状态/代码推演、失败边界、工程选择题，配完整答案和推理，以及围绕主题连续 follow-up questions。题目明确为练习而非某公司真题，不在面试部分突然引入正文未解释的核心机制。末尾设扫雷自测（逐题答案与理由）与速记，速记不能替代解释。

提交最终正文前逐节（不只新增段落）验收：

- 读者实际学到哪些具体知识单元？每个核心机制是否无需外查即可解释、操作、推演和应用？
- 初始状态、输入、参数、操作、时序、输出是否明确且自洽？改变条件可推导什么？失败/反例/不可能结果为什么？
- 核心 API、配置、版本/实现边界是否充分？为何底层机制导致实际选型？连续追问有没有完整回答？
- 是否存在后半章退化成大纲、缺过程、空泛套话、重复、横向越界、未讲明前置、错误事实？
- 原主题/正确代码和重要细节是否保留？自测与答案是否一致？来源和相对链接、围栏、标题、格式是否有效？验证说明是否诚实？

对不能证明达标的知识单元继续修改或保持 IN_PROGRESS，不把任何半成品发布到默认分支。已经充分达标的旧文档可保持相同 blob，复审证据明确记录。

## 4. 进度协议与恢复（mechanism-scenario-v2）

GitHub 是唯一持久化真源。进度文件 `.architect-interview-expansion-progress.json` 保留旧 `completed`、`queue`、`content_standard`、`priority_rule`、`v2_pilot` 作为历史（旧 content_standard 中的 v2 不等于新的机制标准）。当前执行只依据新增 `v2` 区（quality_standard_id=mechanism-scenario-v2）。`v2.reviews` 用路径唯一键，状态 PASS_UNCHANGED / REWRITTEN / NEW_EXPANDED，只有通过整章验收并在默认分支验证后才记录。字段包括 path/status/quality_standard_id/reviewed_at/base_blob_sha/content_blob_sha/coverage/checks/commit_sha（可取时）及可选 previous_reviews；当前自引用 commit SHA 无法嵌入自身体，填 null 并用历史定位。当前 blob 与记录不符，取消该状态的有效计数、保留此前记录、重新审查；不得覆盖同行新编辑。统计 old completed 历史记录与当前有效队列的 V2 unique paths 分开，修订不重复计数。以最新树计算存在的学习路径，与当前范围交集后再校验 blob；不得将 held_paths、held_chapters、held_directory_prefixes 或 deleted_chapters 纳入有效队列，eligible_paths 为当前范围的路径清单（按实时目录复核）。保留旧 completed、queue、v2.reviews 和范围调整历史，即使历史路径已删除。报告当前范围完成与待处理、暂缓数量、已删除数量，不能把范围缩小视为新增完成。

### 4.1 原子认领：默认分支上的唯一 active + 租约

- 最新读取默认分支 HEAD、树、进度、v2.gate 和目标 blob。如 gate 非 RUNNING 或指定队列已全部有效 V2 完成，停止，不改变内容。若 active 非空且存在未过期 lease（其他 token），跳过本次，不开始新任务。若 active 存在但 lease 空/过期，只恢复相同 path；若 inactive 且有新目标才新建 active。
- active 包含 path、base_commit_sha、base_blob_sha、wip_branch、run_token（每次新唯一标识）、lease_epoch（v2.lease_epoch 每次认领严格递增）、lease_until（UTC）。租约建议 15 分钟、每 5 分钟或每单元结束续租。认领/续租/释放只用当前默认分支 HEAD为 parent，以最新树写进度 JSON，创建 commit，然后 `github_update_ref` 传 expected_sha=读到的 HEAD、force=false。远端读回 HEAD/进度确认 token/epoch、路径一致；失败即读取最新状态，只有符合条件才重新认领。**永不强推、永不删除旧历史**。普通分支不能用无条件更新代替 CAS。
- 续租前确认自己 token、epoch、path、有效期。如果过期、他人接管、新政策要求暂停或有无法解释的冲突，安全退出，保留已写的 WIP。成功结束若仍有未完成单元，将 token/lease_until 置 null、保留 active 与 WIP，不标完成；最终完成提交原子清除 active。避免阻塞下次正常恢复。

### 4.2 WIP Checkpoint：保留可恢复的知识单元

- 认领后才创建或复用规定的 WIP 分支：`architect-interview/v2-wip/<path UTF-8 SHA-256 前16位>`；若无法计算哈希，可用序号+ASCII 唯一名称并记录实际名称，不能凭空猜已有分支；必要时使用新 generation 后缀保存冲突历史。不修改/删除他人分支。
- WIP 内本轮仅变更一个目标 Markdown 草稿和 `.architect-interview-v2-checkpoint.json`（该文件仅 WIP 存在）；checkpoint 至少包含 quality_standard_id、path、base_commit_sha、base_blob_sha、draft_blob_sha、run_token、lease_epoch、checkpoint_seq、previous_checkpoint_commit_sha、knowledge_units（稳定 id/标题/状态 PENDING/IN_PROGRESS/COMPLETED、核验说明）、pending_issues、next_action、final_review（PENDING/PASSED）。引用内容实际 blob，禁止仅写报告；分组提交相关单位即可，不必每段单独 commit。
- 首次创建 WIP 以已认领的默认分支 commit 为起点，先保存知识单元计划和已有草稿。恢复时读 WIP 最新 ref/commit/正文/checkpoint；确认路径、标准、序号、草稿 blob、base blob 及单元状态一致，保留通过的单元，只修改未完成或复审发现错误的部分。已过期租约接管者，先用 CAS 在 WIP 推进 checkpoint 为自己 token/epoch（fencing），重新读取上一版内容；若有旧执行者在接管过程提交可用检查点，核验后保留。失配/冲突不可盲信内容，先核实。
- 每组可独立学习且完成检查的知识单元及时将草稿+checkpoint 写入同一个 WIP tree/commit，以 nonforce expected_sha 更新该 WIP ref，再读取 ref/正文和 checkpoint 核实。先创建包含正文的 tree 得 blob SHA，再创建包含 checkpoint 的 tree，最后创建单一 commit。更新前必须检查默认分支 lease 仍是自己、policy/gate 未变，WIP owner epoch/token 未变以及 WIP 预期 HEAD。失配安全退出。两个 ref 的 CAS/epoch 是 fencing；不声称跨 ref 存在不可分割事务。过期接管后旧 run 不得发布最终正文；任何 WIP 意外前进都须核实，不覆盖。
- 若额度、超时或会话突然中断，最后一次**已核验成功远端 commit**为恢复点；未成功落盘单元可能需要重做。不保证超过额度后能保存。调用结果未知时，先查远端 ref、commit/tree/blob，再决定是否重试，不盲写。机制应避免重复章节、重复计数和丢失已保存成果。

### 4.3 最终发布与计数

- 先完成整章 V2 逐节检查、验证示例、核对旧主题、新知识单元与章节边界。WIP 标记 final_review PASSED 并在远端核实；在默认分支重新读取最新 HEAD/树/进度、适用 AGENTS、current lease；验证 target blob 未被他人改动（等于 active.base_blob_sha）且仍符合当前规则。目标变化或非本人租约停止，不能覆盖。在他人修改其他文件时以其最新树为基线，保留变化。
- 使用最新默认分支 tree 创建单一提交，只写最终学习正文和最新进度（若 PASS_UNCHANGED，则只更新进度）；在同一提交写入唯一 v2.reviews 记录并原子清 active；expected_sha/force=false 更新默认分支。不要直接合并整条 WIP 过期树/进度。WIP 历史保留。
- 写后再次查默认 ref、目标 path/blob、进度、commit；只有成功验证才报告完成。遇到失败不得标记。如果上次写入结果不明，本次先检查是否存在同一标准、当前 blob 完全一致的有效完成记录，若有则不重新提交也不重复计数。不能写仓库就报告阻塞。
- 每次报告文件链接与已验证 commit（若只保存 WIP，明确是 IN_PROGRESS，给 checkpoint 链接）、单元完成及待完成、该章节进度、旧已完成、有效 V2 复审无需修改/重写/新扩写、尚未扩写、V2 待处理数量、最近持久 checkpoint、异常恢复情况。按当前六章范围全部完成后实际暂停本 Automation 并报告等候指令，另列暂缓的 01、08 和综合面试题，以及已删除的 09、10；不能将暂缓章节计入完成或宣称整个仓库已经完成。

## 5. 额度、费用、执行约束

用户确认关闭自动充值，授权正常使用平台可用 Quota。不查询剩余额度；不主动调用需 API key 的模型服务、用户 API 额度、购买 credits、启用自动充值或在 GitHub Actions 调用模型。不得绕过平台限制。平台明确额度耗尽、需要付费/切换 API 并阻止时停止，下次在条件允许时恢复。用户已将任务调整为每 5 小时一次，保持同一 Automation；执行频率不是质量 KPI，不为速度压缩深度。禁止同时粗略修改多文件、force push 或覆盖他人新修改。
