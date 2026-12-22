---
title: 'Claude Opus 5.6 Pricing: $4.00 Input, $20.00 Output per 1M Tokens'
description: >-
  Anthropic released Claude Opus 5.6 on 2026-12-21. It costs $4.00 per million
  input tokens and $20.00 per million output tokens, with a 1M-token context
  window.
date: '2026-12-22'
kind: flash
modelId: anthropic/claude-opus-5-6
---
Anthropic released Claude Opus 5.6 on 2026-12-21. It costs $4.00 per million input tokens and $20.00 per million output tokens, with a 1M-token context window.

That makes it cheaper than [GPT-6.3 Astra](/models/openai/gpt-6.3-astra) on a blended basis: $8.00 vs $16.00 per million tokens.

## What changed

|  | Input / 1M | Output / 1M | Context |
| --- | --- | --- | --- |
| Launch | $4.00 | $20.00 | 1M |

## What it costs in practice

Monthly cost at list price (base tier):

| Workload | Tokens in / out | Claude Opus 5.6 | Gemini 4 Carbon | Kimi K3.1 Pro Highspeed | Gemini 4 Neon |
| --- | --- | --- | --- | --- | --- |
| Chatbot | 10M / 2M | $80.00 | $80.00 | $80.00 | $60.00 |
| RAG app | 50M / 5M | $300 | $300 | $300 | $225 |
| Coding agent | 20M / 10M | $280 | $280 | $280 | $210 |

## How it compares

| Model | Input / 1M | Output / 1M | Context | vs Claude Opus 5.6 |
| --- | --- | --- | --- | --- |
| [Gemini 4 Carbon](/models/google/gemini-4-carbon) | $4.00 | $20.00 | 1.05M | 0% |
| [Kimi K3.1 Pro Highspeed](/models/moonshotai/kimi-k3.1-pro-highspeed) · [compare](/compare/claude-opus-5-6-vs-kimi-k3.1-pro-highspeed) | $4.00 | $20.00 | 1.05M | 0% |
| [Gemini 4 Neon](/models/google/gemini-4-neon) · [compare](/compare/claude-opus-5-6-vs-gemini-4-neon) | $3.00 | $15.00 | 1.05M | −25% |

## Who should care

- Teams building agents and tool-using workflows.
- Products that read screenshots, documents or photos.
- Workloads that need step-by-step reasoning.

[Full Claude Opus 5.6 pricing, history and cost calculator](/models/anthropic/claude-opus-5-6)
