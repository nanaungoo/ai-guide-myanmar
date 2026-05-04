# 01 — Reinforcement Learning (RL)

## Reinforcement Learning ဆိုတာ ဘာလဲ?

**Reinforcement Learning (RL)** ဆိုတာ agent တစ်ခုသည် environment ကို observe လုပ်ပြီး greatest long-term reward ရနိုင်သော action ကို take လုပ်ရန် learn လုပ်သော machine learning approach ဖြစ်ပါသည်။

**အဓိက ကွာခြားချက်:** Supervised learning ကဲ့သို့ singular ground truth မရှိပါ။ Unsupervised learning ကဲ့သို့ patterns ရှာခြင်း မဟုတ်ပါ။ "Good" နှင့် "bad" actions များဖြင့် trial-and-error ဖြင့် သင်ယူခြင်း ဖြစ်ပါသည်။

---

## RL ရဲ့ Core Components

```
┌─────────┐    Action (a)    ┌─────────────┐
│  Agent  │────────────────→│ Environment │
│         │←────────────────│             │
└─────────┘   State (s) +   └─────────────┘
              Reward (r)
```

| Component | ဖော်ပြချက် |
|-----------|------------|
| **Agent** | Decision ချသော entity (ကစားသမား၊ robot) |
| **Environment** | Agent ရှိနေသော ကမ္ဘာ (game, physical world) |
| **State (s)** | Environment ရဲ့ လက်ရှိ အခြေအနေ |
| **Action (a)** | Agent လုပ်ဆောင်သော လုပ်ဆောင်ချက် |
| **Reward (r)** | Action ရဲ့ result အတွက် numerical feedback |
| **Policy (π)** | State အပေါ် အခြေခံ၍ action ရွေးချယ်သော strategy |
| **Value Function** | Long-term expected reward ကို တွက်ချက်ခြင်း |

---

## RL ရဲ့ အလုပ်လုပ်ပုံ

```
Loop (Episode တစ်ခုလုံး):
  1. Agent သည် environment ရဲ့ state (s) ကို observe လုပ်ခြင်း
  2. Policy π အပေါ် အခြေခံ၍ action (a) ရွေးချယ်ခြင်း
  3. Environment သည် new state (s') နှင့် reward (r) ပြန်ပေးခြင်း
  4. Agent သည် reward အပေါ် အခြေခံ၍ policy ကို update လုပ်ခြင်း
  5. Goal: Cumulative reward ကို maximize လုပ်ခြင်း
```

---

## Exploration vs. Exploitation

RL ရဲ့ အဓိက ပြဿနာတစ်ခု:

| Strategy | ဖော်ပြချက် |
|----------|------------|
| **Exploration** | အသစ်သော actions များကို စမ်းကြည့်ခြင်း (ပိုကောင်းသော reward ရှာဖွေခြင်း) |
| **Exploitation** | လက်ရှိ အကောင်းဆုံး action ကို ရွေးချယ်ခြင်း (known reward ယူခြင်း) |

**Balance ရှာခြင်း:** Exploration အရမ်းများပါက learning နှေးပါသည်။ Exploitation အရမ်းများပါက optimal policy ကို ရှာမတွေ့နိုင်ပါ။

---

## Markov Decision Process (MDP)

RL ကို mathematically **Markov Decision Process (MDP)** ဖြင့် formalize လုပ်ပါသည်:

```
MDP = (S, A, P, R, γ)

S = States အစု
A = Actions အစု
P = Transition probability P(s'|s,a)
R = Reward function R(s,a,s')
γ = Discount factor (future rewards ကို ဘယ်လောက် value ထားမလဲ)
```

**Discount Factor (γ):**
- γ = 0 → Immediate reward သာ အရေးကြီးခြင်း
- γ = 1 → Future rewards များကို equally value ထားခြင်း
- 0 < γ < 1 → Future rewards များကို gradually discount လုပ်ခြင်း

---

## RL Algorithms

### 1. Value-based Methods
- **Q-Learning** — State-action pairs အတွက် value (Q-value) ကို learn လုပ်ခြင်း
- **Deep Q-Network (DQN)** — Q-learning ကို deep learning ဖြင့် လုပ်ခြင်း (Atari games)

```
Q(s,a) ← Q(s,a) + α[r + γ·max Q(s',a') - Q(s,a)]
```

### 2. Policy-based Methods
- Policy ကို directly optimize လုပ်ခြင်း
- **REINFORCE** — Policy gradient algorithm
- Continuous action spaces အတွက် သင့်လျော်ခြင်း

### 3. Actor-Critic Methods
- Value-based နှင့် policy-based ကို ပေါင်းစပ်ခြင်း
- **Actor** — Policy ကို learn လုပ်ခြင်း
- **Critic** — Value function ကို learn လုပ်ခြင်း
- **A3C, PPO, SAC** စသည်တို့ ပါဝင်ပါသည်

---

## Deep Reinforcement Learning

Deep learning ကို RL နှင့် ပေါင်းစပ်ခြင်း:

| Method | အသုံးပြုပုံ | ဥပမာ |
|--------|------------|-------|
| **DQN** | Image inputs ဖြင့် game playing | Atari games |
| **AlphaGo/AlphaZero** | Board games | Go, Chess |
| **PPO** | General-purpose RL | Robotics, LLM training |
| **SAC** | Continuous control | Robot manipulation |

---

## RLHF (Reinforcement Learning from Human Feedback)

LLMs များကို train လုပ်ရာတွင် RL ကို အသုံးပြုသော technique:

```
1. Human များက model outputs ကို rank/score လုပ်ခြင်း
2. Reward model ကို train လုပ်ခြင်း (human preferences learn လုပ်ခြင်း)
3. LLM ကို reward model ဖြင့် optimize လုပ်ခြင်း (PPO သုံး၍)
4. Model outputs များ ပိုကောင်းလာခြင်း
```

**Alignment ရဲ့ ရည်ရွယ်ချက်:** Model outputs များကို useful, safe, human values နှင့် ကိုက်ညီအောင် လုပ်ခြင်း

---

## RL ရဲ့ လက်တွေ့ အသုံးချမှုများ

| ကဏ္ဍ | အသုံးချပုံ |
|-------|------------|
| **Gaming** | Chess, Go, video games, esports |
| **Robotics** | Robot control, manipulation, locomotion |
| **Autonomous Vehicles** | Self-driving cars, drones |
| **Resource Management** | Network routing, scheduling, logistics |
| **Finance** | Trading strategies, portfolio optimization |
| **Healthcare** | Treatment planning, drug dosing |
| **LLM Training** | RLHF for alignment |

---

## RL ရဲ့ စိန်ခေါ်မှုများ

| စိန်ခေါ်မှု | ဖော်ပြချက် |
|-------------|------------|
| **Sample Efficiency** | Training samples အများအပြား လိုအပ်ခြင်း |
| **Reward Design** | Reward function ဒီဇိုင်းဆွဲရခက်ခြင်း |
| **Stability** | Training မတည်ငြမ်ဖြစ်နိုင်ခြင်း |
| **Sim-to-Real Gap** | Simulation နှင့် real world ကွာခြားခြင်း |
| **Safety** | Training အတွင်း unwanted behaviors ဖြစ်နိုင်ခြင်း |

---

## Summary

- RL ဆိုတာ agent သည် environment နှင့် interact လုပ်၍ trial-and-error ဖြင့် learn လုပ်သော approach ဖြစ်ပါသည်
- Agent, Environment, State, Action, Reward, Policy တို့သည် core components များ ဖြစ်ပါသည်
- Value-based, policy-based, actor-critic methods များ ရှိပါသည်
- Deep RL သည် complex tasks များအတွက် deep learning ကို ပေါင်းစပ်ခြင်း ဖြစ်ပါသည်
- RLHF သည် LLM alignment အတွက် အဓိက technique ဖြစ်ပါသည်
- Gaming, robotics, autonomous vehicles, LLM training စသည်တို့တွင် အသုံးပြုပါသည်

---

> **နောက်တစ်ဆင့်:** [02-ai-agents.md](./02-ai-agents.md) — AI Agents သင်ယူပါ
