# Athanor

**A personal operating system for people who want their self-knowledge to compound.**

Most tools remember your notes and tasks. Athanor remembers the operator: your values, energy, open questions, experiments, current focus, and the ways your self-model changes over time. It is a plain Markdown memory system that an AI agent installs, reads, and updates with you.

Status: **v1.0**. Usable. Expect revision. Community input wanted.

---

## Why

You may already have a place for knowledge: Obsidian, Notion, Logseq, a folder of notes, a pile of docs. You probably also have a place for tasks. But those systems rarely know:

- When your energy reliably crashes and why.
- Which values you actually live by, not just claim.
- What questions you keep circling but never resolve.
- Which experiments you have run on yourself, and what they taught you.
- How your self-model has changed over the last year.

Athanor is the missing inward layer. It does not replace your PKM or task manager. It sits beside them and manages the person using them.

---

## What It Is

Athanor is a directory of Markdown files organized as a four-layer memory stack:

| Layer | Folder | Purpose |
|---|---|---|
| 0 - Identity | `00_identity/` | Who you are, what you value, where energy comes from and goes |
| 1 - Operating | `01_operating/` | Open loops, experiments, insights, provisional sensemaking |
| 2 - Execution | `02_execution/` | `now.md`, weekly reviews, active projects, current commitments |
| 3 - Artifacts | `03_artifacts/` | Intake, templates, archived projects, reports, reference material |

Energy is not a fifth layer. It is the substrate running through the system: weekly energy notes feed quarterly synthesis, which can update your identity-level energy map over time. That loop is the point. Athanor is not another place to store information. It is a way to notice how you operate.

---

## What You Get

- A complete directory skeleton.
- A core instruction file that configures how your AI agent behaves: tone, challenge intensity, privacy, language, values, and ritual cadence.
- A 7-phase install protocol an AI agent can run in ~15–20 minutes without documents, or with optional personal documents for a richer first draft.
- Ritual prompts for weekly review, monthly checking, quarterly report, and yearly reflection — each designed to either *collect* data or *synthesize* it, never both in the same ritual.
- A project template for personal projects.
- Quality signals for 3 / 6 / 12 months so you can tell whether the system is actually working.

Athanor is language-agnostic, tone-agnostic, and cadence-agnostic. Run it in the language you think in. Make it warm, blunt, dry, or custom. Keep the rituals that help; disable the ones that do not.

What does not change: the four layers, the energy substrate, the separation between collection and synthesis, honesty as a non-negotiable value, and the rule that the agent challenges your assumptions instead of just agreeing with you.

---

## Quick Start

1. Open an AI agent that can read and write local files (Cursor, Claude Code/Cowork, Codex, or similar). Pick where Athanor should live, or let the agent create a folder.
2. Paste this:

   > Set up Athanor for me using the install guide at `https://raw.githubusercontent.com/amrubchenko/athanor/refs/heads/main/athanor_install_guide.md` . Follow the guide step by step. Ask me for choices when needed. Keep the chat concise and write files to disk.

Default install takes about **15-20 minutes** and needs no documents. But feeding it material gives a much better first draft, so it's **recommended** if you have anything ready. Almost any signal about you works: exported AI chats, journal entries, calendar exports, bank transactions, social media posts, chat logs, a CV, even a dating profile. Quantity beats curation - one document is enough to start, and you can drop in more anytime. Starting from material usually adds **15-60 minutes** depending on volume.

Your job is simple: answer the setup questions, review the draft, and edit anything that feels wrong. Every file is yours. Nothing is hidden.

---

## Who It Is For

- People who already reflect, journal, review, or experiment on themselves and want that practice to compound.
- Builders, creatives, operators, and independent professionals whose main instrument is themselves.
- People whose systems cover knowledge and tasks, but not energy, values, self-model, or blind spots.
- Anyone comfortable with the idea that memory is worth more than advice.

## What It Is Not

- Not a task app.
- Not a journaling app.
- Not a therapy replacement.
- Not a notes or PKM system.
- Not a team or organizational OS.
- Not a quick-win self-improvement hack.

Use your existing tools for their jobs. Athanor handles the operator layer.

---

## What Makes It Different

- **It manages the operator, not the tasks.** Athanor is for energy, values, self-model, direction, and blind spots.
- **It separates collection from synthesis.** Weekly and monthly rituals capture data; quarterly and yearly rituals look for patterns.
- **It treats identity as slow.** One hard week can create a note or an open question, but it should not rewrite who you are.
- **It challenges by design.** A flattering Athanor is a broken Athanor; intensity is tunable, but honesty is not.

---

## In Practice

A few things Athanor surfaced that I would not have caught alone:

- **Rest compounds.** After one unusually good recovery day, it flagged a pattern: the activities that recharge me work *non-linearly* when stacked, not run one at a time. Tested it, confirmed it. I now rest better on purpose.
- **A goal that wasn't mine.** One yearly goal sat at zero progress for months. Instead of "try harder next year," Athanor pointed out I push through illness and 20-hour flights for *other* goals but never this one - so the problem was structural. It wasn't my goal. I cut it, no guilt.
- **The shiny-project filter.** When I started yet another pet project, it said: you like this because it's *new*, not because it's good - park it for three weeks; if you still care, build it. Saved me dozens of hours.

None of this came from advice. It came from the system remembering me across time and noticing what I don't.

---

## Status

**v1.0** includes the install protocol, core rules, four-layer memory, rituals, and templates. It is based on a multi-year personal prototype and is now being shaped by first external installs.

Known gaps:

- Energy analysis is still evolving.
- Cross-agent memory drift is an open problem.
- External-user data is still thin.

If you run Athanor, feedback is useful: what broke, what felt heavy, what you changed, what you skipped, and which settings combination actually worked for you.

---

## License

Athanor is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

You can copy, adapt, share, and build on it personally or commercially, as long as you give appropriate credit and indicate if changes were made. Full license text: https://creativecommons.org/licenses/by/4.0/

## Contact

- **Public questions, discussion, feedback**: GitHub Discussions and Issues on this repository.
- **Reach out / follow along**: https://x.com/amrubchenko
- **Private or first-circle conversations**: amrubchenko+athanor@gmail.com
