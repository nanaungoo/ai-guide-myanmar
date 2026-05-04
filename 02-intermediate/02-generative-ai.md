# 02 — Generative AI

## Generative AI ဆိုတာ ဘာလဲ?

**Generative AI** (Gen AI) ဆိုတာ user prompt တစ်ခုအပေါ် အခြေခံ၍ original text, images, video, audio, software code စသည်တို့ကို ဖန်တီးပေးနိုင်သော artificial intelligence ဖြစ်ပါသည်။

Generative AI သည် deep learning models များကို အသုံးပြုပြီး training data ထဲမှ patterns နှင့် relationships များကို identify လုပ်၍ new content များကို generate လုပ်ပါသည်။

---

## Generative AI ရဲ့ သမိုင်းကြောင်း

| နှစ် | ဖြစ်ရပ် |
|------|---------|
| **2013** | Variational Autoencoders (VAEs) မိတ်ဆက် |
| **2014** | GANs (Generative Adversarial Networks) နှင့် Diffusion Models မိတ်ဆက် |
| **2017** | Transformer architecture မိတ်ဆက် ("Attention Is All You Need") |
| **2018** | BERT (Google) မိတ်ဆက် |
| **2020** | GPT-3 (OpenAI) မိတ်ဆက် |
| **2022** | ChatGPT ဖြန့်ချိ → AI revolution စတင် |
| **2023-2024** | GPT-4, Claude, Llama, Gemini အပါအဝင် LLMs အမျိုးမျိုး ပေါ်လာခြင်း |

---

## Generative AI ရဲ့ အလုပ်လုပ်ပုံ (၃ ဆင့်)

### 1. Training (Foundation Model ဖန်တီးခြင်း)

Foundation model ဆိုတာ deep learning model ဖြစ်ပြီး generative AI applications အမျိုးမျိုးအတွက် basis အဖြစ် အသုံးပြုပါသည်။

**Training Process:**
- Terabytes/petabytes ရှိသော raw, unstructured, unlabeled data ဖြင့် train လုပ်ခြင်း
- "Fill in the blank" exercises သန်းပေါင်းများစွာ လုပ်ဆောင်ခြင်း
- Sequence ထဲမှ နောက် element ကို predict လုပ်ခြင်း
- Parameters billions ပါဝင်သော neural network ဖန်တီးခြင်း

**ကုန်ကျစရိတ်:** Thousands of GPUs, ရက်သတ္တပတ်များစွာ၊ ဒေါ်လာသန်းပေါင်းများစွာ

**Open-source alternatives:** Meta's Llama, Mistral (training cost ကို ရှောင်ရှားနိုင်ခြင်း)

### 2. Tuning (Specific Task အတွက် ချိန်ညှိခြင်း)

Foundation model ကို specific application အတွက် adapt လုပ်ခြင်း:

#### Fine-tuning
- Application-specific labeled data ဖြင့် model ကို train ထပ်လုပ်ခြင်း
- ဥပမာ: Customer service chatbot အတွက် customer service Q&A pairs ဖြင့် train လုပ်ခြင်း
- Labor-intensive ဖြစ်ပြီး data labeling workforce လိုအပ်နိုင်ပါသည်

#### RLHF (Reinforcement Learning with Human Feedback)
- Human users များက generated content ကို evaluate လုပ်ပေးခြင်း
- Model outputs များကို "scoring" လုပ်ခြင်း
- Model ကို accuracy ပိုကောင်းအောင် update လုပ်ခြင်း

### 3. Generation, Evaluation & Retuning

- Developers နှင့် users များက outputs ကို ဆက်လက် evaluate လုပ်ခြင်း
- Model ကို တစ်ပတ်တစ်ကြိမ်ခန့် tune လုပ်နိုင်ခြင်း
- Foundation model ကိုမူ ၁၂-၁၈ လတစ်ကြိမ်သာ update လုပ်ခြင်း

---

## Generative AI Model Architectures

### 1. Variational Autoencoders (VAEs)

**မိတ်ဆက်:** 2013

**အလုပ်လုပ်ပုံ:**
```
Input → Encoder → Latent Space → Decoder → Multiple Variations
```

- Encoder သည် data ကို compress (encode) လုပ်ပါသည်
- Decoder သည် encoded data မှ multiple new variations များကို generate လုပ်ပါသည်
- Training goal အပေါ် အခြေခံ၍ more accurate, higher-fidelity content ကို "zero in" လုပ်နိုင်ပါသည်

**အသုံးချမှုများ:** Anomaly detection, natural language generation

### 2. Generative Adversarial Networks (GANs)

**မိတ်ဆက်:** 2014

**အလုပ်လုပ်ပုံ:**
```
Random Noise → Generator → Generated Content → Discriminator → Real/Fake?
                                            ↑                        │
                                            └────────────────────────┘
                                            (Adversarial Feedback)
```

- **Generator** — New content ဖန်တီးပေးသော network
- **Discriminator** — Content ရဲ့ accuracy နှင့် quality ကို evaluate လုပ်သော network
- နှစ်ခုလုံးသည် တစ်ပြိုင်နက် train ဖြစ်ပြီး generator သည် ပိုကောင်းသော content များ ထုတ်လာပါသည်

**အသုံးချမှုများ:** Image generation, style transfer, data augmentation

### 3. Diffusion Models

**မိတ်ဆက်:** 2014

**အလုပ်လုပ်ပုံ:**
```
Training Data → Add Noise (gradually) → Pure Noise
                                        ↓
              Generated Image ← Remove Noise (iteratively) ← Prompt
```

- Training data ထဲသို့ noise ထည့်၍ random, unrecognizable ဖြစ်သည်အထိ လုပ်ပါသည်
- Algorithm ကို noise ကို iteratively remove လုပ်ရန် train လုပ်ပါသည်
- Prompt အပေါ် အခြေခံ၍ desired output ကို generate လုပ်ပါသည်

**အသုံးချမှုများ:** High-quality image generation (DALL-E, Stable Diffusion, Midjourney)

### 4. Transformers

**မိတ်ဆက်:** 2017

**အဓိက concept:** Self-attention mechanism

- Sequence data တစ်ခုလုံးကို simultaneously process လုပ်ခြင်း
- Data ရဲ့ context ကို capture လုပ်ခြင်း
- Training data ကို embeddings အဖြစ် encode လုပ်ခြင်း

**အသုံးချမှုများ:** ChatGPT, GPT-4, Copilot, BERT, Midjourney, Llama

---

## Generative AI ဖြင့် ဖန်တီးနိုင်သော Content Types

| Content Type | ဖော်ပြချက် | ဥပမာ Tools |
|-------------|------------|-------------|
| **Text** | Articles, emails, code, stories | ChatGPT, Claude, Gemini |
| **Images** | Photos, art, designs | DALL-E, Midjourney, Stable Diffusion |
| **Video** | Animations, special effects | Sora, Runway |
| **Audio** | Speech, music, sound effects | ElevenLabs, Suno |
| **Code** | Programs, scripts, debugging | GitHub Copilot, Cursor |
| **Design** | Graphics, avatars, environments | Midjourney, DALL-E |

---

## Generative AI ရဲ့ အကျိုးကျေးဇူးများ

### 1. Efficiency
- Labor-intensive tasks များကို accelerate/automate လုပ်ခြင်း
- ကုန်ကျစရိတ် လျှော့ချခြင်း
- Employees များကို higher-value work အတွက် အချိန်ပေးခြင်း

### 2. Enhanced Creativity
- Automated brainstorming ဖြင့် creativity ကို inspire လုပ်ခြင်း
- Creative blocks ကို ကျော်လွှားရန် multiple variations ဖန်တီးပေးခြင်း

### 3. Improved Decision-making
- Large datasets မှ patterns identify လုပ်ပေးခြင်း
- Hypotheses နှင့် recommendations များ generate လုပ်ပေးခြင်း

### 4. Dynamic Personalization
- User preferences ကို analyze လုပ်၍ personalized content ဖန်တီးပေးခြင်း

### 5. 24/7 Availability
- အမြဲတမ်း အလုပ်လုပ်နိုင်ခြင်း

---

## Summary

- Generative AI ဆိုတာ original content ဖန်တီးပေးနိုင်သော AI ဖြစ်ပါသည်
- Training → Tuning → Generation ဟူ၍ ၃ ဆင့်ဖြင့် အလုပ်လုပ်ပါသည်
- VAEs, GANs, Diffusion Models, Transformers စသည့် architectures များ ရှိပါသည်
- Text, images, video, audio, code စသည်တို့ကို generate လုပ်နိုင်ပါသည်
- Efficiency, creativity, decision-making, personalization စသည်တို့ကို တိုးတက်စေပါသည်

---

> **နောက်တစ်ဆင့်:** [03-transformer-models.md](./03-transformer-models.md) — Transformer Models သင်ယူပါ
