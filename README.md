<div align="center">

<img src="docs/img/hero.svg" alt="Animated diagram: battle state features flow into a Random Forest that picks the next move" width="100%">

# Pokémon Battle AI

**Rule-based and Random Forest battle agents for Pokémon Showdown, built on the Tryst IIT Delhi framework.**

![Python](https://img.shields.io/badge/Python-3-306230?logo=python&logoColor=9bbc0f&labelColor=0f380f)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-306230?labelColor=0f380f)
![poke-env](https://img.shields.io/badge/poke--env-Showdown%20client-8bac0f?labelColor=0f380f)
![Node.js](https://img.shields.io/badge/Node.js-Showdown%20server-306230?labelColor=0f380f)

</div>

## ▶ AT A GLANCE

| | |
|---|---|
| **What it is** | Pokémon battle agents (`ai1` to `ai5`) that play AI vs AI on Pokémon Showdown (a free, open-source Pokémon battle simulator) |
| **Status** | Working course/competition project |
| **Agents** | `ai1` is rule-based; `ai5` uses a trained Random Forest (a machine-learning model made of many decision trees) to choose attack moves |
| **Needs** | Python 3, Node.js, npm |
| **Complete?** | Yes: the Showdown server is bundled in `server/` and the client agents are in `client/` |

> [!WARNING]
> Datasets and trained model files are git-ignored. To use `ai5`, first generate `dataset.csv` by running battles, then run `python3 train_model.py` in `client/` to create `model.pkl` and `encoder.pkl`.

> [!NOTE]
> The hero animation above is illustrative, not recorded battle data.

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

## ▶ FIGHT: battle demo

<p align="center"><img src="demo.gif" alt="Battle demo" width="720"></p>

## ▶ BAG: demo video

https://youtu.be/af5FeGHQ6FY

## ▶ BAG: features

| | |
|---|---|
| Custom agents | Multiple custom AI battle agents |
| Rules | Rule-based battle decision system |
| ML | Machine Learning move prediction, Random Forest model training |
| Data | Battle dataset generation pipeline |
| Simulation | Pokémon Showdown battle simulation, automated AI vs AI battles |

## ▶ PKMN: my contributions

| Area | What I did |
|---|---|
| **Rule-Based AI** | Implemented AI strategies using damage calculation, speed comparison, KO prediction and best-move selection logic |
| **Dataset Generation** | Generated battle data from simulated Pokémon matches; extracted battle-state features for ML training |
| **Machine Learning Pipeline** | Preprocessed battle datasets; trained a Random Forest classifier; evaluated model performance using train/test accuracy |
| **Battle Automation** | Automated AI vs AI battles; integrated ML predictions into battle decisions |

## ▶ PKMN: AI architecture

| Agent | Type | Uses |
|---|---|---|
| **AI1** | Rule-Based AI | Damage estimation, speed checks, KO prediction, strategic move selection |
| **AI5** | Machine Learning AI | Random Forest Classifier; learned battle patterns from generated datasets; predicts the optimal move based on current battle state |

## ▶ BAG: dataset features

The ML model was trained using battle-state features such as:

| Feature | Meaning (read from the column name) |
|---|---|
| `my_hp` | My Pokémon's HP |
| `opp_hp` | Opponent's HP |
| `my_speed` | My Pokémon's speed |
| `opp_speed` | Opponent's speed |
| `faster` | Whether mine moves first |
| `max_my_damage` | Most damage my best move can deal |
| `max_opp_damage` | Most damage the opponent's best move can deal |

## ▶ BAG: technologies

| Area | Tools |
|---|---|
| Backend / Simulation | Python, Pokémon Showdown, poke-env |
| Machine Learning | scikit-learn, pandas, numpy |
| Battle Framework | Node.js |

## ▶ FIGHT: running the project

You need Python 3, Node.js and npm. Two terminals are used: one for the server, one for the battles.

### Step 1: Clone Repository

Download the project and move into it.

```bash
git clone https://github.com/chananagarv95-netizen/-pokemon-ai-battle-
cd ./-pokemon-ai-battle-
```

Check it worked: `client/` and `server/` folders are listed.

### Step 2: Install Python Requirements

Install the packages the agents need.

```bash
cd client
pip install -r requirements.txt
```

> [!TIP]
> If any dependency issue occurs: `pip install poke-env`

### Step 3: Start Pokémon Showdown Server

Open a new terminal, then start the bundled battle server on port 7850.

```bash
cd server
node pokemon-showdown 7850 --no-security
```

Check it worked: the terminal stays running and prints server messages.

### Step 4: Open Battle UI

Open this address in your browser to watch battles.

```text
http://localhost:7850
```

### Step 5: Run AI Battle

Open another terminal. This plays 10 battles of `ai1` against `ai2`.

```bash
cd client
python3 driver.py battle ai1 ai2 --n 10
```

Check it worked: the battles show up in the browser UI from Step 4.

## ▶ FIGHT: challenge competition bots

Play `ai1` against one of the competition bots and save a replay.

```bash
python3 driver.py challenge ai1 5ccf9bAIPly11 --replay
```

| Bot IDs |
|---|
| `5ccf9bAIPly11` |
| `2d8493AIPly11` |
| `b815fcAIPly11` |
| `e75c45AIPly11` |

## ▶ BAG: configuration

Edit `client/env.txt` to configure:

- Server port
- Connection settings

## ▶ PKMN: custom AI development

Modify `client/ai.py` and add your own AI agents such as `ai2`, `ai3`, `ai4`, `ai5`.

## ▶ BAG: full project files

The Pokémon Showdown server is bundled in `server/` and the client agents are in `client/`, so this repository is the complete project.

## ▶ BAG: requirements

- Python 3
- Node.js
- npm

If any dependency issue occurs:

```bash
pip install poke-env
```

## ▶ RUN: references and acknowledgment

| Resource | Link |
|---|---|
| Tryst IIT Delhi Base Framework | https://github.com/Aries-IITD/Tryst-RL-Codebase |
| poke-env Library | https://github.com/hsahovic/poke-env |
| Pokémon Showdown | https://github.com/smogon/pokemon-showdown |

## ▶ RUN: author

**Garv**
