# 03 — Data အခြေခံများ

## Data ဆိုတာ ဘာလဲ?

Machine Learning မှာ **Data** ဆိုတာ အရေးကြီးဆုံး component ဖြစ်ပါသည်။ "Garbage in, garbage out" ဆိုတဲ့ စကားအတိုင်း model ရဲ့ quality ဆိုတာ training data ရဲ့ quality အပေါ် မူတည်ပါသည်။

---

## Data Types များ

### 1. Structured Data
- ဇယားကွက် (table) format ဖြင့် စီစဉ်ထားသော data
- ဥပမာ: Excel spreadsheets, databases, CSV files
- Columns (features) နှင့် Rows (samples) ဖြင့် ဖွဲ့စည်းထားခြင်း

### 2. Unstructured Data
- သတ်မှတ်ထားသော format မရှိသော data
- ဥပမာ: text, images, videos, audio files
- Deep learning သည် unstructured data ကို ကိုင်တွယ်ရာမှာ အထူးကောင်းမွန်ပါသည်

### 3. Semi-structured Data
- Structured format အပြည့်အစုံ မဟုတ်သော်လည်း some organizational properties ရှိသော data
- ဥပမာ: JSON files, XML files, emails

---

## Data ရဲ့ အဓိက အမျိုးအစားများ (Feature Types)

| Type | ဖော်ပြချက် | ဥပမာ |
|------|------------|-------|
| **Numerical** | ကိန်းဂဏန်းတန်ဖိုးများ | အပူချိန်, အသက်, ဈေးနှုန်း |
| **Categorical** | အမျိုးအစားခွဲခြားထားခြင်း | အရောင် (red, blue, green), အမျိုးအစား (cat, dog) |
| **Ordinal** | အစဉ်လိုက် ရှိသော categories | rating (1-5), education level |
| **Binary** | Yes/No, True/False | spam/not spam, pass/fail |
| **Text** | စာသားဒေတာ | reviews, comments, articles |
| **Image** | ဓာတ်ပုံဒေတာ | photos, X-rays, satellite images |
| **Time Series** | အချိန်အလိုက် data | stock prices, weather data |

---

## Labeled Data vs. Unlabeled Data

### Labeled Data
- တစ်ခုချင်းစီသော data point အတွက် "correct answer" ပါဝင်သော data
- **Supervised learning** အတွက် အသုံးပြုပါသည်
- ဥပမာ: email တစ်စောင်ချင်းစီကို "spam" သို့မဟုတ် "not spam" ဟု label တပ်ထားခြင်း

### Unlabeled Data
- "Correct answer" မပါဝင်သော data
- **Unsupervised learning** အတွက် အသုံးပြုပါသည်
- ဥပမာ: သုံးစွဲသူများရဲ့ shopping data (categories မသတ်မှတ်ထားခြင်း)

---

## Data Quality

Model ရဲ့ performance ဆိုတာ data quality အပေါ် မူတည်ပါသည်။ Data quality ကို သေချာစေရန်:

### 1. Data Cleaning
- Missing values များကို ဖြည့်ခြင်း (imputation)
- Duplicate data များကို ဖယ်ရှားခြင်း
- Outliers များကို ကိုင်တွယ်ခြင်း
- Errors များကို ပြင်ဆင်ခြင်း

### 2. Data Preprocessing
- **Normalization** — Data ကို uniform range ထဲ ပြောင်းလဲခြင်း
- **Standardization** — Data ကို standard scale ထဲ ပြောင်းလဲခြင်း
- **Encoding** — Categorical data ကို numerical format ပြောင်းလဲခြင်း

### 3. Data Augmentation
- ရှိပြီးသား data မှ additional data ဖန်တီးခြင်း
- ဥပမာ: ဓာတ်ပုံကို rotate, flip, crop လုပ်၍ new images ဖန်တီးခြင်း

---

## Training, Validation နှင့် Test Sets

Data ကို အများအားဖြင့် ၃ ပိုင်း ခွဲပါသည်:

```
┌─────────────────────────────────────────────────┐
│  Full Dataset                                   │
│  ┌───────────────┐ ┌──────────┐ ┌────────────┐ │
│  │ Training Set  │ │Validation│ │ Test Set   │ │
│  │   (70-80%)    │ │  (10-15%)│ │  (10-15%)  │ │
│  │               │ │          │ │            │ │
│  │ Model ကို      │ │ Model ကို │ │ Model ကို   │ │
│  │ သင်ပေးရန်     │ │ ချိန်ညှိရန် │ │ အကဲဖြတ်ရန် │ │
│  └───────────────┘ └──────────┘ └────────────┘ │
└─────────────────────────────────────────────────┘
```

- **Training Set** — Model ကို သင်ပေးရန် အသုံးပြုသော data
- **Validation Set** — Model ရဲ့ hyperparameters ကို ချိန်ညှိရန် အသုံးပြုသော data
- **Test Set** — Model ရဲ့ final performance ကို အကဲဖြတ်ရန် အသုံးပြုသော data (training မှာ မမြင်ဖူးသော data)

---

## Data Visualization

Data ကို နားလည်ရန် visualization သည် အရေးကြီးပါသည်:

| Visualization Type | အသုံးပြုပုံ |
|-------------------|------------|
| **Bar Chart** | Categories နှိုင်းယှဉ်ခြင်း |
| **Line Chart** | Trends ကြည့်ခြင်း |
| **Scatter Plot** | Relationships ရှာခြင်း |
| **Histogram** | Distribution ကြည့်ခြင်း |
| **Heatmap** | Correlations ကြည့်ခြင်း |
| **Box Plot** | Data spread ကြည့်ခြင်း |

---

## Common Data Formats

| Format | ဖော်ပြချက် | အသုံးပြုပုံ |
|--------|------------|------------|
| **CSV** | Comma-separated values | Tabular data |
| **JSON** | JavaScript Object Notation | Web data, APIs |
| **Parquet** | Columnar storage | Big data |
| **HDF5** | Hierarchical Data Format | Scientific data |
| **TFRecord** | TensorFlow format | ML training data |

---

## Data Bias

Data bias ဆိုတာ training data မှာ systematic errors သို့မဟုတ် unfair representations ပါဝင်ခြင်း ဖြစ်ပါသည်။ Bias ရှိသော data ဖြင့် train လုပ်ထားသော model သည် biased outputs များ ထုတ်ပေးပါမည်။

**Bias အမျိုးအစားများ:**
- **Selection Bias** — Data ရွေးချယ်ပုံမှာ bias ရှိခြင်း
- **Measurement Bias** — Data တိုင်းတာပုံမှာ bias ရှိခြင်း
- **Reporting Bias** — Data report လုပ်ပုံမှာ bias ရှိခြင်း
- **Confirmation Bias** — ကိုယ်ယုံကြည်ရာကို အတည်ပြုသော data သာ ရွေးချယ်ခြင်း

---

## Summary

- Data ဆိုတာ ML ရဲ့ အရေးကြီးဆုံး component ဖြစ်ပါသည်
- Structured, unstructured, semi-structured data အမျိုးအစားများ ရှိပါသည်
- Labeled data (supervised learning) နှင့် unlabeled data (unsupervised learning) ကွဲပါသည်
- Data quality ကို cleaning, preprocessing, augmentation ဖြင့် တိုးတက်အောင် လုပ်နိုင်ပါသည်
- Training, validation, test sets ဟူ၍ data ကို ၃ ပိုင်း ခွဲအသုံးပြုပါသည်
- Data bias ကို သတိပြုရပါမည်

---

> **နောက်တစ်ဆင့်:** [04-neural-networks.md](./04-neural-networks.md) — Neural Networks မိတ်ဆက် သင်ယူပါ
