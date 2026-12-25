先说好，这篇文章不是广告，不是广告，不是广告（之前的文章总是有人说广告，谁来给我结下广告费![](https://res.wx.qq.com/t/wx_fed/we-emoji/res/assets/newemoji/Yellowdog.png#imgIndex=0)
）

最近好用的个人 AI Agent 确实越来越多，像我之前用过的 Muse、ChatGPT Dots 这类云端托管助理，最大的优点就是开箱即用。点几下鼠标，厂商就给你配好一台云端电脑，关掉笔记本照样在后台干活。

说实话，Muse 和 Dots 确实好用。但我还是在自己的本地机器上，另外养了一套常驻的 AI 团队。原因很实在，无非三点：

*   第一，**资料留在本地**。日常文档、个人账单、工作草稿都存在自己的硬盘里，不用把家底全托付给大厂的云端主机。
    
*   第二，**模型自由切换**。不绑定某一家订阅，今天哪家模型顺手、哪家性价比高，随时可以换着搭，不会被单一厂商锁死。
    
*   第三，**闲置旧机能继续发挥余热**。与其让退休的旧电脑在角落吃灰，不如把它变成 AI 团队的 24 小时大本营。
    

说到本地自建 Agent，大家最近听得最多的可能是小龙虾 OpenClaw，或者主打“自进化”的 Hermes Agent，包括我之前自己折腾的DSH（[豆包小豆没拿到码，我用 DSH + 飞书搓了个平替的私人Agent](https://mp.weixin.qq.com/s?__biz=Mzg4MDQzOTAxOQ==&mid=2247492039&idx=1&sn=39df9673b5fc2d68e91a9a468ce30154&scene=21#wechat_redirect)），它们都很强，但如果你想要的是那种像 Muse、Dots 一样直观的桌面多 Bot 协作界面，又不怎么想太过于折腾，今天我想推荐另一款免费本地工具——**OpenBot**。

这篇文章，基于我用了一周的OpenBot使用体验，给大家摊开我这台闲置小主机上的真实配置：小主机怎么跑、模型怎么混搭、16 个 Bot 和 30 多个连接器怎么分工，以及普通人上手最省心的玩法。

本文看点

01

小主机如何 24 小时挂机

02

16 个专职 Bot 与 30+ 本土连接器实配

03

新手从 0 养成本地 AI 团队的 4 条建议

01

HARDWARE

### 先看底座：一台吃灰的小主机就够了

很多人一听“本地跑 AI”，第一反应是得买张万元显卡。其实这是个误区。

OpenBot 本身是本地调度框架，真正耗算力的推理交给云端模型接口，本地主机只负责常驻运行、读写文件、调用工具和跑定时巡检。所以它根本不挑显卡，省电、安静、能 7×24 小时挂机才是硬指标。

我用来跑 OpenBot 的，就是一台很普通的二手 1L 迷你主机——**NEC8**。i5-8500T、24G 内存 + 256G 固态、纯核显，装了个UU远程方便远程连接，装的是 Windows 11 的专业版系统。

![](https://mmbiz.qpic.cn/mmbiz_jpg/Tubkru2c2R8KRaQzV1KGdaTM6Mqs3yCL2Vehb9jQbfhoozFwgej22yYf14I1tSt33qR7rvzfP65IYQNO5o5fSs7ToficaMs8otfJXPTp4oxU/640?from=appmsg#imgIndex=1)

— 本地挂机三大核心优势

![](https://mmbiz.qpic.cn/mmbiz_jpg/Tubkru2c2RibPkXDN1DI8aic62CWicXICIdUZh6IdVDhiajjIm7Z0Go9qibeOUibIo7DdqgvKLpfZuiaDQkQj9VnPprHuSic6IjiadNTs8jLqsaheB60/640?wx_fmt=jpeg#imgIndex=2)

— 迷你小主机放在角落的样子

![](https://mmbiz.qpic.cn/mmbiz_png/Tubkru2c2R99NicQYicHHKze2YqfbMCwyycibbEgb7Gw58d5x1VdcohKdIU1wicshgyyWSVJIC4JXnq90mKy1icMjlFkicCHlApbN0vnevJhxsUiaQ/640?wx_fmt=png&from=appmsg#imgIndex=3)

— 主机配置,请忽略我加装的万兆网卡和无线网卡，正常用不到。

这套配置放在今天连轻度游戏都跑不动，但拿来养一套 AI 团队绰绰有余。平时塞在桌角几乎不占地方，也不用接物理显示器，功耗低、噪音小；偶尔担心小机身闷热，我还顺手让里面的定时管家每 15 分钟巡检一次主机的温度。

02

WHY OPENBOT

### 为什么是 OpenBot：把“多 Bot 团队”搬回本地

OpenBot 是由波兰团队开发的本地优先 AI 代理桌面应用。如果你用过 Muse、Dots 这类工具，上手 OpenBot 会觉得非常顺眼——它同样把 AI 拆成一个个有头像、有岗位职责的专属助手，而不是让你在一个聊天框里反复切换提示词。

但它有几个本地化设计，用起来特别顺手：

  
身份与模型解耦

每个 Bot 都有自己独立的本地工作目录、历史记忆和岗位说明。你可以随时给它换底层模型，上下文和手头的文件完全不丢。

  
自带本地“手脚”

内置持久化的私有浏览器（可安全托管登录态）、本地文件与命令行权限、桌面 GUI 操控（Computer Use），还有结构化共享数据表和定时任务（Routines）。

  
多 Bot 协作频道

可以把几个专职 Bot 拉进同一个频道，指定一位负责人接单，复杂活自动拆给队友干，干完统一汇总。

「它不是一个更聪明的聊天框，更像是一间搬进你电脑里的微型工作室。」

03

MY SETUP

### 我的真实配置：模型混搭、16 个 Bot 与 30+ 连接器

为了不让这套系统变成“看起来很酷、实际用不起来”的玩具，我在搭配时定了一个核心原则：专人专岗、按需配模、工具不乱塞。

模型搭配：按活儿分级，不搞一刀切

我在 OpenBot 里同时接了四路模型引擎：Codex、Antigravity（Gemini 系列）、OpenCode 免费轻量通道，以及自定义 API 通道（接入 DeepSeek、GLM、MiniMax 和图像生成模型）。不是所有活都需要顶级大脑，我的分配逻辑很明确：

1

**硬核开发与系统排障**：交给强推理主力。比如「开发负责人」用 Codex 系列主力模型，「维护助手」也配高稳定性编码模型，并挂好备用模型链路，主模型限额时能无缝顶上。

2

**办公、写作、法务与资料核查**：用综合能力和工具调用都很均衡的主力模型（如 Gemini 系列），处理长文档、联网核查和排版又稳又快。

3

**高频巡检与琐碎待办**：交给便宜、响应快的轻量模型（如 DeepSeek 轻量档）。每 15 分钟看一次主板温度、白天每 4 小时扫一遍待办，跑一整天几乎不花什么钱。

团队架构：16 个专职 Bot，4 个协作频道

以前我试过把所有能力写进一个“全能管家”的提示词里，结果上下文越滚越重，工具越多越容易选错。换成 OpenBot 之后，我按场景拆成了 4 个大组、共 16 位成员：

| 

业务分组

 | 

成员配置

 | 

日常负责的事

 |
| --- | --- | --- |
| 

工作与学习（5 位）

 | 

公众号运营助理、办公助手、写作伙伴、资料研究员、法律顾问

 | 

选题撰稿排版、WPS 批处理、多源查证、合同风险审阅

 |
| 

软件开发（4 位）

 | 

开发负责人、界面开发、应用开发、测试验收

 | 

拆需求、写前后端代码、Windows 打包与独立复测

 |
| 

日常生活（3 位）

 | 

购物参谋、出行向导、账单管家

 | 

全网比价算券、12306 与高德行程规划、账单去重分析

 |
| 

系统与接入（4 位）

 | 

外部消息总控、个人事务管家、维护助手、定时任务管家

 | 

外部消息分派、待办整理、系统排障、24 小时定时巡检

 |

光有单兵还不够，我还建了 4 个主题频道：软件研发中心、综合办公中心、生活服务中心、系统运维中心。

每个频道都有一位“组长”。比如我在「综合办公中心」丢进去一份材料，默认由办公助手接单；需要查资料就转给资料研究员，需要看条款就叫法律顾问，最后统一汇总给我，不会出现几个机器人抢话刷屏的情况。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/Tubkru2c2RiccicZ4PaZaWDMSYkIsRt7ETfQYXDYjGFk8jqM4mAmNqtPQH3779I36G7IjxyV3vIvSehJuU2U8oSHZfVGyFZrLOMWVy0kvhck8/640?from=appmsg#imgIndex=4)

![](https://mmbiz.qpic.cn/sz_mmbiz_png/Tubkru2c2RibmaJfBmSyxomiagstDmskt9h5bpR3tohR9z4H7Wiae8sBXVPAhSeo3iaN3V9gTicicQkT47ZEkYCx27ISrvicNAgHxOGKIrytnPJ9LA/640?wx_fmt=png&from=appmsg#imgIndex=5)

![](https://mmbiz.qpic.cn/sz_mmbiz_png/Tubkru2c2RibRxTbwicvg9jj0O7WvFVxoAIbC6VYptWlFthicQibh9G71qIyEkDfbyo9uZJKgZgAQUbjIgkEwawzIstEbd3ib17npy8E0zQ7vmGI/640?wx_fmt=png&from=appmsg#imgIndex=6)

— OpenBot 本地 AI 团队（16 位成员、4 大分组与 30+ 本土 MCP 工具）

连接器与远程入口：30 多个本土工具按需挂载

很多海外 Agent 在国内水土不服，核心卡在工具生态。我在本机通过 MCP 协议接了 30 多个本土化连接器，但绝不给所有 Bot 全量开放，而是谁干什么活就给什么工具：

  
办公助手

挂载 WPS 原生操控、Word、Excel、PPT 和文档解析工具，直接改本机文件。

  
出行向导

挂载高德地图、百度地图、铁路 12306、飞猪、美团旅行、和风天气、机酒门票比价和农历日历。

  
购物参谋

挂载京东与天猫比价、优惠券核算、凑单计算和全网热榜。

  
法律顾问与资料研究员

挂载中文法律检索库、豆包搜索、AnySearch 和财经数据工具。

至于出门在外怎么使唤家里这台小主机？直接用 **OpenBot 官方 App** 就行。手机上打开就能直接连回家里挂机的 NEC8，像聊天一样给对应的 Bot 或频道派活，查文档、比价格、改稿子全在家里小主机上跑，干完在手机上直接看结果，体验非常连贯。

![](https://mmbiz.qpic.cn/mmbiz_jpg/Tubkru2c2R8eGuLJDH7qEUibBCp97n352TYMMTw25P3Ouq2zDHRxUkaqRoKqmL63EgtAyBeqV1icKzb61oXHmzeCtuPBic854ycLiceYqsK9yAo/640?from=appmsg#imgIndex=7)

![](https://mmbiz.qpic.cn/mmbiz_jpg/Tubkru2c2RibgRzXibmxKEibneWyQBMJCFkKUOwhTLPauUiaL3lKFvqv6M70hrFD2g2GwGsm7oIzsDROo13whT0rBWicicXWicibkYmpWHLEswUrDg8/640?wx_fmt=jpeg&from=appmsg#imgIndex=8)

— 手机端 OpenBot 官方 App 远程派活与本地执行流程

04

BEST PRACTICES

### 给新手的 4 条实操建议

如果你看完也想把手头的旧笔记本、Mac mini 或迷你主机利用起来，下面这 4 条经验能帮你少踩很多坑：

STEP 01先养 2 到 3 个刚需 Bot，别一上来建满公司

最容易坚持下来的起点，往往是一个“个人事务管家”加一个“资料研究员”，再配一个你每天真正在干的垂直岗位（比如写稿、写代码或处理表格）。跑顺了再慢慢招人。

STEP 02工具宁少勿多，上下文越轻越聪明

给一个写作助手挂上 12306 和股票接口没有任何意义，只会稀释它的注意力。按岗位精准挂载 3 到 5 个高频工具，准确率会高出一大截。

STEP 03把重复巡检交给定时任务，但开启“无事静默”

无论是盯硬件温度、查待办还是追行业动态，一定让它在规则里写明“无异常不通知”。否则每天被几十条“一切正常”轰炸，不出三天你就会把它关掉。

STEP 04守住安全底线：AI 干活，人来拍板

本地 Agent 能读硬盘、跑命令、控浏览器，权限比普通聊天软件大得多。我的铁律是：查询、起草、整理、存草稿可以放手让它做；但凡涉及对外发消息、公开发布、下单付款、删除数据、改系统设置，必须停下来等我确认。

记住一条原则：越是能替你动手干活的本地工具，越要先把“只查不改、先审后发”的规矩立在最前面。

∞

THE END

### 写在最后：谁适合折腾，谁该直接买省心

聊了这么多优点，也得说点实在的局限。

把 OpenBot 装在自家小主机上，前期确实有配置门槛。你要自己选模型渠道、写清楚每个 Bot 的岗位边界、挑合适的 MCP 工具，还得顺手管着这台小主机的供电、网络和远程访问。如果某天家里断网或者系统重启，服务也会跟着停摆。

所以到底怎么选，其实很清楚：如果你预算充足，追求开箱即用、不想折腾任何本地环境，Muse、ChatGPT Dots 这类云端托管产品依然是目前最省心的选择。

但如果你桌角正好躺着一台闲置的小主机或旧电脑，又在意个人资料留在本地、喜欢自由混搭各家大模型，那花一个周末装上 OpenBot，亲手搭一支只听命于你的本地 AI 小团队，绝对是一件很有成就感的事。

  
END  

我是阿朱，专注分享 AI 工具实测与前沿科技玩法。

如果你觉得今天这篇有收获，欢迎**点赞、在看、转发**三连，我们下篇见。