![](https://mmbiz.qpic.cn/sz_mmbiz_png/WX3IYB1YgSDKPYqZhNGcs1H2zW88rTicnINvo86ticDgQ7AGuINHNeo0nR9xdtF3U55KZbMKNFEYeHpco1qkKvSDUouT9bhU4c8iaLqPM2mMrw/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=0)

大家好，我是欢乐马。

本篇聊聊用WorkBuddy诊断测试失败实操，具体说就是：

让 WorkBuddy 读取 Playwright 留下的测试证据，辅助生成一份结构化诊断报告。

注意，不是让 AI 自动改代码，而是先让它把问题分析清楚。

本次继续使用之前的 [Python + pytest + Playwright](https://mp.weixin.qq.com/s?__biz=MzU5NDgxOTk1MQ==&mid=2247487144&idx=1&sn=48ec8c10b89efde3487ec1b6249c9f2c&scene=21#wechat_redirect) 项目，在原有基础上迭代，不重新造一套框架。

一、整体流程
------

`执行 Playwright 测试  
        ↓  
用例失败  
        ↓  
收集 Trace / 截图 / 日志  
        ↓  
整理失败上下文  
        ↓  
WorkBuddy 分析证据  
        ↓  
生成诊断报告  
        ↓  
人工确认原因  
        ↓  
修改脚本或测试数据  
        ↓  
重新执行验证`

这里有两个边界：

1.  Playwright 负责执行测试和采集证据。
    
2.  WorkBuddy 负责分析证据、提出原因和修复建议。 AI 不直接决定 Bug，也不自动把失败用例改成通过。
    

二、项目目录
------

本次源码在之前项目基础上增加诊断模块：

`workbuddy-playwright-ai-diagnosis/  
├── README.md  
├── requirements.txt  
├── pytest.ini  
├── config/  
│   └── settings.py  
├── pages/  
│   └── login_page.py  
├── tests/  
│   ├── test_login.py  
│   └── test_cart.py  
├── diagnosis/  
│   ├── collect_evidence.py  
│   ├── build_context.py  
│   └── report_schema.json  
├── prompts/  
│   └── diagnose_failure.md  
├── artifacts/  
│   ├── screenshots/  
│   ├── traces/  
│   └── logs/  
└── reports/  
    └── diagnosis_report.md`

核心新增三个能力：

*   失败证据收集；
    
*   诊断上下文整理；
    
*   AI 诊断报告生成。
    

![](https://mmbiz.qpic.cn/sz_mmbiz_png/WX3IYB1YgSD76st5asic9B8kicUHMSf8rdAZAjR0BsjNG4coLPia4dvTmb82qVpLk9YhkbTfJq7U6picXKAaL7gV1ibx9hhDCYTeoaCKaFJtqw2s/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=1)

图为解压后 `diagnosis/` 目录的真实文件清单：4 个文件，本期新增的诊断模块都在这里。

三、第一步：执行失败用例并保留证据
-----------------

安装依赖：

`python3 -m venv .venv  
source .venv/bin/activate  
pip install -r requirements.txt  
playwright install chromium`

执行：

`python3 -m pytest -m "not bug_demo" -q`

 .venv/bin/python -m pytest -m "not bug\_demo" -q

输出参考：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/WX3IYB1YgSD2qT4NsG3LcvtXuugvHlHdho7QM9KOllgo4NSgBdzXQ9ibXrKfib5qBWlicADuSibUfvomic6Iz3TnpeIu6SKL2KAfOIcVwgvduiaYA/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=2)

项目需要配置失败时保留 Trace、截图和日志，例如：

`# pytest.ini  
[pytest]  
addopts = --tracing retain-on-failure --screenshot only-on-failure`

运行完成后，检查 test-results/ 中是否生成对应文件。

不要只检查目录存在。还要确认 Trace 能打开，截图确实对应失败用例。

四、第二步：整理诊断上下文
-------------

不要把整个项目所有文件一股脑交给 AI。

应该围绕一个失败用例，提供必要上下文：

`{  
"test_name": "test_add_to_cart",  
"status": "failed",  
"error_type": "TimeoutError",  
"error_message": "等待目标元素超时",  
"trace_path": "artifacts/traces/test_add_to_cart.zip",  
"screenshot_path": "artifacts/screenshots/test_add_to_cart.png",  
"log_path": "artifacts/logs/test_add_to_cart.log",  
"expected_result": "购物车数量变为 1",  
"actual_result": "未观察到购物车数量变化"  
}`

以上是报告结构示例。实际运行时，状态、错误信息和文件路径必须从真实测试结果采集，不能写死。

尤其要注意：Trace、截图和日志里可能包含账号、测试数据和页面隐私信息。提交给 AI 前先做脱敏。

![](https://mmbiz.qpic.cn/mmbiz_png/WX3IYB1YgSBrRjSViafpqeHYgXx1TmY5dgbop8Ws3lbPhnibNCUhESY1R204Ru7icfXYK3IMiatQsaw4DYS7iaH39UzJt13vNZYibw2eOFO7mWeuU/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=3)

真实失败截图：problem\_user 下 3 件商品点完加购仍显示 Add to cart，另外 3 件已变成 Remove。

五、第三步：让 WorkBuddy 分析失败
----------------------

在 prompts/diagnose\_failure.md 中定义分析要求。

可以从这份提示词开始：

`你是一名资深 Playwright 自动化测试工程师。  
  
请基于我提供的测试失败信息、截图、Trace 和日志进行诊断。  
  
请严格遵守：  
  
1. 不要仅凭 Timeout 就判断为定位器问题。  
2. 区分脚本问题、业务问题、环境问题和测试数据问题。  
3. 每个判断必须引用具体证据。  
4. 证据不足时，明确标记“无法确定”，并列出需要补充的信息。  
5. 不要直接修改项目代码。  
6. 不要把测试失败自动判定为产品 Bug。  
  
输出格式：  
  
一、失败摘要  
二、关键证据  
三、可能原因（按可能性排序）  
四、建议排查步骤  
五、建议修复方案  
六、需要人工确认的问题  
七、重新验证的测试步骤`

将诊断上下文和必要的证据交给 WorkBuddy。

注意：Trace 是压缩文件，不能假设模型只拿到一个文件路径就能理解其中内容。实际工作流必须通过 Trace Viewer 截图、DOM 快照、日志提取或其他可读取的证据形式，把有效信息提供给 AI。

六、第四步：生成诊断报告
------------

诊断结果建议固定为 Markdown：

`# 自动化测试失败诊断报告  
  
## 1. 基本信息  
- 用例名称：  
- 执行时间：  
- 测试状态：  
  
## 2. 失败现象  
- 预期结果：  
- 实际结果：  
- 错误信息：  
  
## 3. 关键证据  
- Trace：  
- Screenshot：  
- Log：  
  
## 4. 原因分析  
- 可能原因：  
- 证据：  
- 置信程度：  
  
## 5. 建议处理  
- 排查步骤：  
- 修复建议：  
  
## 6. 人工确认  
- 是否确认真实缺陷：  
- 是否需要修改脚本：  
- 是否需要重新执行：`

这份报告的价值不在于 AI 写得多漂亮，而在于每个结论都能回到原始证据。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/WX3IYB1YgSB4xOTRLIs6japgHjbZEQYuG5WFo8KIOLIyYyRce4BJZra6Ej3RDV9UTqCUZWcHxdBB0H9LIbC70n4WVfxgjULWy27QgiaDlDIs/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=4)

图为包内 `reports/diagnosis_report.md` 的真实渲染节选（第 1–3 节）：用例、状态和证据路径都来自 2026-12-14 18:44 那次执行结果。

七、最后：人工确认，再次执行
--------------

AI 给出建议后，测试工程师需要做三件事：

1.  检查 AI 引用的证据是否真实存在。
    
2.  判断原因是否符合业务和测试预期。
    
3.  修改后重新执行，确认问题是否真正解决。 如果只是一次重跑通过，还不能证明问题已修复。
    

建议至少执行多次，观察是否仍有偶发失败；对于环境波动问题，还要检查对应服务和测试数据。

完整源码包
-----

这次不是单独给一份 Prompt，而是在之前 WorkBuddy + Playwright 项目上增加失败诊断能力。

完整源码包括：

*   Python + pytest + Playwright 项目；
    
*   失败截图、Trace、日志采集；
    
*   诊断上下文整理；
    
*   WorkBuddy 诊断 Prompt；
    
*   结构化 Markdown 报告模板；
    
*   SauceDemo 实际运行案例；
    
*   README、环境配置和排错说明
    
    公众号后台回复
    
    **「星球」**
    
     ，获取源码包和运行说明。
    

* * *

_一文一码，免费学，付费练。_

 一文一码，免费学，付费练。