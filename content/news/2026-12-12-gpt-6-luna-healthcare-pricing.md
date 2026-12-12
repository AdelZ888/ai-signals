---
title: 'GPT-6 Luna Healthcare: 23.8% Lower Blended Cost Than DeepSeek V4.1 Flash 1017'
description: >-
  OpenAI released GPT-6 Luna Healthcare on 2026-12-11. It costs $0.10 per
  million input tokens and $0.50 per million output tokens, with a 1.05M-token
  context…
date: '2026-12-12'
kind: flash
modelId: openai/gpt-6-luna-healthcare
---
OpenAI released [GPT-6 Luna Healthcare](/models/openai/gpt-6-luna-healthcare) on December 11, 2026, with a listed blended price of $0.20, 23.8% below DeepSeek V4.1 Flash 1017’s $0.2625. The new model supports reasoning, tool calling, and vision, with a 1,050,000-token context window and a 128,000-token maximum output. It does not have open weights. For developers choosing an API, the pricing places it alongside several alternatives rather than making it the cheapest model in its class.

## What changed

This is a new model release, not a price revision to an existing offering. GPT-6 Luna Healthcare lists input pricing at $0.10 and output pricing at $0.50 per million tokens.

The context window is larger than those listed for Claude Haiku 5.5, Muse Ember, and Ministral 3 14B. Its maximum output matches Claude Haiku 5.5 but is lower than the limits listed for Muse Ember and Ministral 3 14B.

The supplied specifications establish support for reasoning, tool calling, and vision. They do not include healthcare-specific capabilities, evaluation results, or compliance information, so the model’s name alone does not establish suitability for a healthcare application.

## What it costs in practice

The following scenarios show monthly costs at base-tier list prices. Input and output volumes are in millions of tokens per month.

| Scenario | Input tokens, millions | Output tokens, millions | GPT-6 Luna Healthcare | Claude Haiku 5.5 | Muse Ember | Ministral 3 14B |
|---|---:|---:|---:|---:|---:|---:|
| Chatbot | 10 | 2 | $2 | $2 | $2 | $2.40 |
| RAG app | 50 | 5 | $7.50 | $7.50 | $7.50 | $11 |
| Coding agent | 20 | 10 | $7 | $7 | $7 | $6 |

GPT-6 Luna Healthcare matches Claude Haiku 5.5 and Muse Ember in every supplied scenario. Against Ministral 3 14B, the result depends on the workload: Luna costs less in the chatbot and RAG examples, while Ministral costs less in the coding-agent example.

That distinction matters because an equal blended price does not mean equal spending for every input-and-output mix.

## How it compares

Prices below are per million tokens; context and maximum output are token limits.

| Model | Input | Output | Blended | Context | Maximum output | Comparison |
|---|---:|---:|---:|---:|---:|---|
| [Claude Haiku 5.5](/models/anthropic/claude-haiku-5-5) | $0.10 | $0.50 | $0.20 | 1,000,000 | 128,000 | [compare](/compare/claude-haiku-5-5-vs-gpt-6-luna-healthcare) |
| [Muse Ember](/models/meta/muse-ember-1.0) | $0.10 | $0.50 | $0.20 | 1,048,576 | 524,288 | [compare](/compare/gpt-6-luna-healthcare-vs-muse-ember-1.0) |
| [Ministral 3 14B](/models/mistral/ministral-3-14b-instruct-2512) | $0.20 | $0.20 | $0.20 | 262,144 | 262,144 | [compare](/compare/gpt-6-luna-healthcare-vs-ministral-3-14b-instruct-2512) |

Claude Haiku 5.5 and Muse Ember also support reasoning, tool calling, and vision, and neither has open weights. Ministral 3 14B has open weights and supports tool calling and vision, but does not list reasoning support.

The headline comparison with [DeepSeek V4.1 Flash 1017](/models/deepseek/deepseek-v4.1-flash-1017) concerns blended pricing. The supplied scenarios do not include DeepSeek costs, so that percentage should not be treated as a workload-specific monthly saving.

## Who should care

Developers comparing long-context APIs with reasoning, tool calling, and vision support have another option at the same listed input and output prices as Claude Haiku 5.5 and Muse Ember.

The decision points in this fact sheet are context capacity, output limits, weight availability, and workload-specific cost—not demonstrated quality differences. Teams requiring open weights or longer maximum outputs should pay particular attention to those distinctions before selecting an API.
