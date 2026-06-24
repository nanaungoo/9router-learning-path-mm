# 9Router — AI Routing & Token Optimization Learning Path

> **9Router** သည် AI coding tools များကို FREE နှင့် cheap AI providers များသို့ smart routing ပြုလုပ်ပေးသော open-source router ဖြစ်ပါသည်။ RTK token compression, auto-fallback, 40+ providers နှင့် 100+ models များကို support ပြုလုပ်ပါသည်။

---

### 📥 Study on Obsidian

For an interactive, offline study experience with bi-directional linking, download the **`obsidian-9router-ai-routing.zip`** file located in the root folder of this repository, extract it, and open it directly as a vault in Obsidian.

---

## 📚 Complete Chapter Index

### Level 01 — Beginner

| Chapter | Title | Description |
|---------|-------|-------------|
| [01](./Level-01-Beginner/Chapter-01-Introduction.md) | 9Router Introduction | 9Router ဆိုတာ ဘာလဲ၊ ဘာကြောင့် လိုအပ်သလဲ |
| [02](./Level-01-Beginner/Chapter-02-Installation.md) | Installation & Setup | Install, first run, dashboard |
| [03](./Level-01-Beginner/Chapter-03-Basic-Configuration.md) | Basic Configuration | Provider connection, model selection |

### Level 02 — Intermediate

| Chapter | Title | Description |
|---------|-------|-------------|
| [04](./Level-02-Intermediate/Chapter-04-Provider-Management.md) | Provider Management | OAuth, free, API key providers |
| [05](./Level-02-Intermediate/Chapter-05-Token-Optimization.md) | Token Optimization | RTK, Headroom, Caveman, Ponytail |
| [06](./Level-02-Intermediate/Chapter-06-Auto-Fallback.md) | Auto-Fallback System | 3-tier fallback, quota tracking |

### Level 03 — Advanced

| Chapter | Title | Description |
|---------|-------|-------------|
| [07](./Level-03-Advanced/Chapter-07-Advanced-Configuration.md) | Advanced Configuration | Custom combos, multi-account, env vars |
| [08](./Level-03-Advanced/Chapter-08-Deployment.md) | Deployment Strategies | Docker, VPS, Cloudflare Workers |
| [09](./Level-03-Advanced/Chapter-09-Integration-Tips.md) | Integration & Optimization | CLI tools, workflow tips, troubleshooting |

---

## 🔄 Architecture Overview

```
┌─────────────┐
│  Your CLI   │  (Claude Code, Codex, OpenClaw, Cursor, Cline...)
│   Tool      │
└──────┬──────┘
       │ http://localhost:20128/v1
       ↓
┌─────────────────────────────────────────────┐
│           9Router (Smart Router)            │
│  • RTK Token Saver (cut tool_result tokens) │
│  • Format translation (OpenAI ↔ Claude)     │
│  • Quota tracking                           │
│  • Auto token refresh                       │
└──────┬──────────────────────────────────────┘
       │
       ├─→ [Tier 1: SUBSCRIPTION] Claude Code, Codex, GitHub Copilot
       │   ↓ quota exhausted
       ├─→ [Tier 2: CHEAP] GLM ($0.6/1M), MiniMax ($0.2/1M)
       │   ↓ budget limit
       └─→ [Tier 3: FREE] Kiro, OpenCode Free, Vertex ($300 credits)
```

---

## 🔗 Links

- [GitHub Repository](https://github.com/decolua/9router)
- [NPM Package](https://www.npmjs.com/package/9router)
- [Docker Hub](https://hub.docker.com/r/decolua/9router)
- [Official Website](https://9router.com)
- [RTK Token Saver](https://github.com/rtk-ai/rtk)
