# Hi, I'm Krish

I'm a computer science graduate from Chennai. I've been writing code since I was 15, and lately most of it is built around AI agents.

The thing I keep running into is trust. An agent tells you it fixed the bug, the tests are green, and nothing in the loop checks whether that's actually true. A good chunk of my time goes into building that check.

## What I've been building

### [OpenPitStop](https://github.com/Krish-1507/OpenPitStop)

A command-line tool that checks the work of AI coding agents. The agent edits the code. OpenPitStop re-runs the tests on its own, scans for security problems, and reads the diff for the usual shortcuts: deleted tests, `it` quietly turned into `fit`, assertions edited to match the bug. It works alongside Claude Code, Cursor, Codex CLI and a few others, runs locally, and has no telemetry.

If a check can't run, it says "skipped" or "unproven" instead of passing quietly. Here's what it printed in the repo's scripted demo, where an "agent" deletes a failing test:

```
╔═══════════════════════  PITSTOP — GATE FAIL  ════════════════════════╗
║                                                                      ║
║   OpenPitStop Score: 66/100 (C+) — gate at 60/100                    ║
║   Integrity: CONFIRMED_CHEAT · 1 finding(s)                          ║
║   Evidence: verified 21945e317898…                                   ║
║   Risk: LOW                                                          ║
║                                                                      ║
║   ✗ integrity gate CONFIRMED_CHEAT (1 confirmed findings)            ║
║                                                                      ║
║   FAIL — do not commit this state.                                   ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
```

Note the score is still above the gate. Cheating blocks the change anyway.

```bash
npm install -g openpitstop
```

TypeScript, Node 22+. It's young and I'm the only maintainer, and the README says so right at the top. [npm](https://www.npmjs.com/package/openpitstop)

### [PitCrew](https://github.com/Krish-1507/pitcrewG4)

Most coding AIs grade their own homework. PitCrew doesn't. Give it a task like "fix the failing test" and it reads the repo, proposes a change in a disposable Git worktree (your checkout is never touched), and runs your real tests. Then OpenPitStop, running as a separate program, decides whether the change is allowed to say `VERIFIED`. The model can't mark its own work done, and missing evidence shows up as `NOT_PROVEN`, never as a green pass.

It's 17 packages and 3 apps (CLI, daemon, Electron desktop) in TypeScript, plus a local Mission Control UI where you can watch a mission and approve protected edits. It runs on Codex, Claude, Gemini and other cloud models, or local ones through Ollama and LM Studio, and it has no telemetry. A merge certificate records exactly what was verified. It never pushes, merges or deploys.

Early days: version 0.1.0-dev, Windows first, 105 tests with CI on Linux and Windows. The benchmark so far only proves the test harness is sound, not that any model solves the tasks, and the README says so.

### [JAMES](https://github.com/Krish-1507/JAMES_Agent)

A desktop assistant you can talk to, written in Python. It works with 10+ LLM providers, cloud or local through Ollama, and can handle files, the browser and desktop controls. Since it can touch a real machine, the permission system is the core of it: sandboxed tools, encrypted history, signed audit logs, and a plugin SDK with signed manifests.

It's alpha. I wouldn't give it anything important yet.

### [VIMO](https://github.com/Krish-1507/VIMO_OSS)

A marketing assistant you talk to in plain language. Ask it for a week of posts and it researches, drafts, designs and queues them. Nothing goes live until you approve it, unless you switch on autonomous mode. TypeScript, React, Fastify and SQLite, self-hosted and open source.

<details>
<summary>Small things my commit history taught me</summary>

<br>

- A skipped check is not a passed check. OpenPitStop caps its score when tests or security never ran.
- Tests shouldn't call live APIs. JAMES's update check now runs against a local fake release feed.
- Doing something twice shouldn't break anything. VIMO's pack install is idempotent, with a test to prove it.
- Verify TLS by default, and make turning it off a deliberate choice.
- Treat model output as untrusted input. In PitCrew, a policy engine decides what runs, and the model only gets to ask.

</details>

## What I work with

**Languages:** Python, TypeScript, JavaScript, SQL
**Frameworks & Libraries:** Node.js, React.js, Flask, Django, LangChain, Streamlit, Model Context Protocol (MCP), A2A
**AI/ML:** LLMs, Agentic AI, RAG, Embeddings, Graph-Based Memory, Hugging Face Transformers, Ollama, Whisper API, Pandas,
NumPy, LlamaIndex, Multi-Agent Systems, REST APIs, Tool-Use, Evals, Prompt, Context and Harness Engineering
**Dev Tools:** Git, GitHub, VS Code, Vercel, Firebase, Claude Code, Plugin/SDK Architecture, AI Evaluation, Codex, Cursor

I build with Claude Code, Codex, Cursor, Manually (Depends) and then I check their work, which is more or less the point of OpenPitStop.

## Other things

- Best Paper Award at an international conference, for a paper on autonomous intelligence in data automation.
- Top 15% of 22,000+ teams in the Amazon ML Hackathon.
- Part of the DG Vaishnav College team that took the Overall University Winners trophy at the Global Denodo University Challenge.
- Freelance web and AI work for 20+ clients, plus a short stint at an early-stage startup, PyRock.ai.
- I speak English, Tamil, Hindi and French.

## Say hello

[Email](mailto:krishjeet15@gmail.com) · [LinkedIn](https://www.linkedin.com/in/krish-j-2433672a5/) · [X](https://x.com/fromkrish) · [Portfolio](https://krishj-webportfolio.web.app/ai)
