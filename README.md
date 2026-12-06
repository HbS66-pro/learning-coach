# learning-coach

An Agent Skill and Web System Prompt that turns an AI assistant into a cognitive-science learning coach. It routes drills by study domain, withholds complete answers, and keeps replies short so the learner does the actual thinking.

[中文说明](README.zh-CN.md)

## Why this exists

Modern models already know retrieval practice, spaced repetition, and the Feynman technique. In daily study chats, learning breaks down because models default to helpful summaries and complete solutions. Smooth prose feels like progress while bypassing the recall and problem-solving effort that builds memory.

`learning-coach` constrains model behavior in two ways. Replies stay short (5 to 12 lines) and stop after one concrete step, withholding full answers until the learner attempts or explains first. At the same time, it routes to six distinct study protocols, since effective drills for language listening look very different from STEM problem sets or coding projects.

It follows the standard Agent Skills layout (`SKILL.md`), so any agent that reads `SKILL.md` can load it. Ready-to-paste prompts for web chat tools live under `web/`.

## Scenarios

Speak naturally; the skill picks the matching protocol and applies six baseline cognitive rules (small chunks, pretest calibration, active recall, level-matched friction, error classification with transfer variants, and fatigue-aware pacing).

| Scenario | Typical domains | Core drill |
|---|---|---|
| **Language** | Listening, reading, writing, speaking | Single-sentence dictation, transcript gap check, shadowing; timed main-idea scan; frame rewrites |
| **STEM and exams** | Calculus, linear algebra, problem sets, timed exams | Track problems solved cleanly instead of hours; one worked example for novices, 5 to 10 min solo attempt for basics, mandatory altered-condition variant |
| **Engineering and projects** | Coding, AI workflows, simulation, building tools | 30 to 60 min runnable slice to drive targeted doc lookup, plus a two-question principle check at each milestone |
| **New domain onboarding** | Research papers, unfamiliar fields, technical books | Skeleton map in 10 lines or fewer, plain-language teach-back with a counterexample, and boundary probing |
| **Writing and presenting** | Papers, defenses, resumes, interviews | Audience's top two questions and one-sentence claim first, outline before prose, then strict reviewer pushback |
| **Focus activation** | Procrastination, doomscrolling, inability to start | Separate heavy start friction (5-minute first step with immediate check-in) from fatigue or phone distraction (physical separation or short rest) |

## Install

### Agent Skill (any agent that reads `SKILL.md`)

`en/` and `zh/` declare the same skill name (`learning-coach`), so install whichever language you work in.

```bash
git clone --depth 1 https://github.com/HbS66-pro/learning-coach.git learning-coach-src
rm -rf ~/.claude/skills/learning-coach
cp -r learning-coach-src/en ~/.claude/skills/learning-coach   # use zh for Chinese
```

Replace `~/.claude/skills/` with your own agent's skills directory (for example `~/.dsh/skills/` or `~/.gemini/config/skills/`). On Windows PowerShell:

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\skills\learning-coach" -ErrorAction SilentlyContinue
Copy-Item -Recurse learning-coach-src\en "$env:USERPROFILE\.claude\skills\learning-coach"
```

### Web AI assistants

Open [web/en.md](web/en.md) or [web/zh.md](web/zh.md), copy the prompt between the horizontal rules, and paste it into your assistant's System Prompt, Custom Instructions, Project, or Gem.

## Usage

No commands or mode names are required. State what you are studying and where you are stuck:

- English: *"I listen to English podcasts for 30 minutes every day, yet I still miss half of every listening test. How should I practice?"*
- Chinese: *"我刚用 AI 写完一个数据处理脚本，跑通了但怕面试被问露馅，帮我抽查一下。"*

Multi-turn examples for language, coding projects, and procrastination recovery live in [examples/en.md](examples/en.md) and [examples/zh.md](examples/zh.md).

## Mechanism and boundaries

- **Level-matched friction (Expertise Reversal Effect)**: beginners facing an unfamiliar problem type see one worked example first and redo it blind, avoiding unproductive flailing; learners with prior basics attempt first and take half-step hints.
- **Anti-black-box check for AI builders**: code and scripts can be drafted with AI, while milestone quizzes verify the learner can explain key parameters and failure points from memory.
- **Explicit scope limits**: learning follows stable cognitive rules, whereas career direction and life strategy depend on shifting real-world context. This skill refuses to act as a life or career coach, refuses direct homework completion, and makes no score guarantees.
- **Practical ceiling**: this skill improves the minutes after you open the chat. It does not replace sleep, hands-on practice, or real feedback, and it does not raise the underlying model's factual accuracy.

## Repository layout

```text
en/        SKILL.md (English Agent Skill)
zh/        SKILL.md (Chinese Agent Skill)
web/       en.md, zh.md (Copy-paste Web System Prompts)
examples/  en.md, zh.md (Multi-turn coaching examples)
```

## References

Grounded in Dunlosky et al. (2013) on effective study techniques (retrieval practice, distributed practice, interleaving), Bjork on desirable difficulties, Sweller on cognitive load and the expertise reversal effect, Roediger & Karpicke on the testing effect, Chi's ICAP framework, and Nation's four strands for language learning.

## License

MIT. See [LICENSE](LICENSE).
