  
OPEN SOURCE · AI TESTING2026.11

脚本跑一次就报废？

写人话，AI 跑真机

成功即生成脚本

Astra · 自然语言用例 · Android / iOS

Astra 开源了

AIAPPIUMPYTEST

5 PARTS + CONCLUSION

滑动查看

PART 01

写人话

AI 执行

PART 02

留下脚本

稳定回归

PART 03

完整平台

管理闭环

PART 04

怎么用

部署方式

PART 05

适合谁

使用边界

PART ///

写在最后

开源之后

今天，我把 **Astra** 开源了。

一个我用了一年多的AI移动端 UI 自动化测试平台。

它只做一件事，你用自然语言写测试用例，AI 在 Android 和 iOS 真机上执行。

跑通之后，它会把这一路的操作生成成一份能独立运行的 **pytest + Appium 脚本，输出每个步骤带截图的测试报告**。

01

PART

  

写人话，AI 去跑

NATURAL LANGUAGE · AI EXECUTION

移动端 UI 自动化最烦的地方，从来不在第一版脚本。

App 改个布局，定位器失效。弹窗换个文案，断言挂掉。iOS 和 Android 各有一套脾气，Appium 日志翻半天，最后发现是某个看不见的浮层挡住了按钮。

Astra 的做法很直接，测试人员写人话，AI 去看页面、找元素、点按钮。

你不需要先把每个控件的 XPath 写出来，也不需要为了一次验证去维护一整套脚本。

前置条件、操作步骤、断言，都可以用自然语言描述。

![](https://mmbiz.qpic.cn/mmbiz_png/cg275Mw49pla0u70dIVeUg4oLlMibbHYKTqsUWiaO4pDibKfUiaGUfNrkXB3ialHowdfVCsKDTvTpmzUm09I5ibhhIS0yX6qBqvWzcjMrW5HWuC7I/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=0)

图 1：用例列表，右侧是平台和语言的脚本覆盖矩阵

平台会把页面树和截图一起交给多模态模型，让模型判断当前在哪个页面，下一步该点哪里。

比如一条登录用例，你可以直接写，打开 Demo Shop，输入用户名和密码，点击登录，确认首页出现。

Astra 会把这句话拆成步骤，让 AI 在页面上找对应控件。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/cg275Mw49pkIwNNYAic3WtgT1sZwoCLq43Wlyn9OToDsAOkic5OPS9jtnVPu4N6CAqCVhuWiarj4rEiaEQIeRmpIL661A5WBy8X5Pm58pZmnTP4/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=1)

图 2：新建用例，前置、步骤、断言都用自然语言写

第一次跑的时候，AI 可能会犹豫，会重试，也会处理系统弹窗和权限页。

02

PART

  

跑通一次，留下脚本

AI RUN · SCRIPT ASSET

AI 执行适合探索，适合新用例，适合第一次把流程跑通。

脚本执行适合稳定回归，适合每天跑，适合塞进 CI。

Astra 把这两件事接在了一起。

手动发起的单用例在 AI 模式下跑通之后，平台会把成功轨迹生成成独立的 **pytest + Appium 脚本**。

后面再跑，不需要再调模型，直接执行脚本。

脚本里包含 Appium 地址、设备信息、包名、前置操作、主体步骤、断言和等待逻辑。

它可以下载，可以审计，可以脱离 Astra 单独运行，也可以放进你自己的流水线。

「AI 测试最怕的是变成一场烟花。」

跑一次很酷，第二次就找不到元素，第三次连脚本都跑不起来。

所以 Astra 把 AI 当成生成器，把脚本当成资产。

03

PART

  

它是一套完整的测试平台

FULL TEST PLATFORM

Astra 有设备管理、Appium 节点管理、应用版本、业务模块、测试用例、测试套件、测试计划和执行报告。

支持多设备、多 Appium 节点，支持按平台、分组、标签调度。

![](https://mmbiz.qpic.cn/mmbiz_png/cg275Mw49plGHWElG6ibXe8cq6JC19HWuBtgicOKZcGprmJG8UxcCiaHiaL8sXkLpTyiciasiaT4YiagL2Bf7pxaEjyOTgVA2gFdjBpEbWw3dcACdZM/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=2)

图 3：设备和 Appium 节点统一管理

支持失败重试、步骤截图、断言、飞书通知、Worker 监控和操作日志。

报告里能看到每一步的截图、耗时、断言和失败原因，失败的设备可以原地重试。

测试计划可以按 Cron 定时跑，也可以手动触发，执行方式可以选 AI 或脚本。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/cg275Mw49pnnXvI85Kg5ibXZE2vAdNOF7TUUls3eWBITlsvNMPwiao50PutPIDkwqnlmZeKwTuFZyFhlibjXWkqNx87Ewpq1M2MhFQv2KebmzE/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=3)

图 4：测试计划把应用版本、套件、设备和执行方式组合起来

iOS 那边做了按宿主机配置 Xcode 签名和 Keychain 的处理，多台 Mac 可以各自构建 WDA。

管理界面支持中英文，脚本按平台和目标语言分开保存。

如果你的团队已经在用 Echobench，Astra 可以直接导入它的 AI 用例 CSV 和 app-steps.py，不用从零重写用例。

![](https://mmbiz.qpic.cn/mmbiz_png/cg275Mw49pk30JvGSianupBFOu585EbbcRbEqTGkd0HcNHBC68sreZNuAQr8vCmxJPpDNNP7j7DOCvz5zEUH4foOLHiarSLLy4DeYpD1Cx5Wo/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=4)

图 5：报告按设备和步骤展开执行结果

04

PART

  

怎么用

DEPLOY · RUN

部署给了 Docker Compose，也给了本地开发方式。

设备宿主机需要单独跑 Appium 和设备代理，两个进程都在仓库根目录的 **runtime/** 里。

![](https://mmbiz.qpic.cn/mmbiz_png/cg275Mw49pmCuR3StD89micTfPzcIhXuVKQcKM7qia84IGibx1wIEoed3SicpNv7PAblZ0LphVGibh27LpicGg5uIqcLiaFCcicicWzEPh8eVibL7M82s/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=5)

图 6：Appium 服务器和 iOS 签名配置

后端是 FastAPI + SQLAlchemy + MySQL，任务队列用 Celery + Redis，前端是 Vue 2 + Element UI，移动自动化用 Appium 2 + UiAutomator2 / XCUITest，截图和安装包放阿里云 OSS。

Docker Compose 只启动 Web、API、Worker 和 Beat，MySQL、Redis、Appium、OSS 都是外部依赖。

开源协议换成了 **Apache-2.0**，商用和二次开发都更方便。

仓库地址：**https://github.com/Echoxiawan/Astra**

用户手册：**docs/user-guide.zh-CN.md**

README 里有 Docker 启动方式、演示截图和完整配置说明。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/cg275Mw49plgV7oT8O2M9unof9kibJdtvOlAUuZhaPkgVMlPeHLZYdXo5AlQD66I6xCdicqtU57FmWXXhaZDD1sm58VVKqEgbIuG0wiaKv95EU/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=6)

图 7：Worker、队列和设备占用情况

05

PART

  

适合谁

WHO IT IS FOR

它更适合手里有真机、有几台 Appium 宿主机、已经被 UI 脚本维护折磨过的团队。

如果你的 App 有复杂手势、验证码、系统弹窗，Astra 也有对应的处理逻辑。

它不提供云真机资源，设备、Appium 和 OSS 都需要你自己准备。

如果你想先让 AI 把流程跑通，再慢慢沉淀成稳定脚本，Astra 就是按这个思路做的。

如果你只是想要一个录屏工具，它可能不是最轻的选择。

///

PART

  

写在最后

THANKS FOR READING

一年多的项目，今天开源。

后面我会继续修，也会继续加功能。  

欢迎来fork，欢迎来提 Issue。

想先看效果，仓库里有演示截图和用户手册。

点个 Star，或者直接部署一套，跑一条你自己的用例。

以上。

Astra · 开源项目

如果觉得有用，欢迎点个 Star，或者直接部署一套，跑一条你自己的用例。

github.com/Echoxiawan/Astra

THANKS FOR READING