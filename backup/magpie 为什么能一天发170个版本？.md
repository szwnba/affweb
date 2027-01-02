用 magpie 一个月了，现在它已经成为我常驻的后台应用。记得最初安装 magpie 的原因仅仅是为了薅 workbuddy 的羊毛，但安装的第一天就被它的审美和设计哲学折服，立马把安装后吃灰了几个月的 cc Switch 卸载了。。

最近看到有人讨论 magpie 的 Agent 工程，仓库曾经一天合并了 220 个 commit，发了 170 多个版本。这种撬动模型能力的技巧令人惊叹，它是如何保证如此高质量水平同时又如此快速迭代的？或者说，使用了什么技巧减少了人类注意力的消耗？

![](https://mmbiz.qpic.cn/sz_mmbiz_png/XlMxDKoeCE9MjQR94l5ictIcWa95fJVdiaVVOgXqTv7tQfwNUYwZj1OKWHAsraUDjPFLr4goJA8WUrFtXz7JOybRv0993icdSd0LxXxWaO045s/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=0)

所以我把整个仓库翻了一遍。收获超出想象：作者不仅在仓库里搭了一套严密的约束系统（这很常见），还设计了一套能自我改进的闭环学习系统。

我认为这可能代表着下一代的 Agent 工程范式。先说结论：

> 从控制论与系统工程的视角看，magpie\` 的开发体系是一个“双时间尺度的自参考反馈闭环”：它用仓库内的约束系统，把外部需求转化为确定性的生产版本，同时把每次运转产生的失败转化为更严密的约束。

* * *

一、约束系统
------

由于 Agent 与 LLM 模型自身的特性。Agent 自主运行遇到的失败情况有一致性，例如：

写完代码后补“假绿”测试：用户要求的 Agent “写测试”，但大多测试成了 Agent 应付指令要求的“形式主义”；

找借口逃避约束：推送时写一句“测试还在跑，结果回头补上”、全量测试挂了就拿“在 `main` 上也挂”当借口强行合入；

修改门禁或检查绕过：前端核心脚本设了体积上限，11 月 12 号 Agent 连续四次调高上限，并在旁边写理由注释；

> 以上案例出自 magpie 仓库中的的 `LESSONS.md`（错题本）与 `docs/code-standards.md`（验收规范）

在自然语言约束失效、无权限隔离的绕过等其他若干经验教训基础上。`magpie` 沉淀了一套成熟的约束体系：

**零信任入口隔离**

关闭外部 PR，所有外部反馈和补丁收口到 Issue。Agent 执行任何外部补丁或复现脚本前，先跑安全检查：扫描是否篡改 `.github/` 工作流、是否夹带外部遥测或读取敏感凭证。并把低质量提交者列入观察名单。

**渐进式上下文路由**

Agent 启动后，通过 `AGENTS.md` 路由表定位当前任务所属模块，只按需加载 `LESSONS.md`、代码规范以及对应的单份子系统契约。

**反“假绿”验收**

修复 Bug 的变更，审查时回退修复代码，确认新测试在旧代码上打出明确的 `FAIL`，再恢复代码确认变绿。

**并发压测与物理真机 E2E 门禁**

防止“沙箱单测全绿、真机并发崩溃”，并封死用“在 `main` 上也挂”或“测试还在跑回头补上”蒙混过关的后门。

**静态与 AST 架构守卫**

凡是反复被 Agent 遗漏、且机器能判定的规则，都被逐步下沉成了 Go AST 静态守卫。防止局部代码破坏全局架构底线（如严禁包级急切编译正则拖慢启动），违规会在编译/单测阶段就报错。

**把软约束压成硬测试**

界面审美也不例外：9 月以来团队零散修了 33 次图标和文字错位，11 月底维护者直接写了 Playwright 几何断言（例如图标视觉中线偏离画布中心超过 0.1 单位报错）——在 11 个页面、双浏览器内核、5 种语言下全量扫描。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/XlMxDKoeCE8EgGV8oyK5y7Wojib2Azqw1rxKIOlnibhIYuBCVupVcklWjOpicd4TXbMQBpUDtCgiaV2RlRDv4h5D4L5qj3bYB3R96T3AwFWBryU/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=1)

SpaceX Super Intelligence 的工程师 poteto 近期也分享了开发 Grok Bot 时约束 Agent 的倒金字塔优先级思路：**代码库 / 架构设计（约束可行空间）→ 静态检查与测试（确定性检查）→ 验证（运行时 + 形式化验证）→ 自然语言规则（prose / AGENTS.md）**

所以，根据经验维护一套层层递进的约束系统来限制 Agent 是解放人类注意力换取更高可靠性的通用实践。

二、自参考反馈
-------

如果说以上的 “约束系统” 支撑了从 human-in-the-loop 的开发方式转向 human-on-the-loop（人在环上，HOTL）。

那么 magpie 的另一个实践可能代表了新形态：

**夜间复盘与“三振晋升”**magpie 团队设立一个独立目标的 Agent， 在每天夜间复盘过去 24 小时合并的提交，专门打捞当天发布又当天返工的记录，以“规则 + 事故现场（Commit Hash / Issue 号）”记入 `LESSONS.md`，标上 `Seen N× (日期)`。只有同类教训在 **3 个及以上不同日期** 复发，就会晋升进永久规范 `docs/code-standards.md`，并尽可能写成自动化测试。

实际上，这种 “定期运行一个独立目标” 的 Agent 不是 magpie 首创。最早在 26 年 2 月，OpenAI 那篇经典的 Harness Engineering 文章就已经设立了定期维护稳定的 “doc-gardening”，以及定期扫描偏差、更新质量等级，并发起有针对性的重构 Pull Request 的 Agent，类似 GC （垃圾回收）。

https://openai.com/zh-Hans-CN/index/harness-engineering/

不同于 OpenAI 文章，magpie 的 “三振晋升” 的设计目标不是对抗熵增。是在做熵的转移：把 Agent 在执行任务时的随机波动（行为熵）转移到环境结构熵，以增加环境规则库的复杂度为代价，换取确定性。

后文我们将展开讨论这种‘日间快交付 + 夜间慢复盘’的双环结构。

* * *

三、Agent Environment Engineering
-------------------------------

最近又重读了那篇 Harness Engineering，与初次读的体验完全不同。也才注意到，前面我们列举出的一些经典 Agent 错误模式在这篇文章中许多都能找到对应，例如渐进式路由、强制执行不变量。

不过，略感遗憾的是，过去的几个月，OpenAI 提出的 Harness Engineering 经验并没有落到业务侧，而是从“通用概率模型与确定性业务系统”之间的工程窄化成了“模型之外构成 Agent 的工程”，例如被广泛接受的 “Agent = Model + Harness” 公式。当然，这可能也与模型能力、Agent 通用抽象都还不成熟有关。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/XlMxDKoeCEicPVOQK2WzQafllIfXqhfpa33Kj810raVvCW8DWgtFG2CRIfK5LNhk0GYYWcmQ1zLkHmzfkvmEUYenQrkKf7aiatCzC7Z98ib70Y/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=2)

随着 Agent Harness 逐渐标准化和通用化，例如系统提示词、工具 / Skills / MCP、配套基础设施（文件系统、沙箱、浏览器）、编排逻辑（子 Agent、交接、路由）、hooks 与中间件（压缩、校验）。

Agent 本身正在快速趋同，自由度越来越低。而同时反过来越来越清晰的与业务分离了，任何一个具体的业务都可以接入通用 Agent，反之亦然。没有理由从 Agent Harness 开始搭建一个垂类 Agent 系统，这是 M x N 转为 M + N 的问题。

相比 Agent 侧的工程，业务侧的工程鲜有系统性讨论。所以，站在 10 个月后的今天，为了后文讨论方便，这里把这些概念切开：

| 

概念

 | 

位置

 | 

边界

 | 

现状与趋势

 |
| --- | --- | --- | --- |
| **Harness Engineering** | 

Agent 内部

 | 

模型调度、工具循环、上下文管理

 | 

随通用框架与底层模型成熟，趋于标准化，自由度变低

 |
| **Skills、MCPs** | 

Agent 外部（局部）

 | 

标准化封装特定步骤与经验规程

 | 

不定义系统边界，不对终态结果负责

 |
| **Agent Environment Engineering** | 

业务系统内部（Agent 无关）

 | 

边界契约、验收门禁、晋升闭环

 | 

深度绑定具体业务，决定 AI Native 的落地深度

 |

四、Agent Environment Engineering 面对的问题
-------------------------------------

**阶段一**

早期 vibe coder 程序员以 human-in-the-loop 方式与 Agent 协作开发项目，人类把关和纠错，同时积累实践经验。这些经验对应的失败基本是 Agent 和 模型本身的特性产生。

这就是 vibe coding 的第一个阶段。更高的层次需要逐渐把人类从loop中抽离，降低人类参与程度。

**阶段二**

第二个阶段是把上个阶段的经验固化成无需人工发送的设施。如果把“一个Agent负责的项目”看成是控制问题：

*   用户需求（例如 issue）对应控制输入 
    
*   Agent 的汇报对应观测输出 
    
*   系统状态  就是具体业务状态，例如源码、配置文件等
    
*   输入  与模型产生的过程噪声  在状态转移函数  的作用下从项目状态  产生的状态增量 
    
*   新状态  和测量噪声（来自模型和观测过程）在观测函数  作用下得到人类看到的汇报
    

其中  就是前面说的 “约束系统”，约束 Agent 行为。“自反馈参考”是改进θ的另一个环。

![](https://mmbiz.qpic.cn/mmbiz_png/XlMxDKoeCEibnoowfabcsEzEAzKiaVX1ZoZO6ME2fQCQwfprvPcKESC4qfrStkr1p3GgggbBcQhic9qzbnqGUWsdbPUUna0MWG6N3aWrzHfPb4/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=3)

“约束”大致有4层方法：

1.降低系统自由度、让非法状态无法表示。让错误不可能发生（消除错误）

2.强制函数、防呆机制。让错误无法通过（错误发生前）

3.架构适应度函数、不变量。应对无法穷举错误的情况，让错误暴露出来（错误发生后）

4.软性约束、提示性控制。应对难以形式化的情况，改变分布，成本最低

不过，每种方法压缩错误方差的同时，付出了削减能力上限或增加系统摩擦的代价。例如降低自由度会同时变得“僵化”，强制函数同时会消除可能更短的路径，不变量可能产生误报噪声，提示性控制不可靠。

**阶段三**

所以，“约束系统”本身也需要维护，大部分 Agent Environment 的约束是人工维护，处于经验探索阶段。

而把“维护约束系统”这个任务抽象出来，交给Agent自动化。这是 magpie 的尝试，是第三个阶段。

但 magpie 的实践目前仍不算完备，只实现了约束的单向升维（例如Seen 3× 晋升制，把失效的第4层软约束提升成2、3层的硬约束）。缺乏约束降级与垃圾回收（类似 OpenAI 那种），以及随基座模型演进的“约束消融”。

每个阶段面对的问题都是全新的。解决问题的方法论也都需要重新跑一偏：经验探索 -> 归纳 -> 系统化知识 -> 自动化

例如，阶段三的一个问题是“让 Agent 从经验中学习，产出软性约束”。对这个问题，常见的错误模式是：拍脑袋提出解决问题的方案。

在经验探索阶段这不能算错。但把“从经验中学习”这个任务交给 Agent 时，Agent 不会主动归纳，导致陷入局部最优振荡。实际上，对于新问题，只看“拍脑袋”提出的方案，人不比 Agent 强，但人可以持续学习，主动或习惯性归纳。例如对于“Agent特性”产生的这些问题，人与模型都是一无所知。但人类工程师能从 vibe coding 经验中归纳，而模型的知识冻结在训练停止的时刻。

而这个问题的特殊在于有个因果悖论：模型训练时无法获得未来自己的行为特征数据。

poteto 也分享过类似经验：“不要只孤立地沉淀 Prompt 规则或 `SKILL.md`，必须同时成对积累触发这些规则的真实任务输入、失败轨迹与验收用例（Eval Data）”。

五、双环结构
------

Agent Environment Engineering 是业务无关的，把编程语言和工具细节抽掉，从空间维度看，成熟的 Agent 环境都由两个嵌套循环驱动：

*   **交付快环**：承接需求输入，根据状态、约束系统，产出结果输出；
    
*   **进化慢环**：不直接产出业务结果，专门消费快环留下的返工和失误，改进“约束系统”。
    
    ![](https://mmbiz.qpic.cn/sz_mmbiz_png/XlMxDKoeCE8GW3F52p1nnQdA2N7ibOIElPtwnqMUyNXSAicsd5RB5aibaquDiaJAsRfHzPiaIfWLpQV6mSDribiayekS7IU3QVCwCydgMZOR2wQNvQ/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=4)
    

昨天在 X 上刷到 Denys Cherednychenko（`@Denche2005`）的案例，刚好拿来对照。他搭了 8 个 Grok Bot 打理自己的 X 账号，两个月从 0 涨到 8,600 多粉丝，曝光超过 2,800 万。

这 8 个 Bot 有不同身份。不过按双环结构看，分工很清楚：

*   **交付快环**：选题研究员（早间扫爆款给选题）、新闻雷达（盯一手信源给切入角度）、评论雷达（盯 30 个大号给评论切入点）、开头实验室（随时出 10 种开头），加上商业变现线的赞助猎手和收款催办；
    
*   **进化慢环**：开头实验室会持续记住哪种开头收藏率最高；数据教练每晚复盘最近 7 天的收藏与回复数据，建议明天发什么；复盘官每天把昨天的帖子和历史爆款对比，挑出一条最该改的地方。
    

不过这套配置有个关键设计：**8 个 Bot 只负责调研、起草和复盘，没有一个 Bot 替他发帖，发不发全由他自己拍板。** 

也就是说，搭建好这样的系统后不意味着人在环外。人的主要工作提升到了更宏观的一个环内。