你好呀，我是五竹。

前两天刷到一个竞品的落地页，动效做得特别好——滚动视差、微交互、渐入动画一套全有。

以前遇到这种情况，你只能：打开浏览器开发者工具 → 翻 Elements → 翻 Sources → 一个个扒 CSS 和 JS → 猜它用了什么库 → 自己试着复现。

运气好的话半天搞定，运气不好扒到半夜还原不出来。

今天分享一个开源项目，它让 AI 替你干这个活。

**REA（Reverse Engineer Anything）**，GitHub 地址：

> https://github.com/morluto/rea

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zicAPqf97HX5dmpUTppJd5yXTU2pa6RlCh10CpTARQKQYdMGuh0TbpmBc1CichAib65vNkPcqpich0udZMzWYpT43r5OQLYoUpHQO0XONhMwXE0/640?wx_fmt=png&from=appmsg#imgIndex=0)

项目首页

名字直译过来就是"逆向分析任何东西"。从网站到 App 到二进制程序，它都能拆。

它怎么帮你复刻网站
---------

REA 有一个核心能力叫 **AgentEnv**——它能把一个正在运行的网站"拍"下来，不只是截个图或存个 HTML，而是把**整个前端的运行行为**打包成一个环境包。

包括什么？

*   **DOM 结构**
    
    ：页面上有哪些元素、怎么嵌套的
    
*   **CSS 样式**
    
    ：每个元素的完整样式（包括动画、过渡、媒体查询）
    
*   **JavaScript 逻辑**
    
    ：交互是怎么实现的、事件绑定在哪、数据怎么流转
    
*   **网络请求**
    
    ：页面加载时调了哪些接口、返回了什么数据
    
*   **跨 bundle 关系**
    
    ：如果用了 Webpack/Vite 打包，它能分析 JS bundle 之间的依赖关系
    

打包完，AI Agent 拿到这个环境包，就能理解"这个网站到底是怎么工作的"。然后你说一句"帮我做一个类似的"，它就能基于分析结果来复刻。

不是像素级截图复刻——是**理解逻辑后的还原**。

不只是网站
-----

REA 是一个 **MCP Server**，底层接了专业的逆向工程引擎：

| 

目标

 | 

用什么分析

 |
| --- | --- |
| 

网站/Web 应用

 | 

AgentEnv 环境打包 + JS 分析

 |
| 

Electron 应用

 | 

解包 + JS bundle 交叉引用恢复

 |
| 

Android APK

 | 

JADX 反编译 + ADB 实机调试

 |
| 

iOS/macOS 二进制

 | 

Hopper 反汇编

 |
| 

Windows/Linux 二进制

 | 

Ghidra / IDA Pro

 |
| 

.NET 程序

 | 

反编译分析

 |
| 

固件

 | 

二进制级别分析

 |

所有分析都在**本地运行**，不会把你的目标发到云端。而且每个结论都带**证据**——它告诉你"这个函数在地址 0x100000368，包含这两条指令"，不是猜的。

用 WorkBuddy 装一下
---------------

打开 WorkBuddy，说：

> 帮我安装 GitHub 上 morluto/rea 这个逆向分析工具

![](https://mmbiz.qpic.cn/mmbiz_png/zicAPqf97HX5Wo6LBfrZFYtlrmhp3ftkpEoS1icSriaN5V2FpwMXkvE0PV4cTIV5I2VV3QFlmzOfdoqfGps6QykzcqRCjOlSzRicK3KxWeLMvJo/640?from=appmsg#imgIndex=1)

WorkBuddy安装

装好后，你可以这样用：

**复刻网站：** 

> 帮我用 REA 分析这个网站 https://example.com 的前端实现，然后做一个类似的

**拆 App 功能：** 

> 看到这个 App 的动画效果很好，帮我分析一下它是怎么实现的

**分析竞品：** 

> 帮我逆向分析这个 Electron 应用，看看它的核心功能逻辑

说人话就行，REA 负责调 Ghidra、Hopper 这些专业工具。

适合谁用
----

*   **前端开发**
    
    ：看到好的网站效果想复刻，不用手动扒代码
    
*   **产品经理**
    
    ：分析竞品的技术实现，不用问开发
    
*   **独立开发者**
    
    ：研究别人的 App 是怎么做的，学习思路
    
*   **安全研究员**
    
    ：用 AI 加速逆向分析流程
    

几个提醒
----

*   逆向分析别人的软件请遵守法律法规和软件许可协议
    
*   REA 本身是合法的分析工具（和 Chrome DevTools 性质一样），关键是你用它做什么
    
*   二进制分析需要安装 Ghidra/Hopper/IDA（至少一个），网站分析不需要
    
*   项目迭代到 v6.5.0，1399+ PR，MIT 开源，非常成熟
    
*   目前支持 macOS、Linux、Windows
    

最后
--

逆向工程以前是安全专家的专属技能——汇编、反编译、调试器，每一样都要学很久。

现在，你只需要给 AI 一个网址或一个文件，说"帮我分析一下这是怎么做的"。

从"看到一个好网站"到"理解它的实现逻辑"再到"复刻一个类似的"——这个链路，REA 帮你打通了。

项目地址：

> https://github.com/morluto/rea

我是五竹，我们下篇见。

最后，给大家整理了一套WorkBuddy知识库《WorkBuddy从入门到实战指南》，它有多重要不必我多说吧，自取👇

点击↑↑↑