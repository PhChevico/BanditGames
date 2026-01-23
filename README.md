# 🎮 BanditGames – AI-Powered Board Game Platform

This repository contains the **Integration 5 semester project**: an end-to-end **AI-enhanced board game platform** that combines modern software engineering with data, AI, and ML pipelines.

BanditGames is inspired by platforms like **BoardGameArena** and **Tabletopia**, but differentiates itself through **AI players, gameplay analytics, machine learning models, and an intelligent chatbot**.

---

## 📌 Project Overview

BanditGames is a digital gaming platform where players can:
- Play board games against friends, humans, or AI opponents
- Track progress, achievements, and game history
- Interact with AI systems that learn from gameplay data

The platform integrates:
- **Game logic refactored using LLMs**
- **AI Players (MCTS-based)**
- **Gameplay telemetry & analytics**
- **Machine Learning lifecycle (data → training → deployment)**
- **RAG-based chatbot for game rules & platform help**

---

## 🧠 AI & Data Architecture

The intelligence layer is composed of multiple interconnected modules:

- **AI Player** – Autonomous agent playing board games
- **Gameplay Logging System** – Fine-grained telemetry stored per move
- **ML Lifecycle** – Dataset generation, training, evaluation & deployment
- **Model Monitoring** – AI quality tracking (TensorBoard / W&B)
- **Chatbot** – RAG-based assistant for rules & platform guidance
- **(Optional)** Recommendation Engine & generalized framework

---

## ♟️ Implemented Game

### Game Choice
- **TicTacToe** or **Connect Four**
- Original implementation provided in a **non-Python legacy language**

### Refactoring with LLMs
The game was fully refactored into Python using **prompt engineering**:
- Clean architecture
- Explicit game state
- AI-friendly design
- Serialization support (JSON)

📄 **Deliverables**:
- Link to original game source
- Rebuilt Python game
- Prompt Log (Markdown/PDF)
- Unit test suite

---

## 🧩 Game State Design

The game state uniquely represents a game situation and includes:

- Board configuration
- Current player & turn number
- Legal actions
- Game status (in progress / win / draw)
- Optional history of moves

The state is **serializable** for storage, replay, and ML pipelines.

---

## 📊 Gameplay Logging

Every move is logged to a **PostgreSQL database**, including:

- Game ID & Player ID
- Serialized game state
- Move details
- Timestamp
- Heuristic evaluation (utility value)

This data fuels:
- Analytics
- Dataset generation
- Model training & monitoring

📄 **Deliverables**:
- Database schema (ERD)
- SQL setup scripts
- Logging service

---

## 🤖 AI Player

The AI Player acts as a fully autonomous game participant.

### Core Features
- Valid & strategic gameplay
- Plays via the same API as humans
- Supports AI vs Human and AI vs AI

### Algorithms
- **Monte Carlo Tree Search (MCTS)** (primary)
- Multiple agents with different computation budgets

### Skill Levels
- Minimum **3 distinct AI skill levels**
- Clear performance differences

### Dynamic Difficulty
- Automatically adjusts AI strength based on player performance

📄 **Deliverables**:
- AI gameplay demo (video/presentation)
- Multiple AI variants
- Dynamic difficulty adjustment

---

## 🔁 ML Lifecycle

### Part 2a – Dataset Generation

- Self-play between AI agents
- Controlled randomness for diversity
- Logged via gameplay logging system
- Exported to **Parquet**
- Versioned with **DVC**

Dataset versions:
- v1: ~1k games
- v2: ~5k games

---

### Part 2b – ML Subsystem

Two ML models are trained:

1. **Policy Imitation Model**
   - Predicts best move given a game state

2. **Win Probability Model**
   - Predicts chance of winning from any state

### Tooling
- **MLFlow** for experiment tracking
- **FastAPI** for model serving
- **Dockerized deployment**

📄 **Deliverables**:
- Training notebooks/scripts
- MLFlow logs & screenshots
- Evaluation report
- API demo via UI

---

## 📈 AI & ML Monitoring

AI and ML performance is monitored using:
- TensorBoard or Weights & Biases

### Comparisons
- MCTS AI vs ML model vs Human
- Move quality
- Speed
- Decision patterns

📄 **Deliverables**:
- Monitoring dashboards
- Comparative analysis

---

## 💬 Chatbot (RAG-based)

The chatbot assists players with:

### Game Rules
- Retrieves structured rules from a knowledge base
- Step-by-step explanations

### Platform Support
- Navigation help
- Account & gameplay guidance

### Tech Stack
- Retrieval-Augmented Generation (RAG)
- LLM backend
- REST API
- Response caching

📄 **Deliverables**:
- Working chatbot demo
- Example conversations
- Data source explanation

---

## 🧱 Platform Features

### Core Functionality
- Game discovery & favourites
- Lobby & matchmaking
- Friends system
- Achievements system
- SSO authentication

### External Game Integration
- Anti-Corruption Layer (ACL)
- Event translation via RabbitMQ

---

## 🛠️ Tech Stack

**Backend**
- Spring Boot
- FastAPI (AI/ML services)
- PostgreSQL
- RabbitMQ

**Frontend**
- React

**Auth**
- Keycloak (SSO)

**AI & Data**
- Python
- MCTS
- MLFlow
- DVC
- TensorBoard / W&B

**DevOps**
- Docker
- GitLab CI/CD

---

## 🚀 Deployment & CI/CD

- All components are containerized
- GitLab pipelines with quality gates
- One-click deployment

---

## 📦 Repository Structure (High-Level)

/ai-player
/game-engine
/game-logging
/ml-pipeline
/chatbot
/platform-backend
/platform-frontend
/docs


---

## 📄 Documentation

- Game integration guide
- Platform architecture overview
- Prompt Log
- ML evaluation report

---

## 🏁 Final Notes

This project demonstrates:
- Full AI lifecycle integration
- Scalable software architecture
- Practical use of LLMs in software engineering
- Production-ready ML systems
