# Chapter 01: 9Router Introduction

> **9Router ဆိုတာ ဘာလဲ၊ ဘာကြောင့် လိုအပ်သလဲ၊ ဘယ်လို အလုပ်လုပ်သလဲ**

---

## 1.1 9Router ဆိုတာ ဘာလဲ

9Router သည် **open-source AI router** တစ်ခုဖြစ်ပြီး AI coding tools များ (Claude Code, Cursor, Codex, Cline, Copilot, OpenClaw အစရှိသဖြင့်) ကို AI providers 40+ ခုနှင့် models 100+ ခုသို့ **smart routing** ပြုလုပ်ပေးပါသည်။

### 9Router ၏ အဓိက ရည်ရွယ်ချက်

9Router ကို ဖန်တီးရခြင်း၏ အဓိက ရည်ရွယ်ချက်မှာ **AI coding workflow ကို မရပ်တန့်ဘဲ ဆက်လက် လုပ်ဆောင်နိုင်ရန်** ဖြစ်ပါသည်။

ယနေ့ခေတ်မှာ AI coding tools များကို အသုံးပြုသော developer များ ကြုံတွေ့နေရသော ပြဿနာများ:

- **Subscription quota** ကုန်သွားပါက coding ရပ်သွားခြင်း
- **Rate limits** ကြောင့် အလုပ်လုပ်နေရင်း ရပ်တန့်သွားခြင်း
- **Tool outputs** (git diff, grep, ls) များကြောင့် tokens အများကြီး ကုန်ခြင်း
- Provider တစ်ခုချင်းစီအတွက် **API keys** အများကြီး စီမံရခြင်း
- Providers များကြား **manual switching** လုပ်ရခြင်း

### 9Router က ဘယ်လို ဖြေရှင်းပေးသလဲ

| ပြဿနာ | 9Router ၏ ဖြေရှင်းချက် |
|---------|------------------------|
| Subscription quota ကုန်ခြင်း | Auto-fallback: Subscription → Cheap → Free |
| Token အလွန်အမင်း ကုန်ခြင်း | RTK Token Saver — 20-40% ချွေတာ |
| Rate limits | Multi-account round-robin |
| Manual switching | Smart 3-tier automatic routing |
| Output tokens များခြင်း | Caveman Mode — 65% output token ချွေတာ |

---

## 1.2 ဘာကြောင့် 9Router ကို သုံးသင့်သလဲ

### Token ချွေတာခြင်း

9Router ၏ **RTK Token Saver** သည် tool_result content များကို LLM သို့ မပို့မီ **smart compression** ပြုလုပ်ပေးပါသည်။

**ဥပမာ:**
```
Without RTK: 47K tokens sent to LLM
With RTK:    28K tokens sent to LLM   (40% saved · same context · same answer)
```

RTK က ဘယ် tool outputs တွေကို compress လုပ်ပေးသလဲ:
- `git diff` outputs
- `grep` results
- `find` results
- `ls` and `tree` outputs
- Log dumps
- Deduplication of repeated content

### Auto-Fallback System

Provider တစ်ခု မအောင်မြင်ပါက (quota ကုန်ခြင်း, rate limit, error) 9Router က အလိုအလျောက် နောက် provider သို့ switch လုပ်ပေးပါသည်။

**3-Tier Fallback:**
1. **Tier 1 (SUBSCRIPTION)** — Claude Code, Codex, GitHub Copilot subscriptions
2. **Tier 2 (CHEAP)** — GLM ($0.6/1M tokens), MiniMax ($0.2/1M tokens)
3. **Tier 3 (FREE)** — Kiro AI, OpenCode Free, Vertex AI ($300 credits)

### Universal Compatibility

9Router သည် **OpenAI-compatible API format** ကို အသုံးပြုပြီး အောက်ပါ tools များ အားလုံးနှင့် တွဲဖက် အသုံးပြုနိုင်ပါသည်:

- Claude Code
- Cursor
- Codex
- Cline
- Copilot
- OpenClaw
- Antigravity
- OpenCode
- Continue
- Roo
- Kilo Code
- Droid

---

## 1.3 9Router Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Client Layer                          │
│  Claude Code │ Cursor │ Codex │ Cline │ Copilot │ ...   │
└──────────────────────────┬──────────────────────────────┘
                           │
                           │ HTTP Request
                           │ (OpenAI format)
                           ↓
┌─────────────────────────────────────────────────────────┐
│                  9Router Core                            │
│                                                          │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────┐ │
│  │ RTK Token   │  │ Format       │  │ Quota          │ │
│  │ Saver       │  │ Translation  │  │ Tracking       │ │
│  └─────────────┘  └──────────────┘  └────────────────┘ │
│                                                          │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────┐ │
│  │ Fallback    │  │ Multi-Account│  │ Token          │ │
│  │ Engine      │  │ Round-Robin  │  │ Refresh        │ │
│  └─────────────┘  └──────────────┘  └────────────────┘ │
└──────────────────────────┬──────────────────────────────┘
                           │
                           │ Provider API Call
                           ↓
┌─────────────────────────────────────────────────────────┐
│                Provider Layer                            │
│                                                          │
│  [Subscription]  [Cheap]           [Free]               │
│  Claude Code     GLM ($0.6/1M)    Kiro AI              │
│  Codex           MiniMax ($0.2/1M) OpenCode Free       │
│  GitHub Copilot                    Vertex AI ($300)     │
│  Cursor          OpenRouter                             │
│  OpenAI          DeepSeek                               │
│  Anthropic       Groq                                   │
│  ...             ...                                    │
└─────────────────────────────────────────────────────────┘
```

### Request Flow

1. **Client** က request ကို `http://localhost:20128/v1` သို့ ပို့သည်
2. **RTK Token Saver** က tool_result content ကို compress လုပ်သည်
3. **Format Translation** က request format ကို target provider format သို့ ပြောင်းပေးသည်
4. **Fallback Engine** က available provider ကို ရွေးချယ်သည်
5. **Provider** သို့ request ပို့ပြီး response ကို ပြန်ရယူသည်
6. **Response** ကို client format သို့ ပြောင်းပြီး ပြန်ပို့သည်

---

## 1.4 Supported Providers Overview

### OAuth Providers (Subscription)

| Provider | Models | Authentication |
|----------|--------|----------------|
| Claude Code | Claude Sonnet, Opus | OAuth |
| Codex | GPT-4o, GPT-4 | OAuth |
| GitHub Copilot | GPT-4o, Claude | OAuth |
| Cursor | Claude, GPT-4 | OAuth |
| Antigravity | Various | OAuth |

### Free Providers

| Provider | Models | Notes |
|----------|--------|-------|
| Kiro AI | Claude Sonnet 4.5, GLM-5, MiniMax | Unlimited FREE |
| OpenCode Free | Auto-fetch models | No auth needed |
| Vertex AI | Gemini 3 Pro, GLM-5, DeepSeek | $300 free credits |

### API Key Providers (40+)

OpenRouter, GLM, Kimi, MiniMax, OpenAI, Anthropic, Gemini, DeepSeek, Groq, xAI, Mistral, Perplexity, Together AI, Fireworks, Cerebras, Cohere, NVIDIA, SiliconFlow, Nebius, Chutes, Hyperbolic နှင့် အခြားသော providers များ ပါဝင်ပါသည်။

---

## 1.5 Key Features Summary

| Feature | ရှင်းလင်းချက် | အကျိုးကျေးဇူး |
|---------|--------------|----------------|
| RTK Token Saver | Tool output compression | 20-40% input token ချွေတာ |
| Headroom Token Saver | External /v1/compress proxy | ထပ်မံ token ချွေတာ |
| Caveman Mode | Terse reply injection | 65% output token ချွေတာ |
| Ponytail | "Lazy senior dev" prompt | Minimal code output |
| 3-Tier Fallback | Auto provider switching | မရပ်တန့်ဘဲ coding |
| Quota Tracking | Real-time token count | Subscription value maximize |
| Format Translation | OpenAI ↔ Claude ↔ Gemini | Universal compatibility |
| Multi-Account | Round-robin accounts | Load balancing |
| Auto Token Refresh | OAuth token refresh | Manual re-login မလို |
| Custom Combos | Model combinations | Fallback စိတ်ကြိုက် |
| Request Logging | Debug mode logs | Issue troubleshooting |
| Cloud Sync | Cross-device config | နေရာတိုင်းမှာ တူညီသော setup |
| Usage Analytics | Token & cost tracking | Spending optimization |

---

**နောက် chapter:** [[Chapter-02-Installation]] — Installation & Setup
