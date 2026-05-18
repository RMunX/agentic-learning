# Agentic Learning — Program Overview

**Goal:** Make Robin dangerous with agents in 90 days. Technically literate, hands-on capable, current.

**Cadence:** 1 hour/day, 7 days/week. Saturday is a deep-read paper day (no build).

---

## The four-section daily structure

1. **Paper of the Day** — 10–15 min skim, 45–60 min deep read on Saturdays. Source rotation: arXiv, Anthropic, DeepMind, OpenAI, Meta AI, academic labs (Stanford NLP, Princeton, Berkeley, CMU). Content rotation: foundational theory → recent SOTA → practical implementation → failure analysis → repeat.
2. **Learn to Code with Basketball** — 15–20 min. Sequential. Robin reports current lesson each morning; coach calibrates next.
3. **Agent Build Session** — 20–25 min. Scoped, thematically linked to that day's paper. Stack progression: raw `requests` + Gemini/Groq/Anthropic API (Weeks 1–2) → LangGraph (Weeks 3–4) → CrewAI / multi-agent (Weeks 5+).
4. **Synthesis** — 5 min. One reflection prompt. 3–5 sentences max.

## Rules of engagement

- **Vibe-coding rule:** At the end of every build, narrate every line of code in plain English. If you can't, the build doesn't count.
- **No frameworks until Week 3.** Raw API calls only.
- **Free resources only.** Default LLM provider: Google AI Studio (Gemini 2.0 Flash, free tier 1500 requests/day) — generous enough to never block learning. Fallback: Groq (free, fast, supports Llama 3.3 70B with tool use).
- **Daily commit.** Push to a public GitHub repo (`agentic-learning`) every day. No exceptions. The repo is the artifact.
- **One question per paper.** Hold it in mind while reading. Write the answer in synthesis.

---

## Week 1 thematic arc — "The ReAct loop and why every agent is one"

| Day | Theme | Paper | Build |
|---|---|---|---|
| 1 | The Reason-Act loop | ReAct (Yao et al. 2022) | Build a minimal ReAct agent from scratch, one tool (calculator) |
| 2 | Tool use as the primitive | Anthropic "Building effective agents" (Dec 2024) | Add a second tool (web search via DuckDuckGo HTML) |
| 3 | Function calling vs. parsing | OpenAI Function Calling (June 2023 blog + Gemini tool use docs) | Refactor Day 2 agent to use native tool-calling API instead of regex parsing |
| 4 | Failure modes | "Why Do Multi-Agent LLM Systems Fail?" (Cemri et al. 2025, arXiv 2503.13657) | Inject a deliberately broken tool. Watch agent loop forever. Add max_iterations + retry logic. |
| 5 | Memory primitive #1: scratchpad | "Generative Agents" (Park et al. 2023, arXiv 2304.03442) — Sections 3 & 4 only | Add a JSON scratchpad to your agent. Persist across turns. |
| 6 | Planning vs. reacting | Plan-and-Solve Prompting (Wang et al. 2023, arXiv 2305.04091) | Implement a "Plan → ReAct" two-stage agent |
| 7 | **Weekly review** | Deep re-read of ReAct, focusing on appendix | No build — review repo, write retrospective, plan Week 2 |

## Week 2 preview — "Memory, retrieval, RAG"
Long-term memory, embedding search, vector stores (FAISS local), the RAG pattern from scratch.

## Week 3 preview — "LangGraph"
Reimplement Weeks 1–2 builds in LangGraph. See what the framework buys you. See what it hides.

## Week 4 preview — "Multi-agent orchestration"
Two-agent debate, planner-executor, CrewAI introduction.

---

## Repo structure (set up on Day 1)

```
agentic-learning/
├── README.md                  # Progress log: day-by-day what you built
├── papers/                    # PDF or markdown notes per paper
│   └── 2026-05-14_react.md
├── builds/
│   ├── day_01_react_minimal/
│   ├── day_02_react_websearch/
│   └── ...
├── basketball/                # Learn to Code with Basketball work
└── synthesis/                 # Daily 3-5 sentence reflections
    └── 2026-05-14.md
```

## Setup checklist (do this BEFORE Day 1's build, even if it eats today's hour)

- [ ] Install Python 3.11+ (check: `python --version`)
- [ ] Install `uv` (fast modern Python package manager): `curl -LsSf https://astral.sh/uv/install.sh | sh`
- [ ] Create repo `agentic-learning` on GitHub, clone locally
- [ ] `cd agentic-learning && uv init && uv add google-genai requests python-dotenv`
- [ ] Get free Gemini API key: https://aistudio.google.com/apikey
- [ ] Create `.env` with `GEMINI_API_KEY=...` and add `.env` to `.gitignore`
- [ ] Test connection: `python -c "from google import genai; c = genai.Client(); print(c.models.generate_content(model='gemini-2.0-flash', contents='Say hi').text)"`

If setup eats the full hour today, that's fine — that *is* Day 1. The build pushes to Day 2.
