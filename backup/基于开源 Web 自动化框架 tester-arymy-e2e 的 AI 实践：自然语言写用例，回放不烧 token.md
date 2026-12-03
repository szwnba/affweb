**摘要：** 本文记录我在开源 Web 自动化测试框架 tester-arymy-e2e 上的探索实践：搭建示例工程、写用例、接 CI、踩坑。框架支持用自然语言描述用例——第一次执行时由 AI 操作页面、会消耗 token；框架会把动作录制下来，后续执行直接回放，不再消耗 token。本文先介绍项目用到的技术栈与工具，再讲框架机制、实践过程、实际效果与快速上手。

**关键词：** AI 自动化测试、Web UI 自动化、tester-arymy-e2e、Node.js、TypeScript、Playwright、Jenkins、自然语言写用例、回放缓存、AI 自愈

一、先介绍技术栈与工具
-----------

先说明本文的定位：tester-arymy-e2e 本身是一个开源框架，不是我从零写的。本文记录的是我在它之上做的一次完整实践——搭示例工程、写 25 条用例、接 Jenkins、踩坑和总结，重点讲“怎么用、怎么落地”，而不是“我发明了一个框架”。

很多项目介绍一上来就讲“我做了什么”，但对读者不友好——不知道你用了什么工具、为什么选它。所以这篇先把技术栈摊开。

### 1.1 主要工具

| 工具 | 版本/说明 | 在项目里的作用 |
| --- | --- | --- |
| Node.js | ≥ 24.8（实测 24.15） | 运行 JavaScript/TypeScript 的运行时 |
| e2e CLI | 0.25.0 | 框架的测试运行入口，统一命令 e2e run |
| @e2e-dev/web | 0.17.0 | 浏览器引擎适配层，基于 Playwright 驱动 Chromium |
| TypeScript | 7.0.2（strict） | 写用例和配置的语言，tsc --noEmit 做类型检查 |
| Jenkins | 2.592（JDK 21） | 持续集成（CI），自动跑测试、失败自愈 |

运行时：程序运行所需的环境；Playwright：浏览器自动化库；Chromium：Chrome 开源内核浏览器。

### 1.2 为什么选这套技术栈

| 选择 | 原因 |
| --- | --- |
| Node + TypeScript | 前端测试生态最成熟；TypeScript 能在写用例时发现类型错误 |
| e2e CLI + Playwright | 不自己造浏览器驱动；Playwright 的定位、等待、trace 能力成熟 |
| 确定性 locator 为主 | 核心回归不依赖模型，稳定、可进 CI |
| 大模型只用于 agent/自愈 | 控制 token 成本，避免“每次跑都烧钱” |
| Jenkins | 团队已有 CI 时可直接接；Windows/Linux 都能跑 |

二、要解决的痛点
--------

做过 Web 自动化的同学大概都经历过：

*   手写 Playwright / Selenium：稳定，但要写大量定位器（locator，找页面元素的方法）；页面一改版就大面积报红；
*   纯 AI agent：用自然语言让模型操作页面，写起来爽，但每次执行都调用模型——慢、贵、结果还可能不稳定；
*   接 CI 之后：失败没人看、报告难查、自愈不敢用，套件慢慢荒废。

tester-arymy-e2e 这个开源框架提供的折中方案是：

> 第一次让 AI 把自然语言变成可执行动作，之后把动作回放，不再调用模型。

本文要验证的就是：这套机制在真实项目里到底能不能跑通、能不能接 CI、维护成本怎么样。

三、开源框架 tester-arymy-e2e 的核心机制
-----------------------------

tester-arymy-e2e 是一套 AI 驱动的 Web UI 自动化测试框架（开源项目）。

它提供的一条执行模型是：

```
`自然语言描述用例``  → 第一次执行：AI 理解页面、决定动作（消耗 token）``  → 录制动作到缓存（cache）``  → 后续执行：直接回放（replay），0 token``  → 需要时把核心链路固化为确定性代码（长期 0 token）`
```

命令行入口是 e2e，浏览器引擎基于 Playwright 驱动 Chromium。

四、三个核心能力
--------

### 1\. 自然语言写用例

把“输入待办、点击添加、检查列表出现该条”用一句话交给 agent（智能体）：

```
`test('用自然语言创建一条待办', { tags: ['agent'] }, async ({ app, screen, agent }) => {``  await app.open('/');``  await agent.act('type "buy milk" into the todo input, then click Add');``  await expect(screen.getByTestId('todo-item').getByTestId('todo-text')).toHaveText('buy milk');``});`
```

流程可以交给模型，但结果断言必须由你写死——否则无法回归。

### 2\. 回放：第一次消耗，之后 0 token

| 步骤 | 发生什么 | token |
| --- | --- | --- |
| 第一次执行 | AI 理解页面并操作，动作被录制 | 消耗 |
| 第二次执行 | 直接回放录制动作，不再问模型 | 0 |
| 缓存失效 | 严格模式报 REPLAY\_STALE，提示更新缓存 | 不偷偷调用 |

缓存目录是 .e2e/cache/，可以提交到仓库或让 CI 持久化，团队共享 0 token 回放；CI 建议加 --strict-cache，防止缓存失效后悄悄烧 token。

### 3\. AI 失败诊断 + 自愈

用例失败后先分类（triage）：

| 分类 | 含义 | 是否自动修 |
| --- | --- | --- |
| A | 定位器失效/不唯一/动作失败 | ✅ 可 AI 修 |
| B | 断言不符（行为变化） | ❌ 只报告 |
| C | 环境/应用不可达 | ❌ 查环境 |
| D | 超时/时序 | ❌ 修等待 |

自愈（heal）只处理 A 类，且有硬性护栏：

*   只允许改 tests/ 下的定位器/等待；
*   断言不可改（防止把 bug 写成预期）；
*   用例数量不变、oldString 唯一；
*   最多 3 轮，失败自动回滚；
*   三重验证：typecheck → 单文件 → 全量；
*   只推 heal/<时间戳> 分支，人工 review 后合并。

五、工程能力
------

| 能力 | 说明 |
| --- | --- |
| 登录态复用 | test.setup + session，只登录一次 |
| 用例隔离 | 每条用例独立 context，不依赖上一条数据 |
| 数据唯一 | 运行级唯一标题，避免并行冲突 |
| 标签分层 | smoke / regression / agent / demo / flaky |
| 多环境 | 本地自动启动应用；远程直接连 APP\_URL |
| 报告与证据 | 单文件 HTML、失败截图/录像、trace、junit |
| 并行与分片 | workers、--shard 1/3 |
| CI | Jenkinsfile：拉代码 → 装依赖 → 冒烟 → 全量 → 诊断/自愈 → 归档 |
| 质量治理 | flaky 统计、质量指标、数据/环境治理方案 |

六、项目结构
------

```
`daymark-e2e/``├─ e2e.config.ts        # 框架配置：测试范围/并行/浏览器/应用/报告``├─ tests/``│  ├─ fixtures.ts       # 统一入口：test/expect/describe + 公共 fixture``│  ├─ helpers/          # 登录、添加待办等公共动作``│  ├─ auth.setup.e2e.ts # 登录一次并保存 session``│  └─ *.e2e.ts          # 用例``├─ scripts/``│  ├─ triage.mjs        # 失败诊断``│  ├─ heal.mjs          # AI 自愈``│  ├─ heal-if-needed.mjs# 条件自愈（仅 A 类调模型）``│  ├─ flaky-report.mjs  # flaky 统计``│  └─ metrics.mjs       # 质量指标``├─ docs/                # 文档``├─ Jenkinsfile          # CI 流水线``└─ package.json`
```

示例工程包含 14 个用例文件 / 25 条用例（1 条 setup + 24 条业务用例），覆盖登录、登录态、待办增删改、完成、分页、输入约束、存储异常等。

七、快速开始
------

### 1\. 环境

*   Node ≥ 24.8；
*   一个终端（Windows PowerShell / macOS Terminal）。

### 2\. 安装依赖

```
`npm ci``npx @e2e-dev/web install chromium`
```

### 3\. 跑起来

```
npm run test:e2e
```

预期输出：

```
`Test Files  14 passed (14)``     Tests  25 passed (25)``  Duration  约 15~20 秒``HTML report  .e2e/report.html`
```

### 4\. 打开报告

```
`# Windows``start .e2e\report.html``# macOS``open .e2e/report.html`
```

### 5\. 大模型配置（可选）

核心 25 条用例不需要大模型。只有自愈和 agent 用例需要：在服务商控制台创建你自己的 API Key，复制 .env.example 为 .env，填入 MODEL\_BASE\_URL / MODEL\_ID / MODEL\_API\_KEY，再执行：

```
npx e2e doctor --check-model
```

示例工程不包含任何 API Key；请使用你自己的 key，并设置用量上限。

八、实际效果
------

*   测试报告：25 条用例全部通过，包含每条用例的耗时与标签。
*   示例被测应用（Daymark 待办应用）：示例应用界面。
*   失败诊断报告（triage）：分类、失败步骤与证据。
*   Jenkins 构建页：测试结果、产物归档与自愈审计。

九、和传统方案的对比
----------

| 维度 | 手写 Playwright | 纯 AI agent | tester-arymy-e2e |
| --- | --- | --- | --- |
| 写用例 | 写代码、找定位器 | 写自然语言 | 写自然语言 |
| 执行 token | 0 | 每次都消耗 | 首次后 0（回放） |
| 速度 | 快 | 慢（等模型） | 首次慢、回放快 |
| 稳定性 | 定位器脆弱 | 模型有不确定性 | 回放固定动作 |
| 维护 | 人工改定位器 | 每次重新理解 | AI 自愈 + 回放 |
| 进 CI | 需自己搭 | token 成本高 | 回放 0 token |

十、适合谁
-----

*   有测试经验，想把手写 UI 自动化升级为“AI 辅助编写 + 自动维护”的工程师；
*   想控制 AI token 成本、又不想放弃自然语言写用例的团队；
*   需要一套能接 CI、能长期维护、有报告和证据的测试工程；
*   想从零学习 Web 自动化的同学（项目里有完整教程与示例）。

十一、已知限制
-------

*   自愈只覆盖“定位器失效”类问题，业务预期变化仍需人工判断；
*   agent + 回放需要读者配置自己的模型后自行验证；
*   默认只覆盖 Chromium；多浏览器、移动端、视觉回归、无障碍暂未纳入；
*   示例应用是纯前端，未演示后端数据清理与多账号权限场景。

十二、后续计划
-------

*   继续在 tester-arymy-e2e 上补充真实业务场景的用例与最佳实践；
*   完善 CI 报告矩阵与可观测性；
*   探索“项目 → 自动探索 → 用例矩阵 → 生成用例”的 skill 流程；
*   整理成系列文章，持续更新踩坑记录。

十三、获取方式
-------

示例工程与教程会整理成压缩包提供（不含任何密钥）。想先看效果的同学，可以按本文第七节在本地跑通 25 条用例；有问题欢迎在评论区交流。

下一篇会讲「从零跑通 25 条用例」的完整步骤：装环境、装依赖、装浏览器、跑测试、看报告。