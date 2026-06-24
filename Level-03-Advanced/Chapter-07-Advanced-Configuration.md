# Chapter 07: Advanced Configuration

> **Custom combos, multi-account, environment variables, format translation, request logging**

---

## 7.1 Environment Variables Reference

### Server Configuration

```bash
# Server port (default: 20128)
PORT=20128

# Base URL for client access
NEXT_PUBLIC_BASE_URL=http://localhost:20128

# Host binding (0.0.0.0 for external access)
HOSTNAME=0.0.0.0

# Node environment
NODE_ENV=production
```

### Provider API Keys

```bash
# OpenAI
OPENAI_API_KEY=sk-...

# Anthropic
ANTHROPIC_API_KEY=sk-ant-...

# Google
GOOGLE_API_KEY=AIza...

# DeepSeek
DEEPSEEK_API_KEY=sk-...

# Groq
GROQ_API_KEY=gsk_...

# Mistral
MISTRAL_API_KEY=...

# OpenRouter
OPENROUTER_API_KEY=sk-or-...

# xAI
XAI_API_KEY=xai-...
```

### Feature Flags

```bash
# RTK Token Saver (default: true)
RTK_ENABLED=true

# Caveman Mode (default: false)
CAVEMAN_ENABLED=false

# Debug logging (default: false)
DEBUG_LOGGING=false
```

---

## 7.2 Format Translation

9Router သည် အောက်ပါ API formats များကြား **automatic translation** ပြုလုပ်ပေးပါသည်:

### Supported Formats

| Format | Clients |
|--------|---------|
| **OpenAI** | Claude Code, Codex, Cline, Continue |
| **Claude** | Anthropic native format |
| **Gemini** | Google native format |
| **Cursor** | Cursor-specific format |
| **Kiro** | Kiro AI format |
| **Vertex** | Google Vertex AI format |

### Translation Flow

```
Client (OpenAI format) → 9Router → Provider (Claude format)
                                  → Provider (Gemini format)
                                  → Provider (Kiro format)
```

Client ဘက်မှ ဘယ် format ဖြင့် ပို့ပို့ 9Router က target provider format သို့ automatic ပြောင်းပေးပါသည်။

---

## 7.3 Custom Model Combos

### Combo Configuration

Dashboard → **Fallback** → **Custom Combos** မှာ:

```json
{
  "name": "my-coding-combo",
  "models": [
    { "provider": "cc", "model": "claude-sonnet-4.5", "priority": 1 },
    { "provider": "or", "model": "anthropic/claude-3.5-sonnet", "priority": 2 },
    { "provider": "kr", "model": "claude-sonnet-4.5", "priority": 3 },
    { "provider": "glm", "model": "glm-5", "priority": 4 }
  ]
}
```

### Use Cases

| Combo | အသုံးပြုပုံ |
|-------|-------------|
| **coding-fast** | Speed-optimized, cheaper models |
| **coding-quality** | Quality-optimized, premium models |
| **coding-free** | Free-only providers |
| **coding-mixed** | Balanced cost/quality |

---

## 7.4 Request Logging & Debug

### Enable Debug Logging

```
Dashboard → Endpoint → Debug Logging → ON
```

### Log Output

Debug mode မှာ request/response အပြည့်အစုံ ကြည့်ရှုနိုင်ပါသည်:

```json
{
  "timestamp": "2025-01-15T10:30:00Z",
  "method": "POST",
  "path": "/v1/chat/completions",
  "provider": "kr",
  "model": "claude-sonnet-4.5",
  "input_tokens": 1500,
  "output_tokens": 800,
  "rtk_saved": 450,
  "latency_ms": 2300,
  "status": 200
}
```

### Log Dashboard

Dashboard → **Logs** မှာ:
- Request history
- Error logs
- Fallback events
- Token usage per request

---

## 7.5 Advanced Multi-Account

### Round-Robin Strategy

```
Account Pool:
├── Account A (quota: 50% remaining)
├── Account B (quota: 80% remaining)
└── Account C (quota: 10% remaining)

Round-Robin: A → B → C → A → B → C → ...
```

### Priority-Based Selection

```
Account Priority:
1. Account B (highest quota)
2. Account A
3. Account C (lowest quota)
```

### Account Health Check

9Router က account တစ်ခုချင်းစီ၏ health ကို check လုပ်ပေးပါသည်:
- Auth status
- Quota remaining
- Error rate
- Response time

---

## 7.6 Security Best Practices

### API Key Protection

1. **Environment variables** မှာသာ ထားပါ — code ထဲ မထည့်ပါနှင့်
2. `.gitignore` မှာ `.env` ထည့်ပါ
3. Custom API key ကို dashboard မှ generate လုပ်ပါ

### Network Security

```bash
# Localhost only (default)
PORT=20128

# External access (VPS)
HOSTNAME=0.0.0.0
# ⚠️ Firewall rules ထားပါ
```

---

**ယခင် chapter:** [[Chapter-06-Auto-Fallback]] | **နောက် chapter:** [[Chapter-08-Deployment]]
