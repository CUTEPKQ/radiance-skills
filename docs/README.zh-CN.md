<h1 align="center">✨ Radiance Skills</h1>

<p align="center">
  面向 <b>research project</b> 的 agent skills —— 让方法、Spec、实验记录和走过的死路在多轮会话之间保持可读。
</p>

<p align="center">
  <a href="https://skills.sh/CUTEPKQ/radiance-skills"><img alt="skills.sh" src="https://skills.sh/b/CUTEPKQ/radiance-skills"></a>
  <img alt="MIT" src="https://img.shields.io/badge/license-MIT-blue.svg">
</p>

<p align="center">
  <a href="../README.md">English</a> · <b>简体中文</b>
</p>

---

## 🔬 问题

研究代码不仅按工单推进，更按实验推进。你试了个东西，半成功，顺手改了三个地方——两周后没人说得清 pipeline 为什么长这样，也没人记得哪个变体已经失败过。包括你自己。

agent 让这件事更糟：每次会话都从零开始，重新猜你的启动命令，消融时顺手改了 baseline 超参，然后兴高采烈地建议你上周二刚排除掉的方案。

## 🗂 思路

每类载体**一种生命周期、一件事**。这个切分就是全部设计——混在一起就会烂掉。

| 载体 | 生命周期 | 回答什么 |
| --- | --- | --- |
| 🎯 **Issue tracker**（`gh` 或 `.scratch/<slug>/spec.md`） | 一个 spec / 实验一条 issue，**评论追加记录**，带结论关闭 | *我们要验证什么、跑过什么、结论如何？* |
| 🧭 `Design.md` | 当前设计，**原地打补丁** | *这条 pipeline 到底怎么跑的？* |
| 🕳 `PITFALLS.md` | 费力才想通的坑，**追加** | *什么会再咬我一口？* |
| ⚖️ `docs/adr/` | 决策，**理由永不改写**，被取代时原地标状态 | *为什么这么设计，取代了什么？* |

Spec、本地验证证据、实验 run 表格与最终结论都留在 **issue tracker**（GitHub Issues，或离线/集群环境下的本地 `.scratch/<slug>/spec.md`），不污染 git diff。失败的实验留在已关闭 issue 里作为永久记录；被推翻的设计不会滞留在 `Design.md`，而它的取舍理由保留在 `docs/adr/`。

## 📦 安装

```bash
npx skills@latest add CUTEPKQ/radiance-skills
```

选你要的 skill 和要装到哪些 agent 上。之后用 `npx skills update` 更新。

## ⚙️ 用法

```bash
/setup-research          # 每个项目跑一次 —— 配置 issue tracker、启动命令、目录与文档指针
/grill-me                # 追问到底 —— 直到方案与设计树的每个分支都落定
/to-spec                 # 当前会话直接实现就跳过它 —— 发 Spec Issue，选择委派执行或先留着以后做
/design                  # 直接编写或更新 Design.md
/pipeline-figure-style   # 画方法图，或给已有的图挑毛病
/academic-page           # 把报告、memo 做成单页 HTML
```

## 🧰 skill 清单

### 🔧 [setup-research](../skills/setup-research/SKILL.md)

每个项目跑一次。自己去翻 `git remote`、`pyproject.toml`、`Makefile`、`scripts/`、`configs/` 和 git log，**只问它扒不出来的**，一次问一个。配置好 issue tracker（**GitHub Issues**、本地 **Local markdown** `.scratch/` 或自定义流程）及 issue 执行与实验记录规约写入 `docs/agents/issue-tracker.md`，把静态文档规则写入 `docs/agents/research-docs.md`，并在 `CLAUDE.md` 或 `AGENTS.md` 里写入精简指针与已核实命令。**没确认存在的命令不许写成事实**，只能标 `unverified`。

### 🔥 [grill-me](../skills/grill-me/SKILL.md)

穷尽式追问，按轮次推进：每一轮把前置条件已经定下来的问题一次问完，逐个编号并附上 agent 的推荐答案，直到 decision tree 的每个分支都有着落。能查的事实交给 subagent 在后台查，**决策留给你**。你没确认达成 shared understanding 之前，它不许动手。

在实验之前跑，不是之后：它逼你回答那些拖到后面才发现代价极高的问题——对照组是什么、这个指标测的是不是你以为的东西、以及**什么结果算这个想法死了**。

### 📋 [to-spec](../skills/to-spec/SKILL.md)

打算在当前会话直接写代码时跳过 `/to-spec` 即可；需要追踪正式实验、跨会话留档或委派给子 agent 时再调用。把已对齐内容综合为 `Problem Statement`、`Solution`、`Implementation Decisions`（模块与配置接口、tensor/mask 契约、checkpoint 兼容性与运行时约束）、`Testing Decisions` 与 `Out of Scope` 并发布到 issue tracker（标 `exp` 或 `eng`），随后询问：**委派给新 subagent 或其他 agent**（如 T3 Code `delegate_task`，仅传上下文指针而不重复粘贴全文），还是**先留着以后做**。接手该 issue 的 agent 按 `docs/agents/issue-tracker.md` 里的规约执行与回写结果。

### 🧭 [design](../skills/design/SKILL.md)

维护 `Design.md`，分两部分。**Motivation**：要解决的问题、现有方法差在哪、核心思路、什么算成功。**Pipeline**：先讲清端到端的输入 → 输出并画流程图，再逐阶段写输入输出（**带 tensor shape**）、每一步的流程、代码在哪、为什么这么设计。

### ✍️ [writing-for-agents](../skills/writing-for-agents/SKILL.md)

写任何给 agent 读的文档时的参考：skill、`CLAUDE.md`、被指针引用的文档。讲 context pointer、两种负载（context load 和 cognitive load）、信息层级、完成判据、leading word，以及逐句删到不剩 no-op。你新建或修改 skill、改 `CLAUDE.md` / `AGENTS.md` 时，agent 会自己调用它。

### 🎨 [pipeline-figure-style](../skills/pipeline-figure-style/SKILL.md)

pipeline / 方法 / 架构图的统一风格：版式、配色（带色值和面积占比）、形状、箭头走线、字体。白底浅色面板，**一个模块一种色相**，高饱和只留给创新点。既能画新图（HTML/SVG，或给 draw.io / Figma / PPT 的规格），也能检查已有的图并给出具体改法。

### 📄 [academic-page](../skills/academic-page/SKILL.md)

生成或美化单页研究 HTML（研究汇报、调研 memo、实验报告），从自带的 [`template.html`](../skills/academic-page/template.html) 开始。配色固定，强调色每屏最多一处，**动效必须承担表达任务**；数字要核实来源，查不到的标"未核实"。

## 🙏 致谢

这个 repo 建立在 [**mattpocock/skills**](https://github.com/mattpocock/skills)（Matt Pocock 的 *Skills For Real Engineers*）之上。

- **`setup-research`** 改编自他的 `setup-matt-pocock-skills`，将 GitHub Issues / 本地 markdown tracker 配置及 issue 执行规约与科研环境探测、静态文档指针结合在一起。
- **`to-spec`** 改编自他的 `to-spec`，去掉了 `User Stories`，针对科研与 ML 契约改写了 `Implementation Decisions` 与 `Testing Decisions`，并在发单后支持委派或先留待做。
- **`grill-me`** 沿用了他的 `grilling` 追问循环正文。
- **`writing-for-agents`** 是他的作品，逐字拷贝。

`design`、`pipeline-figure-style` 和 `academic-page` 是原创，并刻意采用同样小而可组合的 skill 形态。去把[他的 repo](https://github.com/mattpocock/skills) 完整读一遍，那个比这个好。

## 📄 License

MIT。部分内容源自 mattpocock/skills，同为 MIT —— 见 [LICENSE](../LICENSE)。
