# 9.7 Build the Research Agent

```{raw} html
<p class="wk-lede">The session ended by building the agent this book has been working toward since chapter 1: a finance research agent, with a coding agent doing the typing. This page is that build, step by step. Install OpenCode, connect it to Lumen with a sign-in link, add skills and an MCP server, then describe the agent and answer questions until a design is approved and built. Each step links to the moment it happens in <a href="ch09-coding-agents.html#ch09-lecture">the session 9 recording</a>. Set aside an hour; most of it is the agent working.</p>
```

```{admonition} Learning objectives
:class: note
- Install a coding agent and connect it to a model service with a sign-in link instead of a pasted key.
- Add a skills library, a set of skills and an MCP server to a coding agent, and check that each one is connected.
- Describe an agent's architecture well enough for a coding agent to build it.
- Answer a spec-driven interview, and say which answers change the cost, the safety or the quality of what gets built.
- Keep an API key out of the conversation and out of the code.
```

## 9.7.1 What you'll build

The architecture, as the instructor drew it ([70:00](https://youtu.be/6pdjKFzR_zE?t=4200) and [85:00](https://youtu.be/6pdjKFzR_zE?t=5100) in the recording):

1. You type a research question into a web page.
2. A **lead agent**, running on a large model, decides what research the question needs and hands the parts to **subagents**, at most five of them.
3. Each subagent runs on a smaller, cheaper model. It follows a **finance skill** for how an analyst does that kind of work, and calls a data source for the figures.
4. The lead agent combines what comes back into one answer.
5. Every exchange is saved to a **memory file**, in Markdown, on your own computer, and read back as context the next time you ask.

Every part is something this book has already covered:

| Part | What it does | Where you met it |
|---|---|---|
| Lead agent, large model | Plans the research and writes the answer | Orchestrator and workers, section 9.4.2 |
| Up to five subagents, small models | Each researches one part, in its own context window | Sections 9.4.2 and 9.4.3, and the token bill |
| Finance skills | Tell a subagent how an analyst does the job | Skills, section 9.3.2 |
| MCP server | Reaches data outside the agent | Section 9.3.3 |
| Memory file | Remembers earlier conversations | Long-term memory, section 3.3 |
| Lumen | Supplies both models | The Colab notebooks, since chapter 1 |

You'll need a laptop (Mac, Windows or Linux), your university account for Lumen, and Node.js for one install command (`node --version` in a terminal tells you whether you have it). Lumen is the university's service, so there is no bill; your account has a budget of coins that refills over time, shown on your Lumen Profile page.

## 9.7.2 Set up the tools

The terminal is where all of this happens: Terminal on a Mac, PowerShell or Windows Terminal on Windows. Each step ends with a check, so you know it worked before you go on.

### Step 1 · Install OpenCode

Watch: [42:30](https://youtu.be/6pdjKFzR_zE?t=2550). Paste one of these into the terminal and press Enter:

```bash
curl -fsSL https://opencode.ai/v2/install | bash   # macOS and Linux
npm i -g @opencode/cli@latest                       # any computer with Node.js, Windows included
```

Then make a folder for the project and open OpenCode in it:

```bash
mkdir research-agent
cd research-agent
opencode
```

**Check:** OpenCode's screen opens. If the terminal says `command not found`, close it and open a new one: the installer added OpenCode to a list of places the old window hasn't read yet. If that doesn't fix it, paste the error into a chatbot, as the instructor suggested in the session, and follow its answer.

### Step 2 · Connect OpenCode to Lumen with the sign-in link

Watch: [52:30](https://youtu.be/6pdjKFzR_zE?t=3150). This is the line the session copied from Lumen's Connect page. Quit OpenCode (`/exit`), then paste it into the terminal on a Mac or Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/ncsa/lumen/main/lumen.sh | bash -s -- --server https://lumen.ncsa.illinois.edu
```

It runs Lumen's sign-in script, `lumen.sh`, which does four things:

1. It prints a one-time code and opens Lumen's approval page in your browser.
2. You sign in with your university account, check what is being requested, choose how long the key stays valid, and approve.
3. The script receives a new API key, once. It saves the key in a file only you can read (`~/.config/lumen/keys.json`) and in your terminal's settings, as `LUMEN_API_KEY` and `LUMEN_BASE_URL`.
4. It adds Lumen to OpenCode's settings, with every model your account can use.

You never see the key, and that is the point. A key you never copy is a key you can't paste into the wrong window.

Three things can go differently:

- **It stops with `jq is required`.** The script needs a small tool called jq; students hit this at [58:30](https://youtu.be/6pdjKFzR_zE?t=3510). On a Mac, install it with `brew install jq`, then run the line again.
- **You start OpenCode from somewhere that doesn't read your terminal's settings,** such as the desktop app. Add `--embed-key` to the end of the line. It writes the key itself into OpenCode's settings file, in plain text, so keep that file out of anything you share or commit.
- **The key expired, or you want a new one.** Run the line again with `--relogin` at the end.

On Windows, the script doesn't run as is. Log in to Lumen, open **Connect your tools** from the Models page, and download the ready-made OpenCode configuration it generates. Then make a key on your Profile page and store it with `setx LUMEN_API_KEY "sk_…"` (it applies to terminals you open afterwards).

**Acknowledge your models.** Watch: [83:30](https://youtu.be/6pdjKFzR_zE?t=5010). Some Lumen models work only after you accept their notice once, on Lumen's website: open the model from the Models page and acknowledge it. Until then the model isn't listed, and calls to it are refused. A student's DeepSeek model was missing in the session for exactly this reason. After acknowledging, run the sign-in line again so OpenCode's model list catches up (no new sign-in is needed), and restart OpenCode.

**Check:** run `opencode`, then `/models`. Lumen's models are in the list. Pick one; the instructor used DeepSeek V4 Flash, and the Colab notebooks use `glm-5.3-flash`. A stronger model asks better questions in section 9.7.4.

### Step 3 · Add Superpowers

Watch: [62:30](https://youtu.be/6pdjKFzR_zE?t=3750). Superpowers (section 9.6.3) is the skills library that makes the agent design before it builds. Paste this into OpenCode, not the terminal:

```text
Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.opencode/INSTALL.md
```

The agent reads the instructions and adds one line to OpenCode's settings. It needs OpenCode 2.0.4 or later, which step 1 installs.

**Check:** restart OpenCode and ask `Tell me about your superpowers`. It should describe brainstorming, writing plans and the rest.

This is a coding agent installing software because you asked it to. Section 9.3.4's rule applies: install skills only from sources you trust. Superpowers is open source and widely used, which is why the session picked it.

### Step 4 · Add the finance skills

Watch: [73:30](https://youtu.be/6pdjKFzR_zE?t=4410). In the terminal, inside the `research-agent` folder:

```bash
npx skills add himself65/finance-skills -a opencode
```

It may ask which skills to install. The ones this agent leans on are `yfinance-data` (prices, financial statements and earnings from Yahoo Finance), `earnings-recap`, `earnings-preview` and `company-valuation`. They land in `.agents/skills/` inside the folder, where OpenCode looks for them.

**Check:** restart OpenCode so it reads the new skills, and ask `Which finance skills can you use?`

Yahoo Finance is an unofficial source. Its figures are fine for practice; a memo for Priya still gets checked against the company's filing.

### Step 5 · Add the OpenFinance MCP server

Watch: [77:30](https://youtu.be/6pdjKFzR_zE?t=4650). OpenFinance's server is hosted, so there is nothing to install, only an address. In the terminal, inside the folder:

```bash
opencode mcp add openfinance --url https://api.openfinance.sh/mcp
opencode mcp list
```

The list will say the server needs authentication. Open OpenCode, run `/mcps`, select `openfinance` and sign in in the browser; the session did this with a name and an email address. (The session got there another way, by pasting OpenFinance's own setup instruction into OpenCode. Either works.)

**Check:** `opencode mcp list` shows `openfinance` as connected.

```{admonition} What OpenFinance reads
:class: warning
OpenFinance exists to connect bank accounts, through Plaid, MX or Mastercard, so an agent can read balances and transactions. That is your personal financial data in front of an agent and a model provider. Connect a test account, or none. For the questions this agent answers, such as NVIDIA's last three quarters, the figures come through the finance skills; OpenFinance adds a person's own accounts.
```

**Optional: Context7.** The slides also list Context7, an MCP server that gives the agent current documentation for the libraries it writes code against, so it doesn't write from stale memory. The session ran out of time before adding it. It goes in the same way:

```bash
opencode mcp add context7 --url https://mcp.context7.com/mcp
```

**Check, all five steps** (as at [81:00](https://youtu.be/6pdjKFzR_zE?t=4860)): OpenCode runs, Lumen's models are under `/models`, Superpowers answers, the finance skills are listed, and `/mcps` shows OpenFinance connected.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="b"
     data-ok="Correct. The key goes from Lumen straight into files only you can read. It never passes through your clipboard or a chat, where it could be pasted somewhere it shouldn't be."
     data-no="Think about where a key you copy by hand can end up.">
  <p class="q">Why does the session connect OpenCode to Lumen with the sign-in link, rather than by copying a key from the Profile page into OpenCode's settings?</p>
  <label><input type="radio" name="q0" value="a"> The sign-in link gives access to more models</label>
  <label><input type="radio" name="q0" value="b"> The key never passes through your hands, so it can't be pasted into the wrong place</label>
  <label><input type="radio" name="q0" value="c"> Keys from the sign-in link never expire</label>
  <label><input type="radio" name="q0" value="d"> OpenCode can't read a key from its settings</label>
  <div class="fb"></div>
</div>
```

## 9.7.3 Describe the agent

Watch: [85:30](https://youtu.be/6pdjKFzR_zE?t=5130). In OpenCode, run `/new` for a clean session, so nothing from the setup fills the context window. Then describe what you want, in plain English. The session's prompt, lightly tidied:

```text
I want to build a finance research agent web application that can talk with me,
send out subagents depending on the question, and remember our conversations
locally. The subagents can use the finance MCP server and skills when needed.
```

It is four lines and no code. It names what to build (a web application), its shape (a lead agent that sends out subagents), its memory (kept locally) and its tools (the server and skills from steps 4 and 5). Everything it leaves out is what the next part asks about.

## 9.7.4 Answer the brainstorming questions

Watch: [86:30](https://youtu.be/6pdjKFzR_zE?t=5190). The brainstorming skill loads on its own and starts asking, one question at a time, usually with lettered options. Your model will word its questions differently. These are the ones the session got, and the answers the instructor gave:

| It asked | The session's answer | What the answer decides |
|---|---|---|
| What runs the lead agent and the subagents? | A self-contained back end with a web page | You get a page to type into, not a terminal |
| Which agent is the brain? | The lead agent, on a large model; the subagents on small ones | The large model plans; cheaper models do the many lookups (section 9.4.3's token bill) |
| What should it be built with? | Python, with FastAPI | The language and the web framework |
| How many subagents may it send out at once? | At most five | A hard cap on cost. Without one, a broad question can send out far more and "mess up", in the instructor's words |
| Should it use GitHub? | Optional | A repository is your undo button (habit 4 in section 9.6.4) |
| How closely should subagents follow your finance skills? | As a high-level workflow, not word for word | Room to adapt to each question, at the price of less consistent answers |
| Is there a cost ceiling? | None, for a class demo | Set one for anything real: five subagents per question add up |

**The mockups.** Watch: [90:30](https://youtu.be/6pdjKFzR_zE?t=5430). When a picture beats words, the skill opens a browser tab with a mockup. The session's showed the question "Break down NVIDIA's last three quarters" sending out subagents, each named for a skill, with a notes panel for the memory. The mockup doesn't work yet; it is there to approve or change. The instructor asked for a better-looking design, got three options, and answered "I like the third one." Changing a picture costs nothing, and changing a built page costs a rebuild, so ask for changes here.

**The design review.** Watch: [95:00](https://youtu.be/6pdjKFzR_zE?t=5700). When you approve the design, the skill writes it up as a design document and sends fresh subagents to check it before you sign off. In the session, one of them asked a question that justifies the whole step: can the MCP server run outside OpenCode? The finished app is its own program. The server and skills you connected in steps 4 and 5 belong to OpenCode, the agent that builds the app. The app needs its own connection to each server, and its own copy of what the skills say. A design that doesn't say so produces an app that works only inside the tool that built it.

**Checkpoint.**

```{raw} html
<div class="quiz" data-answer="c"
     data-ok="Correct. OpenCode's connections belong to OpenCode. The app it builds runs on its own, so it needs its own."
     data-no="Which program will be running when a user types a question into the finished web page?">
  <p class="q">The design review asked whether the MCP server can run outside OpenCode. Why does that matter?</p>
  <label><input type="radio" name="q1" value="a"> OpenCode charges for each MCP call</label>
  <label><input type="radio" name="q1" value="b"> MCP servers work only in the terminal</label>
  <label><input type="radio" name="q1" value="c"> The finished app is a separate program; the servers and skills connected to OpenCode don't come with it</label>
  <label><input type="radio" name="q1" value="d"> The subagents can't read skills</label>
  <div class="fb"></div>
</div>
```

## 9.7.5 Give the app its own key

Watch: [96:30](https://youtu.be/6pdjKFzR_zE?t=5790). The app calls Lumen itself, so it needs a key. In the session the instructor made one on Lumen's Profile page (API Keys, then create; the key is shown only once) and pasted it into the chat with OpenCode, saying "technically you should not do this". Don't. Everything you type goes to the model provider and stays in the session's history.

Tell the agent where the key will be, not what it is:

```text
The app reads the Lumen key from the LUMEN_API_KEY environment variable.
Never write a key into the code, or into any file that gets committed.
```

The sign-in link already set `LUMEN_API_KEY` in your terminal in step 2, so the app can use that key as it is. To give the app a key of its own, with its own usage count, make one on your Profile page and set it in the terminal you run the app from. Either way, the models the app calls must be acknowledged, as in step 2, or Lumen refuses them. This is habit 6 from section 9.6.4: no real secrets where an agent can read them.

## 9.7.6 Plan, build and check

Watch: [99:30](https://youtu.be/6pdjKFzR_zE?t=5970). Once the design is approved, the writing-plans skill breaks it into small tasks, each with its files, its code and a check. Then it asks how to build:

| Choice | How it works | Trade-off |
|---|---|---|
| Subagent-driven | A fresh subagent for each task, with a review after each one | Most thorough; slowest, and the most tokens |
| Inline | The agent builds every task itself, with one review of the whole at the end | Cheapest and fastest; fewer checks along the way |

The session chose inline, to finish sooner on a small model ([101:30](https://youtu.be/6pdjKFzR_zE?t=6090)). For something you will rely on, the subagent-driven route is the one that catches mistakes task by task.

Then it works. For each task it writes a test, watches it fail, writes the code and watches it pass. This is the slow part, and the session's build was still running when the session ended.

When it says it is done, ask it how to start the app, open the page, and test it with a question you can check, such as "Compare Deere's and Caterpillar's revenue growth last quarter". Then check four things:

- **The figures.** Compare one with the company's filing. A confident number is not a correct one.
- **The cap.** Count the subagents it sent out. There should be five at most.
- **The memory.** Close the app, start it again and ask a follow-up. Does it use what it saved?
- **The key.** Search the code for one: `grep -rn "sk_" .` in the folder should find nothing. This is habit 5, reading what it built.

## 9.7.7 Stop and pick up later

Watch: [105:30](https://youtu.be/6pdjKFzR_zE?t=6330). A build can outlast your hour. Before you stop, ask the agent to commit its work, so it is saved in the folder's history. Then `/exit`. Next time, open the terminal in the `research-agent` folder, run `opencode`, and run `/sessions` (or press Ctrl+X, then L) to return to the session. The conversation, the approved design and the plan are all still there. If you acknowledged new models on Lumen in the meantime, run the sign-in line from step 2 first, so OpenCode sees them.

## 9.7.8 Exercise

1. Ask your agent chapter 1's question: compare Deere's and Caterpillar's revenue growth last quarter. How many subagents did it send out, and do its figures match the filings?
2. Ask the same question in a new session the next day. Does the memory file change the answer, or only the wording?
3. Change the cap from five subagents to two in the design document, not the code, and have the agent rebuild that part. What changes on your Lumen Usage page for the same question?

## Further reading

- Lumen, [*Connect Your Tools*](https://lumen.ncsa.illinois.edu/help/connect): the sign-in script, `--embed-key`, and acknowledging models.
- OpenCode docs: [*TUI*](https://opencode.ai/docs/tui/) (commands and sessions), [*MCP servers*](https://opencode.ai/docs/mcp-servers/) and [*Skills*](https://opencode.ai/docs/skills/).
- [Superpowers](https://github.com/obra/superpowers), including its OpenCode install and the brainstorming and writing-plans skills.
- [Finance Skills](https://github.com/himself65/finance-skills), the skills installed in step 4.
- [OpenFinance](https://openfinance.sh/) and [Context7](https://github.com/upstash/context7), the two MCP servers on the slides.
