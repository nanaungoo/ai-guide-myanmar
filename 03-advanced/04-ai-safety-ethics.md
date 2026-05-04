# 04 — AI Safety & Ethics

## AI Safety ဆိုတာ ဘာလဲ?

**AI Safety** ဆိုတာ AI systems များကို beneficial, reliable, နှင့် harmless ဖြစ်အောင် သေချာစေသော practices နှင့် principles များ ဖြစ်ပါသည်။ AI ပိုအစွမ်းထက်လာသည်နှင့်အမျှ safety သည် ပို၍ အရေးကြီးလာပါသည်။

---

## AI ရဲ့ အဓိက ပြဿနာများ

### 1. AI Hallucinations

**Hallucination** ဆိုတာ model သည် မမှန်ကန်သော သို့မဟုတ် ဖန်တီးထားသော information များကို fact အဖြစ် present လုပ်ခြင်း ဖြစ်ပါသည်။

**ဖြစ်ရတဲ့ အကြောင်းရင်း:**
- Model သည် patterns များကို detect လုပ်ပြီး most likely outcomes ကို predict လုပ်ပါသည်
- တစ်ခါတစ်ရံ patterns များကို မှားယွင်းစွာ detect လုပ်ပါသည်

**ကာကွယ်နည်းများ:**
- RAG (retrieval augmented generation) အသုံးပြုခြင်း
- Human-in-the-loop verification
- Confidence scoring
- Source citations ထည့်ပေးခြင်း

### 2. Bias နှင့် Fairness

**AI Bias** ဆိုတာ model သည် certain groups များကို unfair ဖြစ်စွာ treat လုပ်ခြင်း ဖြစ်ပါသည်။

**Bias Sources:**
| Source | ဖော်ပြချက် |
|--------|------------|
| **Training Data Bias** | Data ထဲမှာ historical biases ပါဝင်ခြင်း |
| **Selection Bias** | Data ရွေးချယ်ပုံမှာ bias ရှိခြင်း |
| **Annotation Bias** | Labelers များရဲ့ biases ပါဝင်ခြင်း |
| **Algorithmic Bias** | Algorithm ရဲ့ design မှာ bias ရှိခြင်း |

**ကာကွယ်နည်းများ:**
- Diverse, representative training data အသုံးပြုခြင်း
- Bias audits ပုံမှန် လုပ်ခြင်း
- Fairness metrics များ တိုင်းတာခြင်း
- Diverse teams ဖြင့် development လုပ်ခြင်း

### 3. Privacy Concerns

- Training data ထဲမှ personal information များ leak ဖြစ်နိုင်ခြင်း
- Model သည် memorize လုပ်ထားသော data များကို reconstruct လုပ်နိုင်ခြင်း
- User queries များမှ sensitive information များ စုဆောင်းခြင်း

**ကာကွယ်နည်းများ:**
- Data anonymization
- Differential privacy
- Federated learning
- Data minimization

### 4. Safety Risks

| Risk | ဖော်ပြချက် |
|------|------------|
| **Harmful Content** | Violence, hate speech, illegal activities generate လုပ်ခြင်း |
| **Misinformation** | False information ဖြန့်ချိခြင်း |
| **Manipulation** | Social engineering, phishing အတွက် အသုံးချခြင်း |
| **Dependency** | AI အပေါ် အလွန်အကျွံ မှီခိုခြင်း |
| **Job Displacement** | အလုပ်အကိုင်များ ဆုံးရှုံးခြင်း |

---

## Responsible AI Principles

### 1. Fairness
- လူတိုင်းကို တန်းတူ treat လုပ်ခြင်း
- Demographic groups အလိုက် performance ကွာခြားမှု မရှိခြင်း

### 2. Transparency
- AI decisions ဘယ်လို ချမှန်း ရှင်းပြနိုင်ခြင်း
- Model limitations ကို ဝန်ခံခြင်း
- AI-generated content ကို label လုပ်ခြင်း

### 3. Privacy
- User data ကို protect လုပ်ခြင်း
- Data collection ကို minimize လုပ်ခြင်း
- User consent ရယူခြင်း

### 4. Accountability
- AI decisions အတွက် တာဝန်ရှိခြင်း
- Error reporting နှင့် correction mechanisms
- Human oversight ထိန်းထားခြင်း

### 5. Safety
- Harmful outputs များကို ကာကွယ်ခြင်း
- Adversarial attacks ကာကွယ်ခြင်း
- Fail-safe mechanisms ထားရှိခြင်း

### 6. Robustness
- Edge cases များကို handle လုပ်နိုင်ခြင်း
- Unexpected inputs အပေါ် gracefully respond လုပ်ခြင်း

---

## AI Governance

### Internal Governance
- AI ethics committees ဖွဲ့စည်းခြင်း
- Development guidelines ရေးဆွဲခြင်း
- Regular audits လုပ်ခြင်း
- Impact assessments လုပ်ခြင်း

### External Governance
- Industry standards လိုက်နာခြင်း
- Regulatory compliance
- Third-party audits
- Public accountability

---

## AI Safety Techniques

### 1. Guardrails
- Input/output filtering
- Content moderation
- Topic restrictions
- Safety classifiers

### 2. Red Teaming
- Adversarial testing
- Edge case exploration
- Vulnerability identification
- Failure mode analysis

### 3. Monitoring & Evaluation
- Performance metrics tracking
- Bias detection
- Drift detection
- User feedback collection

### 4. Human-in-the-loop
- Critical decisions တွင် human review
- Escalation procedures
- Feedback loops
- Override capabilities

---

## AI ရဲ့ လူမှုရေး သက်ရောက်မှုများ

### အပြုသဘော သက်ရောက်မှုများ
- Healthcare improvement
- Education accessibility
- Scientific discovery
- Productivity enhancement
- Accessibility for disabled individuals

### စိန်ခေါ်မှုများ
- Job displacement
- Digital divide
- Concentration of power
- Environmental impact (compute costs)
- Weaponization risks

---

## AI Regulations များ

| Regulation | Region | အဓိက အချက် |
|-----------|--------|--------------|
| **EU AI Act** | EU | Risk-based approach, high-risk AI restrictions |
| **AI Executive Order** | US | Safety standards, reporting requirements |
| **China AI Regulations** | China | Content control, algorithm transparency |
| **UK AI Framework** | UK | Principles-based, sector-specific |

---

## Summary

- AI Safety ဆိုတာ AI systems များကို beneficial, reliable, harmless ဖြစ်အောင် သေချာစေခြင်း ဖြစ်ပါသည်
- Hallucinations, bias, privacy, safety risks တို့သည် အဓိက ပြဿနာများ ဖြစ်ပါသည်
- Fairness, transparency, privacy, accountability, safety, robustness တို့သည် responsible AI principles များ ဖြစ်ပါသည်
- Guardrails, red teaming, monitoring, human-in-the-loop တို့သည် safety techniques များ ဖြစ်ပါသည်
- AI regulations များ တစ်ကမ္ဘာလုံး ပေါ်လာနေပါသည်

---

> **နောက်တစ်ဆင့်:** [05-ai-engineering.md](./05-ai-engineering.md) — AI Engineering & MLOps သင်ယူပါ
