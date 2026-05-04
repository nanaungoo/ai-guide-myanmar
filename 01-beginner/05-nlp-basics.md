# 05 — NLP (Natural Language Processing) အခြေခံ

## NLP ဆိုတာ ဘာလဲ?

**Natural Language Processing (NLP)** ဆိုတာ computer science နှင့် artificial intelligence (AI) ရဲ့ subfield ဖြစ်ပြီး machine learning ကို အသုံးပြု၍ ကွန်ပျူတာများကို လူသား ဘာသာစကားကို နားလည်စေပြီး ဆက်သွယ်နိုင်အောင် လုပ်ဆောင်ပေးသော technology ဖြစ်ပါသည်။

**အဓိက အချက်:** NLP သည် computational linguistics (rule-based modeling) ကို statistical modeling, machine learning နှင့် deep learning တို့နှင့် ပေါင်းစပ်အသုံးပြုပါသည်။

---

## NLP ရဲ့ အကျိုးကျေးဇူးများ

### 1. Repetitive Tasks များကို Automation လုပ်ခြင်း
- NLP-powered chatbots များသည် routine customer queries များကို handle လုပ်နိုင်ပါသည်
- Document processing တွင် NLP tools များသည် documents များကို automatically classify, extract နှင့် summarize လုပ်နိုင်ပါသည်
- Language translation ကို meaning, context နှင့် nuances များကို ထိန်းသိမ်း၍ လုပ်ဆောင်နိုင်ပါသည်

### 2. Data Analysis ကို တိုးတက်ကောင်းမွန်စေခြင်း
- Unstructured text data မှ insights များကို extract လုပ်နိုင်ပါသည်
- **Sentiment Analysis** — Text မှ subjective qualities, attitudes, emotions များကို extract လုပ်ခြင်း
- Customer reviews, social media posts, news articles များမှ patterns နှင့် trends များကို identify လုပ်နိုင်ပါသည်

### 3. Search ကို တိုးတက်ကောင်းမွန်စေခြင်း
- NLP-powered search engines များသည် user queries ရဲ့ intent ကို နားလည်ပါသည်
- Keyword matching သာမက meaning ကိုပါ analyze လုပ်ပါသည်
- Vague သို့မဟုတ် complex queries များအတွက်ပါ ပိုကောင်းသော results များ ပေးနိုင်ပါသည်

### 4. Content Generation
- NLP သည် human-like text များကို ဖန်တီးပေးနိုင်ပါသည်
- Articles, reports, emails, marketing copy စသည်တို့ကို generate လုပ်နိုင်ပါသည်

---

## NLP ရဲ့ Approaches များ

### 1. Rules-based NLP
- If-then decision trees ဖြင့် အလုပ်လုပ်ခြင်း
- Preprogrammed rules များ လိုအပ်ပါသည်
- Machine learning capability မပါဝင်ပါ
- Highly limited ဖြစ်ပြီး scalable မဟုတ်ပါ

### 2. Statistical NLP
- Machine learning ကို အသုံးပြုခြင်း
- Text နှင့် voice data မှ elements များကို automatically extract, classify နှင့် label လုပ်ပါသည်
- Statistical likelihood ကို assign လုပ်ပါသည်
- Language elements ကို vector representation အဖြစ် map လုပ်ပါသည်

### 3. Deep Learning NLP
- Neural network models များကို အသုံးပြုခြင်း
- Huge volumes သော raw, unstructured data ဖြင့် train လုပ်ပါသည်
- လက်ရှိတွင် အစွမ်းထက်ဆုံး NLP approach ဖြစ်ပါသည်

---

## NLP Pipeline

NLP သည် raw text ကို analyze လုပ်ရန် အဆင့်များစွာ ဖြတ်သန်းပါသည်:

### Step 1: Text Preprocessing
Raw text ကို machine နားလည်နိုင်သော format အဖြစ် ပြောင်းလဲခြင်း

- **Tokenization** — Text ကို words, sentences, phrases များအဖြစ် ခွဲခြင်း
- **Lowercasing** — စာလုံးအားလုံးကို lowercase ပြောင်းခြင်း ("Apple" နှင့် "apple" ကို တူညီအောင်)
- **Stop Word Removal** — "is", "the", "a" ကဲ့သို့သော အဓိပ္ပာယ်မရှိသော words များကို ဖယ်ရှားခြင်း
- **Stemming/Lemmatization** — Words များကို root form အဖြစ် ပြောင်းလဲခြင်း ("running" → "run")

### Step 2: Feature Extraction
Raw text ကို numerical representations အဖြစ် ပြောင်းလဲခြင်း

- **Bag of Words** — Word frequency ကို count လုပ်ခြင်း
- **TF-IDF** — Word importance ကို တွက်ချက်ခြင်း
- **Word Embeddings** — Words များကို dense vectors အဖြစ် represent လုပ်ခြင်း (Word2Vec, GloVe)
- **Contextual Embeddings** — Context ကို ထည့်သွင်းစဉ်းစားသော embeddings

### Step 3: Text Analysis
Text မှ meaningful information ကို extract လုပ်ခြင်း

- **Part-of-Speech (POS) Tagging** — Words ရဲ့ grammatical roles ကို identify လုပ်ခြင်း
- **Named Entity Recognition (NER)** — Names, locations, dates ကဲ့သို့သော entities များကို detect လုပ်ခြင်း
- **Dependency Parsing** — Words ကြား grammatical relationships ကို analyze လုပ်ခြင်း
- **Sentiment Analysis** — Text ရဲ့ emotional tone ကို determine လုပ်ခြင်း

---

## NLP ရဲ့ အဓိက Tasks များ

### 1. Coreference Resolution
- Words နှစ်ခုသည် entity တူညီတစ်ခုတည်းကို refer လုပ်ခြင်း ရှိ/မရှိ identify လုပ်ခြင်း
- ဥပမာ: "she" = "Mary" ဆိုတာကို identify လုပ်ခြင်း

### 2. Named Entity Recognition (NER)
- Words သို့မဟုတ် phrases များကို useful entities အဖြစ် identify လုပ်ခြင်း
- ဥပမာ: "London" → location, "Maria" → person's name

### 3. Part-of-Speech Tagging
- Word ရဲ့ use နှင့် context အပေါ် အခြေခံ၍ part of speech ကို determine လုပ်ခြင်း
- ဥပမာ: "make" → verb ("I can make a paper plane"), noun ("What make of car?")

### 4. Word Sense Disambiguation
- Multiple meanings ရှိသော word အတွက် meaning ကို select လုပ်ခြင်း
- ဥပမာ: "make the grade" (achieve) vs. "make a bet" (place)

---

## Deep Learning NLP Models

### Sequence-to-Sequence (Seq2Seq) Models
- Recurrent Neural Networks (RNNs) အပေါ် အခြေခံခြင်း
- Machine translation အတွက် အဓိက အသုံးပြုပါသည်
- ဘာသာစကားတစ်ခုမှ တစ်ခုသို့ ပြောင်းလဲပေးခြင်း

### Transformer Models
- **Tokenization** နှင့် **self-attention** ကို အသုံးပြုခြင်း
- Language parts ကြားက relationships များကို calculate လုပ်ပါသည်
- Massive text databases မှာ self-supervised learning ဖြင့် efficiently train လုပ်နိုင်ပါသည်
- **BERT** (Google) သည် transformer model ရဲ့ landmark ဖြစ်ပါသည်

### Autoregressive Models
- Sequence ထဲမှ နောက် word ကို predict လုပ်ရန် train လုပ်ထားသော transformer model
- Text generation အတွက် အလွန် အစွမ်းထက်ပါသည်
- ဥပမာ: GPT, Llama, Claude, Mistral

---

## NLP ရဲ့ လက်တွေ့ အသုံးချမှုများ

| အသုံးချပုံ | ဖော်ပြချက် |
|------------|------------|
| **Chatbots** | Customer service, virtual assistants |
| **Machine Translation** | ဘာသာပြန်ခြင်း (Google Translate) |
| **Sentiment Analysis** | Customer feedback analysis |
| **Text Summarization** | စာရွက်များကို အကျဉ်းချုပ်ခြင်း |
| **Speech Recognition** | အသံကို text အဖြစ် ပြောင်းလဲခြင်း |
| **Information Extraction** | Documents မှ data extract လုပ်ခြင်း |

---

## Self-supervised Learning နှင့် NLP

**Self-supervised Learning (SSL)** သည် NLP အတွက် အထူး အသုံးဝင်ပါသည်။ NLP သည် AI models များကို train လုပ်ရန် labeled data အများအပြား လိုအပ်ပါသည်။ Manually labeled datasets များ ရယူခြင်းသည် အချိန်ကုန်ပြီး ကုန်ကျစရိတ် ကြီးမားနိုင်ပါသည်။

SSL သည် manually labeled training data အချို့ သို့မဟုတ် အားလုံးကို အစားထိုး၍ ပိုမို ထိရောက်သော နည်းလမ်းဖြင့် training လုပ်နိုင်ပါသည်။

---

## Summary

- NLP ဆိုတာ ကွန်ပျူတာများကို လူသား ဘာသာစကား နားလည်အောင် ကူညီပေးသော AI subfield ဖြစ်ပါသည်
- Rules-based, statistical, deep learning approaches များ ရှိပါသည်
- NLP pipeline တွင် preprocessing, feature extraction, text analysis အဆင့်များ ပါဝင်ပါသည်
- Coreference resolution, NER, POS tagging, word sense disambiguation စသည့် tasks များ ရှိပါသည်
- Seq2Seq, Transformer, Autoregressive models များသည် modern NLP ရဲ့ backbone ဖြစ်ပါသည်
- Self-supervised learning သည် NLP training အတွက် အထူး အသုံးဝင်ပါသည်

---

> **နောက်တစ်ဆင့်:** [06-types-of-ml.md](./06-types-of-ml.md) — ML Learning Paradigms သင်ယူပါ
