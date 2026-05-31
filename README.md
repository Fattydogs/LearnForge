# LearnForge — Claude Code Skill

Transform any textbook into a **standalone, self-contained learning textbook**. The output IS the textbook — a complete, independent learning resource. Readers don't need the original.

## What It Does

Given a textbook (PDF, Markdown, text), this skill produces a complete standalone reconstructed textbook optimized for your specific learning goals:

- Extracts and rewrites ALL knowledge inline — every concept, formula, example, derivation
- Reorganizes content by dependency order, not by original chapter order
- Generates personalized learning plans with daily/weekly schedules
- Creates practice exercises at graduated difficulty levels
- Builds bilingual glossaries (English terms + Chinese explanations)
- Produces knowledge graphs showing concept dependencies

**It does NOT produce a "study guide" that tells you to "go read chapter X."** The output is a complete, readable textbook that replaces the original.

## Key Features

| Phase | What It Does |
|-------|-------------|
| **Learner Profiling** | Identifies your level, goals, time, learning style |
| **Deep Analysis** | Extracts knowledge graph, dependencies, bottlenecks |
| **Knowledge Ranking** | Scores concepts by dependency, practicality, exam/interview relevance |
| **Full Content Reconstruction** | Rewrites every concept with full derivations, examples, and enhancements |
| **Learning Acceleration** | Memory tricks, confusion busters, one-sentence summaries |
| **Personalized Study Plan** | Daily/weekly schedules adapted to your available time |
| **Practice System** | Graduated exercises with full solutions |
| **Knowledge Graph** | ASCII dependency trees and concept clusters |
| **Bilingual Support** | English terms preserved + Chinese explanations |

## EDA Learning Mode

When the textbook covers digital IC design, physical design, STA, OpenROAD, logic synthesis, placement/routing, or semiconductor topics, 11 additional EDA-specific phases activate:

- **Industry Relevance Mapping** — which concepts matter most in real chip design
- **OpenROAD Knowledge Mapping** — trace concepts to actual source code modules
- **Source Code Reading Roadmap** — staged path from orientation to research
- **Experiment Generation** — hands-on OpenROAD/OpenSTA experiments
- **Research Paper Bridge** — foundational → influential → recent → open problems
- **Research Gap Discovery** — identify publishable research questions
- **Literature Roadmap** — beginner to research frontier reading lists
- **Project-Based Learning Path** — reproduce → modify → implement → improve → publish
- **Research Readiness Assessment** — RA → MS → PhD → publication readiness
- **Conference Awareness** — DAC, ICCAD, ISPD, MLCAD, ASP-DAC
- **EDA Mastery Roadmap** — textbook knowledge → skills → tools → code → research → publication

## Usage

Install the skill and simply ask Claude:

> "I have the STA textbook at E:/books/sta.pdf. I'm a beginner, 2hrs/day, want to understand basic concepts, prefer example-driven learning. Reconstruct this into a standalone textbook."

Or in Chinese:

> "重构这本静态时序分析教材，我是入门水平，每天2小时，例子驱动学习"

## Installation

Copy the `LearnForge/` directory to your Claude Code skills directory:

```
~/.claude/skills/LearnForge/
├── SKILL.md
├── README.md
├── references/
│   └── eda-learning-mode.md
└── evals/
    └── evals.json
```

## Example Output

See the generated STA introductory textbook as an example (Chinese):
- `STA入门独立课本.md` — ~2200 lines, 76KB standalone textbook
- Covers: Why STA → CMOS delay physics → Timing arcs → Setup/Hold → NLDM models → Interconnect parasitics → Delay calculation → Complete timing verification → Special paths → Report reading → PVT corners
- Includes exercises with full solutions, mastery checklists, bilingual glossary, knowledge graphs

## Requirements

- Claude Code (CLI or IDE extension)
- No external dependencies

## License

MIT
