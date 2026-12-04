# 🤝 Day 8: Multi-Agent Supervisor Team – BrightPage AI Workforce

![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![LangGraph](https://img.shields.io/badge/LangGraph-Supervisor%20Pattern-purple.svg)
![Groq](https://img.shields.io/badge/LLM-Groq%20Cloud-orange.svg)
![ChromaDB](https://img.shields.io/badge/VectorDB-ChromaDB-green.svg)
![Pydantic](https://img.shields.io/badge/Validation-Pydantic%20v2-red.svg)
![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent-black.svg)
![Human in the Loop](https://img.shields.io/badge/Human--in--the--Loop-Enabled-brightgreen.svg)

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

    C -->|Customer Query / Order| D[Sales Agent]
    C -->|Marketing Request| E[Marketing Agent]
    C -->|Complete Approved Order| F[Owner Approval]
    C -->|Finished| Z([END])

    D --> B
    E --> B

    F --> G{Owner Decision}

    G -->|YES| H[Operations Agent]
    G -->|NO| I[Decline Agent]

    H --> B
    I --> B
```

### Architecture Components

**1. Supervisor**

- Receives and evaluates the user request.
- Checks completed agents and shared-state flags.
- Determines the next execution target.
- Prevents unnecessary LLM calls through deterministic routing.

**2. Sales Agent**

- Handles customer inquiries.
- Retrieves information from the FAQ knowledge base.
- Collects and validates order details.
- Calculates order totals.

**3. Marketing Agent**

- Generates promotional content.
- Creates Instagram and WhatsApp marketing drafts.
- Avoids inventing unapproved discounts or prices.

**4. Owner Approval**

- Pauses execution for human authorization.
- Captures the owner's approval or rejection.
- Controls access to sensitive operations.

**5. Operations Agent**

- Executes approved orders.
- Saves order information to CSV.
- Generates formatted invoices.

**6. Decline Agent**

- Handles rejected orders.
- Generates a polite rejection response.
- Prevents rejected orders from reaching order storage.

---

## 🔄 Multi-Agent Workflow

The system follows a dynamic execution workflow rather than a fixed sequence.

### Customer Support Workflow

```text
Customer Message
       |
       v
   Supervisor
       |
       v
   Sales Agent
       |
       v
 ChromaDB FAQ Search
       |
       v
 Generate Response
       |
       v
   Supervisor
       |
       v
      END
```

### Order Processing Workflow

```text
Customer Order
       |
       v
   Supervisor
       |
       v
   Sales Agent
       |
       v
 Validate Order Details
       |
       v
 Calculate Pricing
       |
       v
   Supervisor
       |
       v
 Owner Approval (interrupt)
       |
       v
   Owner Decision
       |
       +------------------+
       |                  |
      YES                 NO
       |                  |
       v                  v
 Operations Agent    Decline Agent
       |                  |
       v                  v
 Save CSV Order      Rejection Notice
       |                  |
       v                  |
 Generate Invoice         |
       |                  |
       +--------+---------+
                |
                v
            Supervisor
                |
                v
               END
```

### Marketing Workflow

```text
Owner: Marketing Request
          |
          v
      Supervisor
          |
          v
     Marketing Agent
          |
          v
  Generate Promotional Draft
          |
          v
      Supervisor
          |
          v
         END
```

---

## 🧠 Shared-State Contract

A major engineering principle implemented in this project is the **One Writer Per Key** rule.

Each shared-state field has one designated writer to prevent conflicting updates, accidental overwrites, and unclear data ownership.

| State Key | Writer | Readers | Purpose |
|---|---|---|---|
| `message` | app.py | Supervisor, Sales, Marketing | Original user input |
| `reply` | Active agent / Decline | app.py | Final response |
| `order` | Sales | Approval, Operations | Validated order information |
| `approved` | Owner Approval | Supervisor, Approval Router | Approval decision |
| `invoice` | Operations | app.py | Generated invoice |
| `post` | Marketing | Owner | Promotional content |
| `done` | Worker agents | Supervisor | Execution tracking |
| `next` | Supervisor | Routing Edge | Next execution target |

### Why One Writer Per Key?

- Prevents state conflicts.
- Improves execution predictability.
- Makes debugging easier.
- Maintains clear data ownership.
- Improves reliability in multi-agent workflows.

---

## 🤖 Agent Responsibilities

### 1. Sales Agent

The Sales Agent is responsible for customer interactions and order processing.

**Available Tools:**

- `get_price`
- `is_open`
- `search_faq`

**Responsibilities:**

- Answer customer questions.
- Retrieve product information.
- Identify customer order requirements.
- Validate structured order details.
- Calculate discounts and delivery charges.

**Pydantic Schemas:**

- `StationeryOrder`
- `OrderCheck`

The agent supports a catalogue of 10 stationery products.

### 2. Marketing Agent

The Marketing Agent generates promotional content for business owners.

**Responsibilities:**

- Generate Instagram promotional posts.
- Create WhatsApp marketing messages.
- Follow owner instructions.
- Keep promotional content concise (under 45 words).
- Avoid generating unapproved prices and discounts.

### 3. Operations Agent

The Operations Agent handles approved business transactions.

**Responsibilities:**

- Save approved orders to `data/orders.csv`.
- Generate formatted invoices.
- Maintain order records.

### 4. Decline Agent

The Decline Agent handles rejected order requests.

**Responsibilities:**

- Generate polite rejection messages.
- Prevent rejected orders from being saved.
- Ensure declined transactions do not trigger invoice generation.

---

## 🧭 Hybrid Supervisor Routing

The Supervisor combines **Deterministic Python Logic + LLM-Based Structured Routing**.

Instead of calling the LLM for every routing decision, the application checks predefined conditions first.

### Deterministic Routing Rules

| Condition | Routing Decision |
|---|---|
| `approved` exists in state | `FINISH` |
| Marketing is completed | `FINISH` |
| Sales completed without an order | `FINISH` |
| No deterministic condition matches | Invoke LLM Router |

### LLM-Based Routing

When deterministic rules are insufficient, the Supervisor invokes:

```python
decider = llm.with_structured_output(Decision)
```

The LLM returns a structured routing decision using the Pydantic `Decision` schema.

### Benefits

- Reduced unnecessary LLM calls.
- Lower token consumption.
- Faster execution.
- More predictable routing.
- Improved workflow control.

---

## 🙋 Human-in-the-Loop Approval

Human authorization is mandatory before sensitive business operations.

The project uses LangGraph's `interrupt()` functionality to pause execution and request owner approval.

### Approval Process

1. Sales Agent extracts and validates the order.
2. Supervisor identifies a complete order.
3. Execution reaches the `owner_approval` node.
4. `interrupt()` pauses the graph.
5. The owner reviews the order.
6. The owner responds with YES or NO.
7. Approved orders move to Operations.
8. Rejected orders move to Decline.

**Important:** Operations cannot execute an order without passing through the owner approval workflow.

This provides controlled automation instead of allowing an AI agent to independently execute sensitive transactions.

---

## 💰 Pricing Engine

The project implements deterministic pricing logic for stationery orders.

### Bulk Discount

A 10% discount applies when:

- Quantity is greater than or equal to 10, OR
- Subtotal is greater than ₹1,000.

### Delivery Charges

| Condition | Delivery Fee |
|---|---:|
| Store Pickup | ₹0 |
| Post-discount subtotal greater than ₹500 | ₹0 |
| Other delivery orders | ₹40 |

### Pricing Calculation

```text
Subtotal
   |
   v
Check Bulk Discount Eligibility
   |
   v
Apply 10% Discount if Eligible
   |
   v
Calculate Delivery Fee
   |
   v
Final Order Total
```

The pricing engine uses deterministic Python calculations rather than relying on the LLM for financial calculations.

---

## 📚 RAG Implementation – ChromaDB

The project integrates Retrieval-Augmented Generation (RAG) to provide accurate business-related responses.

### Implementation Details

- Vector Database: ChromaDB
- Storage Mode: Persistent
- Storage Location: `data/chroma`
- Knowledge Base: `BRIGHTPAGE_FAQS`
- FAQ Entries: 16

### RAG Workflow

```text
Customer Question
       |
       v
   Sales Agent
       |
       v
   search_faq()
       |
       v
    ChromaDB
       |
       v
 Retrieve Relevant FAQ
       |
       v
 Generate Contextual Answer
       |
       v
 Customer Response
```

Persistent ChromaDB storage allows the FAQ knowledge base to remain available across application restarts.

---

## 🛡️ Production Safety

The application implements several reliability and safety mechanisms.

### 1. Structured Logging

Uses Python's logging module to record execution details.

- Console logging.
- File logging.
- Execution tracking.
- Debugging support.

Log file:

```text
team.log
```

### 2. Thread-Isolated Checkpointing

Uses LangGraph's `InMemorySaver` for graph checkpointing.

This enables workflow state to be maintained during execution and supports resuming interrupted workflows using the appropriate thread configuration.

### 3. Recursion Protection

Uses:

```python
recursion_limit=15
```

This limits excessive graph execution and helps prevent uncontrolled routing loops.

### 4. Exception Handling

The application handles:

```python
GraphRecursionError
```

This allows the application to catch recursion-limit failures and report them cleanly.

### 5. Structured Validation

Pydantic v2 schemas validate structured order information before it proceeds through the workflow.

---

## 📁 Project Structure

```text
DAY8/
│
├── team.py
│   └── Supervisor and LangGraph workflow definition
│
├── agents.py
│   └── Sales, Marketing, Operations,
│       Owner Approval and Decline agents
│
├── tools.py
│   └── Catalogue, tools, ChromaDB,
│       pricing engine and CSV storage
│
├── app.py
│   └── Interactive CLI application
│
├── test_team.py
│   └── Automated workflow verification
│
├── requirements.txt
│   └── Project dependencies
│
├── .gitignore
│   └── Files excluded from Git
│
├── data/
│   ├── chroma/
│   │   └── Persistent vector database
│   │
│   └── orders.csv
│       └── Approved order records
│
└── team.log
    └── Application execution logs
```

**Note:** Runtime-generated files and directories may appear after the first execution.

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or above
- Groq API Key
- Git
- Code editor (VS Code recommended)

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### Step 2: Navigate to the Project

```bash
cd DAY8
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Activate it on macOS/Linux:

```bash
source .venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure Environment Variables

Create a `.env` file in the project root.

```env
GROQ_API_KEY=your_groq_api_key_here
```

Replace the placeholder with your actual Groq API key.

**Security Note:** Never upload `.env` files, API keys, or credentials to GitHub.

---

## ▶️ Execution

Run the interactive application:

```bash
python app.py
```

### Example 1: Customer FAQ

```text
User: What are your store timings?
```

Expected workflow:

```text
Supervisor → Sales → FINISH
```

### Example 2: Customer Order

```text
User: I'm Ravi, 2 spiral notebooks for home delivery on 24 Dec.
```

Expected workflow:

```text
Supervisor → Sales → Owner Approval
```

The application pauses and waits for the owner's decision.

### Example 3: Owner Approval

```text
Owner: YES
```

Expected result:

- Order saved to CSV.
- Invoice generated.
- Customer receives the appropriate response.

### Example 4: Owner Rejection

```text
Owner: NO
```

Expected result:

- Order rejected.
- Polite rejection notice generated.
- CSV remains unchanged.

### Example 5: Marketing Request

```text
Owner: Write a Diwali offer post for our spiral notebooks.
```

Expected workflow:

```text
Supervisor → Marketing → FINISH
```

The system generates a promotional draft without modifying order records.

---

## 🧪 Automated Testing

The project includes a five-part automated sign-off test suite.

Run:

```bash
python test_team.py
```

### Test Cases

| Test | Workflow | Expected Result |
|---|---|---|
| 1. FAQ Question | Supervisor → Sales → Finish | FAQ response generated |
| 2. Order + YES | Sales → Approval → Operations | Invoice generated and CSV updated |
| 3. Order + NO | Sales → Approval → Decline | CSV remains unchanged |
| 4. Owner Marketing | Supervisor → Marketing → Finish | Promotional draft generated |
| 5. Logging & Recursion | Logging + recursion-limit test | Log entries verified and recursion error handled |

### Expected Verification

- FAQ routing works correctly.
- Complete orders reach the approval node.
- Approved orders are persisted.
- Rejected orders do not modify CSV storage.
- Marketing requests reach the correct agent.
- Logging records Supervisor execution.
- Recursion-limit protection works.

---

## 🎓 Key Learnings

This project demonstrates practical implementation of advanced Agentic AI concepts.

| Concept | What I Learned |
|---|---|
| Multi-Agent Architecture | Dividing complex tasks among specialized agents |
| Supervisor Pattern | Centralized decision-making and agent coordination |
| LangGraph | Building stateful and conditional workflows |
| Shared-State Contract | Managing state ownership and preventing conflicting writes |
| Structured Output | Enforcing predictable LLM responses |
| Pydantic v2 | Validating structured business data |
| Human-in-the-Loop | Keeping humans in control of sensitive operations |
| RAG | Retrieving relevant information from a persistent knowledge base |
| ChromaDB | Implementing persistent vector storage |
| Deterministic Routing | Reducing unnecessary LLM calls |
| Production Logging | Tracking execution and debugging failures |
| Recursion Protection | Preventing uncontrolled graph execution |

---

## 🌟 Project Highlights

- Supervisor-orchestrated multi-agent workforce.
- Three specialized business agents.
- Hybrid deterministic and LLM-based routing.
- One-writer-per-key shared-state architecture.
- Mandatory human approval for order execution.
- Persistent ChromaDB-based RAG.
- Pydantic-based structured validation.
- Automated workflow testing.
- Logging and recursion safety mechanisms.

---

## 🔮 Future Enhancements

Potential improvements for future versions:

- Replace in-memory checkpointing with persistent production storage.
- Integrate a relational database for order management.
- Add authentication and role-based owner access.
- Introduce payment gateway integration.
- Build a web dashboard for monitoring agent execution.
- Add inventory tracking and stock availability.
- Implement retry policies and structured error recovery.
- Add observability and agent performance monitoring.

---

## 👨‍💻 Conclusion

Day 8 demonstrates how multiple specialized AI agents can work together under a centralized Supervisor to automate real-world business operations.

By combining LangGraph orchestration, deterministic routing, structured validation, persistent RAG, and Human-in-the-Loop approval, the project establishes a foundation for building reliable and controlled Agentic AI systems.

**From a single AI agent to an intelligent AI workforce — coordinated, validated, and human-controlled.**

---

⭐ If you find this project interesting, consider giving the repository a star!

**Built as part of the Agentic AI Learning Series – Day 8.**
