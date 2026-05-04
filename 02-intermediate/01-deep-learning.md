# 01 — Deep Learning အပြည့်အစုံ

## Deep Learning ဆိုတာ ဘာလဲ?

**Deep Learning** ဆိုတာ machine learning ရဲ့ subset ဖြစ်ပြီး multilayered neural networks (deep neural networks) များကို အသုံးပြု၍ လူသားဦးနှောက်ရဲ့ complex decision-making power ကို simulate လုပ်သော technique ဖြစ်ပါသည်။

Deep learning models များသည် ယနေ့ခေတ် AI applications အများစုကို power ပေးနေပါသည် — computer vision, generative AI, self-driving cars, robotics စသည်တို့ ပါဝင်ပါသည်။

---

## Traditional ML vs. Deep Learning

| အင်္ဂါရပ် | Traditional ML | Deep Learning |
|-----------|---------------|---------------|
| **Feature Engineering** | Manual (လူသားက လုပ်ရခြင်း) | Automatic (model ကိုယ်တိုင် learn လုပ်ခြင်း) |
| **Data Requirement** | အလယ်အလတ် | အလွန် များပြားခြင်း |
| **Compute Requirement** | အလယ်အလတ် | အလွန် မြင့်မားခြင်း (GPUs လိုအပ်ခြင်း) |
| **Interpretability** | ကောင်းမွန်ခြင်း | "Black box" ဖြစ်ခြင်း |
| **Performance (Complex Tasks)** | ကန့်သတ်ချက် ရှိခြင်း | အလွန် ကောင်းမွန်ခြင်း |

---

## Deep Neural Network ရဲ့ Structure

```
┌──────────┐   ┌──────────────────────────────────┐   ┌───────────┐
│  Input    │   │        Hidden Layers              │   │  Output   │
│  Layer    │──→│  Layer 1 → Layer 2 → ... → Layer N │──→│  Layer    │
│           │   │        (≥3 layers)                │   │           │
│  Features │   │        Learning happens here      │   │ Prediction│
└──────────┘   └──────────────────────────────────┘   └───────────┘
```

**အဓိက အချက်:** "Deep" ဆိုတာ hidden layers အနည်းဆုံး ၃ ခု (သို့မဟုတ် အများအပြား) ပါဝင်ခြင်းကို ဆိုလိုပါသည်။ Modern architectures များမှာ hidden layers ရာချီ၍ ရှိတတ်ပါသည်။

---

## Deep Learning ဘာကြောင့် အစွမ်းထက်သလဲ?

### Universal Approximation Theorem
Theoretically prove လုပ်ထားပြီး function တစ်ခုချင်းစီအတွက် ၎င်းကို reproduce လုပ်နိုင်သော neural network arrangement ရှိပါသည်။

**ဥပမာ ဖြင့် ရှင်းလင်းချက်:**
- Traditional ML သည် data points များကို ဖြတ်သွားသော mathematical function တစ်ခုတည်းဖြင့် line/curve တစ်ခု ရှာပါသည်
- Deep Learning သည် individually adjustable lines အများအပြားကို ပေါင်းစပ်၍ desired shape ကို ဖန်တီးပါသည်

---

## Deep Learning ရဲ့ အလုပ်လုပ်ပုံ

### Forward Pass
```
Input Data → Layer 1 → Layer 2 → ... → Output Layer → Prediction
```
- Input layer မှ data ကို လက်ခံပါသည်
- တစ်ဆင့်ချင်းစီတွင် activation functions ဖြင့် transform လုပ်ပါသည်
- Output layer မှ final prediction ကို ထုတ်ပေးပါသည်

### Loss Calculation
- Loss function ဖြင့် prediction နှင့် ground truth ကြားက error ကို တွက်ချက်ပါသည်

### Backpropagation
- Error ကို network တစ်လျှောက် ပြန်ပို့ပါသည်
- Chain rule of calculus ဖြင့် gradient ကို တွက်ချက်ပါသည်
- တစ်ခုချင်းစီသော weight သည် error အပေါ် ဘယ်လို သက်ရောက်မှု ရှိသည်ကို calculate လုပ်ပါသည်

### Gradient Descent
- Gradient ကို အသုံးပြု၍ weights များကို update လုပ်ပါသည်
- Loss ကို minimize ဖြစ်သည်အထိ ထပ်ကာထပ်ကာ လုပ်ဆောင်ပါသည်

---

## Deep Learning ရဲ့ Training Requirements

### 1. Large Data
- Deep learning သည် data အများအပြား လိုအပ်ပါသည်
- Labeled data ရှာဖွေခြင်းသည် ကုန်ကျစရိတ် ကြီးမားနိုင်ပါသည်
- Self-supervised learning သည် unlabeled data ဖြင့် training ကို ဖြစ်နိုင်စေပါသည်

### 2. Compute Power (GPUs)
- Deep learning သည် training နှင့် inference နှစ်ခုလုံးအတွက် အလွန် ကြီးမားသော computing power လိုအပ်ပါသည်
- GPUs (Graphics Processing Units) များသည် parallel processing ကြောင့် deep learning အတွက် အထူး သင့်လျော်ပါသည်
- Cloud computing services များသည် deep learning ecosystem ရဲ့ အဓိက အစိတ်အပိုင်း ဖြစ်လာပါသည်

### 3. Training Time
- Model ကြီးများကို train လုပ်ရန် ရက်သတ္တပတ်များစွာ ကြာနိုင်ပါသည်
- Thousands of clustered GPUs များ လိုအပ်နိုင်ပါသည်
- ကုန်ကျစရိတ် သန်းပေါင်းများစွာ ရှိနိုင်ပါသည်

---

## Deep Learning Architectures

### 1. Convolutional Neural Networks (CNNs)

**အသုံးပြုပုံ:** Image processing, computer vision

**အလုပ်လုပ်ပုံ:**
```
Input Image → Convolutional Layer → Pooling Layer → Fully Connected Layer → Output
```

- **Convolutional Layer** — Feature extraction (edges, shapes, textures)
- **Pooling Layer** — Dimensionality reduction
- **Fully Connected Layer** — Classification

**ဥပမာ architectures:** AlexNet, VGG, ResNet, Inception

### 2. Recurrent Neural Networks (RNNs)

**အသုံးပြုပုံ:** Sequential data (text, speech, time series)

**အလုပ်လုပ်ပုံ:**
```
x₁ → [Hidden] → x₂ → [Hidden] → x₃ → [Hidden] → Output
         ↓              ↓              ↓
       h₁             h₂             h₃
```

- Feedback loops ဖြင့် information ကို time steps အလိုက် ထိန်းထားပါသည်
- Long-range dependencies ကို capture လုပ်ရာတွင် အားနည်းပါသည်

**Variants:**
- **LSTM (Long Short-Term Memory)** — Long-range dependencies ကို ပိုကောင်းစွာ handle လုပ်နိုင်ခြင်း
- **GRU (Gated Recurrent Unit)** — LSTM ရဲ့ simplified version

### 3. Transformers

**အသုံးပြုပုံ:** NLP, LLMs, computer vision

**အဓိက feature:** Self-attention mechanism

- RNNs များထက် long-range dependencies ကို ပိုကောင်းစွာ capture လုပ်နိုင်ခြင်း
- Parallelization ကြောင့် training ပိုမြန်ခြင်း
- Modern AI (GPT, BERT, Llama) ရဲ့ backbone ဖြစ်ပါသည်

---

## Self-supervised Learning နှင့် Deep Learning

**Self-supervised Learning** ဆိုတာ Yann LeCun က late 2010s မှာ တီထွင်ခဲ့သော technique ဖြစ်ပါသည်။

**အဓိက အချက်:** Labeled data မလိုအပ်ဘဲ unlabeled data မှ implicit labels များကို generate လုပ်၍ supervised learning tasks များကို replicate လုပ်နိုင်ပါသည်။

**Foundation models** များ (GPT, BERT, Llama) ကို train လုပ်ရာတွင် self-supervised learning ကို အဓိက အသုံးပြုပါသည်။

---

## Deep Learning ရဲ့ အားနည်းချက်များ

| အားနည်းချက် | ဖော်ပြချက် |
|--------------|------------|
| **Black Box** | Model ဘယ်လို decision ချမှန်း နားမလည်နိုင်ခြင်း |
| **Data Hungry** | Training data အများအပြား လိုအပ်ခြင်း |
| **Compute Intensive** | GPUs နှင့် cloud computing ကုန်ကျစရိတ် ကြီးမားခြင်း |
| **Overfitting Risk** | Complex models များ overfit ဖြစ်နိုင်ခြင်း |
| **Training Time** | Training ကြာချိန် ရှည်လျားခြင်း |

---

## Summary

- Deep Learning ဆိုတာ multilayered neural networks ဖြင့် complex patterns များ learn လုပ်သော ML subset ဖြစ်ပါသည်
- Traditional ML ထက် data နှင့် compute power ပိုလိုအပ်သော်လည်း complex tasks များအတွက် ပိုကောင်းပါသည်
- CNNs (images), RNNs (sequences), Transformers (NLP, multimodal) စသည့် architectures များ ရှိပါသည်
- Self-supervised learning သည် foundation models training အတွက် အဓိက technique ဖြစ်ပါသည်
- Backpropagation နှင့် gradient descent ဖြင့် training လုပ်ပါသည်

---

> **နောက်တစ်ဆင့်:** [02-generative-ai.md](./02-generative-ai.md) — Generative AI သင်ယူပါ
