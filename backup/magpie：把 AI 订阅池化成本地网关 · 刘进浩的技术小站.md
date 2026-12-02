先说结论
----

[magpie](https://github.com/yetone/magpie) 是一个本地 AI 网关：把你所有付费的 AI 订阅（Claude、ChatGPT、Copilot、Gemini、Grok）和 API key（GLM、Kimi、DeepSeek 等）汇聚成一个本地池子，统一暴露给任何 agent CLI 使用，额度用完自动切换到下一个。GitHub 地址：**[https://github.com/yetone/magpie](https://github.com/yetone/magpie)**（MIT 协议，42k+ stars，作者是 yetone，即 avante.nvim 和 openai-translator 的作者）。

我为什么需要它：手上有多个 AI 订阅，主订阅有 5 小时窗口限额，窗口用完只能干等；同时机器上装了七八个 agent CLI，每个都有自己一套模型配置。magpie 解决的就是这两件事——**额度池化 + 配置统一**。

它做了什么
-----

| 能力 | 说明 |
| --- | --- |
| 计划池化 | 订阅 + API key + 本地模型统一供所有 agent 使用 |
| 故障转移 | 主订阅额度耗尽自动切到下一个，路由模式有 smart / order / rotate / usage / pace |
| 配置改写 | 为每个 agent 选模型，原子化改写其配置文件，保留原注释和格式 |
| 协议统一 | 一个网关统一 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种协议，含流式、工具调用、推理 |
| 用量统计 | token、费用、配额窗口、会话、上下文统计，支持 OTLP 导出 |
| 插件系统 | 基于 Bun，含网关中间件（param-override、model-map、system-prompt 等） |
| 附加能力 | web 搜索 MCP、图像/视频生成 MCP、Library（跨 agent 写入 MCP/skills/subagents）、配置同步（WebDAV/S3/GitHub） |

支持的 agent 约 100 个：Claude Code、Codex、Gemini CLI、Cursor CLI、Zed、VS Code Chat、JetBrains 系列、Qwen Code、Kimi Code 等；任何支持自定义 base URL 的工具也能通过环境变量接入。支持的 provider 覆盖 Anthropic、OpenAI、Google、Bedrock、DeepSeek、Kimi、智谱 GLM、Qwen、Ollama、LM Studio，以及任意 OpenAI/Anthropic 兼容 URL。

一个细节值得单独说：Claude 订阅的接入方式是**驱动你本机真实的 claude 二进制**（走 MCP 桥接），而不是伪造 API key——所以订阅账号是安全的，不会触发风控。

安装实录（macOS 15.8.2 arm64）
------------------------

官方安装方式有 curl 脚本、Nix、Go install、Docker，macOS 上 Homebrew 里已有官方 cask，比手动装 dmg 省事且能自动更新：

```
brew install --cask magpie 
```

装完得到三样东西：

| 项 | 结果 |
| --- | --- |
| App | `/Applications/magpie.app`，版本 0.1.3700 |
| CLI | `/opt/homebrew/bin/magpie`（软链到 app 内二进制） |
| 网关 | `http://127.0.0.1:3425` 自动监听 |

启动后它会**自动识别**你机器上的 agent：我机器上识别出了 Claude Code、Codex、Zed、Qwen Code、ZCode、WorkBuddy、CodeBuddy 七个；并且会从 Claude Code 现有登录中读到订阅账号，开箱即用。

**隐私提醒**：自动读取订阅账号这个行为默认是开的。在意的话关掉它：

```
magpie accounts discovery off   # 或 Settings → Privacy 
```

常用命令速查
------

```
magpie tui                          # 终端界面 magpie web                          # 浏览器界面（Web UI） magpie quota                        # 各订阅剩余额度 magpie usage                        # token/花费统计 magpie provider add deepseek sk-…   # 添加 API key magpie claude deepseek/deepseek-v4-pro   # 让 Claude Code 用 DeepSeek magpie group add "名字" models=… routing=smart   # 建路由组 magpie save work && magpie use work # 配置 profile 保存/切换 magpie update                       # 自更新 magpie uninstall                    # 还原所有 agent 配置 
```

使用提醒
----

*   **brew cask 版本会落后 GitHub release**（我装的是 0.1.3700，当时官方最新是 0.1.3727）。app 自带自更新，或手动 `magpie update`。
*   `/opt/homebrew/bin/magpie` 这个软链是安装时手工建的，`brew uninstall --cask magpie` 不会一并删掉。
*   新配置对 agent 生效需要**新开会话**，改完模型别忘了重开终端会话。
*   该仓库不接收 PR，反馈走 Discord。

值不值得装
-----

如果你的情况是：**只有一个订阅、只用一个 agent CLI**，magpie 对你是过度设计，直接用就行。但如果你和我一样——多订阅、多 agent、额度焦虑——它把“哪个订阅还有额度”和“这个 agent 用哪个模型”这两件本来要人肉记的事变成了自动的。一个本地网关吃下所有额度调度，成本是一次安装，收益是从此不用再开终端查配额。

* * *

GitHub：[https://github.com/yetone/magpie](https://github.com/yetone/magpie) · 官网：[https://usemagpie.ai](https://usemagpie.ai/)