# Chapter 02: Installation & Setup

> **9Router ကို install လုပ်ခြင်း၊ ပထမဆုံး run ခြင်း၊ Dashboard အသုံးပြုခြင်း**

---

## 2.1 Prerequisites

9Router ကို install မလုပ်မီ အောက်ပါ requirements များ ပြည့်မီရပါမည်:

| Requirement | Version | ရှင်းလင်းချက် |
|-------------|---------|--------------|
| **Node.js** | v18+ | JavaScript runtime |
| **npm** | v9+ | Package manager (Node.js နှင့်အတူ ပါဝင်) |
| **OS** | Windows, macOS, Linux | အဓိက operating systems အားလုံး |

### Node.js Install လုပ်နည်း

Node.js မရှိသေးပါက [nodejs.org](https://nodejs.org) မှ download လုပ်ပြီး install လုပ်ပါ။

```bash
# Node.js version စစ်ဆေးခြင်း
node --version
# v18.x.x သို့မဟုတ် အထက် ဖြစ်ရပါမည်

# npm version စစ်ဆေးခြင်း
npm --version
```

---

## 2.2 NPM ဖြင့် Install လုပ်ခြင်း

### Global Install

```bash
npm install -g 9router
```

ဒါက 9Router ကို system-wide install လုပ်ပေးပြီး ဘယ် directory မှာမဆို `9router` command ကို run နိုင်ပါမည်။

### ပထမဆုံး Run ခြင်း

```bash
9router
```

Run လုပ်လိုက်ပါက:
1. Server သည် port `20128` မှာ start ဖြစ်သွားပါမည်
2. Browser မှာ Dashboard ကို automatic ဖွင့်ပေးပါမည်
3. Default URL: `http://localhost:20128`

---

## 2.3 Source Code မှ Run ခြင်း

Repository ကို clone လုပ်ပြီး source code မှ directly run လုပ်လိုပါက:

```bash
# Repository clone
git clone https://github.com/decolua/9router.git
cd 9router

# Environment variables setup
cp .env.example .env

# Dependencies install
npm install

# Development mode run
PORT=20128 NEXT_PUBLIC_BASE_URL=http://localhost:20128 npm run dev
```

### Production Mode

```bash
npm run build
PORT=20128 HOSTNAME=0.0.0.0 NEXT_PUBLIC_BASE_URL=http://localhost:20128 npm run start
```

---

## 2.4 Dashboard Overview

9Router ကို run လုပ်ပြီးနောက် `http://localhost:20128/dashboard` မှာ Dashboard ကို ကြည့်ရှုနိုင်ပါသည်။

### Dashboard Sections

| Section | ရှင်းလင်းချက် |
|---------|--------------|
| **Providers** | Connected providers များကို ကြည့်ရှု/စီမံခြင်း |
| **Models** | Available models များကို ရွေးချယ်ခြင်း |
| **Endpoint** | API endpoint settings |
| **Token Saver** | RTK, Headroom, Caveman, Ponytail settings |
| **Fallback** | Fallback chain configuration |
| **Logs** | Request/response logs ကြည့်ရှုခြင်း |
| **Analytics** | Token usage, cost tracking |

### Default URLs

| URL | ရှင်းလင်းချက် |
|-----|--------------|
| `http://localhost:20128` | Main endpoint |
| `http://localhost:20128/dashboard` | Dashboard UI |
| `http://localhost:20128/v1` | OpenAI-compatible API |

---

## 2.5 First Provider Connection

Dashboard ကို ဖွင့်ပြီးနောက် ပထမဆုံး provider တစ်ခုခုကို connect လုပ်ပါ:

### Option A: Free Provider (No Signup)

1. Dashboard → **Providers** → **Connect**
2. **Kiro AI** (free Claude unlimited) ကို ရွေးပါ
3. **Connect** button နှိပ်ပါ
4. Done! API key ကို copy ယူပါ

### Option B: OpenCode Free (No Auth)

1. Dashboard → **Providers** → **Connect**
2. **OpenCode Free** ကို ရွေးပါ
3. Authentication မလို — auto-fetch models
4. Done!

---

## 2.6 CLI Tool Configuration

9Router ကို သင့် AI coding tool နှင့် ချိတ်ဆက်ရန်:

### Claude Code

```
Settings:
  Endpoint: http://localhost:20128/v1
  API Key: [dashboard မှ copy]
  Model: kr/claude-sonnet-4.5
```

### Cursor

```
Settings → Models → OpenAI API Key:
  API Key: [dashboard မှ copy]
  Base URL: http://localhost:20128/v1
```

### Codex / OpenClaw

```
Endpoint: http://localhost:20128/v1
API Key: [dashboard မှ copy]
```

---

## 2.7 Verification

Setup ပြီးပြီဟု သေချာစေရန်:

```bash
# API endpoint စစ်ဆေးခြင်း
curl http://localhost:20128/v1/models

# Dashboard မှာ request logs ကြည့်ခြင်း
# Dashboard → Logs → ပို့ထားသော requests များ ပေါ်လာသင့်
```

---

**ယခင် chapter:** [[Chapter-01-Introduction]] | **နောက် chapter:** [[Chapter-03-Basic-Configuration]]
