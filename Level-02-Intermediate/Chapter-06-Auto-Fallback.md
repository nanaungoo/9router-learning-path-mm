# Chapter 06: Auto-Fallback System

> **3-tier fallback, quota tracking, budget management, never-stop-coding guarantee**

---

## 6.1 Auto-Fallback Architecture

9Router ၏ auto-fallback system သည် **coding workflow ကို ဘယ်တော့မှ မရပ်တန့်စေရန်** ဒီဇိုင်းထုတ်ထားပါသည်။

### 3-Tier Fallback Model

```
┌─────────────────────────────────────────────────────┐
│                    Request                           │
└──────────────────────┬──────────────────────────────┘
                       ↓
┌──────────────────────────────────────────────────────┐
│  Tier 1: SUBSCRIPTION                                │
│  ├── Claude Code (quota ရှိ/မရှိ စစ်)              │
│  ├── Codex (quota ရှိ/မရှိ စစ်)                    │
│  ├── GitHub Copilot (quota ရှိ/မရှိ စစ်)           │
│  └── Cursor (quota ရှိ/မရှိ စစ်)                   │
│                                                      │
│  ✓ Quota ရှိ → Provider သို့ ပို့                    │
│  ✗ Quota ကုန် → Tier 2 သို့                          │
└──────────────────────┬───────────────────────────────┘
                       ↓
┌──────────────────────────────────────────────────────┐
│  Tier 2: CHEAP                                       │
│  ├── GLM ($0.6/1M tokens)                            │
│  ├── MiniMax ($0.2/1M tokens)                        │
│  └── OpenRouter (various cheap models)               │
│                                                      │
│  ✓ Budget ရှိ → Provider သို့ ပို့                    │
│  ✗ Budget ကုန် → Tier 3 သို့                          │
└──────────────────────┬───────────────────────────────┘
                       ↓
┌──────────────────────────────────────────────────────┐
│  Tier 3: FREE                                        │
│  ├── Kiro AI (unlimited free)                        │
│  ├── OpenCode Free (no auth)                         │
│  └── Vertex AI ($300 free credits)                   │
│                                                      │
│  ✓ အမြဲ ရနိုင် — ဘယ်တော့မှ မရပ်                    │
└──────────────────────────────────────────────────────┘
```

---

## 6.2 Quota Tracking

### Real-Time Token Counting

9Router သည် ပို့လိုက်သော tokens များကို **real-time** တွက်ချက်ပေးပါသည်:

| Metric | ရှင်းလင်းချက် |
|--------|--------------|
| **Input Tokens** | ပို့ထားသော input tokens |
| **Output Tokens** | လက်ခံရရှိသော output tokens |
| **Total Tokens** | စုစုပေါင်း tokens |
| **Estimated Cost** | ခန့်မှန်းကုန်ကျငွေ |
| **Quota Remaining** | ကျန်ရှိသော quota |

### Quota Reset Tracking

Subscription providers များ၏ quota reset time ကို track လုပ်ပေးပါသည်:

```
Claude Code quota resets in: 3 days, 14 hours
Codex quota resets in: 1 day, 8 hours
```

---

## 6.3 Budget Management

### Per-Tier Budget Limits

Dashboard မှာ tier အလိုက် budget limit ထားနိုင်ပါသည်:

```
Tier 1 (Subscription): No limit (subscription အတိုင်း)
Tier 2 (Cheap): $5/month
Tier 3 (FREE): No limit
```

### Per-Provider Budget

Provider တစ်ခုချင်းစီအတွက် budget limit ထားနိုင်ပါသည်:

```
GLM: $2/month
MiniMax: $1/month
OpenRouter: $5/month
```

### Budget Alert

Budget limit ၏ 80% ရောက်ပါက notification ပို့ပေးပါသည်။

---

## 6.4 Custom Fallback Combos

Dashboard မှာ **custom model combinations** ဖန်တီးနိုင်ပါသည်:

### Combo ဥပမာ

```
Combo: "coding-fallback"
├── 1st: cc/claude-sonnet-4.5 (Claude Code)
├── 2nd: or/anthropic/claude-3.5-sonnet (OpenRouter)
├── 3rd: kr/claude-sonnet-4.5 (Kiro AI free)
└── 4th: glm/glm-5 (GLM cheap)
```

### Combo Setup

1. Dashboard → **Fallback** → **Custom Combos**
2. **New Combo** ဖန်တီးပါ
3. Models များကို drag & drop ဖြင့် order သတ်မှတ်ပါ
4. **Save** နှိပ်ပါ

---

## 6.5 Fallback Behavior Configuration

### Error Types & Responses

| Error | Behavior |
|-------|----------|
| **429 Rate Limit** | Auto-switch to next provider |
| **402 Payment Required** | Skip to cheaper tier |
| **500 Server Error** | Retry once, then fallback |
| **Timeout** | Retry with next provider |
| **Auth Error** | Refresh token, retry |

### Retry Configuration

```
Dashboard → Fallback → Retry Settings
├── Max retries per tier: 2
├── Retry delay: 1000ms
└── Timeout per request: 30s
```

---

## 6.6 Usage Analytics

Dashboard → **Analytics** မှာ အောက်ပါ data များ ကြည့်ရှုနိုင်ပါသည်:

| Metric | ရှင်းလင်းချက် |
|--------|--------------|
| **Daily Token Usage** | နေ့စဉ် token သုံးစွဲမှု |
| **Cost Breakdown** | Provider အလိုက် ကုန်ကျငွေ |
| **Fallback Events** | Fallback ဖြစ်ပွားမှု မှတ်တမ်း |
| **Provider Performance** | Response time, success rate |
| **Token Savings** | RTK/Caveman/Ponytail ဖြင့် ချွေတာမှု |

---

**ယခင် chapter:** [[Chapter-05-Token-Optimization]] | **နောက် chapter:** [[Chapter-07-Advanced-Configuration]]
