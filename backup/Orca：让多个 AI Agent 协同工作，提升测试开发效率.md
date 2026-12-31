哈喽，我是 Raina。

在日常测试工作中，我们已经可以借助 Claude Code、Codex 等 AI 工具进行需求分析、测试用例设计、自动化脚本编写等任务。

但大多数情况下，我们还是习惯让一个 Agent 从头到尾完成整个任务。

如果换一种方式，让多个 Agent 分工协作呢？

比如在设计测试用例时，让一个 Agent 分析业务逻辑并生成测试用例，另一个 Agent 独立分析源码、识别潜在风险，再结合两者的结果检查测试覆盖情况。

今天给大家分享一个 GitHub 开源项目：**Orca**。

它将 Claude Code、Codex、Cursor CLI 等多个 AI Agent 集成到统一的工作环境中，支持并行执行、代码工作区隔离、代码审查及多 Agent 任务编排。

下面就结合几个测试场景，看看如何借助 Orca 实现多 Agent 分工协作，提升测试效率与质量。

![](https://mmbiz.qpic.cn/mmbiz_jpg/U0CAj2sKmUiarWxcwwXtmAHZTaQk1MmwBvxC1icicABicRQkqFKSafubRLZxfoAlO2BYfibSKffTqxicpFSvEiaHMroVSGWXU0n9z0naBxKdmPkJQM/640?wx_fmt=jpeg&from=appmsg&watermark=1#imgIndex=0)

1、Orca 是什么？
-----------

Orca 是 Stably AI 开源的 Agent Development Environment（ADE），可以理解为一个专门管理 AI Agent 的开发工作台。

它本身不是新的大模型，也不是自动化测试框架，而是将 Claude Code、Codex 等已有的命令行 Agent 集中管理起来，让多个 Agent 能够在统一环境中工作。

项目地址：https://github.com/stablyai/orca

目前支持的 Agent 包括 Claude Code、Codex、Cursor CLI、OpenCode、DeepSeek Harness 等。

具体可用能力取决于对应 CLI 的安装、认证及权限配置。

核心功能：
-----

*   多 Agent 并行执行： 同时启动多个 Agent，分别处理不同任务。
    
*   Git Worktree 隔离： 为不同 Agent 创建独立的代码工作区，减少代码修改冲突。
    
*   代码 Diff 审查： 查看 Agent 修改了哪些文件，并针对具体代码行进行反馈。
    
*   多 Agent 任务编排： 支持协调者拆分任务、分配 Worker，并汇总执行结果。
    
*   外部工具集成： 通过 Orca Bots 对接 GitHub、Slack、Linear 等工具，需要单独配置。
    
*   远程与移动端协作： 可以连接远程运行环境，在手机上处理 Agent 的消息。
    

![](https://mmbiz.qpic.cn/mmbiz_jpg/U0CAj2sKmUj97ib2PrNV0T0tPY0xEzIPmjHdU77UrJLuT17gvT2icyOnRR3dLn4220wic9tm2dtfmUzj14zibyV0qUudS3ZLYhyfPKFu5pBVjic4/640?wx_fmt=jpeg&from=appmsg&watermark=1#imgIndex=1)

2、多个 Agent 是如何协作的？
------------------

这里需要先区分两个概念：**多个 Agent 同时运行，并不意味着它们能够自动协作。** 

Orca 主要提供了两种工作方式。

### 2.1 多 Agent 并行执行

在同一个 Git 仓库中创建多个独立的 Worktree，分别启动 Claude Code、Codex 等 Agent，并为它们分配不同的任务。

例如，针对一个用户管理模块，可以进行如下分工：

![](https://mmbiz.qpic.cn/mmbiz_png/U0CAj2sKmUiaABJhycYa7fibCVjYSxjmfyicHk22icq2xiambdesvtw6hWhjuPuTiafRxyU8kh8RvibWalSW144lVribiayR7Ad8TTUBr61H1F1SkUe8/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=2)

不同 Agent 在各自的工作区内执行任务，互不干扰，最终由测试人员统一审查和整合结果。

### 2.2 多 Agent 协调执行

如果希望进一步减少人工分配任务的操作，则可以使用 Orca 的 Orchestration 能力。

由一个协调 Agent 负责拆分任务、启动 Worker、跟踪执行状态，并汇总各个 Agent 的执行结果。

这种方式更接近真正的多 Agent 协作。

不过，目前结构化 Orchestration 仍属于实验性能力，初次使用建议先从并行 Worktree 的方式开始。

3、安装和环境准备
---------

### 3.1 准备环境

使用 Orca 前，需要先准备以下环境：

*   macOS、Windows 或 Linux 系统；
    
*   Git，以及一个已经克隆到本地的项目仓库；
    
*   至少一个可以正常使用的命令行 AI Agent，例如 Claude Code 或 Codex。
    

如果需要同时使用多个不同的 Agent，则需要分别完成对应工具的安装和认证。

### 3.2 安装 Orca

官方下载地址：https://orca.dev/download

根据自己的操作系统选择对应的安装包即可。

Mac 用户也可以通过 Homebrew 安装：

```
brew install --cask stablyai/orca/orca
```

### 3.3 添加项目

首次打开 Orca 后，按照提示完成项目目录授权，并根据需要导入已有的 Claude Code 或 Codex 配置。

接下来，点击侧边栏的 **Add Repo**，选择本地 Git 项目。

如果没有现成的项目，也可以先准备一个用于练习的 Git 仓库。

完成配置后，就可以在 Orca 中管理项目和启动不同的 Agent 了。

![](https://mmbiz.qpic.cn/mmbiz_png/U0CAj2sKmUgXB5S1J4Ff9ocRHMzhKml0WSYqdb3V3Xj9D9sqVpDdMsbHEDykbBW4megaYJ9yzCgG956e5Uzxd24Wt3yRkOIzibBjbHZwhuU8/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=3)

4、实战一：让多个 Agent 并行分析测试需求
------------------------

假设现在有一个用户管理模块，需要测试人员完成业务逻辑分析、测试场景设计、接口自动化方案设计和风险检查。

借助 Orca，我们可以创建多个独立工作区，让不同 Agent 同时处理这些任务。

### 4.1 创建多个 Worktree

打开本地 Git 仓库后，点击仓库名称旁边的 “+”，分别创建三个工作区：

*   qa-claude
    
*   qa-codex
    
*   qa-review
    

每个工作区可以选择不同的 Agent。

Orca 会通过 Git Worktree 为它们创建独立的代码工作区，避免多个 Agent 同时修改同一份工作目录。

### 4.2 为不同 Agent 分配任务

**Agent 1：需求分析与测试场景设计**

```
请阅读当前项目的用户管理相关代码，梳理新增、查询、编辑、删除的主要业务流程。输出 test-plan.md，内容包括：1. 核心业务测试场景2. 正常流程与异常流程3. 输入参数边界4. 权限及数据安全风险先不要修改业务代码。
```

**Agent 2：接口自动化方案设计**

```
请检查项目现有 API 和测试目录，围绕用户管理接口设计自动化测试方案。重点关注：1. 正常请求与异常请求2. 参数校验3. 未授权访问4. 数据准备与清理5. 项目现有测试框架的复用优先使用项目已有的测试规范，不要假设不存在的接口。
```

**Agent 3：独立质量审查**

```
请独立审查当前项目用户管理模块的测试风险。重点关注：1. 越权访问2. 重复提交3. 非法参数4. 数据一致性5. 异常返回输出 qa-review.md，注明对应代码位置或接口依据，不要编造实际执行结果。
```

这样，三个 Agent 就可以同时从不同维度分析项目，测试人员不需要等待一个任务完成后，再启动下一个任务。

### 4.3 查看执行结果

任务执行过程中，可以通过 Orca 侧边栏切换不同的 Worktree，查看各个 Agent 的运行状态、生成文件和代码修改记录。

如果某个 Agent 的分析结果不符合预期，也可以继续向它反馈，让它进行调整。

![](https://mmbiz.qpic.cn/mmbiz_jpg/U0CAj2sKmUg0AULRia9qFWy71vVuBH7VLFBus5tJ0OH1dTZfQ9wTMANw2EnnF83kSxNcSZ1LdrrYNicETx805GU3gxSRymK8WDicNYDHg1kSw0/640?wx_fmt=jpeg&from=appmsg&watermark=1#imgIndex=4)

需要注意的是，三个 Worktree 的修改结果相互独立，并不会自动合并到同一个分支。

最终还需要测试人员对分析结果进行审查，选择需要保留的内容，再通过 Git 完成合并或让 Agent 辅助整合。

5、实战二：并行编写接口和 UI 自动化脚本
----------------------

除了需求分析，还可以将 Orca 应用到日常自动化测试开发中。

例如，一个项目既需要接口自动化，又需要 UI 自动化，就可以将这两项任务分别交给不同的 Agent。

### 5.1 接口自动化 Agent

在一个独立 Worktree 中启动 Claude Code 或 Codex，输入以下任务：

```
请检查项目现有 API 和测试目录，围绕用户登录及用户信息查询编写 pytest 用例。要求：1. 覆盖成功、参数错误、未授权访问、   登录态失效等场景。2. 优先复用项目已有请求封装和 fixture。3. 加入必要的断言和测试数据清理。4. 在环境允许的情况下执行测试。5. 记录真实的执行结果和失败信息。如果项目环境不支持执行，请说明具体原因，不要虚构测试结果。
```

### 5.2 UI 自动化 Agent

在另一个 Worktree 中启动不同的 Agent，负责 UI 自动化脚本：

```
请检查项目的 Web 页面和自动化测试基础设施，使用 Playwright 编写登录及用户信息展示的 UI 测试。要求：1. 优先使用 role、label 或 test id 定位。2. 加入必要的页面断言。3. 考虑登录态和测试数据管理。4. 加入必要的超时处理。5. 在环境允许的情况下执行测试并记录结果。6. 不要把未执行的测试标记为通过。
```

### 5.3 检查代码修改结果

两个 Agent 分别完成任务后，就可以通过 Orca 查看对应的代码 Diff。重点检查脚本是否符合项目规范、测试断言是否有效，以及是否存在重复代码、公共配置修改冲突、环境或数据依赖冲突，同时确认测试脚本是否经过真实执行。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/U0CAj2sKmUjGZzyNUoZ2AxPicc2PxKzqicNy0UF05v3PIHqaI7eE2RcKyqGw8zcQIGic208jsnuWFxnbAkdJeomtF0UwU2OhvXN5DV1MjhrU98/640?wx_fmt=jpeg&from=appmsg&watermark=1#imgIndex=5)

这种方式比较适合已经具备一定自动化测试基础的团队，让不同 Agent 分别承担不同工作，再由测试人员统一审核和整合。

6、进阶：尝试真正的多 Agent 任务编排
----------------------

前面两个案例，本质上还是多个 Agent 并行工作，任务需要由人工进行分配。

如果希望进一步实现自动化协作，例如：

1.  协调 Agent 接收测试任务；
    
2.  自动拆分需求分析、接口测试和质量审查任务；
    
3.  分别启动不同的 Worker；
    
4.  Worker 完成后汇报执行结果；
    
5.  协调 Agent 汇总结果并处理后续任务。
    

那么就可以进一步研究 Orca 的 **Orchestration** 能力。

它提供了 Run、Task、Dispatch、Worker、Message 等机制，用于管理任务创建、分配、执行及消息传递。

需要说明的是，这部分目前仍属于实验性能力，具体使用方式可能随版本变化。

### 6.1 启用实验性功能

在 Orca 的 Settings → Experimental 中启用相关编排能力。

然后在 Orca 管理的终端中查看运行状态：

```
orca status --json
```

### 6.2 创建编排任务

例如，我们希望协调 Agent 帮助分析用户管理模块的测试风险。

首先创建一次 Run：

```
orca orchestration run-create \--objective "分析用户管理模块的测试风险并形成检查清单"
```

然后创建具体任务：

```
orca orchestration task-create \--spec "审查用户管理接口的认证、授权及边界场景" \  --task-title "接口风险审查"
```

### 6.3 启动 Worker

根据上一步返回的 Task ID，启动对应的 Worker：

```
orca orchestration worker-start \--task <task-id> \--worktree new-child \--name api-audit \--agent codex \--setup run
```

其中，`<task-id>` 需要替换为实际返回的任务 ID。

Worker 启动后，就可以在独立工作区中执行对应任务。完成后，再通过编排机制汇报执行结果，由协调者继续处理。

实验性编排能力的具体命令和参数应以当前安装版本为准，实际执行前可以先通过以下命令查看使用说明：

```
orca skills get orchestration --full
```

7、Orca 对测试工程师有哪些价值？
-------------------

Orca 并不是直接帮我们完成某一种自动化测试，而是提供了一个组织多个 AI Agent 工作的统一环境。

结合日常测试工作，我认为有以下几个比较值得尝试的方向：

![](https://mmbiz.qpic.cn/mmbiz_png/U0CAj2sKmUgBNCVGMtKuBKWekj7Qv53yUIIVv5WXNE9e15LgU1dM0Ck6cT7j2B4PhUPwJC1zc4xKZdQCltDyyHPzXrb8HAXLICpSPVc2W5Q/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=6)

当然，多 Agent 并不意味着一定比单 Agent 效率更高，实际使用多 Agent 时，需要综合考虑 Token 成本、测试环境隔离、任务协调、权限安全及测试结果的真实性，并不是 Agent 越多，测试效率就越高。

8、写在最后
------

Orca 比较值得关注的地方，在于它将多个 AI Agent 的运行、代码隔离、代码审查和任务编排整合到了一个工作环境中。对于测试工程师，我建议先从两个 Agent 分工开始：一个负责编写自动化脚本，另一个负责独立审查。等流程稳定后，再逐步扩展到需求分析、接口自动化、UI 自动化和质量审查等多个方向。

如果你也对 AI 测试、Agent 测试、AI 赋能测试提效等方向感兴趣，欢迎加入我的知识星球[「Raina 的 AI 测试实战圈」](https://mp.weixin.qq.com/s?__biz=Mzk2NDQzMzMwNA==&mid=2247490206&idx=1&sn=6bba82533e71931c8a31d56355b5ef9f&scene=21#wechat_redirect)。

星球内持续分享 AI 测试实战教程、测试提效 Skill、自研 AI 测试平台、Agent 评测平台及多个实战项目源码，帮助大家将 AI 真正应用到日常测试工作中。