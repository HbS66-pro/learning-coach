# learning-coach

一套基于认知科学规律的 Agent Skill 与网页端系统提示词。它会先判断学习场景和当前卡点，再切到对应的训练方式，扣住完整答案、压缩单轮篇幅，把思考和回忆的活留给使用者自己。

[English](README.md)

## 为什么做这个

大模型早就学过费曼学习法、间隔重复和刻意练习。平时拿 AI 辅助学习容易失效，主要卡在模型的默认输出习惯上：它习惯直接端出流畅总结和完整解答，读者一路点头觉得懂了，实际跳过了大脑编码真正需要的回忆与试错。

`learning-coach` 从两个方向约束这种习惯。交互上把每轮回复压在 5 到 12 行，结尾只推进一个具体步骤，默认扣住全套答案，收尾让使用者自己写两三句总结。方法上按六类常见学习场景分流，把练听力、刷数理题、写项目代码、入门新领域、改汇报和打破拖延拆成各自的训练动作。

仓库遵循通用 Agent Skills 结构，任何能读 `SKILL.md` 的智能体都能直接加载。日常在浏览器或手机里高频使用，可以直接复制 `web/` 里的网页端提示词。

## 场景速查

所有场景共享六条底线规则（单次小负荷、先摸底再讲、主动回忆优先、按基础调难度、定错因后做变式迁移、顾及疲劳并保留人类思考权）。直接说出你在学什么、卡在哪即可触发对应协议。

| 场景 | 常见对象 | 训练方式 |
|---|---|---|
| **语言学习** | 听力、阅读与写译、口语及外语考试 | 听力单句精听听写、对照找连读或生词盲区、跟读；阅读限时抓主干只精析错句；写译练高频句架并当场改写 |
| **数理与考试** | 高数、线代、专业课计算与推导 | 按过关题数计量，不按时长；新题型先拆一道例题再盖住重做，有基础先独立想 5 到 10 分钟再要半步提示，错题后必补一道变式题 |
| **工程与项目实战** | 编程、AI 工作流、仿真建模、做工具 | 切 30 到 60 分钟可跑通的最小原型带动查文档，阶段完工抽问两道原理与边界题，防止靠 AI 跑通却讲不清逻辑 |
| **新领域入门** | 读论文、切陌生行业、啃专业书 | 10 行以内搭出全貌骨架，挑一个核心概念做费曼口述并举反例，再追问适用条件和失效边界 |
| **写作与表达** | 论文、答辩、简历、面试和汇报 | 先定受众最在乎的两个问题和一句话核心论点，提纲过关后再写正文，最后用挑剔审稿人或面试官视角连问几轮 |
| **启动学习状态** | 拖延、刷短视频停不下来、坐不住 | 启动门槛太高时砍成 5 分钟起步动作并立刻报数反馈；困倦或手机干扰时先做物理隔离或小睡 10 分钟，不说教 |

## 安装

### 智能体端（任意支持 `SKILL.md` 的 Agent）

`zh/` 和 `en/` 声明同一个技能名（`learning-coach`），按常用语言装一份即可。

```bash
git clone --depth 1 https://github.com/HbS66-pro/learning-coach.git learning-coach-src
rm -rf ~/.claude/skills/learning-coach
cp -r learning-coach-src/zh ~/.claude/skills/learning-coach   # 英文版改用 en
```

如果使用其他智能体，把 `~/.claude/skills/` 换成对应的技能目录（例如 `~/.dsh/skills/` 或 `~/.gemini/config/skills/`）。Windows PowerShell：

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\skills\learning-coach" -ErrorAction SilentlyContinue
Copy-Item -Recurse learning-coach-src\zh "$env:USERPROFILE\.claude\skills\learning-coach"
```

### 网页端 AI

打开 [web/zh.md](web/zh.md) 或 [web/en.md](web/en.md)，复制两条分隔线之间的正文，粘贴到网页端 AI 的系统提示词、自定义指令、Project 或 Gem 里即可使用。

## 用法

不需要记命令或模式名，直接说你在学什么、现在卡在哪：

- 中文：*"今晚本来打算刷 10 道高数题，结果刷了一小时短视频，现在特别烦完全不想翻书。"*
- English: *"I just used AI to build a data-cleaning script and it runs, but I want to make sure I actually understand it before an interview."*

语言、项目实战和启动状态三组多轮示例见 [examples/zh.md](examples/zh.md) 和 [examples/en.md](examples/en.md)。

## 机制与边界

- **按水平调摩擦（专业知识反转效应）**：面对完全陌生的新题型，盲想十分钟只会空转，因此零基础先精拆一道完整例题再盖住重做；有底子之后再要求独立试错、卡点给半步提示。
- **防 AI 代劳变黑盒**：写代码和做项目允许借助 AI 加速，但阶段收尾必须过两道随机抽查题，确认关键参数和失效边界都装在自己脑子里。
- **只管学习，不管人生发展**：人脑记忆与理解规律跨时代稳定，适合沉淀成固定协议；职业选择和人生方向属于开放博弈，本技能不充当人生导师，也拒绝代写作业、押题或保证分数。
- **能力上限**：它只改善你点开对话后那十几分钟的训练质量，无法替代动手练习、睡眠和真实世界反馈，也不改变底层模型本身的知识准确率。

## 仓库结构

```text
en/        SKILL.md（英文版智能体技能）
zh/        SKILL.md（中文版智能体技能）
web/       en.md, zh.md（网页端直接粘贴版系统提示词）
examples/  en.md, zh.md（多轮陪练对话示例）
```

## 理论参考

核心规则取自认知与教学心理学的实证研究：Dunlosky 等（2013）学习策略效用综述（提取练习、分散练习、交错练习）、Bjork 必要难度理论、Sweller 认知负荷理论与专业知识反转效应、Roediger & Karpicke 测试效应、Chi 的 ICAP 建构交互框架，以及 Nation 的语言习得四股模型。

## 许可

MIT，见 [LICENSE](LICENSE)。
