---
title: MiniMax-M4 Debuts at $1.375 Blended vs. Qwen4 Max at $2.25
description: >-
  MiniMax released MiniMax-M4 on 2026-12-03. It costs $0.80 per million input
  tokens and $3.10 per million output tokens, with a 1M-token context window.
date: '2026-12-04'
kind: flash
modelId: minimax/MiniMax-M4
---
MiniMax released [MiniMax-M4](/models/minimax/minimax-m4) on December 3, 2026, with a listed blended token price of $1.375, compared with $2.25 for [Qwen4 Max](/models/alibaba/qwen4-max). MiniMax-M4’s blended price is 38.9% lower, but it is not the cheapest model in the comparison set. For developers choosing an API, the relevant differences include separate input and output rates, context capacity, output limits, and whether model weights are open.

## What changed

MiniMax-M4 is a new model release, rather than a price update to an existing offering. Its list prices are $0.80 per million input tokens and $3.10 per million output tokens.

The model supports reasoning, tool calling, and vision. It has a 1,000,000-token context window and a maximum output of 262,144 tokens. Its weights are not open.

Those specifications give developers separate pricing and capacity considerations. MiniMax-M4 has a lower output-token rate than every model in the competitor table below, but its input-token rate is higher than each competitor’s. Its maximum output is also larger than those listed for the competing models, while its context window falls below the Gemini models’ listed capacity.

## What it costs in practice

The following scenarios show monthly costs at base-tier list prices. Input and output volumes are in millions of tokens per month.

| Scenario | Input tokens, millions | Output tokens, millions | MiniMax-M4 | Qwen3.6 27B | Gemini 3.6 Flash | Gemini 3.8 Flash |
|---|---:|---:|---:|---:|---:|---:|
| Chatbot | 10 | 2 | $14.20 | $13.20 | $15.00 | $15.00 |
| RAG app | 50 | 5 | $55.50 | $48.00 | $56.25 | $56.25 |
| Coding agent | 20 | 10 | $47.00 | $48.00 | $52.50 | $52.50 |

Qwen3.6 27B has the lowest listed monthly cost for the chatbot and RAG app scenarios. MiniMax-M4 has the lowest listed cost for the coding-agent scenario. Both Gemini models have identical costs across the supplied workloads.

The scenarios show why the blended price alone does not settle the budget comparison. MiniMax-M4’s lower output rate places it below Qwen3.6 27B in the coding-agent workload, despite its higher blended price. For the supplied chatbot and RAG workloads, Qwen3.6 27B remains less expensive.

## How it compares

All prices below are per million tokens. Each competing model supports reasoning, tool calling, and vision.

| Model | Input | Output | Blended | Context tokens | Maximum output tokens | Open weights |
|---|---:|---:|---:|---:|---:|---|
| [Qwen3.6 27B](/models/alibaba/qwen3.6-27b) | $0.60 | $3.60 | $1.35 | 262,144 | 65,536 | Yes |
| [Gemini 3.6 Flash](/models/google/gemini-3.6-flash) · [compare](/compare/gemini-3.6-flash-vs-minimax-m4) | $0.75 | $3.75 | $1.50 | 1,048,576 | 65,536 | No |
| [Gemini 3.8 Flash](/models/google/gemini-3.8-flash) · [compare](/compare/gemini-3.8-flash-vs-minimax-m4) | $0.75 | $3.75 | $1.50 | 1,048,576 | 65,536 | No |

MiniMax-M4’s blended price is 1.9% higher than Qwen3.6 27B’s and 8.3% lower than either Gemini model’s. Qwen3.6 27B is the only open-weight model in this comparison table. The Gemini models offer larger context windows than MiniMax-M4, but lower maximum output limits.

## Who should care

Developers budgeting for the supplied coding-agent workload have a cost reason to consider MiniMax-M4. Teams comparing chatbot or RAG API spending should note Qwen3.6 27B’s lower scenario totals instead.

For applications with capacity requirements, MiniMax-M4’s 262,144-token maximum output is a distinct specification to examine alongside its 1,000,000-token context window. Teams requiring open weights should also account for MiniMax-M4’s closed-weight status. The supplied facts establish pricing, capacity, and feature differences; they do not establish a quality or benchmark ranking.
