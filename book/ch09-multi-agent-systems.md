# 9.4 Multi-Agent Systems

```{raw} html
<p class="wk-lede">One agent with one context window can only hold so much. A multi-agent system splits the job: helpers that search in parallel, a planner that hands off to a builder, a critic that checks the writer. This page runs two of those patterns on a client question, counts what they cost, and says when a team is worth it. The slides and video are on <a href="ch09-coding-agents.html#ch09-lecture">the chapter 9 page</a>.</p>
<a class="wk-colab" href="https://colab.research.google.com/github/ashcastelinocs124/msba-ai-workshop/blob/main/notebooks/ch09-coding-agents.ipynb" target="_blank">▶ Open in Colab</a>
```

```{admonition} Learning objectives
:class: note
- Say what makes a system multi-agent, and the three reasons to build one.
- Tell apart orchestrator and workers, a pipeline, and generator and critic.
- Explain why a team costs more tokens, and when the work justifies it.
- Name the four lessons from building a production multi-agent system.
- Say what A2A connects that MCP doesn't.
```

## 9.4.1 One job, several context windows

A multi-agent system splits one job across agents, each with its own context window. Chapter 2's [sub-agents](ch02-context-engineering.md) were the first taste. There are three reasons to do it:

- **Parallel.** Three helpers search a big repository at once, not one after another.
- **Separate context.** A helper reads 40 files; the lead gets back a ten-line summary, and its own window stays clean.
- **Specialized.** A read-only reviewer, a test writer, a cheaper model for searching.

## 9.4.2 Three patterns

Most designs are one of three patterns, or a mix:

| Pattern | How it works | In a coding agent |
|---|---|---|
| Orchestrator and workers | A lead splits the job, workers do the parts, the lead combines them | Claude Code's `/batch`: one big change split across 5 to 30 subagents, each opening its own pull request |
| Pipeline | Each agent's output is the next one's input | OpenCode: the read-only Plan agent hands its plan to the Build agent |
| Generator and critic | One agent writes; another, which can't edit, checks the work | The main agent writes code; a read-only reviewer critiques the diff |

The three terminal agents from section 9.1.2 build teams differently. **Claude Code** has subagents built in, spawned inside one session, an experimental "agent teams" mode where separate sessions share a task list, and `/batch`. **OpenCode** has two primary agents, Build (all tools) and Plan (read-only), that you switch between, plus General and Explore subagents it calls on its own or when you @mention one; each custom agent is one Markdown file. **Pi** has none built in, by design: one agent, four tools. An extension such as pi-subagents adds them, and the helpers often run as separate Pi sessions you can watch side by side.

### Orchestrator and workers

Back to the firm's question from chapter 1, with NVIDIA added. The orchestrator splits it by company, and each worker is chapter 1's agent starting with a clean context:

```{code-block} python
:class: pyodide
from coding import orchestrate

memo = orchestrate("Compare Deere, Caterpillar and NVIDIA revenue growth last quarter")
```

Each worker saw only its own company. In a real system the three would run at the same time, so the memo comes back sooner. But count the calls: eight, where one agent needs four. Each worker re-reads the tool definitions and its own instructions.

### Generator and critic

Now the other pattern. One agent drafts the memo, with a copying slip planted in it (NVIDIA's 58.0% written as 85.0%), and a critic checks every figure against the firm's records before Priya sees it:

```{code-block} python
:class: pyodide
from agent import agent
from coding import slip, review

draft, _ = agent("Compare Deere, Caterpillar and NVIDIA revenue growth last quarter", verbose=False)
draft = slip(draft)
print("DRAFT:", draft)
print()
problems = review(draft)
```

The critic can't edit the memo. It can only send it back. That is what makes it a check: the agent that wrote the error isn't the one deciding whether it is an error. The same three runs, side by side:

```{code-block} python
:class: pyodide
from coding import compare_patterns

rows = compare_patterns()
```

The widget adds a fourth row, two coding agents working on separate files in parallel, and the time each pattern takes.

```{raw} html
:file: widgets/ch09-patterns.html
```

```{admonition} The mock is scripted
:class: tip
The split, the combine and the copying slip are scripted, so every run gives the same numbers. With a real model, workers sometimes return notes in different formats, and the combine step has to cope. The critic here is `fact_check` from chapter 0, a check in code rather than a second model. A model critic can catch more kinds of error, and can also miss this one.
```

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="c"
     data-ok="Correct. Only the generator-and-critic run had a step that compared the figures with the records."
     data-no="Which pattern had a step whose job was to check the figures?">
  <p class="q">The orchestrator used more calls than one agent, and still let the 85.0% through. Which pattern caught it?</p>
  <label><input type="radio" name="q0" value="a"> Orchestrator and workers, because each worker had a clean context</label>
  <label><input type="radio" name="q0" value="b"> One agent, because it held all three figures at once</label>
  <label><input type="radio" name="q0" value="c"> Generator and critic, because a second step checked each figure against the records</label>
  <label><input type="radio" name="q0" value="d"> None of them</label>
  <div class="fb"></div>
</div>
```

## 9.4.3 When a team beats one agent

Anthropic built its Research feature as a lead agent that sends out subagents to search in parallel. On its own research tests, the team beat a single agent by 90.2%. It also used far more tokens: an agent uses about 4 times the tokens of a chat, and the multi-agent system about 15 times. How many tokens were spent explained 80% of the difference in scores. A team mostly buys the room to read more.

| Good fit | Poor fit |
|---|---|
| Breadth-first research with many independent leads | Every agent needs the same shared context |
| More information than one context window holds | Many dependencies between steps |
| Many complex tools to juggle | Most coding: few parts can truly run in parallel |
| A high-value task that justifies about 15× the tokens | Low-value tasks, or coordination in real time |

Cognition, which makes Devin, argued the other side in a post titled *Don't Build Multi-Agents*. Its example: ask two subagents for a Flappy Bird game, one for the background and one for the bird, and get back a Super Mario-style background and a bird that doesn't match. Each subagent made reasonable choices the other couldn't see. Its two rules: share the full context, not just the task, and remember that every action carries decisions the other agents need to know about.

In practice, most developers still run one agent. In Stack Overflow's April 2026 survey, agentic AI at work was "mostly single-agent", and the developers who did run several agents were its heaviest users.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="d"
     data-ok="Correct. The three filings are independent and each one is long, so parallel workers with separate windows fit; the extra tokens buy room to read."
     data-no="Look for the task whose parts don't depend on each other and don't fit in one window.">
  <p class="q">Which task is the best fit for a team of agents?</p>
  <label><input type="radio" name="q1" value="a"> Fixing one failing test in metrics.py</label>
  <label><input type="radio" name="q1" value="b"> Renaming a function used in every file of a small repository</label>
  <label><input type="radio" name="q1" value="c"> Answering one client's question about Deere's last quarter</label>
  <label><input type="radio" name="q1" value="d"> Reading the full annual reports of 30 companies to find which mention a tariff risk</label>
  <div class="fb"></div>
</div>
```

## 9.4.4 Four lessons from a production system

Anthropic's engineers took four lessons from building their research system:

- **Delegate precisely.** Give each subagent an objective, an output format, the tools to use, and where its task ends. Vague requests led subagents to duplicate each other's work.
- **Scale effort to the task.** A simple question gets one agent and a few tool calls. Complex research gets ten or more subagents. Write the rule into the lead's instructions, or it will over-staff easy questions.
- **Design tools like products.** One clear purpose and description per tool. Rewriting poor tool descriptions cut task time by 40%.
- **Evaluate early and small.** Start with about 20 test questions, score them with a model as judge, then have people spot-check.

For the firm, two rules come first. **One writer per file**: two agents editing the same file is the Flappy Bird problem in code. And **a person merges**: agents propose, Priya and Tom decide.

## 9.4.5 Agents that talk to other agents

The agents above all live in one program. When agents built by different companies need to work together, they need a shared language. Google announced the Agent2Agent protocol (A2A) in April 2025 and gave it to the Linux Foundation in June. Each agent publishes an "Agent Card" that says what it can do and how to reach it, and agents hand each other tasks. A2A's own documentation puts the difference in one line: A2A connects the agents to each other; MCP connects each agent to its own tools.

## 9.4.6 Exercise

Open the Colab notebook and run section 3. It builds one agent, an orchestrator with three workers running at the same time, and two critics (a check in code and a model reviewer) on `glm-5.3-flash` via Lumen, and counts the calls and tokens of each.

1. Add Tesla to the question. The records don't hold Tesla. What does its worker say, and does the combined memo admit the gap or fill it in?
2. Make a smaller slip: Deere's 6.4% written as 6.2%. Do both critics still catch it?
3. Put the wrong figure before the company's name, as in "At 85.0%, NVIDIA led the group." Which critic catches it, the code check or the model?

## Further reading

- Anthropic, [*How we built our multi-agent research system*](https://www.anthropic.com/engineering/multi-agent-research-system) (2025) — the 90.2%, the 15×, and the four lessons.
- Walden Yan (Cognition), [*Don't Build Multi-Agents*](https://cognition.com/blog/dont-build-multi-agents) (2025).
- Anthropic, [*Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents) (2024) — orchestrator and workers, and evaluator and optimizer, among five patterns.
- Claude Code docs, [*Create custom subagents*](https://code.claude.com/docs/en/sub-agents), and OpenCode docs, [*Agents*](https://opencode.ai/docs/agents) — how two of the three terminal agents build teams.
- Stack Overflow, [*Agents on a leash: agentic AI remains mostly single-agent and monitored at work*](https://stackoverflow.blog/2026/05/27/agents-on-a-leash-agentic-ai-remains-mostly-monitored-at-work/) (2026).
- Google, [*Announcing the Agent2Agent Protocol (A2A)*](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/) (2025), and [*A2A and MCP*](https://a2a-protocol.org/latest/topics/a2a-and-mcp/) in the A2A documentation.
