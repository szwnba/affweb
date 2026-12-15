![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owEQnIz47wOCta5XveSQ53EfNMK1wdxj4lh0iaooMLyRs1ibQwkOSKok82zZA0Q3t7FSdPBickg2Vntowo6Ilejl2jNzxntE4sxohI/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=0)

也许，

**AI时代，每个人都可能是这个世界上最薄情的老板。** 

今天Claude 牛逼了，那我们就用Claude；过两礼拜GPT大杀四方的时候，那就开始用Codex；再后面Gemini雄起了，那对不起，我从没黑过反重力。

没错，这说的正是在下。

甚至有的时候，我经常还会显得乐此不疲。

为了能够让我丝滑切换不同的Agent使用，我甚至给自己做了一个Agent 工作台，叫Aegis，不知道啥意思，是GPT5.2取的。

当然现在有个流行的说法叫ADE，也就是Agent开发环境，anyway，

我仍然喜欢称之为工作台，听上去更明白一点。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owE7ch0cLJcoZCnmPZhiaJc8cMHcpRIebJyHugbmorrib7gAmS4H7ONyAShe1KxsGHy0Df67v2A5oicNI8JdBm0liaXOvoibC9gGfjwk/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=1)

但我用着用着也渐渐发现一个问题，

我这是把不同的Agent放在一个地儿了，但是也仅仅只是在一个地方，

它们的上下文、对我的了解，对项目的了解，都不相通。

* * *

最近我试了一个叫Memmy的跨Agent记忆的个人桌面端AI Agent。

它本身既是Agent，又是一个记忆中枢。

它能把分散在不同 AI Agent里的对话内容整理提炼成有用的记忆，让所有的 Agent 都能复用，不耽误任务。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owHdh2AAZia2ONH4N1tVObuVnXMoIlNZSNWn9zRGGNOXibN1XiaPn8eK81FdVnVoicz3RVKE6Me0rR0k6JbOnDryz2c7evicjRPsHAzo/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=2)

正好Aegis 上有个挺烦人的问题，我就用它试试。

这个问题是，在我的工作台里，Codex 有时候干着干着，会停下来让我选个方案。

可有时候它明明在等我选，底下那个发送按钮状态还没显示停。 我想回它，连个能点的选项都没有。

于是我跑去问Codex，我是不是压根儿就没把Agent向我提问的卡片接进去啊？

![](https://mmbiz.qpic.cn/mmbiz_png/lcHaf4h5owE2zHHaMt9OV8vd0JAfWZaqibC5XvbnMnuiamMzeeAiabavxicUTwzcDSyYkQNCDG4IRMnjPYtM0ic3QFM5jq7nnINicarlgicpB7Be4Q/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=3)

查完发现，接了，但是漏了一种情况，原来Codex 可以一边干活一边等我答复。这种时候，Aegis 把选项给弄丢了，只留下了一句问话。

然后我切到 Claude Code，新开了个对话，问：

**“我刚刚在这项目里说啥了？”**

美妙的事情发生了，

![](https://mmbiz.qpic.cn/mmbiz_png/lcHaf4h5owFzj1nriaoUDhYEeK1zmUmx2Nvy7M93oyHyPC0ePdeHgmZD9GPUQejHkpj3oKNM3lpqwe8SRVJejKYcq11vfmSC1IYfa9b0mMVY/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=4)

它直接丝滑通过Memmy帮我续接上了上下文。

可以看到我即使没交代任何的背景，哪怕是换了不同的Agent，但是上下文也是连着的，它完全知道我刚刚问了什么内容。

等 Claude Code 帮我把这个bug修复但是还没跑测试，又正好会遇到没额度的情况，我就可以跑去 WorkBuddy，调用了 Memmy 的 `memmy-resume`，跟它说：

“继续把刚刚的任务跑一下测试，然后截图给我”

![](https://mmbiz.qpic.cn/mmbiz_png/lcHaf4h5owF0ugesXxC28OptuV943Vue9aibWMCkfADLticFAuQDbe8cO5IeosHplL7x8pp5GhRviaiax2Msdq0yhjTxx150duxn5TXwEibDvLEI/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=5)

它会帮我把刚刚说过的任务都列出来，然后问我要继续进行哪一个。在我选择之后，继续帮我跑完整个流程。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owGdA9LSPcGYd8mxz7nzibiaXNYJmwW0c6P7UPlYxNZt8yMZtYd3WvRM0GLX0BB3X9H98Gce3EcWYj0FRR43TrB8pkaACdqLpzdMA/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=6)

整个过程中，我也没有向WorkBuddy 说明刚刚那个任务到底是个啥任务，但是整个对话就这么靠着Memmy的神技，顺畅的延续下去，做完了。。

也就是说，有了Memmy，可以随意换不同agent完成任务，也不用担心要费劲巴拉的给每个agent都交代一遍细节。

* * *

顺便，在Memmy客户端上，可以看到自己这台电脑上到底装了多少Agent。

我在设置里，选择跨Agent接入，同步了以前的，

点击同步消息之后Memmy就会开始采集你在各个Agent里的消息记录，形成对你的记忆。

采集完成之后我们可以直接点击到概览里，就可以看到Memmy根据提取的对话消息，形成的记忆有这样一个分布。

![](https://mmbiz.qpic.cn/mmbiz_png/lcHaf4h5owEH4LnoveuZFPB4icvuV9UiaOCLYzaBrD1tna9BzxbsKF7oMMbrUeNs8XGQTz9gu6ZsbsfZKfMmhG7X5DrrwZLGpVXWyMCOyzSWo/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=7)

光 Codex 就有 1391 条，Claude Code 493 条，反重力 251 条。

然后整个记忆分为三个分层。

**第一层L1，是记忆数量。** 

这是最简单的，被认定为L1层的内容，就是最原始的记录对话内容。

**L2 层则是经验。** 

这是Agent 在反复任务里总结出的经验，比如CI测试失败时应该如何诊断与修复。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owFJe4K3BwspW8vZueY5Wx4ftSFVJzDibRHRk0nJicNKBUgJvcOXek1HWqZ9MF11IsNrf3iaFSKNAQSGszCg2aW975xDfdDZFxMicr0/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=8)

**再往下一层，L3，则是场域认知和数量。** 

这是Agent对工作环境的整体认知，有常用工具、文件布局，反复出现的约束等等。

举个例子，比如我这段时间让Agent帮我开发我的bb-video Skill，

![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owF04Y3B2p8KkhgnYOns9ISXoQG1byyBW6piaVcDtASaKV0vjWVtYr3hga3rJBOUoG8nB7ddjfwtFos63kbd7QgbZ4Lzw21UtLn4/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=9)

Memmy就会建立一个对这个项目的环境画像。

那除了这三层记忆之外，还有两个非常重要的是，

**技能和用户记忆**。

技能数量是指在你和Agent工作的过程中，Memmy发现的可以重复调用的沉淀的能力。

比如开发应用的话，经常会让Agent帮我完成一系列发版要做的操作，比如核对版本范围，等待CI通过、失败了要重跑、推送新版本等等

那Memmy就会自动给我沉淀出这方面的Skill。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owFAZyAp1Q5ibfRkz6Tic7V36N5YNCdfahyibHjcsUUQODou6l0kuuuhumU51gicnLnNiaD6CicRcdibmicfDDMzY3Wj9VG4cBXy3kk16mE/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=10)

用户记忆就更好理解了，就是用户在跟Agent对话中表现出的事实、偏好和喜好。

其实这倒很像我原来想在Aegis里做的一个事情。

就是每干完一件事儿的时候，能不能有谁在后面，顺手把这次踩过的坑给沉淀下来，下次再遇到的时候，就不会踩进同一个坑里。

我自己的一个想法是，

**一个 Agent 今天能帮我做多少事，取决于它有多聪明。而明天它能从什么点开始工作，很大程度上取决于它还记得多少。** 

* * *

当然，Memmy上还有一个很有意思的玩法，天然的解决了不同机器，不同Agent编排的问题。

我让我自己这台笔记本上的Memmy，称之为Bubble ，写了个贪吃蛇，想让 Mac mini 上的 Codex 帮忙看看。

只需要在创建项目的时候开启项目协作，然后发送邀请链接让对方加入即可。

![](https://mmbiz.qpic.cn/mmbiz_png/lcHaf4h5owGwYVKEHsghx2tS5a4Om1Be1LZtv3SicSIpRrDvoIufaqcxeySDgZQoFPjuCVdflJIVazghsMaf1O2Me6SrNyaunaS89r2Xia6CE/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=11)

等到加入之后，就可以看到这个项目空间里已经有两个成员了。

![](https://mmbiz.qpic.cn/mmbiz_png/lcHaf4h5owH6hj521KQUgEU70EuXaPrzO6ia6xsNzZ1sN5h9UuQDoutdv0kKQt4zUlhREYPibrtwBib4Ob182f7LdSkXic9PArfWsGST1zYmicT8/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=12)

我可以在我自己这台笔记本电脑上请求Macmini上的BB来协作，让它帮我优化这个游戏，

![](https://mmbiz.qpic.cn/mmbiz_png/lcHaf4h5owGkBIvU7z8130sHfXLUJmk2BG7kYUTx6Tmh2RfSZ7iaPiaW7ib5C7icNd2F5iaHXFMBHVnWUJIpUQTPlIDGFjw64hn3IUUdovrbEsyk/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=13)

然后Memmy会有专门的技能，帮我从向Macmini 上的Memy 发起请求。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owEg8iaFicdMZ9UHISeObrcD0HlCMsQTPC5aD4xQNbTqmmn6vvzxFe2mRhdkChKc1IEMP39qCvMXPx0IOXqAFcEJ01LaAwK0ibbcYU/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=14)

而Macmini上不仅可以选择用Memmy内置的Agent帮你处理，也可以用自己环境所有的其他Agent 帮你处理。

自动读取到了Codex，就可以选择它来执行。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owEMOQ3Od4U2Kcw1hQOnv4ia0rl6Wozyl4fdWehhfkLYjXsLRvO4KsibvukGNaxjfbPfEt925QF6DBoFbB867YLcEl7J6TVA6z0Js/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=15)

选择好授权时间之后，就可以在协助的Macmini侧看到这样一个卡片。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owGafCy9FYJLuuqZicaCgqiaALkXic10vRGyUUkYS7vQYBlmzwNY4oFwT1Q0bsIiaCr4QT1t0frbwZTUMujBPRBpqJqzBnkiaxnSkJKw/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=16)

然后我们要做的事，就是耐心等待Macmini上的codex 完成它的任务就行了。

等他完成之后，它会把任务再递交回我自己这台笔记本上的Memmy Agent。

![](https://mmbiz.qpic.cn/mmbiz_png/lcHaf4h5owEZptyIZuulTNRBgawEbZicwnlQl30djlHibWtXLAJSOxQWWSiaO2rJgz1NYFicRbTpZ22JfyTItlvBJC9XT2ibNTCJ7aXMYvS2fjYA/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=17)

它会明确指出协作者BB在他的电脑上查出了哪些内容，然后就会按照这些建议进行修改。

其实从这个角度来看，Memmy 也不仅仅只是一个记忆中枢的作用了，更像一个Agent 工作台，它能把各个机器上的Agent都能串在一块儿安排协作。

* * *

那既然都是Agent 工作台了，

Computer Use 这种必备的一大利器肯定就不用多说什么了。

在设置里，选择电脑操控。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owHXboIoHAkJhsWGicvciaCole0aJvxFw1Vdv52PCwdtEauAZZJEicfVbAHOXFEROD8rQnl0QgauQovs4NC7anlF59d2BPAHTPUUtE/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=18)

然后按照要求把该勾选的都钩选上，需要的插件都安装上，就可以愉快的使用电脑操控功能了。

还有一个电脑历史记录功能，也非常有用，之前在codex 上体验过几次。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/lcHaf4h5owHbj7KfhaxIYIcwyZ5KSSF0VHt7OJoXficmt7b6WcrVNElynOpGxFX2Yv9hUpUa2JXTMPrsTtRhdqGibthl1OX5XV35ia3j2pR6CI/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=19)

开启授权之后，Memmy 就会把刚才查过什么、改过什么内容、事情做到哪一步都可以从记录里找回来，做完的流程也可以整理成下次可复用。

* * *

最后再写点什么吧，

随着模型的能力越来越强，我发现我跟Agent的沟通交流的方式也在越变越简陋。

很多时候，我自己稀里糊涂地描述了一大堆连我自己都没太想明白的需求之后，还会在最后非常理直气壮地补上一句，

**”你懂我意思吧？“**

但有时候想想，

它凭什么懂我意思呢？

一个共事了三五年的同事，可能是只需要听你把话说到一半，就知道你接下来想说什么。

我们通常管这个东西叫默契。

而默契这个东西，说到底，是需要两个人一起浪费掉相当长的一段时间，才能慢慢培养出来的。

就拿我自己作为一个创作者来说，

一个作品，最终呈现在大家面前的时候，通常只有一个版本。

但在这个版本之前，还有几十个甚至几百个被我否掉的版本，以及我为什么要否掉它们的理由。

这些东西，可能才是下一个接手这个项目的Agent最应该知道的。

这也是为什么我会对Memmy感兴趣的原因。

就像我前面说的，

**Agent 今天能帮我做多少事，取决于它有多聪明，而从今往后的每一天，我和他们从什么地方开始工作，很大程度上取决于它还记得多少。** 

某种程度上，Memmy做的，就是为明天的工作而做准备。

以上，

**若觉得内容有帮助，欢迎点赞、推荐、关注。别错过更新，给公众号加个星标⭐️吧！祝您在2026年里天天开心，快乐，身体健康，万事如意！期待与您的下次相遇～**