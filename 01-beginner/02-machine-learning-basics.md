# 02 — Machine Learning အခြေခံ

## Machine Learning (ML) ဆိုတာ ဘာလဲ?

**Machine Learning** ဆိုတာ Artificial Intelligence (AI) ရဲ့ subset ဖြစ်ပြီး algorithm များကို training data မှ patterns "သင်ယူ" စေခြင်းဖြင့် new data အပေါ် accurate inferences လုပ်နိုင်အောင် လုပ်ဆောင်သော technique ဖြစ်ပါသည်။

**အဓိက အချက်:** ML models များသည် explicit, hard-coded instructions မပါဘဲ data မှ pattern recognition ability ဖြင့် decisions သို့မဟုတ် predictions လုပ်နိုင်ပါသည်။

---

## ML နှင့် AI ရဲ့ ကွာခြားချက်

"Machine Learning" နှင့် "Artificial Intelligence" ကို မကြာခဏ တူညီစွာ အသုံးပြုကြသော်လည်း ၎င်းတို့သည် တူညီခြင်း မရှိပါ။

- **AI** ဆိုတာ လူသား active involvement မပါဘဲ information ကို အသုံးပြု၍ decisions သို့မဟုတ် predictions လုပ်နိုင်သော program အားလုံးကို ဆိုလိုပါသည်
- **ML** ဆိုတာ data မှ implicitly patterns သင်ယူခြင်းဖြင့် အလုပ်လုပ်သော AI ရဲ့ subset ဖြစ်ပါသည်

**အရေးကြီးသော အချက်:** ML အားလုံးသည် AI ဖြစ်သော်လည်း AI အားလုံးသည် ML မဟုတ်ပါ။

### Rules-based AI vs. Machine Learning

| အင်္ဂါရပ် | Rules-based AI | Machine Learning |
|-----------|---------------|------------------|
| **Logic** | လူသားက explicit rules ရေးသားထားခြင်း | Data မှ implicitly patterns သင်ယူခြင်း |
| **Scalability** | Complex tasks အတွက် brittle | Flexible, scalable |
| **ဥပမာ** | Spam filter (keyword matching) | Spam filter (pattern recognition) |

---

## ML ရဲ့ အလုပ်လုပ်ပုံ

Machine Learning သည် mathematical logic ဖြင့် အလုပ်လုပ်ပါသည်။ Data point တစ်ခုချင်းစီရဲ့ relevant characteristics (သို့မဟုတ် "features") ကို numerically express လုပ်ရပါသည်။

### Data Representation

Data points များကို **vector form** ဖြင့် represent လုပ်ပါသည်။ Data point ရဲ့ vector embedding ရဲ့ element တစ်ခုချင်းစီ (dimension) သည် specific feature တစ်ခုအတွက် numerical value ကို represent လုပ်ပါသည်။

**ဥပမာ:** အိမ်ရောင်းဈေးနှုန်း ခန့်မှန်းခြင်း

```
အိမ်တစ်လုံး = [square_footage, bedrooms, age]
ဥပမာ: 30 နှစ်သက်၊ အိပ်ခန်း ၄ ခန်း၊ 1900 sq ft = [1900, 4, 30]
```

### Feature Engineering

- **Feature Selection** — Data ရဲ့ အဘက်ဘက်ကို ML algorithms မှာ အသုံးပြုမလဲ ရွေးချယ်ခြင်း
- **Feature Extraction** — Data ကို relevant, meaningful dimensions များသာ ကျန်အောင် ချုံ့ခြင်း
- **Feature Engineering** — Raw data ကို ML-ready format အဖြစ် ပြောင်းလဲခြင်း

---

## Model Parameters နှင့် Optimization

### Parameters ဆိုတာ ဘာလဲ?

Model parameters ဆိုတာ algorithm ရဲ့ adjustable variables များဖြစ်ပြီး ၎င်းတို့ကို optimize လုပ်ခြင်းဖြင့် model ရဲ့ accuracy ကို တိုးတက်စေပါသည်။

**ဥပမာ:** Linear Regression

```
Price = (A × square_footage) + (B × bedrooms) – (C × age) + Base_Price

A, B, C တို့သည် model parameters ဖြစ်ပါသည်
```

### Optimization ဆိုတာ ဘာလဲ?

Optimization ဆိုတာ model parameters ရဲ့ optimal values ကို ရှာဖွေခြင်းဖြစ်ပြီး ၎င်းသည် overall function output ရဲ့ accuracy ကို အမြင့်ဆုံး ဖြစ်စေပါသည်။

---

## Model Training ဆိုတာ ဘာလဲ?

**Model Training** ဆိုတာ algorithm ကို dataset ဖြင့် လေ့ကျင့်ပေးခြင်းဖြစ်ပြီး ၎င်း dataset သည် real-world problems နှင့် လုံလောက်စွာ တူညီရပါသည်။

### Training Process

```
1. Data စုဆောင်းခြင်း → Training data ပြင်ဆင်ခြင်း
2. Model ရွေးချယ်ခြင်း → Algorithm ရွေးချယ်ခြင်း
3. Training လုပ်ခြင်း → Parameters ချိန်ညှိခြင်း
4. Evaluation လုပ်ခြင်း → Accuracy စစ်ဆေးခြင်း
5. Prediction လုပ်ခြင်း → New data အပေါ် အသုံးချခြင်း
```

### Generalization

Training ရဲ့ ultimate goal ဆိုတာ **generalization** ဖြစ်ပါသည်။ Training data အပေါ် strong performance ကို real-world scenarios မှာ useful results အဖြစ် ပြောင်းလဲခြင်း ဖြစ်ပါသည်။

---

## ML ရဲ့ အဓိက Algorithm များ

| Algorithm | အသုံးပြုပုံ | ဥပမာ |
|-----------|------------|-------|
| **Linear Regression** | Continuous values ခန့်မှန်းခြင်း | အိမ်ဈေးနှုန်း၊ အပူချိန် |
| **Logistic Regression** | Binary classification | Spam/Not Spam |
| **Decision Trees** | Rules-based decisions | Loan approval |
| **Random Forest** | Multiple decision trees ပေါင်းစပ်ခြင်း | Customer churn prediction |
| **Support Vector Machines (SVMs)** | Classification | Image recognition |
| **K-Nearest Neighbor (KNN)** | Pattern matching | Recommendation systems |
| **Clustering** | Data grouping | Customer segmentation |

---

## Loss Function ဆိုတာ ဘာလဲ?

**Loss Function** ဆိုတာ model ရဲ့ output နှင့် ground truth (မှန်ကန်သော output) ကြားက difference ("loss") ကို တိုင်းတာပေးသော function ဖြစ်ပါသည်။

**အဓိက အချက်:** ML ရဲ့ objective ဆိုတာ loss function ရဲ့ output ကို minimize လုပ်ခြင်း ဖြစ်ပါသည်။

```
Loss = Σ(Model_Output - Ground_Truth)²

Goal: Loss ကို အနည်းဆုံး ဖြစ်အောင် လုပ်ခြင်း
```

---

## AI Model ဆိုတာ ဘာလဲ?

**AI Model** ဆိုတာ training data မှ learned patterns အပေါ် အခြေခံ၍ predictions သို့မဟုတ် decisions လုပ်သော mathematical representation ဖြစ်ပါသည်။

Model တစ်ခု ဖန်တီးရန်:
1. **Training Data** ပြင်ဆင်ခြင်း
2. **Algorithm** ရွေးချယ်ခြင်း
3. **Training** လုပ်ခြင်း (parameters optimize လုပ်ခြင်း)
4. **Evaluation** လုပ်ခြင်း (accuracy စစ်ဆေးခြင်း)
5. **Deployment** လုပ်ခြင်း (real-world မှာ အသုံးပြုခြင်း)

---

## Summary

- ML ဆိုတာ data မှ patterns သင်ယူ၍ predictions လုပ်သော AI ရဲ့ subset ဖြစ်ပါသည်
- ML သည် rules-based AI ထက် flexible ဖြစ်ပြီး complex tasks အတွက် ပို၍ သင့်လျော်ပါသည်
- Data representation, feature engineering, model parameters, optimization တို့သည် ML ရဲ့ အဓိက components များ ဖြစ်ပါသည်
- Loss function သည် model ရဲ့ accuracy ကို တိုင်းတာပေးပြီး training ရဲ့ objective မှာ ၎င်းကို minimize လုပ်ခြင်း ဖြစ်ပါသည်
- Algorithm အမျိုးမျိုးရှိပြီး problem type ပေါ် မူတည်၍ ရွေးချယ်ရပါသည်

---

> **နောက်တစ်ဆင့်:** [03-data-fundamentals.md](./03-data-fundamentals.md) — Data အခြေခံများ သင်ယူပါ
