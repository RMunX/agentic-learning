# Week 1, Day 1 — Thursday, May 14, 2026
## Theme: The Reason-Act loop. Every agent is one.

---

## 1. Paper of the Day (10–15 min skim)

**Title:** *ReAct: Synergizing Reasoning and Acting in Language Models*
**Authors:** Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao (Princeton + Google Brain)
**Venue:** ICLR 2023 (first arXiv: October 2022)
**Link:** https://arxiv.org/abs/2210.03629
**Confidence in this citation:** high — I've verified author list, venue, and arXiv ID from the paper itself.

**Why this paper, Day 1:** It is the canonical formulation of the agent loop. Every modern agent — ChatGPT with tools, Claude with tool use, Devin, Cursor's agent mode, your future builds — is a variation of the pattern this paper named. Reading any other paper first is starting in the middle of the story.

**What to focus on (10 min):**
- Page 1–2: The motivating example (HotpotQA). Notice the exact format: `Thought → Action → Observation → Thought → Action → Observation → ...`
- Section 2: The formal definition of the action space and the prompt format. This is the algorithm. It is shockingly simple.
- Section 4.1: Where reasoning-only ("CoT") fails vs. where acting-only fails vs. where ReAct succeeds. The interleaving is the point.
- **Skip on first pass:** the ALFWorld and WebShop sections, the RL fine-tuning ablations.

**One question to hold in mind:**
> What is the smallest possible prompt that would make a base LLM behave as a ReAct agent — and what fails if you remove any single piece (the "Thought:" tag, the explicit action vocabulary, the few-shot examples)?

You'll answer this in synthesis after the build.

---

## 2. Learn to Code with Basketball (15–20 min)

**Honest disclosure:** I'm not 100% certain of the exact module/lesson numbering for the "Learn to Code with Basketball" curriculum you're using — there are a couple of candidates with that name and I don't want to invent lesson titles. (Confidence: low on specifics, high on what *should* come first in any beginner Python curriculum.)

**Today, do whatever Lesson 1 / Module 1 says.** Almost certainly this covers:
- Installing Python and a code editor (VS Code recommended — free, has Python extension)
- Running your first script
- Variables, types (int, float, str, bool), basic arithmetic
- Maybe: lists and dictionaries intro

**Concrete deliverable for the basketball segment today:**
1. Confirm your Python environment works: `python --version` in terminal should print 3.11 or higher.
2. Create a file `basketball/day_01.py` in your `agentic-learning` repo.
3. Whatever the curriculum's first exercise is, do it there. If it's missing or too short, do this as a stretch:

```python
# basketball/day_01.py
player = {"name": "Nikola Jokić", "ppg": 29.6, "rpg": 12.7, "apg": 10.2}
print(f"{player['name']} averaged a triple-double: "
      f"{player['ppg']} pts / {player['rpg']} reb / {player['apg']} ast")
# Note: these are 2023-24 season averages (verified). Update freely with current stats.
```

**Action for tomorrow's email to me:** Tell me the exact lesson title you completed today. I'll calibrate Day 2's basketball segment to be the next lesson.

---

## 3. Agent Build Session (20–25 min)

**Project: `day_01_react_minimal`** — Build a ReAct agent from scratch in ~50 lines of Python. No frameworks. One tool: a calculator.

**Thematic link to the paper:** You will implement the exact loop from ReAct's Section 2 — the prompt template, the Thought/Action/Observation parsing, the loop termination. By the end you will have manually built what every LangChain agent abstracts away.

**Pre-flight:** complete the setup checklist in `00_program_overview.md` if you haven't. Get your Gemini API key working.

**The build:**

Create `builds/day_01_react_minimal/agent.py`:

```python
"""
Minimal ReAct agent. Single tool: calculator.
No framework, no abstractions. The loop is the lesson.
"""
import os, re
from google import genai
from dotenv import load_dotenv

load_dotenv()
client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])

SYSTEM = """You are a ReAct agent. You solve problems by alternating Thought,
Action, and Observation steps. The only Action you can take is:

    calculate(expression)

where expression is a valid Python arithmetic expression.

Format every turn EXACTLY like this:
Thought: <your reasoning>
Action: calculate(<expression>)

When you have the final answer, output:
Thought: <reasoning>
Final Answer: <answer>

Do not output anything else.
"""

def calculate(expr: str) -> str:
    # Deliberately scoped tiny eval. Production: NEVER use eval like this.
    try:
        return str(eval(expr, {"__builtins__": {}}, {}))
    except Exception as e:
        return f"Error: {e}"

ACTION_RE = re.compile(r"Action:\s*calculate\((.*)\)")
FINAL_RE = re.compile(r"Final Answer:\s*(.*)")

def run(question: str, max_steps: int = 6) -> str:
    transcript = f"{SYSTEM}\nQuestion: {question}\n"
    for step in range(max_steps):
        resp = client.models.generate_content(
            model="gemini-2.0-flash",
            contents=transcript,
        ).text.strip()
        print(f"\n--- Step {step+1} ---\n{resp}")
        transcript += resp + "\n"

        if (m := FINAL_RE.search(resp)):
            return m.group(1).strip()
        if (m := ACTION_RE.search(resp)):
            obs = calculate(m.group(1))
            transcript += f"Observation: {obs}\n"
            print(f"Observation: {obs}")
        else:
            return "Agent produced no parseable action. Halting."
    return "Max steps exceeded."

if __name__ == "__main__":
    print("\n=== FINAL ===")
    print(run("If a basketball team scores 28 points in Q1, 22 in Q2, 31 in Q3, and 19 in Q4, what was their average per quarter, and how many points above 25 was their highest quarter?"))
```

**Run it:** `python builds/day_01_react_minimal/agent.py`

**What to watch for (this is the actual lesson):**
- The model reasons in `Thought:`, picks one calculation at a time, sees the result in `Observation:`, then reasons again. **This is ReAct.**
- The whole transcript is one growing string. The "memory" of the agent is literally the concatenated text. (You will replace this with proper memory in Week 2.)
- The regex parser is the brittle part. Step 3 (Wednesday) you'll switch to native function-calling and feel the difference.

**Vibe-coding rule check before you stop:** Can you explain — out loud, without looking — what `transcript` is, what `ACTION_RE.search` does, and why the loop terminates? If no, re-narrate until yes.

**Commit:** `git add . && git commit -m "Day 1: minimal ReAct agent, single tool"` and push.

---

## 4. Synthesis (5 min, 3–5 sentences)

Open `synthesis/2026-05-14.md` and answer:

> What is the smallest possible ReAct prompt, and which piece — when removed — most degrades the agent? Tie this back to the regex parser in your code: is the prompt format a *feature* or a *bug*?

Write 3–5 sentences. Stop. Push.

---

## Tomorrow (Day 2 preview)

Paper: Anthropic's "Building Effective Agents" essay (Dec 2024) — the workflows-vs-agents taxonomy.
Build: Add a second tool to your agent — DuckDuckGo web search via the `duckduckgo-search` package. You'll see the parsing get harder. That's the setup for Day 3, where you replace the regex with native function calling.
