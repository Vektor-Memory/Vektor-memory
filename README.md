# VEKTOR Memory
<a href="https://youtu.be/6WROA9cqkqA"><img width="480" height="270" alt="VEKTOR video (opens on YouTube)" src="https://github.com/user-attachments/assets/6c8fb201-fdba-4605-b15d-643ce07eb17d" /></a>

[Watch the video on YouTube](https://youtu.be/6WROA9cqkqA)

AI agents forget everything when a session ends, so each new run spends tokens rebuilding context and repeats work that was already done.

VEKTOR Slipstream is a local-first memory SDK, CLI and MCP server that gives agents memory that lasts between sessions.

- **Memory on your machine.** Stored in SQLite and embedded locally with ONNX, with no embedding API key or cost.
- **Hybrid recall.** BM25 keyword search and vector search, fused with Reciprocal Rank Fusion. Warm recall takes about 4 ms in the app.
- **Memory graph.** Five layers of links between saved memories: semantic, causal, temporal, entity and procedural.
- **Curated writes.** Each new memory is checked against existing ones, then added, updated, deleted or skipped.
- **MCP tools.** 80+ tools for memory, web fetch, SSH with approval and rollback, and an encrypted credential vault.
- **Works where you do.** Node.js API, CLI, Claude Desktop extension, Claude Code, LangChain and OpenAI Agents SDK.

Commercial software with a 7-day free trial. [Download](https://vektormemory.com/downloads) · [Docs](https://vektormemory.com/docs) · [Pricing](https://vektormemory.com/product#pricing) · [Benchmarks](https://vektormemory.com/research)



![Memory graph view showing linked memories](images/memory-graph.png)

## Screenshots

| Memory health | MCP tools |
|---|---|
| ![Memory health dashboard](images/memory-health.png) | ![MCP tool browser](images/mcp-tools.png) |

## LongMemEval, November 2026

All 500 questions, oracle variant, one run.

| Question type | Score |
|---|---|
| Single-session (user) | 95.7% |
| Knowledge updates | 91.7% |
| Single-session (assistant) | 91.1% |
| Temporal reasoning | 91.0% |
| Preference (30 questions) | 86.7% |
| Multi-session counting | 83.8% |
| All | 89.6% |

Answers: GLM-5.3-Flash. Graders: GLM-5.3-Flash and DeepSeek V4.1 Flash, scores averaged. Memories saved with gpt-oss:120b, 30 memories per ordinary question and more for counting and time questions.

Some fixes came from reading earlier misses, so read the score as optimistic. The oracle variant is not comparable with full-variant results. [Setup and limits](https://vektormemory.com/research#benchmark-nov).

## LoCoMo, December 2026

All 1,540 questions (categories 1 to 4), one run, research setup.

| Question type | Score |
|---|---|
| Single-hop | 93.0% |
| Temporal | 89.1% |
| Multi-hop | 74.1% |
| Open-domain | 66.7% |
| All | 87.1% |

Answers: DeepSeek V4.1 Flash. Grader: GLM-5.3-Flash. Memory: local search for up to 150 notes with extra searches written by the model. About 8,300 tokens per answer; median local search 18 ms.

The answering rules were chosen from missed questions in the same set and include steps the app does not use, so read the score as optimistic. [Setup and limits](https://vektormemory.com/research#locomo-2026-12).

## Install

The SDK is distributed from vektormemory.com. The `vektor-slipstream` package on the npm registry is only a directory listing.

**CLI and SDK** (Windows, macOS, Linux; Node.js 22 or later): download the `.tgz` from the [downloads page](https://vektormemory.com/downloads), then install that file. For version 2.0.10:

```bash
npm install -g ./vektor-slipstream-2.0.10.tgz
vektor setup
```

**Windows app** (Windows 10 and 11, no Node.js needed): get the installer from the [downloads page](https://vektormemory.com/downloads). It is not yet code-signed, so SmartScreen may warn you.

**Claude Desktop:** follow the [extension guide](https://vektormemory.com/docs/dxt).

## Quick start

Install the downloaded file in your project (`npm install ./vektor-slipstream-2.0.10.tgz`), then:

```js
const { createMemory } = require('vektor-slipstream');

async function main() {
  const memory = await createMemory({
    agentId: 'my-agent',
    licenceKey: process.env.VEKTOR_LICENCE_KEY,
    dbPath: './memory.db',
  });

  await memory.remember('User prefers TypeScript over JavaScript');

  const results = await memory.recall('coding preferences', 5);
  console.log(results);
}

main().catch(console.error);
```

## Command line

```bash
vektor remember "deadline is Friday" --importance 5
vektor ask "what did we decide about the database?"
vektor chat --provider claude
vektor status
vektor help
```

`ask` and `chat` use a language model: a local one through Ollama, or a cloud provider with your own API key. See the [CLI reference](https://vektormemory.com/docs/cli/).

## MCP setup

To configure Claude Desktop by hand, add this to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "vektor": {
      "command": "npx",
      "args": ["vektor", "mcp"],
      "env": {
        "VEKTOR_LICENCE_KEY": "YOUR-KEY-HERE",
        "VEKTOR_DB_PATH": "C:/Users/you/vektor-memory.db"
      }
    }
  }
}
```

Some clients limit how many tools they accept. Set `VEKTOR_PROFILE=dev` for a smaller tool set.

## What stays local

Your memories, notes, settings and keys are files on your computer, and there is no telemetry or analytics. If you choose a cloud model, the request text and any recalled context are sent to that provider. Licence keys are validated through [Polar](https://polar.sh).

## Performance

| Measure | Result |
|---|---|
| LongMemEval, oracle variant, 500 questions | 89.6% |
| Recall, warm, in the app | about 4 ms |
| Recall, warm, through MCP | about 46 ms |

These are our own measurements. The LongMemEval score is the average of two model judges on a single run, some retrieval fixes were tuned on earlier samples, and it is not comparable with results on the full variant. Recall times exclude the language model's answer. Method and caveats are on the [research page](https://vektormemory.com/research).

## Pricing

| Plan | Per month | Licence keys |
|---|---|---|
| Solo | $9 (first week free) | 1 |
| Team | $35 | 5 |
| Studio | $59 | 10 |
| Enterprise | from $99 | 25 |

Each licence activates on up to 3 machines. Current terms are on the [pricing page](https://vektormemory.com/product#pricing).

## Research

- [MAGMA: Multi-Graph Agentic Memory Architecture](https://arxiv.org/abs/2601.03236)
- [EverMemOS: Self-Organizing Memory OS](https://arxiv.org/abs/2601.02163)
- [HippoRAG](https://arxiv.org/abs/2405.14831)
- [Mem0](https://arxiv.org/abs/2504.19413)
- [LongMemEval](https://arxiv.org/abs/2410.10813)

## Open source tools

These companion tools are Apache 2.0. VEKTOR Slipstream itself is not open source.

- [Vex](https://github.com/Vektor-Memory/Vex): move vector memory between databases
- [Vek-Sync](https://github.com/Vektor-Memory/Vek-Sync): sync MCP server configs across editors
- [Via](https://github.com/Vektor-Memory/Via): shared context and tasks across AI tools
- [Provenance](https://github.com/Vektor-Memory/Provenance): timestamped proof of what your code contained
- [Vörwatch](https://github.com/Vektor-Memory/Vorwatch): server anomaly detection in one bash script

## Links

- [Changelog](https://vektormemory.com/docs/changelog)
- [Security policy](SECURITY.md)
- [Licence](LICENSE)
- Support: hello@vektormemory.com
