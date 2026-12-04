# Agentic Architecture

Notes, comparisons and blog drafts from studying how open-source AI agent systems are built: their memory, orchestration, tools and runtime design.

## Writing

- [Hermes Agent vs OpenClaw: Architecture Comparison](Hermes_Agent_vs_OpenClaw_Architecture_Comparison.md)
- [OpenClaw vs Hermes Agent: Architecture ELI5](OpenClaw_vs_Hermes_Agent_Architecture_ELI5.md)
- [OpenClaw vs Hermes Agent: Blog](OpenClaw_vs_Hermes_Agent_Blog.md)
- [Blog 3](Blog_3.md), [blog 1](<blog 1.txt>), [blog 2](<blog 2.txt>)
- [Cabinet memory architecture](<Cabinet answers/cabinet-memory-architecture.md>)
- [Multica memory architecture](<Multica answers/multica-memory-architecture.md>)
- [Our agent](<Our agent>): memory design and system map for our own agent
- [study-notes](study-notes): architecture guides and framework reports written while reading the source repos below

## Source repos studied

These are git submodules pinned to the exact commit that was studied:

| Folder | Upstream |
|---|---|
| `openclaw` | [openclaw/openclaw](https://github.com/openclaw/openclaw) |
| `hermes-agent` | [nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent) |
| `multica` | [multica-ai/multica](https://github.com/multica-ai/multica) |
| `paperclip` | [paperclipai/paperclip](https://github.com/paperclipai/paperclip) |
| `cabinet` | [hilash/cabinet](https://github.com/hilash/cabinet) |
| `agent_framework_study` | [Dowwie/agent_framework_study](https://github.com/Dowwie/agent_framework_study) |

To fetch them after cloning:

```sh
git submodule update --init --recursive
```
