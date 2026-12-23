GitHub上一个的开源项目，这两周在国内火了。几个粉丝把考研英语老师刘晓艳做进了射击游戏，答对一个单词开一枪，答错掉血，没记住的词下一轮接着出现。网页版不用注册，打开网址就能玩。

01/

这是个什么游戏

![](https://mmbiz.qpic.cn/mmbiz_png/mHJ9gta263vxkibokNkH8JPBsH5Pfu1lwADXgzMCXWL7b04icT8c653CEEGqJVrm5On9Xl54ibrPY4A4YmMS1lHTFS2Dlao8Iq04lOglVRkGY4/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=0)

背单词版的射击闯关。

进去先选词书，中考、高考、四级、六级、考研五本，再定每天背几个、每轮打几个词。手机上横屏玩，看词选意思；桌面版多一种拼写题，给你中文，让你把单词敲出来。

答对推进，答错掉血，血掉光这轮就结束。结算页把这一轮打过的词全列出来，错过一次的标成橙色，后面答对了标记也留着。

02/

在哪打开

网页有两个入口，都是官方的。

免安装网页版https://gityuanbao.github.io/liuxiaoyan-action/

B站Toy入口https://www.bilibili.com/toy/liuxiaoyan-action/index.html

网页版第一次打开要等十几秒加载。国内访问时快时慢，卡住就换B站那个。

想装到本地也有，GitHub仓库：https://github.com/gityuanbao/liuxiaoyan-action，安装包都在仓库右侧的Releases里。或者也可以直接复制仓库地址发给Agent，让它帮你下载。

03/

三种玩法

行动基地里摆着四个入口，词汇行动、远征战地、英语总监、记忆训练。

![](https://mmbiz.qpic.cn/mmbiz_png/mHJ9gta263tjRleVVwE7ica5LDTmH7f4zHTMRzeAB0Lp5bYG3mlWPuXs21O8OCyM7Hl9jrLhVmPRLYsMYtGiaKoKMgSfTOy7msaIAOm6sea34/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=1)

![](https://mmbiz.qpic.cn/mmbiz_png/mHJ9gta263tEoZIY3saxV3dTctXgT3CHnGQ3f7MeJiacWA7qWs9USpA943tLmf6hY46bzoicLcbmghpLbzJrTSYnKbzRDbKicgUZnYVQrcWEhc/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=2)

主玩法是闯关打怪。

词汇行动按关卡走，答对的词变成子弹打出去，错了就挨一下，血条在左上角。关卡往后走，词会变难，也会混进前面错过的词；远征战地分四个区域、十二关，节奏更紧。想只练某几个词，点收藏攒成自己的小词单。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/mHJ9gta263seqJ5w18ibicJIsWIMdwwPJLXwuyDl1MBaEruA4OnNwoBtibBg43tyvW5GwxozMibDAXLw16gsxvicyLbOzJ3OAXFlGWTP5Uh7whfQ/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=3)

第二种是抽干员、爬排行榜。  

答题给学习XP和哈弗币，抽一次干员花30个哈弗币，返3、6或9个，有5%的机会一次返300个，40抽保底给一个还没拿到的干员。B站Toy里还有排行榜，按累计XP排，每天能膜拜榜上一个人，领10个哈弗币。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/mHJ9gta263u8lv9nFvGt2nVOL9HRNhljtSVRNQcMMibRx7xOzauDrnYz6yRSdIrKWpyfvtv3XZRlkPwC2h7s9wSDujGHInf3yZFUeQ2fBJyw/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=4)

第三种是把自己的词表塞进去，要考专业课的用得上。  

词书设置里打开自定义词书，粘贴词条或者导入文件。支持UTF-8的TXT、CSV、TSV和JSON，单个文件最大2 MB，一本最多12,000条。CSV这样写就行。

  
  
  
CSV

word,meaningapple,苹果learn,"学习，得知"account for,解释

短语和单词能混在一本里。纯英文词表，游戏会试着用内置词库补释义，补不上的提示你自己填。![](https://mmbiz.qpic.cn/sz_mmbiz_png/mHJ9gta263sPQP1KhrfGmLrWY6ibviaxUXOjibqGEs23ZYrCxFoF1vIhDqiaXDYSp5keo2WU8c4Nqh52A3sTSOoXHlCicicFgIK6zuFqndvviaFOwE/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=5)

不关注Git源宝的账号也能玩。五本词书、词汇行动、远征战地、抽干员，这些都在游戏里，网页版连注册都没有。要账号的只有B站Toy里标准、精英、极限那三档挑战，关注并通过验证才解锁，不打也不影响主线。

04/

仓库能自己改

Godot工程、词库、界面脚本都在仓库里。词库放在 godot/data/books，四级是 cet4.json，考研是 ky.json，一个词条带word、meaning、phonetic、example几项。

想让游戏贴着自己的需求改，把仓库地址丢给Claude Code、Codex、Deepseek Harness这类能读代码的AI，说清楚要改哪里。比如把 cet4.json 换成专业课的词表，把每轮5个词改成3个，把界面上的「大学英语四级」改成你自己的课名，它自己会找文件，改完把动了哪几行列给你看。

改完要出成品，得装一个Godot，打开 godot/project.godot 重新导出网页版，双击就能看效果。想省事就只换词库，别的都不碰。

团队新增的代码和内容归Git源宝团队，第三方素材保留各自许可。

![](https://mmbiz.qpic.cn/mmbiz_png/mHJ9gta263t9ZlxnibVleJTkKglhulkGuTibPTwuSCSzUHJeQCtxeg5VFVquicdXem6icNZ5PsOTeVGR0sX7ZF6M9vEZq5ScgZR1D5pGAX6T1Tk/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=6)

05/

先玩哪个

先开网页版，选四级或考研，每轮5个词，打两轮看看结算页对不对胃口。这一步不用装东西，也就几分钟。

打得进去，再装Windows版，离线也能打。手机上装安卓版之前，先把允许安装未知来源应用的开关找出来，装完再关掉。

如果你身边有正在准备四六级、考研，手机里躺着三四个背单词软件的人，把这篇转给他。