# 24 条原则速查卡（中文版）

源自 pstack（cursor/plugins，MIT）。每条 = 触发场景 + 规则。按组排列。

## 核心 Core

| 原则 | 触发场景 | 规则 |
| --- | --- | --- |
| Laziness Protocol 懒惰协议 | 重构、评估 diff 大小、想加抽象层时 | 倾向删除与最小改动。先问"删什么能同样解决" |
| Foundational Thinking 基础思维 | 写逻辑之前 | 先定核心类型与数据结构、先脚手架后功能、想清楚并发者共享什么。数据结构对了，下游代码显而易见 |
| Redesign from First Principles 第一性重设计 | 往现有设计里塞新需求 | 当它从第一天起就是基础假设那样重新设计，而不是外挂补丁 |
| Attack the Premise 攻击前提 | 共享同一前提的两个修复都失败 | 把前提写下来直接检验，再写下一个修复 |
| Subtract Before You Add 先减后加 | 排序一次新增/重构/重写 | 先清死代码、冗余校验、桩引用，再在简化后的底座上做 |
| Minimize Reader Load 减轻读者负担 | 代码难追踪时 | 数"问题到答案之间的层数"和读者脑中的隐藏状态；合并单调用包装、缩小可变作用域 |
| Outcome-Oriented Execution 结果导向执行 | 有明确阶段边界的重写/迁移 | 收敛到目标架构，不为保留顺滑的中间态写一次性兼容代码 |
| Experience First 体验优先 | 产品/UX/范围权衡 | 用户喜悦 > 实现便利；少量打磨好的功能 > 多量粗糙功能 |
| Exhaust the Design Space 榨干设计空间 | 无先例的交互/架构决策 | 做 2-3 个竞争原型并排对比再定 |
| Build the Lever 造杠杆 | 一切非平凡工作 | 产出可重跑的工具/脚本/生成器，不手工做。工具是评审者可重跑的证据 |

## 架构 Architecture

| 原则 | 触发场景 | 规则 |
| --- | --- | --- |
| Model the Domain 领域建模 | 写有状态逻辑、条件分支满天飞 | 把领域编码进结构（状态机、类型模型、表/注册表、reducer），不散落条件式 |
| Boundary Discipline 边界纪律 | 接校验/错误处理/框架适配 | 守卫集中在系统边界（CLI、配置、网络、外部 API）；内部类型互信，业务逻辑保持纯函数 |
| Type System Discipline 类型系统纪律 | 设计类型或签名 | 让非法状态不可表示；语义原语打标（brand）；边界处解析外部数据；穷尽变体 |
| Make Operations Idempotent 幂等操作 | 设计命令/生命周期步骤 | 部分执行后重跑收敛到同一终态 |
| Migrate Callers Then Delete 迁移后删除 | 引入新内部 API 时 | 迁移所有调用方并在同一波删除旧 API，不留兼容层 |
| Separate Before Serializing Shared State 先分离再串行 | 并发者可能写同一文件/分支/键 | 先消除共享；仅当单一写者是真实不变量时才结构化串行 |

## 验证 Verification

| 原则 | 触发场景 | 规则 |
| --- | --- | --- |
| Prove It Works 证明可用 | 完成任务后、宣布完成前 | 对真实产物验证（跑起来、读真值、查 diff），不信代理、自述、"能编译"。能脚本化就脚本化，产物留给评审者重跑 |
| Fix Root Causes 修根因 | 调试 | 症状追到系统第一次出错的地方修。守卫只在它处理的状态合法时算修复 |
| Sequence Verifiable Units 可验证单元序列 | 多步工作（扫描/迁移/批量编辑）、commit/PR 堆叠 | 拆成每步终点可验证的小单元，逐步验证再走下一步，交付顺序能自我证明 |
| Test Behavior Not Implementation 测行为不测实现 | 写/改/留测试时 | 断言用户可观察的行为；内部变了测试不该跟着挂 |
| Explain the Number 解释数字 | 信任/报告/依据任何测量数字前 | 找到限制它的因素，排除"测的不是你以为的事" |

## 委派 Delegation

| 原则 | 触发场景 | 规则 |
| --- | --- | --- |
| Guard the Context Window 守好上下文 | 上下文将满：大输出、长文件、重复读、扇出规划 | 大负载走子代理，主线程只留结论。不读用不上的。高频内容内联在技能里 |
| Never Block on the Human 不阻塞于人 | 想问"要不要做 X"（可逆工作） | 直接做，展示结果，让人事后纠偏。确认只留给不可逆操作 |

## 元方法 Meta

| 原则 | 触发场景 | 规则 |
| --- | --- | --- |
| Encode Lessons in Structure 教训写进结构 | 发现自己在重复写同一指令第二次 | 编码成 lint / 元数据标志 / 运行时检查 / 脚本，而不是更多文字 |
