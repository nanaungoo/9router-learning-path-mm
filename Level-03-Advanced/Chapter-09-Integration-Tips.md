# Chapter 09: Integration & Optimization Tips

> **CLI tools integration, workflow optimization, troubleshooting**

---

## 9.1 CLI Tool Integration Guide

### Claude Code + 9Router

```bash
# Claude Code settings
Endpoint: http://localhost:20128/v1
API Key: [dashboard မှ copy]
Model: kr/claude-sonnet-4.5
```

Claude Code မှာ model prefix system အတိုင်း model ရွေးပါ:
- `kr/claude-sonnet-4.5` — Kiro AI free
- `cc/claude-sonnet-4.5` — Claude Code subscription
- `or/anthropic/claude-3.5-sonnet` — OpenRouter

### Cursor + 9Router

```
Settings → Models → OpenAI API Key:
  API Key: [dashboard မှ copy]
  Base URL: http://localhost:20128/v1
  Model: kr/claude-sonnet-4.5
```

### Codex + 9Router

```
Endpoint: http://localhost:20128/v1
API Key: [dashboard မှ copy]
```

### Cline + 9Router

```
API Provider: OpenAI Compatible
Base URL: http://localhost:20128/v1
API Key: [dashboard မှ copy]
```

### OpenClaw + 9Router

```
Endpoint: http://localhost:20128/v1
API Key: [dashboard မ� copy]
```

---

## 9.2 Workflow Optimization Tips

### Tip 1: Free-First Strategy

```
Priority Order:
1. Kiro AI (free, unlimited) — daily coding
2. OpenCode Free (no auth) — backup
3. Subscription (Claude Code, Codex) — complex tasks
4. Cheap (GLM, MiniMax) — when subscription exhausted
```

### Tip 2: Token Savings Stack

Enable ဤ features များ အားလုံး:

```
Dashboard → Endpoint:
✅ RTK Token Saver: ON (20-40% input savings)
✅ Caveman Mode: ON (65% output savings)
✅ Ponytail: Full (minimal code output)
```

### Tip 3: Model Selection Strategy

| Task Type | Recommended Model |
|-----------|------------------|
| **Simple edits** | kr/claude-sonnet-4.5 (free) |
| **Complex refactoring** | cc/claude-sonnet-4.5 (subscription) |
| **Code review** | or/anthropic/claude-3.5-sonnet |
| **Quick questions** | glm/glm-5 (cheap) |

### Tip 4: Multi-Account for Heavy Usage

Provider တစ်ခုအတွက် accounts 2-3 ခု ထားပါ:
- Account rotation ဖြင့် rate limit ရှောင်ပါ
- Quota maximize လုပ်ပါ

---

## 9.3 Troubleshooting

### Common Issues

| ပြဿနာ | ဖြေရှင်းချက် |
|--------|-------------|
| **Connection refused** | 9Router run နေလား စစ်ပါ |
| **401 Unauthorized** | API key စစ်ဆေးပါ |
| **429 Rate Limit** | Fallback enable လုပ်ပါ |
| **Model not found** | Model prefix မှန်/မမှန် စစ်ပါ |
| **Slow response** | Provider latency စစ်ပါ |
| **High token usage** | RTK/Caveman enable လုပ်ပါ |

### Debug Mode

```bash
# Debug logging enable
DEBUG_LOGGING=true 9router

# Logs ကြည့်ခြင်း
Dashboard → Logs → Request/Response details
```

### Provider Health Check

```bash
# API endpoint စစ်ဆေးခြင်း
curl http://localhost:20128/v1/models

# Specific provider test
curl -X POST http://localhost:20128/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_KEY" \
  -d '{"model":"kr/claude-sonnet-4.5","messages":[{"role":"user","content":"Hello"}]}'
```

---

## 9.4 Performance Optimization

### Request Latency Reduction

1. **Local deployment** — localhost latency အနည်းဆုံး
2. **Provider selection** — သင့် region နှင့် နီးသော provider ရွေးပါ
3. **Model selection** — faster models (GLM, MiniMax) ကို simple tasks အတွက် သုံးပါ

### Token Optimization

| Technique | Savings |
|-----------|---------|
| RTK Token Saver | 20-40% input |
| Caveman Mode | 65% output |
| Ponytail | 30-50% output |
| Smart truncation | Variable |
| **Combined** | **Up to 80% total** |

---

## 9.5 Best Practices Summary

1. **Always enable RTK** — free, safe, automatic savings
2. **Use free providers first** — Kiro AI for daily coding
3. **Set up fallback** — never stop coding
4. **Monitor usage** — dashboard analytics ကြည့်ပါ
5. **Custom combos** — သင့် workflow အတွက် စိတ်ကြိုက် fallback chain
6. **Multi-account** — heavy usage အတွက်
7. **Debug mode** — problem ရှိရင် logs ကြည့်ပါ
8. **Keep updated** — `npm update -g 9router`

---

**ယခင် chapter:** [[Chapter-08-Deployment]]
