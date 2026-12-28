---
title: 'Kimi K3.2 Flash: $0.525 Blended vs. Gemini Helium at $3'
description: >-
  Moonshot AI released Kimi K3.2 Flash on 2026-12-22. It costs $0.30 per million
  input tokens and $1.20 per million output tokens, with a 1.05M-token context
  w…
date: '2026-12-28'
kind: flash
modelId: moonshotai/kimi-k3.2-flash
---
Moonshot AI’s [Kimi K3.2 Flash](/models/moonshotai/kimi-k3.2-flash), released December 22, 2026, has a listed blended token price of $0.525, compared with $3 for [Gemini Helium](/models/google/gemini-helium). Its input price is $0.30 per million tokens, and its output price is $1.20 per million tokens. The model supports reasoning, tool calling, and vision, with a context window and maximum output allowance both listed at 1,048,576 tokens. Its weights are not open.

## What changed

Kimi K3.2 Flash is a new model release, rather than a price update to an existing offering. The supplied pricing information does not include a previous rate or a price-change percentage.

The release combines reasoning, tool calling, and vision support with the listed 1,048,576-token context and output limits. Those are the same context and maximum output figures listed for Meta’s Muse Glimmer 1.5, which was released December 18, 2026.

For developers selecting an API, the pricing comparison is not simply a lower-cost model against more expensive alternatives. Kimi K3.2 Flash matches the input, output, and blended prices of every model in the detailed competitor list. Its closed-weight status is a distinction: those competing models all have open weights.

## What it costs in practice

The following scenarios show monthly costs at base-tier list prices. Input and output volumes are in millions of tokens per month.

| Scenario | Input tokens, millions | Output tokens, millions | Kimi K3.2 Flash | Muse Glimmer 1.5 | Muse Glimmer 30B | MiniMax-M3 |
|---|---:|---:|---:|---:|---:|---:|
| Chatbot | 10 | 2 | $5.40 | $5.40 | $5.40 | $5.40 |
| RAG app | 50 | 5 | $21 | $21 | $21 | $21 |
| Coding agent | 20 | 10 | $18 | $18 | $18 | $18 |

The chatbot scenario carries a listed monthly cost of $5.40, while the RAG app costs $21 and the coding agent costs $18. Each competitor has the same listed cost for each scenario, so these workloads show no token-price advantage for Kimi K3.2 Flash over the detailed comparison group.

## How it compares

Prices below are per million tokens, alongside the listed blended price.

| Model | Input | Output | Blended | Context | Max output | Open weights | Comparison |
|---|---:|---:|---:|---:|---:|---|---|
| [Muse Glimmer 1.5](/models/meta/muse-glimmer-1.5) | $0.30 | $1.20 | $0.525 | 1,048,576 | 1,048,576 | Yes | [compare](/compare/kimi-k3.2-flash-vs-muse-glimmer-1.5) |
| [Muse Glimmer 30B](/models/meta/muse-glimmer-30b) | $0.30 | $1.20 | $0.525 | 131,072 | 131,072 | Yes | [compare](/compare/kimi-k3.2-flash-vs-muse-glimmer-30b) |
| [MiniMax-M3](/models/minimax/minimax-m3) | $0.30 | $1.20 | $0.525 | 1,000,000 | 524,288 | Yes | — |

All models in this table support reasoning, tool calling, and vision. Kimi’s listed context and output limits exceed those of Muse Glimmer 30B and MiniMax-M3, while matching Muse Glimmer 1.5.

Against Gemini Helium, Kimi’s listed blended price is 82.5% lower. That price comparison does not establish a difference in model quality or benchmark performance; the fact sheet provides neither.

## Who should care

Developers comparing API token budgets, context limits, and weight availability have concrete distinctions to review. Kimi K3.2 Flash offers the listed reasoning, tool-calling, and vision capabilities at the same token rates as the detailed competitors, but without open weights.

For teams considering Gemini Helium, the blended-price gap is the headline distinction. For teams choosing among the equally priced alternatives, the supplied facts instead distinguish context capacity, maximum output, and weight availability. Kimi K3.2 Flash is not identified as the cheapest model in its class.
