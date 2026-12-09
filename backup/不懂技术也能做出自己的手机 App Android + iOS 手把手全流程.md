手把手教程

Android + iOS

零基础

约 3,745 字

阅读 9 分钟

6 节 · 6 图

从一台空电脑到 App 装进别人手机：四样必装的软件、那个必须勾上的 AVD、iOS 的七天签名、Google Play 的 12 人 14 天，去哪下、哪个勾要打，都在这儿。

以前想做一个 App，第一件事不是写代码，是装环境。

Git、JDK、安卓 SDK、模拟器组件、IDE 版本对齐，再往后还有签名证书。这一串装下来，很多人就停在这儿了。

现在这一整段，被砍掉了一大半。

你不懂技术也能做出一个属于自己的 App——这话搁几年前像招商广告，现在它更像一份操作说明书。

下面这份就是。从一台空电脑开始，到 App 装进别人手机里，每一步都写清楚：去哪下、装的时候哪个勾必须打、哪一步容易翻车。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZvFKnbhy7GLzS6OkpRhEN7AJPJ6jDzx9ksHS6rEhV0fUuSnyRI44xgqpwREeIEtGDiaw5TPR1j8FoGHL4uQcPbicl217WiapKFb6xGnS2ghKno/640?from=appmsg&watermark=1#imgIndex=0)

FIG.01

以前这一摞要装一整天，现在折成了一句「你要什么」

SECTION 01

一、开工前，先把这四样装上

四样东西，缺一样后面都走不通。

第一样是 Git，用来管代码、把项目传上 GitHub。Windows 版下这个：git-scm.com/download/win，一路下一步，不用改任何选项。Mac 装上 Xcode 之后自带，不用单独装。

第二样是一个 AI 编程工具。这篇用 OpenAI 的 Codex。Claude Code、Cursor 或者dsh也一样，逻辑完全相通，挑一个顺手的就行。

第三样是 Android Studio，谷歌官方的安卓开发工具，免费。

下载后一路点下一步，但走到中间某一步会停下来问你——那里有一个叫 Android Virtual Device 的勾选项，必须打上。

它是模拟器组件。不打，后面就没有手机给你跑，AI 也没法自己开模拟器做测试，你想想看，等于把最省事的那一环废掉了。

第四样是一台安卓手机，任何品牌都行，用来做真机测试。

四样齐了就能开工。

01 · GIT

Git for Windows

https://git-scm.com/download/win

Mac 不用单独装，装完 Xcode 自带

02 · AI

OpenAI Codex

https://openai.com/codex/

Claude Code、Cursor 走同一套逻辑

03 · 安卓

Android Studio

https://developer.android.com/studio

安装中途的 Android Virtual Device 必须勾上

SECTION 02

二、Android 这边：从空文件夹到手机上亮起来

打开 Android Studio，第一次会问你怎么配置，选 Standard。它会自己把安卓 SDK、模拟器工具这些装好，不用手点。

然后新建项目。

点 New Project，模板选 Empty Activity，后面括号里写着 Jetpack Compose。

这个选项不是瞎猜的。谷歌现在推的就是它，安卓官方文档里 Compose 已经是最优先的路线。

接下来它会让你填几样东西。

项目名随便起，我这里要做一个提醒 App。包名也可以随便填，有域名就填域名，没有也不影响。

然后是安卓 SDK 版本，也就是这个 App 要兼容哪些安卓手机。查自己手机版本的办法：设置 → 关于本机 → 版本信息，那里写着安卓版本号。

自己一个人用，选跟手机对齐的高版本就行。想让更多人装得上，就往低里选一档，兼容更多机型。

填完点 Finish。

第一次建项目会慢一点，右下角在跑 Gradle Build，那是在下载依赖。其实吧，等进度条消失就好了。

空文件夹

→

Hello Android

接下来建一台模拟器。

右侧边栏找 Device Manager，点加号，创建虚拟设备，选默认的 Pixel 尺寸，一路 Next、Finish。

顶部下拉框里选中刚建的那台，点 Run。

屏幕上出现 Hello Android，环境就通了。

到这一步，准备工作结束。

或者这一步你也可以让AI帮你完成，你提出需求例如：「我要做一个记账的手机App，你帮我安装一下所需要的工具」

![](https://mmbiz.qpic.cn/mmbiz_png/ZvFKnbhy7GKXq1s4CVibqyK7XN46AoFEX0LjPXFc9pYSpyicyMx2IcekJvxWYM8JLcnFvrSUyaB7qfibFictlB5M3IgFDLDMfBbgia5lcHo735m0/640?from=appmsg&watermark=1#imgIndex=1)

FIG.02

Android Studio 装完就长这样：左边写界面，中间实时预览，右边能直接问 AI。图片来源：developer.android.com/studio

SECTION 03

三、动手前先让它问你，别急着让它写

这一步最容易被跳过，但它是整条流程里差别最大的一环。

打开 Codex，新建一个会话，在选择项目那里点新建，把刚才 Android Studio 建的那个项目文件夹添加进去。

然后别直接说需求。先把计划模式打开。

原因很简单：我们对自己想要什么的描述，通常是很模糊的。

比如我最初就只有一句话——我想做一个提醒 App，离家的时候提醒我带东西。

这句话里没有一个技术决定。

有个叫 grilling 的东西能补上这一段，中文一般译成「拷问」。它是一份技能文件，放进 AI 编程工具的技能目录，用的时候在对话里点名调它。Codex 的目录是用户文件夹下的 .codex/skills。

它的原始版本由 Matt Pocock 发布在 skills.sh 上，搜 grilling 就能找到；也可以直接拿现成的 SKILL.md 放进目录。

SKILL · GRILLING

grilling 技能文件 · SKILL.md

github.com/javalyhn/wraith/blob/d62bc1de03e26eb2857bd9c8252f6b3cc6a86a22/src/main/resources/skills/grilling/SKILL.md

原始版本由 Matt Pocock 发布在 skills.sh，搜 grilling 即可

它的作用就三条。

01

一次只问一个问题，等你答完再问下一个。

02

每个问题都带着它自己的推荐答案和理由，你只需要说同意，或者改成别的。

03

能自己翻文件查到的绝不问你——你项目里用什么框架、目录长什么样，它自己去看。

三条里最狠的是第一条。一次抛五个问题过来，人会开始并行思考，每个答得都很浅，没一个答得透。

那次它一共问了我二十五个问题。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZvFKnbhy7GISzDlun12SZuPk5znic73Zyicr6QFeTmL3PbURdVjKYbmTCDMLWBqOUfTDsWTzcxJZLpWpMd641CAJyibuANqrKKMbnzj2uy72Z8/640?from=appmsg&watermark=1#imgIndex=2)

FIG.03

它一次只拉开一格，所以每一格都答得透

第一版给谁用、提醒方式要哪一种、能不能接受 App 在后台一直挂着、手机从家里 WiFi 上掉下去之后隔多久算真的走了。

答完这二十五个，它给出的方案是——把「手机断开家里的 WiFi」当作离家的第一判断依据。

它比我能想到的都合理。GPS 一直开着费电，地理围栏在室内会飘，蓝牙信标还得再买个硬件。WiFi 断连这玩意功耗几乎为零，在「人真的走了」这个场景里误判率也不高。

这一条不是想出来的，是问出来的。

计划写完之后先看一眼，哪里不满意就让它改。确认了再点实施。

接下来你可以去泡杯茶。

它会自己认出电脑上装好的模拟器，把应用装进去跑测试。中间会停下来让你按提示开几个系统权限，剩下没怎么插手。

真机那边四步，全是系统设置里的老流程。

01

设置 → 关于本机 → 版本信息，点版本号连点七下，开发者模式就开了。

02

回去进系统设置，找到开发者选项，把 USB 调试打开。

03

插数据线，USB 连接模式选传输文件。

04

手机上弹出授权窗，点同意。

然后回到 AI 那边说一句：我连了真机，帮我测一下。

到这里，安卓这一半就走完了。

一个能跑在自己手机上的 App，从开工算起，一个下午绰绰有余。

SECTION 04

四、iOS 那边：这一步确实得要一台 Mac

先说清前提：做 iOS 应用只能用苹果电脑，Xcode 只有 macOS 版本。这一条没有绕路。云 Mac 能顶一阵，但那也是钱。

04 · 苹果

Xcode

https://developer.apple.com/xcode/

App Store 里搜 Xcode 也能装；只有 macOS 版本

装完它会问你选哪些模拟器组件，做 iOS 就选 iOS 的那一份。

建项目：Create project → 从模板创建 → iOS App → Next。

然后填几样东西。产品名随便起；公司标识符那里填的 Bundle Identifier 要是全球唯一的，作用有点像安卓的包名。

开发框架选 SwiftUI，语言选 Swift，这是苹果目前推荐的组合。本地数据存储方式选 SwiftData。

点 Next，选个保存路径，配好了。

回到 Codex，还是添加项目文件夹、开计划模式、对齐需求、实施。它在开发过程中会自动调这台电脑上的 iOS 模拟器去验证功能。

![](https://mmbiz.qpic.cn/mmbiz_png/ZvFKnbhy7GJhMhHW3f1s9PIfe6zjsoibsg1icm1gbQRTe7dkbqg5U8FwspbGTF75Ctvib7k6cEQz8Wr0osELHL8oBxxNbzZE2MJVraKAo10yEI/640?from=appmsg&watermark=1#imgIndex=3)

FIG.04

Xcode 的样子：左边文件树，中间 Swift 代码，右边直接跑 iPhone 模拟器。图片来源：developer.apple.com/xcode

真机验证比安卓多两步。

第一步，先在 Xcode 右上角登录你的苹果账号。

第二步，iPhone 上进设置，找隐私与安全，里面有个开发者模式，打开，然后重启手机。

重启完再回那个界面，同一局域网里的 Mac 会出现在列表里。选中它，在 Mac 上输一下配对码，两台设备就连上了。

冒出来一个信任提示就点信任。找不到的话手动走一遍：设置 → 通用 → VPN 与设备管理，找到那个账号点信任。

之后它就能在真机上跑测试了。

真正让人卡住的，不是这些设置，是签名的有效期。

SIGN · 01

用免费 Apple ID 签出来的应用，七天就过期。

第八天它从你手机上打不开了。这不是苹果临时加的规矩——它本来是给开发调试用的：你写一个 App 总得装到自己手机上试，所以苹果允许你自己签给自己用，但只给七天。

05 · 苹果

Apple Developer Program

https://developer.apple.com/programs/

付费会员把这个期限拉到一年，价格是每年九十九美元

七天这道坎，后来长出了一整个生态。

有个东西叫 AltStore，作者是美国开发者 Riley Testut。起因挺有意思：他写了个任天堂模拟器叫 Delta，苹果不让上 App Store。他发现 Xcode 允许把 Delta 装到自己手机上，只是七天就过期。于是他把这套机制做成了产品，让别人也能把自己的安装包装进去。

它没有破解任何东西，用的还是苹果自己开的那个口子。

真正让它能长期使用的，是一个叫 AltServer 的电脑端程序——只要手机和那台电脑在同一个 WiFi 下，它就在后台悄悄帮你重新签名，把七天一轮一轮续下去。

06 · 侧载

AltStore

https://altstore.io

电脑上装 AltServer，手机端装 AltStore，把 AI 打出来的 IPA 包丢进去就行

![](https://mmbiz.qpic.cn/mmbiz_png/ZvFKnbhy7GLtWzr4AJO0nvl9aIBZzRtRkYDh2O1gP4gb5j8Dr689ibJa2gTLpY8vdzcxF6UJlmbOVYel92JLTrMzEWkiaEPZ3tEl487x4SMv0/640?from=appmsg&watermark=1#imgIndex=4)

FIG.05

AltStore 装好后的 Browse 页，Delta 那个紫色图标就是作者最早为它做侧载的那个模拟器。图片来源：altstore.io

绕是绕了点，但这条路是成立的。

SECTION 05

五、做完的 App，怎么送到别人手机上

App 能在自己手机上跑，和 App 能给别人用，是两回事。

最省事的方式是开源分发。

在 Codex 里说一句「把这个项目提交到 GitHub 建一个公开仓库」，它会帮你在 github.com 建好并推上去。再把安装包挂进 Release，谁想要谁从仓库里下。

安卓这一条到此结束，零成本。

要让陌生人在商店里搜到，是另一套流程。

07 · 安卓商店

Google Play Console

https://play.google.com/console

注册费 25 美元，一次性，不退，且不收预付卡

接着是身份验证，然后才是那件真正卡人的事。

LIMIT · 01

2023 年 11 月之后注册的个人开发者账号，首次发正式版之前，必须让至少十二名测试者连续参与封闭测试十四天。

「连续」这两个字是真规矩。中途有人退出再加入，十四天要重新数，零散加起来不算。

![](https://mmbiz.qpic.cn/mmbiz_png/ZvFKnbhy7GLyRZoNHrDZrvLkOoEibiaeoglAETpsHqelPUXhLBZIjdvVLsiaMXb3hcETKXwyEoKtTdekG0CicJBITf4ibT6QB87UBnsAmrwpiarzc/640?from=appmsg&watermark=1#imgIndex=5)

FIG.06

十四格必须一格挨一格踩过去，中间断一格就得回到第一格

这条规则的本意是挡批量上垃圾应用的新号。它的实际效果是，独立开发者圈子里长出了一条产业链：有专门做组队互测的开源工具，十六个人组一队互相装对方的应用，一趟下来每人能拿到十五个真实测试者；也有直接卖服务的，六七十到一百多块，帮你把人凑齐。

有三个技术细节，都是踩过才知道的。

01

上 Google Play 的是 AAB 格式，不是 APK，这两个不能混。

02

打包时用的 keystore 密钥文件必须存好。它一旦丢了，这个包名就再也覆盖不了更新，等于把已经下载的用户全扔了。

03

从交钱到正式上架，现实里是两到四周，不是十四天——身份验证和发布权限审核都要排队。

iPhone 侧要上 App Store，同样得先注册开发者会员，就是每年九十九美元那笔钱。没注册，你连提审的入口都进不去。

如果你自己使用就不用折腾这么多，分发直接在 GitHub 完成即可。

SECTION 06

六、卡住的地方，以及它们为什么卡

用 AI 做 App 能很快做到七成，剩下三成它经常在原地打转。

那三成是什么？多 target 的项目配置、签名链路、iCloud 在两个 target 之间的同步、跨文件改动的一致性。

这些东西有个共同点：它们不是逻辑问题，是和真实世界的接线问题。证书、描述文件、商店规则、审批，每一根线都插在某个你没法用自然语言描述的地方。

有个细节很能说明问题。AI 改了一个文件里的 A 处，忘了改另一个文件里跟它耦合的 B 处，你得在提示里主动把 B 也 @ 上。

比这个更让人清醒的是安全。

有安全公司扫过五千多个用这类方式生成的应用，翻出两千多个漏洞、四百多个裸露的密钥、一百七十多例隐私数据泄露，里面有医疗记录和银行账号。另一组扫描更直接：三十八万个疑似用这类工具做出来的应用里，五千个连最基本的身份验证都没有，谁都能进。

说真的，这些坑在本文这个例子上看不见——那个离家提醒的 App 只在本地跑，没有后端、没有账号、没有支付，攻击面小到可以忽略。

但同一套流程，如果拿去做一个带登录、带数据库、带支付的 App，上面每一个坑都会原封不动地等着你。

还有一层要分清。苹果确实下架过几个「让用户在 App 里直接跑 AI 生成代码」的工具，理由是审核指南里那条禁止下载或执行未经审核的代码。但被打的是平台，不是「用 AI 辅助写代码、然后正常打包提审」的开发者。这两件事经常被混在一起讲，会吓到不该被吓到的人。

它把「写得出」这道门槛铲平了，没动「靠得住」那道。

写到这儿，回头看一眼开头那句话。

以前想做一个 App，第一件事是装环境。

现在第一件事变成了——说清楚你到底想要什么。

有人给这件事起了个名字，叫许愿式开发。

我觉得这个说法挺准的，也有一点说轻了。

许愿是不用负责的，可你许出来的东西会真的装进手机里，会真的响起来，会真的有人下载。

这中间隔着的，就是那二十五个问题，和那些卡人的七天、十四天。

三年前，这中间隔着的是四年本科学位。

现在隔着的是一个下午，加上一整套流程。

门槛确实是塌了。

它只是没塌在大多数人以为的那个位置——没塌在「会不会写代码」上，塌在了「你到底知不知道自己想要什么」上。

能写代码的人变多了，知道自己要什么的人还是那么少。

END

以上，既然看到这里了，如果觉得不错，随手点个赞、在看、转发三连吧，如果想第一时间收到推送，也可以给我个星标⭐～

谢谢你看我的文章，我们，下次再见。

👍 点赞

👀 在看

↗ 转发

/ 作者：Patrick

/ 这里分享好用的AI工具和skill

/ 创作不易，三连支持一下吧~