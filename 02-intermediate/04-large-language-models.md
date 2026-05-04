# 04 — Large Language Models (LLMs)

## LLM ဆိုတာ ဘာလဲ?

**Large Language Models (LLMs)** ဆိုတာ data အများအပြားဖြင့် train လုပ်ထားသော deep learning models ဖြစ်ပြီး natural language ကို နားလည်ပြီး generate လုပ်နိုင်သော capability ရှိပါသည်။ LLMs များသည် **transformer** architecture အပေါ် အခြေခံပါသည်။

**အဓိက အချက်:** LLMs များသည် giant statistical prediction machines ဖြစ်ပြီး sequence ထဲမှ နောက် word ကို ထပ်ကာထပ်ကာ predict လုပ်ပါသည်။

---

## LLMs ရဲ့ အရေးပါပုံ

LLMs များသည် technology နှင့် လူသားများကြား interaction ပုံစံကို ပြောင်းလဲစေပါသည်:

- **Unstructured human language** ကို scale ဖြင့် handle လုပ်နိုင်သော **ပထမဆုံး AI system** ဖြစ်ပါသည်
- Traditional search engines များထက် **deeper context, nuance နှင့် reasoning** ကို capture လုပ်နိုင်ပါသည်
- Summarization, code debugging, legal drafting စသည့် **applications အမျိုးမျိုး** တွင် adapt လုပ်နိုင်ပါသည်

---

## LLM Training Process

### Step 1: Data Collection နှင့် Preprocessing

```
Billions/Trillions of words
    ↓
Books, articles, websites, code, text sources
    ↓
Cleaning (errors, duplication, undesirable content ဖယ်ရှားခြင်း)
    ↓
Preprocessed training data
```

### Step 2: Tokenization

Text ကို machine-readable units ဖြစ်သော **tokens** များအဖြစ် ခွဲခြင်း:

```
"I love AI" → ["I", "love", "AI"]
"unhappiness" → ["un", "happiness"]
```

- Tokens များသည် words, subwords, သို့မဟုတ် characters ဖြစ်နိုင်ပါသည်
- Rare နှင့် novel words များကို consistently handle လုပ်နိုင်ပါသည်

### Step 3: Embedding

Token တစ်ခုချင်းစီကို numbers vector ဖြစ်သော **embedding** အဖြစ် map လုပ်ပါသည်:

```
"king" → [0.2, -0.5, 0.8, 0.1, ...]  (hundreds/thousands of dimensions)
```

Semantically similar words များသည် vector space ထဲမှာ အနီးကပ် ရှိပါသည်:
- "king" နှင့် "queen" → အနီးကပ်
- "king" နှင့် "apple" → ဝေးကွာ

### Step 4: Self-supervised Pre-training

Model သည် massive unlabeled data ဖြင့် self-supervised learning ဖြင့် train ဖြစ်ပါသည်:

```
Input:  "The cat sat on the ___"
Target: "mat"

Input:  "Paris is the capital of ___"
Target: "France"
```

Model သည် millions of examples ဖြင့် predict လုပ်ပြီး **loss function** ဖြင့် error ကို တွက်ချက်ပါသည်။ **Backpropagation** နှင့် **gradient descent** ဖြင့် weights များကို update လုပ်ပါသည်။

### Step 5: Self-Attention ဖြင့် Context Learning

Training အတွင်း model သည် self-attention ဖြင့် learn လုပ်ပါသည်:
- Grammar patterns
- Facts နှင့် knowledge
- Reasoning structures
- Writing styles

---

## LLM Parameters

**Parameters** ဆိုတာ model ရဲ့ neural network ထဲမှ weights နှင့် biases အားလုံး ပေါင်းစု ဖြစ်ပါသည်။

| Model | Parameters | နှစ် |
|-------|-----------|------|
| GPT-2 | 1.5B | 2019 |
| GPT-3 | 175B | 2020 |
| Llama 2 70B | 70B | 2023 |
| GPT-4 | ~1.7T (est.) | 2023 |
| Llama 3 | 8B-405B | 2024 |

**Small Language Models (SLMs):** Parameters နည်းသော models များဖြစ်ပြီး smaller devices များတွင် deploy လုပ်နိုင်ပါသည်။

---

## LLM Fine-tuning

Pre-training ပြီးနောက် LLM ကို specific contexts များအတွက် fine-tune လုပ်နိုင်ပါသည်:

### 1. Supervised Fine-tuning
- Smaller, labeled dataset ဖြင့် additional training
- Specific tasks (summarization, classification, customer support) အတွက် adapt လုပ်ခြင်း
- Domain-specific customization (ဥပမာ: medical documents ဖြင့် healthcare chatbot)

### 2. RLHF (Reinforcement Learning from Human Feedback)
- Humans များက model outputs ကို rank လုပ်ပေးခြင်း
- Model ကို humans ပိုနှစ်သက်သော outputs များ ထုတ်လုပ်ရန် train လုပ်ခြင်း
- **Alignment** — Outputs များကို useful, safe, human values နှင့် ကိုက်ညီအောင် လုပ်ခြင်း

### 3. Instruction Tuning
- Model ကို human instructions များကို ပိုကောင်းစွာ follow လုပ်ရန် train လုပ်ခြင်း
- User intent နှင့် ပိုကိုက်ညီသော responses များ ထုတ်ပေးခြင်း

### 4. Reasoning Models
- Complex problems ကို smaller steps များအဖြစ် ခွဲခြမ်းရန် fine-tune လုပ်ခြင်း
- "Reasoning traces" ဖြင့် multi-step decision-making လုပ်ခြင်း
- Chain-of-thought reasoning သင်ကြားပေးခြင်း

---

## LLM Inference

Training ပြီးနောက် LLM သည် **inference** ဖြင့် အလုပ်လုပ်ပါသည်:

```
User Prompt
    ↓
Tokenize prompt
    ↓
Convert to embeddings
    ↓
Transformer ဖြင့် process လုပ်ခြင်း
    ↓
Next token probabilities တွက်ချက်ခြင်း
    ↓
Most likely token ကို output လုပ်ခြင်း
    ↓
Repeat until complete
```

Model သည် final answer ကို ကြိုတင် "မသိ" ပါ။ Training မှ learn လုပ်ထားသော statistical relationships များကို အသုံးပြု၍ token တစ်ခုချင်းစီကို predict လုပ်ပါသည်။

---

## Context Window

**Context window** ဆိုတာ model တစ်ခု text generate လုပ်နေစဉ် "မြင်" နိုင်ပြီး အသုံးပြုနိုင်သော tokens အများဆုံး အရေအတွက် ဖြစ်ပါသည်။

| Model | Context Window |
|-------|---------------|
| GPT-2 | 1,024 tokens |
| GPT-3 | 4,096 tokens |
| GPT-4 | 128K tokens |
| Claude 3 | 200K tokens |
| Gemini 1.5 | 1M+ tokens |

Context window ပိုကြီးပါက research papers တစ်ခုလုံး summarize လုပ်ခြင်း၊ large codebases မှာ code assistance လုပ်ခြင်း၊ long conversations များ လုပ်ခြင်း စသည်တို့ကို ဖြစ်နိုင်စေပါသည်။

---

## Temperature နှင့် Sampling

### Temperature
**LLM temperature** ဆိုတာ model မှ generate လုပ်သော text ရဲ့ randomness ကို control လုပ်ပါသည်။

| Temperature | Effect |
|-------------|--------|
| **Low (0.0-0.3)** | More focused, deterministic, predictable |
| **Medium (0.4-0.7)** | Balanced creativity နှင့် coherence |
| **High (0.8-1.0+)** | More creative, diverse, random |

### Top-k / Top-p Sampling
- **Top-k** — အလားအလာ အရှိဆုံး tokens k ခုကိုသာ consider လုပ်ခြင်း
- **Top-p (Nucleus Sampling)** — Cumulative probability p ထိ ရောက်သည်အထိ tokens များကို consider လုပ်ခြင်း

---

## Prompt Engineering

**Prompt engineering** ဆိုတာ additional training မလိုဘဲ general-purpose LLM မှ domain-specific knowledge ရယူသော အလွယ်ဆုံးနှင့် အမြန်ဆုံး နည်းလမ်း ဖြစ်ပါသည်။

**Techniques:**
- **Zero-shot** — Example မပါဘဲ prompt ပေးခြင်း
- **Few-shot** — Examples အနည်းငယ် ထည့်ပေးခြင်း
- **Chain-of-thought** — Step-by-step reasoning ကို တောင်းဆိုခြင်း
- **Role prompting** — "Answer as a healthcare professional" ကဲ့သို့ role သတ်မှတ်ပေးခြင်း

---

## ထိပ်တန်း LLMs များ

| Model | Developer | အဓိက feature |
|-------|-----------|--------------|
| **GPT-4** | OpenAI | Multimodal, reasoning |
| **Claude 3** | Anthropic | Constitutional AI, long context |
| **Gemini** | Google | Multimodal, search integration |
| **Llama 3** | Meta | Open-source |
| **Mistral** | Mistral AI | Efficient, open-source |
| **Granite** | IBM | Enterprise-focused |

---

## Summary

- LLMs ဆိုတာ transformer architecture အပေါ် အခြေခံသော deep learning models ဖြစ်ပါသည်
- Massive data ဖြင့် self-supervised pre-training လုပ်ပြီး fine-tuning ဖြင့် adapt လုပ်ပါသည်
- Tokenization → Embedding → Self-attention → Inference ဖြင့် အလုပ်လုပ်ပါသည်
- Parameters billions ပါဝင်ပြီး context window သည် tokens ရာထောင်မှ သန်းပေါင်းများစွာ ရှိနိုင်ပါသည်
- Temperature, sampling, prompt engineering ဖြင့် outputs ကို control လုပ်နိုင်ပါသည်
- GPT-4, Claude, Gemini, Llama စသည့် models များ ထိပ်တန်း ရောက်နေပါသည်

---

> **နောက်တစ်ဆင့်:** [05-computer-vision.md](./05-computer-vision.md) — Computer Vision သင်ယူပါ
