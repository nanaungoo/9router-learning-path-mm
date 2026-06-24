# Chapter 05: Token Optimization

> **RTK Token Saver, Headroom, Caveman Mode, Ponytail — token ချွေတာခြင်း techniques များ**

---

## 5.1 RTK Token Saver

RTK (Reduced Token Kit) သည် 9Router ၏ **အဓိက token optimization feature** ဖြစ်ပါသည်။ [RTK project](https://github.com/rtk-ai/rtk) (⭐40K) ကို အခြေခံထားပါသည်။

### RTK ဘယ်လို အလုပ်လုပ်သလဲ

AI coding tools များမှ LLM သို့ ပို့သော request များထဲမှာ **tool_result content** များ ပါဝင်ပါသည်။ ဒီ content များထဲမှာ:

- `git diff` outputs
- `grep` search results
- `find` results
- `ls` and `tree` directory listings
- Log dumps
- Repeated/duplicate content

ဒီ outputs များသည် **prompt budget ၏ 30-50%** အထိ စားပါသည်။ RTK က ဒီ content များကို **smart, lossless compression** ပြုလုပ်ပေးပါသည်။

### RTK Filters

| Filter | ရှင်းလင်းချက် |
|--------|--------------|
| `git-diff` | Git diff output compression |
| `git-status` | Git status output compression |
| `grep` | Grep result deduplication |
| `find` | Find result optimization |
| `ls` | Directory listing compression |
| `tree` | Tree output compression |
| `dedup-log` | Log deduplication |
| `smart-truncate` | Intelligent truncation |
| `read-numbered` | Numbered line compression |
| `search-list` | Search result list compression |

### RTK အလုပ်လုပ်ပုံ

1. Request ပို့မီ RTK က `tool_result` content ကို စစ်ဆေးပါသည်
2. ပထမ 1KB ကို peek လုပ်ပြီး ဘယ် filter သုံးရမလဲ auto-detect လုပ်ပါသည်
3. Appropriate filter apply လုပ်ပြီး compress လုပ်ပါသည်
4. Filter fail ပါက original text ကို ထားပေးပါသည် (safe by design)

### RTK Enable/Disable

```
Dashboard → Endpoint → Token Saver → RTK → ON/OFF
```

Default: **ON**

---

## 5.2 Headroom Token Saver

Headroom သည် optional external proxy ဖြစ်ပြီး 9Router မတိုင်မီ additional compression ပြုလုပ်ပေးပါသည်။

### Headroom Architecture

```
Client → 9Router → Headroom /v1/compress → 9Router → Provider
```

### Headroom Setup

```bash
# Install
pip install "headroom-ai[proxy]"

# Run proxy
headroom proxy --port 8787
```

### 9Router မှာ Enable

1. Dashboard → **Endpoint** → **Token Saver** → **Headroom**
2. Headroom URL ထည့်ပါ: `http://localhost:8787`
3. **Enable** နှိပ်ပါ

### Docker Setup

```bash
# Same Docker network
http://headroom:8787

# Host machine
http://host.docker.internal:8787
```

Headroom down ဖြစ်ပါက 9Router က original request ကို ပို့ပေးပါသည် (fail open)။

---

## 5.3 Caveman Mode

Caveman Mode သည် LLM ကို **terse, caveman-speak** style response ပေးရန် prompt inject လုပ်ပေးပါသည်။ [Caveman project](https://github.com/JuliusBrussee/caveman) (⭐52K) ကို အခြေခံထားပါသည်။

### Caveman Mode ရဲ့ အကျိုးကျေးဇူး

- **Output tokens 65% အထိ ချွေတာ**နိုင်ပါသည်
- Technical substance ကို ထိန်းသိမ်းပေးပါသည်
- Response တိုပြီး တိကျပါသည်

### ဥပမာ

**Without Caveman:**
```
I'd be happy to help you with that! Let me explain the process of setting up a React component. First, you'll need to create a new file...
```

**With Caveman:**
```
React component setup:
1. Create file
2. Import React
3. Export function
Done.
```

### Enable/Disable

```
Dashboard → Endpoint → Token Saver → Caveman Mode → ON/OFF
```

---

## 5.4 Ponytail

Ponytail သည် LLM ကို **"lazy senior dev"** style ဖြင့် code ရေးရန် inject လုပ်ပေးပါသည်။ [Ponytail project](https://github.com/DietrichGebert/ponytail) ကို အခြေခံထားပါသည်။

### Ponytail Levels

| Level | ရှင်းလင်းချက် |
|-------|--------------|
| **Lite** | Build what's asked, name the lazier alternative |
| **Full** | YAGNI ladder: stdlib → native → existing deps → one-liner → minimal code |
| **Ultra** | YAGNI extremist: deletion first, ship the one-liner |

### YAGNI Principles

Ponytail က အောက်ပါ principles များကို enforce လုပ်ပါသည်:

- **Deletion over addition** — code ဖျက်ခြင်းက ရေးခြင်းထက် ပိုကောင်း
- **stdlib over new deps** — standard library ကို ဦးစားပေး
- **One-liners over abstractions** — ရိုးရှင်းသော code ကို ဦးစားပေး
- **No unrequested features** — တောင်းဆိုမထားသော features မရေး

### Enable/Disable

```
Dashboard → Endpoint → Token Saver → Ponytail → OFF/Lite/Full/Ultra
```

---

## 5.5 Token Savings Comparison

| Mode | Input Token Savings | Output Token Savings |
|------|--------------------|--------------------|
| RTK | 20-40% | — |
| Headroom | Additional | — |
| Caveman | — | Up to 65% |
| Ponytail | — | 30-50% |
| **Combined** | **20-40%** | **65%+** |

---

**ယခင် chapter:** [[Chapter-04-Provider-Management]] | **နောက် chapter:** [[Chapter-06-Auto-Fallback]]
