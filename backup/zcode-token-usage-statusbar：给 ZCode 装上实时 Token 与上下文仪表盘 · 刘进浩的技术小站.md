先说结论：[zcode-token-usage-statusbar](https://github.com/ByteRax/zcode-token-usage-statusbar) 是 ZCode 桌面端的用量与上下文可观测插件（MIT 协议，纯 Python 标准库 + 原生 JS，零第三方依赖），把每回合生成速度、Token 消耗、缓存命中率、上下文容量占比、订阅额度和 Git 状态直接浮在输入框下方，同时提供 `/usage`、`/context` 命令和 `token_usage` MCP 工具。如果你重度用 ZCode 写代码、关心上下文膨胀和订阅额度消耗，它是能把「盲飞」变成「带仪表盘飞行」的高性价比补件。

为什么需要它
------

用 Coding Agent 久了，有两个很现实的痛点：

1.  **上下文黑盒**：对话越长、工具输出越重，总觉得模型变笨或变贵，但不知道是系统提示词占了大头、还是某几次全量读文件把上下文撑爆了，也不知道什么时候该果断新开会话。
2.  **成本与配额没体感**：订阅制按 Token 计费、高峰时段还有倍率，但单轮烧了多少、缓存命中率高不高、子代理偷偷花了多少、套餐窗口还剩多少，平时根本看不到，只能等限流弹窗出来才后知后觉。

`zcode-token-usage-statusbar` 解决的就是「实时可观测 + 历史可复盘」两件事：干活的时候扫一眼底部状态条就有数，事后还能按会话、按模型、按工作区拉账单复盘。

核心能力一览
------

| 维度 | 具体能力 | 使用入口 |
| --- | --- | --- |
| 底部悬浮状态条 | 实时展示生成速度（tok/s）、本回合/本会话/今日 Token、缓存命中率、子代理用量、上下文容量圆环、套餐额度 chip、Git 状态 chip | 桌面端输入区下方，点 `⚙` 开关各项显示 |
| 逐问速率行 | 每次回答末尾自动追加一行：即时 tok/s（含思考）、首字延迟（TTFT）、输出 Token、生成耗时、会话累计 | 自动渲染，无需触发 |
| 上下文可视化 | **上下文组成**（当前会话系统提示/历史消息/工具结果占比）与 **上下文洞察**（跨会话总览，ZCode 4.0+ 扩展视图） | 悬停右下角圆环 →「上下文明细」，或左侧主导航「上下文洞察」 |
| 对话内查询与 MCP | 提供只读 MCP 工具 `token_usage` 与同名 Skill，支持按今日、近 N 天、会话、模型、工作区统计 | `/usage`、`/context` 或直接自然语言提问 |
| 工程辅助能力 | 套餐多账号切换（Account hub，默认关）、自动压缩阈值微调（auto-compact patch）、模型拉取与检测、手机远控数据推送（默认关）、可选读取 WorkBuddy 数据源 | 悬浮条 `⚙` 面板或 `~/.zcode/zcode-token-usage-statusbar/config.json` |
| 像素伙伴与素材库 | v1.5.30+ 新增输入卡顶缘交互式像素宠（原生 6 项 / 8 种造型 + 11 款昼夜摆件），v1.5.31+ 新增 Codex V1/V2 精灵素材库（内置「智谱娘 · 小谱」，支持画廊在线解析与本地 ZIP 导入，支持叠塔、16 向环视与窗口内自由停放） | `⚙ → 像素伙伴`，或右键点击舞台上的任意宠物直达 |
| 诊断与回退 | 只读体检脚本逐项检查登记/注入/运行时状态，并支持一键退回纯原生模式 | `/zusage-doctor`、`/uninstall-overlay` |

### 界面样式一览

下面截取了几个日常最高频看到的界面区域（本机实拍仅裁剪插件条本身，已避开项目名、路径与会话内容；弹窗与洞察面板采用开源仓库 MIT 示例图）：

*   **底部悬浮状态条与工具栏 Chip（本机实拍）**：输入框工具栏里直接显示多仓 Git 改动统计、5 小时/7 天套餐剩余额度、上下文容量圆环；下方状态条依次列出思考耗时、本轮/本会话/今日/项目 Token 消耗、工具调用次数与子代理消耗，最右侧 `⚙` 进入设置面板。

![](https://liujinhao.site/uploads/2026-12/26195d8087bc.jpg)

*   **顶栏系统资源监控胶囊（本机实拍）**：切到系统监控视角可实时查看 CPU、内存、存储和网络吞吐。

![](https://liujinhao.site/uploads/2026-12/0ab0638d57a0.jpg)

*   **回答末尾逐问速率行**：每条回复结束后确定性追加一行，展示模型、本轮 tok/s、首字延迟（TTFT）、输出 Token、生成耗时、峰值速度与预估费用。

![](https://liujinhao.site/uploads/2026-12/a6c9318aa0e8.jpg)

原理与安全边界
-------

装这类桌面客户端插件，最该先看清的是「它改了什么」和「数据会不会外传」。翻完源码和文档，它的边界划得很干净：

*   **悬浮条是怎么挂上去的**：安装悬浮条会修补 ZCode 桌面端的 `app.asar`（注入主进程 loader `inject-main.cjs` 与渲染进程 DOM 脚本 `overlay.js`），原文件会留备份；后续版本升级时，`overlay.js` 和统计模块支持热加载，只有注入壳层变更才需要重启。
*   **不想要 asar 补丁也能用**：执行 `/uninstall-overlay` 会还原 `app.asar` 并写入豁免标记 `.plugin-overlay-optout`，进入 **Zero-Patch 纯原生模式**——此时悬浮条移除，但 ZCode 4.0+ 原生扩展视图（上下文洞察/上下文组成）、`/usage` 命令和 `token_usage` MCP 工具全部照常工作。
*   **本地只读，不上传对话**：统计逻辑只读本地 SQLite（默认 `~/.zcode/cli/db/db.sqlite`），不上传任何对话正文或工作区路径。
*   **联网行为全部可关**：
    *   套餐额度 chip 默认开启，它在进程**内存中**读取宿主已保存的 OAuth 凭据去查官方用量接口，凭据不落盘、不进日志；介意的话在配置里设 `"quota_enabled": false` 即可彻底停用。
    *   预估费用每 12 小时从公开源 `models.dev` 拉一次模型单价与汇率（只下载不上传），可通过 `"pricing": {"fetch": false}` 关闭。
    *   Git chip 只跑本地只读 `git` 命令，不联网、不 fetch。
    *   宠物素材库仅在主动点击「在线解析/安装」时访问白名单画廊域名（`api.github.com`、`raw.githubusercontent.com`、`petdex.dev`、`assets.petdex.dev`），只做纯文本命令解析，**不执行任何 shell / `npx` / `curl` 命令**，不传凭据或安装统计；本地 ZIP 导入完全离线，素材独立存放在 `~/.zcode/zusage-pets/`。
    *   手机远控推送默认关闭，开启后也只经 ZCode 官方 relay 传数值指标，不含聊天文本和凭据。
*   **零外部依赖**：后端脚本只需要 Python 3.8+ 标准库，并优先使用 ZCode 3.19.0+ 自带的托管解释器 `zcode-python`，省去了本机 Python 环境折腾（尤其在 Windows 上能避开 Microsoft Store 存根的坑）。

安装与常用命令
-------

### 安装步骤

1.  在 ZCode 中进入 **Settings → Plugins → Add marketplace**，添加官方发布频道：

```
https://github.com/ByteRax/zcode-token-usage-statusbar#plugin-releases 
```

如果本机访问 GitHub 不稳定，直接改用官方维护的 GitCode 镜像（注意 `.git` 后缀不能省略，且需要本机装有 `git`）：

```
https://gitcode.com/tanranran/zcode-token-usage-statusbar.git#plugin-releases-gitcode 
```

2.  安装并启用 **ZCode Token Usage Statusbar**。
3.  新开一个会话（触发 `SessionStart` hook 自动注入），或手动执行 `/install-overlay`。
4.  **完全退出 ZCode 再重新打开**——macOS 点左上角红叉只是关窗口，进程仍在后台常驻，必须 `⌘Q` 或从菜单栏/托盘彻底退出。

### 常用命令速查

```
/context                  # 查当前会话上下文摘要，并给出可视化面板入口/usage                    # 当前会话 + 今日用量/usage today              # 今日汇总/usage week               # 近 7 天汇总/usage days:30            # 近 30 天每日趋势/usage sessions           # 最近会话列表（可带数量如 sessions:20）/usage session:<id前缀>   # 指定会话详情（含按模型与子代理拆解）/usage models             # 按模型统计/usage workspace:<关键词> # 按项目/工作区聚合主会话与子代理用量/zusage-doctor            # 只读体检：排查状态条或 chip 不显示的原因/uninstall-overlay        # 撤掉 app.asar 补丁，退回 Zero-Patch 纯原生模式
```

配置文件在 `~/.zcode/zcode-token-usage-statusbar/config.json`，按需合并覆盖即可：

```
{ "quota_enabled": true, "answer_rate_line": true, "insights_entry_enabled": true, "plugin_auto_update": true}
```

也可以直接点悬浮条最右侧的 `⚙` 图标在图形面板里切换**默认 / 药丸 / 精简**三种状态条样式、拖拽调整显示项顺序与折叠优先级、开关套餐额度或直接点击左下角「重启 ZCode」：

![](https://liujinhao.site/uploads/2026-12/4e142d6d6040.jpg)

安装与排查踩坑实录（macOS / ZCode 4.1.2）
------------------------------

这次我在 macOS 15（arm64）+ ZCode 4.1.2 上重装这枚插件时，连踩了两个很有代表性的坑，排查过程本身比安装步骤更有参考价值。

### 坑一：旧版残留运行时引发的「镜像渠道死锁」

现象：GitHub 市场能添加但拉包两次 fetch 失败，按预案切换到 GitCode 镜像后，插件本身顺利装进了缓存（v1.5.28）。但紧接着执行 `/install-overlay` 时，在 `sync_runtime` 阶段直接报错退出，怎么重试都过不去：

```
ValueError: 运行时同步验收失败: [zusage-plugin] sync failed:远端自动更新仅支持已注册的 GitHub 仓库来源，不能回退开发分支
```

明明 1.5.28 源码里已经完整支持 GitCode 渠道，为什么还是拒掉？顺着校验器入口往上追，才揪出根因：

*   `sync_runtime` 为了防止运行目录被篡改，默认优先加载**运行目录（`~/.zcode/zcode-token-usage-statusbar/`）里冻结的旧版校验器**。
*   我这台机器两个月前装过 v1.4.3，后来卸载时清掉了补丁，但运行目录里残留着 1.4.3 时代的冻结模块 `plugin-release.cjs`——那个年代插件还没支持 GitCode 镜像。
*   于是形成了一个经典的**升级死锁**：旧校验器不认识新渠道，直接 fail-closed 拒绝同步；同步被拒，新版运行时就永远进不了运行目录。

**解法**：把插件缓存目录里的新版运行时文件手动覆盖进 `~/.zcode/zcode-token-usage-statusbar/`，让新版校验器接管，再重新执行 `overlay_install.py install`，一次校验通过、完成注入。顺手把这个问题整理成了带三场景验证的迁移兜底方案（仅当 `plugin-runtime.json` 记录版本低于当前插件版本时触发 seed + 新校验器重验，保留 fail-closed 边界），准备提给上游。

### 坑二：装完重启后，状态条、chip 和速率行全没出来

现象：安装成功并重启后，左侧导航的「上下文洞察」原生入口出现了，但输入框下方空空如也——没有状态条、没有额度 chip、回复末尾也没有速率行。跑 `/zusage-doctor` 居然是 25 OK / 0 FAIL，只有一条不起眼的 WARN：`pending-sync 1.5.29`。

顺着进程和运行时状态逐层排，很快把时间线还原出来：

1.  **进程没真正退出 + 版本卡在临界点**：我第一次「重启」发生在 13:32:03，加载的还是不适配 ZCode 4.1.2 的 1.5.28 运行时，`inject-main.cjs` 在新版本宿主里初始化失败退出；33 秒后（13:32:36），插件后台刚好把适配 4.1.2 的 1.5.29 同步落盘，所以 doctor 报了 `pending-sync`。
2.  **macOS 关窗陷阱**：排查中途以为自己重启了两次，用 `ps` 一看主进程 PID 和启动时间纹丝不动——只关了窗口，Electron 主进程压根没退出，所以 1.5.29 的运行时一直没机会加载。
3.  **验证闭环**：真正 `⌘Q` 彻底退出 ZCode 再打开后，`engine-patch` 4.1.2 正常挂载、底部状态条和额度 chip 立刻出现，`/zusage-doctor` 变成 **26 OK / 0 WARN / 0 FAIL**（后来还自动升到了 1.5.30）。

这里总结一条排查铁律：**只要看到 `/zusage-doctor` 里有 `pending-sync` 或改完没生效，第一步先用 `ps` 确认 ZCode 主进程 PID 真的变了，别被 macOS 的关窗行为骗过去。** 

怎么配合它做上下文与成本管理
--------------

装完插件不是为了看个炫酷数字，而是为了把观察反哺到日常工作流里：

*   **盯着上下文圆环定切会话时机**：圆环接近预警线就果断收尾开新会话，把「方案评估 → 编码实现 → 联调验证」拆到不同会话里，只带结论不带冗长过程，既省 Token 又避免模型注意力漂移。
*   **用「上下文明细」抓上下文黑洞**：悬停右下角容量圆环或打开 Context 面板，就能按「消息 / 系统工具 / 技能 / 系统提示词」拆出占比，连同平均缓存命中率、自动压缩阈值和套餐窗口进度一起展示——如果是工具结果占比过高，通常说明直接整读了大文件或让长日志直接刷屏了，改成先定位行号再局部读、长输出落盘给路径，下一轮就能立竿见影地瘦身。

![](https://liujinhao.site/uploads/2026-12/1b398afb0607.jpg)

*   **用「上下文洞察」与 `/usage` 复盘优化收益**：点开左侧主导航的「上下文洞察」面板，可以按今天 / 近 7 天 / 近 30 天查看 Token 与费用趋势、缓存命中率、各模型均速与明细、限流重试率和压缩健康度；配合 `/usage sessions` 与 `/usage workspace`，改完全局指令、调整完子代理分工后降本到底有没有效，一眼见真章。

![](https://liujinhao.site/uploads/2026-12/73f058aca9c9.jpg)

附带彩蛋：像素伙伴
---------

v1.5.30 起还顺手带了一套像素宠物：在 `⚙ → 像素伙伴` 里选几只原生像素宠（GLM 小智、Claude 蟹、Gemini 猫、GPT 白龙等），它们会趴在输入卡顶缘随 AI 状态干活——思考、敲键盘、完成后撒花、空闲 60 秒打盹，还能轻戳、拖拽叠塔。v1.5.31 加了「我的宠物」素材库，可导入 Codex V1/V2 精灵图宠物。纯属陪玩性质，与用量统计无关，不想要点「全员休息」即可。

![](https://liujinhao.site/uploads/2026-12/49aa91c02887.jpg)

* * *

项目地址：[ByteRax/zcode-token-usage-statusbar](https://github.com/ByteRax/zcode-token-usage-statusbar)（GitHub） · [tanranran/zcode-token-usage-statusbar](https://gitcode.com/tanranran/zcode-token-usage-statusbar)（GitCode 镜像）

本文首发于 [engineering-notes](https://liujinhao.site/posts/zcode-token-usage-statusbar/) · https://liujinhao.site/posts/zcode-token-usage-statusbar/ · 转载请保留链接