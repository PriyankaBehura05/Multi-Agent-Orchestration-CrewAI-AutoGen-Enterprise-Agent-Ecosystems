#  Multi-Agent Systems with CrewAI & AutoGen

##  Project Overview

This project demonstrates how to design and build **enterprise-grade multi-agent AI systems** using modern frameworks like **CrewAI** and **AutoGen**.

Instead of relying on a single AI agent, this system uses **collaborative AI agents** to simulate real-world enterprise workflows such as:

* Business analysis
* Architecture design
* Development planning
* QA and testing
* Project management

---

##  Objective

To build a **scalable, collaborative multi-agent ecosystem** capable of automating complex workflows across software development and enterprise operations.

---

## Key Concepts Covered

* Single Agent vs Multi-Agent Systems
* Agent Orchestration
* Agent Collaboration
* Agent Communication
* Agent Memory Sharing
* Agent Governance
* Enterprise AI Workflows

---

##  Architecture

### 🔹 Single Agent System

```
User → Agent → Response
```

### 🔹 Multi-Agent System

```
User
 ↓
Manager Agent
 ↓
Research Agent
 ↓
Business Analyst Agent
 ↓
Architect Agent
 ↓
Developer Agent
 ↓
QA Agent
 ↓
Final Output
```

---

## Project Structure

```
day13-multi-agent-systems/
│
├── multi_agent_architecture.md
├── crewai_basics.py
├── autogen_basics.py
├── software_team.py
├── shared_memory.py
├── agent_communication.py
├── project_planning_crew.py
├── multi_agent_evaluator.py
├── blackroth_ai_crew.py
│
├── docs/
│   ├── agent_governance.md
│   └── evaluation_report.md
│
├── memory/
├── communication/
├── logs/
└── README.md
```

---

## ⚙️ Installation

###  Clone Repository

```bash
git clone https://github.com/your-username/multi-agent-systems.git
cd multi-agent-systems
```

### Install Dependencies

```bash
pip install crewai
pip install pyautogen
pip install langchain-groq
```

---

## Environment Setup

Set your API key:

```bash
export GROQ_API_KEY="your_api_key_here"
```

---

## Tasks Implemented

---

### Task 1: Multi-Agent Architecture Research

* File: `multi_agent_architecture.md`
* Covers:

  * Single vs Multi-Agent Systems
  * Orchestration & Collaboration
  * Communication Models
  * Governance & Memory

---

### Task 2: CrewAI Basics

* File: `crewai_basics.py`

#### Agents:

* Research Agent
* Writer Agent

#### Workflow:

```
Research Agent → Writer Agent
```

#### Output:

* AI Industry Report

---

### Task 3: AutoGen Fundamentals

* File: `autogen_basics.py`

#### Agents:

* User Proxy
* Assistant
* Reviewer

#### Workflow:

```
User → Assistant → Reviewer → Final Output
```

#### Output:

* Software Requirement Specification

---

### Task 4: Software Development Agent Team

* File: `software_team.py`

#### Agents:

* Business Analyst
* Architect
* Developer
* QA Engineer

#### Output:

* Complete SDLC Package

---

### Task 5: Shared Memory System

* File: `shared_memory.py`

#### Features:

* Central knowledge store
* Multi-agent access
* Persistent state sharing

Example:

```json
{
  "project": "Ride Booking App",
  "technology": "Python Django",
  "database": "PostgreSQL"
}
```

---

### Task 6: Agent Communication Framework

* File: `agent_communication.py`

#### Features:

* Message Bus
* Agent-to-Agent messaging
* Task routing
* Event logging

---

### Task 7: Enterprise Project Planning Crew

* File: `project_planning_crew.py`

#### Agents:

* Product Owner
* Business Analyst
* Architect
* Project Manager

#### Output:

* Requirements
* Roadmap
* Sprint Plan

---

### Task 8: Multi-Agent Evaluation Framework

* File: `multi_agent_evaluator.py`

#### Metrics:

* Agent Accuracy
* Communication Efficiency
* Task Completion Rate
* Hallucination Rate
* Collaboration Score
* Latency

#### Output:

* `evaluation_report.md`

---

### Task 9: Agent Governance

* File: `docs/agent_governance.md`

#### Covers:

* Access Control
* Data Privacy
* Audit Logging
* Compliance
* Cost Control

---

###  Task 10: BlackRoth AI Crew

* File: `blackroth_ai_crew.py`

#### Agents:

* HR Agent
* Payroll Agent
* Customer Support Agent
* Project Manager Agent
* Technical Documentation Agent
* Analytics Agent

#### Workflow:

```
User Request
     ↓
Agent Selection
     ↓
Specialized Agent
     ↓
Validation Agent
     ↓
Final Response
```

---

##  Bonus: Full SDLC Autonomous AI Team

Includes:

* Product Owner
* Business Analyst
* UX Designer
* Architect
* Backend Developer
* Frontend Developer
* QA Engineer
* DevOps Engineer
* Project Manager

### Output:

* PRD
* User Stories
* Wireframes
* Database Design
* API Design
* Sprint Plan
* Deployment Plan
* Testing Plan

---

## Key Learnings

* Multi-agent systems scale better than single-agent systems
* Collaboration improves output quality
* Shared memory enables context awareness
* Communication frameworks are critical
* Governance ensures safe enterprise deployment

---

##  Evaluation Criteria

| Criteria      | Description           |
| ------------- | --------------------- |
| Orchestration | Agent coordination    |
| Communication | Message flow design   |
| Memory        | Shared state handling |
| Governance    | Security & compliance |
| Scalability   | System extensibility  |

---

---


---

---

## 👨‍💻 Author
Priyanka Behura
