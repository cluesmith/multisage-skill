---
name: multisage
description: Query Multisage for multi-expert AI answers from Claude, GPT, and Gemini. Use this skill whenever the user wants multiple AI perspectives on a question, says "ask multisage", "multisage this", "get expert opinions", wants a multi-AI consultation, or needs a well-rounded answer that considers different viewpoints. Also use for deep research queries that need comprehensive analysis from multiple AI providers in parallel.
user-invocable: true
context: fork
allowed-tools: Bash, Read
---

# Multisage Skill

Query the Multisage API for multi-expert AI answers. Multisage sends your question to Claude, GPT, and Gemini simultaneously, then synthesizes their responses into a single, well-rounded answer — highlighting where they agree, disagree, and what unique insights each provides.

## Prerequisites

The `multisage` CLI must be installed globally:

```bash
npm install -g multisage
```

An API key is required. Get one at https://multisage.ai/settings (under "API Keys"). Set it as an environment variable — this is more secure than passing it on the command line:

```bash
export MULTISAGE_API_KEY="msk_your_key_here"
```

If the env var isn't set, check if the user has it in a `.env` file or project config.

## Standard Query

For most questions, run a standard query. This consults all three AI providers and returns a synthesized answer with stage breakdown:

```bash
multisage -q "your question here"
```

The `-q` flag suppresses the interactive spinner — always use it when running from Claude since the spinner doesn't render well in tool output.

The default output shows each stage: quick answer, expert synthesis, and debate (if the experts disagree). This costs 1 credit.

## Deep Research

For questions that need thorough, in-depth analysis — research topics, complex technical questions, literature reviews — use deep research mode. This launches 3 parallel deep research sessions (one per provider) and synthesizes the results:

```bash
multisage -q --deep-research "your question here"
```

Deep research costs 5 credits and takes 5-25 minutes. The CLI streams progress updates as each provider completes. You can detach with Ctrl+C and check results later.

## Output Options

| Flag | What it does |
|------|-------------|
| `-q` | Suppress spinner (always use from Claude) |
| `-f, --full` | Show everything: quick answer, individual expert responses, synthesis, debate |
| `--final-only` | Show only the final synthesized answer (skip stages) |
| `-j, --json` | Output as structured JSON |
| `--stream` / `--no-stream` | Force streaming on/off (default: auto-detect TTY) |
| `--deep-research` | Use deep research mode (5 credits, 5-25 min) |

Combine flags as needed. For example, `-f -q` gives full output without a spinner. `-j` gives structured JSON (useful if you need to parse the response programmatically).

## Managing Deep Research

Deep research runs asynchronously. If you start one and need to check on it later:

```bash
# Check if results are ready
multisage results <threadId>

# Cancel an in-progress query
multisage cancel <threadId>
```

The `threadId` is printed when you start a deep research query.

## When to Use Which Mode

- **Standard** (`multisage -q "..."`) — Good for most questions. Quick (30-90 seconds), costs 1 credit. Best for factual questions, advice, comparisons, code help.
- **Deep Research** (`multisage -q --deep-research "..."`) — For when you need thorough analysis. Each provider does its own deep research with web search, then results are cross-referenced and synthesized. Best for research topics, technical deep-dives, market analysis, literature reviews.

## Typical Usage from Claude

```bash
# Standard query with full output
multisage -q -f "What are the tradeoffs between SQLite and PostgreSQL for a hobby project?"

# Deep research
multisage -q --deep-research "What are the latest advances in protein folding prediction?"

# JSON output for parsing
result=$(multisage -q -j "Is Rust or Go better for CLI tools?")
echo "$result" | jq '.answer'
```

## Response Structure

The API returns:
- `answer` — Final synthesized answer
- `experts` — List of expert names (or full details with `-f`)
- `creditsUsed` — Credits consumed (1 for standard, 5 for deep research)
- `stages.quickAnswer` — Initial quick answer before expert consultation
- `stages.synthesis` — Synthesized answer incorporating all expert perspectives
- `stages.debate` — Debate section highlighting disagreements (null if experts agree)

## Limits and Errors

- Questions are truncated to 1000 characters
- 5-minute timeout for standard queries
- API keys must start with `msk_`
- Rate limit: 10 requests/minute, 3 concurrent

| Status | Meaning |
|--------|---------|
| 401 | Invalid or missing API key |
| 402 | Insufficient credits — purchase at https://multisage.ai/pricing |
| 429 | Rate limited or too many concurrent requests (check Retry-After header) |
| 500 | Server error — try again |
