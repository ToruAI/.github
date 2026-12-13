# ToruAI

ToruAI is a technology company from Wrocław, Poland, founded by [Tomasz Pijanowski](https://www.linkedin.com/in/tomaszpijanowski). We work with owners of established companies whose data is scattered across several systems, and every project has to help them earn more or spend less.

**Building is cheap now; a well-defined problem is not.**

We do forward deployed engineering (FDE): an engineer assigned to the client's company works on its data, in the software it already uses.

1. **Map the company**: departments, people, software, processes and money.
2. **Put a cost on each problem**, with a source for every number.
3. **Solve one**, usually the most expensive, and leave a working system behind.
4. **Go back to the map** and pick the next one.

## What we work with

| | What it does | Code |
|---|---|---|
| **[offdesk](https://github.com/ToruAI/offdesk)** | Steps 1 and 2: turns interviews, documents and data into a graph of the company and ranks its problems by cost | Open source (Apache-2.0) |
| **Steering Center** | Step 3: one place for the client's data, reports and the tools we build | Private |
| **[TORIS](https://toruai.com/en/toris)** | An agent that answers questions about the client's company from the data in Steering Center | Proprietary |

## Try offdesk

[![offdesk demo: from an interview quote to a problem with a cost and an owner](https://raw.githubusercontent.com/ToruAI/offdesk/main/assets/screenshots/demo-key.gif)](https://github.com/ToruAI/offdesk)

```bash
uvx offdesk demo
```

No API key, no database server. The demo runs on a real public case, the Southwest Airlines meltdown of December 2022.

## Other open-source tools we built

- **[openspec-ui](https://github.com/ToruAI/openspec-ui)**: a live kanban board for OpenSpec changes across all your repos.
- **[toru-claude-agents](https://github.com/ToruAI/toru-claude-agents)**: a Claude Code workflow that won't call work done until your tests, linter and build pass.
- **[megg](https://github.com/ToruAI/megg)**: memory for AI agents, kept as markdown in your repo.

---

[Website](https://toruai.com/en) · [LinkedIn](https://www.linkedin.com/company/toruai) · [toru@toruai.com](mailto:toru@toruai.com)
