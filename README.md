# 💰 AI Expense Approval Agent

An AI-powered Expense Approval System developed using **Python, LangGraph, Ollama, and LangSmith**. This project demonstrates how AI agents can analyze employee expense requests, automate approval decisions, and involve humans when manual authorization is required.

The system combines AI-based expense analysis with conditional workflow orchestration and Human-in-the-Loop (HITL) functionality to create an intelligent expense approval process.

## 🚀 Project Overview

Traditional expense approval processes often require manual verification and decision-making. This project introduces an AI-powered workflow that analyzes expense details and determines the next approval step based on the expense amount.

The AI agent evaluates the employee's expense description and amount, while LangGraph manages the workflow and routes requests to the appropriate approval stage.

## ✨ Key Features

- **AI Expense Analysis:** Uses Llama 3.2 to analyze employee expense descriptions and amounts.
- **Automatic Approval:** Expenses of ₹500 or below are automatically approved.
- **Human-in-the-Loop:** Expenses above ₹500 require manual human approval.
- **Approval and Rejection:** Allows humans to approve or reject expense requests.
- **Conditional Workflow:** Routes requests based on predefined conditions using LangGraph.
- **State Management:** Maintains workflow information throughout execution.
- **Checkpointing:** Uses InMemorySaver to maintain workflow state during interruptions.
- **Execution Monitoring:** Integrates LangSmith for execution tracing and monitoring.
- **Unique Thread Management:** Generates a unique thread ID for each expense request.

## 🛠️ Technologies Used

- Python
- LangGraph
- LangChain
- Ollama
- Llama 3.2 (3B)
- LangSmith
- TypedDict
- InMemorySaver

## 🏗️ System Architecture

The application follows a graph-based workflow where each node performs a specific task.

1. **Input Collection:** Collects employee name, expense description, and amount.
2. **AI Analysis Node:** Uses the LLM to analyze the submitted expense.
3. **Amount Validation:** Checks whether the expense is within the automatic approval limit.
4. **Human Approval Node:** Requests manual approval for expenses above ₹500.
5. **Approval Node:** Updates the expense status as approved.
6. **Rejection Node:** Updates the expense status as rejected.
7. **LangSmith Monitoring:** Tracks the workflow execution.

## 🔄 Workflow

```text
              START
                |
                v
       Enter Expense Details
                |
                v
        AI Expense Analysis
                |
                v
       Check Expense Amount
                |
          +-----+-----+
          |           |
       <= ₹500      > ₹500
          |           |
          v           v
     Auto Approve  Human Approval
          |           |
          |       +---+---+
          |       |       |
          |    Approved Rejected
          |       |       |
          v       v       v
        APPROVED       REJECTED
                |
                v
               END
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/AI-Expense-Approval-Agent.git
cd AI-Expense-Approval-Agent
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Required Python Libraries

```bash
pip install langgraph langchain-ollama langchain
```

### 4. Install Ollama

Download Ollama from:

https://ollama.com/

Pull the required Llama model:

```bash
ollama pull llama3.2:3b
```

Start the Ollama service:

```bash
ollama serve
```

### 5. Configure LangSmith

Create a LangSmith account:

https://smith.langchain.com/

Generate an API key and configure the following environment variables:

```env
LANGSMITH_API_KEY=your_api_key
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=your_project_name
LANGSMITH_AGENT_ID=your_agent_id
LANGSMITH_AGENT_ENVIRONMENT=development
```

**Important:** Keep your API key private. Never upload credentials to GitHub.

### 6. Run the Application

```bash
python expense_approval.py
```

## 💻 Sample Execution

### Example 1: Automatic Approval

```text
===== EXPENSE APPROVAL SYSTEM =====

Enter employee name: Komal
Enter expense description: Office stationery
Enter expense amount: 450

Executing Expense Approval Agent...

AI ANALYSIS:
The expense is for office stationery and appears reasonable.

Expense approved!

===== FINAL RESULT =====

Employee: Komal
Expense Amount: 450
Status: Expense approved successfully
```

### Example 2: Human Approval Required

```text
===== EXPENSE APPROVAL SYSTEM =====

Enter employee name: Komal
Enter expense description: Business travel expenses
Enter expense amount: 2500

Executing Expense Approval Agent...

===== HUMAN APPROVAL REQUIRED =====

Enter approved or rejected: approved

Expense approved!

===== FINAL RESULT =====

Employee: Komal
Expense Amount: 2500
Status: Expense approved successfully
```

*Note: Sample execution outputs are illustrative.*

## 📊 LangSmith Monitoring

LangSmith is integrated to observe and monitor the agent's execution.

It helps track:

- LLM calls and responses.
- Workflow execution traces.
- Node execution and transitions.
- Agent run metadata.
- Model execution details.
- Debugging and performance analysis.

## 🎯 Key Learning Outcomes

Through this project, I explored:

- Building AI agents using LangGraph.
- Understanding graph-based workflow orchestration.
- Integrating locally hosted LLMs using Ollama.
- Implementing Human-in-the-Loop approval mechanisms.
- Working with conditional edges and routing.
- Managing agent state using TypedDict.
- Handling workflow interruptions and resumptions.
- Implementing checkpointing for workflow persistence.
- Integrating LangSmith for AI agent monitoring and debugging.

## 🔮 Future Enhancements

- Integrate a database to store expense records.
- Develop a web-based expense submission interface using FastAPI.
- Add employee authentication and role-based access.
- Generate automated expense reports.
- Introduce configurable approval limits.
- Add expense policy validation and fraud detection.
- Implement email notifications for approval requests.
- Replace in-memory checkpointing with persistent storage.

## 👩‍💻 Author

**Komal Suresh**

BE Computer Science and Engineering

Interested in AI Agents, Generative AI, Python, and Intelligent Automation.

---

⭐ If you find this project useful, consider giving it a star!
