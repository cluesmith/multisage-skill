# Multisage Skill for Claude Code

Query [Multisage](https://multisage.ai) — a multi-AI consultation platform — directly from Claude Code. Ask a question and get answers from Claude, GPT, and Gemini, synthesized into a single expert response.

## Install

```bash
# Install the Multisage CLI
npm install -g multisage

# Set your API key
export MULTISAGE_API_KEY="msk_your_key_here"
```

Get an API key at [multisage.ai/settings](https://multisage.ai/settings).

### As a Claude Code Plugin

```bash
claude plugin install https://github.com/cluesmith/multisage-skill
```

### Manual Install

Copy `skills/multisage/` to `~/.claude/skills/multisage/`.

## Usage

In Claude Code, just say:

- "Ask multisage about the tradeoffs between REST and GraphQL"
- "Multisage this: what's the best approach to rate limiting?"
- "/multisage What are experts saying about WebAssembly adoption?"

## Modes

- **Standard** (1 credit) — Quick 3-AI consultation, 30-90 seconds
- **Deep Research** (5 credits) — Parallel deep research from all 3 providers, 5-25 minutes

## License

MIT
