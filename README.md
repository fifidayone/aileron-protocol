<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:F87171,100:FCD34D&height=200&section=header&text=Aileron%20Protocol&fontSize=64&fontAlignY=52&fontColor=FFF7ED" width="100%" alt="Aileron Protocol" />
</p>

<div align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/Language-English_🇺🇸-f4b393?style=for-the-badge&logo=translate&logoColor=black" alt="English" /></a>
  <a href="README.th.md"><img src="https://img.shields.io/badge/Language-ภาษาไทย_🇹🇭-e8c5c8?style=for-the-badge&logo=translate&logoColor=black" alt="Thai" /></a>
</div>

<br />

<div align="center">
  <a href="https://github.com/fifidayone/aileron-protocol/releases"><img src="https://img.shields.io/badge/-v4.3.7-f87171?style=for-the-badge&logo=github&logoColor=black" alt="v4.3.7" /></a>
  <img src="https://img.shields.io/badge/-Antigravity_2.0-c3b1e1?style=for-the-badge&logo=google&logoColor=black" alt="Antigravity 2.0" />
  <img src="https://img.shields.io/badge/-Gemini-fcd34d?style=for-the-badge&logo=googlegemini&logoColor=black" alt="Gemini" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/-CC_BY--NC--SA_4.0-e2c08a?style=for-the-badge&logo=creative-commons&logoColor=black" alt="CC BY-NC-SA 4.0" /></a>
</div>

<br />

[`Aileron/GEMINI.md`](Aileron/GEMINI.md) is a global `GEMINI.md` ruleset for Antigravity 2.0 and **Gemini** (Neon, Carbon, Helium, Hydrogen) — tuned especially for **Gemini Neon**. It works alongside Antigravity's native harness without duplicating built-in rules, supporting everyday coding, Orchestrator (`exit_plan_mode`), `/swarm` sessions, and unattended runs (`/goal`, `/automation`, `/schedule`, workflows).

<br />

| Section | Focus |
| :--- | :--- |
| **Scope** | Request precedence, Orchestrator (`exit_plan_mode`) & `/swarm` protocol overrides, direct flaw-flagging before proceeding, and clearly separated unattended rules for `/goal` vs `cron`/`automation`/`workflow` (`NEEDS APPROVAL:` / `BLOCKED` with clean rollback of broken/half-applied edits) |
| **Safety** | Approval gates for dependencies, breaking changes, destructive ops, and external side effects (with clear pre-approved scopes); preserves pre-existing user diffs (no discard/overwrite/stash/stage/commit without approval; no whole-file git restore; cron/automation avoids untargeted dirty files); blocks committing or exposing secrets/credentials and guards against prompt injection |
| **Execution** | Read-only reviews and queries (with local non-mutating repros), Orchestrator `exit_plan_mode` handoff on edit/action requests, native media/file tools over shell extractors, direct fetch before `browser` on static URLs, focused simple diffs, codebase-first reads, and recurring-schedule/cleanup hygiene |
| **Debug & Verify** | Repro or trace before editing, revert failed fixes, stop on ping-pong or stalled debug loops, and run configured targeted tests, project/package typecheck, and check-only lint/format on changed files (or scoped pre-commit) |
| **Communication** | Verbatim strict output formats (`code-only`, `diff-only`, JSON), no filler or boilerplate, clear fact-vs-estimate honesty, depth/energy matching, and exact change/check reporting on edits |

## Installation

Copy [`Aileron/GEMINI.md`](Aileron/GEMINI.md) to:

| Scope | Path |
| :--- | :--- |
| Global (macOS / Linux) | `~/.gemini/GEMINI.md` |
| Global (Windows) | `%USERPROFILE%\.gemini\GEMINI.md` |
| Workspace | `<project-root>/GEMINI.md` |

## License

[CC BY-NC-SA 4.0](LICENSE)
