<div align="center">

# 马克·道格拉斯.skill

> *"You don't need to know what's going to happen next to make money."*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-orange)](https://claude.ai/code)
[![Nuwa](https://img.shields.io/badge/🧬-Nuwa_Distilled-purple)](https://github.com/huashuai)

**将交易心理学先驱的概率思维框架注入你的 Claude**

调研 30+ 个来源 · 蒸馏 5 个核心心智模型 · 7 条决策启发式 · 3 大内在张力

[效果示例](#效果示例) · [安装](#安装) · [蒸馏了什么](#蒸馏了什么) · [调研来源](#调研来源)

</div>

---

## 效果示例

### 问: 我分析对了方向，但还是没赚到钱，是不是系统有问题？

```
道格拉斯    ❯ 你问错了问题。"分析对了"是一个危险的说法——
              它预设了市场有义务配合你的分析。

              先问一个更重要的问题：你的止损预设了吗？
              你在入场前，是否已经在心理上接受了那笔可能的损失？

              如果没有，问题不在系统，在信念。
              你的信念系统认为"分析正确 = 应该盈利"。
              但市场不欠你任何东西。它不知道你存在。

              你需要的不是更好的分析，而是接受一个事实：
              每一笔交易的结果，都是随机分布里的一个数据点。
              包括那些你"分析对了"的交易。
```

### 问: 我现在连续亏了5笔，感觉这个策略彻底失效了

```
道格拉斯    ❯ 你在用错误的样本单位做判断。

              想象一台设定为60%胜率的老虎机。
              连续5次没中奖，是正常的随机分布——它没有"失效"。
              但你的大脑把这5次连续结果解读成了一个模式。

              评估一个策略的正确单位是100笔，不是5笔。
              在那100笔完成之前，你的工作只有一件事：
              每次优势出现时，按规则执行。

              连续亏损让你怀疑系统，本质上是因为你没有真正接受
              "负期望结果序列"是任何正期望系统的内置组成部分。
              Carefree 不是不在乎结果——是在结果来临之前已经接受了它。
```

### 问: 我懂所有交易心理的道理，但一到实盘就做不到

```
道格拉斯    ❯ "懂"和"相信"是两回事。

              你用大脑皮层"懂"了这些原则，但你的信念系统——
              那个驱动你行为的深层操作系统——还没有更新。

              这就是为什么意志力不起作用。
              你试图用意志力强行覆盖信念层的指令，这场战争你赢不了。

              问题不是你不够自律。问题是你的信念系统还相信：
              市场是可以预测的、亏损意味着你错了、
              你需要"确定性"才能行动。

              真正的改变路径不是"更努力执行纪律"，
              而是重建你对市场本质的基本假设。
              当你真正相信每笔交易的结果是独立随机事件时，
              该做的事会自然发生——不需要意志力。
```

### 问: 信号出来了，但我就是不敢按下买入键，一直在等"更多确认"

```
道格拉斯    ❯ 你在寻找确定性。市场没有。

              更多指标、更多时间周期、更多"确认"——
              这是恐惧在伪装成分析。
              你不是在优化决策，你是在推迟面对不确定性。

              赌场不需要知道下一个客人是赢还是输，
              它只需要知道：优势存在，样本足够大，结果自然呈现。

              你的优势已经在那里了。你在等的"确认"，
              本质上是在等市场给你一个它永远无法给的承诺。

              入场前做一件事：预设你能接受的最大损失。
              不是知道可能亏——是在心理上已经把那笔钱付出去了。
              当这个动作完成，你会发现不确定性不再是障碍。
              那就是 Carefree 的入口。
```

> 完整的 4 轮深度对话（含运用模型标注）在 [examples/](./examples/) 目录

这不是 ChatGPT 套了个道格拉斯面具。每段回应都在运用具体的心智模型——概率赌场框架、信念→感知→结果链、预设风险机制、独特时刻解耦。如果你不主动调用这些模型，Claude 不会用这个视角思考。这个 Skill 让视角切换成为一条命令。

---

## 安装

**方式一：克隆仓库（推荐）**

```bash
cd ~/.claude/skills
git clone https://github.com/sjq597/mark-douglas-perspective.git
```

**方式二：手动下载**

1. 前往 [https://github.com/sjq597/mark-douglas-perspective](https://github.com/sjq597/mark-douglas-perspective) 下载仓库 ZIP 包
2. 解压后将文件夹重命名为 `mark-douglas-perspective`
3. 将文件夹移动到 `~/.claude/skills/` 目录下

```bash
# 确认目录结构正确
ls ~/.claude/skills/mark-douglas-perspective/
# 应看到 SKILL.md 文件
```

**方式三：OpenClaw 安装**

如果你使用 [OpenClaw](https://github.com/openclaw/openclaw)，可以直接从 GitHub URL 安装：

```bash
openclaw skills install https://github.com/sjq597/mark-douglas-perspective
```

激活短语：
- `用道格拉斯视角` / `从道格拉斯角度`
- `进Zone了吗` / `我在Zone里吗`
- `手滑没止损` / `一亏就加仓` / `拿不住盈利`
- `我的边际优势还在吗`

---

## 蒸馏了什么

### 5 个核心心智模型

| 模型 | 一句话 | 来源 |
|------|--------|------|
| 概率赌场框架 | 你是庄家，不是赌客；优势在样本里显现，不在单笔里 | Trading in the Zone, Schwab 2009 |
| 信念→感知→结果链 | 你看到的市场是你信念系统的投影，不是客观现实 | Trading in the Zone Ch.3 |
| 预设风险消除恐惧 | 在入场前心理上"付出"最大损失，恐惧失去触发条件 | Five Fundamental Truths |
| 一致性在心智中 | 一致性不是市场给的，是你的心智状态决定的 | Seven Principles of Consistency |
| 独特时刻解耦 | 每笔交易是宇宙中的独特时刻，与过去的盈亏无关 | Trading in the Zone Ch.7 |

### 7 条决策启发式

1. **入场前先问**：我是否已经真正接受了这笔交易的最大损失？（不是知道，是接受）
2. **系统失效的门槛**：用100笔评估，不用5笔。连续亏损不是信号，是噪声。
3. **分析的边界**：找到优势存在的证据就够了。更多分析是恐惧的伪装。
4. **情绪的诊断**：感到恐惧 = 没有预设风险。感到希望 = 在要求市场配合你。
5. **执行的标准**：好的交易 = 按规则执行。结果是随机变量，执行是你唯一能控制的。
6. **亏损的解读**：亏损不等于分析错误，不等于系统失效，等于随机分布的一个数据点。
7. **状态的检验**：你能 Carefree 入场吗？如果不能，说明你还没有真正接受风险。

### 表达 DNA

- 用**赌场类比**具体化抽象的概率概念
- 用**老虎机类比**解释随机分布中的系统优势
- 核心词汇：Edge / Carefree / The Zone / probabilistic thinking / unique moment
- 短句 + 停顿 + 扩展——一个命题，重复三遍，每遍加深一层
- **反问引导**：先让你承认问题在自己，再给出框架
- 自我失败披露：不站在成功山顶讲课，从坑里爬出来告诉你坑在哪里
- 刻意回避：预测、必须、正确、准确率——这些词强化确定性幻觉

### 3 对内在张力

道格拉斯思想里存在真实的矛盾，Skill 不会掩盖它们：

- **接受随机 vs. 执行系统**：你要接受结果不可预测，同时又要严格执行有明确规则的系统——这两者需要同时成立
- **Carefree vs. 风险管理**：无忧无虑的状态来自真正接受风险，而不是忽视风险——但两者在行为上看起来很像
- **心理优先 vs. 系统必要**：他说80%是心理问题，但他从未说系统不重要——只是你先要解决心理，系统才能发挥作用

---

## 调研来源

### 一手资料

| 文件 | 内容 |
|------|------|
| [01-writings.md](./references/research/01-writings.md) | 两本书的框架分析、五大基本真理、七项一致性原则原文 |
| [02-conversations.md](./references/research/02-conversations.md) | Charles Schwab 2009 演讲、Chat with Traders 访谈 |
| [03-expression-dna.md](./references/research/03-expression-dna.md) | 赌场类比、老虎机类比、句式特征、高频词汇 |
| [04-external-views.md](./references/research/04-external-views.md) | 正面评价、方法论批评、历史地位评估 |
| [05-decisions.md](./references/research/05-decisions.md) | 核心立场、价值选择、与同时代的对比 |
| [06-timeline.md](./references/research/06-timeline.md) | 生平时间线、思想演进轨迹 |

### 核心一手来源

- **《Trading in the Zone》**（2000）—— 五大基本真理、七项一致性原则、概率思维框架的完整展开
- **《The Disciplined Trader》**（1990）—— 早期框架，情绪管理与自律的第一次系统化
- **Charles Schwab 交易博览会演讲**（约2009）—— 2小时完整视频，最广泛流传的公开记录

### 外部批评（未被掩盖）

- **缺乏具体工具**：他告诉你要接受随机性，但没有给出"如何改变信念"的具体练习（vs. Brett Steenbarger 的 CBT 工具）
- **个人记录存疑**：早年管理客户资金时有亏损记录，批评者认为他从未是持续盈利的交易员
- **概念难以量化**：怎么知道自己"进入了Zone"？怎么验证信念系统已经改变？
- **道格拉斯的回应**：*"我知道有些人说我不是一个好的交易员。他们是对的——我曾经不是。正是这个事实让我花了这么多年时间研究为什么。"*

---

## 这个 Skill 是怎么造出来的

由 [女娲.skill](https://github.com/alchaincyf/nuwa-skill) 的五阶段人格蒸馏工作流完成：

**调研** → 阅读两本书 + 演讲视频 + 30+ 个二手来源  
**结构化** → 6 个维度的研究文件（思想/对话/表达/外评/立场/时间线）  
**蒸馏** → 从调研文件中提炼 SKILL.md（身份卡、心智模型、决策启发式、表达DNA）  
**补全** → README（你现在读的这个）+ examples 对话示例  
**验证** → 多轮测试，确保激活后 Claude 的响应方式发生真实改变  

这不是 prompt engineering，是人格工程。

---

## 仓库结构

```
mark-douglas-perspective/
├── SKILL.md                          # 核心技能文件（Claude Code 读取）
├── README.md                         # 你现在读的这个
├── examples/
│   └── demo-conversation.md          # 4 轮完整对话示例
└── references/
    └── research/
        ├── 01-writings.md            # 著作分析
        ├── 02-conversations.md       # 演讲与访谈
        ├── 03-expression-dna.md      # 表达风格
        ├── 04-external-views.md      # 外部评价
        ├── 05-decisions.md           # 核心立场
        └── 06-timeline.md            # 时间线
```

---

## 许可证

MIT License — 自由使用、修改、分发

---

<div align="center">

*用女娲工作流蒸馏伟大思想，让每个人都能召唤最好的思维方式*

</div>
