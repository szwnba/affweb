 Datawhale干货 

****开源项目：GBrain****

Y Combinator（YC）总裁 Garry Tan 每天都在用的 AI 知识库 GBrain（`garrytan/gbrain`），已经在 GitHub 上狂揽超过 3.4 万星，以 MIT 协议开源。他自己就拿这套方案管着 17,888 页笔记、4,383 位人物和 723 家公司。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zW6S9vt0cSicvLfVW1jGmh85zo0vA22iboLMM3FWuNa20wXrOmj7aJqBYXRso4FHB9fxsQygLQ0icK4oOXjicHx7jZ8zLtoKLAcL3E8T82tOKFc/640?wx_fmt=png&from=appmsg#imgIndex=0)

开源地址：https://github.com/garrytan/gbrain

近日，它刚做了一波大更新，不再只是 Garry Tan 自己用的个人脚本，普通开发者和团队现在也能直接用：

本地装好就能跑：默认用本地 WASM 环境的 `PGLite`，不用装数据库，也不用填大模型或向量 API 密钥，几分钟就能在自己电脑上跑起来。

跨工具互通，还出了团队版：自带标准 MCP 和命令行，Claude Code、Cursor、Codex、ChatGPT 可以读写同一份记忆；官方也推出了多人协作托管站 `gbrain.io`，加上了角色权限控制。

支持大仓库同步和防假消息：底层同步重写了，几万份文件一起更新不会卡住；也加上了来源信任标记和时效检查，挡住外部假消息和过时纪要。

打开仓库看一眼，这套管着上万页资料的系统，底层存的全是硬盘上普通的 Markdown 文件。

一、为什么全存本地 Markdown

打开 GBrain 的本地工作区，所有记忆都是纯文本，按七类文件夹存放：人物（`People`）、公司（`Companies`）、会议（`Meetings`）、项目（`Projects`）、想法（`Ideas`）、概念（`Concepts`）和一手原稿（`Originals`）。每一页用任意编辑器都能直接打开改，放进 Git 仓库还能逐行看历史变动。

![](https://mmbiz.qpic.cn/mmbiz_png/zW6S9vt0cSibSiboN3WeTjvKIic0batfLOtVGaebe2f9TxBa8yab8I6grBSA4HnEfHUxhDjiagzOYadJ5hkr26vX4RL9nQprY9WykA0HZWichO0Q/640?from=appmsg#imgIndex=1)

现在很多 AI 工具都靠自动摘要记事情，Garry Tan 在设计文档里举过一个反例。

有支研发团队测试黏土除砷滤芯，第 14 批次在 `580°C` 低温固化时记下了详细的孔隙数据，但结项报告只留了一句「`950°C` 高温烧结失败，路线终止」。三年后有了更强的模型，读到一篇新材料论文时，如果知识库里只剩那句总结，就根本没法把新论文和当年 `580°C` 的原始数据对上。

另外，现在模型和工具换得太快了。聊天记录如果全留在某个软件里，换个工具或者新开一个窗口，前面聊完的事就得从头再说一遍。

在 GBrain 里，硬盘上的 Markdown 原文件才是真正的资料库，数据库和向量索引只用来加速搜索，就算删掉也能重新生成。平时也不用人去手动整理这七个文件夹，接上 Claude Code 或 Codex 以后，AI 会在对话里自动把人名、公司和会议记录写进对应文件。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zW6S9vt0cSic0RDOwg0qI6hicoSnAA2IscmNDDXtGxRVPYgys5eJbbErSP38j68HXF1Exic4h0ic8iaOia4tdeZuIv7wWiaQTAMibAsRcop0lZDz6c8/640?from=appmsg#imgIndex=2)

二、纯文本怎么变成好用的 AI 知识库

1\. 自动建关系图把分散记录串起来

跟同一个人开过三次会，对方中间换过公司或改了称呼，单靠字面关键词很容易漏掉以前的记录。在 GBrain 里，只要在文件头或正文里用 `[[companies/acme]]`、`[[people/alice]]` 这样的双链提到公司和人，系统就会自动把它们串成关系图；同时它还会记录同一个人的不同称呼，发现疑似重复的人物页就标出来等你确认合并。

本地默认跑在 `PGLite` 上，不用配置就能按关键词和关系图找资料（补填向量密钥也能开语义搜索）；等以后资料越来越多，或者要给整个团队用，再换成 `Postgres + pgvector`，支持更大规模的向量检索和重排。

官方在公开评测仓库 `garrytan/gbrain-evals` 里放了两组实测数据。在 500 题跨会话问答评测 `LongMemEval-S` 里，4 款主流模型的准确率比常规 Postgres 混合检索高出 4.2 到 4.6 个百分点；同时，单次喂给模型的文本量只有全量贴历史的 13% 到 16%。在千万 Token 长记录测试 `BEAM-10M` 里，GBrain 的准确率达到 `68.1%`，略高于 `grep + read` 基线（`66.8%`），全程没有撑爆上下文窗口（基线撑爆了 6 次），单次查询成本只有基线的三分之一左右。

2\. 多个 AI 同时写也不会互相覆盖

平时写代码很难只用一个 AI 工具。GBrain 自带标准 `MCP` 服务和命令行，你在 Claude Code 里记下一件事，转头打开 Codex、Cursor 或 ChatGPT，直接就能接着查、接着用。

![](https://mmbiz.qpic.cn/mmbiz_jpg/zW6S9vt0cS8CLlZ0dMdjaBEAWURMr7ppgQbtWDONbia6HCvv1AwibkibyaFypcWDSJW7TrLwk9WXAviaIBrrLQaOYp4eO53ZhTQn8sNMNlfuQq8/640?from=appmsg#imgIndex=3)

但多个窗口、子智能体和定时任务同时往同一个 Git 仓库写文件时，普通的 git 提交很容易互相覆盖，或者把别人没写完的草稿一并提交上去。GBrain 在同步层按文件名加了写锁（Writer Lock）：每次提交前先拿锁，只提交自己改过的文件，拉取远端更新时也会避开别人正在写的文件。

3\. 挡住外部假消息和过时纪要

把外部邮件、网页剪藏和工具输出塞进知识库，最怕遇到提示词注入或者外部假消息把 AI 带偏。GBrain 会给外部导入的页面打上来源信任标签，把「别人邮件里声称的话」和「你自己写下的结论」分开。

在官方 600 次故意混入假消息的测试里，打开默认信任保护后，模型信以为真的比例从 `23.3%` 降到了 `7.3%`。如果是团队用托管协作版，目录和单页还能绑 `readable_by` 角色权限，在 120 次受限财务信息越权测试里，没有出现一次越权泄露。

查完资料之后，它还会多检查一遍时间线有没有断档。你通过接入的智能体或者运行 `gbrain think` 追问项目进度时，它会顺着关系图给出人物、公司和历次会议的原始出处，如果发现最近没更新，还会主动提醒「自某月某日之后再无新纪要录入，做决定前先核对近期邮件或群聊」，避免 AI 拿着半个月前的过时信息直接下结论。

三、怎么在本地跑起来

想自己试一下，不用绑卡，也不用填 API 密钥。靠本地关键词和关系图，连上电脑里现有的 Claude Code 或 Codex 就能跑起来。等笔记攒多了，再按需补填 Voyage 这类向量模型密钥（`VOYAGE_API_KEY`），加强同义词搜索。

官方给了两种安装方式，一种是用 `Bun`（需要 `1.4.4` 及以上版本）直装 GitHub 稳定分支，另一种是下载官方安装脚本运行：

```bash

bun install -g github:garrytan/gbrain#stable


f="$(mktemp)" && curl -fsSL https://raw.githubusercontent.com/garrytan/gbrain/stable/scripts/install.sh -o "$f" && bash "$f"
```

装好之后，按下面三步就能跑通演示、挂载工具并导入自己的笔记：

\# 第 1 步：运行内置的 15 页离线虚拟公司沙盒演示（自动输出带引用的示例问答，不碰个人文件）

gbrain sources demo company-brain

\# 第 2 步：初始化本地免密钥 PGLite 记忆库，并一键挂载到 Claude Code（用 Codex 则换为 codex）

gbrain setup claude-code

\# 第 3 步：不配向量密钥，直接导入现有的本地 Markdown 笔记目录，做关键词检索和健康自检

gbrain import ./my-notes --no-embed

gbrain search "替换成你笔记里的关键词"

gbrain doctor

挂完之后，可以在当前会话里让智能体记住一件事（比如项目排期改动），再新开一个终端窗口问同一件事，看看它能不能跨会话带出处准确答出来。

上手前注意这几点：

1.别从 npm 装同名旧包：不要跑 `npm install -g gbrain`，npm 公共源上的 `gbrain` 是完全无关的第三方旧包，装错了得先卸载再走上面的 GitHub 渠道。

2.Windows 走 WSL2 或远程 MCP：原生命令行目前只支持 macOS 和 Linux，Windows 可以在 `WSL2` 里跑，或者在 Claude Code、Cursor、Codex 里直接连官方托管端 `https://gbrain.io/mcp`。

3.多客户端高频写入：上面说的 Git 文件锁管的是文件同步不覆盖，而本地 `PGLite` 索引库默认是单进程写锁，个人单会话够用；多个客户端高频同时写时可以改成 `gbrain serve --http` 或换到 `Postgres`。

4.关掉匿名数据上报：在意隐私的话，随时跑一句 `gbrain telemetry off` 就能关闭。

5.资料少没必要折腾：如果手头项目总共只有几万字，一次就能全部发给模型，直接贴全文更省事；等笔记跨月跨年攒起来、好几款 AI 工具要共用同一套本地文件时，GBrain 才真正派上用场。

![](https://mmbiz.qpic.cn/mmbiz_png/vI9nYe94fsGxu3P5YibTO899okS0X9WaLmQCtia4U8Eu1xWCz9t8Qtq9PH6T1bTcxibiaCIkGzAxpeRkRFYqibVmwSw/640?wx_fmt=other&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=2)

**一起“**点****赞”****三连**↓**