# IntelliSupply AI
### Agentic Inventory Decision Intelligence Platform

> An AI system that helps supply chain planners understand disruptions, simulate thousands of possible futures, compare intervention strategies, and automatically execute inventory decisions within configurable business policies.

![Python](https://img.shields.io/badge/Python-3.12+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic%20Workflows-orange)
![LLM](https://img.shields.io/badge/LLM-OpenAI%20%7C%20Anthropic%20%7C%20Groq-purple)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## Overview

Traditional inventory systems can forecast demand, but they rarely answer what-if scenarios like:

- *What happens if supplier deliveries are delayed by 3 days?*
- *What will happen if I start a promotion in the next month?*
- *What happens to demand and inventory if an epidemic hits my city?*
- *What is the probability of a stockout under 50% demand increase?*

IntelliSupply was built to solve these problems.

Instead of functioning as a chatbot, IntelliSupply is an **agentic decision intelligence system** that combines LLM reasoning with deterministic simulation engines, machine learning models, optimization logic, and policy-based execution.

The LLM is responsible for understanding business intent and orchestrating workflows.

All quantitative predictions come from deterministic simulation and machine learning models rather than the language model itself.

This architecture prevents hallucinated inventory decisions while still providing natural language interaction.

---

# Why Agentic AI?

Most inventory assistants stop after answering questions.

IntelliSupply goes further.

It reasons about the user's request, decides which analytical pipeline should execute, runs simulations, compares intervention strategies, validates automation policies, and can automatically execute approved actions.

The system therefore behaves like an operations analyst instead of a retrieval chatbot.

---

# Key Features

## Scenario Understanding

Convert natural language requests into structured operational constraints.

Example:

> "Demand for laptops in Bangalore is expected to increase by 30% next week."

↓

```json
{
  "product": "Laptop",
  "location": "Bangalore",
  "demand_change": "+30%",
  "time_window": "7 days"
}
```

---

## Demand Reforecasting

Retrains inventory expectations whenever business assumptions change.

Instead of relying on historical forecasts, the forecasting model generates updated demand estimates based on the current scenario.

---

## Monte Carlo Simulation

Generates thousands of possible inventory futures by varying:

- demand
- replenishment delays
- supplier uncertainty
- operational variability

This estimates the probability distribution of future outcomes rather than a single prediction.

---

## Discrete Event Simulation (DES)

Models inventory movement through time.

The simulation captures:

- incoming replenishments
- outgoing customer demand
- stock depletion
- inventory transfers
- reorder events

This produces realistic operational behaviour instead of static forecasts.

---

## Decision Optimization

The agent evaluates multiple interventions including:

- Same-city hub transfers
- Replenishment acceleration
- No intervention
- Policy-based automation

Each option is simulated independently before recommending the best action.

---

## Automated Execution

If an action satisfies configured business policies, the system can automatically:

- create shipment requests
- assign couriers
- schedule inventory transfers
- generate audit logs

High-risk actions remain protected through Role-Based Access Control (RBAC).

---

## Explainable AI

The language model never invents inventory numbers.

Instead:

- simulations generate numerical outcomes
- ML models produce predictions
- the LLM explains the results in natural language

This separation significantly reduces hallucinations.

---

# Architecture

```text
                    User
                      │
                      ▼
          Scenario Understanding Agent
                      │
                      ▼
             Structured Scenario
                      │
                      ▼
           Demand Reforecasting
                      │
                      ▼
       Monte Carlo World Generator
                      │
                      ▼
      Discrete Event Simulation (DES)
                      │
                      ▼
         Outcome Discovery Engine
                      │
                      ▼
      Decision Optimization Engine
                      │
                      ▼
      Policy Validation & RBAC Check
                      │
            ┌─────────┴─────────┐
            │                   │
            ▼                   ▼
     Auto Execute         Human Approval
            │                   │
            └─────────┬─────────┘
                      ▼
             Natural Language Report
```

---

# Core Design Principles

### LLMs should reason, not calculate.

Inventory forecasts, probabilities and recommendations should come from deterministic simulation and machine learning models—not from token prediction.

---

### Every recommendation must be traceable.

Every suggested action can be traced back to:

- forecast outputs
- simulation results
- optimization logic
- automation policies

---

### Simulate before acting.

Instead of recommending actions immediately, every intervention is simulated first so planners can compare outcomes before execution.

---

### Production-first architecture.

The system was designed around modular pipelines, explicit workflow state, deterministic components and independently testable stages rather than a single monolithic prompt.

# Agent Workflow

Unlike traditional RAG systems, IntelliSupply follows a deterministic multi-stage workflow where every stage has a single responsibility.

```mermaid
flowchart TD

A[User Scenario]

A --> B[Stage 1<br/>Scenario Understanding]

B --> C[Stage 2<br/>Demand Reforecasting]

C --> D[Stage 3<br/>Monte Carlo World Generation]

D --> E[Stage 4<br/>Outcome Probability Simulation]

E --> F[Stage 5<br/>Discrete Event Simulation]

F --> G[Stage 6<br/>Outcome Discovery]

G --> H[Stage 7<br/>Decision Optimization]

H --> I[Stage 8<br/>Policy Validation]

I --> J{RBAC Approval?}

J -->|Approved| K[Stage 9<br/>Automatic Execution]

J -->|Denied| L[Recommendation Report]

K --> M[Shipment Created]

L --> M
```

---

# Workflow Stages

## Stage 1 — Scenario Understanding

The workflow begins with an LLM interpreting the user's request.

Example:

> Demand for Product A is expected to increase by 30% next week.

The model extracts structured constraints instead of immediately generating recommendations.

Example output:

- affected products
- warehouse
- expected demand change
- duration
- assumptions
- business constraints

These structured constraints become the input for every downstream stage.

---

## Stage 2 — Demand Reforecasting

If the scenario modifies demand assumptions, the forecasting model generates a new demand forecast.

The LLM never estimates demand itself.

Instead, forecasting is delegated to trained machine learning models.

---

## Stage 3 — Monte Carlo World Generation

Inventory systems operate under uncertainty.

Instead of assuming a single future, IntelliSupply generates thousands of possible worlds by sampling:

- customer demand
- replenishment delays
- supplier uncertainty
- lead time variation

Each simulation represents one realistic future.

---

## Stage 4 — Outcome Probability Simulation

The generated worlds are analysed to estimate probabilities for events such as:

- stockouts
- delayed replenishment
- inventory exhaustion
- overstock
- service level degradation

Rather than producing one answer, the system estimates likelihoods.

---

## Stage 5 — Discrete Event Simulation

The DES engine simulates inventory movement over time.

Events include:

- customer orders
- replenishments
- warehouse transfers
- inventory depletion
- reorder triggers

This creates a realistic operational timeline rather than static calculations.

---

## Stage 6 — Outcome Discovery

Simulation outputs are converted into actionable insights.

Examples:

- Expected stockout date
- Probability of stockout
- Inventory utilization
- Service level impact
- Financial impact

These become the basis for optimization.

---

## Stage 7 — Decision Optimization

Instead of recommending a single action, IntelliSupply evaluates multiple intervention strategies independently.

Examples include:

- No action
- Same-city inventory transfer
- Early replenishment
- Transfer from alternate warehouse

Each option is simulated before comparison.

The agent recommends the strategy with the best operational outcome.

---

## Stage 8 — Policy Validation

Before execution, recommendations are checked against configurable business policies.

Examples:

- Minimum inventory thresholds
- Warehouse permissions
- Product restrictions
- Transfer limits

Only policy-compliant actions proceed.

---

## Stage 9 — Automatic Execution

If approval rules are satisfied, the system automatically:

- creates shipment requests
- schedules transfers
- assigns couriers
- records audit logs

Otherwise, recommendations are presented for human approval.

---

# Workflow State

The platform uses explicit workflow state rather than relying on the LLM's context window.

Each stage reads from and writes to shared state.

State includes:

- User scenario
- Forecast outputs
- Simulation parameters
- Monte Carlo results
- DES outputs
- Candidate actions
- Policy decisions
- Execution status

Because state is persisted across the workflow, failed stages can retry without restarting the entire pipeline.

---

# Tool Calling

The LLM acts purely as an orchestrator.

Specialized tools perform domain-specific work.

| Tool | Responsibility |
|-------|----------------|
| Forecasting Model | Predict updated demand |
| Monte Carlo Engine | Generate future inventory worlds |
| DES Simulator | Simulate warehouse operations |
| Optimization Engine | Compare interventions |
| Pandas | Operational inventory data |
| Route Assignment Model | Recommend shipment routing |
| Shipment API | Execute approved transfers |

The LLM decides **which tool to invoke** but never replaces deterministic computation.

---

# Why Separate Simulation From The LLM?

A common issue with LLM-based business assistants is hallucinated numerical outputs.

IntelliSupply avoids this by separating responsibilities.

| Component | Responsibility |
|------------|---------------|
| LLM | Understand, reason, orchestrate, explain |
| ML Models | Forecast demand |
| Monte Carlo | Model uncertainty |
| DES | Simulate operations |
| Optimization Engine | Compare actions |
| Policy Engine | Decide execution |
| APIs | Execute business actions |

This architecture ensures every recommendation is reproducible and grounded in deterministic computation.

---

# Design Decisions

## Explainability First

Every recommendation can be traced back to:

- simulation outputs
- forecasting results
- optimization scores
- execution policies

rather than opaque LLM reasoning.

---

## Modular Pipelines

Each stage is independently replaceable.

For example:

- Forecasting models can be upgraded without modifying orchestration.
- New optimization algorithms can be introduced without changing simulation.
- Additional execution tools can be plugged into the workflow.

---

## Production-Oriented

The workflow was designed around:

- deterministic execution
- retryable stages
- explicit workflow state
- modular tools
- auditability
- explainable decision making

instead of a single prompt-driven pipeline.

# Tech Stack

## AI & Agent Orchestration

- LangGraph
- LangChain
- Groq API
- Structured Outputs

---

## Machine Learning

- XGBoost
- LightGBM
- Scikit-learn

---

## Simulation

- Monte Carlo Simulation
- Discrete Event Simulation (DES)

---

## Backend

- FastAPI
- PostgreSQL
- SQLAlchemy
- Pydantic

---

## Infrastructure

- Docker
- Git
- Python
# Installation

Clone the repository

```bash
git clone https://github.com/aarushigupta22/Intellisupply.git

cd Intellisupply/Inventory_intelligence_agent
```

---

Create a virtual environment

```bash
python -m venv .venv
```

Activate

Linux / macOS

```bash
source .venv/bin/activate
```

Windows

```bash
.venv\Scripts\activate
```

---

Install dependencies

```bash
pip install -r requirements.txt
```

---

Configure environment variables

Create a `.env` file.

Example

```en

GROQ_API_KEY=

DATABASE_URL=

MODEL_PATH=models/

LOG_LEVEL=INFO
```

---

# Running the Application

Start the FastAPI server

```bash
uvicorn app.main:app --reload
```

or

```bash
python main.py
```

depending on your project structure.

---

Open

```
http://localhost:8000/docs
```

to access the Swagger UI.

# Engineering Decisions

This project was built around a simple principle:

> **LLMs should make decisions—not numerical predictions.**

Instead of relying on the language model to estimate inventory outcomes, the system separates responsibilities across specialized components.

| Component | Responsibility |
|-----------|----------------|
| LLM | Understand user intent, orchestrate workflow, explain results |
| Forecasting Model | Predict future demand |
| Monte Carlo Engine | Generate thousands of possible inventory futures |
| DES Engine | Simulate warehouse operations over time |
| Decision Engine | Compare intervention strategies |
| Policy Engine | Validate whether actions can be executed |
| Backend Services | Execute approved business actions |

This separation ensures recommendations remain explainable, reproducible, and grounded in deterministic computation.

---

# Design Principles

## Separation of Reasoning and Computation

The language model never predicts:

- demand
- stock levels
- probabilities
- inventory transfers

Instead, these values are generated by deterministic models and simulation engines.

The LLM is only responsible for:

- understanding intent
- orchestrating the workflow
- generating natural language explanations

---

## Explicit Workflow State

Every stage operates on shared workflow state instead of relying solely on the LLM context window.

The state stores:

- parsed scenario
- forecast outputs
- simulation parameters
- candidate interventions
- optimization scores
- execution status

This enables retries, debugging, and deterministic execution.

---

## Simulation Before Recommendation

Rather than immediately recommending an action, the system evaluates multiple strategies independently.

For example:

- no intervention
- inventory transfer
- expedited replenishment

Each option is simulated before comparison.

Only then is the optimal strategy recommended.

---

## Policy-Governed Automation

Operational actions should not execute simply because an LLM recommends them.

Every recommendation passes through configurable business policies such as:

- inventory thresholds
- warehouse permissions
- transfer limits
- approval rules

Only policy-compliant actions are eligible for automatic execution.

---

## Modular Architecture

Every major component is independently replaceable.

Examples:

- Replace the forecasting model without changing orchestration.
- Add a new optimization algorithm without modifying simulations.
- Introduce additional execution tools without redesigning the workflow.

This keeps the system maintainable as requirements evolve.

---

# Challenges

## Balancing Explainability and Automation

One of the biggest challenges was ensuring that recommendations remained trustworthy.

Instead of allowing the LLM to generate operational decisions directly, every recommendation is backed by:

- forecasting outputs
- simulation results
- optimization logic

This makes the decision process transparent and easier to validate.

---

## Handling Uncertainty

Inventory planning is inherently probabilistic.

Instead of assuming a single future, the platform evaluates thousands of simulated futures using Monte Carlo simulation, providing planners with probability-based recommendations rather than deterministic guesses.

---

## Keeping the Workflow Extensible

The workflow was designed as a sequence of independent stages rather than a monolithic pipeline.

This allows individual components to evolve without affecting the overall architecture.

---

# Future Improvements

Planned enhancements include:

- Multi-agent collaboration for specialized planning tasks
- Human-in-the-loop approval workflows
- Streaming execution updates
- Long-term planner memory
- Real-time ERP and WMS integrations
- Reinforcement learning for policy optimization
- Multi-warehouse optimization
- Cost-aware decision planning
- Evaluation dashboards for simulation accuracy
- Production monitoring and observability

---

# Acknowledgements

This project was developed as part of my capstone work during my internship at **Relanto Global**.

It combines concepts from:

- Agentic AI
- Supply Chain Optimization
- Simulation Modeling
- Machine Learning
- Large Language Models

and reflects my interest in building AI systems that assist with operational decision-making rather than simply generating text.

---

# Repository Note

> **Note**
>
> This repository was originally developed during my internship using an organization-managed GitHub account (`aarushigupta-relanto`). As this project was completed as my internship capstone project and I have permission to showcase it as part of my personal portfolio, I mirrored the repository to my personal GitHub account after the internship.
>
> The original commit history is preserved and reflects my development work. The **Inventory Intelligence Agent** (`Inventory_intelligence_agent/`) was designed and implemented by me, including the agent workflow, orchestration, simulation pipeline, decision engine, backend implementation, and supporting integrations.
>
> This mirror exists solely to make the project publicly accessible through my personal GitHub profile while retaining the original development history.

---

# License

This project is licensed under the MIT License.

See the `LICENSE` file for details.
