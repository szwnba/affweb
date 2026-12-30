前面一直在折腾 Muse，还让它接管过一台 ThinkSmart。[我的新玩具 ThinkSmart View，200 块钱捡到宝了！](https://mp.weixin.qq.com/s?__biz=MzIzMzQyMzUzNw==&mid=2247520900&idx=1&sn=95bb3812cf208768d03fa1173ffacf26&scene=21#wechat_redirect)

然后就开始惦记家里那些闲置的安卓设备了。

旧手机、旧平板，还有电视盒子，其实都还不错，屏幕、摄像头、麦克风、扬声器一样不少。

可以通过Muse来接入它们焕发第二春。

![](https://mmbiz.qpic.cn/mmbiz_png/iacaCWlP1x1xdsHbPKR5cM1pP7eCsv2FBKoAFicfRcKzdgpewISx8d36mRK6fJhV3q5QaNrEzHSdicHwQFQq7CxASWxzRxHEwooFWchG5zliaMY/640?from=appmsg&watermark=1#imgIndex=1)

刚好，GitHub 上有人开源了一个项目，叫 **Muse Gadget Everywhere**。

**只需要安装一个 APK，就能把安卓手机、平板甚至电视盒子，变成 Muse 可以远程控制的智能设备。** 

不用 Root，也不用自己部署一套复杂的运行环境。

安卓 7.0 以上就可以尝试。

这下家里的旧设备又有活干了。

先给 Muse 安排一块屏幕
--------------

平时用 Muse，基本都是在聊天窗口里给它安排任务。[Muse Space 抄袭小微，打造个人AI操作系统](https://mp.weixin.qq.com/s?__biz=MzIzMzQyMzUzNw==&mid=2247521000&idx=1&sn=191466b7f81c7b43146a63ff8f37625c&scene=21#wechat_redirect)

查资料、写代码、操作电脑，这些已经玩得挺熟了。

不过我一直想让它直接出现在现实生活里。

比如桌面上放一台平板。

早上让 Muse 把天气、日程和待办事项直接显示在屏幕上。

电脑正在执行长任务，就把进度同步到旁边的小屏幕。

有新消息或者需要处理的事情，直接让设备开口提醒。

甚至可以在屏幕上显示几个按钮，点击后执行预先配置好的操作。

以下是这个APP安装好之后界面，通过它可以快速的对这到Muse的SDK。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/iacaCWlP1x1zfxEVZSDYVUhw2A28AALzibskz3nho4AMnicDYn8dt8PB763s6kjicVgweaM7eRhpQ3LT6S8nSWVvkxI9telCLvCAaTwfqKmgmNs/640?from=appmsg&watermark=1#imgIndex=2)

这个项目集成并提供了显示卡片、图片、按钮以及安卓 TTS 语音朗读功能。

旧设备的屏幕和扬声器终于能被 Muse 用起来了。

功能比想象中还多
--------

能够实现的功能还不少。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/iacaCWlP1x1xQdzuzWg9zZwsIibIZLb9l26w1jcs4Y7z1A1O1R9bkWYMtLabuf4QSQM7r5NzSiatYVGYBGelRLGkFzNBwEvvSb64PAHKDBQH0I/640?wx_fmt=jpeg&watermark=1#imgIndex=3)

比如媒体播放。

支持安卓原生音视频、播放队列、字幕和播放控制，还能选择其他 Cast 接收设备。

再摄像头和麦克风。

经过用户授权，可以拍照、按住说话，还支持设备端中文 OCR 和条形码识别。

这旧手机就能充当一个带视觉能力的 Muse 终端。

比如把设备放在桌面上，拍下一张纸质文件，让它识别文字，再交给 Muse 继续处理。

另外还有本地自动化场景。

可以手动触发，也可以在服务运行期间根据时间或者事件执行。

甚至还预留了 Home Assistant 和 MQTT 集成。

家里如果已经部署智能家居，后面就有更多玩法了。

安装没什么门槛
-------

GitHub Releases 页面已经提供编译好的 APK。

下载对应版本，安装到安卓设备。

打开应用，点击 Start service。

先在本地发送一张消息卡片，确认屏幕能正常显示。

然后进入 Pair with Muse。

到 gadgets.muse.ai 获取 SDK Token，完成配置。

再打开 Muse 手机 App，在 Settings → Devices → Add Device 里添加设备。

![](https://mmbiz.qpic.cn/mmbiz_jpg/iacaCWlP1x1yp5wHfGJnxEiaefruTibPGKSulCmwvuowB7SAa6Bv8viaFNY3w3owDuvUj6NkJv8Z35MjZlVsprRBcVTPQwMAxnqfd0GJTjQFSGs/640?wx_fmt=jpeg&watermark=1#imgIndex=4)

配对成功后，等待显示 Connected to your Muse。

以后就可以直接在 Muse 对话中给设备发送指令。

现在翻出一台旧安卓手机，屏幕、电池、摄像头、麦克风全都有。

一分钱硬件钱都不用再花。

**折腾 AI 的快乐又增加了，家里吃灰的电子垃圾也终于有了重新上岗的机会。** 

项目地址：hypery11/muse-gadget-everywhere