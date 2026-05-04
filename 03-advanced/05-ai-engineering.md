# 05 — AI Engineering & MLOps

## AI Engineering ဆိုတာ ဘာလဲ?

**AI Engineering** ဆိုတာ AI models များကို production environment မှာ deploy, monitor, maintain လုပ်သော engineering discipline ဖြစ်ပါသည်။ Model development သာမက operational aspects များကိုပါ ကိုင်တွယ်ပါသည်။

---

## MLOps (Machine Learning Operations)

**MLOps** ဆိုတာ ML models များကို production မှာ reliably နှင့် efficiently deploy နှင့် maintain လုပ်သော practices များ ဖြစ်ပါသည်။ DevOps principles များကို ML systems အတွက် apply လုပ်ခြင်း ဖြစ်ပါသည်။

### MLOps Lifecycle

```
┌─────────────────────────────────────────────────────────┐
│                    MLOps Lifecycle                        │
│                                                          │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐            │
│  │ Data     │──→│ Model    │──→│ Model    │            │
│  │Engineering│   │Development│   │Training  │            │
│  └──────────┘   └──────────┘   └──────────┘            │
│       ↑                                      │           │
│       │              ┌──────────┐            │           │
│       │              │ Model    │←───────────┘           │
│       │              │Evaluation│                        │
│       │              └──────────┘                        │
│       │                   │                              │
│       │              ┌──────────┐                        │
│       │              │ Model    │                        │
│       │              │Deployment│                        │
│       │              └──────────┘                        │
│       │                   │                              │
│       │              ┌──────────┐                        │
│       └──────────────│Monitoring│                        │
│                      │& Feedback│                        │
│                      └──────────┘                        │
└─────────────────────────────────────────────────────────┘
```

---

## Data Engineering

### Data Pipeline

```
Raw Data → Collection → Cleaning → Transformation → Feature Engineering → Storage
```

| Stage | ဖော်ပြချက် |
|-------|------------|
| **Collection** | Data sources မှ data စုဆောင်းခြင်း |
| **Cleaning** | Errors, missing values, duplicates ဖယ်ရှားခြင်း |
| **Transformation** | Format conversion, normalization |
| **Feature Engineering** | ML-ready features ဖန်တီးခြင်း |
| **Storage** | Data warehouse/lake ထဲ သိမ်းဆည်းခြင်း |

### Data Versioning
- Data versions များကို track လုပ်ခြင်း
- Reproducibility သေချာစေခြင်း
- Tools: DVC, Delta Lake, Apache Iceberg

---

## Model Development

### Experiment Tracking

| Parameter | Experiment 1 | Experiment 2 | Experiment 3 |
|-----------|-------------|-------------|-------------|
| Learning Rate | 0.001 | 0.01 | 0.0001 |
| Batch Size | 32 | 64 | 16 |
| Accuracy | 85% | 82% | 88% |

- Experiments များကို track လုပ်ခြင်း
- Parameters, metrics, artifacts များ log လုပ်ခြင်း
- Tools: MLflow, Weights & Biases, Neptune

### Model Registry
- Model versions များကို centrally manage လုပ်ခြင်း
- Model metadata, lineage, artifacts များ သိမ်းဆည်းခြင်း
- Staging → Production lifecycle management

---

## Model Deployment

### Deployment Patterns

| Pattern | ဖော်ပြချက် |
|---------|------------|
| **Batch Inference** | Data ကို batch လိုက် process လုပ်ခြင်း (offline) |
| **Real-time Inference** | Individual requests များကို ချက်ချင်း respond လုပ်ခြင်း |
| **Edge Deployment** | Device ပေါ်မှာ locally deploy လုပ်ခြင်း |
| **Serverless** | Cloud functions ဖြင့် auto-scaling |

### Model Serving

```
Client Request → API Gateway → Model Server → Model → Response
```

- **REST APIs** — HTTP endpoints ဖြင့် model access ပေးခြင်း
- **gRPC** — High-performance RPC framework
- **Model Servers** — TensorFlow Serving, TorchServe, Triton

### Infrastructure

| Component | Tools |
|-----------|-------|
| **Containerization** | Docker, Kubernetes |
| **Orchestration** | Kubernetes, Docker Swarm |
| **Cloud Platforms** | AWS SageMaker, GCP Vertex AI, Azure ML |
| **Edge** | TensorFlow Lite, ONNX Runtime |

---

## Model Monitoring

### ဘာကြောင့် monitor လုပ်ရသလဲ?

Production မှာ model performance သည် အချိန်နှင့်အမျှ ပြောင်းလဲနိုင်ပါသည်:

| Issue | ဖော်ပြချက် |
|-------|------------|
| **Data Drift** | Input data distribution ပြောင်းလဲခြင်း |
| **Concept Drift** | Input-output relationship ပြောင်းလဲခြင်း |
| **Model Degradation** | Performance ကျဆင်းခြင်း |
| **System Issues** | Latency, errors, resource usage |

### Monitoring Metrics

| Category | Metrics |
|----------|---------|
| **Performance** | Accuracy, precision, recall, F1 |
| **Latency** | Response time, throughput |
| **Resource** | CPU, memory, GPU utilization |
| **Data Quality** | Missing values, outliers, distribution |
| **Business** | Revenue impact, user satisfaction |

### Monitoring Tools
- Prometheus + Grafana
- Evidently AI
- Arize AI
- WhyLabs

---

## CI/CD for ML

### Continuous Integration (CI)
```
Code Change → Automated Testing → Build → Merge
```
- Data validation tests
- Model training tests
- Unit tests for feature engineering
- Integration tests

### Continuous Delivery (CD)
```
Approved Change → Model Training → Evaluation → Deployment
```
- Automated model training
- Performance evaluation
- A/B testing
- Canary deployments
- Rollback capabilities

---

## LLM Operations (LLMOps)

LLMs များအတွက် အထူး operational considerations:

### 1. Prompt Management
- Prompt templates versioning
- A/B testing prompts
- Performance tracking

### 2. Cost Management
- Token usage monitoring
- Cost optimization strategies
- Caching strategies

### 3. Quality Assurance
- Output quality monitoring
- Hallucination detection
- Safety filter effectiveness

### 4. Infrastructure
- GPU cluster management
- Auto-scaling
- Load balancing

---

## AI Application Architecture

### Typical Production Architecture

```
┌─────────────────────────────────────────────────┐
│                  User Interface                   │
└───────────────────────┬─────────────────────────┘
                        │
┌───────────────────────┴─────────────────────────┐
│                  API Gateway                      │
└───────────────────────┬─────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ↓               ↓               ↓
┌──────────┐    ┌──────────┐    ┌──────────┐
│ AI Model │    │ RAG      │    │ Agent    │
│ Service  │    │ Service  │    │ Service  │
└──────────┘    └──────────┘    └──────────┘
        │               │               │
        └───────────────┼───────────────┘
                        ↓
        ┌───────────────────────────────┐
        │        Data Layer              │
        │  (Vector DB, Cache, Storage)   │
        └───────────────────────────────┘
```

---

## AI Engineering Best Practices

1. **Start simple** — Complex architecture မတည်ဆောက်မီ simple solution ဖြင့် စတင်ပါ
2. **Monitor everything** — Performance, cost, quality metrics များကို track လုပ်ပါ
3. **Automate** — CI/CD pipelines များတည်ဆောက်ပါ
4. **Version control** — Code, data, models, prompts အားလုံး version control လုပ်ပါ
5. **Test thoroughly** — Unit, integration, performance tests များ လုပ်ပါ
6. **Plan for failure** — Fallback mechanisms, rollback capabilities ထားပါ
7. **Optimize costs** — Caching, batching, model selection ဖြင့် ကုန်ကျစရိတ် လျှော့ချပါ

---

## Summary

- AI Engineering ဆိုတာ AI models များကို production မှာ deploy, monitor, maintain လုပ်ခြင်း ဖြစ်ပါသည်
- MLOps ဆိုတာ ML lifecycle တစ်ခုလုံးကို manage လုပ်သော practices များ ဖြစ်ပါသည်
- Data pipelines, experiment tracking, model registry များသည် development အတွက် အရေးကြီးပါသည်
- Batch, real-time, edge, serverless deployment patterns များ ရှိပါသည်
- Data drift, concept drift, model degradation များကို monitoring ဖြင့် detect လုပ်ပါသည်
- CI/CD pipelines များဖြင့် automated deployment လုပ်နိုင်ပါသည်

---

> **နောက်တစ်ဆင့်:** [06-future-of-ai.md](./06-future-of-ai.md) — AI ရဲ့ အနာဂတ် သင်ယူပါ
