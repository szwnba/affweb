大家好，我是狂师。

2026 年走到现在，Agent Skill 已经成了 AI 圈的标配，Claude Code、Codex 这些编程 Agent 都认 SKILL.md 这一套，各家仓库里挂的 Skill 一个比一个多。

最近在社区上看到有篇文章问了一个很扎心的问题。

**「想给 Agent 攒几个自己的 Skill，坐下来才发现，最难的居然是把自己每天那套操作完整回忆出来。」**

这个问题我是真的感同身受。我自己沉淀 Skill 也是这样，对于一些帮你自动干活执行类的Skill，格式模板好办，费劲的是开头那一步，哪一步先点哪个按钮、参数填什么、碰到报错怎么绕，全靠自己脑子回忆，漏一步，AI 照着跑就得卡在那。

其实这事有条更简单的路子。你本来每天就在做这些操作，你做一遍的过程，其实就是完整的答案。

而今天给大家分享一个微软官方开源的项目：`skill-recorder`，它干的就是这件事，让你不用写 Skill，录一遍就行。

![](https://mmbiz.qpic.cn/mmbiz_jpg/UzsCVuwOnvSAE2CLH4mKWiarmP8H6OjBWuHDrEem2OKMR5c4IoZ1HpoiaFlzaiafPo6TeuSjVpKLvZC2wibJJ1cBhNqEqTdgFhTAGic5kOOvnYmY/640?wx_fmt=other&from=appmsg&watermark=1#imgIndex=0)

这个项目，如果你第一次听说，就暂且先记住几个关键信息吧：

*   • 项目名：`skill-recorder`，微软出品，今年 7 月底建仓，9 月中旬放出第一个公开版本，目前在 GitHub 上已经有快 6K star，TypeScript 写的，MIT 协议，最新版本 v0.9.4 是 11 月 23 日发的，光 11 月就发了 6 个版本，更新很勤
    
*   • 干活方式很简单，就是直接录下你屏幕上亲手做任务的全过程，全程本地存，再交给 GitHub Copilot 这类AI 把这次操作还原成一句意图加一串有序步骤，你确认后一键生成 `SKILL.md`
    
*   • 产物两种形态，要复用的做成 Skill，要定期跑的挂成 Automation，主要给微软自家的那批 Copilot Autopilot 用，Scout、Cowork、Copilot Studio 都认。
    

![](https://mmbiz.qpic.cn/sz_mmbiz_png/UzsCVuwOnvTxic7gDMJMwgmrMibXF8iabRIzXMyc2Ldib5icpnoMHo8icDyELIC5dQbArVicJj1E41KP8nvFVicpuGSVKtE2xrjYRe242kFQycuJT70/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=1)

比如，你按下录制，在管理后台亲手处理完一张工单，从打开后台到点提交，中间还顺手查了两个页面。点一下 Analyze，它把这段录屏还原成「处理一张工单」的意图，下面跟着六七步有序明细，每一步干了什么、在哪干的，写得清清楚楚。上面这张图就是它分析完的样子，左栏是会话列表，右栏是还原出来的意图和步骤。你核对一遍，哪步不对点开就改，然后一键生成 Skill。

下次再遇到同类工单，Agent 拿着这份 Skill 自己就能走完全程。

快速上手
----

**1、先安装。** 

它没有安装包，需要通过源码来构建。

打开仓库的 latest release 页，找到 Commit-pinned installation，把对应系统的那条命令整段复制，粘进终端回车。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/UzsCVuwOnvQA0F2ouDaKsmdDY3XUpXJMYma2n2LkODsFniceMaqrMfoJfHTFxNUavDLk14ENfnLsBVY3C8QFYjSbjOQMUulib0iaia9kib1eiban4/640?wx_fmt=other&from=appmsg&watermark=1#imgIndex=2)

我实测下来，第一次差不多用了3～4 分钟左右才装完，终端日志里能看到它下载指定版本的 Node 运行时、在本地把源码构建成应用，最后落到 ~/Applications 的 Skill Recorder (Source)，桌面和启动台都有入口。

`commit="f4f9e2b6ac58f71da8e2bbd9fde34e65390a7ae8"; curl -fsSL "https://raw.githubusercontent.com/microsoft/skill-recorder/$commit/install.sh" | SKILL_RECORDER_COMMIT="$commit" bash`

![](https://mmbiz.qpic.cn/mmbiz_png/UzsCVuwOnvSyqrzibEPRP7QpDjkA93ErzibOtwAB5PlXMECVsEwBbHmfuzyXFCtcRoHpE7GJJySIicbMMH11BqbeFbYlEUdxBiaj6cACiaVpc44M/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=3)

**2、启动 App。** 

第一屏就是录制窗口，大红按钮加计时器，红按钮旁边那个文件夹图标是用来导入现成录屏的。底下两项就绪检查我截给大家看，Copilot runtime 一项它自动认出了我登录过的 GitHub 账号，advanced protection 显示 on-device，密钥和隐私信息的本地扫描默认就是开的。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/UzsCVuwOnvS0gMh5LFgrX6YHibeuh0HMnFzMNfeJ9zUhVVFW5TZx2O3AWRz3W6MduLzpaclehK3YRmSBjpWGBAibgqP2V20B225yfyibXj5eVw/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=4)

macOS 第一次录之前，去系统设置里给屏幕录制权限勾一次。

**3、开始录制。** 

按 `⌘⇧R` 随时开录，然后该干嘛干嘛。它在后台记的东西不少，应用和窗口的切换、浏览器里打开的地址（这条 macOS 专属）、复制过的文本预览、屏幕画面、你嘴里说的旁白，还有你在它自带的终端里敲的每条命令和输出。旁白转写用的 Whisper 模型直接在你电脑上跑，屏幕视频是屏幕有变化才存帧，不占多大地方。

**4、分析和构造。** 

干完活点 Analyze，GitHub Copilot 把整段时间线重建成一句话意图加一串有序步骤，你核对，改措辞、调顺序、增删步骤都行，改到读起来对为止。点 Create 拿到 Skill，顺手还能挂成定时或事件触发的 Automation。

几个容易翻车的地方：

1.  1. **命令要从 release 页整段复制。**  文档里的模板带着占位符，照抄会报错，release 页里那条是现成的，Assets 里的源码 zip 也不是安装器
    
2.  2. **首次 Analyze 前要配 AI 连接。**  登录过 Copilot 的会被自动识别，用 API Key 的去 Sessions 里的 AI connection 配，OpenAI、Anthropic、Azure 都行，模型要支持图像输入和工具调用
    
3.  3. **敏感信息别进录制。**  密码、token、API Key 这些，录的时候别打别念，点 Analyze 录制内容会送给你选的 AI 提供商
    

和传统 RPA 的差别在哪
-------------

老 RPA 的路数大家都熟，把人的操作录下来，回放的时候按坐标原样再点一遍。界面不动，它能跑，按钮挪个位置、中途弹个窗，流程当场就断。

Skill Recorder 生成的 Skill 走的是另一条路。按它的设计，宁可走 Agent 自己的原生工具，官方举的例子是 `gh` 这类命令行和 `web_fetch`，也不把你那几次点击原样重放。比如你录的是一次压缩视频的操作，它还原出来的步骤里没有「点了哪个菜单」这种描述，是让 Agent 直接调 FFmpeg 这样的命令行工具去压，路径和参数按当下情况自己拼。

README 里有句话写得很直白，你录的是提交一张表单，它要教会 Agent 的，是提交这类表单。

挑几个维度对比一下：

| 

维度

 | 

传统 RPA

 | 

Skill Recorder

 |
| --- | --- | --- |
| 

记的是什么

 | 

操作步骤和坐标

 | 

一句意图加有序步骤

 |
| 

怎么执行

 | 

回放点击

 | 

Agent 用原生工具，命令行、API 优先

 |
| 

界面变了会怎样

 | 

流程当场断

 | 

步骤还在，Agent 自己找路

 |
| 

产物

 | 

流程包

 | `SKILL.md`

，各家 Agent 都认

 |

一句话，RPA 照搬的是你做过的那一次，它记下的是你想干成的那件事。

两个上手小案例
-------

**案例一，网页后台的重复操作。** 

提单、导报表、发文章，这类固定流程最适合录。⌘⇧R 开录，浏览器里把流程走一遍，停止，Analyze，把走岔的那几步从清单里删掉，Create。下次直接对 Agent 说「把周报导一遍」，它照着这份 Skill 自己走。

**案例二，把终端里的活挂成定时任务。** 

录制期间从悬浮条打开它自带的终端，比如把批量压缩视频的 ffmpeg 命令跑一遍，Analyze 重建出来的就是命令行步骤而不是点击，Create 时选 Automation，每周定时压一轮，不用再翻 history 找上次的命令。

几点注意事项
------

**思路是真的好，但有几个坎得先想清楚。** 

**第一个坎是隐私边界。**  录制全程在本地没问题，但 Analyze 那一下，事件时间线、屏幕截帧、旁白文本会一并发给 AI 提供商。

**第二个坎是泛化靠推断。**  从一次示范里判断哪个值是固定的、哪个值每次都变，本质是 AI 在猜。猜对了叫泛化，猜错了就是把这次的特例学成了通用规则，所以生成后的核对这步不能省，官方也是这么要求的。

**第三个坎是成熟度。**  版本还在 0.9.x，没到 1.0，Windows 和 Ubuntu 侧的验证时间还短。拿来试水、跑轻量任务没问题，想当团队级的自动化平台，再等等。

测试同学能拿它干什么
----------

*   • 环境准备、造测试数据这类每天重复的操作，录一遍固化成 Skill，下次让 Agent 照着干，你腾出手干别的
    
*   • 提测、回归巡检、发版前检查这类固定流程，挂成 Automation 定时跑
    
*   • 团队里的操作 SOP，老员工录一遍加一段口述，新人的 Agent 直接就会，比翻文档快
    

最后BB一下
------

这款工具值不值得装，还是取决于你平时这些活有多少固定套路。如果你手上有一类重复的电脑操作，套路清晰、愿意录一遍教给 Agent，套路越清楚，录出来的 Skill 越值钱，纯靠临场判断的活，录了它也学不好。

但不管用不用，这个项目也有两个思路可以借鉴。

*   • 一是**示范一次就是完整的知识输入**，操作经验最难传的就是那些说不出口的隐性步骤，录屏加 AI 重建，比人回忆着写文档靠谱得多
    
*   • 二是**自动化别绑死界面**，能走命令行、走 API 就别回放点击，放到我们自己的自动化测试上一样成立，UI 自动化最脆的地方就是绑死在了界面上
    

GitHub项目地址：

`https://github.com/microsoft/skill-recorder`

我是狂师，公众号长期分享 AI 提效实战与测试开发技术干货。

最近，我创建了一个「**AI测开进化圈**」知识星球，聚焦 AI 测试方向，交付的是能直接用的AI提效工具包、Skill自研技能包、AI 面试刷题、路线带学和全年答疑，AI测试全套Skill。(全都是自研)

![](https://mmbiz.qpic.cn/mmbiz_jpg/UzsCVuwOnvSWF5ibEvxfjvLgQiaDKzOib6SAK7Ju4iaicykul9iax76Sruicawcrl4hs5y2EYpJ5OR9DIjRTX6tHK2ceh4WJ0zviajDvOOyCB6MGAas/640?wx_fmt=jpeg&from=appmsg&watermark=1&wxfrom=5&wx_lazy=1&tp=webp#imgIndex=10)

想踏实学 AI 测试、不靠东拼西凑浪费时间的话，相信我，直接冲。