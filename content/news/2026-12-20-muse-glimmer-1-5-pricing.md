---
title: 'Muse Glimmer 1.5: Coding Agent Scenario $18 vs. $20 for Qwen3.6 Flash'
description: >-
  Meta released Muse Glimmer 1.5 on 2026-12-18. It costs $0.30 per million input
  tokens and $1.20 per million output tokens, with a 1.05M-token context window.
date: '2026-12-20'
kind: flash
modelId: meta/muse-glimmer-1.5
---
Meta’s [Muse Glimmer 1.5](/models/meta/muse-glimmer-1.5), released December 18, 2026, enters the API comparison with open weights, reasoning, tool calling, and vision support. In the supplied coding-agent scenario, its monthly base-tier list-price cost is **$18**, compared with **$20** for Qwen3.6 Flash. That result depends on the workload’s input and output mix: Glimmer matches MiniMax-M3 across the listed scenarios but costs more than Qwen in the RAG example.

## What changed

Muse Glimmer 1.5 is a new model release, rather than a listed price adjustment to an existing model. Its input price is $0.30 per million tokens, and its output price is $1.20 per million tokens. The fact sheet lists a blended price of $0.525.

The model has a context window of 1,048,576 tokens and a maximum output of 1,048,576 tokens. Alongside those limits, the release lists support for reasoning, tool calls, and vision, with open weights available.

Those are the release’s concrete specifications. The fact sheet does not include benchmark results or quality measurements, so the pricing comparisons below should not be read as evidence of relative coding, reasoning, or vision performance.

## What it costs in practice

The following figures are **monthly costs at base-tier list price**. Input and output volumes are in millions of tokens per month.

| Scenario | Input tokens, millions | Output tokens, millions | Muse Glimmer 1.5 | MiniMax-M3 | Qwen3.6 Flash | Gemini 3.1 Flash Lite |
|---|---:|---:|---:|---:|---:|---:|
| Chatbot | 10 | 2 | $5.40 | $5.40 | $5.50 | $5.50 |
| RAG app | 50 | 5 | $21 | $21 | $20 | $20 |
| Coding agent | 20 | 10 | $18 | $18 | $20 | $20 |

The coding-agent example favors Glimmer over Qwen3.6 Flash and Gemini 3.1 Flash Lite, while MiniMax-M3 matches its cost. The chatbot example follows the same ordering.

The RAG example reverses that comparison: Qwen and Gemini cost less than Glimmer and MiniMax. This reflects the listed pricing structure—Glimmer has a higher input rate but a lower output rate than Qwen and Gemini. The scenarios therefore provide a more workload-specific comparison than the blended price alone.

## How it compares

Prices below are per million tokens. Context and maximum output limits are in tokens.

| Competitor | Input | Output | Blended | Context | Maximum output | Open weights |
|---|---:|---:|---:|---:|---:|---|
| [MiniMax-M3](/models/minimax/minimax-m3) | $0.30 | $1.20 | $0.525 | 1,000,000 | 524,288 | Yes |
| [Qwen3.6 Flash](/models/alibaba/qwen3.6-flash) | $0.25 | $1.50 | $0.5625 | 1,000,000 | 65,536 | No |
| [Gemini 3.1 Flash Lite](/models/google/gemini-3.1-flash-lite) · [compare](/compare/gemini-3.1-flash-lite-vs-muse-glimmer-1.5) | $0.25 | $1.50 | $0.5625 | 1,048,576 | 65,536 | No |

All listed competitors support reasoning, tool calling, and vision. MiniMax-M3 matches Glimmer’s input, output, and blended prices. Gemini matches its context window, while Glimmer’s listed maximum output exceeds that of every competitor in the table.

## Who should care

Developers comparing API costs for the supplied coding-agent workload have a lower listed bill with Glimmer than with Qwen or Gemini, but no cost advantage over MiniMax. Teams with the listed RAG workload face the opposite pricing comparison against Qwen and Gemini.

Open-weight availability and the listed output limit are also relevant selection criteria. Glimmer combines both, but the fact sheet does not establish a quality ranking or identify it as the cheapest model in its class.
