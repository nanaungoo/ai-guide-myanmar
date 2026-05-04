# 03 — Transformer Models

## Transformer ဆိုတာ ဘာလဲ?

**Transformer** ဆိုတာ sequential data ကို process လုပ်ရာမှာ အထူးကောင်းမွန်သော neural network architecture ဖြစ်ပါသည်။ Large Language Models (LLMs) များ၊ computer vision, speech recognition, time series forecasting စသည်တို့တွင် အသုံးပြုပါသည်။

**သမိုင်းကြောင်း:** 2017 ခုနှစ်တွင် Ashish Vaswani နှင့် အဖွဲ့မှ "Attention Is All You Need" စာတမ်းဖြင့် မိတ်ဆက်ခဲ့ပါသည်။

---

## Transformers မတိုင်မီ — RNNs ရဲ့ ကန့်သတ်ချက်များ

Transformer မတိုင်မီ NLP tasks အများစုကို Recurrent Neural Networks (RNNs) ဖြင့် လုပ်ဆောင်ခဲ့ပါသည်။ RNNs ရဲ့ ပြဿနာများ:

- **Serialized processing** — Input sequence ကို တစ်ခုချင်းစီ၊ အစဉ်လိုက် process လုပ်ရခြင်း
- **Long-range dependencies** ကို capture လုပ်ရာတွင် အားနည်းခြင်း
- **Short text sequences** ကိုသာ effectively ကိုင်တွယ်နိုင်ခြင်း
- **No parallelization** — Training နှေးခြင်း

---

## Transformer ရဲ့ အဓိက Innovation — Self-Attention

### Self-attention ဆိုတာ ဘာလဲ?

**Self-attention** ဆိုတာ data sequence ရဲ့ အစိတ်အပိုင်းတစ်ခုချင်းစီအတွက် အခြားအစိတ်အပိုင်းများနှင့် ဆက်စပ်မှုကို တွက်ချက်ပေးသော mechanism ဖြစ်ပါသည်။

**ဥပမာ:** "on Friday, the judge issued a sentence" ဆိုသော စာကြောင်းကို စဉ်းစားကြည့်ပါ:

- "judge" ဆိုတာ "the" နောက်မှာ ပါသောကြောင့် noun (တရားသူကြီး) အဖြစ် အဓိပ္ပာယ် ဖွင့်ဆိုပါသည်
- "judge" ရဲ့ အဓိပ္ပာယ်ကြောင့် "sentence" ဆိုတာ ဥပဒေဆိုင်ရာ "sentence" (ပြစ်ဒဏ်) ဖြစ်နိုင်ခြေ များပါသည်
- "issued" ဆိုတဲ့ စကားလုံးကလည်း "sentence" ရဲ့ ဥပဒေဆိုင်ရာ အဓိပ္ပာယ်ကို ပိုအားပေးပါသည်
- ထို့ကြောင့် "sentence" ကို interpret လုပ်ရာတွင် "judge" နှင့် "issued" ကို အာရုံစိုက်သင့်ပါသည်

---

## Self-attention ရဲ့ အလုပ်လုပ်ပုံ (၄ ဆင့်)

### Step 1: Vector Embeddings ဖန်တီးခြင်း
Model သည် raw data sequences ကို "ဖတ်" ပြီး vector embeddings အဖြစ် ပြောင်းလဲပါသည်။ Sequence ထဲမှ element တစ်ခုချင်းစီသည် feature vector(s) ဖြင့် represent ဖြစ်ပါသည်။

### Step 2: Alignment Scores တွက်ချက်ခြင်း
Vector တစ်ခုချင်းစီနှင့် အခြား vector တစ်ခုချင်းစီကြားက similarities, correlations, dependencies များကို တွက်ချက်ပါသည်။

**Dot product** ဖြင့် တွက်ချက်ခြင်း:
- Vectors များ well aligned ဖြစ်ပါက dot product ကြီးပါသည်
- Vectors များ မကိုက်ညီပါက dot product သေးပါသည် (သို့မဟုတ် negative ဖြစ်ပါသည်)

### Step 3: Attention Weights ပြောင်းလဲခြင်း
Alignment scores များကို **softmax function** ဖြင့် 0-1 ကြား normalize လုပ်ပါသည်။ စုစုပေါင်း 1 ဖြစ်ပါသည်။

**ဥပမာ:**
- Attention weight 0 → Vector B ကို လုံးဝ ignore လုပ်ပါ
- Attention weight 1 → Vector B ကို 100% အာရုုံစိုက်ပါ

### Step 4: Weighted Output ထုတ်လုပ်ခြင်း
Attention weights များကို အသုံးပြု၍ input elements များရဲ့ influence ကို emphasize သို့မဟုတ် deemphasize လုပ်ပါသည်။

---

## Query, Key, Value

Transformer မှာ attention ကို compute လုပ်ရန် element တစ်ခုချင်းစီအတွက် vector ၃ မျိုး ဖန်တီးပါသည်:

| Vector | အဓိပ္ပာယ် |
|--------|----------|
| **Query** | Token တစ်ခု "ရှာဖွေ" နေသော အချက်အလက် |
| **Key** | တစ်ခုချင်းစီသော token ပါဝင်သော အချက်အလက် |
| **Value** | Key vector မှ ပြန်ထုတ်ပေးသော အချက်အလက် |

**အလုပ်လုပ်ပုံ:**
```
1. Embedding → Query, Key, Value vectors ဖန်တီးခြင်း
2. Query × Key = Alignment Score
3. Softmax(Alignment Score) = Attention Weight
4. Attention Weight × Value = Output
```

---

## Multi-head Attention

Transformer မှာ **multi-head attention** ကို အသုံးပြုပါသည်။ ဆိုလိုတာကတော့ attention computation ကို "heads" အမျိုးမျိုးဖြင့် parallel လုပ်ဆောင်ခြင်း ဖြစ်ပါသည်။

**အကျိုးကျေးဇူး:** Model သည် different types of relationships များကို simultaneously learn လုပ်နိုင်ပါသည်။

---

## Transformer Architecture

```
┌─────────────────────────────────────────┐
│              Transformer                 │
│                                          │
│  ┌────────────┐    ┌────────────┐       │
│  │  Encoder    │    │  Decoder    │       │
│  │            │    │            │       │
│  │ Self-Attn  │    │ Self-Attn  │       │
│  │ Feed-Forward│    │ Cross-Attn │       │
│  │ × N layers │    │ Feed-Forward│       │
│  │            │    │ × N layers │       │
│  └────────────┘    └────────────┘       │
│       ↑                   ↑              │
│   Input Text         Output Text        │
└─────────────────────────────────────────┘
```

### Encoder
- Input text ကို process လုပ်ပြီး contextual representation ဖန်တီးပါသည်
- **BERT** သည် encoder-only model ဖြစ်ပါသည်

### Decoder
- Encoder ရဲ့ representation ကို အသုံးပြု၍ output text generate လုပ်ပါသည်
- **GPT** series သည် decoder-only model ဖြစ်ပါသည်

---

## Positional Encoding

Transformer သည် input ကို simultaneously process လုပ်သောကြောင့် token များရဲ့ position ကို မသိပါ။ ထို့ကြောင့် **positional encodings** များကို ထည့်သွင်းပါသည်။

Positional encodings သည် token တစ်ခုချင်းစီကို sequence ထဲမှာ ဘယ်နေရာမှာ ရှိသည်ကို information ပေးပါသည်။

---

## Transformer ရဲ့ အားသာချက်များ

| အားသာချက် | ဖော်ပြချက် |
|------------|------------|
| **Parallelization** | Sequence တစ်ခုလုံးကို simultaneously process လုပ်နိုင်ခြင်း |
| **Long-range Dependencies** | RNNs ထက် long-range dependencies ကို ပိုကောင်းစွာ capture လုပ်နိုင်ခြင်း |
| **Scalability** | Massive datasets ဖြင့် train လုပ်နိုင်ခြင်း |
| **GPU Optimization** | Parallelism ကြောင့် GPUs များကို အပြည့်အဝ အသုံးချနိုင်ခြင်း |
| **Transfer Learning** | Pre-trained models များကို downstream tasks များတွင် အသုံးပြုနိုင်ခြင်း |

---

## Landmark Transformer Models

| Model | နှစ် | Type | အဓိက feature |
|-------|------|------|--------------|
| **BERT** | 2018 | Encoder-only | Bidirectional context, Google Search backbone |
| **GPT-2** | 2019 | Decoder-only | Text generation |
| **GPT-3** | 2020 | Decoder-only | 175B parameters, in-context learning |
| **ChatGPT** | 2022 | Decoder-only | Conversational AI |
| **GPT-4** | 2023 | Decoder-only | Multimodal (text + images) |
| **Llama 2/3** | 2023-24 | Decoder-only | Open-source by Meta |
| **Claude** | 2023-24 | Decoder-only | Anthropic's constitutional AI |
| **Gemini** | 2023 | Decoder-only | Google's multimodal model |

---

## Transformers ရဲ့ အသုံးချမှုများ

- **NLP** — Text generation, translation, summarization, Q&A
- **Computer Vision** — Vision Transformer (ViT) for image classification
- **Speech Recognition** — Audio processing
- **Code Generation** — Programming code ဖန်တီးခြင်း
- **Multimodal** — Text + images + audio ပေါင်းစပ်ခြင်း

---

## Summary

- Transformer ဆိုတာ self-attention mechanism ကို အသုံးပြုသော neural network architecture ဖြစ်ပါသည်
- RNNs များရဲ့ ကန့်သတ်ချက်များကို ကျော်လွှားပြီး parallelization ကို ဖြစ်နိုင်စေပါသည်
- Self-attention သည် sequence ထဲမှ relationships များကို capture လုပ်ပေးပါသည်
- Query, Key, Value vectors ဖြင့် attention ကို compute လုပ်ပါသည်
- BERT (encoder-only), GPT (decoder-only) စသည့် variants များ ရှိပါသည်
- Modern AI revolution ရဲ့ backbone ဖြစ်ပါသည်

---

> **နောက်တစ်ဆင့်:** [04-large-language-models.md](./04-large-language-models.md) — Large Language Models သင်ယူပါ
