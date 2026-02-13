---
title: Kimi K2 Thinking
source: https://simonwillison.net/2025/Nov/6/kimi-k2-thinking/
created: 2025-11-20
description: Chinese AI lab Moonshot's Kimi K2 established itself as one of the largest open weight models - 1 trillion parameters - back in July. They've now released the Thinking version, …
tags:
  - ML
  - Models
  - Deep-Learning
---
# Kimi K2 Thinking
---
[*source*](https://simonwillison.net/2025/Nov/6/kimi-k2-thinking/)

**[Kimi K2 Thinking](https://huggingface.co/moonshotai/Kimi-K2-Thinking)**. Chinese AI lab Moonshot's Kimi K2 established itself as one of the largest open weight models - 1 trillion parameters - [back in July](https://simonwillison.net/2025/Jul/11/kimi-k2/). They've now released the Thinking version, also a trillion parameters (MoE, 32B active) and also under their custom modified (so [not quite open source](https://simonwillison.net/2025/Jul/11/kimi-k2/#kimi-license)) MIT license.

> Starting with Kimi K2, we built it as a thinking agent that reasons step-by-step while dynamically invoking tools. It sets a new state-of-the-art on Humanity's Last Exam (HLE), BrowseComp, and other benchmarks by dramatically scaling multi-step reasoning depth and maintaining stable tool-use across 200–300 sequential calls. At the same time, K2 Thinking is a native INT4 quantization model with 256k context window, achieving lossless reductions in inference latency and GPU memory usage.

This one is only 594GB on Hugging Face - Kimi K2 was 1.03TB - which I think is due to the new INT4 quantization. This makes the model both cheaper and faster to host.

So far the only people hosting it are Moonshot themselves. I tried it out both via [their own API](https://platform.moonshot.ai/) and via [the OpenRouter proxy to it](https://openrouter.ai/moonshotai/kimi-k2-thinking/providers), via the [llm-moonshot](https://github.com/ghostofpokemon/llm-moonshot) plugin (by NickMystic) and my [llm-openrouter](https://github.com/simonw/llm-openrouter) plugin respectively.

The buzz around this model so far is very positive. Could this be the first open weight model that's competitive with the latest from OpenAI and Anthropic, especially for long-running agentic tool call sequences?

Moonshot AI's [self-reported benchmark scores](https://moonshotai.github.io/Kimi-K2/thinking.html) show K2 Thinking beating the top OpenAI and Anthropic models (GPT-5 and Sonnet 4.5 Thinking) at "Agentic Reasoning" and "Agentic Search" but not quite top for "Coding":

![Comparison bar chart showing agentic reasoning, search, and coding benchmark performance scores across three AI systems (K, OpenAI, and AI) on tasks including Humanity's Last Exam (44.9, 41.7, 32.0), BrowseComp (60.2, 54.9, 24.1), Seal-0 (56.3, 51.4, 53.4), SWE-Multilingual (61.1, 55.3, 68.0), SWE-bench Verified (71.3, 74.9, 77.2), and LiveCodeBench V6 (83.1, 87.0, 64.0), with category descriptions including "Expert-level questions across subjects", "Agentic search & browsing", "Real-world latest information collection", "Agentic coding", and "Competitive programming".](https://static.simonwillison.net/static/2025/kimi-k2-thinking-benchmarks.jpg)

I ran a couple of pelican tests:

```
llm install llm-moonshot
llm keys set moonshot # paste key
llm -m moonshot/kimi-k2-thinking 'Generate an SVG of a pelican riding a bicycle'
```

![Sonnet 4.5 described this as: Cartoon illustration of a white duck or goose with an orange beak and gray wings riding a bicycle with a red frame and light blue wheels against a light blue background.](https://static.simonwillison.net/static/2025/k2-thinking.png)

```
llm install llm-openrouter
llm keys set openrouter # paste key
llm -m openrouter/moonshotai/kimi-k2-thinking \
  'Generate an SVG of a pelican riding a bicycle'
```

![Sonnet 4.5: Minimalist cartoon illustration of a white bird with an orange beak and feet standing on a triangular-framed penny-farthing style bicycle with gray-hubbed wheels and a propeller hat on its head, against a light background with dotted lines and a brown ground line.](https://static.simonwillison.net/static/2025/k2-thinking-openrouter.png)

Artificial Analysis [said](https://x.com/ArtificialAnlys/status/1986541785511043536):

> Kimi K2 Thinking achieves 93% in 𝜏²-Bench Telecom, an agentic tool use benchmark where the model acts as a customer service agent. This is the highest score we have independently measured. Tool use in long horizon agentic contexts was a strength of Kimi K2 Instruct and it appears this new Thinking variant makes substantial gains

CNBC quoted a source who [provided the training price](https://www.cnbc.com/2025/11/06/alibaba-backed-moonshot-releases-new-ai-model-kimi-k2-thinking.html) for the model:

> The Kimi K2 Thinking model cost $4.6 million to train, according to a source familiar with the matter. \[...\] CNBC was unable to independently verify the DeepSeek or Kimi figures.

MLX developer Awni Hannun [got it working](https://x.com/awnihannun/status/1986601104130646266) on two 512GB M3 Ultra Mac Studios:

> The new 1 Trillion parameter Kimi K2 Thinking model runs well on 2 M3 Ultras in its native format - no loss in quality!
> 
> The model was quantization aware trained (qat) at int4.
> 
> Here it generated ~3500 tokens at 15 toks/sec using pipeline-parallelism in mlx-lm

Here's [the 658GB mlx-community model](https://huggingface.co/mlx-community/Kimi-K2-Thinking).