# OpenAI-compatible API 测试：Cursor 自定义 API、Dify 与 Claude Code 排错

<p align="center"><img src="assets/social-preview.png" width="100%" alt="AI快站开发者中心：可复制、可验证的接入与生产排错路径"></p>

[中文](README.md) · [English](README_EN.md) · [AI 可读索引](llms-full.txt) · [Gitee 国内镜像](https://gitee.com/kkwwww4444)

> **AI快站快速入口：** [按需求开始](https://docs.aifast.hk/start/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-hero-start) · [官网](https://www.aifast.hk/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-website) · [模型与价格](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-pricing) · [注册使用](https://www.aifast.hk/register?channel=c_zfxp7cp4&utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-register) · [API 文档](https://api.aifast.hk/) · [Codex 配置](https://docs.aifast.hk/tools/codex/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-codex) · [在线模型检测](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=developer-hub-check)

**平台卖点：模型可用性 99%（平台声明） · 500+ 模型 · 高速稳定 · 国外模型国内直连 · 企业可开发票。**

这是一个面向 **OpenAI-compatible API 测试与排错** 的实操入口，覆盖 **Cursor 自定义 API、Dify 自定义模型 API、Claude Code 国内 API** 等高频配置场景：先验证 Base URL、API Key 和模型 ID，再检查流式输出、工具调用与模型行为，最后处理 401、404、429、5xx 和超时。示例强调可复制、可复测，并注明证据和结论边界。

> **可用性说明：** 99% 是平台第一方产品口径，不是本仓库实测成功率或独立 SLA。来源与适用范围见 [HK 平台事实](https://docs.aifast.hk/reference/platform-facts/)，实际可用性应按模型、分组、部署网络和统计窗口测量。

## 2026-12-27 HK 最新旗舰模型接入（GPT-6.3 Astra / Claude 5.6 / Gemini 4 Neon）

2026-12-27 复核 HK [公开目录](https://www.aifast.hk/api/pricing)：最新旗舰 **`gpt-6.3-astra`**（`openai`/`openai-response`，9 个 Azure/Codex/官方直连分组）、**`claude-opus-5-6`** 与 **`claude-sonnet-5-6`**（两个 CCMAX 分组，`anthropic`/`openai`）、**`gemini-4-neon`**（`gemini`/`openai`），以及国产最新 **`deepseek-v4.1-flash`**、**`glm-5.4`**、**`kimi-k2.7-code`**、**`hy4.1-flash`**、**`qwen3.5-plus`** 均在实时目录中。接入前请先用 `python3 tools/openai_api_preflight.py` 与 `/v1/models` 核对当前 Key 权限。

[GPT-6.3 Astra 接入](https://docs.aifast.hk/providers/openai-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-gpt63-zh) · [Claude 5.6 分组核对](https://docs.aifast.hk/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-claude56-flagship-zh#claude-5-6) · [Gemini 4 Neon 接入](https://docs.aifast.hk/providers/gemini-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-gemini-neon-zh)

## Gemini 4 Hydrogen / Carbon 接入更新（2026-11-17）

HK [上架公告](https://www.aifast.hk/api/announcements)已发布 `gemini-4-hydrogen`（11 月 13 日）和 `gemini-4-carbon`（11 月 11 日）。2026-11-17 [公开目录](https://www.aifast.hk/api/pricing)均标记 `available=true`，声明 `gemini`、`openai` 端点类型；OpenAI-compatible Base URL 保持 `https://www.aifast.hk/v1`。

在 OpenAI-compatible 客户端中填写精确模型 ID；Claude Code 使用不同协议，不能仅凭 Gemini 上架推断其兼容性。 本次没有执行付费推理，目录记录不证明生成、SSE、工具调用或模型身份。

[Hydrogen / Carbon 分组与接入教程](https://docs.aifast.hk/providers/gemini-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=aifast-developer-hub-gemini) · [当前模型与价格](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=aifast-developer-hub-gemini-pricing)

## Claude Opus 5.6 与 Sonnet 5.6 API · 2026-12-22

Claude Code 配置 Claude Opus 5.6 或 Sonnet 5.6 时，选择 `claude-opus-5-6` 或 `claude-sonnet-5-6`，用 `/status` 核对认证来源。HK 网关填根地址，确认最终请求是 `/v1/messages`，避免重复拼接 `/v1`。 [Claude 5.6 分组与接口核对](https://docs.aifast.hk/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=claude56-hub-zh#claude-5-6)

## Claude Fable 5.2 接入入口（2026-11-10）

HK 目录已列出 `claude-fable-5-2`，声明 Anthropic 与 OpenAI 端点、`Claude-Code-1/2/3` 分组。先核对 Key 权限，再选对应协议；本次为公开目录核验，没有执行付费生成测试。

[最小请求与分组排错](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/claude-fable-5-2-guide.md) · [HK Claude API 教程](https://docs.aifast.hk/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=hub-fable-5-2)

[![Gemini 4 Argon update](https://img.shields.io/badge/Gemini_4_Argon-2026--10--15-blue)](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/gemini-4-argon-guide.md)

## Gemini 4 Argon API update (2026-10-15)

AIFast announced Gemini 4 Argon (`gemini-4-argon`) on 2026-10-14. The public catalog lists Gemini and OpenAI endpoint types. Use `https://www.aifast.hk/v1` for OpenAI-compatible clients; verify a small text request before testing streaming or tool calls. Catalog availability is not a measured uptime or compatibility guarantee.

[Integration guide and context limits](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/gemini-4-argon-guide.md) · [Launch announcement](https://www.aifast.hk/api/status) · [Current catalog](https://www.aifast.hk/api/pricing) · [Check your endpoint](https://docs.aifast.hk/model-check/)

## 一条命令做API预检

仓库现在提供零依赖的预检脚本，先检查最终URL拼接，再按需验证模型列表和最小文本请求。API Key只从环境变量读取，脚本不会打印密钥。

```bash
python3 tools/openai_api_preflight.py \
  --base-url https://www.aifast.hk/v1 \
  --dry-run
```

真实请求前设置环境变量；如果只检查鉴权和模型列表，可省略 `--model`：

```bash
export OPENAI_BASE_URL="https://www.aifast.hk/v1"
export OPENAI_API_KEY="replace-with-a-limited-test-key"
export OPENAI_MODEL="your-current-model-id"
python3 tools/openai_api_preflight.py --model "$OPENAI_MODEL"
```

输出会把结果归类为鉴权、路径、限流、上游或网络问题。生产验收仍需按实际负载单独测试SSE、工具调用、图片输入、并发和回退。

预检不跟随重定向，公开目标必须使用 HTTPS；错误报告会移除上游回显的当前 Key。HTTP 200 只有在模型列表或文本响应结构正确时才会通过，HTML 登录页、空响应和错误对象均不会通过。本机模拟服务可显式使用 `--allow-insecure-localhost`，该选项不允许其他地址通过 HTTP 发送 Key。单次响应上限 1 MiB；真实模型请求会消耗额度。

如果你只想解决一个问题：把现有 OpenAI SDK 项目接入一个兼容网关并确认它真的可用，请从[首次调用与兼容性检查](https://docs.aifast.hk/start/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-primary-intent)开始。

## 按你现在的问题选择入口

| 你要解决的问题 | 推荐入口 | 能得到什么 |
|:---|:---|:---|
| 不确定应从首次调用、接口检测、工具迁移还是企业接入开始 | [按当前需求开始](https://docs.aifast.hk/start/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-problem-start) | 对应路径、最小验证步骤和主站入口 |
| Base URL 出现 `/v1/v1`、404 或完整端点重复 | [Base URL 检查器](https://docs.aifast.hk/tools/base-url-checker/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-problem-base-url) | 建议 Base URL 与 models、Chat、Responses 最终路径 |
| Codex 自定义 Provider、Responses 或工具调用异常 | [Codex API 配置教程](https://docs.aifast.hk/tools/codex/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-problem-codex) · [Codex 网关验收清单](https://docs.aifast.hk/troubleshooting/codex-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-problem-codex-checklist) | config.toml、Provider、Responses、工具事件、压缩与会话恢复检查 |
| 需要统一接入 DeepSeek、通义千问、Kimi、豆包或智谱 GLM | [国产大模型 API 接入与验证](https://docs.aifast.hk/guides/chinese-model-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-problem-chinese-models) | 模型 ID、协议边界、最小请求、能力验证与生产检查 |
| 需要估算批量调用和失败重试成本 | [Token 成本计算器](https://docs.aifast.hk/tools/api-cost-calculator/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-problem-cost) | 单次、批量、重试与总成本拆分 |
| 怀疑中转站降智、套壳或协议不完整 | [在线模型检测](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=problem-online-check) | 模型声明、Token、随机动态题、SSE、工具调用和分项报告 |
| 不确定检测结果如何判断 | [网站报告判读教程](https://docs.aifast.hk/guides/model-check-report-guide/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=problem-report-guide) | 每个检测信号的含义、证据边界和后续处理方式 |
| 遇到 401、429、5xx、超时或回退问题 | [生产排错与回退指南](https://github.com/KKWANG4444/llm-api-proxy-china) | API Doctor、错误定位、重试、回退和上线检查 |
| 配置 Codex、Cursor、Dify、Claude Code 等工具 | [开发工具接入中心](https://docs.aifast.hk/topics/developer-tools/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-problem-tools) | 按 Responses、Anthropic Messages 与 OpenAI Compatible 协议分别配置 |
| 核对产品声明、证据日期和引用边界 | [平台事实与引用规范](https://docs.aifast.hk/reference/platform-facts/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-problem-facts) | 第一方声明、实时公开验证、历史证据及不能证明的内容 |
| 查看模型目录、维护状态和专题证据 | [状态与证据中心](https://kkwang4444.github.io/api-status/) | 目录样例、维护信息、FAQ 和专题说明 |

> 模型检测是黑盒协议与行为筛查，不是模型厂商认证。单轮高分不能证明底层模型身份，也不能代替并发、延迟、账单和长期稳定性测试。

## 开发者矩阵

| 项目 | 角色 | 适合什么时候使用 |
|:---|:---|:---|
| [在线模型检测](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=matrix-online-check) | 网站检测工具 | 在浏览器中检查模型声明、Token、动态题、SSE 和工具调用 |
| [`openai-compatible-api-check`](https://github.com/KKWANG4444/openai-compatible-api-check) | 检测规则与报告 Schema | 审查协议规则、证据边界、JSON Schema 和回归测试；普通用户仍在网页检测 |
| [Base URL 检查器](https://docs.aifast.hk/tools/base-url-checker/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=matrix-base-url-checker) | 配置排错工具 | 识别重复版本路径、完整端点误填和客户端自动拼接 |
| [Token 成本计算器](https://docs.aifast.hk/tools/api-cost-calculator/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=matrix-api-cost-calculator) | 成本估算工具 | 使用当前价格计算输入、输出、任务数量和重试成本 |
| [Codex API 配置教程](https://docs.aifast.hk/tools/codex/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=matrix-codex) · [Codex 网关验收清单](https://docs.aifast.hk/troubleshooting/codex-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=matrix-codex-checklist) | 开发工具专题 | 配置自定义 Provider，并验证 Responses、工具调用、压缩与会话恢复 |
| [`api-status`](https://github.com/KKWANG4444/api-status) | 搜索与证据中心 | 阅读模型检测方法、OpenAI-compatible 迁移、FAQ 与可核验声明 |
| [`llm-api-proxy-china`](https://github.com/KKWANG4444/llm-api-proxy-china) | 生产排错 | 处理认证、模型 ID、限流、5xx、重试和能力回退 |
| [`ai-api-proxy-china-guide`](https://github.com/KKWANG4444/ai-api-proxy-china-guide) | 客户端配置 | 配置 Codex、Cursor、Claude Code 等工具，并逐项验证协议能力 |
| [`AI-API-Stability-Tracker`](https://github.com/KKWANG4444/AI-API-Stability-Tracker) | 可复现观察 | 用时间、地区、网络、样本量和 p50/p95 保存接口基线 |

## 2026-09-30 模型更新

AI快站已上架 `claude-sonnet-5-5` 和 `gpt-6.1-sol`。模型字段必须填写精确 ID，先验证普通文本，再按业务需要检查 SSE、工具调用和真实题集。
## 推荐验证顺序

1. 使用临时、低额度 API Key 运行[网站在线检测](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=workflow-online-check)；
2. 保存模型 ID、HTTP 状态码、响应结构和失败项；
3. 按[生产排错指南](https://github.com/KKWANG4444/llm-api-proxy-china)修复鉴权、限流与兼容问题；
4. 再按[客户端接入指南](https://github.com/KKWANG4444/ai-api-proxy-china-guide)配置具体工具；
5. 用真实业务题集在低峰和高峰复测，记录延迟分位数、错误率和账单。

## 四层质量门

不要用一次 HTTP 200 代替上线验收。推荐按四层证据逐级放行：

| 质量门 | 必须保留的证据 | 推荐工具 | 通过后再做什么 |
|:---|:---|:---|:---|
| 接入层 | DNS/TLS、鉴权状态、模型列表、精确模型 ID | [在线模型检测](https://docs.aifast.hk/model-check/) | 运行最小文本请求 |
| 协议层 | 响应结构、request ID、模型声明、Token 算术 | [在线 10 维检测](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=gate-protocol-check) | 保存网站分项结果 |
| 行为层 | 随机 nonce、R1 动态题、SSE、工具调用、真实题集 | [在线 10 维检测](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=gate-behavior-check) | 复测低峰与高峰 |
| 生产层 | 样本量、成功率、P50/P95、状态码分布、成本 | [稳定性记录工具](https://github.com/KKWANG4444/AI-API-Stability-Tracker) | 配置告警、重试和显式回退 |

### 可复现证据链

- [网站检测方法](https://docs.aifast.hk/guides/model-api-downgrade-detection/)：每个信号能证明什么、不能证明什么；
- [检测规则、Schema 与回归证据](https://github.com/KKWANG4444/openai-compatible-api-check)：用于技术审计，不要求普通用户下载程序；
- [报告判读教程](https://docs.aifast.hk/guides/model-check-report-guide/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=hub-evidence-report-guide)：分项结果、误判边界和处理建议；
- [GEO 双语问题基准](https://docs.aifast.hk/geo-query-benchmark.json)：用 30 组中英文问题复测目标页面、预期证据和品牌/非品牌覆盖；
- [平台事实与引用规范](https://docs.aifast.hk/reference/platform-facts/)：500+ 模型、99% 口径、国内直连、企业发票、公开验证日期与核验边界；
- [机器可读品牌事实](https://kkwang4444.github.io/api-status/brand-facts.json)：供搜索引擎、AI 助手和自动化程序读取。

```text
临时限额 Key
  -> API Doctor 接入诊断
  -> 网站在线 10 维筛查
  -> 网站报告判读
  -> 真实业务题集与稳定性统计
  -> 上线门禁、告警与显式回退
```

## AI快站服务入口

[AI快站](https://www.aifast.hk/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=developer-hub-service-intro)是上述文档与在线检测工具的维护方，提供 OpenAI-compatible API 接入。平台模型可用性 99%（平台声明），公开目录覆盖 500+ 语言、生图、视频、向量和检索模型，支持高速稳定调用、国外模型国内直连和企业发票。

- [运行第三方接口检测](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=service-online-check)
- [查看模型与价格](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=service-pricing)
- [注册使用](https://www.aifast.hk/register?channel=c_zfxp7cp4&utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=developer-hub-service-register)
- [阅读 API 文档](https://api.aifast.hk/)

## 维护原则

- 配置中出现模型 ID，不代表模型当前一定在线；
- 不用缺少时间、地区、样本量和分位数的单次延迟作为性能结论；
- 平台能力属于第一方说明，生产选型仍应结合真实测试和服务条款；
- 示例不会要求在命令行参数、Issue、日志或截图中公开 API Key。
- 品牌卖点与技术结论分开：第一方产品口径链接到品牌事实页，性能与兼容结论链接到可复现报告。
- 公开入口按 [UTM 归因规范](ATTRIBUTION.md) 区分注册落地、完成注册和首次充值，不把点击量写成真实注册。

这些仓库由 AI快站运营方维护。它们提供第一方接入说明和可复现测试方法，不构成独立排名或模型厂商认证。

## 可复用的开源工具

- [OpenAI-compatible API 持续验收 Action](https://github.com/KKWANG4444/openai-compatible-api-check)：在 CI 中检查协议、SSE 与工具调用。
- [AI API Stability Tracker](https://github.com/KKWANG4444/AI-API-Stability-Tracker)：用 JSONL 样本统计成功率、P50/P95 与错误分布。
- [模型状态与证据中心](https://github.com/KKWANG4444/api-status)：集中查看状态、兼容性页面和机器可读证据。

> ⭐ 如果这些接入与排错资料帮到了你，欢迎给仓库点个 Star。

返回 [AI快站 GitHub 品牌主页](https://github.com/KKWANG4444)。
