# 03 — Fine-tuning & RLHF

## Model Customization ဆိုတာ ဘာလဲ?

Pre-trained foundation model တစ်ခုကို specific task သို့မဟုတ် domain အတွက် adapt လုပ်ခြင်းကို **model customization** ဟု ခေါ်ပါသည်။ ဒီ process သည် general-purpose model ကို specialized application အတွက် ပိုထိရောက်အောင် လုပ်ပေးပါသည်။

---

## Customization Approaches

### 1. Prompt Engineering (No Training)
- Additional training မလိုပါ
- Prompt ကို modify လုပ်၍ model behavior ပြောင်းလဲခြင်း
- အလွယ်ဆုံးနှင့် အမြန်ဆုံး approach

### 2. Retrieval Augmented Generation (RAG)
- External knowledge ထည့်ပေးခြင်း
- Model parameters ပြောင်းလဲခြင်း မရှိပါ

### 3. Fine-tuning (Additional Training)
- Model parameters အချို့ သို့မဟုတ် အားလုံးကို update လုပ်ခြင်း
- Domain-specific data ဖြင့် additional training

### 4. Full Training (From Scratch)
- Model ကို အစမှ train လုပ်ခြင်း
- ကုန်ကျစရိတ် အကြီးဆုံး

---

## Fine-tuning ဆိုတာ ဘာလဲ?

**Fine-tuning** ဆိုတာ pre-trained model ကို smaller, task-specific labeled dataset ဖြင့် additional training လုပ်ခြင်း ဖြစ်ပါသည်။

### Fine-tuning Process

```
Pre-trained Model
    ↓
Task-specific Labeled Data ပြင်ဆင်ခြင်း
    ↓
Model ကို new data ဖြင့် train ထပ်လုပ်ခြင်း
    ↓
Weights update လုပ်ခြင်း
    ↓
Fine-tuned Model (task-specific performance ပိုကောင်းခြင်း)
```

### Fine-tuning Types

#### A. Full Fine-tuning
- Model parameters အားလုံးကို update လုပ်ခြင်း
- အကောင်းဆုံး results ရနိုင်ခြင်း
- Compute resources အများဆုံး လိုအပ်ခြင်း
- Catastrophic forgetting ဖြစ်နိုင်ခြင်း (old knowledge ဆုံးရှုံးခြင်း)

#### B. Parameter-Efficient Fine-tuning (PEFT)
- Parameters အနည်းငယ်သာ update လုပ်ခြင်း
- ပို၍ efficient ဖြစ်ခြင်း

**Techniques:**

| Technique | ဖော်ပြချက် |
|-----------|------------|
| **LoRA** (Low-Rank Adaptation) | Weight matrices ထဲကို small trainable matrices ထည့်ခြင်း |
| **QLoRA** | LoRA + quantization (memory ပိုသက်သာခြင်း) |
| **Prefix Tuning** | Input prefix ထဲကို trainable vectors ထည့်ခြင်း |
| **Adapter Layers** | Small adapter layers ထည့်ခြင်း |
| **Prompt Tuning** | Prompt embeddings ကို learn လုပ်ခြင်း |

---

## Fine-tuning Data Preparation

### Data Format

Fine-tuning data ကို အများအားဖြင့် instruction-response pairs အဖြစ် ပြင်ဆင်ပါသည်:

```json
{
  "instruction": "What is machine learning?",
  "input": "",
  "output": "Machine learning is a subset of AI that enables computers to learn from data..."
}
```

### Data Quality အရေးကြီးပုံ

- **Quality > Quantity** — အရည်အသွေးကောင်းသော data နည်းနည်းသည် အရည်အသွေးညံ့သော data များများထက် ပိုကောင်းပါသည်
- **Diversity** — အမျိုးမျိုးသော scenarios များ ပါဝင်ရန်
- **Consistency** — Labels များ တသမတ်တည်း ဖြစ်ရန်
- **Representativeness** — Real-world use cases များကို represent လုပ်ရန်

---

## RLHF (Reinforcement Learning from Human Feedback)

### RLHF ဆိုတာ ဘာလဲ?

**RLHF** ဆိုတာ human feedback ကို အသုံးပြု၍ model ကို fine-tune လုပ်သော technique ဖြစ်ပါသည်။ Model outputs များကို humans များက rank/score လုပ်ပြီး model ကို human preferences နှင့် ကိုက်ညီအောင် train လုပ်ပါသည်။

### RLHF Process

```
Step 1: Supervised Fine-tuning (SFT)
    Pre-trained Model + Labeled Data → SFT Model

Step 2: Reward Model Training
    SFT Model → Generate multiple outputs
    Humans rank outputs → Reward Model train လုပ်ခြင်း

Step 3: RL Optimization (PPO)
    SFT Model + Reward Model → PPO ဖြင့် optimize လုပ်ခြင်း
    → Aligned Model
```

### Step 1: Supervised Fine-tuning (SFT)
- Pre-trained model ကို high-quality labeled data ဖြင့် fine-tune လုပ်ခြင်း
- Model ကို instruction-following format သင်ပေးခြင်း

### Step 2: Reward Model Training
```
Prompt → SFT Model → Response A, B, C, D
Human ranks: B > C > A > D
Reward Model ကို ranking data ဖြင့် train လုပ်ခြင်း
```
- Humans များက model outputs ကို preference အလိုက် rank လုပ်ပေးခြင်း
- Reward model သည် human preferences ကို learn လုပ်ပါသည်
- Reward model သည် output quality ကို predict လုပ်ပေးပါသည်

### Step 3: RL Optimization (PPO)
- SFT model ကို reward model ဖြင့် optimize လုပ်ခြင်း
- **PPO (Proximal Policy Optimization)** algorithm အသုံးပြုခြင်း
- Model outputs များ ပိုကောင်းလာခြင်း

---

## Alignment

**Alignment** ဆိုတာ model outputs များကို useful, safe, နှင့် human values နှင့် ကိုက်ညီအောင် လုပ်ခြင်း ဖြစ်ပါသည်။

### Alignment Types

| Type | ဖော်ပြချက် |
|------|------------|
| **Helpful** | User requests များကို ထိထိရောက်ရောက် ဖြေကြားခြင်း |
| **Harmless** | Harmful, dangerous, unethical content မထုတ်ခြင်း |
| **Honest** | Factual, accurate information ပေးခြင်း; uncertainty ကို ဝန်ခံခြင်း |

### Stylistic Alignment
- Model ကို specific style (casual, humorous, brand-consistent) ဖြင့် respond လုပ်ရန် train လုပ်ခြင်း
- တူညီသော tasks များအတွက် ဖြစ်သော်လည်း output style ကို ပြောင်းလဲခြင်း

---

## DPO (Direct Preference Optimization)

RLHF ရဲ့ alternative approach:

```
RLHF:  Reward Model train → PPO optimization
DPO:   Preferences ကို directly model optimization ထဲ ထည့်ခြင်း
```

- Reward model သီးခြား train လုပ်စရာ မလိုပါ
- ပို၍ simple ဖြစ်ပြီး stable training
- လက်ရှိတွင် အသုံးများလာပါသည်

---

## Instruction Tuning

**Instruction tuning** ဆိုတာ model ကို human instructions များကို ပိုကောင်းစွာ follow လုပ်ရန် train လုပ်သော technique ဖြစ်ပါသည်။

```
Instruction Dataset:
{
  "instruction": "Summarize the following article...",
  "input": "Article text...",
  "output": "Summary..."
}
```

- Pre-trained LLMs များသည် inherently instruction-following အတွက် optimized မဟုတ်ပါ
- Instruction tuning သည် user intent နှင့် ပိုကိုက်ညီသော responses များ ထုတ်ပေးပါသည်

---

## Domain-specific Fine-tuning

| Domain | Data Type | ဥပမာ Use Case |
|--------|-----------|---------------|
| **Medical** | Medical Q&A, clinical notes | Healthcare chatbot |
| **Legal** | Legal documents, case law | Legal assistant |
| **Finance** | Financial reports, analyses | Financial advisor |
| **Code** | Programming datasets | Code assistant |
| **Customer Service** | Support conversations | Support chatbot |

---

## Fine-tuning Best Practices

1. **Start small** — Small dataset ဖြင့် experiment လုပ်ပါ
2. **Quality data** — High-quality, diverse training data အသုံးပြုပါ
3. **Evaluate regularly** — Validation set ဖြင့် performance monitor လုပ်ပါ
4. **Avoid overfitting** — Early stopping, regularization အသုံးပြုပါ
5. **Use PEFT** — Compute resources သက်သာရန် LoRA/QLoRA အသုံးပြုပါ
6. **Test thoroughly** — Real-world scenarios များဖြင့် test လုပ်ပါ

---

## Summary

- Fine-tuning ဆိုတာ pre-trained model ကို task-specific data ဖြင့် additional training လုပ်ခြင်း ဖြစ်ပါသည်
- Full fine-tuning နှင့် parameter-efficient fine-tuning (PEFT) approaches ရှိပါသည်
- RLHF သည် human feedback ဖြင့် model ကို align လုပ်သော technique ဖြစ်ပါသည်
- Reward model train → PPO optimization ဟူ၍ အဆင့်များ ရှိပါသည်
- Alignment ဆိုတာ helpful, harmless, honest outputs ထုတ်လုပ်ခြင်း ဖြစ်ပါသည်
- DPO သည် RLHF ရဲ့ simpler alternative ဖြစ်ပါသည်

---

> **နောက်တစ်ဆင့်:** [04-ai-safety-ethics.md](./04-ai-safety-ethics.md) — AI Safety & Ethics သင်ယူပါ
