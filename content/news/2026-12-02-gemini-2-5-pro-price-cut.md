---
title: 'Gemini 2.5 Pro Blended Price: $1.5 vs. Qwen4 Max at $2.25'
description: >-
  Google changed the price of Gemini 2.5 Pro on 2026-12-02: input goes from
  $1.25 to $0.75 and output from $10.00 to $3.75 per million tokens, a −56.4%
  change…
date: '2026-12-03'
kind: flash
modelId: google/gemini-2.5-pro
---
Google lowered pricing for [Gemini 2.5 Pro](/models/google/gemini-2.5-pro) on December 2, 2026, bringing its blended price to $1.50 from $3.4375, a 56.4% reduction. That puts it below [Qwen4 Max](/models/alibaba/qwen4-max), whose blended price is $2.25. Gemini’s blended price is 33.3% lower than Qwen’s, but it is not the cheapest model in its class, and the supplied workload examples show why input and output rates still matter.

## What changed

Gemini 2.5 Pro’s input price fell to $0.75 from $1.25 per million tokens, while its output price dropped to $3.75 from $10 per million tokens. Its context window remains unchanged at 1,048,576 tokens.

The model supports reasoning, tool calling, and vision, with a maximum output of 65,536 tokens. It does not have open weights. Its release date is June 17, 2025; the December event is a pricing change.

The new rates place Gemini below the listed competitors on blended price. However, Gemini’s output rate remains higher than those of GLM-5 and both listed Grok variants. That distinction shows up in the monthly scenarios: Gemini costs less for the chatbot and RAG examples, but more for the coding-agent example.

## What it costs in practice

These are monthly costs at base-tier list prices. Input and output volumes are in millions of tokens per month.

| Scenario | Input tokens (M) | Output tokens (M) | Gemini 2.5 Pro | GLM-5 | Grok Non-Reasoning | Grok Reasoning |
|---|---:|---:|---:|---:|---:|---:|
| Chatbot | 10 | 2 | $15 | $16.40 | $17.50 | $17.50 |
| RAG app | 50 | 5 | $56.25 | $66 | $75 | $75 |
| Coding agent | 20 | 10 | $52.50 | $52 | $50 | $50 |

The RAG example pairs 50 million input tokens with 5 million output tokens, and Gemini has the lowest listed monthly cost for that workload. The coding-agent example includes 10 million output tokens; both Grok variants and GLM-5 cost less than Gemini in that scenario.

These examples make the pricing distinction concrete: the lowest blended rate does not produce the lowest bill for every supplied token mix.

## How it compares

Prices below are per million tokens. The blended column uses the supplied blended prices.

| Competitor | Input | Output | Blended | Context tokens |
|---|---:|---:|---:|---:|
| [GLM-5](/models/zhipuai/glm-5) | $1 | $3.20 | $1.55 | 202,752 |
| [Grok 4.20 (Non-Reasoning)](/models/xai/grok-4.20-0309-non-reasoning) | $1.25 | $2.50 | $1.5625 | 1,000,000 |
| [Grok 4.20 (Reasoning)](/models/xai/grok-4.20-0309-reasoning) | $1.25 | $2.50 | $1.5625 | 1,000,000 |

GLM-5 has open weights and supports reasoning and tool calling, but not vision. Its maximum output is 131,072 tokens. Both Grok variants support tool calling and vision, have closed weights, and allow up to 30,000 output tokens. Reasoning support distinguishes the listed Grok variants.

## Who should care

Developers budgeting chatbot and RAG workloads have lower Gemini list prices to evaluate, with the supplied examples placing it below the listed alternatives. Coding-agent developers should pay particular attention to output volume: Gemini’s lower blended price does not make it the lowest-cost option in that example.

Teams comparing API models can also weigh the listed capability differences alongside cost, including vision support, open-weight availability, context capacity, and maximum output length.
