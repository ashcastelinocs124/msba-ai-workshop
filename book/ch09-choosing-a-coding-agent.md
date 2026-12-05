# 9.5 Benchmarks and Choosing a Coding Agent

```{raw} html
<p class="wk-lede">For reference. Every coding agent claims a top score. This page says how the scores are made, why they need care, and how much the harness matters next to the model. Then it lays out where the main agents run and how to pick one by the way you work. The tables carry dates: this field changes monthly. The slides are on <a href="ch09-coding-agents.html#ch09-lecture">the chapter 9 page</a>.</p>
```

```{admonition} Learning objectives
:class: note
- Explain how a coding benchmark grades an agent, and four ways a score can mislead.
- Read a time horizon: what "half of tasks that take an expert 27 hours" means.
- Say how much of a score comes from the harness rather than the model.
- Name the three form factors, and pick an agent for a way of working.
```

## 9.5.1 How coding agents are scored

Most coding benchmarks work like section 9.1.4's grader. **SWE-bench** (2023) took real issues from open-source Python projects; the agent writes a fix, and the project's own tests, some of them hidden, decide whether it worked. The best model of 2023 solved under 2%. A checked subset, **SWE-bench Verified**, followed. Its top scores reached about 96%, and in February 2026 OpenAI stopped reporting it. Auditing 138 of the hardest problems, it found that 59.4% had material problems in their tests or their descriptions. **SWE-bench Pro**, from Scale AI, is longer and harder; the session's slides trace its top score from 43% to 93% in 18 months, most of those scores reported by the model makers themselves.

A benchmark that saturates that fast invites a question: is the skill rising, or the score? The session called it **benchmaxxing**: tuning a model, or the setup around it, to score well on a test rather than to do the job better. Teaching to the test. Four signs:

- **Broken tests.** If the tests are flawed, a high score means little. That was OpenAI's finding on Verified.
- **Memorized answers.** The fixes are public on GitHub, so a model may have seen them in training. The slides report that every frontier model tested could reproduce some original fixes word for word.
- **Grading your own homework.** A score run and reported by the company that made the model is a claim, not a measurement.
- **A tuned harness.** The same model in a different setup gets a different score (section 9.5.2).

### How long a task can an agent finish?

METR measures something closer to the job: the length of task, timed by how long it takes a skilled person, that an agent finishes half the time. In March 2025 that was about an hour for the best models. In its November 2026 update, METR put frontier agents at up to 27 hours on the tasks it could check, and found the length doubling roughly every 3.6 months. Some estimates in the update reach about 40 hours, with error bars from 13 hours to more than a hundred days. Read "half the time" carefully too: half of 27-hour tasks is also half not finished.

Benchmarks are moving from puzzles toward real work. Writing a single function was maxed out long ago. Fixing one GitHub issue is close to maxed. Long, messy work in a real repository (SWE-bench Pro, Terminal-Bench, run by independent labs such as Artificial Analysis) is where scores still spread out. Next comes real outcomes: code merged, time to finish, cost per task.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="b"
     data-ok="Correct. A vendor's own score is a claim; an independent run on a benchmark with checked tests is closer to a measurement."
     data-no="Which score was run by someone who didn't make the model, on tests someone checked?">
  <p class="q">A vendor's press release says its new model scores 91% on a coding benchmark. Which question matters most before you believe it?</p>
  <label><input type="radio" name="q0" value="a"> How many parameters the model has</label>
  <label><input type="radio" name="q0" value="b"> Who ran the test, on which harness, and whether the test's own tests were checked</label>
  <label><input type="radio" name="q0" value="c"> Whether the score was above 90%</label>
  <label><input type="radio" name="q0" value="d"> How long the model took to answer</label>
  <div class="fb"></div>
</div>
```

## 9.5.2 The harness counts too

Terminal-Bench gives an agent real tasks in a terminal: build this, fix that, configure a server. The five top agents on version 4.0, as reported on 23 October 2026:

| Agent · model | Score, % | API cost per attempt, $ | Same model, bash only, % |
|---|---|---|---|
| Claude Code · Opus 5.5 | 64.85 | 14.30 | 65.15 |
| Claude Code · Sonnet 5.5 | 61.82 | 22.22 | 64.14 |
| Codex · GPT-6.1 Sol | 58.18 | 1.92 | 55.05 |
| Codex · GPT-6 Astra | 58.18 | 9.90 | 59.60 |
| Claude Code · Fable 5.1 | 57.88 | 18.92 | 58.08 |

Three things to read in it. The top five sit within seven points, and each score has a margin of about ±3. The cost of one attempt varies more than tenfold, and the cheapest is not the weakest. And the last column runs the same models in mini-swe-agent, a harness of about a hundred lines whose only tool is bash: the scores barely move. Between mature harnesses, the model decides most of the score.

That is not true of a weak harness. In section 6.2.2, LangChain kept its model fixed and raised its own agent from 52.8% to 66.5% on Terminal-Bench 2.0 by changing only the harness: a checklist that forced a verification pass, loop detection, and a map of the files. A second index, Artificial Analysis's Coding Agent Index, also put Claude Code with Opus 5.5 first in October, at 61.7. New models have shipped since (Claude Fable 5.2 and GPT-6.2 among them), so check the live boards before you rely on any of these numbers.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="a"
     data-ok="Correct. Opus 5.5 scored 64.85 in Claude Code and 65.15 in a bash-only harness, inside the ±3 margin."
     data-no="Compare the first and last columns of the table for the same model.">
  <p class="q">What does the bash-only column suggest?</p>
  <label><input type="radio" name="q1" value="a"> Between mature harnesses, the model explains most of the score</label>
  <label><input type="radio" name="q1" value="b"> Harnesses never matter</label>
  <label><input type="radio" name="q1" value="c"> Bash is a better tool than the vendors' own</label>
  <label><input type="radio" name="q1" value="d"> The vendors' scores are wrong</label>
  <div class="fb"></div>
</div>
```

## 9.5.3 Where they run

Coding agents come in three form factors, and most products now span all three:

| | Terminal-first | Editor-first | Cloud-first |
|---|---|---|---|
| How you work | You delegate; it drives the shell | You steer; edits appear as diffs | You assign; a pull request comes back |
| Examples | Claude Code, Codex CLI, Gemini CLI, OpenCode, Amp, Factory Droid, Pi | Cursor, GitHub Copilot, Kiro, Junie, Zed, Cline, Kilo Code | Devin, Jules, Copilot cloud agent, Codex cloud, Claude Code cloud, Cursor cloud agents |

Five of the main agents, from vendor documents as of 23 October 2026:

| Agent | Main form | Models | Open source | Local sandbox by default | Asks before | Cloud runtime |
|---|---|---|---|---|---|---|
| Claude Code | Terminal | Claude only | No | Off | A classifier model approves | Anthropic-managed VM; internet on an allowlist |
| Codex | Terminal | OpenAI; local through Ollama | CLI: Apache 2.0 | On | Leaving the workspace or using the network | OpenAI VM; internet off until allowed |
| Cursor | Editor | Grok, Composer; others at API price | No | Shell only, where it can | Auto-review, an allowlist, or run all | Firecracker microVMs; internet on |
| GitHub Copilot | Editor agent mode | Claude, GPT, Gemini, Grok and more | VS Code extension: MIT | Off | Each tool | GitHub Actions runner; firewalled |
| Devin | Cloud agent | SWE-2, frontier and open models | No | Off (preview) | Writes and shell commands | Cognition's cloud |

Only Codex is sandboxed by default on your own machine. Section 9.2.4's walls are often a setting you have to turn on.

## 9.5.4 Choosing one

Pick an agent by how you work, not by its score:

| If you mostly… | Consider |
|---|---|
| Make large changes across many files from the terminal | Claude Code |
| Want open source, a sandbox by default, and a low cost per task | Codex CLI |
| Review the agent's edits inside an editor | Cursor |
| Work as a team that already lives on GitHub | GitHub Copilot |
| Hand off background pull requests across code hosts | Devin |
| Want to choose and switch models freely | OpenCode |
| Want to build your own agent and control every token | Pi |

For a firm like Champaign Capital Research, two questions come before any of these. Where does the code and data go (whose servers, and which model provider)? And who approves what the agent may touch? Compliance will ask both before the first install.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="c"
     data-ok="Correct. Codex is the only one of the five with its local sandbox on by default."
     data-no="Look at the 'Local sandbox by default' column.">
  <p class="q">Elena wants an agent whose local sandbox is on without anyone changing a setting. From the table, which one?</p>
  <label><input type="radio" name="q2" value="a"> Claude Code</label>
  <label><input type="radio" name="q2" value="b"> GitHub Copilot</label>
  <label><input type="radio" name="q2" value="c"> Codex</label>
  <label><input type="radio" name="q2" value="d"> Devin</label>
  <div class="fb"></div>
</div>
```

## Further reading

- OpenAI, [*Why SWE-bench Verified no longer measures frontier coding capabilities*](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) (2026) — the 59.4% audit.
- [SWE-bench](https://www.swebench.com/), and Scale AI's [SWE-Bench Pro leaderboard](https://labs.scale.com/leaderboard/swe_bench_pro) and [paper](https://arxiv.org/abs/2509.16941) (2025).
- METR, [*Measuring AI Ability to Complete Long Tasks*](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/) (2025), its [Q4 2026 capability update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/), and the live [time-horizons chart](https://metr.org/time-horizons/).
- [Terminal-Bench leaderboard](https://www.tbench.ai/leaderboard), and Artificial Analysis, [*Coding Agents*](https://artificialanalysis.ai/agents/coding-agents).
- Dbggr, [*Best AI coding agents 2026: Claude Code vs Codex vs Cursor vs Copilot*](https://dbggr.dev/articles/ai-coding-agents-compared/) (2026) — the source of the comparison tables.
- LangChain, [*Improving Deep Agents with harness engineering*](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering) (2026) — 52.8% to 66.5% with the same model.
