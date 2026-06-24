# Chapter 03: Basic Configuration

> **Provider connection, model selection, endpoint settings, basic token management**

---

## 3.1 Environment Variables

9Router ကို `.env` file ဖြင့် configure လုပ်နိုင်ပါသည်။

### .env.example

```bash
# Server port
PORT=20128

# Base URL (client များအတွက်)
NEXT_PUBLIC_BASE_URL=http://localhost:20128

# API keys (optional — dashboard မှလည်း ထည့်နိုင်)
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_API_KEY=AIza...
```

### .env.example မှ .env ကူးယူခြင်း

```bash
cp .env.example .env
```

---

## 3.2 Provider Configuration

### Dashboard မှ Provider ထည့်ခြင်း

1. `http://localhost:20128/dashboard` ဖွင့်ပါ
2. **Providers** tab သို့ သွားပါ
3. **Add Provider** နှိပ်ပါ
4. Provider type ရွေးပါ:
   - **OAuth** — Claude Code, Codex, Cursor, GitHub Copilot
   - **Free** — Kiro AI, OpenCode Free, Vertex AI
   - **API Key** — OpenRouter, OpenAI, Anthropic, etc.
5. API key သို့မဟုတ် OAuth credentials ထည့်ပါ
6. **Save** နှိပ်ပါ

### Model Selection

Provider connect ပြီးနောက် available models များ ပေါ်လာပါမည်:

```
# Kiro AI မှ available models:
kr/claude-sonnet-4.5
kr/glm-5
kr/minimax

# OpenRouter မှ available models:
or/anthropic/claude-3.5-sonnet
or/openai/gpt-4o
or/google/gemini-pro
```

---

## 3.3 Endpoint Configuration

### Dashboard → Endpoint Settings

| Setting | Default | ရှင်းလင်းချက် |
|---------|---------|--------------|
| **RTK Token Saver** | ON | Tool output compression |
| **Caveman Mode** | OFF | Terse reply injection |
| **Ponytail** | OFF | Minimal code output |
| **Headroom** | OFF | External compression proxy |
| **Debug Logging** | OFF | Request/response logging |

---

## 3.4 API Key Management

### Dashboard မှ API Key ကြည့်ခြင်း

1. Dashboard → **Settings** → **API Keys**
2. သင့် API key ကို copy ယူပါ
3. CLI tool settings မှာ ထည့်ပါ

### Custom API Key သတ်မှတ်ခြင်း

Dashboard မှာ custom API key တစ်ခု သတ်မှတ်နိုင်ပြီး ဒါကို သင့် CLI tools များမှာ ထည့်သွင်း အသုံးပြုနိုင်ပါသည်။

---

## 3.5 Model Prefix System

9Router မှာ providers များကို **prefix system** ဖြင့် ခွဲခြားထားပါသည်:

| Prefix | Provider |
|--------|----------|
| `kr/` | Kiro AI |
| `oc/` | OpenCode Free |
| `cc/` | Claude Code |
| `cx/` | Codex |
| `gh/` | GitHub Copilot |
| `cu/` | Cursor |
| `or/` | OpenRouter |
| `glm/` | GLM |
| `mm/` | MiniMax |

**ဥပမာ:** `kr/claude-sonnet-4.5` ဆိုတာ Kiro AI provider မှ Claude Sonnet 4.5 model ကို ရည်ညွှန်းပါသည်။

---

## 3.6 Cloud Sync

9Router သည် configuration ကို devices များကြား sync လုပ်ပေးပါသည်။

1. Dashboard → **Settings** → **Cloud Sync**
2. Sync enable လုပ်ပါ
3. Same account ဖြင့် အခြား device မှာ login ပါ
4. Configuration automatic sync ဖြစ်ပါမည်

---

## 3.7 Basic Troubleshooting

| ပြဿနာ | ဖြေရှင်းချက် |
|--------|-------------|
| Port 20128 မသုံးနိုင် | `.env` မှာ PORT ပြောင်းပါ |
| Provider connect မရ | API key စစ်ဆေးပါ |
| Models မပေါ် | Provider reconnect လုပ်ပါ |
| Request fail | Dashboard → Logs ကြည့်ပါ |

---

**ယခင် chapter:** [[Chapter-02-Installation]] | **နောက် chapter:** [[Chapter-04-Provider-Management]]
