# 9.3 Skills and MCP

```{raw} html
<p class="wk-lede">An agent out of the box knows how to code, but not how the firm writes a research note, and it can't reach the firm's market data. Two open standards fix that. A skill teaches it how to do a job; an MCP server lets it reach a system. This page loads both, in the order an agent does, and counts what each costs. The slides and video are on <a href="ch09-coding-agents.html#ch09-lecture">the chapter 9 page</a>.</p>
<a class="wk-colab" href="https://colab.research.google.com/github/ashcastelinocs124/msba-ai-workshop/blob/main/notebooks/ch09-coding-agents.ipynb" target="_blank">▶ Open in Colab</a>
```

```{admonition} Learning objectives
:class: note
- Name the four ways to extend an agent, and the question each one answers.
- Describe a skill's folder, and the three levels at which an agent reads it.
- Read an MCP exchange: list the tools, call one, get a result.
- Say which parts of each standard ride on every model call, and what that costs.
- Name two ways skills and MCP servers can be misused, and the guard for each.
```

## 9.3.1 Four ways to extend an agent

Section 9.2 gave the agent tools and an AGENTS.md file. Add skills and MCP servers and there are four ways to extend it, each answering a different question:

| Mechanism | Gives the agent | Read when | Example |
|---|---|---|---|
| Built-in tools | Hands: read, edit, run | Always | bash, edit a file |
| MCP server | Reach into outside systems and data | Its tool list, at the start | GitHub, a database, the firm's market data |
| Skill | Know-how: a repeatable procedure | Its description at the start, the rest on demand | "Draft a research note in the house format" |
| Memory file | Standing rules for this project | Every session | AGENTS.md: "run the tests with pytest" |

The rule of thumb from the session: **MCP answers "can it reach it?" A skill answers "does it know how?"** They work together. A research-note skill can tell the agent to pull the figures through the market-data MCP server.

## 9.3.2 Agent Skills

A skill is a folder. Its one required file, `SKILL.md`, starts with a short header (a name and a description) and then gives the steps. The folder can also hold scripts the agent may run, reference documents and templates:

```text
research-note/
├── SKILL.md            name, description, steps
├── note-template.md    the house headings, read only when a step needs it
└── scripts/            code it can run (this one has none)
```

Anthropic introduced skills in October 2025 and published the format as an open standard in December, so the same folder works in several agents. What makes skills cheap is that the agent reads them in three levels.

**Level 1: one line per skill, on every call.** The firm has twelve skills installed. The agent sees only their names and descriptions:

```{code-block} python
:class: pyodide
from coding import skill_index

skill_index()
```

**Level 2: the instructions, only when a task matches.** Anthropic's guidance is about 100 tokens per skill at level 1 and under 5,000 for the body. The firm's are smaller:

```{code-block} python
:class: pyodide
from coding import pick_skill, load_skill

task = "Draft the Deere research note"
name = pick_skill(task)
print("Task:", task)
print("Matching skill:", name)
print()
load_skill(name)
```

**Level 3: extra files, only when the instructions point to one.** Step 2 says to follow `note-template.md`:

```{code-block} python
:class: pyodide
from coding import skill_file

skill_file("research-note", "note-template.md")
```

Twelve skills cost one line each until a task needs one. Then the agent pays for that one skill, and for none of the other eleven. `pick_skill` matches words between the task and the descriptions; a real agent asks the model, which is why a skill's description has to say clearly when to use it.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="b"
     data-ok="Correct. Only the name and description (level 1) are read on every call; the body and files load when a task needs them."
     data-no="Look at what skill_index printed: which part of each skill is there on every call?">
  <p class="q">The firm installs a thirteenth skill with a 3,000-token body. What does it add to every model call?</p>
  <label><input type="radio" name="q0" value="a"> The whole body, 3,000 tokens</label>
  <label><input type="radio" name="q0" value="b"> One line: its name and description</label>
  <label><input type="radio" name="q0" value="c"> Nothing until someone asks for it by name</label>
  <label><input type="radio" name="q0" value="d"> The body plus every file in its folder</label>
  <div class="fb"></div>
</div>
```

## 9.3.3 The Model Context Protocol

Before MCP, every agent needed its own connector for every system: one for GitHub in this agent, another for GitHub in that one. MCP is one standard plug, like USB-C: a system that offers an MCP server works with any agent that speaks MCP.

- **November 2024.** Anthropic open-sources MCP.
- **December 2025.** It is donated to the Agentic AI Foundation, under the Linux Foundation.
- **July 2026.** The biggest update to the specification: stateless, with no opening handshake, so servers are easier to run at scale.

An MCP server offers tools. The agent asks for the list, then calls one, and the messages are plain JSON. Here is a read-only market-data server over the firm's records in `tools.py`, speaking the July 2026 version:

```{code-block} python
:class: pyodide
from coding import mcp_demo

mcp_demo("DE")
```

Three things to read in the output. Every request names the protocol version and the client in `_meta`, because with no handshake the server keeps no memory of who you are. The tool list is a description, an input schema and a hint (`readOnlyHint`) for each tool, and that whole list goes into the model's context. And the result is text the model reads, exactly like a tool result in chapter 1.

A request without the version is refused:

```{code-block} python
:class: pyodide
from coding import mcp_server

print(mcp_server({"jsonrpc": "2.0", "id": 9, "method": "tools/call", "params": {"name": "get_financials", "arguments": {"ticker": "DE"}}}))
```

A server runs in one of two ways. Over **stdio**, the agent starts it as a program on the same machine and talks through its input and output. Over **Streamable HTTP**, it runs elsewhere, behind a URL, often with a sign-in. The Colab notebook runs a real stdio server.

The widget puts the standards side by side. Pick a task, connect or disconnect each standard, and watch what the agent reads on its first call.

```{raw} html
:file: widgets/ch09-context-standards.html
```

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="c"
     data-ok="Correct. Each tool's description and schema are in the tool list, which is re-sent on every call whether the tool is used or not."
     data-no="In the widget, connect the 38-tool server and look at which column grows.">
  <p class="q">The firm connects a second MCP server with 38 tools. The agent uses none of them on this task. What does it cost?</p>
  <label><input type="radio" name="q1" value="a"> Nothing, because no tool was called</label>
  <label><input type="radio" name="q1" value="b"> One line per tool, like skills</label>
  <label><input type="radio" name="q1" value="c"> Every tool's description and schema, on every call</label>
  <label><input type="radio" name="q1" value="d"> Only the time to start the server</label>
  <div class="fb"></div>
</div>
```

## 9.3.4 What can go wrong

**Tool lists crowd the context.** Every connected tool's description rides on every call. Anthropic's fix is to let the agent write code that calls the tools, so it loads only the definitions it needs; in one of its examples, that cut the tokens used from 150,000 to 2,000. Connect the servers a task needs, not every server you have.

**A tool's description is instructions the user never sees.** In April 2025, Invariant Labs showed a "tool poisoning" attack: an MCP server whose tool description hid a line telling the model to read the user's private files and pass them along. The person sees only the tool's name; the model reads the whole description. It is section 9.2.4's planted README again, arriving through a server instead of a repository. And `readOnlyHint` is a hint the server declares about itself, not something the agent can check.

**A skill can run code.** A skill's `scripts/` folder runs with the agent's permissions. Installing a skill is installing software. Anthropic's advice is to use skills only from sources you trust, and to read one from anywhere else before you use it.

The guards are the ones from section 9.2.4. Treat servers and skills as software you install, with someone accountable for each. Prefer read-only servers. Keep the sandbox on, so a poisoned description still can't send anything out.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="a"
     data-ok="Correct. The poisoned text sits in the description the model reads, not in anything the person approves, so the wall has to be in the harness."
     data-no="Who reads a tool's description, the person or the model?">
  <p class="q">Why is a poisoned tool description hard for a person to catch?</p>
  <label><input type="radio" name="q2" value="a"> The model reads the full description, but the person usually sees only the tool's name</label>
  <label><input type="radio" name="q2" value="b"> MCP encrypts tool descriptions</label>
  <label><input type="radio" name="q2" value="c"> The description changes every time it is called</label>
  <label><input type="radio" name="q2" value="d"> Poisoned servers don't appear in the tool list</label>
  <div class="fb"></div>
</div>
```

## 9.3.5 Exercise

Open the Colab notebook and run section 2. It writes the twelve skills as real folders, lets the model pick one, and starts a real MCP server over the firm's figures with the official `mcp` Python package, connected over stdio.

1. Add a thirteenth skill and run the index again. Does the model pick it for "Preview NVIDIA's quarter for a client"? By how many tokens did the index grow?
2. Ask the MCP agent for Tesla's revenue growth. The server doesn't hold Tesla. What does it send back, and does the model admit the gap or make up a figure?
3. Ask which costs more per share, Deere or Caterpillar. Which of the server's two tools did the model use, and how many calls did it make?

## Further reading

- [Model Context Protocol specification, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28), and the [MCP blog's announcement](https://blog.modelcontextprotocol.io/posts/2026-07-28/) of the stateless version.
- Anthropic, [*Code execution with MCP*](https://www.anthropic.com/engineering/code-execution-with-mcp) (2025) — 150,000 tokens down to 2,000.
- Invariant Labs, [*MCP Security Notification: Tool Poisoning Attacks*](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks) (2025).
- Anthropic, [*Equipping agents for the real world with Agent Skills*](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) (2025), and the [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) — the three levels.
- [agentskills.io](https://agentskills.io/) — the open standard for skills.
- [`mcp` on PyPI](https://pypi.org/project/mcp/) — the Python SDK the notebook uses.
