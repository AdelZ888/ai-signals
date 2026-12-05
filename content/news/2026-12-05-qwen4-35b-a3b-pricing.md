---
title: 'Qwen4 35B-A3B: $0.135 blended vs. $0.2 for Muse Ember'
description: >-
  Alibaba (Qwen) released Qwen4 35B-A3B on 2026-12-04. It costs $0.06 per
  million input tokens and $0.36 per million output tokens, with a 1M-token
  context win…
date: '2026-12-05'
kind: flash
modelId: alibaba/qwen4-35b-a3b
---
Alibaba (Qwen) released [Qwen4 35B-A3B](/models/alibaba/qwen4-35b-a3b) on December 4, 2026, with a listed blended API price of $0.135 per million tokens, compared with $0.2 for [Muse Ember](/models/meta/muse-ember-1.0). That puts Qwen’s blended rate 32.5% below Muse Ember’s. The new open-weight model supports reasoning, tool calling, and vision, alongside a 1,000,000-token context window and a maximum output of 262,144 tokens.

## What changed

This is a new-model release rather than a price update to an existing listing. Qwen4 35B-A3B lists input pricing at $0.06 per million tokens and output pricing at $0.36 per million tokens.

Its context window and maximum output are both larger than those of the competitors listed below. Those limits are separate considerations from its supported capabilities: the listing also identifies reasoning, tool calling, and vision support, as well as open weights.

The blended price is lower than those of the named competitors in the comparison table, but Qwen4 35B-A3B is not identified as the cheapest model in its class. The supplied comparison therefore establishes its position against these alternatives, not a market-wide price lead.

## What it costs in practice

The following scenarios show monthly costs at base-tier list prices. Input and output volumes are in millions of tokens per month; the dollar figures are monthly totals, not per-token rates.

| Scenario | Input tokens (millions/month) | Output tokens (millions/month) | Qwen4 35B-A3B | Gemma 4 26B A4B IT | GLM-4.7-Flash | Llama 4 Scout 17B |
|---|---:|---:|---:|---:|---:|---:|
| Chatbot | 10 | 2 | $1.32 | $1.38 | $1.41 | $1.60 |
| RAG app | 50 | 5 | $4.80 | $5.20 | $5.03 | $6.50 |
| Coding agent | 20 | 10 | $4.80 | $4.80 | $5.21 | $5.00 |

Qwen has the lowest listed cost in the chatbot and RAG app scenarios. In the coding-agent scenario, it ties Gemma at $4.80 per month. The examples also show why the separate input and output rates matter: the blended-price ordering does not produce a distinct cost advantage over every competitor for every workload shown.

## How it compares

All prices below are per million tokens. Context and maximum output are token limits.

| Model | Input | Output | Blended | Context | Maximum output |
|---|---:|---:|---:|---:|---:|
| [Gemma 4 26B A4B IT](/models/google/gemma-4-26b-a4b-it) · [compare](/compare/gemma-4-26b-a4b-it-vs-qwen4-35b-a3b) | $0.07 | $0.34 | $0.1375 | 262,144 | 32,768 |
| [GLM-4.7-Flash](/models/zhipuai/glm-4.7-flash) | $0.0605 | $0.40 | $0.1454 | 131,072 | 131,072 |
| [Llama 4 Scout 17B](/models/meta/llama-4-scout-17b-instruct) | $0.10 | $0.30 | $0.15 | 327,680 | 16,384 |

Gemma’s blended rate is 1.9% above Qwen’s, while GLM’s is 7.7% above and Llama’s is 11.1% above. Qwen has a lower input rate than each listed competitor, but Gemma and Llama have lower output rates.

All the listed competitors have open weights and tool-calling support. Gemma also supports reasoning and vision. GLM supports reasoning but not vision, while Llama supports vision but not reasoning.

## Who should care

Developers comparing API costs for chatbots, RAG apps, or coding agents have concrete workload examples to review here. Teams requiring reasoning, tool calling, and vision can also compare Qwen’s listed support with each alternative’s capabilities.

For applications with substantial context or output requirements, the token limits provide another selection criterion. These facts establish pricing, supported capabilities, and capacity limits; they do not establish relative model quality or benchmark performance.
