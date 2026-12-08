大家好，我是狂师。

今天给大家分享一个**手机 App 测试 Agent**开源项目：`mobile-agent-testers`，由个人开发者 `Pierre Raffalli` 开发的，2026 年 11 月 16 日刚开源，目前在 GitHub 上已经拿到了超3k Star，半个月时间，最新版本 v0.2.0 是 11 月 25 日发的，仓库还在高频更新。

![](https://mmbiz.qpic.cn/mmbiz_png/UzsCVuwOnvSKaTHauKcjUZfYyg1HthOCWgTJ9Fz7nU7pYx3Rju7s0cH1XoGmYyJnvYm4dibicsIe9oAGCPHRKMMyvLE4KvEbv2FhLLDoBn0kw/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=0)

这张图是作者拿开源 App LocalSend 实跑的一次记录，10 台 Android 模拟器加 10 台 iOS 模拟器，14 种语言同时开测，每台手机上标的数字就是这台机上的 Agent 报出来几个问题，一共 103 条，跑了 69 分钟，模型花费 4.62 美元。

这个项目采用的是**Claude Code Agent 加 GitHub Actions 的免费 runner**，每个 Agent 分一台自己的 iOS 模拟器或 Android 模拟器，Flutter、React Native、Expo、原生 Kotlin 和 Swift 都能直接构建，用 Agent 看截图代替传统脚本，自动操作手机完成 App 的探索测试。

它干的事很简单，一句话概括：**你给它一个 App，它派 20 个 AI 测试员各拿一台手机，像第一次下载的新用户一样把 App 用一遍，交回来一份带编号截图的问题报告，全程不用写一行测试脚本。** 

![](https://mmbiz.qpic.cn/mmbiz_png/UzsCVuwOnvQvtprOTuBjCFKrwVypsWFbAu2yhHFicaBicPicGPr8rrtar3rTDIRU0pEFeVLHxFboWOmF1AogBXynaUbMiarxISrXHTTspHGAXMI/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=1)

你跟它说「把注册流程从头走一遍」，20 台手机各点各的，跑完每台交回一份报告，哪一步卡住、对应第几张截图、严重程度多少，都写清楚。

传统移动端测试，麻烦在哪？
-------------

做过移动端测试的同学都深有体会，当你用 Appium 或 Maestro 写好一条下单流程，断言写了什么它就只能查到什么。

它跑的是你写死的那条链路，中途弹个升级提示、通知权限申请、隐私政策更新，脚本找不到元素直接挂，挂了还得人去看是 App 的 bug 还是弹窗挡了路。而用户真会骂的那些事，登录后白屏一直转圈、弱网下点支付没任何反馈、拒了定位权限首页一片空白、深色模式下按钮和背景糊成一个颜色，脚本一条都发现不了，因为没人给这些场景写过断言。

人工测也一样，一个测试同学手里一台手机，测的是他自己那台机器的那个系统版本。Android 13 新增的通知权限申请弹窗、Android 11 开始强制的分区存储、只在某个版本上冒出来的白屏和崩溃。想凑齐 Android 10 到 15 再加几款 iPad，公司能借到的测试机永远不够，云真机按分钟计费，一轮全机型回归光机器费用就够你喝一壶的。

**mobile-agent-testers 这个项目就是把测试的人和机器都换成了 Agent。** 

20 个 Claude Code Agent，每个扮演一个具体的使用者、配一台具体版本的手机，同时在 GitHub 的机器上跑。手机从 Android 10 的小屏老机型一直铺到 Android 15，iOS 这边 iPhone SE 到 iPad Pro 九种机型，20 台同时开跑。

**普通人能不能玩，分两种情况**。

想用命令行，只要 GitHub CLI 装好、登录好，四条命令就能跑起来，不用装 Android SDK，也不用 Xcode，模拟器全在 GitHub 的机器上起。不想碰命令行，Claude Code 里装它的插件，让 Agent 替你配。

真正绕不开的门槛是 Claude 的订阅或 API Key。20 个 Agent 都是 Claude Code，花的是你自己的模型额度。作者公开的几次运行里，每台手机 0.15 到 0.55 美元，20 台大约 5 美元。GitHub 这边，公开仓库的 runner 免费，macOS runner 也免费，所以仓库得建成 public。没有订阅也没有 Key，装好了也跑不动。

每个测试员是怎么干活的
-----------

每个测试员由两部分组成，一个 Claude Code Agent，加一份写在 `personas.json` 里的人设。

人设管两头，一头是手机，机型、系统版本、语言、字号、深色模式、定位；另一头是这个人和他想干的事。

一共 20 个现成的人，10 个 Android 加 10 个 iOS，覆盖 14 种语言，想加自己在 `personas.json` 里照着写几行就行。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/UzsCVuwOnvTZWGVSOeiayibWjyW2Jz1WiaOHKfztnricN3J8fbfeE0NBMFhsFWQhN3MLAj7WIm1iaYFIOltgqtibEodoLTWiccm0mPCl2ibvWZfS14I/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=2)

每个 Agent 手里只有三样工具，看屏幕、做手势、打字。看屏幕是截一张图，再附一份元素列表，带每个元素中心的像素坐标。规则写得很死，每做一个动作截一张图，编上号，看清楚了再决定下一步。预算大约 30 个动作，用完就写报告。

每一屏还会自动跑一次无障碍检查，没有名字的控件、点按区域小于 48dp（Android）或 44pt（iOS）的控件，列出来让 Agent 对照截图确认。

最后写出来的报告分三块。开头五行摘要，带设备信息。中间是问题清单，按严重程度排，每条带截图编号、复现步骤、实际结果和期望结果。

快速上手
----

**先说环境。**  电脑上只要 GitHub CLI 登录好，不用 Mac，不用装 Android SDK，也不用 Xcode。模型这边要一个 Claude Pro 或 Max 订阅，或者一个 Anthropic API Key。

**第一步，用模板建一个公开仓库。** 

`gh repo create my-testers --public --template pierridotite/mobile-agent-testers --clone  
cd my-testers && ./setup.sh`

`setup.sh` 做三件事，生成一对密钥用来加密报告，把口令存成仓库 secret，问你要 Claude 的 token 或 API key 并存进 secret。Windows 用 `.\setup.ps1`。

**第二步，跑官方 demo。** 

`gh workflow run agent-testers.yml  
gh run watch  
bash scripts/collect.sh <run id>`

demo App 里故意埋了 11 个 bug，默认起 2 台 Android 加 2 台 iOS，大约 20 分钟。最后一步把报告下载下来解密，在本地生成一份 `SUMMARY.md`。官方那次运行，4 个 Agent 找出了 11 个里的 9 个，模型花费 0.87 美元。

**第三步，换成自己的 App。** 

`gh workflow run agent-testers.yml -f source_repo=you/app -f app_id=com.you.app \  
  -f android_personas=anna,malik -f ios_personas=clara,jonas`

`source_repo` 是 App 所在的仓库，`app_id` 是 Android 包名或 iOS bundle id，`android_personas` 和 `ios_personas` 从 `personas.json` 里挑人，一个 id 对应一台手机，写 `all` 就是这一侧 10 台全开。Flutter、React Native、Expo、原生 Kotlin 和 Swift、Kotlin Multiplatform、Capacitor 都能自动识别并构建，.NET MAUI 和 NativeScript 是 beta。已经有现成的 APK 或 .app，用 `android_build` 和 `apk_path` 指过去。

不想碰命令行，Claude Code 里装它的插件，让 Agent 替你配。

`/plugin marketplace add pierridotite/mobile-agent-testers  
/plugin install mobile-agent-testers@mobile-agent-testers`

几个容易翻车的地方：

1.  1. **仓库手滑建成了 private**。私有仓库能用，但 GitHub 的 runner 不免费了，macOS 的分钟数还按 10 倍计。`setup.sh` 会提醒一句，看到就回去改成公开
    
2.  2. **`setup.sh` 要 token，本机没装 Claude Code**。走订阅路线得先 `npm install -g @anthropic-ai/claude-code`，再 `claude setup-token` 拿 token 粘进去。走 API Key 路线没这一步
    
3.  3. **20 个 Agent 一起跑，额度 15 分钟见底**。有 5 小时用量上限的订阅扛不住，官方建议一波跑 6 到 10 个
    
4.  4. **App 里登了真实账号**。公开仓库的日志是公开的，报告虽然加了密，Agent 的任务书里也写了只用测试邮箱，保险起见给它的 App 里别放真实账号
    
5.  5. **想省钱直接换模型**。`model=haiku` 同一套配置，花费小一截；接别家走 `-f llm_base_url=... -f model=...`，key 存成 `LLM_API_KEY` secret。OpenRouter、DeepSeek、Kimi、GLM、MiniMax、Qwen 都行，但读图差的模型发现质量会明显掉，先用一个 persona 试
    
6.  6. **构建参数里要带密钥**。`build_args` 在公开仓库里是公开的，API key 这类走 `BUILD_ARGS` secret，而且只用短期的或测试环境的 key，别用长期的
    

测出来的东西靠不靠谱
----------

**先看作者公开的几次实跑，数据都在仓库里。** 

LocalSend 是一个 10 万 Star 的 Flutter 开源 App。20 台手机、14 种语言同时跑，报了 103 条，人工归类后是 46 个不同的 bug，69 分钟跑完，模型花费 4.62 美元。有人会问，20 个 Agent 会不会找到同一个 bug 20 遍。不会，46 个里有 29 个只有一台手机看到，唯一的那个 blocker 也只有一台手机报了。从右到左的 bug 只出自两个阿拉伯语 persona，平板布局 bug 只出自四个平板 persona。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/UzsCVuwOnvRESve3HX2Y9W2wxicqIGNynXFbIajibC1fWWxk3gL3lNoBqvNOmMp7riaJia4C3VY7ibNYzF84lGtuMeKsfVU385icEfh02iarjRvfbw/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=3)

那个 blocker 是这样的。iPhone SE，瑞典语，系统最大无障碍字号，发文字消息的对话框溢出了 149 像素，输入框和确认按钮整个跑到屏幕外面，这台机上根本发不了文字消息。换任何一份固定的测试机清单，都很难把它列进去。

![](https://mmbiz.qpic.cn/mmbiz_png/UzsCVuwOnvR4NxmR3NnyicJzA69UCicZm9GhsF0Aw6u1cCORUFMakykugzPnicrf44KsibDjVwksv8xqSrNxLiccYxm56hdVL0icvpnmGw4VexicOU/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=4)

大字号的截图最抓眼球，但 LocalSend 的 46 个 bug 里，34 个跟字号和无障碍没关系。流程跑不通、静默失败这类占大头。附近设备列表一直在加载，永远不提示「没找到设备」，20 台里有 12 台撞上。手动发送失败只弹一个「Error」，什么原因都不说。翻译问题也有一批，阿拉伯语里文件大小写成「B 14」，日期用 ISO 格式而不是手机本地的格式。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/UzsCVuwOnvTyrn23qX6yC1D9PTR3U7ufAp6YdCSaxE1lf9KJLcVxyNCEkjbzkXygB27vVn4wGnDQSOrqvQQooQl0DZNUmYStfiboWcGnTFxI/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=5)

上面这张是另一个开源 App AnkiDroid 的结果，10 台 Android 模拟器，直接拿 GitHub Release 里的 APK 装，不用构建，10 分钟不到跑完。左边是 Pixel 7 开 200% 字体，答题按钮被切成两半。右边两张是葡语和日语手机，欢迎页其他文字都翻译了，就「Get started」这个按钮漏了。这种问题传统的爬虫型工具看不出来，它只认崩溃，屏幕上的字对一个日语用户来说对不对，它不管。

对了，Flutter 官方示例 App 那次只有两台机，一台 Pixel 7 一台法语 iPhone SE，两个 Agent 各自报了同一个拼写错误，标题里的 Streamling your courses。

跑完除了报告还有一张地图。`python3 scripts/dashboard.py runs/<id>` 在本地起一个页面，App 的每一屏是一张卡片，每个测试员走过的路一条颜色线，点在哪里、哪里点得多都有记录。作者拿 LocalSend 做了一个在线 demo，浏览器直接就能点开看。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/UzsCVuwOnvTa8egMgABsXrib2oaHdIxiac6h27ral3mDeOsblBKSrvl5IoFjEibELdbL4vvXV4T0DacdOv4XbmIJ9u49891c2WKQCaBXsiabrtA/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=6)

发版前能不能真用
--------

**分场景说，发版前让它跑一轮探索，完成度是够的**。每条发现带编号截图，报告按严重程度排好，换个 brief 还能出一份改进建议，哪个人在哪里犹豫了、期待什么、先改什么。

大规模天天跑，有三个坎要先想清楚。

**第一个坎是结果不稳定**。每个 Agent 每次都在探索，两次运行走的路不一样，预期是同一类 bug，不要预期同一份清单。所以回归测试还是得留给 Maestro、Appium 这类脚本化的工具，它的位置是发版前跑一遍。

**第二个坎是会看错屏幕**。LocalSend 那次有 3 个 Agent 把 iOS 模拟器自带的英文键盘当成了 App 的一部分。每个 Agent 只跑几分钟，大约 30 个动作，主路径和设置页能覆盖到，大 App 的边角覆盖不到。每条发现都带截图，提 bug 之前先看图。

**第三个坎是公开仓库**。免费 runner 只给公开仓库，闭源 App 想用，要么在自己的私有仓库里跑、吃 macOS 分钟数，要么在自己的 Mac 上跑。GitHub 的托管 runner 本来也是给仓库自己的项目用的。

同类项目怎么选
-------

手机 App 的 AI 测试这个方向最近出了不少工具，挑几个有代表项目对比一下。

| 

项目

 | 

Star

 | 

思路

 | 

适合谁

 |
| --- | --- | --- | --- |
| `Appium` | 

2.2万

 | 

老牌跨平台框架，写测试代码

 | 

已有成熟脚本体系的团队

 |
| `Maestro` | 

1.7万

 | 

YAML 写流程，本机免费跑

 | 

想要轻量回归脚本的团队

 |
| `mobile-mcp` | 

1.1万

 | 

MCP server，把模拟器挂给任意 Agent

 | 

已经在用 Claude Code 的开发者

 |
| `agent-device` | 

5.6K

 | 

一个 Agent 一台模拟器的设备层 CLI

 | 

开发时实时调 App 的场景

 |
| `mobile-agent-testers` | 

约 3000

 | 

20 个 Agent 在 CI 上并行跑一整轮探索

 | 

发版前查多机型、多语言

 |

选型建议，分几类场景来讲：

*   • 你在开发一个功能，想让 Agent 实时点几下 App 看效果，选 `agent-device` 或 `mobile-mcp`，Agent 在你的会话里操作一台模拟器，随手就能用。
    
*   • 回归测试，每次构建都要跑、结果要一致，还是 `Maestro`、`Appium`，脚本写好跑一百遍都一样。
    
*   • App 要发版了，想知道它在一堆你没测过的机型、语言、字号下长什么样，又不想为此买机器、写脚本，选 `mobile-agent-testers`。
    

手里已经有跑得好好的脚本，没必要动。Agent 找到的 bug，回头写成一条 Maestro 流程，这个 bug 就进了回归。

写在最后
----

mobile-agent-testers 适用场景，一句话概括：**App 要发版了，你想知道它在一堆你没测过的机型、语言和字号下长什么样，又不想为此买机器、写脚本**。

值不值得装，取决于你的 App 是不是面向公众发布。

但不管用不用，这个项目我觉得有两个思路可以借鉴。

*   • 一是**拿一组极端用户画像当测试矩阵**，机型、语言、字号、色盲、弱网，不装工具也可以按这个矩阵把手头的测试机重排一遍。
    
*   • 二是**探索归 Agent，回归归脚本**，Agent 只负责找你没想到要测的，找到的 bug 回头写成一条脚本，就进了回归。
    

GitHub项目地址：

`https://github.com/pierridotite/mobile-agent-testers`

我是狂师，公众号长期分享 AI 提效实战与测试开发技术干货。

最近，我创建了一个「**AI测开进化圈**」知识星球，聚焦 AI 测试方向，交付的是能直接用的AI提效工具包、Skill自研技能包、AI 面试刷题、路线带学和全年答疑，AI测试全套Skill。(全都是自研)

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/UzsCVuwOnvRpaic2SibwXR55mwVOEluGBWVTXvBotWU5fw7TDHQnmI8WpibaEeBBg7UqsAoVwWt2yaEKPrDu0Kr0qLibZqW5Yn7xrnmPiatHIBjc/640?wx_fmt=jpeg&from=appmsg&watermark=1&wxfrom=5&wx_lazy=1&tp=webp#imgIndex=10)

想踏实学 AI 测试、不靠东拼西凑浪费时间的话，相信我，直接冲。