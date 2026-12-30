# agent-spectrum

Agent framework, harness, harness framework: where does one stop and the next begin? This repo builds
the **same agent** four times, with the **same model** and the **same business tools**, at four points on
the build spectrum, and measures what changes: code, what the model sees, tokens, cost, and control.

```
more control, more work                              more done for you, less control
──────────────────────────────────────────────────────────────────────────────────►
from scratch  →  parts library  →  agent framework  →  harness framework  →  finished harness
(plain code)     p1: LangChain     p2: LangGraph       p3: Deep Agents        p4: OpenCode
                 we write the      we draw the loop;   loop given; we hand    we only configure
                 loop              runtime runs it     over our tools         (config + MCP server)
```

The question that places each one: **who owns the loop?**

**Read the write-up:** [Who Owns the Loop? Building the Same AI Agent Four Ways](https://drbrahman.com/who-owns-the-loop-building-the-same-ai-agent-four-ways/)

## The task

Audit 12 sales orders (`workspace/orders.csv`) against a discount policy (`workspace/discount_policy.md`).
Non-USD orders must be converted with the `get_exchange_rate` tool before applying the 10,000 USD
threshold, and the answer is returned through a `submit_answer` tool, so it arrives as structured
tool-call arguments with no text parsing. The answer key is computed in code (`spectrum/common.py`),
outside the folder the agents can read.

## Results

From one run of `experiments.ipynb` (5 trials per point, Claude Haiku 5.5, versions in `requirements.txt`):

| | p1 LangChain | p2 LangGraph | p3 Deep Agents | p4 OpenCode |
|---|---|---|---|---|
| Lines of agent code | 46 | 53 | 21 | 30 |
| Tools offered to the model | 4 | 4 | 10 | n/a |
| Input tokens per run | 6,659 | 6,721 | 20,607 | 56,066 |
| Share read from cache | 0% | 0% | 91% | 74% |
| Cost per 1,000 runs | $1.33 | $1.37 | $1.03 | $2.60 |
| Correct | 5/5 | 5/5 | 5/5 | 5/5 |
| Can stop right after `submit_answer` | yes (`if`) | yes (edge) | yes (`return_direct`) | no |

What stood out:
- **Code shrinks, then grows.** A finished harness runs in another process, so your tools have to cross
  that boundary (here, an MCP server).
- **p2 sends exactly the same request as p1.** LangGraph changes how the loop runs, not what the model sees.
- **Caching beats size.** p3 reads 3× p1's tokens and costs less, because Deep Agents turns on prompt caching.
- **Control changes kind:** code (p1), structure (p2), options the vendor anticipated (p3), and requests
  the loop can't honour (p4).

This is one small task: every run was correct, so it says nothing about which point is more reliable.
Costs are illustrative and depend on model and library versions.

## Layout

| Path | What it is |
|---|---|
| `workspace/` | The only files the agents can see |
| `spectrum/common.py` | Task prompt, business tools, answer key, `Result` shape (shared by all points) |
| `spectrum/file_tools.py` | File tools p1/p2 must write themselves (p3/p4 have built-in ones) |
| `spectrum/p1_parts.py` | LangChain integrations + a hand-written ReAct loop |
| `spectrum/p2_framework.py` | The same loop as a LangGraph graph, with checkpoints and interrupts |
| `spectrum/p3_harness_fw.py` | `create_deep_agent` with our two tools and a read-only filesystem |
| `spectrum/p4_harness.py` + `mcp_server.py` | OpenCode config + an MCP server for our tools |
| `spectrum/compare.py` | Runs N trials per point; saves runs to `runs/` (git-ignored) |
| `spectrum/inspect_request.py` | Captures the exact first request p1–p3 send, without calling the model |
| `experiments.ipynb` | Six experiments: code size, what the model sees, cost, reliability, runtime, control |
| `tests/` | Offline tests with a scripted fake model (no API calls) |

## Setup and running

Requires Python 3.11+ (tested on 3.12) and, for p4, Node.js.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
npm install -g opencode-ai@1.19.6     # p4 only
cp .env.example .env                  # then add your ANTHROPIC_API_KEY

python -m pytest -q                   # free, offline
python -m spectrum.p1_parts           # one run of one point (p1_parts, p2_framework, p3_harness_fw, p4_harness)
python -m spectrum.compare --trials 5 # all points, N runs each
```

Then run `experiments.ipynb` from top to bottom. With `TRIALS = 5` the whole notebook costs roughly
$0.10–0.20 on Claude Haiku 5.5.

## Gotchas found while building

- `opencode run` waits forever when stdin isn't a terminal: run it with stdin closed (`< /dev/null`).
- OpenCode 1.x rejects the V2 config shape shown in its current docs (`permissions` list, `mcp.servers`).
  Use V1: a `permission` map and `mcp.<name>`.
- `opencode run --auto` approves every permission that isn't explicitly denied, so p4 sets `deny` for
  everything it must not do.
- p4 runs in a temporary copy of the workspace outside the repo, so OpenCode doesn't pick up a surrounding
  repo's `AGENTS.md` or `CLAUDE.md` files as extra context.

## License

MIT
