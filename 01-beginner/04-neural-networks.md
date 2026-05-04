# 04 — Neural Networks မိတ်ဆက်

## Neural Network ဆိုတာ ဘာလဲ?

**Neural Network** (သို့မဟုတ် Artificial Neural Network) ဆိုတာ လူသားဦးနှောက်ရဲ့ biological neural circuits မှ inspiration ယူထားသော machine learning model ဖြစ်ပါသည်။

လူသားဦးနှောက်မှာ neurons များသည် electrical signals ဖြင့် ဆက်သွယ်ပြီး neural network မှာ artificial neurons (nodes) များသည် mathematical operations ဖြင့် အလုပ်လုပ်ပါသည်။

---

## Neural Network ရဲ့ Structure

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Input Layer  │───→│Hidden Layers│───→│Output Layer  │
│              │    │             │    │              │
│ X₁, X₂, X₃  │    │  Neurons    │    │  Prediction  │
│ (features)   │    │  (learning) │    │  (result)    │
└─────────────┘    └─────────────┘    └─────────────┘
```

### 1. Input Layer
- Raw features (X₁, X₂, X₃, ...) ကို လက်ခံသော layer
- Data point ရဲ့ တစ်ခုချင်းစီသော feature ကို neuron တစ်ခုချင်းစီက ကိုင်တွယ်ပါသည်
- ဥပမာ: 10×10 pixel grayscale image အတွက် input layer မှာ neurons ၁၀၀ ရှိပါမည်

### 2. Hidden Layers
- Input နှင့် output ကြားမှာ ရှိသော layers
- ဒီ layers များမှာ "learning" ဖြစ်ပါသည်
- **Deep Learning** ဆိုတာ hidden layers အများအပြား ပါဝင်သော neural network ကို ခေါ်ပါသည်
- Early layers များသည် broader patterns ကို identify လုပ်ပြီး deeper layers များသည် more granular patterns ကို identify လုပ်ပါသည်

### 3. Output Layer
- Model ရဲ့ final prediction ကို ထုတ်ပေးသော layer
- ဥပမာ: Classification task မှာ class probabilities များ ထုတ်ပေးခြင်း

---

## Neuron ဆိုတာ ဘာလဲ?

**Neuron** (သို့မဟုတ် Node) ဆိုတာ neural network ရဲ့ basic unit ဖြစ်ပါသည်။ တစ်ခုချင်းစီသော neuron သည် mathematical operation တစ်ခုကို လုပ်ဆောင်ပါသည်။

### Neuron ရဲ့ အလုပ်လုပ်ပုံ

```
Inputs (x₁, x₂, x₃) → Weights (w₁, w₂, w₃) → Weighted Sum → Activation Function → Output
```

**Mathematical Formula:**

```
z = Σ(wᵢ × xᵢ) + b     ← Weighted Sum (linear transformation)
a = σ(z)                 ← Activation Function (nonlinear transformation)
```

Where:
- `xᵢ` = input features
- `wᵢ` = weights (input ရဲ့ influence ကို control လုပ်သော values)
- `b` = bias (decision threshold ကို shift လုပ်သော value)
- `z` = weighted sum
- `σ` = activation function
- `a` = output

---

## Weights နှင့် Biases

### Weights
- **Weights** ဆိုတာ input feature တစ်ခုချင်းစီရဲ့ influence ကို control လုပ်သော values ဖြစ်ပါသည်
- "prize" ကဲ့သို့သော word သည် "hello" ထက် weight ပိုများနိုင်ပါသည်
- Training အတွင်း weights များကို adjust လုပ်၍ model ကို ပိုကောင်းအောင် လုပ်ပါသည်

### Biases
- **Bias** ဆိုတာ neuron ရဲ့ activation function ထဲသို့ ထည့်သွင်းသော built-in value ဖြစ်ပါသည်
- Bias သည် decision threshold ကို shift လုပ်ပြီး inputs များ weak ဖြစ်သော်လည်း neuron ကို activate ဖြစ်စေနိုင်ပါသည်

---

## Activation Functions

**Activation Function** ဆိုတာ neuron ရဲ့ output ကို transform လုပ်ပေးသော mathematical function ဖြစ်ပါသည်။ Activation functions များသည် **nonlinear** ဖြစ်ပြီး neural networks ကို complex patterns များ model လုပ်နိုင်အောင် ကူညီပေးပါသည်။

### Common Activation Functions

| Function | Formula | အသုံးပြုပုံ |
|----------|---------|------------|
| **ReLU** | max(0, x) | Hidden layers များတွင် အသုံးများဆုံး |
| **Sigmoid** | 1/(1+e⁻ˣ) | Binary classification output |
| **Tanh** | (eˣ-e⁻ˣ)/(eˣ+e⁻ˣ) | Hidden layers (centered around 0) |
| **Softmax** | eˣᵢ/Σeˣⱼ | Multi-class classification output |

**အရေးကြီးသော အချက်:** Activation functions များ nonlinear ဖြစ်ခြင်းကြောင့် neural network သည် complex patterns များကို learn လုပ်နိုင်ပါသည်။ Linear function သာ သုံးပါက neural network သည် complex linear regression model တစ်ခုသာ ဖြစ်ပါမည်။

---

## Neural Network ရဲ့ Specialized Architectures

### 1. Convolutional Neural Networks (CNNs)
- Grid-like data (images) အတွက် ဒီဇိုင်းဆွဲထားခြင်း
- Image recognition, computer vision, facial recognition တွင် အသုံးပြုပါသည်
- **Convolutional filters** များဖြင့် spatial feature hierarchies များကို detect လုပ်ပါသည်

### 2. Recurrent Neural Networks (RNNs)
- Sequential data အတွက် ဒီဇိုင်းဆွဲထားခြင်း
- Speech recognition, time series forecasting, sequential data တွင် အသုံးပြုပါသည်
- Feedback loops များဖြင့် information ကို time steps အလိုက် ထိန်းထားပါသည်

### 3. Transformers
- Modern architecture ဖြစ်ပြီး sequence tasks အတွက် RNNs များကို အစားထိုးခြင်း
- **Attention mechanisms** များဖြင့် dependencies များကို capture လုပ်ပါသည်
- NLP, LLMs (GPT, BERT) တွင် အသုံးပြုပါသည်

---

## Neural Network Training

Neural network ကို train လုပ်ခြင်းဆိုတာ weights နှင့် biases များကို optimize လုပ်ခြင်း ဖြစ်ပါသည်။

### Training Process (၄ ဆင့်)

```
Step 1: Forward Pass
    Input → Hidden Layers → Output (Prediction)

Step 2: Error Calculation
    Loss Function ဖြင့် Prediction နှင့် Truth ကြားက difference တွက်ခြင်း

Step 3: Backward Pass (Backpropagation)
    Error ကို network တစ်လျှောက် ပြန်ပို့ခြင်း
    Chain rule of calculus ဖြင့် gradient တွက်ခြင်း

Step 4: Weight Update
    Gradient Descent ဖြင့် weights နှင့် biases များကို update လုပ်ခြင်း
```

### Backpropagation

**Backpropagation** (backward propagation of errors) ဆိုတာ neural network ရဲ့ weights တစ်ခုချင်းစီ ပြောင်းလဲခြင်းသည် model predictions ရဲ့ accuracy အပေါ် ဘယ်လို သက်ရောက်မလဲ ဆိုတာကို တွက်ချက်ပေးသော နည်းလမ်း ဖြစ်ပါသည်။

**Chain Rule of Calculus** ကို အသုံးပြု၍ loss function ရဲ့ gradient ကို တွက်ချက်ပါသည်။

### Gradient Descent

**Gradient Descent** ဆိုတာ loss function ရဲ့ minimum ကို ရှာဖွေသော optimization algorithm ဖြစ်ပါသည်။

```
New_Weight = Old_Weight - Learning_Rate × Gradient
```

- **Learning Rate** — တစ်ကြိမ်တွင် weights ဘယ်လောက် ပြောင်းလဲမလဲ ဆိုတာကို control လုပ်ပါသည်
- အရမ်းကြီးပါက overshoot ဖြစ်နိုင်ပြီး အရမ်းသေးပါက training နှေးပါမည်

---

## Overfitting

**Overfitting** ဆိုတာ model သည် training data ကို အလွန်ကောင်းစွာ learn လုပ်ထားသော်လည်း new, unseen data အပေါ်မှာ poor performance ဖြစ်ခြင်း ဖြစ်ပါသည်။

**Overfitting ကို ကာကွယ်ရန်:**
- **Regularization** — Model complexity ကို ကန့်သတ်ခြင်း
- **Dropout** — Training အတွင်း random neurons များကို ပိတ်ခြင်း
- **Early Stopping** — Validation performance ကျလာပါက training ကို ရပ်ခြင်း
- **More Data** — Training data ပိုများအောင် ထည့်ခြင်း

---

## Neural Network Parameters

Neural network တစ်ခုရဲ့ parameters အရေအတွက်ဆိုတာ weights နှင့် biases အားလုံး ပေါင်းစု ဖြစ်ပါသည်။

**ဥပမာ:** LLM တစ်ခုမှာ parameters 8 billion ရှိသည် ဟု ပြောပါက model ရဲ့ neural network ထဲမှာ weights နှင့် biases 8 billion ခု ရှိသည်ဟု ဆိုလိုပါသည်။

---

## Summary

- Neural Networks ဆိုတာ လူသားဦးနှောက်မှ inspiration ယူထားသော ML model ဖြစ်ပါသည်
- Input layer, hidden layers, output layer ဟူ၍ ၃ မျိုးရှိပါသည်
- Neuron တစ်ခုချင်းစီသည် weights, bias နှင့် activation function ဖြင့် အလုပ်လုပ်ပါသည်
- Backpropagation နှင့် Gradient Descent ဖြင့် training လုပ်ပါသည်
- CNNs, RNNs, Transformers ကဲ့သို့သော specialized architectures များ ရှိပါသည်
- Overfitting ကို ကာကွယ်ရန် regularization, dropout, early stopping များကို အသုံးပြုပါသည်

---

> **နောက်တစ်ဆင့်:** [05-nlp-basics.md](./05-nlp-basics.md) — NLP အခြေခံ သင်ယူပါ
