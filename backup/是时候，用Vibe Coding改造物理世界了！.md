最近我有个新思路，在玩一些你乍看起来可能有些奇怪的东西，我称之为：**Vibe物理世界。** 

前几天我让agent把梵高、莫奈、雷诺阿的四幅名画，画成了电路板，然后发到了X上：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/aNEfzwzDSW9znvgbMvYwppd4umcIMQmhPjrGMGviaP5xDo4HiafOyibKMf6rgnn2xXq1LhZGyTN5Yv2T6Xnzjx2oJHAiaumW2iaH99FRUIWTfZYY/640?from=appmsg#imgIndex=0)

没想到很多人感兴趣，有人说我这是把电路板干成了艺术，有人问打一块大概多少钱，还有好几个人直接在下面蹲教程。

那就写！！！

不过得先说一句，这里面的专业知识，我是真的一点都没有。我既不会写代码，更不会画电路，高中学过的关于电路的物理知识也基本都还给老师了，图纸摆在我面前我也看不懂。

不过呢，AI时代，确实没什么不懂能挡得住一个想自己玩点东西的人。我去年在即刻上立过这么一个flag👇

![](https://mmbiz.qpic.cn/mmbiz_png/aNEfzwzDSW9vf2N4mbTQ1IdGWQnc60G7giasXicibA4hY3nlPtYibMUy6vobTRrEAxnLdAoaqFMM1hTVHjayI1em9X8CIib5OekUgxs9icZcjicGEo/640?from=appmsg#imgIndex=1)

所以到了年末，感觉是时候去整点不一样的活了，于是我就去找了找，像我这样什么都不懂的人，想做点硬件，到底应该从哪儿入手。

然后发现了一个很神奇的开源项目：**easyeda-cli-skill。** 

![](https://mmbiz.qpic.cn/mmbiz_jpg/aNEfzwzDSWibpwLt2LiaXG7pWvUMuVDddUOTJWDf587tCckLtQyIaoItcNByZcJckrAveaiabZAJgLIiaBoqvic3JRvP8fbO2pVrnJuXryNsmXRU/640?from=appmsg#imgIndex=2)

我查了查，这个skill背后是一家叫嘉立创的公司，在硬件圈挺出名的，可能平时玩AI的同学可能没那么了解。他们20年前从华强北的柜台起家，传统上就是帮人做电路板的，你把图纸传过去，它把板子做好寄给你。后来它还卖元件，帮你把元件焊到板子上，连3D打印的外壳都能做（顺便提一句，他们现在已经是个市值千亿的A股上市公司了）。

嘉立创EDA就是他们自己做的电路板（也叫PCB）设计软件，个人用不要钱，在里面把板子画好，就能接着去下单。

也就是说，画完了该交给谁、怎么变成真的板子，这些我不懂的，但是反正你交给这个产品就可以了。于是...我们只剩下画图这一步不会了。

没想到，嘉立创EDA前阵子还开放了CLI！！

顺便说一句，CLI就是一个命令行入口，可以理解为是专门给agent用的软件接口。以前画板子的人需要用鼠标一点一点画，有了它，agent就能自己在软件里选元件、画图、连线、做检查，最后把工厂要的文件也导出来。

画电路我不会，但是让agent干活我会啊！我用平时vibe coding的方式告诉它想要什么，它就自己去操作嘉立创EDA。

我先给自己整了个Vibe Coding外设：

![](https://mmbiz.qpic.cn/mmbiz_gif/aNEfzwzDSW85ibPhjQdBYDUbk5UZTXwBibHJfYFibsgFQ7iaErquVUpQrcQpCQ2lIQOTOIq8lvDroTKQN4DwcaiarbcSdzVK6ZgSJnK3ib8uAOchE/640?wx_fmt=gif#imgIndex=3)

我经常同时开着四五个agent窗口，它们干着干着常常会停下来等我点同意，所以我就想要这么一块小板子，一个灯负责展示一个窗口的状态，哪个需要我关注和决策了，对应的灯就变黄。按一下跳过去，如果长按的话就表示同意。旁边那颗键按住了，还能直接跟它说话。

开头那四幅画，也是让agent用嘉立创EDA CLI这么玩出来的。四块板子的制板文件都已经导出来了，拿着就能去嘉立创的官网下单，开头那张图里摆在桌上的样子，是我让AI先模拟出来看看的。

玩着玩着就发现，这个玩法的可能性，比我想的大太多了。以前我Vibe出来的网页、App、小游戏，再怎么好玩，也都在屏幕里面待着。**现在，我们居然可以靠说话，去造现实世界里的硬件了！！！**

整套做法我也做成了一个Skill，你装上以后，跟它说想要什么就行。

先说说电路板是个啥
---------

我自己也是最近专门为了做东西，好好研究了研究。

其实你可以理解为，你身边那些会亮、会响、能按的小东西，台灯、门铃、遥控器，拆开来里面基本都有一块电路板，灯、按键、芯片都焊在上面。

这些你知道个大概就够了，画的事交给agent。**Vibe Coding加上嘉立创EDA CLI，就能做出你想要的硬件**，你要做的事，跟平时让AI写个网页没什么两样，一共就三步。

第一步，装好两样东西
----------

一个是嘉立创EDA专业版，去lceda.cn/page/download下载最新版的桌面客户端，Windows、macOS、Linux都有。CLI已经在里面了，不登录也能画。

另一个是两个Skill，把下面这句话发给你的Claude Code、Codex、Workbuddy等agent就好了（模型尽量选强一点的）：

> 帮我装两个Skill：github.com/easyeda/easyeda-cli-skill 和 github.com/alchaincyf/huashu-hardware ，装好以后跑一下第一个Skill自带的检测脚本，告诉我找到的嘉立创EDA是什么版本。

第一个是嘉立创EDA出的，选元件、画板子、连线、导文件都靠它。第二个是我自己做的，从挑外观、配外壳，到先在电脑里玩一遍、最后怎么下单，它都能给你提供一步步的指导，把一幅画变成电路板它也会。

第二步，说清楚你想要什么
------------

就拿开头那个外设来说，我最早发给Claude Code的话，要紧的是这些：

> 帮我做一块放在键盘旁边的小板子：USB-C插电脑；上面四个灯，一个窗口一个，在干活亮绿灯，等我点头亮黄灯；再来一个真的机械键盘按键，按下去就是「同意」。我不会画电路，也看不懂原理图，元件你来选，要嘉立创能买到、能贴的。画完给我看3D图，把你自己拿不准的地方列出来。先不要下单。

里面没有一句在教它电路该怎么画，我只讲了三件事：

1、它放在哪，插电还是用电池；

2、我怎么用它，按一下会发生什么；

3、我想看到什么，几个灯，什么时候亮什么颜色。

不过有两个小细节我建议你也可以关注下，一句是「要嘉立创能买到、能贴的」，这样做出来的电路板元件都有货，工厂还能帮你焊好。另一句是「把你自己拿不准的地方列出来」，图纸我反正看不懂，但它自己哪里没把握，用大白话说出来，我就能接着问。

发出去以后，它会先问你几个问题，再给你三个外观挑，挑完就可以看着它用嘉立创EDA CLI干活了。先选元件，再画原理图，也就是谁跟谁连在一起，然后把元件一个个摆到板子上，拉好线。

我那块板子的第一版，31个元件，两百多段线，它**12分27秒**就画好了！

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/aNEfzwzDSW9T0Yg36LiaYaCk39zqQDMhGOwcvE0Q7iaLnGkicOrm7I0R4fn1YS8bNicImwU20V5Ziaw85cibyDonKaPBb2TH8iaMFQdcbDMeEwuNXI/640?wx_fmt=gif#imgIndex=4)

后来又加了「说话」键和一个旋钮，就成了开头那一块。

要是你不知道怎么描述，给它一张图也行。左边这张云朵草图，上面写着六颗暖黄的灯、天黑自己亮，22分钟以后，它就变成了右边这块板子！

![](https://mmbiz.qpic.cn/mmbiz_jpg/aNEfzwzDSWibrQGx29uCec4T8IXZAU8uiaoEeFCIopZShUhotW7T9M2ba61g8K4B2KicbQFNxXGnnSjf81BUQZODFNhbqkmHYiauhAtnzS5QKfg/640?from=appmsg#imgIndex=5)

第三步，先玩一遍，再下单
------------

你可能会有个好奇，这么Vibe Coding出来的电路板真的能用，真没问题吗？其实就像开发软件还需要测试流程一样，除了相信模型能力强，你还需要一些类似测试的机制去保证你做出来的东西可用。

所以在下单让电路板真实生产出来之前还有两道关。板子画完，嘉立创EDA会先自己查一遍，有没有短路的、漏接的。

然后，你自己也可以先在电脑里玩一遍。

Skill会照着画好的板子配一个能3D打印的外壳，再把板子、外壳和程序一起放进一个网页。**东西还没做出来，你就能先在屏幕上按着玩。** 

而且网页里跑的，就是以后要装进芯片的那份程序，灯怎么亮、按下去有什么反应，哪里不喜欢就直接跟它说。

![](https://mmbiz.qpic.cn/mmbiz_gif/aNEfzwzDSW8PeibakAbyctFRzpy5uWAjkiaAlycLekOxzq1P2O5KWoFPib0Tj3RcWAHRWkpVvv0vH5G6jnicVyD4Ldp8ElzpyY6NnEc8fZh4wOA/640?wx_fmt=gif#imgIndex=6)

玩满意了，它会给你一页下单说明，板子选什么颜色、哪些元件让工厂帮你焊，都写好了。做板子、买元件、焊接，在嘉立创都能接着下单，CLI还能替你把下单页面准备好，外壳拿去3D打印就行。**从里面的板子到外面的壳，都能真的拿到手，你Vibe出来的是一整个自己想要的硬件！**

![](https://mmbiz.qpic.cn/mmbiz_jpg/aNEfzwzDSW8UB51sokUtBsWJyT25wmsiaCO7tYE22Z2vclhUhUH2GCjJIrwgtnsSAUwcz0eaMJIMssuq7Kf1tibjCSA2IAuF49Yfy2K5iaT1qY/640?from=appmsg#imgIndex=7)

然后呢，大概要花多少钱？

这个就看你用了哪些元件，页面上会算给你看，板子一次最少做5块，像我这块，5块光板53.65元，不含运费。长宽10厘米以内的，板子这部分还能用嘉立创的免费打样券（打样就是先做几块出来试试），注册了就能领，用嘉立创EDA画的板子有专用的券，入口：jlc.com/coupons

板子到手以后，带程序的还差最后一步，像我这块，按住一颗小按键再插上电脑，电脑里会多出来一个像U盘一样的盘，照着说明分两次把文件拖进去就行。第一块建议先做插USB的，别急着上电池，会简单很多。

想看更细的步骤，可以翻翻这两个：

教程：oshwhub.com/article/article\_lbarnkya

CLI文档：prodocs.lceda.cn/cn/api/guide/cli.html

我们还能做点什么
--------

做完第一块我就停不下来了，又让它用嘉立创EDA试了20个别的点子。从零画一块，快的15分钟出头，慢的大概40分钟，加上前后几块，就攒出来这么一堆！

![](https://mmbiz.qpic.cn/mmbiz_gif/aNEfzwzDSWibALGyFATPX0K1pNntK9yOBKaaZ1vhbEyFNsWZdsZ6tL0DVnicypYf4mYakPD8ybXLukuPB5jJPxUfu8fojqxRxyld2ZYNJdQjA/640?wx_fmt=gif#imgIndex=8)

有番茄钟，有插在花盆里提醒浇水的，有挂在书房门外的「开会中」灯牌，还有想拿来跟AI说话的小盒子。

我还给自己的项目做了周边。比如女娲，我的一个开源项目，专门用来把一个人的思考方式做成Skill，我把它做成了一个能挂在包上的挂件，外面一圈放了八个人，费曼、芒格、乔布斯都在上面。

拿手机碰一下，灯就绕着他们转起来，越转越慢，停在谁那里，手机就打开谁的Skill。下次再碰，又换一个人～

而且它没有电池！电是从手机借的，手机碰上来的时候会往外放一点点能量，刚好够让这几颗小灯转起来。

![](https://mmbiz.qpic.cn/mmbiz_gif/aNEfzwzDSWibXOhTEFFdwsJib0U0JMOQAAs8MrA4wZ5gqahswjC8DDibLnBZJLUngmoeuQ4KDt7cT8wDibS3VibzCMGEw05PNktDq50USUHWy7fE/640?wx_fmt=gif#imgIndex=9)

还有小猫补光灯，两年前我用Cursor做的那个App，把手机屏幕变成一整片颜色，自拍的时候拿来补光。这回我想着干脆做个实体硬件当周边好了，39颗灯围成一圈，夹在手机边上，按一下爪子换一种颜色。

![](https://mmbiz.qpic.cn/mmbiz_gif/aNEfzwzDSW8aYatCrvQjzPZoicwzoCrtP62TPdcrK9WuvgRA0VXBsAvduxEAkib6EXMaMvMP3wHQyJXibicaUzevFA7MMQSqWvTFLMibIIY44tDY/640?wx_fmt=gif#imgIndex=10)

你要是本来就懂硬件，它交出来的就是一份正常的嘉立创EDA工程，哪里不顺眼，打开就能接着改，女娲那块打开是这样的：

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/aNEfzwzDSW9j1clrW7NSkJ2icF5M1j0bjiagnteMf6uN2KOlnia6fgk3nW1KjdxZGAvakNJDIDDbMjoB7Ync7DYsDFtLzZtdbmAAV0LLtP3xHc/640?from=appmsg#imgIndex=11)

立创开发板团队的一位工程师，就让AI用嘉立创EDA CLI画了块板子，把一块屏幕变成了电脑副屏，实物做出来了，还开源了，地址：oshwhub.com/li-chuang-kai-fa-ban/project\_tboybngb

![](https://mmbiz.qpic.cn/mmbiz_jpg/aNEfzwzDSWicicqbGONRfoOGJGkwZibaP3hsl420QjXiaOlibPc9CQ5BZ69SUMjB6lWZf9nVqIjyrPEDia4vUeO0V8IbfqkQGzp6sdC77TXIGvF1E/640?from=appmsg#imgIndex=12)

你要是在公司里做产品或者运营，也可以拿自己产品的logo试试看，做一批能发给用户、发给同事的小周边。

电路板甚至还能拿来画画！！
-------------

不过我自己最想先拿到手的，其实还是开头那几幅画。单纯就是美～我都已经迫不及待想回国把它们做出来了。

所以，电路板怎么还能拿来画画呢？因为一块板子本来就是一层一层叠出来的，底色是一层油墨，白线是印上去的，金色的地方是露出来的铜箔，上面再镀一层薄薄的金，这道工艺叫「沉金」。

下面这张动图，用的就是开头那幅金发女孩的制板文件，你看，把白色那一层关掉，她的脸和裙子都没了，头发还在，也就是说，她是真的有一头金发哈哈哈。

![](https://mmbiz.qpic.cn/mmbiz_gif/aNEfzwzDSW9Hkh5kIQdXcY0AsnT2o6CkPoeU2qnL0IJL0R3UiaDnAOiafQP0wU2gjVMqJeVLUXxaAYSCJyr7N6SFw0NMV71QiczATd364HltrQ/640?wx_fmt=gif#imgIndex=13)

开头那四幅是这么来的。

我自己很喜欢逛美术馆，前几天在X上看到有人晒自己收到的礼物，一块画着葛饰北斋《神奈川冲浪里》的电路板，浪尖上飞出去的小水珠，居然就是板子上的小孔，我马上就把帖子丢给了Codex：

> 这个很有意思！我们能不能用电路板做别的名画？梵高或者莫奈、雷诺阿的画，我们试试效果！

Agent直接给我出了好几个选择让我挑，挑完之后它自己找到了对应的画作文件！

现在绝大多数好一些的模型都有图像理解的能力，都可以阅读原画，然后用嘉立创EDA CLI一笔一笔画到板子上，哪里用金色，哪里用白色，也都是它自己定的。

你要是也想玩，一句话就够了，喜欢哪幅画，直接跟它说名字就行。

X上还有人问，能不能加上灯效？我回了句当然，转头就让agent把《星月夜》又画了一块新的，做出来以后，白天是这样的：

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/aNEfzwzDSWibicc7EmgbyejCc4F6vnhqfiaCWgKicjMpsI53kcYj5J24V01GNJ8Vcgsc0vab8liaFqBCSWH5EeeNI179EzPg1MTxZKfrfR4AfBLU/640?from=appmsg#imgIndex=14)

天黑了插上USB，月亮、星星，还有村子里那些小窗户，就都会亮起来！！

![](https://mmbiz.qpic.cn/mmbiz_jpg/aNEfzwzDSW8Y0ojAd6niba50APjytiaIpdrqH10dc1ial6IGDRNEPvksuSopBDgsCXn2eLcZXVHzicSyQPXibjEwunCRJIWNly2c5H1ICgcYHicsk/640?from=appmsg#imgIndex=15)

所以**亮不亮灯，两种都能做**。不亮的就是一块板子，连电都不用通，摆着就很好看。要亮的，画的背后会再叠一块灯板，像这块《星月夜》，上面有23颗小灯，都可以在设计的时候规划好，到时候丢给嘉立创焊好就可以了。

至于打一块大概多少钱，我当时看完那四幅画的效果图，紧接着问的就是「确定都可以做出来对吧？并且可以直接购买？」，它就真的去嘉立创的下单页试算了一遍，一次最少做5块板子，一块大概40元左右，像《小艾琳》，选哑黑色、沉金，5块板子一共185.88元（不含运费和木座）。会亮的要多做一块灯板，再让嘉立创把灯焊上，价格会再稍高点。板子到手，配个小底座就能摆上了。

以及，下次你跟朋友去逛美术馆，可以偷偷关注下他在哪幅画前面站得最久。等他过生日的时候，送他一块电路板～

画画也就是我刚好玩到的一个，用电路板改造物理世界，可能还有好多创造性的玩法，都可以慢慢去摸索。

你想做个什么
------

哦对了，嘉立创EDA最近还在办一个AI驱动硬件开发工具生态热身赛，你要是想从零做一个帮AI画板子的Agent、Skill或者小工具，可以报名试试。奖池超过百万，做完就有奖，报名和提交都到2027年2月12日，入口：oshwhub.com/activities/ai-hardware-tool-ecosystem

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/aNEfzwzDSW9WhicFiafIRdic1rJBRTzwsXZP6ibXbHAAroBV59jgGnJM9bhD08RzibVeke88rxHQ1vZlt8CxNYQVmribUnGQoqc91YwYut5BdaPVU/640?from=appmsg#imgIndex=16)

我之前vibe coding做网站做app的时候，提过一个我个人的观点。我一般开发前也不做调研，不考虑别的用户，常常是纯粹为自己的体验做优化。

做软件可以这么任性，但硬件以前不行，就为了一颗只有自己会用的小设备，去学电路、学画板，怎么想都不划算。所以这次最让我兴奋的其实是这个，哪怕全世界只有我一个人需要一颗「同意」键，它现在也可以被做出来。

至于去年立的那个flag，拖到年底，总算是没有完全食言...这些图纸现在都躺在我的文件夹里，就等我下单，把它们变成桌上真的东西了。

你最想做个什么样的小硬件，欢迎在评论区聊聊？要是觉得这篇对你有点用，也欢迎点赞、收藏、转发～

**是时候，用Vibe Coding改造物理世界了！**