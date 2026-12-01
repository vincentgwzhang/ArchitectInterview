# 01. React 聊天界面、流式响应、取消与重试

## 一、把聊天看成异步任务，而不是字符串拼接

用户发送一条消息后，系统可能排队、检索、调用工具、增量生成、拒答、取消或断线。前端如果只保存text和loading，就无法区分“尚未开始”“收到部分答案”“业务工具已成功但回答断开”和“已完整结束”。

本章使用**虚构教学场景**：企业订单助手，一边展示回答，一边显示只读订单查询进度；若涉及退款，执行仍由后端授权和幂等控制。示例不代表用户项目。设计目标是：内容不丢不串、状态诚实、取消有边界、重试不重复副作用、长回答仍流畅安全。

流式输出（Streaming）主要改善首内容出现的等待感，不保证总生成时间变短，也不保证中途内容正确。对需要整段安全检查的场景，可先展示处理进度，待完整审核后发布正文；“每个字立即展示”不是所有产品的最佳选择。

## 二、状态模型：Message、Request、Run 和工具分开

### 2.1 类型需要表达部分完成与分支

原始模型中的id、role、status、content、citations和requestId都是必要信息，但还应区分消息身份与执行身份。以下为教学TypeScript类型，适用于使用Hooks的现代React应用，不依赖某个AI SDK：

```ts
type Citation = {
  id: string;
  sourceId: string;
  label: string;
  href: string; // 后端生成受控链接，前端仍校验可接受协议
};

type Message = {
  id: string; // 展示消息的稳定ID，不用数组下标
  role: 'user' | 'assistant' | 'tool';
  status:
    | 'pending' | 'streaming' | 'complete'
    | 'interrupted' | 'cancelling' | 'cancelled'
    | 'refused' | 'error';
  content: string;
  citations?: Citation[];
  requestId: string;
  runId?: string;
  parentRequestId?: string;
  lastAppliedSeq: number;
  errorCode?: string;
};
```

Request ID关联一次生成请求，Run ID定位后端持久任务，Message ID定位UI对象，工具callId定位工具调用；不要用一个ID承担所有职责。新回答或重新生成创建新请求与分支，重连已有Run仍是同一个业务执行。客户端一次提交的网络重试应复用幂等提交键，防止后端创建两个Run。

消息状态与连接状态不同：连接可以断开，但Run仍在执行。工具业务状态也不同：退款已成功不代表assistant文本已经complete。保留工具结果摘要与operationId，不允许重新生成回答时把已成功退款再做一次。

### 2.2 合法迁移与终态

pending收到started进入streaming；增量更新只允许作用于匹配runId和消息的当前活跃版本；收到持久完成事件后进入complete。连接结束但没有终态事件，应标interrupted并查询/恢复，而不是看到EOF就complete。Safety Refusal（安全拒答）是明确产品结果，不能一律作为Server Error。

Stop先进入cancelling，再按服务器确认显示cancelled或“已停止接收，服务端状态待确认”。complete、cancelled、refused等终态不应被迟到delta重新变成streaming。若Stop与completed竞争，以后端有序状态和最终快照核对，不能仅按浏览器哪个回调最后触发决定业务事实。

默认同一会话只允许一个生成任务可简化体验；允许并行时，每条assistant消息持独立runId，事件按ID路由。用户切换会话后旧流不能更新当前会话，需要订阅generation标识与清理逻辑；即使Abort已调用，也仍要防止已排队回调和渲染批次写入新消息。

## 三、传输选择与协议：网络Chunk不是事件

### 3.1 SSE、Fetch Stream与WebSocket怎么选

服务端发送事件（Server-Sent Events，SSE）是一种HTTP文本事件格式，浏览器EventSource是消费它的专用API；Fetch Stream是读取响应体流的方式，两者不在同一分类层。可以用fetch读取SSE格式，也可约定逐行JSON（NDJSON）。WebSocket提供双向长连接，适合频繁双向控制，但连接、鉴权、重连和消息确认也要自己设计。

原生EventSource适合GET订阅并提供自动重连机制，构造器没有任意Authorization Header或POST请求体选项。聊天可先POST创建Run，再GET订阅其事件；需要POST body或自定义Header时，可用fetch读取流并自行处理恢复。不要把长期令牌塞进URL以绕过API限制，URL可能进入日志与历史。Cookie鉴权要同时考虑跨域、CSRF和服务端访问控制。

连接重建不等于Run重建。GET事件订阅不得每次都启动新的模型生成，取消也应调用独立的、有鉴权的命令接口。

### 3.2 事件信封与业务语义

协议至少包含以下事件，类型名为本章设计，不是浏览器标准自带业务事件：

| 事件 | 内容 | 客户端行为 |
|---|---|---|
| message.started | runId、messageId、协议版本 | 绑定消息，展示生成状态 |
| content.delta | seq、文本片段 | 去重后追加，不覆盖用户原文 |
| tool.started/completed | callId、工具展示名、结果状态 | 更新同一工具进度，不显示秘密参数 |
| citation | 稳定引用ID、来源版本与链接 | 合并引用，可先保存再显示标记 |
| message.completed | 最终状态、消息版本、最终文本摘要或快照 | 冲刷缓冲并确认终态 |
| error | 稳定错误码、可恢复性、traceId | 保留部分文本，按类别提供动作 |

SSE报文示例：

```text
id: 42
event: content.delta
data: {"v":1,"runId":"run_demo","messageId":"msg_demo","seq":42,"text":"订单已发货。"}

```

事件以空行分隔，UTF-8编码；多行data需按协议拼接，注释行可用于心跳。seq是本设计在单Run内单调递增的应用事件序号，不是Token序号；id可用于SSE重连游标，但只有后端保留与重放对应事件，才真正支持续传。多工具并行时，由后端事件层统一编号，不指望不同Worker时钟排序。

TCP/HTTP读到的Uint8Array可能只有半个UTF-8字符、半行JSON，也可能包含多个事件。直接对每个chunk做JSON.parse会随机失败；每块单独新建TextDecoder还可能损坏跨块汉字。应持续解码，保留未完成文本，按协议边界组帧，再验证Schema和大小。代理可缓冲或合并Chunk，因此开发机正常不代表生产正确。

### 3.3 一个有明确范围的NDJSON读取示例

下面故意采用“每行一个JSON对象”的自定义NDJSON协议，**不是完整SSE解析器**。生产SSE应使用经过验证、覆盖CR/LF、多行data、id和重连语义的解析实现。该片段展示持续解码与半包缓冲，未运行。

```ts
async function readJsonLines(
  body: ReadableStream<Uint8Array>,
  onValue: (value: unknown) => void
): Promise<void> {
  const reader = body.getReader();
  const decoder = new TextDecoder('utf-8', { fatal: true });
  let pending = '';
  const emit = (line: string) => {
    if (line.endsWith('\r')) line = line.slice(0, -1);
    if (line.trim()) onValue(JSON.parse(line));
  };
  try {
    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      pending += decoder.decode(value, { stream: true });
      let end: number;
      while ((end = pending.indexOf('\n')) >= 0) {
        const line = pending.slice(0, end);
        if (line.length > 65536) throw new Error('frame-too-large');
        pending = pending.slice(end + 1);
        emit(line);
      }
      if (pending.length > 65536) throw new Error('frame-too-large');
    }
    pending += decoder.decode();
    // 此教学契约要求末行也以换行结束；不接受截断JSON
    if (pending.length !== 0) throw new Error('truncated-frame');
  } finally {
    try { await reader.cancel(); } catch { /* 清理失败不掩盖原错误 */ }
    reader.releaseLock();
  }
}
```

65536是教学字符上限，不是推荐业务阈值，也不是网络字节上限；生产还要限制单次解码块、总响应字节、总事件数与运行时间。onValue必须验证v、type、runId、messageId、seq以及字段类型，不可将unknown直接断言成可信事件。解析错误要终止当前连接并保留可恢复状态，不能丢掉一个坏事件后继续拼接出假完整回答。

发起fetch时检查HTTP状态、Content-Type与body；HTTP 401/429等可在读流前出现，进入200流以后发生的业务失败需通过协议事件表达，不能再修改已经发送的HTTP响应状态。

## 四、React更新：缓冲、Reducer与生命周期

每次delta直接setState可能触发大量更新，长Markdown还会反复解析整篇文本。React的批处理（Batching）不保证把跨多个网络事件的无限更新自动压成理想帧率，应用仍需按Animation Frame或短时间窗口合并delta。文本缓冲用ref保存，UI状态保持不可变，通过Reducer或函数式更新读取最新状态，避免闭包捕获旧content后覆盖新内容。

推荐流程是：每个Run的事件先完成顺序与去重检查，追加到其待显示缓冲，再预约一次requestAnimationFrame；帧回调取出缓冲并发一个APPEND_BATCH动作。completed、error或cancelled到达时立即冲刷最后一批，再提交终态。后台标签页requestAnimationFrame可能暂停或变慢，因此应有最大等待时间的备用刷新策略；不能让业务完成依赖动画回调。

lastAppliedSeq应表示“已经进入可恢复UI状态”的事件，而不是仅收到网络字节。若先推进游标再在帧前崩溃，恢复会漏掉尚未展示的delta；可让事件先进入本地状态队列后统一推进，或断线后用后端快照校正。重复seq丢弃，seq有缺口应恢复缺失区间或拉取快照，不能跳过并显示complete。

为每条消息使用稳定key；只更新活跃消息，已完成消息可memo化。长会话可虚拟化列表，但要保留滚动锚点和键盘/辅助技术访问；并非所有聊天都需立即引入虚拟化。语法高亮、大表格和复杂Markdown可在段落稳定或完成后处理，极长内容提供折叠/下载而不阻塞主线程。

订阅控制器、reader、定时器和动画回调都要在组件卸载或切换Run时清理。开发模式StrictMode可能额外执行Effect的setup/cleanup，不能把“挂载Effect即创建收费Run”当作安全提交方式。用户提交命令配合幂等键创建任务，Effect负责订阅生命周期，后端也要防重复，不能只靠按钮disabled。

## 五、滚动与输入体验

只有用户本来位于底部附近时才自动跟随。可用底部哨兵IntersectionObserver或距离阈值维护“跟随模式”，用户向上滚动即退出，显示“有新内容，回到底部”按钮。每次delta强制scrollIntoView会抢走阅读位置；用户点回底部再恢复跟随。

加载更早消息时，记录原锚点元素或高度差，插入后补偿位置，不能整页跳到顶端。代码块扩展、图片加载和引用展开会改变高度，必要时结合尺寸观察调整；不要在每次渲染都同步读写布局造成抖动。

输入框保留失败消息草稿，发送成功后清除相应版本，不要清掉用户在请求期间新输入的下一条。中文输入法合成期间Enter不能误发送，可检查composition状态；Shift+Enter换行，具体快捷键应有说明。Stop作用于明确的Run，Retry作用于明确的失败/中断分支，避免多个任务时操作错对象。

## 六、取消：停止接收、停止生成与撤销业务不同

AbortController可中止fetch、响应体消费及相关流操作。前端将signal传给fetch，并在Stop、切换会话或卸载时调用abort。AbortError或带原因的主动取消不应显示为普通红色Server Error，但网络断开不能假装为用户主动停止。

abort不会自动保证后端模型和工具已停。后端需要持久取消标记、停止新工具派发，并将取消信号传给模型请求与可取消工具；供应商可能已经生成或计费，数据库/外部付款可能已提交。若要求用户明确停止后台任务，提供幂等的取消接口和状态查询，浏览器断连只作为辅助信号，不作为唯一取消机制。

产品明确部分回答策略：可保留并标注“已停止，内容不完整”，允许复制；不应把它当作完整答案供后续业务推理。用户选择删除本地部分文本也不等于服务器历史已删除，数据删除需独立接口和范围说明。

Stop与完成竞争时，已完成Run可返回原终态；若退款在取消前成功，展示真实结果，不得因文本取消而说“退款未发生”。前端状态是业务状态投影，不能靠本地覆盖一个cancelled来撤销外部事实。

## 七、Retry、Resume与Regenerate的边界

| 操作 | 身份与状态处理 | 可否重新执行工具 |
|---|---|---|
| 提交请求网络重试 | 相同逻辑意图，复用幂等提交键，传输attempt可变 | 后端返回同一Run，不能重复创建 |
| Resume断线续传 | 同一Run，从最后已应用游标重放 | 只重放事件，不重跑业务 |
| Regenerate重新生成 | 新Request ID，关联Parent Request，创建新消息分支 | 复用已确认事实或独立重新授权，不能重复已成功副作用 |
| 用户提出新业务动作 | 新意图与必要审批，独立operation | 按业务规则执行，不能靠文本相似判断是否重复 |

原文“Retry用新Request ID”适用于重新生成这一层；若只是同一次提交丢响应，盲换业务键会创建重复任务，必须区分传输尝试与业务意图。按钮名称可通俗，但内部语义要清楚。

恢复游标由后端校验归属、有效期和访问权限，不能接受任意runId读取别人的事件。保留事件日志有存储成本与隐私期限；游标过期时返回当前快照与版本，或明确无法续传。用快照的lastSeq与后续事件衔接，防止快照读取和订阅之间丢事件。可先订阅并缓冲，再取得一致快照，或由后端提供原子快照+游标契约。

原生EventSource会在连接关闭后尝试重连，业务终态后客户端应close，否则可能无意义地持续连接；fetch流自行退避重连。设次数、总时长和抖动，不能在断网时形成请求风暴。后端没有可恢复日志时可以允许重新生成，但要明确内容可能变化，保留旧部分作为旧分支，不把新答案拼接到旧答案尾部。

任何流中已经发生的外发邮件、退款等副作用必须通过operationId核实。重试回答不等于再做动作，模型输出“刚才失败再试一次”不能代替执行层判断。

## 八、Markdown、代码和引用安全

模型文本是不可信输入。React普通文本插值会转义，但将Markdown转换为HTML、允许原始HTML或使用dangerouslySetInnerHTML时会重新打开跨站脚本（XSS）风险。优先关闭原始HTML，必须支持时使用维护良好的允许列表清洗器；正则替换script不是完整清洗。插件、链接、图片和自定义组件也需审查，不能仅相信Markdown库。

流中半个标签、链接或代码围栏可能暂时不完整，应以安全渲染器处理不完整块，或先显示纯文本/稳定块，完成后再增强。不能因为“只是半个标签”就绕过清洗。模型代码默认展示与复制，不自动执行；执行按钮若存在需独立沙箱、权限、网络和资源预算，不能用前端页面上下文eval。

外链限制协议为允许的http/https等明确集合，拒绝javascript等危险目标。新窗口链接设置rel="noopener noreferrer"等适合隐私政策的属性；后者也会影响Referer，按产品需要选择。远程图片可泄露IP及浏览行为，宜默认禁用或经受控代理加载，并限制尺寸与类型。

代码块限制字符数、行数和高亮计算成本；超长块折叠但保留安全查看方式。引用链接由后端按sourceId生成并验证，前端不能把模型任意URL当权威引用。点击时重新鉴权，引用过期或源文档撤权应明确提示，不能因答案里曾出现链接就永久允许读取。

## 九、错误体验与可访问性

| 错误类型 | 应显示什么 | 合理恢复 |
|---|---|---|
| Rate Limit | 当前限流与可用等待信息 | 按服务端提示有限重试，不自动重做副作用 |
| Network | 连接中断，已有内容可能不完整 | Resume或查状态，保留文本 |
| Safety Refusal | 无法完成该类请求及可行替代范围 | 不以自动改写绕过拒答 |
| Tool Failure | 哪一步未完成，动作是否确认发生 | 只重试可安全恢复的部分，UNKNOWN先核实 |
| Server Error | 稳定错误说明与traceId | 查Run终态或有界重试，不暴露堆栈 |

“Something went wrong”不能说明接下来该做什么，也不能告诉用户付款是否发生。错误按钮要按状态决定：有游标就“恢复连接”，明确失败且可再生成才“重新生成”，业务未知则“查询操作状态”。

可访问性（Accessibility）需要输入label、键盘可达的Send/Stop/Retry、可见焦点与合理焦点恢复。停止后按钮可能移除，要将焦点放到稳定可操作位置，不能随着每个delta抢焦点；错误与拒答不能只靠颜色表达。

不要给持续变化的整篇回答每Token触发读屏。预先建立独立aria-live="polite"通知区，按稳定段落、明显进度或完成状态发简短通知；普通流区域可按策略使用aria-busy，避免重读全篇。紧急错误才考虑assertive，防止打断用户当前阅读。具体行为需用目标浏览器与屏幕阅读器实测，不能以加一个ARIA属性宣称已全面可访问。

## 十、后端配合、监控与验证

网关、反向代理和压缩可能缓冲响应，需验证生产链路的刷新、空闲超时和心跳；Content-Type与缓存策略明确，聊天私有结果不进入公共缓存。心跳保持连接活性，不代表模型有进展；另设无内容进展超时与总预算，区分网络存活和任务卡住。

客户端慢时不能无限堆积delta。对增量文本可按协议合并连续片段，但不能丢业务事件；有界缓冲满时断开并保留恢复游标，或切换快照模式。浏览器背压不一定传到上游模型，后端需要明确缓冲与取消政策，不能假设读得慢自动停止计费。

监控提交到首事件、首可见文本、完成时间、断流率、恢复成功、取消确认延迟、取消后新增消耗、重复事件和seq缺口、渲染长任务与滚动异常。首可见文本比单看网络首字节更接近用户感受；TTFT改善不表示完整任务成功率提升。日志用requestId/runId/traceId关联，聊天内容和工具参数按隐私策略脱敏。

解析器测试将同一UTF-8报文在每个可能字节边界切开、多个事件合包、CRLF分隔、超长行、坏JSON、无终态EOF；Reducer测试重复/缺号事件、旧Run晚到、Stop与complete竞争、缓冲未冲刷终态。集成测试覆盖网关缓冲、断线续传、游标过期快照、账号切换和权限撤销。UI测试中文输入法、用户上滚不被拉回、键盘Stop与读屏通知；安全测试恶意HTML/URL、图片和超长代码。

本章代码片段未实际编译或运行，未启动React、浏览器、代理和读屏器，也未调用模型或业务工具；上述是应执行的验证方案，不能视为已通过的测试报告。上线应锁定实际React、流解析器和Markdown组件版本，再完成相应回归。

## 十一、面试完整回答与追问

### 11.1 “网络Chunk怎样变成React消息？”

可回答：“先用持续TextDecoder处理跨块UTF-8，再由明确的SSE或NDJSON解析器组帧，验证事件版本、ID、序号和大小。事件按Run去重与检查缺口，再批量进入消息Reducer。只有终态事件或权威快照才能确认complete，连接EOF不够。”

追问“为什么不能每块JSON.parse？”：网络边界不等于事件边界，可能半个字符、半个JSON或多个事件，会导致损坏或随机解析失败。

### 11.2 “AbortController能真正停止AI任务吗？”

可回答：“它能中止浏览器请求和响应消费，不保证服务端模型与业务工具停止。我配幂等取消接口、持久标记和后端取消传播，阻止新动作并查询在途结果。UI保留部分文本并标明不完整，业务已发生事实不能用本地cancelled覆盖。”

追问“Stop后仍收到delta？”：清理订阅并校验Run/generation与终态，拒绝迟到文本修改；同时以服务端最终状态核对完成竞态。

### 11.3 “Retry会不会重复退款？”

可回答：“先区分同次提交重试、同Run续传、重新生成和新业务意图。同次提交复用幂等键，续传只重放事件；重新生成用新Request关联父请求，但复用已确认工具事实，副作用按operationId查询与去重。未知结果先核实，不因流中断再付一次。”

追问“游标过期？”：获取有lastSeq的权威快照并衔接后续事件，或明确无法恢复而新建答案分支，不能把新文本接在旧半段后。

### 11.4 “React会自动批处理，还要缓冲吗？”

可回答：“React批处理有边界，跨网络回调仍可能高频更新，Markdown解析也有成本。我以每Run缓冲合并delta，按帧或时间窗口提交，终态强制冲刷，后台标签页设备用策略。稳定消息不反复解析，用Profiler和主线程指标验证。”

追问“怎样避免丢最后几个字？”：终态与缓冲提交保持顺序，游标只推进到可恢复的已应用事件，断线后用最终快照校正。

### 11.5 “流式Markdown怎样保证安全和可访问？”

可回答：“模型输出作为不可信数据，关闭原始HTML或用允许列表清洗，验证链接与引用，不执行代码并限制块大小。读屏通知与正文分离，按段或状态polite通知，按钮键盘可达且不随delta抢焦点。浏览器和读屏器行为需实际验证。”

追问“引用由后端生成就不再鉴权？”：仍需点击时检查当前资源权限和期限，安全URL不等于用户永久有权读取。

## 十二、扫雷自测与答案

1. **EOF是否表示回答完成？** 不表示。可能网络中断，应等待协议终态或权威快照，否则标interrupted。
2. **每个Chunk新建解码器会怎样？** 跨Chunk的多字节字符可能损坏，应保持流式解码状态并按协议组帧。
3. **重新生成为什么不能复用旧半段内容尾部？** 新生成路径可能不同，拼接会产生逻辑矛盾；创建新分支并保留父关系。
4. **Abort后为什么还要校验旧Run？** 已排队事件和动画批次可能继续执行，身份/代次检查防止旧流污染当前会话。
5. **seq收到就持久游标是否安全？** 若内容尚在易失缓冲，崩溃后恢复会跳过丢失内容；推进到已应用状态或用快照恢复。
6. **限流时无限自动重试合理吗？** 不合理，应遵从等待提示并设次数、总时长和抖动，防止风暴与重复执行。
7. **原生EventSource能直接附任意Header和POST吗？** 构造器不提供这种选项；可先创建Run再订阅，或用fetch读取流并自行恢复。
8. **每Token滚到底为什么影响体验？** 用户向上阅读会被抢位置，只有跟随模式才自动滚动，否则提示新内容。
9. **React插值安全是否代表Markdown也安全？** 不代表。HTML转换、插件和URL引入新执行面，需独立限制与清洗。
10. **工具成功但文本断流是否可以重做工具？** 不可以直接重做。先查operationId和持久结果，恢复事件或重新表达，避免重复副作用。

## 十三、速记与来源

- Message展示、Request生成、Run持久执行、operation业务副作用，ID各司其职。
- Chunk不等于事件；持续解码、组帧、验Schema、去重与补缺口。
- 按帧批量不是丢Token；终态冲刷，旧Run隔离，EOF不等于complete。
- Abort停止本地消费，后端取消需传播；Resume不重做业务，Regenerate另建分支。
- Markdown不可信，引用重新鉴权；滚动和读屏按用户意图更新。

核验日期：2026-12-01。应用事件名、类型与示例为教学契约；Web平台事实依下列官方规范与文档，实际版本和浏览器组合需回归验证。

1. [WHATWG HTML：Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)：SSE事件格式、UTF-8、EventSource接口及重连游标；应用必须实现日志才能提供持久续传，不由标准自动提供业务恢复。
2. [MDN AbortController.abort](https://developer.mozilla.org/en-US/docs/Web/API/AbortController/abort)：中止fetch及响应体/流操作的浏览器语义，不代表撤销远端事务。
3. [React：Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)：状态快照、更新队列与批处理；核验页面显示React19.3，本文Hooks思路不依赖其新增专用API。
4. [MDN aria-live](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-live)：动态区域通知与polite等属性；属性声明不替代目标辅助技术测试。
