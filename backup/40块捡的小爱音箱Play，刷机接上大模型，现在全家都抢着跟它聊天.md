这里是勤奋的凯尔森同学，博主这里全是颜值与好玩并存的数码好物，每期都是经过精挑细选的，并且期期不重样，每一款本都是博主超级喜欢的，无广告不恰饭，喜欢可以自行购买，博主不带货纯分享。

点点关注不迷路。B站、小红书、微博、小黄鱼等社交账号同名。博主的文章排版也很好、照片也是精挑细选的，给读者最佳的阅读体验。

40块，闲鱼包邮，一台小米小爱音箱Play，型号LX05。能刷机，能开SSH，能root，还能接上大模型变成AI对话音箱。音质别指望，听个响；但论可玩性，这个价格我找不到第二台。真正让我上头的，是给它换一个大脑之后，它不再只会答“好的”，能跟你抬杠、讲睡前故事，还能陪你练英语。

你家里是不是也躺着一台吃灰的小爱音箱？先别急着卖废品，看完这篇再决定。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/SPAYvrNaPeSawVWWb0YEHFuPOwicEkWMIibzkfiarJiaAbcpTVia2LuntWaRgP2XT0z47wDJXC7Lkn2ehK770chjA8n0AMLZVP413caQvYJhU0y0/640?wx_fmt=jpeg&from=appmsg&watermark=1#imgIndex=0)

为什么偏偏是LX05。这台机器2019年发布，首发169元，定位是米家最入门的无屏智能音箱。主控是全志R328-S2，双核Cortex-A7 1.2GHz，配一颗2英寸全频单元，腔体里做了倒音锥和倒相孔，人声、播客、故事书都够用，低频别抱期待。无线是瑞昱RTL8723DS，只支持2.4GHzWiFi和蓝牙4.2，却内置了蓝牙Mesh网关，能顺手把米家的传感器、开关挂到名下。单买一个Mesh网关也要几十块，这台等于是网关加音箱二合一。更重要的是，它定位太低端，功能被砍得只剩语音和播放，系统反而干净，社区补丁愿意维护它，MiGPT的支持列表里也明明白白写着“小爱音箱Play 2019款 LX05”。

![](https://mmbiz.qpic.cn/mmbiz_jpg/SPAYvrNaPeQoRTjwicryiaycbkibYgybu1t0TkbibprMaCzGhgdgH65KUEvKibZIHwzpdmXNOiaq7ia1zv9Fqa4qcBNx6LLZoBYEBiaUeqNtXj9g2bI/640?wx_fmt=jpeg&from=appmsg&watermark=1#imgIndex=1)

外观我个人是喜欢的。95×95×140mm，470克，纯白圆柱，下半圈密密麻麻的扬声器孔，顶部一颗静音键一颗功能键，没有屏幕没有花哨灯效，背后只有一条DC电源线。放书桌、放床头、放卫生间门口都行，比一堆跑马灯音箱耐看。2019年的米家设计放到今天，居然也不过时。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/SPAYvrNaPeT7icGOKP1jk82OWV805LLibOvfKPjodPsbdZ0MOtCT8EWwPcfs5k6fCJ8r4b6LQ4r0vKZXHjTia4ThTXLzqquwh2gAXw2Ma24kEg/640?wx_fmt=jpeg&from=appmsg&watermark=1#imgIndex=2)

拆开看更有意思。环形PCB上一圈排了四颗硅麦，拾音阵列在这个价位算是豪华；外壳是卡扣加螺丝，暗扣多，拆完基本留痕，不刷机就别折腾拆机。

![](https://mmbiz.qpic.cn/mmbiz_jpg/SPAYvrNaPeRgf7FLBgrKfvJvpYUJQWCjXqhxeYXYp6THsq9lAvfwrBiavcb686gzftibzjK2dSR6N8G1CoLYEdSQ5nwMnxsKgeF1Vicuzm9Xzk/640?wx_fmt=jpeg&from=appmsg&watermark=1#imgIndex=3)

翻过来看主板另一面，中间是环形按键和指示灯，四周分布着测试点和屏蔽区域，做工比想象中规整。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/SPAYvrNaPeSEpJ1v84cHJgP7hypJlP5dntSw1xKY1deqfvIEtsYYMv6YgehIyjMXiaibzXpdiabaDX8aoeryDpH5ibaMMaJqdz42Oj6LTDZGRUM/640?wx_fmt=jpeg&from=appmsg&watermark=1#imgIndex=4)

主控芯片上印着全志R328-S2，旁边是电源和音频的贴片元件，没有一处多余。

真正的重头戏在软件。GitHub上有开源项目xiaoai-patch，已经适配LX05。流程不复杂：按README装好依赖，拔掉音箱电源再插上，趁上电那几秒执行identify抓住设备，刷入补丁固件，重启后音箱默认开启SSH，用户名root，密码open-xiaoai。连上之后，这台四十块的小东西就变成了你家里一台带喇叭的Linux小主机，装mico接进Home Assistant当TTS播报终端，门口有人、洗衣机洗完、天气快递都能让它开口。

但最上头的玩法，是给它接大模型，而且不用刷机。MiGPT或者xiaogpt这类开源项目，找一台常开的电脑或NAS跑起来，登录小米账号、填上音箱的DID，再挂一个API Key，豆包、DeepSeek、Kimi、智谱GLM、本地Ollama都能接。你喊一声，音箱负责收音和播放，模型在后台想好了再借它的嘴说出来。整个过程不碰固件，不想玩了把服务一关就恢复原样，LX05的配置参数社区里都有。

接上之后，玩法就打开了。我给它写了一段人设：白天是报天气、念日程的管家，晚上切成毒舌室友，专挑我熬夜的毛病；换个提示词，它变成耐心的英语外教，你说一句它纠一句；给孩子用，改成《十万个为什么》模式，语速调慢、音量调小。还能设记忆轮数，记得你昨天说过的话；设触发词，不用每次都喊唤醒词，说个暗号就换场。费用也不吓人，按token计费，日常聊天一个月花不了几块钱，想一分不掏就接本地Ollama，慢一点而已。

另一个很火的open-xiaoai，官方目前只适配小爱音箱Pro LX06和新款OH2P，LX05别照着视频硬刷，走MiGPT更稳。

2.4G WiFi在现在的路由器上有点挤；音质就是听个响；两颗A7的算力别想跑本地大模型，能跑的是云端API；接大模型之后响应会比原版慢半拍，一句话通常要等一两秒；电脑或NAS得常年开机，断网就变回普通音箱；刷机有翻车概率，不同批次固件不一样，刷之前务必记下版本号、备份分区，刷完第一时间关掉自动更新。

同价位能买什么。天猫精灵方糖、小度音箱，系统封得死死的，折腾空间几乎为零；成品AI玩具动辄两三百，小智套件便宜，但外壳、喇叭、麦克风都得自己配。而这台，40块加一条几块钱的API，就是一只会聊天、会换人设、还能继续刷机的AI音箱。买它买的不是音质，是参与感。

闲鱼上LX05大多是白色普通版，也有黑色万能遥控版，后者带红外，能顺手遥控老空调老电视，价格贵二三十；只想刷机玩，白色普通版足够。买前让卖家拍视频确认联网和出声，注意问清有没有原装电源。

你家吃灰的音箱是什么型号？评论区报出来，我看看哪台也能接上大模型。觉得有用点个在看，转发给那个总说智能音箱是智障的朋友。

折腾不息,捡漏不止。关注我,带你薅秃数码圈的每一根羊毛!

> Reference:
> 
> https://github.com/duhow/xiaoai-patch
> 
> https://github.com/idootop/MiGPT
> 
> https://github.com/idootop/open-xiaoai