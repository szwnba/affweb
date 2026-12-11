不知道关注我的伙伴里面，有没有喜欢折腾路由器的。

以前刷机还是有一定门槛的，哪怕网上有大佬分享了非常详细的教程，自己操作起来也经常出问题。

同样的命令，人家执行就没问题，到你这里就报错了。有时候连自己在哪一步出的问题都不知道，硬着头皮继续往下操作，搞不好路由器就变砖了。

![](https://mmbiz.qpic.cn/mmbiz_jpg/l9y0kgJa8ZHqxGL68iaDV1ibq4EgKeUYoYcn0XMEEVYdy54jDAxaoOj14ILcMIZibuJRz4LnumXZgvGZgJhH32Gna3pvh1K0QiapxpmrVBwxyH8/640?wx_fmt=jpeg&from=appmsg#imgIndex=0)

那么现在有了 AI，我们能不能直接把大佬的刷机教程扔给 AI，让它帮我们完成刷机呢？

最近刚好有这方面的需求，我就从某鱼上淘了一台 Redmi AX6 路由器，打算拿它试试。

![](https://mmbiz.qpic.cn/mmbiz_jpg/l9y0kgJa8ZEgmSk3vUJubtc1icb5qnVlXerzBMLRWgE05noKECW5sITvQGalMUSK0Y1nB4Wyqng2zwVxyicAicKDK8OibJEeK1icHMKYdKSVJXia8/640?wx_fmt=jpeg&from=appmsg#imgIndex=1)

这次的需求是将小米原厂系统刷成 OpenWrt 系统，同时让一台路由器发出多个独立的 WiFi 信号。

准备工作
----

这次使用的 AI 工具是腾讯的 WorkBuddy。

之所以使用 WorkBuddy，主要是它可以读取本地文件、调用终端执行命令，不需要我在 AI 和终端之间来回复制。

![](https://mmbiz.qpic.cn/mmbiz_png/l9y0kgJa8ZG7Bia98P2XKlXtgdKRfH137iaDj4TmSxlrLI2IAFoEsoomSVVwcjq5wBG7Uq2Kgic4j4AtyRNVgDTRTbvAAOXZ1EM2wEKa3I3fHM/640?wx_fmt=png&from=appmsg#imgIndex=2)

▲图/ 刷机工具和固件，已放置文末
-----------------

准备好以下东西：

*   Redmi AX6 路由器；
    
*   一根网线；
    
*   刷机工具及固件；
    
*   路由器后台管理账号和密码（放置文末，需要可领）；
    
*   WorkBuddy。
    

【此处插入路由器实物及刷机文件截图】

接下来，将参考教程、本地文件路径、路由器的相关信息提供给 WorkBuddy，并告诉它我的需求。

提示词也不用写得多复杂，我大概是这么描述的：

> 我需要将 Redmi AX6 路由器从小米原厂系统刷成 ImmortalWrt，请参考我提供的教程及本地固件，协助我完成刷机。你负责执行命令和检查结果，涉及分区修改和固件写入时先让我确认。如果需要断电、重启或者其他硬件操作，告诉我具体怎么做。

然后告诉 AI 刷机工具固件路径，路由器的管理账号和密码给 AI。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/l9y0kgJa8ZGJhhA66mH5iadibY9gTYO9KDQfmRwoJSDZZLvPiadWUFUqGpUnMzTj9dOMU8kvqibTlQrJUaPyDRl2wbojeI63CdEVb9BafMia4Kia4/640?wx_fmt=png&from=appmsg#imgIndex=3)

开始刷机
----

按照教程，整个刷机过程大概分为以下几个步骤：

1.  使用 XMiR-Patcher 开启路由器 SSH。
    
2.  修改启动参数，刷入中间固件。
    
3.  刷写 U-Boot 及相关分区。
    
4.  进入 U-Boot 界面，刷入 ImmortalWrt 固件。
    
5.  进入管理后台，安装插件及配置网络。
    

这些步骤里面涉及不少 Linux 命令，还有路由器分区、网卡 IP 地址修改等操作。

如果是以前，我估计得一边看教程，一边查这些命令到底是干什么的，生怕自己执行错了。

这次基本都交给了 AI。

![](https://mmbiz.qpic.cn/mmbiz_png/l9y0kgJa8ZGVib2KsYbdHZxBg9VoMb6joUNKBDWpT05V5jNf5rcJG1Jewd97icSKQykgR0Y5TQXL9FibiamnmtwoCQYyhoOHdeicRiavwy8fdKysk/640?wx_fmt=png&from=appmsg#imgIndex=4)

比较方便的是，AI 可以根据命令执行后的结果判断接下来应该做什么，而不是单纯照着教程往下执行。

比如路由器重启之后，管理地址从 192.168.31.1 变成了 192.168.1.1，后续的连接和操作也需要跟着调整。

![](https://mmbiz.qpic.cn/mmbiz_png/l9y0kgJa8ZHy6oUn3e0gajhPKRV2JWrBHkD8xkPML07nOmCicqOfK0KAovYJBjQW2Ljns8VuSbMnHUwvYZWgSpf3J2unibyQGZTXIqGUwic7nI/640?wx_fmt=png&from=appmsg#imgIndex=5)

至于我需要干什么呢？

插网线、拔电源、按 Reset 键，剩下的大部分时间就是看着 AI 干活。

这个门槛应该够低了吧？

![](https://mmbiz.qpic.cn/sz_mmbiz_png/l9y0kgJa8ZEd9gO0Gn2q0SkmIRxyU6w4yiaJicpBHBKbjqaYLW7tULKtuZibjxiaHpqNib33NoGzk1YUgV1FYHhvhpwpia9yMQLXGYQtosibzrTuL8/640?wx_fmt=png&from=appmsg#imgIndex=6)

当然，刷写固件和修改分区的时候，我还是建议自己确认一下。毕竟 AI 搞错了，大不了跟你说一句抱歉，路由器可是自己的。

配置多个WiFi
--------

刷完系统之后，接下来就是配置无线网络了。
--------------------

OpenWrt 比较好玩的一点，就是一台路由器可以创建多个 WiFi，并且可以给不同的 WiFi 配置独立的网段、DHCP 和防火墙规则。
---------------------------------------------------------------------

这部分同样可以交给 AI。

![](https://mmbiz.qpic.cn/mmbiz_png/l9y0kgJa8ZEWRq4IVloHJEKPnNu0tOlxcVFGTGxothJ2nCHXhmkLAw0ibE7bvibDatt8zOTia7pBTvEcYkF7203GQXeghTS3v1sZdXacXYYhDA/640?wx_fmt=png&from=appmsg#imgIndex=7)

配置完之后，拿手机分别连接几个 WiFi，测试一下能不能正常获取 IP 和上网。

至于其他插件的安装和网络配置，有什么需求继续跟 AI 说就行了。

我有话说
----

其实这次刷机，我比较感兴趣的不是 OpenWrt，而是 AI 的这种使用方式，在某些软硬件上的配合，真的可以降低很多门槛。

现在有了这种能够操作电脑的 AI 工具，倒是可以把以前那些嫌麻烦、没时间研究的东西重新捡起来折腾一下。

![](https://mmbiz.qpic.cn/mmbiz_png/l9y0kgJa8ZGd2o6gDYexv8oBtct4rboWgGqUnXsgmgaJjNYd9d7H04zj8QMUauHLO9YkBR4OMme2ibLExhlu84dxXe51lnIkorAdLI4Zdxy8/640?wx_fmt=png&from=appmsg#imgIndex=8)

当然，也不是说以后刷机就完全不需要懂技术了。该备份的东西还是得备份，固件和路由器型号也得确认，别 AI 说什么就信什么。

不过还是真郑重说明，国内的 AI，我们使用它，就应该要符合国内的网络环境，也要遵循咱的网络环境和规则，不可滥用。

当然，AI 也会保持边界，阻止你干一些不合理的事情。

![](https://mmbiz.qpic.cn/mmbiz_png/l9y0kgJa8ZHaTkqKvIzSyUF0thtgRQqXa4CunbeBZM9CJoQkqibeiaKzdwTAB8fD3H4pZ95GiaeqcpxGxMIyPAsRuGXMQW24mOclVibeaiajx548/640?wx_fmt=png&from=appmsg#imgIndex=9)

如果需要刷 OpenWrt，需要将刷机工具及固件告诉 AI，如有需要工具，则后台回复【OpenWrt】即可获取。

****👏****更多精选内容，请多关注！👏****