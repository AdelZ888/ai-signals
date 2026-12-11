---
title: 'GPT-6.3 Astra: $16 Blended vs. Claude Fable 5.1 at $20'
description: >-
  OpenAI released GPT-6.3 Astra on 2026-12-11. It costs $8.00 per million input
  tokens and $40.00 per million output tokens, with a 1.05M-token context
  window.
date: '2026-12-11'
kind: flash
modelId: openai/gpt-6.3-astra
---
OpenAI released [GPT-6.3 Astra](/models/openai/gpt-6.3-astra) on December 11, 2026, with input pricing of $8 and output pricing of $40 per million tokens, and a listed blended price of $16. That blended price is 20% below Claude Fable 5.1’s $20, but it matches Claude Fable 5.2. The new model supports reasoning, tool calling, and vision, with a context window of 1,050,000 tokens and a maximum output of 128,000 tokens.

## What changed

GPT-6.3 Astra is a new model release, rather than a price update to an existing model. It is not an open-weights model.

Its context window is larger than the 1,000,000-token windows listed for the Claude Fable competitors in this comparison. Its maximum output, however, matches their 128,000-token limit. All of the listed competitors also support reasoning, tool calling, and vision, and none has open weights.

The pricing distinction depends on which Claude version developers are considering. Astra’s input, output, and blended prices match Claude Fable 5.2, released on November 9, 2026. Against Claude Fable 5 and Claude Fable 5.1, Astra has lower listed prices across input, output, and blended pricing.

## What it costs in practice

The following scenarios show monthly costs at base-tier list prices. Input and output volumes are in millions of tokens per month.

| Scenario | Input tokens (millions/month) | Output tokens (millions/month) | GPT-6.3 Astra | Claude Fable 5.2 | Claude Fable 5 | Claude Fable 5.1 |
|---|---:|---:|---:|---:|---:|---:|
| Chatbot | 10 | 2 | $160 | $160 | $200 | $200 |
| RAG app | 50 | 5 | $600 | $600 | $750 | $750 |
| Coding agent | 20 | 10 | $560 | $560 | $700 | $700 |

Astra and Claude Fable 5.2 have identical costs in every listed scenario. Claude Fable 5 and Claude Fable 5.1 also match each other, at higher monthly costs.

The RAG app scenario has the largest input volume in the supplied examples, while the coding agent has the largest output volume. Those different usage profiles produce different monthly bills, so the separate input and output rates remain relevant alongside the listed blended price.

## How it compares

Prices below are per million tokens. Context and maximum output figures are token counts.

| Competitor | Input | Output | Blended | Context | Max output | Comparison |
|---|---:|---:|---:|---:|---:|---|
| [Claude Fable 5.2](/models/anthropic/claude-fable-5-2) | $8 | $40 | $16 | 1,000,000 | 128,000 | [compare](/compare/claude-fable-5-2-vs-gpt-6.3-astra) |
| [Claude Fable 5](/models/anthropic/claude-fable-5) | $10 | $50 | $20 | 1,000,000 | 128,000 | — |
| [Claude Fable 5.1](/models/anthropic/claude-fable-5-1) | $10 | $50 | $20 | 1,000,000 | 128,000 | [compare](/compare/claude-fable-5-1-vs-gpt-6.3-astra) |

The $16-versus-$20 comparison applies to Claude Fable 5 and Claude Fable 5.1, not Claude Fable 5.2. Astra is not identified as the cheapest model in its class. The supplied specifications and prices do not establish a quality or benchmark advantage.

## Who should care

Developers budgeting chatbot, RAG, or coding-agent workloads have concrete monthly examples for comparing Astra with the listed Claude models. Teams using Claude Fable 5 or Claude Fable 5.1 will find lower list-price costs in those examples; teams comparing Astra with Claude Fable 5.2 will find price parity.

For applications that require reasoning, tool calling, or vision, Astra includes those capabilities. Its larger listed context window is another specification to consider, while its output limit matches the competitors shown here. Developers requiring open weights should note that Astra does not provide them.
