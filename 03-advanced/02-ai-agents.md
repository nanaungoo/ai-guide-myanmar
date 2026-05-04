# 02 — AI Agents & Agentic AI

## AI Agent ဆိုတာ ဘာလဲ?

**AI Agent** ဆိုတာ user သို့မဟုတ် system တစ်ခုအတွက် human intervention မပါဘဲ tasks များကို perform လုပ်ပြီး goals များကို accomplish လုပ်နိုင်သော autonomous AI program ဖြစ်ပါသည်။ Agent သည် ၎င်းရဲ့ workflow ကို ကိုယ်တိုင် design လုပ်ပြီး available tools များကို အသုံးပြု၍ အလုပ်လုပ်ပါသည်။

**အဓိက အချက်:** Chatbots များနှင့် မတူပါ — agents များသည် predefined constraints ထက်ကျော်လွန်ပြီး autonomy, goal-driven behavior, adaptability တို့ ပြသပါသည်။

---

## Gen AI vs. AI Agents

| အင်္ဂါရပ် | Generative AI | AI Agents |
|-----------|--------------|-----------|
| **Focus** | Content ဖန်တီးခြင်း | Tasks လုပ်ဆောင်ခြင်း |
| **Autonomy** | Limited (prompt-based) | High (goal-driven) |
| **Tools** | မသုံးပါ | Other apps/services များ အသုံးပြုခြင်း |
| **ဥပမာ** | "Best time to climb Mt. Everest" | Best time + flight booking + hotel reservation |

---

## AI Agent ရဲ့ Architecture

```
┌─────────────────────────────────────────┐
│              AI Agent                    │
│                                          │
│  ┌──────────┐    ┌──────────────────┐   │
│  │ LLM      │───→│ Planning         │   │
│  │ (Brain)  │    │ (Task breakdown) │   │
│  └──────────┘    └──────────────────┘   │
│       │                    │              │
│       ↓                    ↓              │
│  ┌──────────┐    ┌──────────────────┐   │
│  │ Memory   │    │ Tool Use         │   │
│  │ (Context)│    │ (APIs, apps)     │   │
│  └──────────┘    └──────────────────┘   │
│                       │                  │
│                       ↓                  │
│              ┌──────────────────┐       │
│              │ Action/Output    │       │
│              └──────────────────┘       │
└─────────────────────────────────────────┘
```

### 1. LLM (Brain)
- Agent ရဲ့ core reasoning engine
- Natural language understanding နှင့် generation
- Decision-making နှင့် planning

### 2. Planning
- Complex tasks ကို smaller subtasks များအဖြစ် ခွဲခြမ်းခြင်း
- Task execution order ကို determine လုပ်ခြင်း
- Dynamic replanning (obstacles ကြုံပါက)

### 3. Memory
- **Short-term memory** — Current conversation/task context
- **Long-term memory** — Past interactions, learned knowledge
- **Working memory** — Active task state

### 4. Tool Use
- External APIs များခေါ်ခြင်း (search, database, calculator)
- Code execution
- File operations
- Web browsing

### 5. Action/Output
- Task results produce လုပ်ခြင်း
- Users သို့ reports ပေးခြင်း
- Further actions trigger လုပ်ခြင်း

---

## Agentic AI ဆိုတာ ဘာလဲ?

**Agentic AI** ဆိုတာ AI agents အများအပြားကို coordinate/orchestrate လုပ်၍ single agent တစ်ခုတည်းထက် ပိုရှုပ်ထွေးသော task သို့မဟုတ် goal ကို accomplish လုပ်သော system ဖြစ်ပါသည်။

### Multi-agent System

```
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Agent 1  │  │ Agent 2  │  │ Agent 3  │
│ (Research)│  │ (Writing)│  │ (Review) │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │              │              │
     └──────────────┼──────────────┘
                    │
              ┌─────┴─────┐
              │Orchestrator│
              └───────────┘
```

**အကျိုးကျေးဇူး:** Agents အများအပြား ပေါင်းစပ်လုပ်ဆောင်ခြင်းဖြင့် single agent ထက် ပိုကောင်းသော results ရနိုင်ခြင်း။

---

## Agent Types

### 1. Simple Reflex Agents
- Current percept အပေါ် အခြေခံ၍ rules အတိုင်း respond လုပ်ခြင်း
- Internal state မရှိပါ
- ဥပမာ: Thermostat

### 2. Model-based Agents
- Environment ရဲ့ internal model ကို ထိန်းထားခြင်း
- Partially observable environments အတွက် သင့်လျော်ခြင်း

### 3. Goal-based Agents
- Specific goals များကို achieve လုပ်ရန် plan ဆွဲခြင်း
- Goal achievement အပေါ် အခြေခံ၍ actions ရွေးချယ်ခြင်း

### 4. Utility-based Agents
- "Best" outcome ကို ရွေးချယ်ရန် utility function အသုံးပြုခြင်း
- Multiple possible outcomes များကြား နှိုင်းယှဉ်ခြင်း

### 5. Learning Agents
- Experience မှ learn လုပ်ပြီး performance တိုးတက်အောင် လုပ်ခြင်း
- Feedback အပေါ် အခြေခံ၍ adapt လုပ်ခြင်း

---

## LLM-based Agent Patterns

### 1. ReAct (Reasoning + Acting)
```
Thought → Action → Observation → Thought → Action → ...
```
- Reasoning နှင့် acting ကို interleave လုပ်ခြင်း
- Step-by-step problem solving

### 2. Plan-and-Execute
```
Plan → Execute Step 1 → Execute Step 2 → ... → Result
```
- ကြိုတင် plan ဆွဲပြီး execute လုပ်ခြင်း

### 3. ReWOO (Reasoning Without Observation)
```
Plan all steps → Execute all steps → Combine results
```
- Steps အားလုံးကို plan လုပ်ပြီးမှ execute လုပ်ခြင်း
- More efficient (fewer LLM calls)

### 4. Tool-use Agent
```
User Query → LLM decides tool → Execute tool → Process result → Response
```
- External tools များကို intelligently select လုပ်ခြင်း

---

## Agent ရဲ့ လက်တွေ့ အသုံးချမှုများ

| အသုံးချပုံ | ဖော်ပြချက် |
|------------|------------|
| **Customer Service** | Complex queries ဖြေရှင်းပေးခြင်း |
| **Software Development** | Code writing, debugging, testing |
| **Research** | Information gathering, analysis, report writing |
| **Data Analysis** | Data processing, visualization, insights |
| **Task Automation** | Multi-step workflows automate လုပ်ခြင်း |
| **Personal Assistants** | Calendar, email, travel planning |
| **Root Cause Analysis** | System issues diagnose လုပ်ခြင်း |

---

## Agent Safety & Governance

Agents များသည် autonomous ဖြစ်သောကြောင့် safety အရေးကြီးပါသည်:

| Concern | ဖော်ပြချက် |
|---------|------------|
| **Transparency** | Agent ဘာကြောင့် decision ချမှန်း နားလည်နိုင်ရန် |
| **Control** | Human oversight ထိန်းထားနိုင်ရန် |
| **Accountability** | Agent actions အတွက် တာဝန်ရှိမှု |
| **Safety Boundaries** | Agent လုပ်ဆောင်နိုင်သော actions ကို ကန့်သတ်ခြင်း |

---

## Agent Frameworks များ

| Framework | Developer | အဓိက feature |
|-----------|-----------|--------------|
| **LangChain/LangGraph** | LangChain | Tool use, chain composition |
| **AutoGen** | Microsoft | Multi-agent conversations |
| **CrewAI** | CrewAI | Role-based agent teams |
| **OpenAI Assistants API** | OpenAI | Built-in tool use |
| **IBM watsonx Orchestrate** | IBM | Enterprise agents |

---

## Summary

- AI Agent ဆိုတာ autonomous AI program ဖြစ်ပြီး human intervention မပါဘဲ tasks များကို perform လုပ်ပါသည်
- LLM (brain), planning, memory, tool use, action တို့ ပါဝင်ပါသည်
- Agentic AI ဆိုတာ agents အများအပြား coordinate လုပ်သော system ဖြစ်ပါသည်
- ReAct, Plan-and-Execute, Tool-use စသည့် patterns များ ရှိပါသည်
- Customer service, software development, research, automation စသည်တို့တွင် အသုံးပြုပါသည်
- Transparency, control, accountability, safety သည် အရေးကြီးပါသည်

---

> **နောက်တစ်ဆင့်:** [03-fine-tuning-rlhf.md](./03-fine-tuning-rlhf.md) — Fine-tuning & RLHF သင်ယူပါ
