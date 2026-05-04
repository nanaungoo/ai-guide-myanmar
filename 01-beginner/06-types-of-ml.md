# 06 — ML Learning Paradigms

## Learning Paradigms ဆိုတာ ဘာလဲ?

Machine Learning methods အားလုံးကို learning paradigms ၃ မျိုးဖြင့် ခွဲခြားနိုင်ပါသည်:

1. **Supervised Learning** — Labeled data ဖြင့် သင်ယူခြင်း
2. **Unsupervised Learning** — Unlabeled data ဖြင့် သင်ယူခြင်း
3. **Reinforcement Learning** — Trial-and-error ဖြင့် သင်ယူခြင်း

---

## 1. Supervised Learning

### အဓိပ္ပာယ်
**Supervised Learning** ဆိုတာ labeled data sets များကို အသုံးပြု၍ algorithms များကို data classify လုပ်ရန် သို့မဟုတ် outcomes များကို accurately predict လုပ်ရန် train လုပ်သော approach ဖြစ်ပါသည်။

**အလုပ်လုပ်ပုံ:** Training data တွင် input တစ်ခုချင်းစီအတွက် corresponding output label ပါဝင်ပါသည်။ Model သည် inputs နှင့် outputs ကြားက mapping ကို learn လုပ်ပြီး new, unseen data အတွက် labels များကို predict လုပ်ပါသည်။

### Types များ

#### A. Regression
- **Continuous values** များကို predict လုပ်ခြင်း
- ဥပမာ: အိမ်ဈေးနှုန်း, အပူချိန်, အချိန်
- Algorithms: Linear regression, polynomial regression, state space models

#### B. Classification
- **Discrete values** (categories) များကို predict လုပ်ခြင်း
- ဥပမာ: Spam/Not spam, Cat/Dog, Positive/Negative
- Algorithms: SVMs, Naïve Bayes, Logistic regression

### အဓိက Components

| Component | ဖော်ပြချက် |
|-----------|------------|
| **Labeled Data** | Input-output pairs ပါဝင်သော training data |
| **Ground Truth** | "Correct" output (ideal answer) |
| **Loss Function** | Model output နှင့် ground truth ကြားက difference ကို တိုင်းတာခြင်း |
| **Optimization** | Loss ကို minimize လုပ်ရန် parameters ချိန်ညှိခြင်း |

### Supervised Learning ရဲ့ အလုပ်လုပ်ပုံ

```
1. Labeled training data ပြင်ဆင်ခြင်း
2. Model ကို training data ဖြင့် train လုပ်ခြင်း
3. Loss function ဖြင့် error တွက်ချက်ခြင်း
4. Optimization ဖြင့် parameters ချိန်ညှိခြင်း
5. New data အပေါ် predictions လုပ်ခြင်း
```

---

## 2. Unsupervised Learning

### အဓိပ္ပာယ်
**Unsupervised Learning** ဆိုတာ unlabeled data ဖြင့် train လုပ်ပြီး data ထဲမှ intrinsic patterns, dependencies နှင့် correlations များကို ရှာဖွေသော approach ဖြစ်ပါသည်။

**အဓိက ကွာခြားချက်:** Supervised learning ကဲ့သို့ external ground truth မလိုအပ်ပါ။

### အဓိက Techniques

#### A. Clustering
- Data points များကို similarity အပေါ် အခြေခံ၍ groups များ ခွဲခြားခြင်း
- ဥပမာ: Customer segmentation, document grouping
- Algorithms: K-means, hierarchical clustering, DBSCAN

#### B. Dimensionality Reduction
- Features အရေအတွက်ကို လျှော့ချခြင်း (information loss အနည်းဆုံးဖြင့်)
- ဥပမာ: Data visualization, noise reduction
- Algorithms: PCA, t-SNE, UMAP

#### C. Anomaly Detection
- Data ထဲမှ unusual patterns များကို ရှာဖွေခြင်း
- ဥပမာ: Fraud detection, network security
- Algorithms: Isolation forest, one-class SVM

#### D. Association Rule Learning
- Data ထဲမှ item များကြားက relationships များကို ရှာဖွေခြင်း
- ဥပမာ: Market basket analysis ("beer ဝယ်သူများသည် diapers လည်း ဝယ်တတ်သည်")

---

## 3. Reinforcement Learning (RL)

### အဓိပ္ပာယ်
**Reinforcement Learning** ဆိုတာ agent တစ်ခုသည် environment ကို observe လုပ်ပြီး greatest reward ရနိုင်သော action ကို take လုပ်ရန် learn လုပ်သော approach ဖြစ်ပါသည်။

**အဓိက ကွာခြားချက်:** Singular ground truth မရှိပါ။ "Good" နှင့် "bad" actions များသာ ရှိပါသည်။

### RL ရဲ့ Components

```
┌─────────┐    Action     ┌─────────────┐
│  Agent  │──────────────→│ Environment │
│         │←──────────────│             │
└─────────┘   State +     └─────────────┘
              Reward
```

| Component | ဖော်ပြချက် |
|-----------|------------|
| **Agent** | Learn လုပ်သော entity |
| **Environment** | Agent ရှိနေသော နေရာ |
| **State** | Environment ရဲ့ လက်ရှိ အခြေအနေ |
| **Action** | Agent လုပ်ဆောင်သော လုပ်ဆောင်ချက် |
| **Reward** | Action ရဲ့ result အတွက် feedback |
| **Policy** | State အပေါ် အခြေခံ၍ action ရွေးချယ်သော strategy |

### RL ရဲ့ အလုပ်လုပ်ပုံ

```
Loop:
  1. Agent သည် environment ရဲ့ state ကို observe လုပ်ခြင်း
  2. Policy အပေါ် အခြေခံ၍ action ရွေးချယ်ခြင်း
  3. Environment မှ reward နှင့် new state ကို လက်ခံခြင်း
  4. Reward အပေါ် အခြေခံ၍ policy ကို update လုပ်ခြင်း
```

### RL ရဲ့ အသုံးချမှုများ
- **Game Playing** — Chess, Go, video games
- **Robotics** — Robot control, manipulation
- **Autonomous Vehicles** — Self-driving cars
- **Resource Management** — Network routing, scheduling

---

## Hybrid Approaches

### Semi-supervised Learning
- Labeled နှင့် unlabeled data နှစ်မျိုးလုံးကို အသုံးပြုခြင်း
- Small amount သော labeled data နှင့် large amount သော unlabeled data ဖြင့် train လုပ်ခြင်း

### Self-supervised Learning
- Unlabeled data မှ implicit labels များကို generate လုပ်ခြင်း
- Labeled datasets အပေါ် မမှီခိုဘဲ supervisory signals များ ဖန်တီးခြင်း
- **Foundation models** training တွင် အဓိက အသုံးပြုပါသည်

### Transfer Learning
- Task တစ်ခုမှ knowledge ကို ယူပြီး related task တစ်ခုတွင် အသုံးပြုခြင်း
- Training time နှင့် data requirement ကို လျှော့ချပေးပါသည်

### Ensemble Learning
- Algorithms အမျိုးမျိုးရဲ့ outputs များကို ပေါင်းစပ်ခြင်း
- ဥပမာ: Random Forest (decision trees အများအပြား ပေါင်းစပ်ခြင်း)

---

## Learning Paradigms နှိုင်းယှဉ်ခြင်း

| အင်္ဂါရပ် | Supervised | Unsupervised | Reinforcement |
|-----------|------------|--------------|---------------|
| **Data** | Labeled | Unlabeled | No dataset |
| **Goal** | Predict output | Find patterns | Maximize reward |
| **Feedback** | Ground truth | None | Reward signal |
| **ဥပမာ** | Spam detection | Customer segmentation | Game playing |
| **Complexity** | အလယ်အလတ် | အလယ်အလတ် | မြင့်မား |

---

## LLMs Training တွင် Paradigms ပေါင်းစပ် အသုံးပြုခြင်း

Large Language Models (LLMs) များကို train လုပ်ရာတွင် paradigms အမျိုးမျိုးကို ပေါင်းစပ် အသုံးပြုပါသည်:

```
1. Pre-training (Self-supervised Learning)
   → Massive unlabeled data ဖြင့် general knowledge သင်ယူခြင်း

2. Supervised Fine-tuning
   → Labeled data ဖြင့် specific tasks အတွက် ချိန်ညှိခြင်း

3. RLHF (Reinforcement Learning from Human Feedback)
   → Human feedback ဖြင့် model ကို ပိုကောင်းအောင် လုပ်ခြင်း
```

---

## Summary

- ML paradigms ၃ မျိုး ရှိပါသည်: Supervised, Unsupervised, Reinforcement
- Supervised learning သည် labeled data ဖြင့် regression နှင့် classification လုပ်ပါသည်
- Unsupervised learning သည် unlabeled data မှ patterns များကို ရှာဖွေပါသည်
- Reinforcement learning သည် trial-and-error ဖြင့် reward maximize လုပ်ပါသည်
- Semi-supervised, self-supervised, transfer, ensemble learning ကဲ့သို့သော hybrid approaches များ ရှိပါသည်
- Modern LLMs များတွင် paradigms အမျိုးမျိုးကို ပေါင်းစပ် အသုံးပြုပါသည်

---

> **နောက်တစ်ဆင့်:** [02-intermediate/](../02-intermediate/README.md) — Intermediate Level သို့ ဆက်လက် လေ့လာပါ
