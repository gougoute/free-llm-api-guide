# 2026 年养虾（OpenClaw）必备：25+ 免费 LLM API 总整理

> 更多 AI 工具、技术教程与资源讨论，欢迎访问 **[2AM 资源库](https://www.2am.la)** —— 凌晨两点，互联网仍未入眠。

[![2AM资源库](https://img.shields.io/badge/更多资源-2AM资源库-blue?style=flat-square)](https://www.2am.la)
[![OpenClaw](https://img.shields.io/badge/适用场景-OpenClaw%20养虾-green?style=flat-square)](https://www.2am.la/t/hukan)

---

## 目录

- [前言](#前言)
- [OpenRouter：多模型整合神器](#openrouter多模型整合神器)
- [Google AI Studio：Gemini 官方入口](#google-ai-studiogemini-官方入口)
- [NVIDIA NIM：官方推理平台](#nvidia-nim官方推理平台)
- [Mistral：开源模型强者](#mistral开源模型强者)
- [HuggingFace Inference](#huggingface-inference)
- [Vercel AI Gateway](#vercel-ai-gateway)
- [Cerebras 与 Groq：高性能推理](#cerebras-与-groq高性能推理)
- [Cohere](#cohere)
- [GitHub Models](#github-models)
- [Cloudflare Workers AI](#cloudflare-workers-ai)
- [Google Cloud Vertex AI](#google-cloud-vertex-ai)
- [试用金型平台总表](#试用金型平台总表)
- [选型建议](#选型建议)
- [相关资源](#相关资源)

---

## 前言

**OpenClaw**（俗称「养虾」）近年在海内外爆火——它不只是聊天机器人，而是能挂在你电脑上、对接 Telegram 和各种指令、背后串联大语言模型帮你**真正执行任务**的 AI Agent。

但养虾成本不低：完整配置初期 Token 消耗极高，一晚上烧掉几十美元并不罕见。为了帮大家省钱，本文整理了 **25+ 家提供免费 LLM API** 的厂商，适合测试、PoC 甚至跑小型服务。

> 💡 **温馨提示**：免费方案通常有速率或额度限制，不能当无限资源用。但用来测试 OpenClaw、做原型验证，往往已经够用。

如果你在配置 OpenClaw 时遇到账号、网络或工具链问题，可以在 [2AM 资源库](https://www.2am.la) 的社区里搜索相关讨论，常有佬友分享最新可用方案。

---

## OpenRouter：多模型整合神器

想一次测多种模型，优先推荐 **OpenRouter**——把众多模型整合成单一 API 入口，OpenClaw 接它非常适合做模型对比。

| 项目 | 说明 |
|------|------|
| 免费额度 | 所有免费模型共用额度池 |
| 速率限制 | 约 20 RPM |
| 每日请求 | 约 50 requests/day |
| 充值加成 | 终身充值 $10 可提升至 1,000 requests/day |
| Token 月额度 | 无，但受 RPM / RPD 限制 |
| 信用卡 | 不需要 |

- 官网：https://openrouter.ai
- 额度说明：https://openrouter.ai/docs/api-reference/limits

**优点**：切换模型方便  
**缺点**：免费层仅适合测试

---

## Google AI Studio：Gemini 官方入口

Google AI Studio 提供 Gemini、Gemma 等模型 API。免费层按模型分别计算 RPM / TPM / RPD，无需信用卡即可获取 API Key（政策可能随地区调整）。

### 免费模型额度总表

| 模型名称 | TPM（每分钟 Token） | RPM（每分钟请求） | RPD（每日请求） |
|----------|---------------------|-------------------|-----------------|
| Gemini 3 Flash | 250,000 | 5 | 20 |
| Gemini 2.5 Flash | 250,000 | 5 | 20 |
| Gemini 2.5 Flash-Lite | 250,000 | 10 | 20 |
| Gemma 3 27B Instruct | 15,000 | 30 | 14,400 |
| Gemma 3 12B Instruct | 15,000 | 30 | 14,400 |
| Gemma 3 4B Instruct | 15,000 | 30 | 14,400 |
| Gemma 3 1B Instruct | 15,000 | 30 | 14,400 |

> Flash 系列 RPD 仅 20，适合轻量任务；Gemma 系列 RPD 高达 14,400，更适合高频调用。

---

## NVIDIA NIM：官方推理平台

NVIDIA 提供免费推理服务（需手机验证）。

| 项目 | 说明 |
|------|------|
| 速率 | 约 40 RPM |
| 验证 | 需手机验证 |
| 每日总量 | 不强调上限 |
| Context | 多数模型有限制 |

适合体验 NVIDIA 生态模型；长对话或大 context 需注意模型限制。

---

## Mistral：开源模型强者

Mistral 有两条产品线：

### La Plateforme（实验性免费）

- 每模型 1 request/秒，高 TPM
- 每月有 token cap（依官方说明）
- 需手机验证，且可能需同意数据用于训练

### Codestral（代码向）

- 约 30 RPM，约 2,000 requests/day
- 偏代码模型，需手机验证
- **OpenClaw 做代码任务时值得尝试**

---

## HuggingFace Inference

HuggingFace Serverless 推理提供少量免费额度（约 **$0.10/月** 等值），支持大量社区模型。

| 项目 | 说明 |
|------|------|
| 免费额度 | 每月约 $0.10 推理 credit |
| 用完 | 即停 |
| RPM | 不限，但 credit 很少 |
| 模型限制 | Serverless ≤ 10GB |

优点：模型极多；缺点：免费额度偏少。

---

## Vercel AI Gateway

Vercel 提供每月 **$5** 免费额度，可作为统一模型路由层。

- 官网：https://vercel.com/docs/ai-gateway
- 定价：https://vercel.com/docs/ai-gateway/pricing

已在 Vercel 生态内的项目接入成本最低。

---

## Cerebras 与 Groq：高性能推理

两者都是高性能推理平台，免费额度因模型而异——小模型每日请求上限高，大模型则低很多。

### Cerebras

- 每模型 RPM 不同
- 每日请求上限常见 14,400
- 有 Token/分钟限制

### Groq

- 每模型有 RPM / RPD
- 小模型每日上限高，大模型每日上限低
- 跑大量请求时，小模型往往更划算

---

## Cohere

| 项目 | 说明 |
|------|------|
| RPM | 20 |
| 每月请求 | 1,000 |
| 模型 | 多模型共用 |

适合轻量应用；做产品级服务很快会不够用。

---

## GitHub Models

额度依 **Copilot 订阅等级** 而定：

- 免费用户 token 很少
- 偏 GitHub 内原型测试用途

---

## Cloudflare Workers AI

| 项目 | 说明 |
|------|------|
| 免费额度 | 每日 10,000 neurons |
| 计费 | 按计算单元消耗 |
| 场景 | 边缘环境部署 AI 任务 |

---

## Google Cloud Vertex AI

部分模型在 Preview 期间提供免费请求上限——多为**暂时性福利**，不宜作为长期免费来源。

---

## 试用金型平台总表

以下平台提供一次性或限时试用金，适合短期压测：

| Provider | 免费 / 试用额度 | 使用期限 | 其他要求 | 可用模型 |
|----------|-----------------|----------|----------|----------|
| Fireworks | $1 | 未标示 | — | Various open models |
| Baseten | $30 | 未标示 | 依算力时间计费 | Any supported model |
| Nebius | $1 | 未标示 | — | Various open models |
| Novita | $0.5 | 1 年 | — | Various open models |
| AI21 | $10 | 3 个月 | — | Jamba family |
| Upstage | $10 | 3 个月 | — | Solar Pro / Solar Mini |
| NLP Cloud | $15 | 未标示 | 需手机验证 | Various open models |
| 阿里云国际 Model Studio | 每模型 1,000,000 tokens | 未标示 | — | Qwen 等 |
| Modal | $5/月（注册）$30/月（绑卡） | 每月 | 依算力计费 | Any supported model |
| Inference.net | $1 / $25（回覆 survey） | 未标示 | 需回覆调查信 | Various open models |
| Hyperbolic | $1 | 未标示 | — | 见下方清单 |
| SambaNova Cloud | $5 | 3 个月 | — | 见下方清单 |
| Scaleway Generative APIs | 1,000,000 free tokens | 未标示 | — | 见下方清单 |

### Hyperbolic 可用模型

DeepSeek V3、Llama 3.1/3.2/3.3 系列、Qwen2.5 / Qwen3 系列、Pixtral 12B、openai/gpt-oss 系列等。

### SambaNova Cloud 可用模型

Llama 3.1/3.3/4、DeepSeek R1/V3 系列、Qwen3、Whisper-Large-v3、openai/gpt-oss-120b 等。

### Scaleway Generative APIs 可用模型

Gemma 3 27B、Llama 3.1/3.3、Mistral Nemo、DeepSeek R1 Distill、qwen3 系列、gpt-oss-120b 等。

---

## 选型建议

| 使用场景 | 推荐平台 |
|----------|----------|
| OpenClaw 多模型对比 | OpenRouter |
| 高频轻量调用 | Groq / Cerebras（小模型） |
| Google 生态 / Gemini | Google AI Studio |
| 代码 Agent | Mistral Codestral |
| 边缘部署 | Cloudflare Workers AI |
| 短期大额试用 | Baseten / Modal / SambaNova |
| GitHub 内快速验证 | GitHub Models |

---

## 相关资源

- 📚 **持续更新**：免费 API 政策变动频繁，建议 Star 本仓库并关注 [2AM 资源库](https://www.2am.la) 获取社区最新情报
- 💬 **交流讨论**：[2AM 资源库 · 胡侃乱聊](https://www.2am.la/t/hukan) — AI、OpenClaw、开发工具相关话题
- 🎮 **更多教程**：[2AM 资源库 · 资源宝库](https://www.2am.la/t/ziyuanbaoku) — 工具、教程与实用发现

---

## 免责声明

- 各平台免费政策随时可能调整，使用前请以**官方文档**为准
- 请勿将免费 API 用于生产环境关键业务
- 敏感数据请仔细阅读各平台 Terms of Service
- 本文仅供学习交流，不构成任何商业建议

---

## License
如果本文对你有帮助，欢迎 **Star ⭐** 本仓库，也欢迎来 [2AM 资源库](https://www.2am.la) 一起交流。
