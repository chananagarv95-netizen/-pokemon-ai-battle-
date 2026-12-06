<div align="center">

<img src="docs/img/hero.svg" alt="Animated diagram: battle state features flow into a Random Forest that picks the next move" width="100%">

# Pokémon Battle AI

**Rule-based and Random Forest battle agents for Pokémon Showdown, built on the Tryst IIT Delhi framework.**

![Python](https://img.shields.io/badge/Python-3-306230?logo=python&logoColor=9bbc0f&labelColor=0f380f)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-306230?labelColor=0f380f)
![poke-env](https://img.shields.io/badge/poke--env-Showdown%20client-8bac0f?labelColor=0f380f)
![Node.js](https://img.shields.io/badge/Node.js-Showdown%20server-306230?labelColor=0f380f)

</div>

> Status: working course/competition project. Five agents (`ai1` to `ai5`) are included; `ai1` is rule-based and `ai5` loads a trained Random Forest (`model.pkl`, `encoder.pkl`) to choose attack moves. Datasets and trained model files are git-ignored, so you generate `dataset.csv` by running battles and then run `python3 train_model.py` in `client/` before using `ai5`. The hero animation above is illustrative, not recorded battle data.

## ▶ FIGHT: how it works

```mermaid
flowchart LR
    S[Showdown server<br/>AI vs AI battle] --> O[Battle state<br/>via poke-env]
    O --> F[Feature extraction<br/>HP, speed, max damage]
    F --> R{Agent}
    R -->|ai1 to ai4| RB[Rule-based logic<br/>damage, speed, KO check]
    R -->|ai5| ML[Random Forest<br/>predicts best move]
    RB --> M[Chosen move]
    ML --> M
    M --> S
    O -.->|dataset logger| D[(dataset.csv)]
    D -.->|train_model.py| ML
    classDef srv fill:#8bac0f,stroke:#0f380f,color:#0f380f
    classDef agent fill:#9bbc0f,stroke:#0f380f,stroke-width:3px,color:#0f380f
    classDef data fill:#306230,stroke:#0f380f,color:#9bbc0f
    class S,O,F srv
    class R,RB,ML,M agent
    class D data
```

## ▶ PKMN: overview
This project builds an intelligent AI system for Pokémon battles using Machine Learning and rule-based strategies.

The base battle simulation framework was provided during the Tryst IIT Delhi competition. This project extends the framework by implementing custom AI agents, generating battle datasets, and training a machine learning model to predict optimal battle moves.

---

## ▶ FIGHT: battle demo

<p align="center"><img src="demo.gif" alt="Battle demo" width="720"></p>

---

## ▶ BAG: demo video
https://youtu.be/af5FeGHQ6FY

---

## ▶ BAG: features

- Multiple custom AI battle agents
- Rule-based battle decision system
- Machine Learning move prediction
- Battle dataset generation pipeline
- Random Forest model training
- Pokémon Showdown battle simulation
- Automated AI vs AI battles

---

## ▶ PKMN: my contributions

### Rule-Based AI
Implemented AI strategies using:
- Damage calculation
- Speed comparison
- KO prediction
- Best-move selection logic

### Dataset Generation
- Generated battle data from simulated Pokémon matches
- Extracted battle-state features for ML training

### Machine Learning Pipeline
- Preprocessed battle datasets
- Trained a Random Forest classifier
- Evaluated model performance using train/test accuracy

### Battle Automation
- Automated AI vs AI battles
- Integrated ML predictions into battle decisions

---

## ▶ PKMN: AI architecture

### 1. Rule-Based AI (AI1)
Uses:
- Damage estimation
- Speed checks
- KO prediction
- Strategic move selection

### 2. Machine Learning AI (AI5)
Uses:
- Random Forest Classifier
- Learned battle patterns from generated datasets
- Predicts the optimal move based on current battle state

---

## ▶ BAG: dataset features

The ML model was trained using battle-state features such as:

- `my_hp`
- `opp_hp`
- `my_speed`
- `opp_speed`
- `faster`
- `max_my_damage`
- `max_opp_damage`

---

## ▶ BAG: technologies

### Backend / Simulation
- Python
- Pokémon Showdown
- poke-env

### Machine Learning
- scikit-learn
- pandas
- numpy

### Battle Framework
- Node.js

---

## ▶ FIGHT: running the project

### Step 1: Clone Repository

```bash
git clone https://github.com/chananagarv95-netizen/-pokemon-ai-battle-
cd ./-pokemon-ai-battle-
```

---

### Step 2: Install Python Requirements

```bash
cd client
pip install -r requirements.txt
```

---

### Step 3: Start Pokémon Showdown Server

Open a new terminal:

```bash
cd server
node pokemon-showdown 7850 --no-security
```

---

### Step 4: Open Battle UI

Open in browser:

```text
http://localhost:7850
```

---

### Step 5: Run AI Battle

Open another terminal:

```bash
cd client
python3 driver.py battle ai1 ai2 --n 10
```

---

## ▶ FIGHT: challenge competition bots

```bash
python3 driver.py challenge ai1 5ccf9bAIPly11 --replay
```

### Bot IDs
- `5ccf9bAIPly11`
- `2d8493AIPly11`
- `b815fcAIPly11`
- `e75c45AIPly11`

---

## ▶ BAG: configuration

Edit:

```text
client/env.txt
```

Configure:
- Server port
- Connection settings

---

## ▶ PKMN: custom AI development

Modify:

```text
client/ai.py
```

Add your own AI agents such as:
- ai2
- ai3
- ai4
- ai5

---

## ▶ BAG: full project files

The Pokémon Showdown server is bundled in `server/` and the client agents are in `client/`, so this repository is the complete project.

---

## ▶ BAG: requirements

- Python 3
- Node.js
- npm

If any dependency issue occurs:

```bash
pip install poke-env
```

---

## ▶ RUN: references and acknowledgment

### Tryst IIT Delhi Base Framework
https://github.com/Aries-IITD/Tryst-RL-Codebase

### poke-env Library
https://github.com/hsahovic/poke-env

### Pokémon Showdown
https://github.com/smogon/pokemon-showdown

---

## ▶ RUN: author

**Garv**