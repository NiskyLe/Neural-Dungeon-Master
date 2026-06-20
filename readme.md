# Neural Dungeon Master — Project Roadmap

## 1. Project Objective

Build a lightweight GM helper agent for tabletop role-playing games.

The system should take a game situation as input and recommend possible GM action types that could improve the flow, interest, and experience of the session.

The first version will use a strict structured input format. Later versions may explore free-text input.

---

## 2. Vocabulary Design

The first major step is to define the controlled vocabulary used to describe game situations and possible GM actions.

### Objectives

* Keep the input simple and readable.
* Make the vocabulary expressive enough to describe many common TTRPG situations.
* Make the structure usable by different machine learning models.
* Leave enough flexibility to extend the vocabulary later.

### Roadmap

* [ ] Define context sentence templates
* [ ] Define word groups used inside context templates
* [ ] Define action choices available to the GM helper
* [ ] Define basic metadata for each vocabulary element
* [ ] Create a first synthetic dataset from the vocabulary
* [ ] Manually review and clean part of the generated dataset

---

## 3. Vector Representation

The project will study several ways to represent and predict the state of a situation.

The goal is to convert narrative/game information into useful numerical vectors that can be used by different agents and models.

---

### 3.1 Context-only vector

This vector represents the current game situation by itself.

```text
context → state_vector
```

### Objective

Estimate the current state of the game situation from the context alone.

### Roadmap

* [ ] Define the first version of the context vector labels
* [ ] Define the value range for each vector dimension
* [ ] Build a simple estimator from structured context input
* [ ] Compare rule-based, LLM-based, and learned estimators

---

### 3.2 Context + action vector

This vector estimates the effect of a possible GM action in a given context.

```text
context + action → predicted_effect_vector
```

### Objective

Predict how a given action may change the situation.

This will help the system compare multiple possible GM actions and rank them.

### Roadmap

* [ ] Define the first version of the action-effect vector labels
* [ ] Generate context/action pairs
* [ ] Score or label the expected effect of each pair
* [ ] Train models to predict the effect of an action
* [ ] Use predicted effects to rank candidate actions

---

### 3.3 Context + targeted state vector

This vector estimates which actions may help move from the current situation toward a useful next state.

```text
context + state_we_target → recommended_action
```

### Objective

Study whether an agent can recommend actions based on a desired evolution of the situation.

This part can stay experimental at first.

### Roadmap

* [ ] Define a first version of target-state vectors
* [ ] Generate examples linking context, target state, and action choices
* [ ] Train models to predict suitable actions from target vectors
* [ ] Compare this approach with simpler action-ranking methods

---

## 4. Agent Pipelines

The project will contain several small agents, each with a focused role.

The agents should be modular so that different models can be tested without changing the full system.

---

### 4.1 Vector estimation agent

```text
context → estimated_vector
```

### Usage

This agent estimates the current state of a game situation.

### Roadmap

* [ ] Build a rule-based vector estimator
* [ ] Build an LLM-based vector estimator
* [ ] Train a learned vector estimator
* [ ] Compare estimators on a small validation set

---

### 4.2 Effect prediction agent

```text
context + action → predicted_effect_vector
```

### Usage

This agent predicts the likely effect of each possible GM action.

### Roadmap

* [ ] Build a first dataset of context/action/effect examples
* [ ] Train a simple prediction model
* [ ] Test the model on unseen contexts
* [ ] Use the predictions to rank actions

---

### 4.3 Action recommendation agent

```text
context → ranked_actions
```

### Usage

This is the main user-facing agent.

It receives a game situation and returns a ranked list of possible GM action types.

### Roadmap

* [ ] Build a simple rule-based recommender
* [ ] Build a learned action-ranking recommender
* [ ] Add predicted vector effects to the output
* [ ] Add short explanations for recommended actions
* [ ] Create a basic demo interface

---

## 5. Models to Try

The project should allow experimentation with different model families.

The goal is not to use all models immediately, but to progressively compare them.

---

### For structured context input

* [ ] Rule-based model
* [ ] Linear model or simple regression model
* [ ] MLP
* [ ] Embedding-based MLP

---

### For sequence-like inputs

* [ ] RNN
* [ ] GRU / LSTM
* [ ] Transformer encoder

---

### For text-based inputs

* [ ] Small text encoder
* [ ] BERT-like model
* [ ] LLM-based parser or evaluator

---

### For experimental representations

* [ ] Autoencoder
* [ ] Graph-based model
* [ ] Reinforcement learning agent

---

## 6. Dataset Roadmap

The dataset should grow progressively instead of being fully designed at once.

### Roadmap

* [ ] Create a very small hand-made prototype dataset
* [ ] Generate a larger synthetic dataset
* [ ] Label context/action pairs
* [ ] Create a manually checked validation subset
* [ ] Add dataset versioning
* [ ] Write a short dataset description file
* [ ] Add scripts to regenerate or extend the dataset

---

## 7. Evaluation Roadmap

The evaluation should measure whether the system gives useful and coherent recommendations.

### Roadmap

* [ ] Define simple ranking metrics
* [ ] Define vector prediction metrics
* [ ] Compare against random and rule-based baselines
* [ ] Test on unseen generated situations
* [ ] Manually inspect a sample of predictions
* [ ] Track common failure cases

---

## 8. First MVP

The first complete version should be simple.

### MVP target

```text
structured context input
        ↓
vector estimation
        ↓
action effect prediction
        ↓
ranked GM action choices
```

### Roadmap

* [ ] Define vocabulary v0
* [ ] Generate dataset v0
* [ ] Implement baseline models
* [ ] Train first neural model
* [ ] Produce ranked action outputs
* [ ] Build a simple notebook or web demo
* [ ] Write project README

---

## 9. For the Future

Ideas to keep in mind once the first version works:

* Free-text input instead of strict vocabulary.
* Larger and more varied datasets.
* More advanced neural architectures.
* Interactive session simulation.
* Fine-tuned local models.
* Human feedback on recommendations.
* Better explanation generation.
* More game genres beyond classic fantasy.
* Open-source benchmark format for comparing models.

---

## 10. High-Level Milestones

* [ ] Milestone 1 — Vocabulary and schema defined
* [ ] Milestone 2 — First dataset generated
* [ ] Milestone 3 — First vector estimator working
* [ ] Milestone 4 — First action recommender working
* [ ] Milestone 5 — First model comparison completed
* [ ] Milestone 6 — First demo released
* [ ] Milestone 7 — Project cleaned and published open source
