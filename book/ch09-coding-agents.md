# 9. Coding Agents and Multi-Agent Systems

```{raw} html
<p class="wk-lede">Coding agents went from finishing your line to fixing a failing test while you watch. Learn how one works inside: the loop, the tools, the sandbox around it, and the skills and MCP servers that extend it. Then learn when a team of agents beats one, and how to work with one well.</p>
<a class="wk-colab" href="https://colab.research.google.com/github/ashcastelinocs124/msba-ai-workshop/blob/main/notebooks/ch09-coding-agents.ipynb" target="_blank">▶ Open in Colab</a>
```

```{raw} html
:file: widgets/goal-map.html
```

On Monday morning the memo pipeline's tests fail. Deere's revenue growth prints as 6.0%; the records say 6.4%. Someone changed one line in the function that computes growth, and no memo can go out until it is fixed. Tom Okafor doesn't open the file himself. He gives the failing test to a coding agent, and Priya reviews the change it proposes before anything ships.

Chapter 1's agent could only read: it looked up figures and wrote a memo. A coding agent changes things. It edits files and runs commands on a real computer, so the questions are new ones. How does it find the bug? What stops it from doing harm? How does it learn the firm's way of working? And when is one agent not enough?

- **[9.1 What a Coding Agent Is](ch09-what-is-a-coding-agent.md).** Agent = model + tools + loop + goal. How coding help climbed from autocomplete to agents that finish whole tasks, why code suits agents so well, and the three terminal agents the session compared: Claude Code, OpenCode and Pi.
- **[9.2 How a Coding Agent Works](ch09-how-coding-agents-work.md).** The four-step loop, run on Monday's bug: tools, the file system as the agent's desk, AGENTS.md, a context window that fills up, and the sandbox that blocks a planted instruction.
- **[9.3 Skills and MCP](ch09-skills-and-mcp.md).** Four ways to extend an agent. A skill teaches it how to do a job; an MCP server lets it reach a system. Both cost context, and both can be misused.
- **[9.4 Multi-Agent Systems](ch09-multi-agent-systems.md).** Three patterns, how today's coding agents run teams, and the token bill. A second agent catches a wrong figure the first one wrote.
- **[9.5 Benchmarks and Choosing a Coding Agent](ch09-choosing-a-coding-agent.md).** For reference: how coding agents are scored, why the scores need care, and how to pick one by the way you work.
- **[9.6 Working With a Coding Agent](ch09-working-with-coding-agents.md).** Your job shifts from typing code to specifying and reviewing it: spec-driven development, the Superpowers skills, and six habits.
- **[9.7 Build the Research Agent](ch09-build-the-research-agent.md).** The session's live demo, step by step: install OpenCode, connect it to Lumen with a sign-in link, add skills and an MCP server, then describe the agent and answer the questions until it is designed and built.

The cells run on a scripted mock model against a small copy of the firm's memo code held in your browser tab. The tests really run, and nothing touches your computer or the network. One Colab notebook covers 9.2 to 9.4 against a real model on Lumen.

Markets and AI, once planned for this session, is now [chapter 10](ch10-markets-and-ai.md), to do on your own time.

(ch09-lecture)=
## Watch and read along

The session 9 recording is below, with both decks linked under it. For more on the loop, the harness and the sandbox (9.1 and 9.2), the instructor's earlier video [*Intro to Coding Agents*](https://youtu.be/D5-rEqr8ogk) goes with the second deck.

```{raw} html
<figure class="wk-intro-video">
  <iframe src="https://www.youtube.com/embed/6pdjKFzR_zE?start=245" title="Session 9 · Coding Agents and Multi-Agent Systems" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
  <figcaption>Session 9 · Coding Agents and Multi-Agent Systems · <a href="https://youtu.be/6pdjKFzR_zE?t=245">Open on YouTube</a> · <a href="https://github.com/ashcastelinocs124/Workshop-Slides/blob/main/AI/education/quantitative-analyst-course/workshop-9-coding-agents-multi-agent-systems.pdf">Session 9 slides (PDF)</a> · <a href="https://github.com/ashcastelinocs124/Workshop-Slides/blob/main/AI/education/personal-education/coding-agents-how-they-work.pdf">Coding Agents: How They Work slides (PDF)</a></figcaption>
</figure>
```
