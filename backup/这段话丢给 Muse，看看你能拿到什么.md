> 方法就一句话：把下面这段话原样丢给 Muse，等它一项一项跑完，你只在需要登录和验证的时候出面。

![](https://mmbiz.qpic.cn/mmbiz_jpg/40SGpFw6p37jhnxpSyJTtWBn8GBichrlTjhskaSzBYiaVk4Aslop7hUWnicjBHba7jIVogpxul29m2zZDjDiaiahibQx0Dfp9Cuwt9tHWQBu25o8s/640?from=appmsg#imgIndex=0)

方法就这么简单

很多人用 Muse 的方式是问问题，一问一答。其实它更擅长的是接活：你给它一个写清楚的委托，它自己去注册、去验证、去排错，跑完一项汇报一项，你只在必须本人出面的时候接管一下。

委托写得越具体，它干得越好。下面这段话就是我当时发给它的原文，复制过去就能用，改改里面的优先级也行。

丢给 Muse 的那段话

> 请帮我系统开通并配置一套免费白嫖资源组合，目标是搭建低成本 AI 算力 + 云电脑 + 节点环境。全程只用免费计划，不绑卡、不升级、不付费。
> 
> 核心要求：
> 
> 1\. 只用免费计划，绝不绑卡、不升级、不购买任何付费选项；每项先核对免费政策，已收费或要绑卡的直接跳过并报告
> 
> 2\. 遇到登录、Google 授权、手机验证码、人脸识别、协议确认、密码输入时，立即停下来，把页面留给我接管，等我完成后再继续
> 
> 3\. 不要读取、存储或泄露我的任何密码、验证码、支付信息
> 
> 4\. 每完成一项，先实际验证可用（跑 nvidia-smi、跑小 Python 程序、生成测试图、输出节点链接），再进入下一项
> 
> 5\. 全部完成后给我总结报告：每项状态、如何再次进入、免费限制、注意事项、我要手动保存的关键信息
> 
> 按优先级执行：
> 
> 一、算力：Kaggle 免费 GPU（优先 T4 x2，开联网和持久化，试装 ComfyUI）→ Google Colab 免费 T4
> 
> 二、云电脑：Simular Box 免费云电脑 → InstaBox 免费云电脑（优先 Debian 4核8G，成功后可选部署 ComfyUI 出图服务或私人代理节点）
> 
> 三、节点：Cloady 免费档部署 Xray（美国区）→ Railway 免费额度部署 VLESS+WS+TLS，都输出小火箭可导入链接；部署前先核对免费政策，不符合就停止
> 
> 四、可选：用 Muse Space 做一个算力管理面板或羊毛监控空间
> 
> 执行方式：一项一项来，不要并行乱跳；每完成一项汇报并问我是否继续；报错先自己解决，解决不了如实报告并停下；最终输出结构化清单。
> 
> 现在开始，从第一优先级 Kaggle 开始，需要我登录或验证时立刻停下叫我。

你能拿到什么

5 项开通并验证，1 项跳过，月付费合计 0 美元。

*   Kaggle
    
    ：T4 两张，每张 15GB 显存，每周 30 小时，20GB 持久化，ComfyUI 已装好并出过测试图。
    
*   Google Colab
    
    ：T4 单卡，每周约 15–30 小时，无持久化，当备用。
    
*   Simular Box
    
    ：2 核云电脑，一次性 5000 credits，余额剩 4,953。
    
*   InstaBox
    
    ：4 核云电脑，法兰克福，预装 Claude Code、Codex、Docker。
    
*   Cloady
    
    ：Xray 节点，美国东部，每月 0 美元，流量 10GB 每月。
    
*   Railway
    
    ：跳过。试用 30 天后每月只有 1 美元额度，256MB 内存一个月就要约 2.5 美元，算清账就不值得开。
    

最后它还多做了一个管理面板，五项的入口、剩余额度、免费限制放在一页上，截图如下（账号信息已打码）。

![](https://mmbiz.qpic.cn/mmbiz_jpg/40SGpFw6p35Tib0ooclKVicib63ibEO86j9xibYKuLjocsibzRU24Eia1OjOQIcHT4CI6o5iarHTvY3eEqLHib8t1rd03Ozw2CmCNFIL1ZDIjYciaMfxo/640?wx_fmt=jpeg#imgIndex=1)

创建的管理面板

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/40SGpFw6p34icXxhpmkTwgjO71emA6Ha4eqtiadvo4YMSon6hXItdfDJtrNXNy8oaEatfymq6FS7z1UwgGAhUYQqxFz55WQKbibD8YLWQeszWY/640?wx_fmt=jpeg#imgIndex=2)

▲ 管理面板顶部汇总：5 项已开通、3 张 GPU、Simular 剩 4,953 credits、Cloady 10GB 每月。

为什么这招管用

就三点。

第一，委托里写了边界。不绑卡、不升级、要收费就跳过——这三句话拦住了所有“免费试用 7 天后自动扣费”的坑。它每项都先核对政策再动手，Railway 就是这么被筛掉的。

第二，委托里写了验收标准。不是“帮我注册一下”，而是“跑 nvidia-smi、跑 Python 程序、生成测试图，验证可用再进下一项”。注册完不算完，跑通了才算完。

第三，执行方式是一项一项来。不要并行乱跳，每完成一项汇报并问我是否继续。这样中途任何一项出问题，都停得下来，不会六项一起乱。

免费不是没有价格，价格写在规则里。

数字都是 2026 年 11 月 15 日上午实测，政策会变，以官网为准。想抄作业的，把上面那段话丢给 Muse 就行，剩下的事交给它。

— END —