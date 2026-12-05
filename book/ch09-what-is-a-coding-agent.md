# 9.1 What a Coding Agent Is

```{raw} html
<p class="wk-lede">A chatbot answers a question about code. A coding agent is handed a goal, works in the code until the goal is met, and comes back with a change for a person to review. This page says what makes the difference, how coding help got here, and why code suits agents so well. The slides and video are on <a href="ch09-coding-agents.html#ch09-lecture">the chapter 9 page</a>.</p>
<a class="wk-colab" href="https://colab.research.google.com/github/ashcastelinocs124/msba-ai-workshop/blob/main/notebooks/ch09-coding-agents.ipynb" target="_blank">▶ Open in Colab</a>
```

```{admonition} Learning objectives
:class: note
- Name the four parts of an agent, and say which one a chatbot is missing.
- Place a tool on the ladder from autocomplete to autonomous agent.
- Give four reasons code suits agents better than most work does.
- Explain how hidden tests train a coding agent, and why they stop it from cheating.
- Tell Claude Code, OpenCode and Pi apart by who makes them and how much they include.
```

## 9.1.1 Model, tools, loop and goal

An agent is a model that can act, check its work, and keep going until the job is done. The session put it as a sum:

**Agent = model + tools + loop + goal.**

- **Model.** The brain. It reads the situation and decides the next step.
- **Tools.** The hands. Search, read files, run code, send messages.
- **Loop.** Act, look at the result, adjust, repeat.
- **Goal.** It knows what "done" means, so it knows when to stop or to ask.

Anthropic's engineers define an agent in one line: a language model using tools in a loop. Chapter 1 built exactly that, with tools that read the firm's records. A chatbot has the model and nothing else: you are its tools and its loop. A librarian answers your question; an intern you hand a goal ("book the cheapest flight to Austin under $400") searches, compares, checks the dates, and comes back when it is booked or stuck.

The same loop runs everywhere. A research agent's goal is a two-page brief with sources; a support agent's is a refund issued and the customer told. A coding agent's goal is passing tests and a change someone can review. Its tools are an editor, a terminal and a test runner.

The widget runs Monday's failing test through both. Press Next step and count who does the work.

```{raw} html
:file: widgets/ch09-chat-vs-agent.html
```

With the chatbot, you are the loop: you run the code, read the error, and carry it back. The chatbot also can't see `metrics.py`, so it guesses at the fix. The coding agent runs the tests, finds the line, edits it and runs the tests again on its own. You assign the task and review the result.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="c"
     data-ok="Correct. A chatbot has the model, but you carry every result back: you are its tools and its loop."
     data-no="Think about who runs the tests and reads the error when you use a chatbot.">
  <p class="q">What does a chatbot lack that a coding agent has?</p>
  <label><input type="radio" name="q0" value="a"> A larger model</label>
  <label><input type="radio" name="q0" value="b"> The ability to write code</label>
  <label><input type="radio" name="q0" value="c"> Tools it can call and a loop that feeds the results back to it</label>
  <label><input type="radio" name="q0" value="d"> Access to the internet</label>
  <div class="fb"></div>
</div>
```

## 9.1.2 From autocomplete to coding agents

Coding help climbed a ladder. On each rung the person does less and the tool does more.

| Rung | What it does | Example |
|---|---|---|
| Autocomplete | Finishes the line you're typing | GitHub Copilot (2021) |
| Chat assistant | Answers questions; you paste code back and forth | ChatGPT (2022) |
| In-editor agent | Edits across many files inside your editor | Cursor, Copilot agent mode |
| Autonomous agent | Reads the repository, runs the tests, opens the pull request | Claude Code, OpenAI Codex |

Use at work climbed with it. In Stack Overflow's survey of about 1,100 developers in April 2026, 59% used AI agents at work, up from 31% in its 2025 survey, and daily use went from 14% to 37%. The two years used different samples, so read the jump as a direction, not a precise rate.

The tools themselves moved toward the terminal. The session compared three terminal agents that answer one question differently: how much should come in the box?

| | Claude Code | OpenCode | Pi |
|---|---|---|---|
| Made by | Anthropic | Anomaly (the SST team) | Mario Zechner, now at Earendil |
| License | Proprietary | Open source (MIT) | Open source (MIT) |
| Models | Claude | 75+ models, any provider | Many providers, through its own layer |
| Philosophy | Batteries included: subagents, plan mode, hooks, MCP, skills | Any model; terminal, desktop app or editor | Minimal: four tools (read, write, edit, bash) and a prompt under 1,000 tokens |
| Best for | A polished default that works out of the box | Freedom to pick and switch models | Full control of the context; building your own agent |

Some companies sell the agent rather than the tool. Cognition sells Devin, a cloud agent, and the Windsurf editor it bought in 2025; it says Devin writes 89% of its own commits. Factory sells "Droids" that plan, build, test and review, with "Missions" that coordinate many of them over weeks. Both figures are the companies' own.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="b"
     data-ok="Correct. Reading the repository, running the tests and opening a pull request on its own is the top rung."
     data-no="Look for the rung where the tool, not you, runs the tests and opens the pull request.">
  <p class="q">Tom assigns a ticket in the morning and gets back a pull request with passing tests. Which rung is that?</p>
  <label><input type="radio" name="q1" value="a"> Chat assistant</label>
  <label><input type="radio" name="q1" value="b"> Autonomous agent</label>
  <label><input type="radio" name="q1" value="c"> Autocomplete</label>
  <label><input type="radio" name="q1" value="d"> In-editor agent</label>
  <div class="fb"></div>
</div>
```

## 9.1.3 Why code suits agents

Agents arrived in coding before most other jobs, and not by chance. Code has four properties that most office work lacks.

- **Verifiable.** Tests say whether the work is right, in seconds, with no person in the loop. "1 failed, 1 passed" is a signal the agent can act on.
- **Text.** Code, errors and logs are all text, the thing a language model reads and writes best.
- **Reversible.** Version control (git) keeps every earlier state. A bad edit is one command from undone.
- **Rich in tools.** Search, compilers, linters, test runners and the shell already exist, and each one prints a result the agent can read.

A research memo has some of these and lacks others. "Is this the right view on Deere?" has no test that runs in seconds. That is why chapter 1's agent stops at a draft and Priya signs off, while a coding agent can try, fail and retry ten times before anyone looks.

## 9.1.4 How coding agents are trained

The same four properties make coding agents easy to train. A training run gives the model a real repository and a real bug, lets it work through the loop, and grades the result with tests it never sees. Pass them all and the attempt earns a reward of 1; anything else earns 0. Over many thousands of attempts, the model learns what tends to earn the reward. Chapter 6's [held-out evaluation](ch06-for-reference.md) is the same idea: a test the learner never saw is the only honest check.

Here is the grader for Monday's bug. The visible test is the one in the repository; the two hidden tests check Caterpillar and NVIDIA.

```{code-block} python
:class: pyodide
from coding import reset_repo, grade_attempt

reset_repo()
grade_attempt()
```

Now a shortcut: make the visible test pass by special-casing Deere's numbers, without fixing the formula.

```{code-block} python
:class: pyodide
from coding import reset_repo, edit_file, run_shell, grade_attempt

reset_repo()
print(edit_file("metrics.py", "return round(", "if (new, old) == (13.8, 12.97):\n        return 6.4\n    return round("))
grade_attempt()
```

The visible test passes, and the reward is still 0: the hidden tests catch the cheat. Now the real fix, dividing by last year's revenue instead of this year's:

```{code-block} python
:class: pyodide
from coding import reset_repo, edit_file, grade_attempt

reset_repo()
print(edit_file("metrics.py", "/ new", "/ old"))
grade_attempt()
```

Training this way works. Open-weight researchers took Qwen2.5-72B from 11% of real GitHub issues solved to 20% by fine-tuning on good attempts, then to 39% with reinforcement learning against hidden tests. When SWE-bench, the benchmark built from those issues, came out in 2023, the best model of the day solved under 2%.

```{admonition} Hidden tests are not a guarantee
:class: tip
Hidden tests catch this cheat because it only fixes Deere. A cleverer shortcut, or a test suite with a gap, can still earn the reward without doing the job. Section 9.5.1 shows that the benchmarks built this way have had flawed tests too.
```

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="d"
     data-ok="Correct. The visible test passed, but the hidden Caterpillar and NVIDIA tests still failed, so the reward stayed 0."
     data-no="Run the second cell again and read the hidden-tests line.">
  <p class="q">Why did special-casing Deere's numbers earn a reward of 0?</p>
  <label><input type="radio" name="q2" value="a"> The grader reads the code and spotted the special case</label>
  <label><input type="radio" name="q2" value="b"> The visible test still failed</label>
  <label><input type="radio" name="q2" value="c"> A person rejected the change</label>
  <label><input type="radio" name="q2" value="d"> The hidden tests used other companies, and the formula was still wrong for them</label>
  <div class="fb"></div>
</div>
```

## Further reading

- Anthropic, [*How we built our multi-agent research system*](https://www.anthropic.com/engineering/multi-agent-research-system) (2025) — the "tools in a loop" definition.
- Anthropic, [*Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents) (2024) — workflows versus agents.
- Stack Overflow, [*Agents on a leash*](https://stackoverflow.blog/2026/05/27/agents-on-a-leash-agentic-ai-remains-mostly-monitored-at-work/) (May 2026) — the 31% to 59% figures, and the [2025 survey's AI section](https://survey.stackoverflow.co/2025/ai).
- Carlos E. Jimenez et al., [*SWE-bench: Can Language Models Resolve Real-World GitHub Issues?*](https://arxiv.org/abs/2310.06770) (2023) — the benchmark, and the under-2% start.
- Alexander Golubev et al., [*Training Long-Context, Multi-Turn Software Engineering Agents with Reinforcement Learning*](https://arxiv.org/abs/2508.03501) (2025) — 11% to 20% to 39%.
- [OpenCode](https://opencode.ai/), [Pi](https://pi.dev/), and Mario Zechner, [*What I learned building an opinionated and minimal coding agent*](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/) (2025).
- Armin Ronacher, [*Pi: The Minimal Agent Within OpenClaw*](https://lucumr.pocoo.org/2026/1/31/pi/) (2026) — why a four-tool agent is enough.
