# 01. Git Flow、Trunk-based Development 与分支策略

本章要解决的不是“团队应该用哪种分支命名”，而是：给出一段 Git 历史，能预测操作后哪些提交、引用和源码发生变化；给出一个生产版本，能找出正确修复基线、交付补丁且不丢失下一版本的修复；给出两个分别通过 CI 的 PR，能判断何时可以安全集成。

学完应能独立完成：

- 区分 Commit、Branch、HEAD、Tag、远程跟踪引用，判断提交的可达性（Reachability）。
- 推演 Fast-forward、Merge、Rebase、Squash、Cherry-pick、Revert 的父提交关系、引用变化与失败恢复。
- 画出经典 Git Flow 的 feature、release、hotfix 分支完整生命周期；解释 release 从哪里切、什么时候切以及为什么。
- 在生产实际版本落后于 main、同时支持旧版、存在正在认证的 release 时，找出正确分支起点、修复传播路径。
- 设计短分支 Trunk-based Development (TBD)，用具体的集成候选和 Feature Flag 将开发、集成、部署、发布分开。
- 基于版本支持窗口、CI 反馈和发布约束做出选型，并能解释选错后的实际故障。

图中 C1、F、M 等是提交 ID 的符号名，不是可直接执行的 SHA。所有案例为教学假设，不是线上项目或性能实测。本章的 Bash 实验均在新建临时仓库中完成，不需要 GitHub 账号、网络或真实凭据；其余项目命令和配置片段单独标注。Git CLI 采用 2.x 语义，`git switch` 自 Git 2.23 引入，实验中的 `git init -b` 需要 Git 2.28 或更高版本。

## 1. Git 的最小心智模型：引用不是一份代码

### 1.1 四类 Object、提交 ID 与引用

Git 将对象按内容寻址（Content-addressed Storage）。理解分支策略需要知道以下对象如何连接，而不是去背 packfile 的二进制格式。

| 对象 | 关键内容 | 举例 |
| --- | --- | --- |
| Blob | 文件内容，不含文件名 | `price=100` |
| Tree | 路径名、文件模式、子 tree/blob ID（也可指向子模块提交） | `price.txt -> B1` |
| Commit | 根 tree ID、零个/一个/多个 parent ID、作者、提交者、时间和消息等 | `C2: tree T2, parent C1` |
| Annotated Tag | 被标记对象的 ID、类型、标签名、tagger、时间、消息及可选签名 | `A1: object C2, type commit` |

对象 ID 是对对象类型、长度与序列化内容计算的哈希（常见 SHA-1，也有 SHA-256 仓库）。不是只对代码 diff 计算。同样的文件快照，若 parent、提交消息或提交者时间不同，通常就是不同 Commit ID。提交只保存父提交，不保存“所属分支”；一个提交可以同时属于多条分支的可达历史。

```text
HEAD --symbolic--> refs/heads/main ----> C2 ----> C1
                                         |
                                         v
                                        T2 --> B1
                         refs/heads/dev -> C3 --> C2
                         refs/tags/v1.0 -> A1(tag object) -> C2
                         refs/tags/demo ------------------> C2
```

箭头表示引用或对象中的 ID，而非时间箭头。后文历史图采用从左向右变新的习惯。分支 ref 指向 tip（当前末端提交）；创建一个分支只是新建 ref，不复制所有文件或 Commit。普通新提交创建对象，然后推进当前分支 ref。删除分支首先移除 ref，不等于删除其历史。

| 命令（初始 main=C2，dev=C3，干净工作区） | 对象、引用或工作区变化 |
| --- | --- |
| `git branch feature main` | 创建 feature=C2；HEAD、工作区仍在 main |
| `git switch feature` | HEAD 成为 feature 的符号引用，index 和工作区切换到 C2（无冲突时） |
| `git switch -c feature2 dev` | 从 C3 创建 feature2 并切换过去；main/dev 不动 |
| 修改文件，`git add` 后 `git commit` | index 为暂存的下一快照；普通 commit 的 parent 是旧 HEAD，当前分支前进 |
| `git log --graph --oneline --all` | 显示各引用可达历史，不保证包括已无引用的对象 |
| `git show -s --format=%P HEAD` | 显示当前提交的 parent ID，能区分普通和合并提交 |
| `git merge-base --is-ancestor C2 C3` | 若 C2 是 C3 的祖先（含相同提交），退出码 0；否则 1，实际使用真实 ID |

HEAD 通常是指向当前本地分支的符号引用（Symbolic Ref），也可以直接指向 Commit。查看用 `git symbolic-ref --short HEAD` 和 `git rev-parse HEAD`；不要直接编辑 .git 下的引用存储，引用可能被压缩或由其他后端存储。

### 1.2 本地、服务器与 origin/main 是三个不同状态

```text
服务器 refs/heads/main = C3
             | fetch 时读取
本地 refs/remotes/origin/main = C2   （上次 fetch 时看到的值）
本地 refs/heads/main          = C2
本地 refs/heads/feature       = F1   （parent=C2）
```

执行 `git fetch origin` 后，常规 clone 配置下 origin/main 更新为 C3，本地 main 和 feature 不会自动合并。若本地 main 没有额外提交，切到 main 后 `git merge --ff-only origin/main` 将其推进到 C3；若本地 main 已有独有提交且与远端分叉，命令拒绝，而不会悄悄制造合并提交。

`git pull` 是 fetch 加后续整合（可由参数/配置选择 merge、rebase、ff-only 等），不是单纯下载。推荐先 fetch，再明确整合方式。设置 upstream（例如 `git push -u origin feature`）只建立跟踪关系，不让本地/远端引用实时同步。

假设 Alice 和 Bob 都从 C2 开始，Alice 已 push C3，Bob 尝试 push 以 C2 为 parent 的 B1。服务器因 C3 不是 B1 的祖先拒绝常规 push（non-fast-forward）。Bob 应 fetch，比对差异，在自己的分支整合后重新检查；不要 force 覆盖 C3。只有未被他人依赖、团队明确允许重写的共享 topic 分支才考虑带**明确期望远端旧 ID**的 `--force-with-lease`；它保护的是引用值匹配，并不验证代码正确，更不是主干/发布线重写许可。注意默认 lease 依赖本地远端跟踪引用，后台 fetch 可能改变这个期望值。

**推论：**服务器写入成功也不意味着生产已部署；远端分支、CI 候选、发布制品、部署实例必须分别记录。

## 2. Tag、历史版本与 Detached HEAD

### 2.1 Lightweight Tag 与 Annotated Tag

以 C3 已完成验收为例，下面两种标签可以同时指向它：

| 命令 | ref 指向 | 新增对象 | 选择场景 |
| --- | --- | --- | --- |
| `git tag sample C3` | refs/tags/sample -> C3 | 无 tag object | 本地临时定位 |
| `git tag -a v1.2.0 C3 -m "Release 1.2.0"` | refs/tags/v1.2.0 -> A -> C3 | tag object A | 发布证据，包含 tagger/时间/消息 |
| `git tag -s v1.2.0 C3 -m "Release 1.2.0"` | refs/tags/v1.2.0 -> signed A -> C3 | 签名 tag object | 需要签名验证的交付（需配置密钥） |

第一、二行可并存；第三行是创建该正式标签时的替代方案，不能覆盖已经存在的同名标签。Tag 可以标记其他 Git 对象，本章只讨论指向 Commit 的发行标签。判断是否 annotated 用 `git cat-file -t v1.2.0`（tag 或 commit）。`git cat-file -p v1.2.0` 可看到 annotated tag 的内容，`git rev-parse v1.2.0` 得到 A，`git rev-parse 'v1.2.0^{commit}'` 解引用得到 C3。两标签甚至两个分支指向同一 Commit 不需要复制任何提交。

| 查询或操作 | 精确行为 |
| --- | --- |
| `git tag -l 'v1.*'` | 列出本地匹配的标签名 |
| `git tag --points-at C3` | 查直接标记 C3 等匹配标签（含指向 C3 的常见 annotated tag） |
| `git show v1.2.0` | 显示标签信息及对应提交 |
| `git tag -d sample` | 只删本地标签 |
| `git push origin tag v1.2.0` | 将明确的 tag ref 及所需对象推到远端 |
| `git fetch origin tag v1.2.0` | 显式获取该标签，若本地同名不同指向需先核实冲突 |
| `git ls-remote --tags origin` | 查询远端标签；annotated 常额外有 peeled 的 ^{} 记录 |
| `git push origin :refs/tags/sample` | 删除远端临时标签的 ref（只删除明确的 tag ref） |
| `git tag -f sample C4` | 将本地临时 lightweight 标签移到 C4；正式发版标签禁止这样操作 |

上表 C3、C4 为需替换的真实 ID。`git push origin main` 不默认推送全部标签；`--tags` 推全部本地标签，`--follow-tags` 附带从此次推送引用可达且远端缺少的 annotated tags，不包括所有 lightweight tags。fetch 默认会自动跟随部分可达标签，但删除/移动远端标签并不保证所有 clone 自动同步。Git 2.20 起 fetch 更新现有 tag 和 push 一样要求强制许可才能替换（不要对正式标签做这种操作）。本地删除不等于远端删除，也不会抹去其他 clone、缓存制品或部署记录。

为什么发布标签不应移动？假设 A 团队从 v1.2.0=C3 构建制品 X，B 团队一周后从同名标签=C4 构建 Y。即使版本字符串都叫 1.2.0，X 与 Y 可能不同；事故时无法凭该名字重现实际源码，已经签名的 A 对象也不会为新的引用目标背书。正确做法是保护 release tag ref、验证签名（如采用）、记录 peeled commit 与制品摘要，发布 v1.2.1，而不是更改 v1.2.0。签名不等于 ref 不可移动。

### 2.2 为什么 checkout tag 是 Detached HEAD？

普通 `git switch main` 后是 HEAD -> refs/heads/main -> C5。执行 `git switch --detach v1.2.0`（或者 `git checkout v1.2.0`，假定没有同名分支），HEAD 直接解析到 C3，而不是指向 tag ref。

若此时再 commit D，D.parent=C3，HEAD=D，main 仍是 C5，tag 仍是 C3。切回 main，D 没有分支指向，可能仅由 reflog 等保留；先 `git switch -c support/1.2`（从当前 D 保留），或者直接从发布标签启动 `git switch -c support/1.2 v1.2.0`（从 C3 创建干净维护线）。不要混淆两个起始点。

## 3. 四种集成操作与回退：从父提交推导结果

### 3.1 Merge：三个快照，而不是复制一串 commit

```text
C1---C2---M1       main
       \
        F1---F2    feature
```

初始共同祖先（Merge Base）为 C2，假设 M1 和 F1/F2 分别改不同文件。切到 main，`git merge feature`（无冲突）创建合并提交 M，parent1=M1、parent2=F2，main=M，feature=F2。Git 比较 base(C2)、ours(M1)、theirs(F2) 的 tree，将双方变化整合。两个提交在不同文件上不代表业务逻辑兼容，只代表文本层面容易合并。

若 M1 不存在，main=C2 且是 F2 的祖先，常规 merge 在未配置禁止快进时直接移动 main=F2，不创造 Commit；`--no-ff` 则即使可以快进仍创建两个 parent 的 merge commit，保留逻辑合并边界；`--ff-only` 在真正分叉时拒绝。Git Flow 常用 --no-ff 表示特性/发行合并边界；TBD 可用 squash 或 merge，关键是集成频率与测试。

具体冲突：base 的 price.txt 是 100，main 改 110，feature 改 120。两边在同一行改不同值，正常文本 merge 不能猜应取谁。index 的 stage 1/2/3 分别保存 base/ours/theirs，可用 `git show :1:price.txt` 等检查；`git status` 显示未合并路径，`git diff` 显示冲突。若合同决定新值应是 125，编辑文件为 125，`git add price.txt` 后测试，再 `git merge --continue`。若无法决定，干净工作区起步的 merge 可 `git merge --abort` 返回起点。rebase 冲突时 ours/theirs 语境不同：ours 是新基线及已重放结果，theirs 是正被重放的提交，不能照搬 merge 的“我的/他的”直觉。

### 3.2 Rebase：将未共享的提交移到新的基线

对同一初始图，`git switch feature; git rebase main` 通常选择 feature 相对 main 未纳入的提交（可能跳过等价补丁等），在 M1 上依次重放 F1、F2，产生 F1'、F2'。feature=F2'，main=M1；F1'/F2' 的 parent 与原先不同，故 ID 不同。此时 `git switch main; git merge --ff-only feature` 可将 main 直接推进 F2'。

```text
C1---C2---M1---F1'---F2'  feature（随后 main 可快进）
       \
        F1---F2           旧提交仍可能在本地对象库
```

rebase 不是移动原 Commit 对象，也不是总会产生新 ID：若已基于目标且无需重放，可能什么也没变；空提交、等价补丁及合并提交的处理取决于选项。普通 rebase 可能线性化历史，需要保留合并拓扑时另评估 --rebase-merges。冲突时修正、add、`git rebase --continue`；`--skip` 是放弃当前补丁，先确认确实不需要；`--abort` 恢复起始分支状态。共享发布历史不重写，否则其他人基于 F2 的提交将与 F2' 分叉。

### 3.3 Scenario：在 C2 后插入 Fix，C3/C4 上的标签会怎么办？

初始历史是 C1-C2-C3-C4-C5，topic=C5，main=C2，v1.3=C3（lightweight）、v1.4=A4->C4（annotated）。main 新增 Fix，随后把 topic 中 C3/C4/C5 重放到 Fix 上。假设每个提交改不同文件，保证不存在文本冲突、空补丁或重复补丁。

```text
       C3---C4---C5             旧 topic
      /
C1---C2---Fix---C3'---C4'---C5'  新 topic
           |
          main
旧 v1.3 -> C3；旧 v1.4 -> A4 -> C4；二者不随 rebase 变化。
```

| 状态 | 操作前 | 操作后 |
| --- | --- | --- |
| main | Fix（插入 Fix 后） | Fix |
| topic | C5 | C5' |
| v1.3 | C3 | C3 |
| v1.4 | A4 -> C4 | A4 -> C4 |
| C3' parent | 不存在 | Fix |
| C4' parent | 不存在 | C3' |
| C5' parent | 不存在 | C4' |

可以从 C4 沿 parent 回到 C3、C2、C1，却不能沿 parent 向后找到 C5。所以只保留 v1.3 和 v1.4 时，C3/C4 仍受普通 ref 保护，C5 不属于这些标签的可达历史。若没有其他 branch/tag/remote-tracking ref/HEAD 等指向 C5 或其后代，旧 C5 可能只在 reflog 中；reflog 记录本仓库 ref 的变更，不是远端全局备份。通常 fresh non-bare repo 有 HEAD/分支 reflog，在过期之前可 `git reflog show topic` 找旧 tip 后建立恢复分支；日志是否存在、保留多久依配置，不承诺永远可恢复。移动两个标签至新历史后，原 C3/C4 亦可能失去引用；若无其他保留根，待 reflog 与对象过期后，GC（Garbage Collection）才可能回收。对象共享、服务器备份和其他 clone 各自独立，不能靠 GC 保证所有副本消失。

**实验 A：在隔离仓库验证 tag/rebase/detached HEAD/ref/远端同步。** 整段执行；`test` 断言失败就停止。只使用新建临时目录与本地 bare 仓库作为模拟 origin。

```bash
# LAB A
(
set -eu
export GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null
lab=$(mktemp -d)
cd "$lab"
git init -q -b main
git config user.name Lab
git config user.email lab@example.invalid
git config commit.gpgsign false
git config tag.gpgsign false
add() { printf '%s\n' "$1" > "$1.txt"; git add "$1.txt"; git commit -qm "$1"; }
add C1
add C2
C2=$(git rev-parse HEAD)
git switch -qc topic
add C3
C3=$(git rev-parse HEAD)
git tag v1.3
add C4
C4=$(git rev-parse HEAD)
git tag -a v1.4 -m 'release'
git tag demo-v1.4
A4=$(git rev-parse v1.4)
add C5
C5=$(git rev-parse HEAD)
git switch -q main
add Fix
Fix=$(git rev-parse HEAD)
git switch -q topic
git rebase --onto "$Fix" "$C2" topic
test "$(git rev-parse main)" = "$Fix"
test "$(git rev-parse topic)" != "$C5"
test "$(git rev-parse topic~3)" = "$Fix"
test "$(git rev-parse v1.3)" = "$C3"
test "$(git cat-file -t v1.3)" = commit
test "$(git cat-file -t v1.4)" = tag
test "$(git rev-parse v1.4)" = "$A4"
test "$(git rev-parse 'v1.4^{commit}')" = "$C4"
test "$(git rev-parse demo-v1.4)" = "$C4"
test "$(git rev-parse v1.4^)" = "$C3"
# C4 不可达 C5；旧 C5 仍由 reflog 保留
if git merge-base --is-ancestor "$C5" 'v1.4^{commit}'; then exit 1; fi
git reflog show topic --format=%H | grep -Fx "$C5"
git fsck --unreachable --no-reflogs | grep -F "unreachable commit $C5"
git switch -q --detach v1.4
if git symbolic-ref -q HEAD; then exit 1; fi
add Detached
D=$(git rev-parse HEAD)
test "$(git rev-parse HEAD^)" = "$C4"
test "$(git rev-parse 'v1.4^{commit}')" = "$C4"
git switch -qc rescue
test "$(git rev-parse rescue)" = "$D"
git switch -qc support/1.4 v1.4
test "$(git rev-parse HEAD)" = "$C4"
# 远端也放在 lab/remote.git，完全不联网
git init -q --bare remote.git
git remote add origin "$lab/remote.git"
git push -q origin main
test -z "$(git ls-remote --tags origin)"
git push -q origin tag v1.4
git ls-remote --tags origin | grep -F "$A4"
git push -q origin tag demo-v1.4
git tag -d demo-v1.4
git fetch -q origin tag demo-v1.4
test "$(git rev-parse demo-v1.4)" = "$C4"
git tag -f demo-v1.4 "$Fix"
# 默认推送拒绝更新已有远端 tag
if git push origin tag demo-v1.4; then exit 1; fi
git push -q origin :refs/tags/demo-v1.4
test -z "$(git ls-remote --tags origin refs/tags/demo-v1.4)"
test "$(git rev-parse demo-v1.4)" = "$Fix"
git log --graph --all --oneline
echo "LAB A PASS: $lab"
)
```

预期：rebase 成功；v1.4 的对象 ID 保持不变，两种 tag 的对象类型不同；fsck 忽略 reflog 时报告旧 C5 不可达（不是已被删除）；移动/推送临时标签被拒绝，删除远端标签后本地临时标签仍存在。不同运行时间导致 hash 不同，断言不依赖固定 hash。实验刻意不执行强制 GC、远端强推或更新正式发行标签；GC 生命周期依据官方语义分析。

### 3.4 Squash、Cherry-pick：内容一样也不等于祖先关系一样

回到图 C2 分叉出 M1 与 F1-F2，四种整合结果对比（假设无冲突，F1/F2 不为空）：

| 从 main=M1 起执行 | main 最终历史 | 原 F2 是否属于新 main 的祖先历史？ | 特性 |
| --- | --- | --- | --- |
| merge feature | M，两个父 M1/F2 | 是 | 保留原提交与分支关系 |
| feature rebase main 后 main 快进 | F2'，链 M1-F1'-F2' | 否 | 保留逻辑提交粒度，ID 改变 |
| `git merge --squash feature; git commit` | S，唯一父 M1 | 否 | 把整体变化表示为一个提交 |
| `git cherry-pick F2` | P，唯一父 M1 | 否 | 只移植 F2 相对其 parent 的变化 |

squash 先产生合并后的 index/工作区，不提交、不推进 HEAD、不设置常规 MERGE_HEAD；随后 commit 才生成单父 S。因此 squash 后不应继续在老 feature 分支堆下一轮功能；Git 不会凭内容相同就将 F1/F2 判为 S 的祖先，后续再合可能重复考虑旧变化。GitHub 的 squash merge、rebase merge 是平台操作，提交生成细节不同于本地命令。

Cherry-pick 是重放指定提交相对父提交的 patch，不引入其整条历史。例如 F1 添加函数 validate()，F2 在另一文件调用 validate()。只 cherry-pick F2 到没有 F1 的维护线，可能完全无文本冲突但编译失败。确认依赖时可用 `git show F2`、`git log M1..F2`、旧版测试；必要时 backport 一个与旧接口兼容的等价修复，而非盲目将全部开发历史合入。公共维护线上可用 `git cherry-pick -x <真实提交ID>` 保留来源关联（发生冲突时人工确保来源信息存在）；若补丁已存在导致 empty，不要随意重复应用。普通 cherry-pick 失败可解决冲突后 --continue 或 --abort；移植 merge commit 必须明确 -m 主线 parent，不能猜。

三点 diff `git diff origin/main...HEAD` 展示共同祖先到 HEAD 的差异（通常用于 PR 审查）；两点 diff `git diff origin/main..HEAD` 比两个末端 tree，不是提交集合。它们都不能替代在最新合并候选上执行测试。

### 3.5 Revert 与 Reset：为什么回退合并后，再合一次可能没效果？

```text
C2---M1---M---R     main
  \       /
   F1---F2          feature
```

M.parent1=M1，M.parent2=F2，M 引入功能。先用 `git show -s --format=%P M` 查真实父序，再 `git revert -m 1 M` 生成 R，将 M 相对 M1 的变更反向应用。若 R 紧接 M 且没有冲突，工作树回到 M1 内容；但 M 和 F2 仍是 R 的祖先。再执行 merge feature（feature 仍=F2），Git 判定已经包含该历史，不会重新引入功能。若 feature 新增 F3，只会尝试整合 M 之后该侧新增变化；被 revert 的旧代码不会自动整体恢复。需要恢复时，测试后 revert R 或形成真正的新变更。-m 2 会反转相对 F2 的变化，含义完全不同。

`git reset --soft <id>` 在普通附着分支状态移动当前 ref、保留 index/工作区；`--mixed` 还更新 index；`--hard` 还更新工作区，可能丢弃未提交工作。reset 适合本地有意整理历史，不是公开发布故障恢复方案。Revert 保留历史，也不撤销已执行的 SQL、支付或发出的消息。

**实验 B：对同一分叉分别验证 merge/squash/rebase/cherry-pick 与 merge revert。**

```bash
# LAB B
(
set -eu
export GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null
lab=$(mktemp -d); cd "$lab"
git init -q -b main
git config user.name Lab; git config user.email lab@example.invalid
printf 'base\n' > base.txt; git add .; git commit -qm Base
BASE=$(git rev-parse HEAD)
git switch -qc feature
printf 'one\n' > f1.txt; git add .; git commit -qm F1
printf 'two\n' > f2.txt; git add .; git commit -qm F2
F2=$(git rev-parse HEAD)
git switch -q main
printf 'main\n' > main.txt; git add .; git commit -qm M1
M1=$(git rev-parse HEAD)
git switch -qc merge-case
if git merge --ff-only feature; then exit 1; fi
git merge -q --no-ff -m Merge feature
M=$(git rev-parse HEAD)
test "$(git rev-parse HEAD^1)" = "$M1"
test "$(git rev-parse HEAD^2)" = "$F2"
git revert -m 1 --no-edit "$M"
R=$(git rev-parse HEAD)
test "$(git rev-parse HEAD^{tree})" = "$(git rev-parse "$M1^{tree}")"
git merge feature
test "$(git rev-parse HEAD)" = "$R"
git revert --no-edit "$R"
test -f f1.txt
test -f f2.txt
git switch -qc squash-case "$M1"
git merge --squash feature
test "$(git rev-parse HEAD)" = "$M1"
git commit -qm Squash
test "$(git rev-parse HEAD^)" = "$M1"
if git merge-base --is-ancestor "$F2" HEAD; then exit 1; fi
git switch -qc rebase-case feature
git rebase main
test "$(git rev-parse HEAD~2)" = "$M1"
test "$(git rev-parse HEAD)" != "$F2"
if git merge-base --is-ancestor "$F2" HEAD; then exit 1; fi
git switch -qc pick-case "$M1"
git cherry-pick -x "$F2"
test -f f2.txt
test ! -f f1.txt
test "$(git rev-parse HEAD^)" = "$M1"
# main 和 feature 没被上面的比较实验移动
test "$(git rev-parse main)" = "$M1"
test "$(git rev-parse feature)" = "$F2"
# 同行冲突：base/ours/theirs 的 index stages
git switch -qc conflict-a "$BASE"
printf '110\n' > base.txt; git add .; git commit -qm A
git switch -qc conflict-b "$BASE"
printf '120\n' > base.txt; git add .; git commit -qm B
git switch -q conflict-a
if git merge conflict-b; then exit 1; fi
test "$(git show :1:base.txt)" = base
test "$(git show :2:base.txt)" = 110
test "$(git show :3:base.txt)" = 120
git merge --abort
test "$(cat base.txt)" = 110
echo "LAB B PASS: $lab"
)
```

预期：ff-only 与冲突 merge 按预期失败，其余断言通过；revert merge 后再次 merge 告知已经最新；squash 不动 HEAD，直到 commit；cherry-pick 只有 f2.txt，没有 f1.txt；abort 后 base.txt 回到 110。

## 4. Git Flow：让下一版开发不干扰这一版稳定化

Git Flow 是一套引用移动和代码传播约定，不是 Git 内置分支类型。Vincent Driessen 的经典模型中 main（原文 master）用于正式版本，develop 是下一版的集成线。原作者在 2020 年更新中也指出，持续交付类应用往往适合更简单的流程。

### 4.1 分支起点、合并目标、退出条件

| 分支 | 从哪里创建 | 合到哪里 | 生命周期 |
| --- | --- | --- | --- |
| main | 初始化/发布历史 | 接收 release、hotfix | 长期 |
| develop | 初次从 main 分出 | 接收 feature、发行修复与 hotfix 回流 | 长期 |
| feature/* | develop 的某个已知提交 | develop；未完成的功能继续短步集成或舍弃 | 临时 |
| release/2.4 | develop 上具备 2.4 目标功能的提交 | main 发版并打 tag；将发行修复回 develop | 稳定化期间临时 |
| hotfix/2.3.1 | 当前发布基线（main 若确为该版本，否则实际 tag/对应支持线） | 相应发布线及后续需要修复的版本 | 临时 |
| support/2.3 | 实际 2.3 发布 tag 或已有该系列补丁 tip | 本系列补丁；修复按需要跨线传播 | 按支持期限；是额外维护政策，不是经典临时 release |

**什么时候创建 release？** 不是收到需求就从 main 建空白分支，也不是每次发布都从任意最新 develop 创建。假设 2.4 由功能 A、B 组成；develop 已包含 A/B，下一版 C 尚未合入。就在这个 D2 提交切 release/2.4。之后 2.5 功能才进入 develop。若 C 已混进 develop 并且还未做好隔离，切分支不会自动移除 C。要找到满足范围的可信基线或先完成兼容/显式去除变更并重测。不要凭分支命名认定源码范围。

### 4.2 Scenario：2.4 认证进行中，2.5 继续开发，2.3 突发缺陷

虚构桌面产品：生产 2.3.0=P，配置超时 timeout=0（bug），develop 已完成 A、B。以下所有提交互改独立文件，避免用未解释的文本冲突掩盖核心路径。

```text
P(v2.3.0)---D1(A)---D2(B)---D3(C:2.5)  develop
  main=P            \
                     R1(2.4稳定化)     release/2.4
```

认证 5 个工作日；不允许 C 进入 2.4。第 2 天生产发现 timeout=0 导致请求立即失败。按经典 Git Flow 先从 P 建 hotfix，改 timeout=30 成 H。随后第 1 次正式版本合并记为 M1：

| 步骤 | 命令意图（符号 ID 用真实 ID 替换） | 变化与检查 |
| --- | --- | --- |
| 1 | 从 develop 的 D2 建 release/2.4 | release=D2，main=P，develop 此刻=D2；做版本稳定化 R1，develop 后续增加 D3 |
| 2 | `git switch -c hotfix/2.3.1 v2.3.0`，修复并测试 | H.parent=P；A/B/C 都不在 hotfix 的历史中 |
| 3 | 切 main，`git merge --no-ff hotfix/2.3.1` | M1.parents=(P,H)，main=M1；构建验收后 tag v2.3.1=M1 |
| 4 | 切 release/2.4，merge hotfix | R2.parents=(R1,H)，2.4 拥有 timeout=30，并无 C |
| 5 | 认证完成，main merge release/2.4 | M2.parents=(M1,R2)，tag v2.4.0=M2，源码有 A/B、修复、稳定化，无 C |
| 6 | develop merge release/2.4 | D4.parents=(D3,R2)，源码有 A/B/C、稳定化修复与 hotfix |
| 7 | 确认所有目标线测试、标签、版本回流，删除临时 release/hotfix | ref 删除；M2/D4 及历史 tag 仍保留提交 |

经典 Git Flow 对 hotfix 回流的特殊规定：若有活跃 release，优先把 hotfix 合入该 release，最终通过 release 回 develop；若 develop 正在依赖该修复，可以提前同步。没有活跃 release 时直接回 develop。关键是不丢修复且不把未完成 2.5 引入 2.3/2.4。若中途 release 取消，必须单独保证 develop 收到 H，否则「最终会回流」的假设失效。

**为什么不整个 merge main 到旧 support/2.3？** main 到 M2 后含 A/B 的 2.4 功能；合并会把这些新开发纳入 2.3，不是一条补丁。正确做法是保持旧支持线从 v2.3.1 出发，按缺陷逐个 backport 并测试。

**如果 2.3.1 已经被发布，而生产实际上还跑 2.3.0？** main/head 不再等于 deployed commit，先读取发布清单中的源码 ID/制品 digest。若 2.3.1 已含目标补丁且可安全升级，直接部署经过验证的原制品；如果客户只能使用其旧定制基线，则从实际受支持 tag/维护线切补丁，使用新的唯一版本标识并进行跨线传播，不可把 main 退回旧 tag 或把 2.3.0 标签移动。

### 4.3 实验 C：真实运行整个 Git Flow

```bash
# LAB C
(
set -eu
export GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null
lab=$(mktemp -d); cd "$lab"
git init -q -b main
git config user.name Lab; git config user.email lab@example.invalid
put() { printf '%s\n' "$2" > "$1"; git add "$1"; git commit -qm "$3"; }
put timeout.txt 0 P
git tag -a v2.3.0 -m '2.3.0'
git switch -qc develop
git switch -qc feature/A
put A.txt enabled D1
git switch -q develop
git merge -q --no-ff -m 'merge A' feature/A
git switch -qc feature/B
put B.txt enabled D2
git switch -q develop
git merge -q --no-ff -m 'merge B' feature/B
git switch -qc release/2.4
put release-notes.txt stable R1
git switch -q develop
put C.txt enabled D3
git switch -qc hotfix/2.3.1 v2.3.0
put timeout.txt 30 H
H=$(git rev-parse HEAD)
test ! -f A.txt
test ! -f C.txt
git switch -q main
git merge -q --no-ff -m M1 hotfix/2.3.1
git tag -a v2.3.1 -m '2.3.1'
test "$(cat timeout.txt)" = 30
test ! -f A.txt
git switch -q release/2.4
git merge -q --no-ff -m R2 hotfix/2.3.1
test -f A.txt
test -f B.txt
test ! -f C.txt
test "$(cat timeout.txt)" = 30
git switch -q main
git merge -q --no-ff -m M2 release/2.4
git tag -a v2.4.0 -m '2.4.0'
test -f A.txt
test -f B.txt
test ! -f C.txt
git merge-base --is-ancestor "$H" main
git switch -q develop
git merge -q --no-ff -m D4 release/2.4
test -f C.txt
test "$(cat timeout.txt)" = 30
git merge-base --is-ancestor "$H" develop
git branch -d feature/A feature/B release/2.4 hotfix/2.3.1
git switch -qc support/2.3 v2.3.1
test ! -f A.txt
test "$(cat timeout.txt)" = 30
git log --graph --oneline --all
echo "LAB C PASS: $lab"
)
```

图的 D1/D2 代表集成后的 tip，实验中为了演示 feature 合并保留了各自的额外 merge 节点；不影响 release 切点、验证和传播结论。release 中如果版本号 2.4 与 develop 的 2.5 同行冲突，合入 develop 应保留下一版版本号且采用修复内容，不能全文件盲选 theirs 或 ours。实验采用独立文件避免该额外冲突。

## 5. Trunk-based Development：集成频率才是本质

### 5.1 同一主干、短时隔离和及时验证

TBD 的 trunk（通常 main）是所有开发者频繁集成的共享基线。可受控直提，也可用短生命周期分支/PR，持续合入可验证的小变更；两三个小时还是一天并非 Git 保证，而是团队反馈目标。与 Git Flow 的关键差异不是是否使用 PR 或 release，而是没有另一个长期开发集成线长期隔离待发布工作。

设 Alice 从 C1 创建分支开发 20 天，每天 fetch/rebase main，却从不将自己的新代码合回。期间 Bob 的 20 个提交已进入 trunk，Alice 总能看到 Bob 的变化，Bob 却一直不能验证与 Alice 的组合。这只是单向同步，不是持续集成。合并债务（Merge Debt）来自隔离时累积的接口、数据、业务假设分歧；文本无冲突也可能有语义冲突。

将“开发两个月的计费重构”拆成四个可验证提交：

| 提交 | 实际改动 | 主干用户行为与验收 |
| --- | --- | --- |
| T1 | 提取 Billing 接口，旧实现保持价格 100 | 所有用户仍为 100；原测试通过 |
| T2 | 加新实现，默认不开启，独立测试 | 生产仍调用旧实现；测试分别验证 100 和新规则 90 |
| T3 | 先为选定租户路由新实现，记录实际选择 | 同一请求只计算一次所选策略；可关闭 |
| T4 | 全量验收后移除旧实现和临时开关 | 价格 90 为新规则；删除旧测试分支并更新契约 |

每个提交可合入共享主干，避免两个月才首次组合。若重构纯粹不改行为，就不必生造开关。若 T2 增加不兼容数据库列删除，即使 flag=false 也不能安全部署：启动或旧路径可能访问已删除列。必须先加兼容结构再迁移，见[数据库迁移、Expand-and-Contract 与向后兼容](../02-持续交付与部署/03-数据库迁移、Expand-and-Contract与向后兼容.md)。

持续集成（CI）要求合并后的真实组合反馈；持续交付（Continuous Delivery）保持经过质量门禁的制品可部署，生产发布可人工决定；持续部署（Continuous Deployment）在条件满足时自动部署，仍可用开关决定用户是否看到能力。main 可发布是需要保持的工程状态，不是 Git 属性，也不代表每个 commit 一定已上线。主干坏了，停止合入会扩大故障的变化、优先修复或撤销可定位的提交；别让所有人从一个长期坏基线继续开发。

### 5.2 Scenario：TBD 中是否需要 release 分支？从 main 还是 tag？

对 SaaS，每个验证通过的候选可独立交付，直接从 trunk 提交或 tag 构建通常不必建 release 分支。对需要 10 天认证且不能混入后续新功能的桌面产品，可在 trunk 上已满足发布范围的 T2 切短期 release/2.0。命名不改变 Git 行为。

```text
T1---T2---T3(新功能)---T4(Fix)    main
      \
       R1---R2(Fix')              release/2.0
```

T2 已发布为 v2.0.0，线上发现 bug：
- 若 trunk 仍可复现缺陷，先在 trunk 写回归测试和修复 T4，验证 trunk，再切已有 release/2.0 的 tip R1，`git cherry-pick -x T4` 得 R2。T3 不被带入；R2 不是 T4（父提交不同），需要在旧版重新跑测试，再打 v2.0.1。
- 若当时没有 release 分支，可以在需要第一个补丁时从 v2.0.0 创建 support/2.0，执行相同的回补。这不是从现在的 main 切分支；后者已经有 T3。
- 如果 bug 在 trunk 已因新实现消失，T4 可能根本不存在，或者与旧 API 不兼容；用旧版可执行的独立修复和回归测试，记录对应缺陷及 trunk 已修复证据。紧急必须旧版先修时，也要立即验证 trunk 是否受影响并传播等价修复，而不是等到发布分支删除。
- TBD 常用的 trunk-first 修复规则与经典 Git Flow 的发行线回流不同；别不加选择地将整条 release 合回 trunk，否则旧版本号或特定客户配置可能被引入。这是流程设计而不是 Git 命令限制。

**实验 D：验证从历史标签创建维护线、trunk-first 回补且不引入新功能。**

```bash
# LAB D
(
set -eu
export GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null
lab=$(mktemp -d); cd "$lab"
git init -q -b main
git config user.name Lab; git config user.email lab@example.invalid
printf '0\n' > timeout.txt; git add .; git commit -qm T1
printf '2.0\n' > version.txt; git add .; git commit -qm T2
git tag -a v2.0.0 -m '2.0.0'
printf 'next feature\n' > next.txt; git add .; git commit -qm T3
printf '30\n' > timeout.txt; git add .; git commit -qm T4
T4=$(git rev-parse HEAD)
git switch -qc support/2.0 v2.0.0
git cherry-pick -x "$T4"
test "$(cat timeout.txt)" = 30
test ! -f next.txt
test "$(git rev-parse HEAD)" != "$T4"
if git merge-base --is-ancestor "$T4" HEAD; then exit 1; fi
git tag -a v2.0.1 -m '2.0.1'
test "$(git show v2.0.0:timeout.txt)" = 0
test "$(git show v2.0.1:timeout.txt)" = 30
test "$(git show main:next.txt)" = 'next feature'
echo "LAB D PASS: $lab"
)
```

要维护两个旧版本时，假设 support/1.9 与 support/2.0 都受同一缺陷影响，则至少有 trunk 验证、1.9 回补验证、2.0 回补验证三组独立候选；一次 trunk 绿灯不代表旧线绿灯。需要记录每条线的支持截止日、补丁 SHA、回归结果与发行 tag。旧版无活动用户且已过支持期时，不必永久承担该成本。

### 5.3 与 GitHub Flow、环境分支的区别

GitHub Flow 常以 main + topic PR + 审查检查 + 合并 + 交付为常规路径，可以与 TBD 的短分支原则结合；如果 PR 分支长期隔离数周，就只有流程外形而没有 TBD 的集成频率。主干策略与仓库托管平台不是同一概念。

反例：dev、test、prod 三个长期代码分支分别 cherry-pick 修复。test 的 commit S 包含功能 X 和修复 H，prod 只包含 X；将 test 部署成功称作 prod 已验证，这一推论错误，因为两个环境的源码 tree 不同。更可追踪的模型是从一个确定 commit 构建同一制品，测试通过的 digest 晋级到 prod，环境差异用配置与部署记录表达。需要独立源码线的客户定制属于版本支持问题，不是每个环境都必须一条分支。

## 6. PR、CI 与合并竞态：两次绿灯为何不能推出第三次绿灯

### 6.1 具体代码推演

初始 main=C0，api.py 定义 get_price() 和 price_v2()，client.py 返回常量 100，旧接口没有调用者。PR A 删除 get_price()；PR B 在另一文件添加 get_price() 调用。各自在 C0 基线上测试都通过，merge A 与 B 没有文本冲突：

| 候选 | api.py 有 get_price | client 是否调用它 | 结果 |
| --- | --- | --- | --- |
| C0 | 有 | 否 | pass |
| C0+A | 无 | 否 | pass |
| C0+B | 有 | 是 | pass |
| C0+A+B | 无 | 是 | ImportError，fail |

**实验 E：验证合并无冲突但集成候选运行失败。** 需 Python 3，仅本地命令，无第三方依赖。

```bash
# LAB E
(
set -eu
export GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null
export PYTHONDONTWRITEBYTECODE=1
lab=$(mktemp -d); cd "$lab"
git init -q -b main
git config user.name Lab; git config user.email lab@example.invalid
printf 'def get_price():\n    return 100\ndef price_v2():\n    return 100\n' > api.py
printf 'def total():\n    return 100\n' > client.py
printf 'from client import total\nassert total() == 100\n' > test.py
git add .; git commit -qm C0
git switch -qc pr-a
printf 'def price_v2():\n    return 100\n' > api.py
git add .; git commit -qm A
python3 test.py
git switch -qc pr-b main
printf 'from api import get_price\ndef total():\n    return get_price()\n' > client.py
git add .; git commit -qm B
python3 test.py
git switch -q main
git merge -q --ff-only pr-a
git switch -qc candidate
git merge -q --no-ff -m 'candidate A+B' pr-b
if python3 test.py; then exit 1; fi
# 在最新基线上修正调用，再验证
printf 'from api import price_v2\ndef total():\n    return price_v2()\n' > client.py
git add .; git commit -qm 'fix candidate'
python3 test.py
echo "LAB E PASS: $lab"
)
```

实验中候选仅用于演示，不把红色提交合入 main。真实流程应让 B 在最新基线上改调用，重新审查并生成新候选。

### 6.2 Strict up-to-date 与 Merge Queue

时间线：09:00 main=C0，A/B 各自绿；09:03 main 接收 A；09:04 B 的旧绿灯仍对应 C0+B；09:05 若系统仅检查旧结果便允许 B 合入，主干出现上表失败。

一种做法是要求 PR 基于最新目标分支、通过必需检查才可合并，并在实际更新目标引用时再次确保候选对应的基线未变。多人并发时，反复更新基线可能造成重复构建与等待。合并队列（Merge Queue）则由平台形成暂时的候选状态，再按检查结果推进。

```text
main=C0
queue=[A,B]
candidate 1 = C0 + A       -> 检查成功
candidate 2 = C0 + A + B   -> 检查失败
main 可接收 A；B 退出队列并修复；不把失败组合发布。
```

若 A 失败/退出队列，包含 A 的后续候选不再代表有效基线，队列需要重算。GitHub Merge Queue 属于平台能力（受仓库所属组织、方案、规则设置限制）；GitHub 创建临时分支，触发 merge_group，实际合入方式可配置。队列能协调候选顺序，不证明测试未覆盖的性质。

示例（仅事件配置片段，未在 GitHub 执行或创建工作流）：

```yaml
on:
  pull_request:
  merge_group:
    types: [checks_requested]
```

若必需检查只订阅 pull_request，加入队列时新候选不会因此获得同一检查结果，队列将等待、超时或拒绝；CI 必须对候选 SHA 报告状态，而不能报告 PR 的旧 head SHA。两种事件使用同一必要检查名称并校验实际 checkout 的候选。第三方 CI 也需监听正确的队列事件/临时分支。

### 6.3 分支保护落到什么具体条件？

对 main，约定禁止普通直接 push/force push/删除，所有变更经 PR；至少一个合适审查者，重要模块按 CODEOWNERS 规则要求审查，最新 diff 变化会使相应批准失效或要求最近一次可审查推送被批准（按平台配置），必需检查与最新组合匹配。紧急绕过仅限定人员、范围，记录原因并补做验证。职责不同：作者是 PR Owner，负责描述问题、变更、兼容性与失败恢复；审查者核查实际逻辑与边界。Code Owner 并不保证读懂所有行为。

例：PR 09:00 Ready，09:10 CI 完成，次日 11:00 才首次审查；若团队 Review SLA 为工作时段 4 小时首次响应，这已超目标（假定两天都是 09–17 工作日）。SLA 不是“4 小时内必须批准”；难以决定的修改记录阻塞原因。不要为满足指标跳过测试或快速点 Approve。

安全反例：来自 fork 的 PR 改动 CI 脚本，把生产 Token 输出到日志。即使需要运行该 PR 的编译和测试，也不应让不可信代码获得生产密钥、可写发布权限。对 PR 使用最小权限、隔离运行器，部署阶段只消费经过审核的可信制品/提交。GitHub 特权触发器尤其不可随意 checkout 后执行未审查的 PR 代码。详细检查种类见[质量门禁](02-Build、Lint、Test、Scan与质量门禁.md)，凭据隔离见[CI/CD 身份认证与权限隔离](../05-DevSecOps与供应链安全/04-CICD身份认证、短期凭证与权限隔离.md)。

## 7. Feature Flag：让未发布功能能随主干集成

本节只讨论分支策略所需的开关行为；灰度与部署控制的完整方案见[Rolling、Blue-Green、Canary 与 Feature Flag](../02-持续交付与部署/02-Rolling、Blue-Green、Canary与Feature-Flag.md)。

设请求处理时读取一份开关快照：release_discount=false，用户 U1 原价 100；若 flag=true 且 U1 属于允许租户，新逻辑返回 90。最小示例（最小 Python 函数，已验证三个输入输出，未连接实际开关服务）：

```python
def quote(tenant, enabled, allowed_tenants):
    use_new_price = enabled and tenant in allowed_tenants
    price = 90 if use_new_price else 100
    return {"price": price, "new_rule": use_new_price}

# tenant-a, True, {"tenant-a"} -> {"price": 90, "new_rule": True}
# tenant-b, True, {"tenant-a"} -> {"price": 100, "new_rule": False}
# tenant-a, False, {"tenant-a"} -> {"price": 100, "new_rule": False}
```

若 quote 的计算过程中分两次查询远程开关，第一次选择新算法，第二次生成旧算法的审计/收费记录，会产生 90 与 100 不一致。做法是在请求入口读取一致快照并传递必要上下文；跨实例更新有传播延迟（例如实例 X 已开启，Y 尚未开启），因此不能把开关服务当成分布式事务。新旧实例间协议/数据必须兼容；不能只隐藏前端按钮而让后端原本未开放的 API 接受请求。

| 类型 | 示例与关键语义 |
| --- | --- |
| Release | discount_v2 默认 false，完成全量后删除旧路径，非永久 |
| Experiment | 对稳定用户/租户 ID 分桶，如稳定哈希 mod 100 小于 10 进入实验组（不要用每次随机或进程不稳定 hash）；记录实际曝光 |
| Operational | search_expensive=false 可降级昂贵查询；故障恢复前演练默认值 |
| Permission | premium_report=true 仅控制套餐能力；真正的访问权限必须在服务端校验，不把 flag 当鉴权 |

外部开关服务失联时选择缓存还是安全默认值取决于实际语义：若新的收费路径仅对测试租户开放，过期或未知时默认旧路径并告警；若已完成数据迁移且旧路径不再兼容，则不能简单默认旧路径，需先设计应急目标。这是为什么删除旧路径与删除开关应协调完成。每个高风险 flag 的修改要求权限、审计、Owner、有效期与故障策略；控制面可直接改变线上行为，不能所有开发者默认有写权限。

假设三个二元 flag A=新价格、B=新税率、C=新发票格式，理论组合 2^3=8。如果新发票依赖新税率，C=true/B=false 的两组组合非法；测试合法组合及限制、默认值和变更中的混合实例。八个独立 flag 理论为 256 组合；用依赖约束、关键交互、生产组合及故障默认值选择测试，而不是只测全开全关。短期 release flag 留存越多，条件路径与状态空间越大。

## 8. 发版身份与可回退性：代码历史、制品和生产状态不同

具体时间线（假设摘要简写 d1/d2，非真实 hash）：

| 时刻 | main | tag | 测试/生产实际制品 | 用户能力 |
| --- | --- | --- | --- | --- |
| 10:00 | C1 | v1.0 -> C1 | prod=d1 | 旧价 |
| 11:00 | C2 | v1.1 -> C2 | staging=d2（C2 构建一次） | 测试租户新价 |
| 13:00 | C3 | v1.1 不变 | prod=d2（同一制品） | flag 关闭 |
| 13:10 | C3 | v1.1 不变 | prod=d2 | flag 开启 |
| 13:20 | C3 | v1.1 不变 | prod=d2 | 故障后 flag 关闭 |

13:00 的 main 包含 C3，不等于 prod 的 C2。重新 build C2 也可能因编译器/依赖不同得到不同制品，因此持久 release record 应包含 commit ID、tag、不可变制品摘要、配置版本、迁移版本及必要开关状态。部署验证必须使用实际晋级制品，不原地覆盖已有版本。具体制品库与构建见[制品版本、Artifact Repository 与可重复构建](04-制品版本、Artifact-Repository与可重复构建.md)。

若 13:10 后产生错误订单，关 flag 只影响后续执行。部署 d1 还要求 d1 能读已经由 d2 写入的数据格式；revert C2 的代码更不会撤销错误订单。先区分三种恢复目标：

| 目标 | 实际手段 | 条件/限制 |
| --- | --- | --- |
| 停止暴露新价格 | 关开关并验证生效 | 副作用确实被该开关控制 |
| 恢复程序运行版本 | 部署之前已验证 d1 | 数据和配置向后兼容，消息协议不破坏 |
| 恢复主干代码 | revert 或 forward fix，再发布新制品 | 保留历史；重新测试；外部副作用须业务补偿 |

数据库删去旧列后才发现 d1 必需该列，回退旧镜像不可能解决问题；需要预先采用 expand-and-contract 或独立数据修复，不是换分支就能回滚。详细发布验证见[自动回滚、发布验证与渐进式交付](../02-持续交付与部署/04-自动回滚、发布验证与渐进式交付.md)。

## 9. Monorepo：同一个提交并不意味着同一个部署

Monorepo 是多个模块共用一个 Git 历史；Polyrepo 是多个仓库拥有独立历史。一次原子 commit 可同时修改库和调用者，这是 Monorepo 的优势；在多个仓库中，需先发布兼容库版本，再更新消费者依赖。两者都可采用短分支。权限上能审查特定模块不代表天然限制整个仓库读取；若有强隔离需求，独立仓库可能更合适。

具体依赖图（箭头指“依赖于”）：

```text
orders ------> pricing -----> common
checkout ----> pricing
reporting ------------------> common
admin -------> auth
```

修改 common 时，仅按变更路径执行 common 测试漏掉 pricing、orders、checkout、reporting。影响检测（Impact Detection）从 common 沿反向依赖遍历传递消费者，结果集合为 {common, pricing, orders, checkout, reporting}。若改 pricing 只需 pricing/orders/checkout；若根构建脚本、依赖 lockfile 或代码生成器改变且无法可靠判断影响，扩大到所有模块。建议定期全量构建校验依赖图；构建缓存键纳入源码、传递依赖、工具链与相关配置，否则 common 变更后复用 orders 的旧产物可能掩盖失败。

假设 C5 同时改 pricing 与 orders，两个服务已从同一 C5 构建，但是 pricing 先部署，orders 还是旧版。如果 pricing 删除旧接口，生产旧 orders 仍失败，Git 的原子 commit 不等于跨服务部署原子性。需要兼容旧调用、按依赖顺序分步发布、记录每个服务 digest。更详细的 pipeline 缓存设计见[Pipeline as Code、并行执行、缓存与反馈速度](05-Pipeline-as-Code、并行执行、缓存与反馈速度.md)。

## 10. 从具体约束选分支策略，而不是从组织规模选

| 教学场景 | 推荐起点 | 为什么；错误选择的结果 |
| --- | --- | --- |
| SaaS 每日多次发布，生产只维护当前版，CI 8 分钟 | 主干短分支 + 受保护 PR、合并候选、必要开关 | 每次增加一条长期 develop 都需要另一轮同步/验证；产品未要求独立版本线 |
| 嵌入客户现场，1.9、2.0 同时支持 12 个月，2.1 认证 10 天 | 主干 + 真实历史 tag 维护线 + 必要短期 release；或已有 Git Flow 且稳定化分工明确时继续 | 从最新 trunk 回补 1.9 会带入未认证的新功能；至少三个受影响版本的测试成本必须预算 |
| 现有 Git Flow，平均 feature 存活 20 天、人工验收才合 | 先缩短反馈与审查、拆开兼容小步，再逐渐缩短 develop/release 生命周期 | 直接删除 develop，20 天分支改名 main-topic，隔离问题没有解决 |
| 大 Monorepo 每小时多个 PR，修改共享库影响许多消费者 | 主干短分支 + 影响分析 + 合并队列 | CI 仅按目录筛选会漏间接消费者；串行强制所有 PR 手工重测会造成排队 |
| 合规规定每季度审批并保留证据 | 保持小步集成，制品/标签/审批记录绑定；若认证期冻结候选，用临时 release | 审批和可追溯本身不要求 Git Flow；直接部署未审批制品即使分支叫 release 也违规 |

### 10.1 如何知道真的改善，而非只换分支名？

虚构测量口径：周一 09:00 第一次提交，周二 09:00 PR Ready，09:10 CI 完成，周三 09:00 开始 review，09:30 批准，10:00 合并。

| 指标 | 本例结果与含义 |
| --- | --- |
| Merge Lead Time（明确起点为首个 commit） | 49 小时；若从 PR Ready 算是 25 小时；统计口径不同不能混比 |
| Branch Age | branch 若周一 08:00 创建，合并前 50 小时；关注活跃分支的 p50/p95 和异常长分支 |
| Review SLA | Ready 至首次实际响应 24 小时，需按工作时段约定解释 |
| CI Duration / Queue Wait | 10 分钟 CI，不等于端到端 25 小时；批准后 30 分钟等待应查队列/重测日志 |
| Merge Conflict / Rework | 统计冲突频次和解决耗时；重工区分正常评审改进与合并后缺陷，不把冲突数当缺陷数 |
| Deployment Frequency / Change Failure Rate | 若一天部署 20 次、其中 2 次需回滚/修复（按定义计同一失败变更一次），失败率 10%；并看恢复用时与影响 |

案例数字只是演算，不是行业基准。此例先优化批量审查、PR 拆分和反馈时机，不是先把 10 分钟 CI 优化到 8 分钟。如果实际是候选组合或契约测试频繁失败，优先修复测试、依赖边界与队列配置。迁移后用同一口径对照 lead time、失败率、回补漏项与恢复时间，避免拿个人提交次数/PR 数排名。

## 11. 面试练习：逐层追问与推理

以下皆为学习练习题，不代表任何公司的官方真题。先画图、判断 ref/parent、再说工程选择。

### 题 1（概念→对象→命令→边界）：两个 tag 能指向同一 commit 吗？

**答：**能。轻量标签是不随普通 commit 移动的 ref，annotated 标签通过 tag object 指向提交。两个名字、一个 branch 也可共同指向同一个提交。用 cat-file -t 判断对象类型，用 rev-parse 'tag^{commit}' 比较被标记的提交。

**追问 1：**附注标签 v1.0 的 rev-parse 值与 main 的提交不同，是不是源码必然不同？不是，前者可能是 tag object ID；解引用后才比较 Commit ID。

**追问 2：**checkout v1.0 后 commit，标签会跟随吗？不会；HEAD detached 指向新提交，标签仍指历史对象。若要继续，建立维护 branch。若直接切走，先前 D 可能只在 reflog 中。

**追问 3：**为什么不能直接移动已发 tag 修错？分布式 clone、制品、签名和部署记录对旧名字各有绑定，移动破坏身份稳定性，且默认 push 不接受已有 tag 更新。正确发布新补丁版本。

### 题 2（推演→命令→恢复）：C1-C2-C3-C4-C5，v1.3=C3、v1.4=C4，从 C2 后插入 Fix

**答：**rebase C3–C5 到 Fix，parent 链为 Fix-C3'-C4'-C5'，topic 指向 C5'；原标签仍指 C3/C4。可用 rebase --onto newBase oldBase topic（替换真实 ID），tag 不动。C4 能达 C3，不能达 C5；只移动 topic 不会删除 C5 对象，但若没有其他 ref/reflog 等保留，可能最终回收。

**追问 1：**如果 C5 还被 origin/topic 指向？仍有远程跟踪 ref 保留；本地 GC 不应因 topic 重写立即丢它。

**追问 2：**如果只把 v1.3 删除，C3 会立即消失吗？不会，v1.4 指向 C4，而 C4.parent=C3。

**追问 3：**如果旧 topic 已 push 且同事在 C5 后做 B1？同事仍基于旧历史。未经协调的重写造成分叉，应在共享分支合并而非随意 rebase + 强推。实际修复正式发布历史用新 commit 和新 tag。

### 题 3（Git Flow→发布基线→维护）：生产 2.3，develop 含 2.4 A/B，release 从哪来？

**答：**经典 Git Flow 从 develop 中包含准确 2.4 范围的 D2 切 release/2.4，让 2.5 功能留在 develop。release 只接稳定化变更，验收后合 main、打 tag、回 develop。hotfix 从实际生产 2.3 tag/相应维护线开始，不从含 A/B 的 develop 开始；修复合到发布线，也进入活跃 release 后回 develop（或直接同步 develop）。

**追问 1：**为什么不从 main 切 release/2.4？main=P 只有 2.3，缺 A/B。除非 main 本来就是合格 trunk（不同分支模型），否则无法得到目标 release 内容。

**追问 2：**假如 release 已切但一个 2.4 必需功能尚未合入？它未自动出现在 release；明确审核后针对该功能整合、重跑认证，将新开发留在 develop，或者调整发行范围。不要整个 merge 带有 2.5 的 develop。

**追问 3：**main 已 2.4，客户仍运行 2.3.1？从 v2.3.1 或该支持线最新合格 tip 修实际版本，只回补必要变更，测试后创建新的 2.3.x tag。不要重置 main，更不能冒用已有标签。

### 题 4（API 行为→祖先关系→工程）：为什么 squash 后的 feature 不适合继续当开发主线？

**答：**squash 产生单父提交 S，原 F1/F2 不作为 S 的祖先；S 的 tree 可包括全部特性，不代表历史被合并。因此重复用旧分支可能再遇到旧提交的差异。新工作从更新后的 main 切短分支。相反 no-ff merge 保留 F2 为第二父，merge-base 能反映已集成历史。

**追问 1：**只 cherry-pick F2，为什么看起来成功但编译挂了？F2 可能调用 F1 添加的 API，patch 不负责补齐依赖。要复核前置提交和旧版测试。

**追问 2：**revert merge 后同一个 feature 再 merge 为何不回来？它已经在祖先集合，revert 只新增反向内容变更。需按父序选择正确 mainline，若恢复功能要撤销反转或添加新变更。不要 reset 公共历史。

### 题 5（集成→竞态→配置）：A/B 的 CI 都绿，怎样保证不会在一起破坏 main？

**答：**分别通过的是 C0+A、C0+B；A 先合后，应验证 C0+A+B。merge queue 依据目标最新基线与前序候选组合执行检查，在检查满足且候选有效时更新目标；也可使用严格 up-to-date 校验加最后的受保护更新。例中 A 删除 get_price、B 引用它，组合测试会 ImportError。没有文本冲突并不等于业务兼容。

**追问 1：**B 每天 rebase，是否就没有竞态？不是；从测试完成到合并前仍可能有 A 或其他变更。必须绑定候选与实际更新基线。

**追问 2：**GitHub 只监听 pull_request 却要求 merge queue，后果？merge_group 没有得到必需状态，队列无法正常推进；增加正确触发并报告候选 SHA，核对权限、检查名和超时。

**追问 3：**队列通过能保证业务正确？只能保证真实组合通过已运行测试，仍可能缺少回归场景。若历史候选绿而生产坏，先追查实际部署 SHA/digest 与测试覆盖，不只查分支名。

### 题 6（选型→参数变化→发布恢复）：TBD 要求每个功能一天完成吗？

**答：**不是；要求小而可验证的变更频繁进入共享基线。两月重构可先引入兼容接口、后加入隐藏实现、分租户迁移并清理。若认证 10 天、多版本支持，则按已验收 trunk commit 切稳定化分支，日常功能仍集成 trunk；优先 trunk 修复后逐线回补。不是为了显得简单而拒绝必需维护线。

**追问 1：**flag=false 能保证上线安全？仅能隔离受控制路径。若启动时删除旧字段，仍会破坏旧版。必须验证关闭、开启及新旧协议混用。

**追问 2：**生产用了新价格产生错误订单，git revert 能回滚全部吗？不能。先阻止后续影响，恢复兼容制品或修复，已执行订单另用可验证补偿；源码 revert 仅产生修复历史。

**追问 3：**Monorepo 里两个服务同 commit 发布是否一定原子？否，部署先后有混合状态，要保留兼容接口、追踪各服务实际制品并验证依赖链。

## 12. 扫雷自测（含答案）

| 自测 | 答案与理由 |
| --- | --- |
| 新建 feature 指向 C4 会复制一份历史吗？ | 不会。新建 ref，不复制对象；工作区切换是另外的动作。 |
| origin/main 与实际服务器 main 总相同吗？ | 不。跟踪引用反映最近一次相关 fetch/push 更新，服务器可能继续推进。 |
| main 是 feature 的祖先，ff-only merge 生成新 commit 吗？ | 不。仅快进 ref 到 feature tip；no-ff 才强制创建合并边界（存在新提交时）。 |
| 对 tag 做 -f 并 push main 会同时更新远端同名 tag 吗？ | 不。常规分支推送与 tag 不同；远端同名标签默认拒绝替换。正式 tag 不移动。 |
| C4 有 annotated tag，则旧 C5 一定不能 GC 吗？ | 错。C4 的 parent 向 C3，不向 C5；是否回收取决于 C5 的其他引用、reflog 与保留策略。 |
| Git Flow 的 release、hotfix 都是永久分支吗？ | 否，任务结束后删除，长期 support 是单独版本义务。 |
| release 切出后合入所有 develop 新功能以保持同步？ | 错，会打破发行范围。只接已批准的稳定化变更，修复及时传递。 |
| TBD 从不创建 release 分支，又不能使用 PR？ | 错，认证/旧版支持可切 release，短 PR 与频繁集成一致。 |
| 只改 shared module，只测自己？ | 错，反向传递依赖中的消费者可能失败；未知全局输入时扩大范围。 |
| 8 个相互独立二元开关仅有 8 种状态？ | 256；组合随数量指数增长，明确依赖/互斥并覆盖关键交互。 |
| 合并候选测试绿，可以跳过部署后验证吗？ | 不可。环境配置、数据、权限和实际制品可能不同；CI 绿仅代表对应候选检查通过。 |
| 采用 Git Flow 是否自动解决审计、审批？ | 否。Git refs 不提供完整发布证据，应有标签保护、制品 digest、候选检查、审批和部署记录。 |

速记：**先问 ref 指到哪，再问祖先集合和变更范围；先找实际生产版本，再选择修复传播方向；CI 验证真实组合，flag 控制开放，digest 标识运行制品，兼容性决定能否回退。**

## 13. 核验范围与一手资料

- [Git 官方：Git References](https://git-scm.com/book/en/v2/Git-Internals-Git-References)、[git-tag](https://git-scm.com/docs/git-tag)、[git-switch](https://git-scm.com/docs/git-switch)、[git-push](https://git-scm.com/docs/git-push)：对象/引用、标签、detached HEAD、同步规则。
- [git-merge](https://git-scm.com/docs/git-merge)、[git-rebase](https://git-scm.com/docs/git-rebase)、[git-cherry-pick](https://git-scm.com/docs/git-cherry-pick)、[git-revert](https://git-scm.com/docs/git-revert)：合并、重放、选择 parent 与反向变更。
- [git-reflog](https://git-scm.com/docs/git-reflog)、[git-gc](https://git-scm.com/docs/git-gc)：引用变更与对象保留。具体时间可配置，不承诺所有托管平台的保留周期。
- [Vincent Driessen：Git Flow 原始模型与 2020 年反思](https://nvie.com/posts/a-successful-git-branching-model/)；[Trunk Based Development：Branch for release](https://trunkbaseddevelopment.com/branch-for-release/)：不同的发布线和缺陷传播约定，不是 Git 强制规则。
- [GitHub：Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)、[About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches)：候选检查、触发事件和保护规则（平台功能核对截至 2026-12-22）。

验证说明：2026-12-22 在独立临时仓库使用 Git 2.56.1、Python 3.12.16，逐段执行实验 A–E，断言全部通过；包括预期的远端 tag 更新拒绝、ff-only 拒绝、同行 merge 冲突与 abort、合并候选 ImportError，以及修复后测试通过。Feature Flag 最小函数三个输入/输出也已运行验证。正文中的符号命令、签名、GC 真正清理、GitHub 保护/队列配置、生产部署及迁移均为机制推演或示例，未在真实远端或生产系统上执行。实验仅创建临时本地仓库，不使用任何真实密钥、网络或项目文件。
