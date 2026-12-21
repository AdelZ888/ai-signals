---
title: 'Gemini 2.5 Pro: $1.5 Input vs. Qwen3.8 Max''s $2'
description: >-
  Google changed the price of Gemini 2.5 Pro on 2026-12-20: input goes from
  $0.75 to $1.50 and output from $3.75 to $7.50 per million tokens, a +100%
  change in…
date: '2026-12-21'
kind: flash
modelId: google/gemini-2.5-pro
---
Google’s [Gemini 2.5 Pro](/models/google/gemini-2.5-pro) pricing changed on December 20, 2026, with input and output rates increasing by 100%. The model now costs $1.50 per million input tokens and $7.50 per million output tokens. Its input rate remains below Qwen3.8 Max’s $2, but its output rate is higher than that competitor’s $6. For developers choosing an API, the supplied monthly scenarios show why the balance between input and output matters more than the input price alone.

## What changed

Gemini 2.5 Pro previously cost $0.75 per million input tokens and $3.75 per million output tokens. Its listed blended price increased from $1.50 to $3.

The context window remains unchanged at 1,048,576 tokens. The model has a maximum output of 65,536 tokens and supports reasoning, tool calling, and vision. Its weights are not open.

This is a pricing change for a model released on June 17, 2025. The unchanged context window means the higher rates do not come with a larger context allowance in the supplied specifications. The fact sheet does not identify a corresponding capability change.

## What it costs in practice

These are monthly costs at base-tier list prices. Input and output volumes are shown in millions of tokens per month.

| Scenario | Input tokens, millions | Output tokens, millions | Gemini 2.5 Pro | Qwen3.8 2.4T A95B | Qwen3.8 Max | Pixtral Large |
|---|---:|---:|---:|---:|---:|---:|
| Chatbot | 10 | 2 | $30 | $32 | $32 | $32 |
| RAG app | 50 | 5 | $112.50 | $130 | $130 | $130 |
| Coding agent | 20 | 10 | $105 | $100 | $100 | $100 |

Gemini is less expensive than each listed competitor in the chatbot and RAG app scenarios. In the coding-agent scenario, it is more expensive than each alternative.

That distinction is important when applying the headline rate to a budget. Gemini’s lower input price does not make it the lowest-cost choice across all the supplied workloads. The scenario labels also describe specific token volumes, rather than a universal cost for every chatbot, RAG application, or coding agent.

## How it compares

Prices below are per million tokens. Context and maximum output are measured in tokens.

| Competitor | Input | Output | Blended | Context | Maximum output |
|---|---:|---:|---:|---:|---:|
| [Qwen3.8 2.4T A95B](/models/alibaba/qwen3.8-2.4t-a95b) | $2 | $6 | $3 | 262,144 | 131,072 |
| [Qwen3.8 Max](/models/alibaba/qwen3.8-max) | $2 | $6 | $3 | 1,000,000 | 131,072 |
| [Pixtral Large (25.02) (EU)](/models/mistral/pixtral-large-2502) | $2 | $6 | $3 | 128,000 | 8,192 |

All listed competitors match Gemini’s $3 blended price. Gemini has a larger context window than each, while both Qwen models allow a larger maximum output.

Feature differences also matter. Both Qwen models support reasoning and tool calling, but Qwen3.8 2.4T A95B lacks vision support and has open weights. Qwen3.8 Max supports vision and has closed weights. Pixtral supports tool calling and vision, but not reasoning; its weights are also closed.

## Who should care

Existing Gemini users should review budgets against the higher input and output rates. Developers comparing providers should use their expected token mix alongside context limits, output limits, and required capabilities.

For the supplied workloads, Gemini retains a cost advantage in the chatbot and RAG examples, but not in the coding-agent example. The practical choice therefore depends on both the application’s usage pattern and whether the competing models meet its feature requirements.
