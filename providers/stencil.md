---
title: omp pass
source_url: https://docs.openclaw.ai/providers/stencil
scraped_at: 2026-12-28
---

ModelsProviders

The [omp pass](<https://pass.omp.sh>) is a Stencil Cloud subscription that serves Claude, GPT, Gemini, DeepSeek, and Muse models under one key. The `stencil` provider plugin connects OpenClaw to it with a browser sign-in or a personal API key.

Property | Value  
---|---  
Provider id | `stencil`  
Package | `@openclaw/stencil-provider`  
Auth env var | `STENCIL_API_KEY` (`sk-omp-...`)  
Browser sign-in | `--auth-choice stencil`  
API key sign-in | `--auth-choice stencil-api-key`  
Direct CLI flag | `--stencil-api-key <key>`  
Base URL | `https://cloud.stencil.so/v1`  
Default model | `stencil/deepseek/deepseek-v4.1-flash`  
  
## Set up

* ### Install the plugin

bashCopy code
[code]
    openclaw plugins install @openclaw/stencil-provider
[/code]

* ### Connect your pass

In the Control UI, open **Settings > Model providers**, choose **omp pass** , and approve the one-time code in your browser. From a terminal:

bashCopy code
[code]
    openclaw onboard --auth-choice stencil
[/code]

The code can be approved from any device, so this also works when OpenClaw runs on a remote machine. Tokens refresh automatically.

To use an `sk-omp-...` key instead, choose the API key option or run `openclaw onboard --auth-choice stencil-api-key`.

* ### Pick a model

bashCopy code
[code]
    openclaw models list --provider stencilopenclaw models set stencil/deepseek/deepseek-v4.1-flash
[/code]

## Models

OpenClaw lists the models your pass serves and hides those Stencil marks unavailable. Model refs keep Stencil's vendor prefix, for example `stencil/anthropic/claude-opus-5-5`.

Token costs use Stencil's list prices, the same rates the pass draws its included usage from. They are an estimate of pass usage, not a bill.

## Thinking levels

Claude and GPT models use the same levels as on Anthropic and OpenAI. Other models support these levels:

Model | Levels  
---|---  
DeepSeek V4.1 Flash | `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`  
Muse Glimmer 1.5 | `off`, `low`, `medium`, `high`, `xhigh`  
Gemini 4 models | `off`, `low`, `medium`, `high`  
  
Muse Glimmer still reasons briefly at `off`. See [Thinking modes](</tools/thinking>).

## Models limited to the omp CLI

Stencil can keep some models on a new pass to its own omp CLI for a period. A request with an API key then fails with HTTP 403 `grant_client_restricted` ("available through the omp CLI only"). OpenClaw reports this as an unavailable model and moves to your next fallback. It does not ask you to sign in again, and your key keeps working for the other models. Use another listed model until Stencil lifts the limit.

## Usage

`openclaw status --usage` and the Control UI usage panel show the pass plan and its 5-hour and weekly windows.

## Related

  * [Model providers](</concepts/model-providers>)
  * [Model failover](</concepts/model-failover>)
  * [Thinking modes](</tools/thinking>)


Was this useful?YesNo

Open issue