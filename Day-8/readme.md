# 🤝 Day 8: Multi-Agent Supervisor Team – BrightPage AI Workforce

**Building a production-oriented Multi-Agent AI Workforce using LangGraph, Groq Cloud, ChromaDB, and Pydantic.**

Day 8 focuses on scaling from single-agent workflows to a **Supervisor-Orchestrated Multi-Agent Architecture**.

This project implements an intelligent AI workforce for **BrightPage Stationery & Office Supplies**, where specialized AI agents collaborate to handle customer inquiries, process stationery orders, generate marketing content, and manage business operations with mandatory human approval.

The system uses a centralized Supervisor, isolated specialist agents, a strict shared-state contract, persistent RAG storage, and production safety mechanisms.

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Technology Stack](#-technology-stack)
4. [System Architecture](#-system-architecture)
5. [Multi-Agent Workflow](#-multi-agent-workflow)
6. [Shared-State Contract](#-shared-state-contract)
7. [Agent Responsibilities](#-agent-responsibilities)
8. [Hybrid Supervisor Routing](#-hybrid-supervisor-routing)
9. [Human-in-the-Loop Approval](#-human-in-the-loop-approval)
10. [Pricing Engine](#-pricing-engine)
11. [RAG Implementation](#-rag-implementation)
12. [Production Safety](#-production-safety)
13. [Project Structure](#-project-structure)
14. [Installation and Setup](#-installation-and-setup)
15. [Execution](#-execution)
16. [Automated Testing](#-automated-testing)
17. [Expected Outcomes](#-expected-outcomes)
18. [Key Learnings](#-key-learnings)

---

## 🚀 Project Overview

**BrightPage AI Workforce** is a multi-agent business automation system designed to streamline stationery store operations.

Instead of relying on a single AI agent for every task, the system distributes responsibilities among specialized agents coordinated by a Supervisor.

### Business Use Cases

- Customer Support: Answer frequently asked questions about products, pricing, and store availability.
- Order Management: Collect customer details, validate orders, and calculate pricing.
- Marketing Automation: Generate promotional content for Instagram and WhatsApp.
- Business Operations: Save approved orders and generate invoices.
- Owner Control: Require explicit human approval before executing sensitive business operations.

### Core Design Principle

**One Supervisor. Multiple Specialists. One Shared State. Controlled Execution.**

---

## 🎯 Objectives

- Implement a Supervisor-based Multi-Agent architecture using LangGraph.
- Create specialized Sales, Marketing, and Operations agents.
- Implement hybrid deterministic and LLM-based routing.
- Establish a strict one-writer-per-key shared-state contract.
- Integrate mandatory Human-in-the-Loop approval using `interrupt()`.
- Implement persistent Retrieval-Augmented Generation (RAG) using ChromaDB.
- Validate structured data using Pydantic v2.
- Implement structured logging and recursion protection.
- Verify workflows using automated test cases.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Core programming language |
| LangGraph | Multi-agent workflow orchestration |
| LangChain | Agent creation and tool integration |
| Groq Cloud | LLM inference |
| ChatGroq | LLM integration |
| openai/gpt-oss-20b | Language model |
| ChromaDB | Persistent vector database |
| Pydantic v2 | Structured data validation |
| Python-dotenv | Environment variable management |
| CSV | Order persistence |
| Logging | Application monitoring and debugging |

---

## 🏗️ System Architecture

The application follows a Supervisor-Orchestrated architecture.

The Supervisor acts as the central manager, deciding which specialist agent should execute based on the user's request and the current shared state.

### Architecture Diagram

```mermaid
flowchart TD
    A([START]) --> B[Supervisor]

    B --> C{Routing Decision}

    C -->|Customer
