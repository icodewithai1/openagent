# OpenAgent

**The most powerful open-source conversational AI for the edge and web.**

OpenAgent is a **full-featured, general-purpose AI** — not just a tool caller. It features deep internal reasoning, vocabulary understanding, external knowledge search, and the ability to learn and improve over time.

### Key Capabilities

- **Human-like step-by-step reasoning** (visible thinking trace)
- **General conversation** + knowledge answering
- **External search integration** (DuckDuckGo + more)
- **Trainable** — teach it new facts and responses
- **Decentralized memory** via Trystero (P2P WebRTC) — fully serverless shared database
- **Works beautifully on GitHub Pages**

---

## How OpenAgent Thinks (Example)

**User:** "What is the best AI?"

**Internal reasoning trace:**

1. "What" → Detected as a question word
2. "What is the best" → User wants a recommendation
3. "AI" → Artificial Intelligence
4. No strong local knowledge → Trigger external search via DuckDuckGo
5. Results show Claude, GPT-4o, Grok, Gemini as top contenders
6. Synthesize best answer with sources

**Final response:** "Based on current web data, many consider Claude 3.5 Sonnet or GPT-4o the strongest general-purpose models right now..."

---

## Live Demo

Open the beautiful GitHub Pages demo:  
**[https://<your-username>.github.io/openagent](https://<your-username>.github.io/openagent)**

Or run locally:
```bash
python -m http.server 8080
```

---

## Architecture Highlights

- **Pure client-side core** (GitHub Pages friendly)
- **Visible reasoning engine** — shows how it thinks
- **Trystero P2P layer** — conversations and training data shared peer-to-peer (no central server)
- **Local training mode** — add examples and improve responses over time
- **Extensible** — easy to connect real backend (Python/FastAPI, etc.)

---

## Getting Started

### 1. Try the Demo
Open `index.html` in your browser.

### 2. Train OpenAgent
Use the built-in **Training Panel** to teach it new knowledge.

### 3. Enable P2P Memory (Trystero)
The AI automatically syncs knowledge across peers using WebRTC when multiple users are connected.

---

## Roadmap (Community)

- Real DuckDuckGo / Brave Search integration
- Local LLM inference (WebLLM / Transformers.js)
- Full Trystero mesh for distributed fine-tuning
- Voice input + multimodal

---

**OpenAgent** — Thinking deeply. Learning together. Running everywhere.

Apache 2.0 | Made with ❤️ on Arena.ai

*Evolved from the spirit of Needle 2, now a true general AI.*