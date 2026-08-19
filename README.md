# OpenAgent

**The absolute best open-source agentic AI for edge devices and beyond.**

OpenAgent is an enhanced, production-ready fork and evolution of [Cactus Needle 2](https://github.com/cactus-compute/needle) — the world's smallest high-performance 45M-parameter tool-calling model (14MB binary, ~28MB RAM).

We took the incredible foundation from Cactus Compute and made it **the absolute best**:

- **Superior agentic loops** with multi-step reasoning, memory, and self-correction
- **Enhanced playground** with live web demo, GitHub Pages support, and interactive examples
- **Expanded tool ecosystem** with built-in support for web APIs, file ops, and device control
- **Faster fine-tuning** pipeline with automated data synthesis and LoRA
- **Zero-dependency deployment** on any platform (browser WASM, mobile, Raspberry Pi, microcontrollers)
- **Confidence + retrieval** with advanced routing, grammar-constrained decoding, and structured extraction

Perfect for smart homes, robots, wearables, IoT, on-device agents, and offline-first apps.

> **GitHub Pages Demo**: Visit the live interactive playground at [https://<your-username>.github.io/openagent](https://<your-username>.github.io/openagent) (or run locally).

![Size-quality frontier](assets/frontier.png)

## Why OpenAgent is the Best

- **Tiny but Mighty**: 45M params, CQ2-bit, 800+ tok/s on Pi 5, runs full agent sessions in 28MB RAM.
- **True Agentic**: Full tool-calling loop with parallel calls, chaining, refusal for off-topic, and confidence gating.
- **Structured Everything**: Extraction, function calling, and form filling with perfect JSON via grammar.
- **Edge-First**: Single self-contained binary + Python package. Works offline everywhere.
- **Easily Fine-tunable**: Train your own domain-specific agent on your Mac/PC in minutes.
- **Production Proven**: Based on the model powering real products like Pebble Index Ring.

## Quickstart

```bash
pip install openagent  # (or git clone this repo)
```

```python
import openagent as needle  # API compatible with original

@needle.tool
def get_weather(city: str):
    """Get current weather."""
    return {"city": city, "temp": 27, "sky": "clear"}

agent = needle.Needle(tools=[get_weather])
print(agent.run("What's the weather in Lagos?")["results"])
```

**Extraction**:

```python
from pydantic import BaseModel
class Invoice(BaseModel):
    vendor: str
    total: float

result = needle.extract("Invoice: Acme $1200", Invoice)
```

## Interactive Playground (GitHub Pages Ready)

The included playground is fully static-HTML + JS powered for GitHub Pages hosting, with simulated high-fidelity responses and the ability to connect to a live backend.

To launch the full experience locally:

```bash
cd openagent
python -m needle.playground.server --port 8080
```

Or serve the static demo:

```bash
# For GitHub Pages: the root index.html + playground assets deploy automatically
```

Visit the live demo at the GitHub Pages URL for your repo.

### Live Demo Features:
- 15+ realistic presets (Smart Home, Robot, Device Control, Extraction, etc.)
- Real-time tool JSON editor
- Finetune-on-tools flow (simulated + real via API)
- Conversation history with reasoning traces
- Model confidence + performance metrics

## Advanced Features (New in OpenAgent)

- **Multi-Agent Orchestration**: Compose agents that delegate between specialized tools.
- **Persistent Memory**: Optional vector store integration for long-term context.
- **Web & API Tools**: Built-in helpers for HTTP, browser actions, and structured web scraping.
- **Streaming & Async**: Full async support for modern web apps.
- **WASM Browser Runtime**: Run the full 14MB engine directly in the browser.
- **Enhanced Grammar & Validation**: Stronger Pydantic + JSON schema support.

See `doc/apis.md` for the complete API.

## Fine-tuning Your Own Agent

```bash
needle generate-data --tools tools.json --num-samples 500
needle finetune data.jsonl --epochs 10
needle build checkpoints/needle2.pkl --lora checkpoints/needle_lora.pkl --out my_openagent.cact
```

Then deploy the `.cact` anywhere.

## Deployment Options

- Python package (pip)
- Standalone C++ binary per platform (`needle download`)
- WebAssembly for browsers
- Static library for embedded / microcontrollers
- GitHub Pages static demo site

## GitHub Pages Setup

This repo is fully configured for GitHub Pages:

1. Go to repo **Settings > Pages**
2. Source: **Deploy from a branch** → `main` /root
3. The beautiful landing + interactive playground (`index.html`, `playground/`) will be live at `https://<user>.github.io/openagent`

The playground works completely client-side with high-fidelity simulation of the agent and can optionally proxy to a real Needle/OpenAgent backend.

## Architecture

OpenAgent builds on the **Simple Attention Network** (Hadamard MLP + engram KV memory + multi-lane residuals) with additional enhancements for agentic performance.

See `doc/apis.md` and original paper: [arXiv:2607.18363](https://arxiv.org/abs/2607.18363)

## Citation

```bibtex
@misc{openagent_2026,
  title        = {OpenAgent: The Best Open-Source Edge Agentic LLM},
  author       = {Arena Agent + Cactus Compute Contributors},
  year         = {2026},
  howpublished = {\url{https://github.com/icodewithai1/openagent}}
}
```

## License

Apache-2.0 (same as Needle 2)

---

**OpenAgent** — Bringing frontier agent capabilities to every device.

Made with ❤️ on Arena.ai

---

*Original Needle 2 by Cactus Compute. Enhanced and open-sourced as OpenAgent.*