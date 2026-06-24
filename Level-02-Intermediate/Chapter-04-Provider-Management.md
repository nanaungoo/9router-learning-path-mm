# Chapter 04: Provider Management

> **OAuth providers, free providers, API key providers, multi-account setup**

---

## 4.1 Provider Categories

9Router မှာ providers ကို အမျိုးအစား ၃ မျိုး ခွဲခြားထားပါသည်:

### Category 1: OAuth Providers (Subscription)

ဒီ providers များသည် subscription-based ဖြစ်ပြီး OAuth authentication လိုအပ်ပါသည်။

| Provider | Available Models | Authentication |
|----------|-----------------|----------------|
| **Claude Code** | Claude Sonnet, Opus | OAuth |
| **Codex** | GPT-4o, GPT-4 | OAuth |
| **GitHub Copilot** | GPT-4o, Claude | OAuth |
| **Cursor** | Claude, GPT-4 | OAuth |
| **Antigravity** | Various models | OAuth |

**OAuth Flow:**
1. Dashboard → Providers → Add Provider
2. OAuth provider ရွေးပါ
3. Browser မှာ authentication page ပေါ်လာပါမည်
4. Login လုပ်ပြီး permission grant ပါ
5. Token automatic refresh ဖြစ်ပါမည်

### Category 2: Free Providers

ဒီ providers များသည် **အခမဲ့** ဖြစ်ပြီး signup မလို သို့မဟုတ် free credits ရှိပါသည်။

| Provider | Models | Free Tier |
|----------|--------|-----------|
| **Kiro AI** | Claude Sonnet 4.5, GLM-5, MiniMax | Unlimited FREE |
| **OpenCode Free** | Auto-fetch models | No auth needed |
| **Vertex AI** | Gemini 3 Pro, GLM-5, DeepSeek | $300 free credits |

**Kiro AI Setup:**
1. Dashboard → Providers → Add Provider
2. **Kiro AI** ရွေးပါ
3. **Connect** နှိပ်ပါ
4. Done! API key automatic generate ဖြစ်ပါမည်

### Category 3: API Key Providers (40+)

ဒီ providers များအတွက် API key ဝယ်ယူရပါမည်။

| Provider | Pricing | Models |
|----------|---------|--------|
| **OpenRouter** | Pay-per-use | 100+ models |
| **GLM** | $0.6/1M tokens | GLM-5 |
| **MiniMax** | $0.2/1M tokens | MiniMax |
| **OpenAI** | $2.5-30/1M tokens | GPT-4o, GPT-4 |
| **Anthropic** | $3-15/1M tokens | Claude 3.5, Claude 3 |
| **DeepSeek** | $0.14-2.19/1M tokens | DeepSeek-V3 |
| **Groq** | Free tier available | Llama 3, Mixtral |
| **Mistral** | Pay-per-use | Mistral models |

---

## 4.2 Provider Priority & Fallback

### Default Fallback Chain

9Router သည် အောက်ပါ priority အတိုင်း provider ရွေးချယ်ပေးပါသည်:

```
1. Subscription (quota ရှိသေးရင်)
   ↓ quota ကုန်
2. Cheap (budget limit မကျော်ရင်)
   ↓ budget ကုန်
3. Free (အမြဲ ရနိုင်)
```

### Custom Fallback Chain

Dashboard မှာ fallback order ကို customize လုပ်နိုင်ပါသည်:

1. Dashboard → **Fallback** → **Custom Chain**
2. Providers များကို drag & drop ဖြင့် order သတ်မှတ်ပါ
3. Each tier အတွက် budget limit ထားနိုင်ပါသည်

---

## 4.3 Multi-Account Support

Provider တစ်ခုတည်းအတွက် accounts အများကြီး ထားရှိနိုင်ပါသည်။

### Round-Robin Load Balancing

Accounts များကို round-robin pattern ဖြင့် အလှည့်ကျ အသုံးပြုပေးပါသည်:

```
Request 1 → Account A
Request 2 → Account B
Request 3 → Account C
Request 4 → Account A (loop back)
```

### Setup

1. Dashboard → **Providers** → Provider ရွေးပါ
2. **Add Account** နှိပ်ပါ
3. Additional API key / OAuth credentials ထည့်ပါ
4. **Round-Robin** enable လုပ်ပါ

---

## 4.4 Token Refresh Management

### OAuth Token Auto-Refresh

OAuth providers များအတွက် token များကို **automatic refresh** လုပ်ပေးပါသည်။

- Token expiry time ကို track လုပ်ပေးပါသည်
- Expire ဖြစ်ခါနီးရင် automatic refresh လုပ်ပါသည်
- Refresh fail ပါက notification ပို့ပေးပါသည်

### Manual Token Refresh

```
Dashboard → Providers → Provider ရွေး → Refresh Token နှိပ်
```

---

## 4.5 Provider Health Monitoring

9Router သည် connected providers များ၏ health ကို monitor လုပ်ပေးပါသည်:

| Metric | ရှင်းလင်းချက် |
|--------|--------------|
| **Response Time** | Average latency |
| **Success Rate** | Request success percentage |
| **Error Rate** | Failed request percentage |
| **Token Usage** | Tokens consumed per provider |
| **Quota Remaining** | Remaining quota |

Dashboard → **Analytics** မှာ ကြည့်ရှုနိုင်ပါသည်။

---

**ယခင် chapter:** [[Chapter-03-Basic-Configuration]] | **နောက် chapter:** [[Chapter-05-Token-Optimization]]
