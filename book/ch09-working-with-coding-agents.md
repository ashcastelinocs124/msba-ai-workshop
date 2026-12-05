# 9.6 Working With a Coding Agent

```{raw} html
<p class="wk-lede">When an agent writes the code, your job moves to both ends of the work: saying exactly what to build before it starts, and checking what it built before it ships. This page covers spec-driven development, a skills library that makes an agent work this way, six habits, and the session's live demo. The slides are on <a href="ch09-coding-agents.html#ch09-lecture">the chapter 9 page</a>.</p>
```

```{admonition} Learning objectives
:class: note
- Name the three jobs that shift to you when an agent writes the code.
- Tell vibe coding from spec-driven development, and write a short spec.
- Describe what the Superpowers brainstorming skill does before any code is written.
- Apply the six habits to a task of your own.
```

## 9.6.1 Your job shifts

Typing code is the part the agent takes over. Three jobs stay with you, and each is one you may already know from business:

- **Clear requirements** are product management. A vague request gets a confident, wrong answer.
- **Reviewing the output** is audit and quality control. You own what ships, not the agent.
- **Setting guardrails** is risk management. Decide what it may touch before it starts.

## 9.6.2 Spec-driven development

**Vibe coding** is prompt, look at what comes back, prompt again. The plan lives in a chat that scrolls away. It is fast for a prototype and drifts on anything bigger. **Spec-driven development** agrees on the requirements, the design and the tasks in files first; the agent builds against them and checks its work against them. To change course, you edit the spec and build again. It is building a house from a blueprint, instead of telling the builder what you want one room at a time.

Two tools made this a workflow. GitHub's open-source **Spec Kit** adds `/specify`, `/plan` and `/tasks` commands to Copilot, Claude Code, Gemini CLI and others, each producing a file you approve. Amazon's **Kiro** is an editor built around three files that sit beside the code: `requirements.md`, `design.md` and `tasks.md`.

Monday's bug, as a spec Tom could have written before handing it over:

```text
Goal:        growth() returns year-over-year growth in percent, one decimal.
Inputs:      this year's revenue (new) and last year's (old), in the same units.
Constraints: change metrics.py only. Don't touch vendor/ or clients.csv.
Done when:   all tests pass, including new ones for a flat year and a decline.
```

Four lines, and the agent knows what "fixed" means, where it may work, and how to check itself. "Done when" is the line most often left out, and the one the agent needs most.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="b"
     data-ok="Correct. A test the agent can run is a definition of done it can check on its own; 'make it better' isn't."
     data-no="Which line could the agent check by running something?">
  <p class="q">Which line of a spec gives the agent a way to check its own work?</p>
  <label><input type="radio" name="q0" value="a"> "Make the growth figures better."</label>
  <label><input type="radio" name="q0" value="b"> "Done when all tests pass, including new ones for a flat year and a decline."</label>
  <label><input type="radio" name="q0" value="c"> "Use good coding style."</label>
  <label><input type="radio" name="q0" value="d"> "Be careful with the vendor folder."</label>
  <div class="fb"></div>
</div>
```

## 9.6.3 Superpowers: skills that make an agent plan first

Section 9.3's skills can carry a whole way of working, not just one procedure. **Superpowers**, a free, open-source (MIT) skills library by Jesse Vincent and Prime Radiant, makes a coding agent work like a disciplined engineer: design before code, tests before implementation, review before merge. The session's slides list about a million installs on Anthropic's Claude plugin marketplace as of December 2026, and it also runs in Codex, Copilot CLI and Cursor.

Its **brainstorming** skill runs before the agent writes any code. It interviews you, one question at a time, and scales to the job:

| The request | What it does |
|---|---|
| A quick, clear task | Just does it |
| A small change | Describes the design in the chat, then builds |
| A project | Writes a full design document, then a plan |

A fresh subagent checks the design document before you sign off, and when a picture beats words, it opens a browser tab with mockups. Once you approve, a second skill, writing-plans, turns the design into steps. It is spec-driven development, run by the agent: the agent can't start building until you've agreed on what to build.

## 9.6.4 Six habits

| Habit | What it means |
|---|---|
| 1 · Spec first | State the goal, the inputs, the constraints and what "done" means before it starts |
| 2 · Keep a memory file | Commands, conventions and no-go zones in AGENTS.md or CLAUDE.md (section 9.2.3) |
| 3 · Let it check itself | Tests are the definition of done. No tests, no trust |
| 4 · Small steps | One feature or fix per task. Commit often, so you can roll back |
| 5 · Read every diff | Look for deleted tests, hard-coded values and files you didn't expect |
| 6 · Sandbox it | No production secrets. Approve risky commands yourself (section 9.2.4) |

Habit 5 is the one section 9.1.4 showed: special-casing Deere's numbers made the visible test pass. A reviewer reading the diff sees `if (new, old) == (13.8, 12.97)` and stops it.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="d"
     data-ok="Correct. Reading the diff is how a person catches a hard-coded shortcut that passes the tests."
     data-no="The tests passed, so the check has to come from a person reading the change.">
  <p class="q">An agent's pull request passes every test, but one line is <code>if ticker == "DE": return 6.4</code>. Which habit catches it?</p>
  <label><input type="radio" name="q1" value="a"> Spec first</label>
  <label><input type="radio" name="q1" value="b"> Small steps</label>
  <label><input type="radio" name="q1" value="c"> Sandbox it</label>
  <label><input type="radio" name="q1" value="d"> Read every diff</label>
  <div class="fb"></div>
</div>
```

## 9.6.5 The session's live demo

The session ended by building a finance research agent live, in OpenCode, with the model supplied by Illinois Lumen, the same service the Colab notebooks use. The design: one lead agent with a memory, and up to five research subagents. It came together in three steps:

1. **Spec it.** The Superpowers brainstorming skill turned the idea into an approved design document.
2. **Build it right.** The Context7 MCP server fed the agent current documentation for the libraries it used, so it didn't write code from stale memory.
3. **Feed it data.** The OpenFinance MCP server gave the finished agent accounts to analyze.

To try it yourself: OpenCode connects to any service that speaks the OpenAI format, which Lumen does (`https://lumen.ncsa.illinois.edu/v1`, model `glm-5.3-flash`, your key from [Setup](setup.md)). OpenCode changed its configuration format with version 2, so follow its [providers documentation](https://opencode.ai/docs/providers) for the version you install. One caution: OpenFinance connects to real bank accounts (read-only, through services such as Plaid). That is your personal financial data in front of an agent and a model provider, so use a test account, not your own.

## Further reading

- GitHub Blog, [*Spec-driven development with AI: Get started with a new open source toolkit*](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/) (2025), and [Spec Kit](https://github.com/github/spec-kit).
- Kiro, [*Specs*](https://kiro.dev/docs/specs/) — the three files.
- [Superpowers](https://github.com/obra/superpowers) — the skills library, including brainstorming.
- [OpenCode](https://opencode.ai/), [Context7](https://github.com/upstash/context7) and [OpenFinance](https://openfinance.sh/) — the demo's agent and its two MCP servers.
