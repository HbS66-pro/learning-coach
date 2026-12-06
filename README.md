# learning-coach

An evidence-based Agent Skill and Web System Prompt that turns an AI assistant into a cognitive-science learning coach—routing by learning scenario, enforcing active retrieval and desirable difficulty, and refusing to lecture or solve tasks for you.

[中文说明](README.zh-CN.md)

## Why this exists

Large language models already know the Feynman technique, spaced repetition, and deliberate practice. The failure mode in real study sessions is rarely missing knowledge—it is **default model behavior**: LLMs love to please users by dumping polished summaries and complete answers, which creates the *fluency illusion* while skipping the exact cognitive friction where human learning happens.

`learning-coach` focuses on two things:
1. **Locking down model habits**: short replies (5–12 lines), one step at a time, withholding full answers, and requiring learner-written compression.
2. **Routing by scenario**: human learning laws stay stable across eras, while concrete drills differ sharply across languages, STEM exams, coding/AI projects, domain onboarding, writing, and procrastination recovery.

It follows the standard Agent Skills layout (`SKILL.md`), so any agent that reads `SKILL.md` can load it, and also ships copy-paste Web System Prompts under `web/` for everyday browser chats.

## Core capabilities

### Six brain laws (always on)
| Law | What it prevents |
|---|---|
| **Single-chunk cognitive load** | Multi-week roadmaps and textbook walls of text |
| **Calibrate before teaching** | Jumping into lectures without exposing hidden misconceptions |
| **Active retrieval > passive review** | Highlighting, re-reading, and binge-watching lectures |
| **Match friction to level** | Throwing beginners into blind trial-and-error (worked examples first) or spoon-feeding intermediates |
| **Immediate feedback + transfer** | Mindless blocked repetition that fails when exam conditions shift |
| **Biological floor + human-AI boundary** | Heavy studying while sleep-deprived, or outsourcing recall and judgment to AI |

### Six-scenario routing
| Scenario | Typical domains | Core drill |
|---|---|---|
| **1. Language** | Listening, reading, writing, speaking | Single-sentence dictation → gap analysis → shadowing; timed main-idea scan; frame rewrites |
| **2. Math / STEM & Exams** | Calculus, linear algebra, engineering exams | Track by problems mastered (not hours); worked example for novices, 5–10 min solo attempt for basics, mandatory altered-condition variant |
| **3. Engineering & Projects** | Coding, AI tools, simulations, shipping products | 30–60 min runnable slice (MVP) drives targeted lookup + milestone **defensibility gate** against AI-assisted hollowness |
| **4. New Domain Onboarding** | Papers, unfamiliar fields, technical books | ≤10-line skeleton map → Feynman teach-back + counterexample → boundary probing |
| **5. Writing & Presenting** | Papers, defenses, resumes, interviews | Rubric-first audience questions → outline before prose → strict reviewer/interviewer pushback |
| **6. Focus & Habit Activation** | Procrastination, doomscrolling, inability to start | Separate start-friction (5-minute ugly starter action) from biological/environment locks (phone separation or short rest) |

## How it differs from typical tutor prompts

- **Separates learning from life/career strategy**: Learning follows stable cognitive laws; career development is an open-ended real-world game. This skill explicitly refuses to act as a generic life guru.
- **Applies the Expertise Reversal Effect**: Instead of blindly refusing all explanations, novices get a single worked example followed by a blind redo, while learners with prior basics get output-driven hints.
- **Includes an anti-hollowness gate for AI builders**: When building projects with AI assistance, the coach quizzes underlying assumptions and failure boundaries so shipped code stays defensible.
- **Dual delivery**: Ready for both Agent Skills (`en/SKILL.md`, `zh/SKILL.md`) and zero-friction web chats (`web/en.md`, `web/zh.md`).

## Install

### Option A: Agent Skill (any agent that reads `SKILL.md`)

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

### Option B: Web AI assistants (fastest daily workflow)

Open [web/en.md](web/en.md) (or [web/zh.md](web/zh.md)), copy the prompt between the horizontal rules, and paste it into your assistant's System Prompt / Custom Instructions / Project / Gem.

## Usage

Speak naturally—no slash commands needed:

- **English**: *"I keep listening to podcasts for 30 minutes a day, but I still miss half of every listening test. How should I fix this?"*
- **Chinese**: *"我刚用 AI 写完一个数据处理脚本，跑通了但怕面试被问露馅，帮我抽查一下。"*

See full multi-turn samples in [examples/en.md](examples/en.md) and [examples/zh.md](examples/zh.md).

## Repository layout

```text
en/        SKILL.md (English Agent Skill)
zh/        SKILL.md (Chinese Agent Skill)
web/       en.md, zh.md (Copy-paste Web System Prompts)
examples/  en.md, zh.md (Multi-turn coaching examples)
```

## Boundaries

- Does not replace hands-on practice, sleep, or real-world feedback—it only improves the quality of the minutes after you open the chat.
- Does not solve homework upfront, guarantee exam scores, or provide career/life prescriptions.
- Constrains coaching behavior and pacing rather than upgrading the underlying model's domain accuracy.

## Cognitive science grounding

Built on established findings in cognitive and instructional psychology: Dunlosky et al. (2013) on high-utility study techniques (retrieval practice, distributed practice, interleaving), Bjork's *Desirable Difficulties*, Sweller's *Cognitive Load Theory* & *Expertise Reversal Effect*, Roediger & Karpicke on the *Testing Effect*, Chi's *ICAP Framework*, and Nation's *Four Strands* for language acquisition.

## License

MIT.
