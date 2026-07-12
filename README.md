# spring_class — Guided Zero → Expert Java Spring Boot Journey

A **learn-by-building** course where an AI mentor guides you from *never written Java*
to *shipping production Spring Boot services* — without ever writing the code for you.
You type and run everything; the mentor explains, assigns, verifies, and keeps you on
track across sessions.

## How it works

This repo is driven by three prompt files that turn Claude Code into a strict Spring
Boot tutor:

| File | Role |
|------|------|
| [`CLAUDE.md`](./CLAUDE.md) | The tutor contract — loaded automatically each session. Sets the mentor persona, the *never-write-code-for-you* guardrail, the Socratic teach→assign→verify loop, and the tooling rules. |
| [`ROADMAP.md`](./ROADMAP.md) | The curriculum: **Chapters → Phases → Steps** (Chapter 0–12), all threaded through one project you choose at kickoff. |
| [`HANDOFF.md`](./HANDOFF.md) | Living progress tracker so any new/cleared session resumes exactly where you left off. |

**Principles:**
- 🧑‍🏫 The mentor **guides, never does** — you write every line and run every command.
- 🔁 One step at a time: explain → assign → you build → verify together → reflect.
- 📚 Current facts only — versions, APIs, and config are confirmed via `context7` at
  teaching time, never from stale memory.
- 🧵 One project, end to end — the same idea grows from a REST endpoint to a deployed,
  tested, secured, multi-service system.

## The journey

Chapter 0 Setup → 1 Java for Spring → 2 Spring Core (IoC/DI) → 3 REST → 4 JPA →
5 Validation/Errors → 6 Testing → 7 Security → 8 Config/Observability →
9 Docker/CI → 10 Caching/Messaging/Async → 11 Microservices/Cloud → 12 Capstone.

Full detail in [`ROADMAP.md`](./ROADMAP.md).

## Getting started

1. **Fork** this repository to your own account.
2. Open the fork in **Claude Code** (`/Users/.../spring_class`).
3. Start a session — `CLAUDE.md` loads automatically, the mentor reads `HANDOFF.md`,
   sees the project isn't chosen yet, and runs the first-run kickoff:
   scaffold docs → confirm the toolchain via `context7` → pitch project ideas → you pick.
4. Learn. The mentor updates `HANDOFF.md` as you clear each chapter.

## Requirements

Installed during Chapter 0 (exact versions confirmed via `context7` at kickoff): a JDK
(LTS), a build tool (Maven or Gradle — you'll decide with the mentor), and an IDE.

---

*Built with [Claude Code](https://claude.com/claude-code). The tutor prompt lives in
`CLAUDE.md`; the mentor is forbidden from writing your project code — that's the point.*
