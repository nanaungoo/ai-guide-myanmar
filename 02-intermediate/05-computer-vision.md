# 05 — Computer Vision

## Computer Vision ဆိုတာ ဘာလဲ?

**Computer Vision** ဆိုတာ artificial intelligence (AI) ရဲ့ subfield ဖြစ်ပြီး machines များကို images နှင့် videos ကဲ့သို့သော visual inputs များကို process, analyze နှင့် interpret လုပ်နိုင်အောင် ကူညီပေးသော technology ဖြစ်ပါသည်။

**အဓိက လုပ်ဆောင်ချက် ၃ ခု:**
1. **Recognition** — Objects, people, actions များကို identify လုပ်ခြင်း
2. **Reconstruction** — 3D characteristics များကို derive လုပ်ခြင်း
3. **Reorganization** — Entities ကြားက relationships များကို infer လုပ်ခြင်း

---

## Computer Vision Pipeline

### Step 1: Data Gathering
- Visual data စုဆောင်းခြင်း (cameras, sensors, datasets)
- Datasets ဥပမာ: COCO, ImageNet, Open Images
- Labels/annotations ထည့်သွင်းခြင်း

### Step 2: Preprocessing
- Image quality တိုးတက်အောင် လုပ်ခြင်း
- Brightness, contrast ချိန်ညှိခြင်း
- Resizing, smoothing
- **Data augmentation** — Rotate, flip, crop ဖြင့် dataset တိုးချဲ့ခြင်း

### Step 3: Model Selection
- **CNNs** — Image processing အတွက် primary model
- **RNNs** — Video frames (sequential data) အတွက်
- **Vision Transformers (ViT)** — Modern approach, CNNs ထက် ပိုကောင်းနိုင်ခြင်း

### Step 4: Model Training
- Training data ဖြင့် model train လုပ်ခြင်း
- Ground truth နှင့် performance တိုင်းတာခြင်း
- Parameters optimize လုပ်ခြင်း

---

## CNN (Convolutional Neural Network) ရဲ့ အလုပ်လုပ်ပုံ

CNNs မှာ layer ၃ မျိုး ပါဝင်ပါသည်:

```
Input Image → Convolutional Layer → Pooling Layer → Fully Connected Layer → Classification
```

### 1. Convolutional Layer (Feature Extraction)

**Convolution** ဆိုတာ filter/kernel ဟုခေါ်သော weight matrix ကို image ပေါ်မှာ "sweep" လုပ်၍ features များ extract လုပ်ခြင်း ဖြစ်ပါသည်။

```
Input Image (pixel matrix)
        ↓
   Filter/Kernel ဖြင့် sweep လုပ်ခြင်း
        ↓
   Dot product တွက်ချက်ခြင်း
        ↓
   Feature Map (Activation Map) ထုတ်လုပ်ခြင်း
```

- တစ်ခုချင်းစီသော filter သည် specific patterns (edges, shapes, textures) များကို detect လုပ်ပါသည်
- Multiple filters ဖြင့် visual features အမျိုးမျိုးကို simultaneously learn လုပ်နိုင်ပါသည်

### 2. Pooling Layer (Dimensionality Reduction)

Feature map ရဲ့ size ကို reduce လုပ်ပြီး essential features များကို ထိန်းထားပါသည်:

- **Max Pooling** —区域内 အတွင်း maximum value ယူခြင်း
- **Average Pooling** —区域内 အတွင်း average value ယူခြင်း

### 3. Fully Connected Layer (Classification)

Extract လုပ်ထားသော features များအပေါ် အခြေခံ၍ classification လုပ်ပါသည်:

```
Extracted Features → Fully Connected Layers → Softmax → Class Probabilities
```

---

## CNN Training Process

```
1. Forward Pass
   Image → Convolution → Pooling → Fully Connected → Prediction

2. Loss Calculation
   Loss Function ဖြင့် Prediction နှင့် Truth ကြားက error တွက်ခြင်း

3. Backpropagation
   Error ကို network တစ်လျှောက် ပြန်ပို့ပြီး gradient တွက်ခြင်း

4. Weight Update
   Gradient Descent ဖြင့် filter weights များ update လုပ်ခြင်း
```

---

## Computer Vision Tasks

### 1. Image Recognition
- Digital images ထဲမှ people, places, objects များကို identify လုပ်ခြင်း
- Computer vision ရဲ့ broadest form ဖြစ်ပါသည်

### 2. Image Classification
- Images များကို predefined classes များထဲ ခွဲခြားခြင်း
- ဥပမာ: Cat vs. Dog, Normal vs. Pneumonia

### 3. Object Detection
- Image ထဲမှ objects များကို detect လုပ်ပြီး bounding boxes ဖြင့် ပတ်ခြင်း
- ဥပမာ: Self-driving cars မှ pedestrians, vehicles detect လုပ်ခြင်း

### 4. Image Segmentation
- Image ကို pixel-level ခွဲခြားခြင်း
- **Semantic segmentation** — တူညီသော class ဝင်သော pixels များကို group လုပ်ခြင်း
- **Instance segmentation** — Object တစ်ခုချင်းစီကို ခွဲခြားခြင်း

### 5. Facial Recognition
- လူ့မျက်နှာများကို identify လုပ်ခြင်း
- Security, authentication တွင် အသုံးပြုပါသည်

### 6. Optical Character Recognition (OCR)
- Images ထဲမှ text ကို extract လုပ်ခြင်း
- Document digitization တွင် အသုံးပြုပါသည်

### 7. Pose Estimation
- လူသားရဲ့ body pose ကို estimate လုပ်ခြင်း
- Sports analysis, motion capture တွင် အသုံးပြုပါသည်

---

## Vision Transformer (ViT)

**Vision Transformer (ViT)** ဆိုတာ language model transformer concept ကို computer vision သို့ ပြောင်းလဲ အသုံးချခြင်း ဖြစ်ပါသည်။

**အလုပ်လုပ်ပုံ:**
```
Image → Patches ခွဲခြင်း → Linear Embedding → Transformer Encoder → Classification
```

- Image ကို patches များအဖြစ် ခွဲပါသည် (tokens ကဲ့သို့)
- Self-attention mechanism ဖြင့် patches ကြားက relationships များကို capture လုပ်ပါသည်
- CNNs ထက် long-range dependencies ကို ပိုကောင်းစွာ ကိုင်တွယ်နိုင်ပါသည်

---

## Computer Vision ရဲ့ လက်တွေ့ အသုံးချမှုများ

| ကဏ္ဍ | အသုံးချပုံ |
|-------|------------|
| **ကျန်းမာရေး** | Medical image analysis (X-rays, MRIs), pathology |
| **ကားမောင်းခြင်း** | Self-driving cars, lane detection, pedestrian detection |
| **လုံခြုံရေး** | Surveillance, facial recognition, anomaly detection |
| **ထုတ်လုပ်ရေး** | Quality control, defect detection |
| **လယ်ယာစိုက်ပျိုးရေး** | Crop monitoring, disease detection |
| **လက်လီရောင်းဝယ်ရေး** | Visual search, inventory management |

---

## Summary

- Computer Vision ဆိုတာ machines များကို visual data နားလည်အောင် ကူညီပေးသော AI subfield ဖြစ်ပါသည်
- CNNs သည် image processing ရဲ့ primary architecture ဖြစ်ပြီး convolutional, pooling, fully connected layers ပါဝင်ပါသည်
- Image recognition, classification, detection, segmentation, OCR စသည့် tasks များ ရှိပါသည်
- Vision Transformer (ViT) သည် modern approach ဖြစ်ပြီး CNNs ထက် ပိုကောင်းနိုင်ပါသည်
- ကျန်းမာရေး၊ ကားမောင်းခြင်း၊ လုံခြုံရေး၊ ထုတ်လုပ်ရေး စသည့် ကဏ္ဍများတွင် အသုံးပြုပါသည်

---

> **နောက်တစ်ဆင့်:** [06-rag.md](./06-rag.md) — Retrieval Augmented Generation သင်ယူပါ
