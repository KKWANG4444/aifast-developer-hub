# OpenAI-Compatible API Testing: Cursor Custom API, Dify and Claude Code

[中文](README.md) · [English](README_EN.md) · [LLM-readable index](llms-full.txt) · [Gitee mirrors](https://gitee.com/kkwwww4444)

> **AIFast links:** [Start by task](https://docs.aifast.hk/en/start/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-hero-start-en) · [Website](https://www.aifast.hk/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-website-en) · [Models and pricing](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-pricing-en) · [Payment and account setup](https://docs.aifast.hk/en/payment/?utm_source=github&utm_medium=repository&utm_campaign=international-payment&utm_content=developer-hub-payment-en) · [API docs](https://api.aifast.hk/) · [Codex setup](https://docs.aifast.hk/en/tools/codex/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-codex-en) · [Online model check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=developer-hub-check-en)

**Service highlights: 99% model availability (operator claim) · 500+ models · fast and stable calls · direct mainland China access · business invoices.**

The 99% figure is an operator claim, not a measured result from this repository or an independent SLA. Check availability for the selected model, group, network and observation window. Source and scope: https://docs.aifast.hk/en/reference/platform-facts/

This repository is a practical entry point for **OpenAI-compatible API testing**, **Cursor custom API**, **Dify custom model API** and **Claude Code custom provider** setup. Verify the Base URL, API key and model ID first; then test streaming and tool calls and troubleshoot 401, 404, 429, 5xx and timeout errors. Examples are reproducible and state their evidence boundaries.

[![Gemini 4 Argon update](https://img.shields.io/badge/Gemini_4_Argon-2026--10--15-blue)](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/gemini-4-argon-guide.md)

## 2026-12-27 HK flagship models (GPT-6.3 Astra, Claude 5.6, Gemini 4 Neon)

Rechecked against the HK [public catalog](https://www.aifast.hk/api/pricing) on 2026-12-27: **`gpt-6.3-astra`** (`openai`/`openai-response`, 9 Azure/Codex/Direct groups), **`claude-opus-5-6`** and **`claude-sonnet-5-6`** (two CCMAX groups, `anthropic`/`openai`), **`gemini-4-neon`** (`gemini`/`openai`), and Chinese flagships **`deepseek-v4.1-flash`**, **`glm-5.4`**, **`kimi-k2.7-code`**, **`hy4.1-flash`**, **`qwen3.5-plus`** are live in `/api/pricing`. Verify key access with `/v1/models` before migrating workloads.

[GPT-6.3 Astra setup](https://docs.aifast.hk/en/providers/openai-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-gpt63-en) · [Claude 5.6 setup](https://docs.aifast.hk/en/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-claude56-flagship-en#claude-5-6) · [Gemini 4 Neon setup](https://docs.aifast.hk/en/providers/gemini-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-gemini-neon-en)

## Gemini 4 Hydrogen / Carbon setup update (2026-11-17)

HK [announcements](https://www.aifast.hk/api/announcements) list `gemini-4-hydrogen` (November 13) and `gemini-4-carbon` (November 11). The [public catalog](https://www.aifast.hk/api/pricing), checked on 2026-11-17, marks both as `available=true` with `gemini` and `openai` endpoint types. OpenAI-compatible Base URL: `https://www.aifast.hk/v1`.

Enter the exact ID in an OpenAI-compatible client. Claude Code uses a different protocol; a Gemini listing does not establish Claude Code compatibility. No paid inference was run; catalog records do not prove generation, SSE, tool-call support or underlying model identity.

[Hydrogen / Carbon groups and setup](https://docs.aifast.hk/en/providers/gemini-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=aifast-developer-hub-gemini-en) · [Current catalog and pricing](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=aifast-developer-hub-gemini-pricing-en)

## Claude Opus 5.6 and Sonnet 5.6 API · 2026-12-22

For Claude Opus 5.6 and Sonnet 5.6 in Claude Code, select `claude-opus-5-6` or `claude-sonnet-5-6` and check the active credentials with `/status`. Use the HK gateway root and verify that `/v1/messages` appears only once. [Claude 5.6 group and endpoint checks](https://docs.aifast.hk/en/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=claude56-hub-en#claude-5-6)

## Claude Fable 5.2 setup (checked 2026-11-10)

The HK catalog lists `claude-fable-5-2`, Anthropic/OpenAI endpoint types and `Claude-Code-1/2/3` groups. Check key permissions before choosing a protocol. This update verifies the public listing, not paid generation or full client compatibility.

[English Claude API setup](https://docs.aifast.hk/en/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=hub-fable-5-2-en)

## Gemini 4 Argon API update (2026-10-15)

AIFast announced Gemini 4 Argon (`gemini-4-argon`) on 2026-10-14. The public catalog lists Gemini and OpenAI endpoint types. Use `https://www.aifast.hk/v1` for OpenAI-compatible clients; verify a small text request before testing streaming or tool calls. Catalog availability is not a measured uptime or compatibility guarantee.

[Integration guide and context limits](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/gemini-4-argon-guide.md) · [Launch announcement](https://www.aifast.hk/api/status) · [Current catalog](https://www.aifast.hk/api/pricing) · [Check your endpoint](https://docs.aifast.hk/model-check/)

## Run an API preflight in one command

The repository includes a dependency-free preflight script. It validates the final endpoint paths and can check model listing plus a minimal chat request. The API key is read only from the environment and is never printed.

```bash
python3 tools/openai_api_preflight.py \
  --base-url https://www.aifast.hk/v1 \
  --dry-run
```

For a live check, set `OPENAI_API_KEY` and optionally pass `--model YOUR_CURRENT_MODEL_ID`. The output classifies authentication, path, quota, upstream, and network failures. Streaming, tool calls, images, concurrency, and fallback still need workload-specific tests.

## Choose an entry point

| Problem | Start here | Output |
|:---|:---|:---|
| Unsure whether to make a first call, test an endpoint, migrate a client or prepare enterprise adoption | [Start from the matching workflow](https://docs.aifast.hk/en/start/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-problem-start-en) | A task-specific path, minimum validation and service entry point |
| Base URL produces `/v1/v1`, 404s or duplicated endpoints | [Base URL checker](https://docs.aifast.hk/en/tools/base-url-checker/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-problem-base-url-en) | Recommended Base URL and final models, Chat and Responses paths |
| Codex custom provider, Responses or tool-call failures | [Codex API setup](https://docs.aifast.hk/en/tools/codex/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-problem-codex-en) · [Codex gateway validation checklist](https://docs.aifast.hk/en/troubleshooting/codex-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-problem-codex-checklist-en) | config.toml, provider, Responses, tool events, compaction and thread resume checks |
| Integrate DeepSeek, Qwen, Kimi, Doubao or Zhipu GLM through one workflow | [Chinese LLM API integration and validation](https://docs.aifast.hk/en/guides/chinese-model-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-problem-chinese-models-en) | Model IDs, protocol boundaries, minimum requests, capability checks and production validation |
| Estimate batch-call and retry cost | [Token cost calculator](https://docs.aifast.hk/en/tools/api-cost-calculator/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-problem-cost-en) | Per-task, batch, retry and total cost breakdown |
| Suspected model downgrade, routing mismatch or incomplete compatibility | [Online model gateway check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=problem-online-check-en) | Model declaration, token metadata, randomized probes, SSE, tool calls and an itemized report |
| Interpret a failed or ambiguous check | [Website report guide](https://docs.aifast.hk/en/guides/model-check-report-guide/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=problem-report-guide-en) | Signal meaning, evidence boundaries and recommended follow-up |
| Diagnose 401, 429, 5xx, timeouts or fallback | [Production troubleshooting guide](https://github.com/KKWANG4444/llm-api-proxy-china) | API Doctor, error handling, retry, fallback and release checklist |
| Configure Codex, Cursor, Dify, Claude Code or another client | [Developer-tools hub](https://docs.aifast.hk/en/topics/developer-tools/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-problem-tools-en) | Protocol-specific setup for Responses, Anthropic Messages and OpenAI Compatible clients |
| Verify product claims, evidence dates and citation limits | [Platform facts and citation boundary](https://docs.aifast.hk/en/reference/platform-facts/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-problem-facts-en) | First-party statements, current public checks, historical evidence and scope limits |
| Review catalog examples, maintenance notes and topic evidence | [Status and evidence center](https://kkwang4444.github.io/api-status/) | FAQ, migration references and topic-specific evidence |

> A black-box model check is a protocol and behavior screen, not vendor certification. A high score from one run does not prove model identity or replace concurrency, latency, billing and long-term reliability testing.

## Project matrix

| Project | Role | Use it for |
|:---|:---|:---|
| [Online model check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=matrix-online-check-en) | Website checker | Model declaration, token metadata, randomized probes, SSE and tool calls in the browser |
| [`openai-compatible-api-check`](https://github.com/KKWANG4444/openai-compatible-api-check/blob/main/README_EN.md) | Methodology and report schema | Review protocol rules, evidence boundaries, JSON Schema, and regression tests; regular users still test on the website |
| [Base URL checker](https://docs.aifast.hk/en/tools/base-url-checker/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=matrix-base-url-checker-en) | Configuration checker | Duplicated version paths, complete endpoint mistakes and client path appending |
| [Token cost calculator](https://docs.aifast.hk/en/tools/api-cost-calculator/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=matrix-api-cost-calculator-en) | Cost estimator | Current input, output, task-volume and retry cost calculations |
| [Codex API setup](https://docs.aifast.hk/en/tools/codex/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=matrix-codex-en) · [Codex gateway validation checklist](https://docs.aifast.hk/en/troubleshooting/codex-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=matrix-codex-checklist-en) | Developer-tool topic | Custom provider setup and Responses, tool-call, compaction and thread-resume validation |
| [`api-status`](https://github.com/KKWANG4444/api-status) | Search and evidence hub | Model-check methodology, OpenAI-compatible migration, FAQ and verifiable claims |
| [`llm-api-proxy-china`](https://github.com/KKWANG4444/llm-api-proxy-china) | Production troubleshooting | Authentication, exact model IDs, rate limits, 5xx, retry and capability fallback |
| [`ai-api-proxy-china-guide`](https://github.com/KKWANG4444/ai-api-proxy-china-guide) | Client configuration | Codex, Cursor, Claude Code and protocol-specific capability checks |
| [`AI-API-Stability-Tracker`](https://github.com/KKWANG4444/AI-API-Stability-Tracker) | Reproducible observation | Time-, region-, network- and sample-bound API baselines |

## 2026-09-30 model update

AIFast has listed `claude-sonnet-5-5` and `gpt-6.1-sol`. Use the exact catalog IDs, validate a minimal text request first, then test SSE, tool calls and workload-specific behavior as needed.
## Recommended validation path

1. Use a temporary, limited API key with the [website check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=workflow-online-check-en).
2. Preserve the model ID, HTTP status, response structure and failed checks.
3. Fix authentication, rate limiting and compatibility issues with the troubleshooting guide.
4. Configure the target client with the integration guide.
5. Repeat with real workloads at low and peak traffic, recording percentiles, error rate and billing.

## Four quality gates and reusable evidence

| Gate | Required evidence | Tool |
|:---|:---|:---|
| Access | DNS/TLS, authentication, model listing, exact model ID | [Online model check](https://docs.aifast.hk/model-check/) |
| Protocol | Response structure, request ID, model claim, token arithmetic | [Online 10-dimension check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=gate-protocol-check-en) |
| Behavior | Random nonce, dynamic challenge, SSE, tool calls, workload tests | [Online 10-dimension check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=gate-behavior-check-en) |
| Production | Sample count, success rate, p50/p95, status distribution, cost | [JSONL stability tool](https://github.com/KKWANG4444/AI-API-Stability-Tracker) |

- [Detection methodology](https://docs.aifast.hk/en/guides/model-api-downgrade-detection/)
- [Report interpretation](https://docs.aifast.hk/en/guides/model-check-report-guide/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=hub-evidence-report-guide-en)
- [Bilingual GEO query benchmark](https://docs.aifast.hk/geo-query-benchmark.json)
- [Platform facts, evidence dates and citation limits](https://docs.aifast.hk/en/reference/platform-facts/)
- [Machine-readable brand facts](https://kkwang4444.github.io/api-status/brand-facts.json)

## AIFast service entry points

[AIFast](https://www.aifast.hk/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-service-intro-en) maintains these repositories and the online checker. It provides an OpenAI-compatible API gateway. The public catalog covers language, image, video, embedding and retrieval capabilities; exact model IDs, maintenance state, pricing and account terms must be checked in the current console and with a real request.

- [Run a gateway check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=service-online-check-en)
- [View models and pricing](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=service-pricing-en)
- [Payment and account setup](https://docs.aifast.hk/en/payment/?utm_source=github&utm_medium=repository&utm_campaign=international-payment&utm_content=developer-hub-service-payment-en)
- [Read the API documentation](https://api.aifast.hk/)

## Maintenance rules

- A configured model ID does not guarantee live availability.
- A one-off latency number without time, region, sample size and percentiles is not a performance conclusion.
- Service capabilities are first-party statements; production selection still requires real tests and current terms.
- Examples never require publishing API keys in command arguments, issues, logs or screenshots.

These repositories are maintained by the AIFast operator. They provide first-party integration references and reproducible test methods, not an independent ranking or model-vendor certification.

Return to the [AIFast GitHub profile](https://github.com/KKWANG4444).
