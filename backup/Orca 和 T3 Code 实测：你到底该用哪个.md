> 只跑一个编程智能体，比如 Codex、OpenCode 或者 Pi，其实很简单。但同时跑三个、四个甚至五个，场面就开始乱了。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0f8VLZwDvlg3TjqWYwf6cs0icHu7vP0Z9NF6VDsDEKlAibbicqdheFoypU4vZoialIUkA3Cp0KeHZs7FHGiaaClYXllN21pZalKMriaoU/640?from=appmsg&watermark=1#imgIndex=0)

作者Kintu 想解决的问题，就是多个 AI 编程智能体一起运行时，谁来管住谁。他这次做了一轮横向实测，先把 AI 编程编排器是怎么回事讲清楚，再把 Orca 和 T3 Code 两个开源项目分别实际测试一遍，最后评出胜者。

两个项目都采用 MIT 许可，各有强项和短板：

| 

工具

 | 

路线

 | 

出品方

 |
| --- | --- | --- |
| 

Orca

 | 

终端优先

 | 

Stably AI

 |
| 

T3 Code

 | 

聊天优先

 | 

Theo 与 Ping Labs

 |

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0f9VulC6AhZW6L5VuOX77kggxmOIGtCBicR6vvHZeEwnyW3FpWkL8DvjhUBibhY0ShT56FBLRVLvMLaBb5UicOAvoz6yGxP8Ggiavzs/640?from=appmsg&watermark=1#imgIndex=1)

先分清 harness 和 orchestrator
--------------------------

要理解 Orca、T3 Code 为什么开始起势，先要分清两个词。它们在软件开发流程里处在完全不同的两层。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0f8Z5rO6CnroVLZSV3AZqwwtu1F4ZKQQiciaM8HZuJBqn9K8k2YPmko5jnVQXCVkIsJ4p03nfiaQMkMnZsmA8ZE4Be1rpvI5fbgcYU/640?from=appmsg&watermark=1#imgIndex=2)

**harness 是执行运行时。**  Anthropic 的 Claude Code、OpenAI 的 Codex、OpenCode、Pi 都属于这一层。用日常语言给它指令，它自己运行一个持续的执行循环：

*   查看本地仓库和文件
    
*   读文件树
    
*   生成代码补丁
    
*   写代码时在 shell 里运行 lint 检查
    
*   一直迭代到任务完成
    

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0fibn1nOhhwkBcMb0YGGaON9uBmLBnCHqf9v6en3NhjAXwf9nibR0DJmpYmq1p3GiaXOUcHE43CMZgwclodgHHK5IzrUHTeVwSMXEg/640?from=appmsg&watermark=1#imgIndex=3)

> 可以把它想成车盖下面的机械师。

**orchestrator 是 harness 之上的一层塔台。**  它不提供新的基础模型，也不重造编程智能体。它负责启动、监视、从中心位置管理不同的编程智能体，复用的仍然是现有账号和订阅。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0fibnLsl8cDicDbQiaI7J7PztOCMMaXf9y8TS7M98SO9z5c9gCmBb3ROxaB5X2btkJVRgZTaKlEBPS3Cx3zvSTCt2iaSxyR9cAz6qUw/640?from=appmsg&watermark=1#imgIndex=4)

两者的分工可以这样对照：

| 

维度

 | 

harness

 | 

orchestrator

 |
| --- | --- | --- |
| 

位置

 | 

执行层

 | 

调度层

 |
| 

做什么

 | 

按指令写代码、运行检查

 | 

启动、监视、管理多个智能体

 |
| 

例子

 | 

Claude Code、Codex、OpenCode、Pi

 | 

Orca、T3 Code

 |
| 

花钱

 | 

用自己的账号和订阅

 | 

复用同一批账号和订阅

 |

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0fibfAAfwXIwFpX6GERWSpKZaBRrTqCUexzXdt0mfL7PwHth481sL8VH7pr75W3Ox4Vdtfrj7BSvibkEfq6jpa6PWMRpianyCYQkMU/640?from=appmsg&watermark=1#imgIndex=5)

这两个词分清楚，后面的讨论都围绕它们展开。

三个机械师，总要有人管
-----------

单个机械师做事没有问题，但三个机械师围在同一辆车上，一个修发动机，一个修刹车，第三个管电路，他们可以同时动手，却总得有人知道谁负责哪一块。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0ficnJklcFqBE9LribV9cgTQYa7ibFmmtZXAumGmce0x02VJichhor5Zy8nkkrKaHCTibqxTnFFhRrKFF4MmzOtdomn8wO872ZicKZ1ia4/640?from=appmsg&watermark=1#imgIndex=6)

AI 编程智能体也是同一回事。真实场景大致有三种：

*   一个 Codex 会话做前端，另一个管后端，第三个写测试
    
*   Codex 的用量达到上限，想接着用 Claude Code 继续
    
*   让 Codex 里的 ChatGPT 和 Claude Code 里的 Opus 解同一道题，再比较谁解得更好
    

这些工作都能手动管理，问题在于智能体数量增加之后，事情会越来越复杂。编排器在这时才登场，它承担的就是塔台的角色。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0f92pdUGSrBZMIvb5xzg7w1PG8F2KcnVBnMdlJ0JiaHpdgsuFQL9RckxJ8WJeMgCZjWXF21bmEaY6ISOEiclBFZia2wMlRyW5lySrs/640?from=appmsg&watermark=1#imgIndex=7)

它给出三样东西：

**1\. Git worktree 和并行工作区。**  worktree 本身并不新鲜，Codex、Claude Code 这些 harness 都支持，编排器省掉的是跨智能体管理独立工作区的麻烦。

*   每个智能体在自己的目录和分支里工作
    
*   谁的改动都不会覆盖别人
    
*   可以让 Codex 做功能、Claude Code 修 bug，两边同时修改同一批文件
    

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0ficlQnHu23emapJmBhBjCAI1ZPWPtBZRFZictbOuibBJibUGfzEzDFNHTCqwXEGSib6kSgg43CmK7fAcbmU4icoJNFfJaRRv1Pa2NxtM/640?from=appmsg&watermark=1#imgIndex=8)
![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0f9SySJRoQlmSqqwEhmoib2QSJXQwVnsZYpojOtKaEicDSh6Swa0ckBGIkSWZ80RfWeAQQfBRrEXTibBL2NSIwyhiaGa8exSt59GkzA/640?from=appmsg&watermark=1#imgIndex=9)

**2\. 机群监控和管理。**  不需要在不同编程应用和终端会话之间来回切换，编排器提供一个中心位置。

> 有点像索伦之眼。

在这里能看到谁在工作、谁已经跑完、谁在等待批准。视工具而定，还能追踪各家 provider 的用量上限，provider 指提供模型服务的厂商。有些情况下，甚至能把相关上下文从一个 harness 交给另一个，换一个智能体接着做，不必从零讲起。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0fibrxyYOhtu5uBcxaHGUOvFTQJvjvelOia9KSdr1XLyRbEvLxo4hicjRyssXXPNG9q9cN3QVLfAtlyBd6Pox97bvy0IR7G7YTqWGo/640?from=appmsg&watermark=1#imgIndex=10)
![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0f8vvG9jYJqXLK2DtrC49apGm7PfRs8ibXSTFpy31kLFTicZibtN7LGAa0fVICCFAJYnsQsutsnRvic7pRuJXm7qkNLcrNo4HXEEvlw/640?from=appmsg&watermark=1#imgIndex=11)

**3\. 评审和交付管线。**  智能体完成任务之后，会交出三样东西：

*   并排的视觉 diff
    
*   行内代码评审
    
*   本地浏览器预览
    

确认满意，就可以在里面提交代码、推送到 GitHub、开 PR，整个过程都在编排器里完成。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0f8I7KoRia3Zv2REjXDMAiccuNc1yCR0UMF3aWrTiczzxg0s1an5TPZ6WibF3MKDM5Qcq93SuNk3RGSxFTl74pQcYYV5tz83MAAHBZg/640?from=appmsg&watermark=1#imgIndex=12)

一个偏终端，一个偏聊天
-----------

Orca 和 T3 Code 解决同一个问题，思路略有不同。**Orca 偏终端优先。**  它用分屏终端把多个智能体放在一起，再加上 Git worktree、文件编辑、代码评审，全部收在一个桌面应用里。它也有一个实验性的聊天界面，但重心是让人通过终端会话直连智能体。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0ficvzN49ib2RhEkJE5Nf4hqGwQ6I49AibsCmMRicoCgW5HNv9WOafRaHnHd0uNhaU8BVicM1WSID9eSMK9SjODb7pXcoggpJXwibsiaj4/640?from=appmsg&watermark=1#imgIndex=13)

**T3 Code 偏聊天优先。**  这个项目由 Theo 和 Ping Labs 完成，让人用统一的对话界面和不同智能体打交道。它的能力清单如下：

*   管理线程
    
*   在支持的 provider 之间切换
    
*   评审代码
    
*   通过浏览器或手机远程连接
    

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0ficu1icibo2mfbraONTAN13rQiayLfgUOTESAicp6uPfqkicukdoseZ4PfmDYCmVicQQOUUd6sYB8rDp7zSfQokbwKqDALKxkLdFDCMCo/640?from=appmsg&watermark=1#imgIndex=14)

为了公平，Kintu 把变量控制得很干净：

1.  harness 统一为 **Codex、OpenCode、Pi Coding Agent**
    
2.  三者背后运行同一个模型 **GPT-6.1 Sol**，档位为 **Medium**
    
3.  使用同一个提示词，两边各测一次
    

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0fibcP2TC16x2udDpzqxbbXS805sOff3rglsia6AtTXk5k8iaib684HYt52tjbBB9Gic55ic0cxLfH03vibLEVPibicFgEvmoicdAfQEA7CAM/640?from=appmsg&watermark=1#imgIndex=15)
![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0f9OjY1vrGZITUxqCQyNcsniax6CvVmLYK7DGwJ7YCU0H1e61ybR7JM7r51IYFUUp5Y5Xj0zTfCXYQ3zEpxqmsjiasPqjY72hFmGQ/640?from=appmsg&watermark=1#imgIndex=16)

测试一：worktree 谁更顺手
-----------------

第一个测试考察 Git worktree 与并行智能体，也就是让多个智能体在同一个项目上同时工作，互不干扰文件。

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0f9BBbeunMBxibBl8NaFoyKcmx6fhiaCOhicNGicYqHeJV3quvmP293NT9lw3PmRhhOS1iczbicVEek5ib30DDFDpsn6fGUA9bUjXhQF2g/640?from=appmsg&watermark=1#imgIndex=17)

两边运行完全相同的提示词。**Orca 的建法**只有四步：

1.  点加号
    
2.  选择在哪里运行
    
3.  起名字，ID 可选
    
4.  建好，之后也能修改
    

**T3 Code 的建法**要多一步。点 New Worktree，输入内容，它自动建好。改名还需要右键进入 Project Settings。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0fibCjibudOggqia7UZiad7iaRj3H4PTtw9voRJudKmKVjdP8nS4CkFSbZQJiceBlibwaBH6y9u6khlPQ3KbshQEp4VcxebMKQuEXBXFics/640?from=appmsg&watermark=1#imgIndex=18)

> Kintu 提到，他喜欢 Orca 的一点，是能轻松给它命名。

这一轮 Kintu 判给 **Orca**，理由是操作更少、命名更直观。

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0fibMZC30IkLqENHfC7UxICoiafVvKd0Msd9iaG2wVWXqEcibVYg35XcN5tsCGSKcgibefqj0BHicumwGAGKdqG5Q4o7YHv16XasicolHI/640?from=appmsg&watermark=1#imgIndex=19)

测试二：上下文交接，用一句暗号验证
-----------------

第二个测试考察上下文交接，把一个没有做完的任务从上一个智能体交给下一个，不必从头再讲一遍。流程分三步：

1.  先在 Codex 里开一个头
    
2.  做到一半交给 OpenCode 收尾
    
3.  在提示词里埋一句暗号，验证上下文确实带了过去
    

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0f8hrcNql9fbsZmGYWicMLKl63ou7UCf2RLUQianK2l2UsWkXyGkjBicGJbcSK5v1fb8H6d88iaFoWWQzgBpR6wjZsgVDChUkpUicuII/640?from=appmsg&watermark=1#imgIndex=20)

**T3 Code 里的交接很直接。**  点 harness、点模型、输入提示词、回车，就接手了。

**Orca 里要多走几步。**  右键、点 Hand Off to another agent，再选择目标。它会把原会话的位置一并交出去。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0ficO8IuP26W0rrvQ6s2tbh5ic5uiaDoHd3eNqzWyibUVI0uxY5AOejnIUABg6zAzG9lVXDIh8icyic6wmgJicgHq72QAgd7orGMQQc7QA/640?from=appmsg&watermark=1#imgIndex=21)

两边都成功把对话带了过去。暗号是一句话，**Moonwalk Mango**，要求交接后的智能体把它复述出来。交给 OpenCode 的时候它出现了，T3 Code 里也一样。

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0ficxccuPX63eBqBRgGU5ZSMLwHboDTwfJLKyCXIgc8D3QgricrYBibr7Ok8AQEPiaS2Bqic7MiclN4oA5fsB4OxJtp4R2umYZRrzLhYc/640?from=appmsg&watermark=1#imgIndex=22)

还有一个细节值得记录，Orca 会预填一句

> Continue the feature from the original conversation.

这句话是模型自己加的，Kintu 的原始提示词里没有。它告诉下一个智能体，会话进行到哪里、进展如何、还剩下哪些工作。

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0f9Q4gzwAOp7fXfbHJaQ2vUoRH6Ba7yF1YIaR5zO6xoicJjAZ4yCuQ0mQmzOT8zXQGEicbTuVtnTk3LAuHu3ZfCXPBibf1C2loc4CM/640?from=appmsg&watermark=1#imgIndex=23)

两边都通过了，但这一轮 Kintu 把胜利给了 **T3 Code**，因为更直观、更有条理、也更友好。

测试三：视觉反馈，几乎平局
-------------

第三个测试考察视觉反馈与代码评审。开始之前，Kintu 先报告了一个 T3 Code 的 bug：

*   窗口没有全屏的时候，内置浏览器不工作
    
*   Orca 这边完全正常
    

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0fibmjia5BDS18Z3ecAic2bziav5NUUxCJiauyNkHs0D5oW0ibcIxWQDiauX1uEGHRUDjZcergPVcj7mVmNgYp2WJm4Uagqx5gbMpRCqoo/640?from=appmsg&watermark=1#imgIndex=24)

**Orca 里做标注**，三步就能改掉一个按钮：

1.  点一下，选中页面上任意元素
    
2.  输入 `change the background color to red`
    
3.  发给智能体，它自己修改
    

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0ficMBAK6IXYmBYeCkKrKoMwhRarJOPSzghUQd6icveWUDr3I3tTwv78ahVUEXJdLknmVJBDZMRVqQ8TE8A9fenmyS3vicBqK3S9zA/640?from=appmsg&watermark=1#imgIndex=25)
![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0f9NiaknqXBHuEVlrv3YfJ3kffuUe9YgXhJyh0yM3icDYL1LJBpjicQLicVDIXXQQiawgNo81E43nDKxKdqH0BuW1j4iaTdpib8xdfpvxo/640?from=appmsg&watermark=1#imgIndex=26)

它还能画框。复制一个带文字的方框，粘贴给智能体，**不说明位置**，只说要什么，让模型自己找地方放。

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0f8wYRrHYE489mTdibkw2vaeZyDExpbeApQhF6nxwbxEicye28bjXXdrSSgiblCbnekCb9m8b7EVV1nBBtdXboOrI77zibRf4gZEeec/640?from=appmsg&watermark=1#imgIndex=27)
![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0fic36dicXlAQgugT9RBnCyNHnibJNTp57ycCCoXbYgnPiczojPUnVczgmslBjD5SZMLBXUwnOI1oyFtUl7ibhlpkhhxnxVmhXTp5xEQ/640?from=appmsg&watermark=1#imgIndex=28)

**T3 Code 这边的结果相差不大。**  点 annotate elements，选中元素，同样能截图，把改背景色的要求发过去，颜色就变了。

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0f8qv4BXzX0gsfDsbfJ68ybxQ6Cztb6dsHyx3iag53779B8rXbicJdb2zONocKBIOLTh4cuvC2bgo1PwQic6z8uUptWibX7kEzG7upU/640?from=appmsg&watermark=1#imgIndex=29)

差别只有一处：

| 

能力

 | 

Orca

 | 

T3 Code

 |
| --- | --- | --- |
| 

点选元素反馈

 | 

有

 | 

有

 |
| 

截图

 | 

有

 | 

有

 |
| 

画框

 | 

有

 | 

没有

 |
| 

代码 diff 与行内评论

 | 

有

 | 

有

 |

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0f86oa7kXbPQkhplG9hjSuk7SWkBZ02EP7Vr1jr2vlXBCia6SxrcZgCZ3dU5BgrA1OwHJxibF8Vxf7MepzCaHa3c8ibFhr9BMWDnib8/640?from=appmsg&watermark=1#imgIndex=30)

这一轮 Kintu 判了**平局**。Orca 多一个画框功能，但这点优势还不足以让它拿到一个 W，也就是一场胜利。

测试四：手机远程访问，高下立见
---------------

第四个测试考察远程访问，从手机上管理编程智能体，不必坐在电脑前。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0f8YkoSP6TFXuiaCicuicwmcyFiaSPRXKmrGVQI9MrAVarYzDWWQCNKVcRdCKibibC7VD1V5vRNtZ0SB3yoUCdMN1QvojoZiaI1QRh2us8/640?from=appmsg&watermark=1#imgIndex=31)

**Orca 的连接方式**分三步，前提是手机和电脑在同一个 Wi-Fi 下，此外也提供 SSH 选项：

1.  设置里进入 Mobile
    
2.  选择 LAN 连接
    
3.  生成二维码，手机扫码
    

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0fiboN5FNnMJnDibWO0s5hMLa12EKmVXaCPGXviaBzGyCvv41WMV3R9aludGLL8T9vafpgbMQz9yzlyRjZar0rWQicBcktiaJ4NAQA9c/640?from=appmsg&watermark=1#imgIndex=32)

连上之后，手机上能看到项目会话总览，也能看出谁已经跑完。但更换模型这件事很别扭，输入 `/models` 之后，切换得先退到左侧边缘，才能点到箭头。Kintu 自己的评价是，一点都不直观。

T3 Code 的手机端是另一个样子：

1.  进入设置，找到 sharing access
    
2.  点 Create link，设定权限、起一个名字
    
3.  用手机打开，就接通了
    

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0fibBOg4A9AOia8LpDibrD3XfrReeked3X7XBhn7IwU6zzEP2ZY6o0DbQa1fWBOFsrkysuB0N0iaIAaooUltOC2PJwyibibknSnnOmlgw/640?from=appmsg&watermark=1#imgIndex=33)

更换模型直接点、选、保存，还能添加照片、选择文件。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0ficj0iaclXxiaXvnVsW4OmYTMbURDeicfK4cIuZU6bOlMibKCpAQBMsq8McvocEonfdDtoL9Xw08n2MQg9ArqCvNA3RiaiamNUXqia0Emw/640?from=appmsg&watermark=1#imgIndex=34)
![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0fibSs9WZVdG0LhJXhWVqphgLbvw0U7XIPkwK1snPcIkftLiaibCkmsXCicFEYx9U6yvBuf3FJzwicAuep76Y9ibgl4ia0Fy0dR53iaQgjc/640?from=appmsg&watermark=1#imgIndex=35)

Kintu 的原话是，这更像 ChatGPT 那种体验：

> 能看出这帮人是真的用心把它做得尽可能顺手。

这一轮的 W 归 **T3 Code**，而且差距明显。

计分，和一条分岔建议
----------

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0fibbYllNYYwpS8r1Gwd7EaCuHWLCZjOUc9TvrSOcROYzrxFgmtnTmoYbibqC9hSib6nDX1EsVp9f1Xsgl3CbBEE4us6mYorq68UHU/640?from=appmsg&watermark=1#imgIndex=36)
![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0ficymqPc0LrB3icQIxkicOmW8IPbjBibNUvb2Zdb59CUr5bpkolmgvGg7NFN6g82LU7okv4P6pIx94udynf6UFYS4ROX2Wu3NpXP1Y/640?from=appmsg&watermark=1#imgIndex=37)

四轮下来，计分如下：

| 

测试

 | 

胜者

 |
| --- | --- |
| 

worktree 与并行智能体

 | 

Orca

 |
| 

上下文交接

 | 

T3 Code

 |
| 

视觉反馈与代码评审

 | 

平局

 |
| 

手机远程访问

 | 

T3 Code

 |

![](https://mmbiz.qpic.cn/mmbiz_png/dJZVgJ7u0ficvcunwNmR8rhib41vUHdlF9KDDlIcMjKdbtsb57ASuXmFNaY8ibmKibORzYq1KNibSxq95xNBM58g8YkH5ibTzEAjhLNkqSo4VFCaE/640?from=appmsg&watermark=1#imgIndex=38)

合起来看，**T3 Code 胜出**，但 Kintu 补了一句，这不等于它对所有人都更好。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/dJZVgJ7u0ficPia50ceAIIxJtoUynb63fL1ibDGDgN3h4J0Z8sJ8t9w2iaewkL3JoOCh4cxQo46B4MtQKGvorVC3z5XjV05sFnI2icP7GUxgHa6A/640?from=appmsg&watermark=1#imgIndex=39)

*   习惯在终端里工作，推荐 **Orca**。它让人通过 CLI 直连智能体，还集成了 GitHub issues 和 Linear。
    
*   更喜欢对话式体验，**T3 Code** 更合适。它提供统一聊天界面，内置 agent 集成，还有对其他兼容 agent 的 ACP 支持。
    

他把“谁更好”这个问题，换成了“你属于哪一类人”。

> 你这么看？你更喜欢哪一个，还是别的 AI 编程编排器？

* * *

**参考**

| 

项目

 | 

链接

 |
| --- | --- |
| 

Kintu 的社交账号

 | 

@gk\_kintu

 |
| 

Kintu 的 GitHub

 | 

https://github.com/gkintu

 |
| 

Orca 项目仓库

 | 

https://github.com/stablyai/orca

 |
| 

T3 Code 项目仓库（Ping Labs）

 | 

https://github.com/pingdotgg/t3code

 |

觉得有用可以收藏，等要选工具的时候再翻出来对照四个测试。

#多智能体编排器 #AI编程 #Orca #T3Code #Codex #ClaudeCode #开源工具 #实测对比 #终端优先 #聊天优先