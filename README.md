<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:F87171,100:FCD34D&height=200&section=header&text=Aileron%20Protocol&fontSize=64&fontAlignY=52&fontColor=FFF7ED" width="100%" alt="Aileron Protocol" />
</p>

<div align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/Language-English_🇺🇸-f4b393?style=for-the-badge&logo=translate&logoColor=black" alt="English" /></a>
  <a href="README.th.md"><img src="https://img.shields.io/badge/Language-ภาษาไทย_🇹🇭-e8c5c8?style=for-the-badge&logo=translate&logoColor=black" alt="Thai" /></a>
</div>

<br />

<div align="center">
  <a href="https://github.com/fifidayone/aileron-protocol/releases"><img src="https://img.shields.io/badge/-v4.2.0-f87171?style=for-the-badge&logo=github&logoColor=black" alt="v4.2.0" /></a>
  <img src="https://img.shields.io/badge/-Antigravity_2.0-c3b1e1?style=for-the-badge&logo=google&logoColor=black" alt="Antigravity 2.0" />
  <img src="https://img.shields.io/badge/-Gemini_4-fcd34d?style=for-the-badge&logo=googlegemini&logoColor=black" alt="Gemini 4" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/-CC_BY--NC--SA_4.0-e2c08a?style=for-the-badge&logo=creative-commons&logoColor=black" alt="CC BY-NC-SA 4.0" /></a>
</div>

<br />

[`Aileron/GEMINI.md`](Aileron/GEMINI.md) is a global `GEMINI.md` ruleset for Antigravity 2.0 and the **Gemini 4 / Helium** lineup (Hydrogen, Helium, Neon, Carbon) — tuned especially for **Gemini 4 Neon**. It works alongside Antigravity's native harness without duplicating built-in rules, supporting everyday coding, Orchestrator (`exit_plan_mode`), `/swarm` sessions, and unattended runs (`/goal`, `/schedule`, workflows).

<br />

| Section | Focus |
| :--- | :--- |
| **Scope** | Request precedence, Orchestrator (`exit_plan_mode`) & `/swarm` protocol overrides, direct flaw-flagging before proceeding, and non-blocking `/goal` & `/schedule` runs (`NEEDS APPROVAL:` / `BLOCKED`) |
| **Safety** | Approval gates for dependencies, breaking changes, destructive ops, and external side effects; preserves pre-existing user diffs |
| **Execution** | Read-only reviews and queries (with local non-mutating repros), Orchestrator `exit_plan_mode` handoff, judgment-based style matching (allowing broad refactors when requested), codebase-first reads, and confirmation before custom subagents or schedules |
| **Debug & Verify** | Repro or trace before editing, revert failed fixes, stop when stuck without new signal, and run configured targeted tests, typecheck, and check-only lint/format (or scoped pre-commit) on changed files |
| **Communication** | Verbatim strict output formats (`code-only`, `diff-only`, JSON), no filler or boilerplate, plain uncertainty statements, depth/energy matching, and exact change/check reporting on edits |

> [!NOTE]
> Project rules, active slash commands, `/swarm`, and plan/execute (`exit_plan_mode`) protocols may override workflow, verification, or format defaults — never `## Safety`.

> [!TIP]
> Want an ultra-minimal, one-screen ruleset (9 bullets across 3 sections) for Gemini 4 Neon? Check out the [`beta`](https://github.com/fifidayone/aileron-protocol/tree/beta) branch (`v4.2.0-beta.1`).

## Installation

Copy [`Aileron/GEMINI.md`](Aileron/GEMINI.md) to:

| Scope | Path |
| :--- | :--- |
| Global (macOS / Linux) | `~/.gemini/GEMINI.md` |
| Global (Windows) | `%USERPROFILE%\.gemini\GEMINI.md` |
| Workspace | `<project-root>/GEMINI.md` |

## License

[CC BY-NC-SA 4.0](LICENSE)
