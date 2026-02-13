# 🏥 MedAgent Pro — Multi-AI Doctor Consultation with Discussion

Multiple AI models (Claude, GPT, Gemini, Grok, Kimi, **+ any custom AI**) work as specialist doctors that **discuss, debate each other's opinions, and reach consensus** on your health questions.

> ⚠️ **NOT medical advice.** This is an AI research tool. Always consult a licensed healthcare provider.

---

## 📁 Structure

```
medagent-pro/
├── app/                    ← MAIN APP (professional light/dark UI)
│   ├── index.html
│   ├── css/  (core.css, components.css, themes.css)
│   └── js/
│       ├── providers.js    ← Multi-AI abstraction (6 built-in + custom)
│       ├── agents.js       ← 9 specialist doctor agents
│       ├── consensus.js    ← 3-phase discussion engine
│       ├── pharmacy.js     ← Medicine & pharmacy finder
│       ├── documents.js    ← File upload & parsing
│       ├── ui.js           ← Chat, panels, rendering
│       └── app.js          ← Main logic, settings, custom AI management
│
├── demo/                   ← DEMO UI (dark neon terminal — different design)
│   ├── index.html
│   ├── css/demo.css
│   └── js/demo.js
│
└── README.md
```

---

## 🚀 How to Run

```bash
# Option 1: Just open the file
open app/index.html        # Main app
open demo/index.html       # Demo (different UI)

# Option 2: Local server (recommended)
cd medagent-pro
python3 -m http.server 8080
# → http://localhost:8080/app/
# → http://localhost:8080/demo/

# Option 3: Node
npx serve .

# Option 4: VS Code
Right-click index.html → "Open with Live Server"
```

---

## 🔑 API Keys

You need **at least 1 key** (any provider). More keys = richer multi-AI discussion.

### Built-in Providers

| Provider | Get Key | Key Format |
|----------|---------|------------|
| **Anthropic (Claude)** | [console.anthropic.com](https://console.anthropic.com/) | `sk-ant-...` |
| **OpenAI (GPT)** | [platform.openai.com](https://platform.openai.com/api-keys) | `sk-...` |
| **Google (Gemini)** | [aistudio.google.com](https://aistudio.google.com/apikey) | `AIza...` |
| **xAI (Grok)** | [console.x.ai](https://console.x.ai/) | `xai-...` |
| **Moonshot (Kimi)** | [platform.moonshot.ai](https://platform.moonshot.ai/) | `sk-...` |

### Custom AI (Any OpenAI-Compatible API)

Click **"+ Add Custom AI Provider"** in the setup screen or settings and enter:
- **Name** — Display label (e.g., "DeepSeek", "Llama 3", "My Local Model")
- **API URL** — The base URL (auto-completes `/v1/chat/completions`)
- **Model** — Model string (e.g., `deepseek-chat`, `llama-3.1-70b`)
- **API Key** — Your key (optional for local models)

**Works with:**
- **DeepSeek** — `https://api.deepseek.com` / `deepseek-chat`
- **Groq** — `https://api.groq.com/openai` / `llama-3.1-70b-versatile`
- **Together AI** — `https://api.together.xyz` / `meta-llama/Llama-3-70b-chat-hf`
- **Mistral** — `https://api.mistral.ai` / `mistral-large-latest`
- **OpenRouter** — `https://openrouter.ai/api` / `anthropic/claude-3.5-sonnet`
- **Perplexity** — `https://api.perplexity.ai` / `llama-3.1-sonar-large-128k-online`
- **Ollama (local)** — `http://localhost:11434` / `llama3.1` (no key needed)
- **LMStudio (local)** — `http://localhost:1234` / `local-model` (no key needed)

All keys stored in browser localStorage only. Never sent anywhere except the API endpoint.

---

## 🔬 How the AI Discussion Works

This is NOT just parallel queries — the AIs actually **read and respond to each other**:

```
PHASE 1: INITIAL SPECIALIST OPINIONS
  Each doctor agent gives their independent assessment
  Agents are distributed across different AI providers:

  🏥 Dr. Atlas (General) ──→ Claude
  ❤️ Dr. Hearth (Cardio)  ──→ GPT
  🧠 Dr. Synapse (Neuro)  ──→ Gemini
  🧘 Dr. Haven (Psych)    ──→ Your Custom AI
                    │
                    ▼
PHASE 2: DISCUSSION ROUND
  Different AIs READ all the specialist opinions and RESPOND:

  💬 GPT: "I agree with Dr. Atlas on the primary DDx,
           but Dr. Hearth missed the possibility of..."
  💬 Gemini: "I disagree with Dr. Haven's anxiety assessment—
              the symptoms suggest a more organic cause..."
  💬 Custom AI: "Everyone overlooked that the patient's
                 medication history could explain..."

  (Providers used for discussion are intentionally different
   from Phase 1 for maximum diversity of perspective)
                    │
                    ▼
PHASE 3: FINAL CONSENSUS
  🔮 Dr. Synthesis reads the ENTIRE discussion and produces:

  ✅ AGREED — Points all AIs converged on (HIGH CONFIDENCE)
  ⚠️ DISPUTED — Points with disagreement + both sides' reasoning
  ✅ RESOLVED — Disputes settled during discussion
  📋 ACTION PLAN — Unified recommendation
  📊 CONFIDENCE — Overall confidence level
  🚨 RED FLAGS — When to seek immediate help
```

**With 4+ different AI providers, you get genuinely diverse medical perspectives** — different training data, different reasoning patterns, all scrutinizing each other.

---

## 🩺 9 Specialist Agents

| Agent | Specialty | Always On? |
|-------|-----------|------------|
| 🏥 Dr. Atlas | General Medicine / Triage | ✅ Core |
| ❤️ Dr. Hearth | Cardiology | ✅ |
| 🧠 Dr. Synapse | Neurology | ✅ |
| 🧘 Dr. Haven | Psychiatry | ✅ |
| 🦴 Dr. Steele | Orthopedics | Toggle |
| 🔬 Dr. Clarity | Dermatology | Toggle |
| ⚗️ Dr. Meridian | Endocrinology | Toggle |
| 🫁 Dr. Breeze | Pulmonology | Toggle |
| 🔮 Dr. Synthesis | Consensus Lead | ✅ Core |

---

## 🎯 Three Experience Modes

- **🌱 Beginner** — Simple everyday language, no jargon, gentle explanations
- **⚡ Advanced** — Medical terms, differential diagnoses, detailed workup
- **🩺 Doctor** — Clinical notation, guidelines (ACC/AHA, NICE, DSM-5), raw data

---

## 💊 Pharmacy & Medicine Finder

Ask naturally in chat ("Where can I buy Metformin in Nigeria?") or use the Pharmacy panel:

1. Drug info + whether prescription is needed
2. Specific pharmacy chains in your location
3. Step-by-step purchase route
4. Cost estimate in local currency
5. Counterfeit warnings

---

## 📄 Document Upload

Upload medical records for AI analysis:
- **PDF** — Text extraction
- **TXT, CSV, JSON** — Full reading
- **DOC/DOCX** — XML text extraction
- **Images** — Referenced (describe in question)

---

## 🎨 Two Different UIs

| | Main App (`app/`) | Demo (`demo/`) |
|--|-------------------|----------------|
| **Theme** | Light professional + dark mode | Dark neon terminal |
| **Fonts** | Outfit + Source Serif 4 | Sora + Crimson Pro |
| **Accent** | Blue `#2D5BFF` | Green `#4FFFB0` |
| **Layout** | Sidebar + 5 panels | 3-column terminal |
| **Effects** | Clean, minimal | Film grain, glow orbs |
| **Custom AI** | ✅ Full support | ✅ Full support |
| **Discussion** | ✅ Multi-round | ✅ Multi-round |

---

## ⌨️ Shortcuts

| Key | Action |
|-----|--------|
| `Enter` | Send message |
| `Shift+Enter` | New line |
| `Ctrl/Cmd+K` | Focus input |
| `Escape` | Close modals |

---

## ⚙️ API Usage Per Consultation

- Phase 1 (specialists): ~800 tokens × 4-5 agents
- Phase 2 (discussion): ~600 tokens × 2-3 reviewers
- Phase 3 (consensus): ~1400 tokens × 1
- **Typical total**: 8-12 API calls across providers

---

## 🔒 Privacy

Everything runs client-side in your browser. No server, no tracking, no analytics.

---

*Built for research and demonstration purposes.*
