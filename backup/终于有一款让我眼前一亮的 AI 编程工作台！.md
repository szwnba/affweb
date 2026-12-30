你好，我是小 G。前阵子有不少朋友问我，想找个 T3 Code 的平替，有没有啥好用的？

我当时给大家推荐的是 **Orca**。

今天再给大家介绍一款国产 AI 编程工作台，叫 **Mira**。

你可以把平时用的 Codex、Claude Code、ZCode 等 Coding Agent 都接到 Mira 里，让多个 Coding Agent 互相协作。比如，让 Codex 帮你定方案，再让 ZCode 写代码。

我喜欢 T3 Code，主要是因为切换 Agent 方便。跟 Claude Code 聊好的方案，在原对话里切到 Codex 就能接着写。至于 Orca，我最喜欢它的分屏功能，左边改代码，右边直接看效果。

**那 Mira 有什么亮点呢？**

平时我习惯在 Codex 里聊需求、定方案，前端页面经常交给其他 Coding Agent 来写。

有时候，代码写完了，我还会让另一个 Agent 帮忙审核一下。

几个 Agent 倒是各有所长，就是我这个中间人有点忙。。。

我就想，干脆给自己组建一支 AI 开发团队得了。写 Java 的配上 Java 开发 Skills，画图的就把我之前开源的那几个绘图 Skills 给它装上。

再找个专门分活儿、盯进度的，以后有啥需求，我直接跟它说就行了。

**嗯，连项目经理这个岗位我也想让 AI 干了。** 

Orca 里也有 Bot，可以自己给它配好职责和 Skills，让它帮忙协调多个 Agent 干活。

Mira 更省事，直接给你配了个现成的 AI 项目经理，叫 **Mira Bot**。

![](https://mmbiz.qpic.cn/mmbiz_png/icJuV9QZRqg4x6Mg1w9vMXu6OmOzVzuZZz5gQVNBU3IwlKicJmj2Y0dMaj3HYAdSG3ydicy2OFB3X6OLBHjT67z4TbIGx8JfBd7p2ln0fTgYRA/640?wx_fmt=png&from=appmsg#imgIndex=0)

Mira 工作台概览

每个助手擅长干啥、手头有哪些活儿，它都知道。平时有啥需求，直接跟它说就行了，具体交给谁干、谁来复核、干完了怎么交接，它来安排。

更有意思的是，**连招人的活儿都可以交给它干。。。** 

快速上手 Mira
---------

Mira 官网： **https://mira.pro/zh**

顺带提一嘴，Mira 这官网做得也太牛了，看着好有感觉。。。你们看右边，连举牌子这活儿都给 Agent 安排上了。

![](https://mmbiz.qpic.cn/mmbiz_gif/icJuV9QZRqg6EMfQrQyf9ecwulAHXbhYcsxghAghXphSHAC2SrJuGoKsia6fKeibKF5d3DNribfkcndp1D55mujmes3dYUsqR6IbBeIdFPe5ib88/640?wx_fmt=gif&from=appmsg#imgIndex=1)

Mira 官网轮换标题，右侧小机器人挥动 Product Hunt 牌子

装好后打开 Mira，点左侧“工作区”旁边的 **“+”**，再点“选择文件夹”，选中电脑上的项目目录就行了。

之前一直用 Orca 的朋友，留意一下这个菜单，里面还有个 **“从 Orca 导入”** 的选项。

![](https://mmbiz.qpic.cn/mmbiz_png/icJuV9QZRqg7BfTfMhCibZ1icndiaQrQl43IaH8ARjY24IB7Yib76Tr8HUlhQyGBYTj0STgvyADegAU7EN0MBsNRDDqXIibtc9cho8ZwjENBmGr9Q/640?wx_fmt=png&from=appmsg#imgIndex=2)

Mira 工作区的“从 Orca 导入”入口

在自己的电脑上用 Mira，Codex 和 Claude Code 原来的订阅可以接着用。我这次给 Codex 选的额度来源就是 **“本机账号”**。

我电脑上明明装了 ZCode，Mira 一开始却提示“这里没装”。后来才发现，桌面版自带的命令行工具版本太低。我在 Mira 的“设置”里找到“智能体”，单独装了一下 ZCode CLI，就能识别了。

平时用的这些 Coding Agent，也可以直接在这里统一管理。哪些有新版本了，额度用了多少，一眼就能看到。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/icJuV9QZRqg6DicMgEGrsVLERLNEh2aLQyqgsdfcPhAubic02OYPZeXaANNp4EStvoszj3iaz0bHQJ9JaGjBcXicJnjVJVOCraN3o5WRHqFsgEAA/640?wx_fmt=png&from=appmsg#imgIndex=3)

Mira 智能体设置中的版本更新和额度用量（局部）

Mira Bot 怎么给 5 个助手分活儿？
----------------------

点开“消息”，找到 Mira Bot。我直接让它帮我建了 5 个助手。

技术负责人帮我定方案、审代码，Java 开发、前端开发、写文档和画图各有一个助手。

这 5 个助手，我可没挨个去建。

每个助手负责啥、用哪个 Agent、配哪些 Skills，我写在一条消息里发给了 Mira Bot。

Mira Bot 回了我一张“新建助手”卡片，5 个岗位默认都勾上了。我点了一下“建这几个”，等它配置完，再去“成员”里挨个检查了一遍。

点开其中的 Mira Bot，在“协作与能力”里就能选它可以把活儿派给谁。我选了“全部助手”。

可以看到，Mira Bot 自己用的是 Codex，模型选了 GPT-6.3 Astra，推理强度是 `high`。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/icJuV9QZRqg5ObUMEcNzoZRThsslvg0rpvEWiajI8auGxsFKYZNfSuuWdXbVOr5srH8gpBa04TYfcQwLHXchB0GCZhpyRCK1nI9Bxicq4rrfQs/640?wx_fmt=png&from=appmsg#imgIndex=4)

Mira Bot 的模型设置和可调用的 5 个助手

我平时维护 JavaGuide、InterviewGuide 和手写 RPC 框架，总不能改个错别字也喊技术负责人来审一遍吧。。。所以，我在 Mira Bot 的“你的规矩”里加了这么一条：

> 这三个项目涉及核心逻辑、并发、数据一致性、重要技术结论或多人交接的成果，请技术负责人独立复核，只审不改，问题交回原负责人。改错字、排版和简单样式无需另审。

审 PR、查重复出题的问题、跑 RPC 示例，**三个项目的活儿，我一条消息就发完了。** 

![](https://mmbiz.qpic.cn/mmbiz_png/icJuV9QZRqg79y4wa6S2yqib2EQEKLlJJUqwicBTnxPN0EAoqpI4ibhbcIicI5byuKCPqNkUaGPOmd7XeD6m7Xrrib5p17waXHwRLO43amq3EnmwM/640?wx_fmt=png&from=appmsg#imgIndex=5)

我一次交代三个项目的需求，Mira Bot 安排前后端分头排查 InterviewGuide

我没点名让谁干哪件事。Mira Bot 给每个项目单独建了个事项，等着我回话的会排在“助手事项”前面。

想看出题的问题查得怎么样了，点开 InterviewGuide 这一条，前端在看哪个文件、后端跑了几个测试，都能看到。

### 让 ZCode 和 Codex 审核 JavaGuide 的 9 个 PR

就几天时间没看，JavaGuide 攒了 9 个 PR。

最开始把三个项目一起发过去的时候，Mira Bot 把审核 PR 这个活儿交给了技术负责人（Codex）。

不过，光让一个 AI 审，我肯定不放心。我一般会让另一个 AI 帮我复核一遍。

这 9 个 PR 正好拿来试试多 Agent 协作，我就把它们单独拎了出来。

**这回我直接点名了。**  让 Java 开发工程师（ZCode）先挨个过一遍，再交给技术负责人（Codex）复核。

哪些能合，哪些还得改，我也想看看他俩会不会有分歧。

下面是我给他俩配的模型和 Skills。

![](https://mmbiz.qpic.cn/mmbiz_png/icJuV9QZRqg6fV8xYmETISaTYn1hfXMrHvcjLTwf44gKzwiaao83uMzibX49ibPaWBIibKekgIjYlrPSePTWCwdmDian7EzIiccQlfwhVhkb8q5aU0/640?wx_fmt=png&from=appmsg#imgIndex=6)

两位助手的设置局部对照，Java 开发工程师用 ZCode 和 GLM-5.3 Flash，技术负责人用 Codex 和 GPT-6.3 Astra

他俩勾选的 Skills 就差一个。排查 Bug、设计测试的都有，剩下一个，Java 开发工程师用 `xg-java-dev`，技术负责人用 `xg-review-code`。

Mira Bot 分活儿的时候会参考每个助手的“职责”。技术负责人这儿我特意写了 **“默认只审不改”**。哪儿有问题、为啥有问题，告诉我就行，先别顺手给我改了。。。

为了让他俩看的是同一版 Diff，我把这批 PR 的快照交给了 Mira Bot。

> JavaGuide 这 9 个 PR，先让 Java 开发工程师挨个审，审完再交给技术负责人复核。哪些能合、哪些要改，帮我汇总一下。他俩意见不一致的，单独拎出来跟我说。先别改，也别合并。

![](https://mmbiz.qpic.cn/mmbiz_png/icJuV9QZRqg4LJfdEfRNftj3F8zA8M24UiauiaqSoDoPZuWBTblK5wsH88FK7m4iaKjCd2ianZIFadxNvRfHL8DqtgKYzs5SveJ5kyf3RZ1ef5K4/640?wx_fmt=png&from=appmsg#imgIndex=7)

Java 开发工程师 11 点 10 分交出初审意见，技术负责人接手后在 11 点 11 分给出复核结论

Java 开发工程师（ZCode）审完，技术负责人（Codex）接着看。9 个 PR 里，他俩只在 #2973 上有分歧。

这个 PR 讲的是 `CopyOnWriteArrayList` 修改元素时，什么情况下需要复制数组。

他俩都建议把“是否等价”改成“引用是否相同”。

Java 开发工程师觉得这几个字不影响合并，技术负责人担心会误导读者，建议先改再合。

这回我也站技术负责人这边。这种容易让人产生误解的地方，还是得较真一点。

最后，Java 开发工程师也采纳了这个意见。

9 个 PR 审下来，1 个可以直接合并，7 个还得等自动化检查通过，剩下 1 个改完再合。

### 排查 InterviewGuide 重复出题的问题

前面不是说我给自己配了 5 个助手嘛，技术负责人就一个。

**你们看，怎么突然冒出来俩了？**

![](https://mmbiz.qpic.cn/sz_mmbiz_png/icJuV9QZRqg5MApdFPEhhdRpZLKWBicHlRmVXgsETtxHB2Ficn6iafqs5AibAxKPKxF8AjN8vibFZ69YzS0cfKyHfm1lkDiaUu2PfEictrIhFOW4K7g/640?wx_fmt=png&from=appmsg#imgIndex=8)

同一个技术负责人同时跟进两个项目

这是我最开始把三个项目一起交给 Mira Bot 时截的图。

右边在帮我审核 JavaGuide 的 PR，左边已经在排查 InterviewGuide 的问题了。

年初我开源了一个基于 Spring AI 的模拟面试项目，叫 InterviewGuide。之前有个挺有意思的 Bug，赶上 AI 还在出题，你要是刷新一下页面，前端就会再调一次创建面试的接口。

**第一场面试一道题都还没答呢，第二场就给你安排上了。。。** 

后来，GitHub 上一位小伙伴提了 **PR #45**，通过 `requestId` 解决了重复创建面试的问题。

不过，面试只创建了一场，**大模型会不会出了两遍题呢？**

这就是我交给 Mira Bot 的第二件事。

这回我连人都没挑。Mira Bot 安排前端工程师和 Java 开发工程师分头排查。

前端确认刷新前后的 `requestId` 一致，前后端 9 个测试也全部通过了。

到这里，看起来没啥问题吧？

**还记得我前面给 Mira Bot 定的那条规矩吗？涉及并发问题，得让技术负责人独立复核。** 

这一复核，还真发现了个遗漏。

技术负责人（Codex）发现，现有的测试没有覆盖两个请求同时抢一把 Redis 锁的情况。

![](https://mmbiz.qpic.cn/mmbiz_png/icJuV9QZRqg6wphtQbJSaZ5xZvle8ATEpAXU5LQLalPdpqNWHUhq4GdI28hrPQ30iaWqZsgnog3U8MhvUH3Nv4tLCofmiaqP8YPwANOPvqGNOU/640?wx_fmt=png&from=appmsg#imgIndex=9)

技术负责人发现测试没覆盖真实锁竞争，正在补测

它又拿当时 `master` 分支的代码跑了个并发测试。Redis 用的是真的，大模型用 Mock 代替，方便统计调用次数。趁第一批题还没出完，用同一个 `requestId` 再发一次请求，模拟刷新页面。

![](https://mmbiz.qpic.cn/mmbiz_png/icJuV9QZRqg6VOXEbtMNkf2KSZNuhl8mHdbauajrnOw0gzTiaBC4p89qhQjjED5lhDrsLI1ezn8C20NsJLibKgWDoVM8YvIic335V0qxC6m56IQ/640?wx_fmt=png&from=appmsg#imgIndex=10)

模拟出题中刷新，通用面试和简历面试各只创建了一场

两种面试都只创建了一场。通用面试调了 1 次模型，简历面试调了 2 次，一次根据简历出题，一次根据面试方向出题，都符合预期。

不过，换了个条件，还真就重复出题了。

假设大模型已经把题出好了，往数据库里写的时候却失败了。再拿同一个 `requestId` 重试，后端找不到之前的结果，只好重新出题。

**最后数据库里只有一条面试记录，模型却调了两次。** 

![](https://mmbiz.qpic.cn/mmbiz_png/icJuV9QZRqg717oyKsFKtXNJxwHF8t2JkjCibAeZVliaATwRsibH1DUIeoNAdC30c4aayMKiaXw1s2O6icbypXibMduxdg6GYJWRbxmriaVlvIrcDPM/640?wx_fmt=png&from=appmsg#imgIndex=11)

Redis 缓存失效和写库失败后重试的模型调用次数对比

上次用 Orca 改知识书架的搜索功能，我没用 Orca Bot，直接在同一个工作区开了两个终端。Codex 出方案，另一个 Coding Agent 审方案、改代码。项目文件是共用的，对话记录却是各自的。

我干啥呢？

**我负责把 Codex 写的那一大段方案，复制到另一个终端里发出去。。。** 

这回前端、后端、技术负责人三个助手一起查，**总算不用我在中间传话了。。。**  我在哪儿提的需求，Mira Bot 就在哪儿把结果回给我，连验证日志的链接也一块儿带上了。

### 根据手写 RPC 框架的运行日志画流程图

平时写技术文章，除了写代码、跑 Demo，我还经常需要画各种流程图、架构图。

这也是为啥我前面专门给自己配了个技术绘图师。

正好，我之前手写的 RPC 框架里有个订单查询的 Demo，就拿它来试试。

这是我最开始交给 Mira Bot 的第三件事：

> 帮我跑一下手写 RPC 框架里的订单查询示例，模拟一次物流超时，再根据实际运行日志画张可编辑的 draw.io 流程图。你自己安排分工和审核，最后统一跟我说。

这回，Java 开发工程师（ZCode）一口气跑了 4 个场景，画了张总图。

Demo 用的是自带的 Mock 模式，RPC 请求倒是实打实地发给了本机启动的 Netty 服务端。

先给大家看看最后改好的总图。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/icJuV9QZRqg6GbTsZ0cjK784TicNJicmuIdVrELCR2FI1EJ24lzdtphf5GyHCt5oXXVQWmY4J4XDEYqGFs72Zgdia7u0uvLAHIgVghFzsuiaW3qs/640?wx_fmt=png&from=appmsg#imgIndex=12)

订单查询的 4 个场景，最左边是正常查询，最右边是物流超时

这张图放在电脑上看倒是挺方便。要是放到公众号里，估计大家又得把手机横过来了。。。

还是让专业画图的来吧。

我又让 Mira Bot 把物流查询超时这个场景单独画成一张适合手机看的竖图。

点开“助手事项”一看，两个助手已经同时忙起来了。

*   技术绘图师直接拿 Java 开发工程师跑出来的两份日志画竖图。
    
*   技术负责人（Codex）对照运行日志审核刚才那张总图。
    

![](https://mmbiz.qpic.cn/sz_mmbiz_png/icJuV9QZRqg7usJmZkFElWGPnExwoV4x7nOPvtw3D8gib7kXF6icWAYjJiaVYE3x8dE8BUbTxOBibW8WJ5rDbA1RvbQpylBCmbdJCf8XZt45w7rU/640?wx_fmt=png&from=appmsg#imgIndex=13)

绘图师沿用两份日志画竖图，技术负责人同时复核总图

**有意思的是，我和技术负责人各挑出了一个问题。** 

我觉得竖图上的字太小了，让它去掉一些不必要的 ID 和错误码，把字号调大一点。

技术负责人则发现，总图初稿里“取消原请求”这个说法不太准确。

顺着同一个 `requestId` 翻了下日志，客户端这边已经超时了，服务端那边却正常执行完了。

**客户端不等了，服务端可没停下来。** 

客户端取消的只是自己这边的 `Future`。

![](https://mmbiz.qpic.cn/mmbiz_png/icJuV9QZRqg70YomwGf91y4Pt8GdsiaPvSnAfVY2EynTDQcIicfRVxx2nqbtPIy4e4jyExpZ8bwKDqIeibHl78JpZZoR403ibwrZE1XtEYlYkYyY/640?wx_fmt=png&from=appmsg#imgIndex=14)

物流超时后只取消客户端的 Future，右边的库存查询正常完成

接下来，技术绘图师改竖图，Java 开发工程师改总图，技术负责人再统一复核。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/icJuV9QZRqg5TRribAEWhHVTIDdUgfaR0cbhHuGFr9ibo2Rrl1dF8c9o5v5T1yJJbViaIXt8FjibgNbp9HecAr5iajK8qhUUn50JrIpib9L2QHA3ak/640?wx_fmt=png&from=appmsg#imgIndex=15)

技术负责人复核通过，Java 开发工程师发回两张图

**三个助手分头干活，最后我只用在一个地方收图。** 

给大家看看改完的竖图，这张就可以直接放进公众号了。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/icJuV9QZRqg7UlWP75aU6iccE6rLKiaOTvS4MlxpXvpBzTatibIxNrrE5GI1yEicYj9ice5ib0Tj7REc9UUxQraqheYASH0n4jYXVRARpVdHYUibbR8/640?wx_fmt=png&from=appmsg#imgIndex=16)

订单 10001 已发货，物流超时后仍返回 42 件可用库存

已经在用 Orca，还有必要换 Mira 吗？
-----------------------

前阵子刚给大家推荐完 Orca，今天又来推荐 Mira，估计有朋友要问了。

小 G，这两个工具你自己更喜欢哪个？

就我平时维护这几个开源项目的需求来说，**我个人更喜欢 Mira。** 

以前用 Orca 的时候，我很喜欢给不同的 Agent 安排不同的活儿。Codex 帮我定方案，其他 Coding Agent 帮我写前端，有时候还会找另外一个 Agent 帮忙审核代码。

不过，几个 Agent 同时忙起来，我自己也没闲着。。。

谁干完了，谁还在等我回复，刚才那个 Agent 写的方案有没有交给下一个 Agent，时不时就得去看一眼。

**用上 Mira 之后，这些事情总算有人帮我盯着了。** 

这也是我这次用下来，最喜欢 **Mira Bot** 的地方。

我可以提前给每个助手配好模型、Skills 和职责，再把平时维护项目的一些习惯告诉 Mira Bot。

比如，涉及核心逻辑的改动，让技术负责人独立复核。改个错别字、调个样式，就没必要再折腾一遍了。

以后有啥需求，直接跟 Mira Bot 说。具体怎么分工、谁来复核、最后怎么把结果汇总给我，这些活儿都可以交给它。

至于 JavaGuide 那几个 PR 到底能不能合，RPC 流程图适不适合放进公众号，这些事情我自己来决定。

当然，同时开这么多 Agent 干活，Token 消耗也得留意一下。

Mira 还提供了一个用量统计功能，可以按智能体、模型等维度查看 Token 消耗情况。

哪个 Agent 是 Token 消耗大户，一目了然。。。

**如果你平时也经常用 Orca、T3 Code，同时开好几个 Agent 干活，我非常推荐你试试 Mira。** 

之前在 Orca 里维护的项目，也可以直接从 Mira 的工作区里导入。

文章开头我说想给自己招个 AI 项目经理。

**嗯，这个岗位算是招到人了。。。**