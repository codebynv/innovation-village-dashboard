# Innovation Village  
### A Scalable AI-Driven Multi-Agent Automation Framework

---

## 🚀 Overview

Innovation Village is a modular AI-powered automation framework designed to modernize operational workflows using conversational intelligence and structured automation.

The system integrates AI agents, workflow automation (n8n), Google Sheets as a structured data layer, and real-time dashboard visualization to create a unified operational intelligence ecosystem.

Rather than building isolated applications, this project demonstrates a scalable, extensible multi-agent architecture engineered for clarity, automation, and future expansion.

---

## ❓ Why Innovation Village?

Traditional business operations rely heavily on manual spreadsheets, fragmented communication, and reactive decision-making.

Innovation Village reimagines operations using conversational AI and automation-first workflows, transforming static systems into intelligent, self-operating ecosystems.

---

## 🏗️ System Architecture

The framework follows a **Layered Intelligence Architecture**:

1. **User Interaction Layer**  
   Conversational chat interfaces and dashboard UI for natural input.

2. **AI Decision Engine**  
   OpenAI-powered agents interpret user intent and determine required actions.

3. **Automation Engine**  
   n8n workflows orchestrate structured execution logic.

4. **Data Layer**  
   Google Sheets serves as a structured operational database.

5. **Dashboard Visualization**  
   Lovable UI dashboards provide real-time analytics and insights.

This separation ensures modularity, maintainability, and scalability.

---

## 🏗️ High-Level Architecture

User Interface
↓
AI Decision Engine
↓
n8n Automation Layer
↓
Google Sheets (Data Layer)
↓
Lovable Dashboard


---

## 🤖 Multi-Agent Ecosystem

The current implementation includes multiple specialized AI agents:

### 🧠 Main Agent (Orchestrator)
- Delegates tasks to appropriate sub-agents  
- Manages overall workflow coordination  

### 📦 Stock Manager Agent
- Conversational inventory management  
- Add / update / delete stock records  
- Low-stock detection  
- Real-time data sync with dashboard  

### 📊 Project Manager Agent
- Conversational project updates  
- Status tracking & revenue monitoring  
- Client database handling  
- Automated email notifications  

### 📧 Gmail AI Reply Agent
- Auto-labels incoming emails  
- Drafts structured HTML responses  
- Uses AI-based intent classification  

### 🎨 UGC Image AI Agent
- Image analysis using Gemini  
- AI-generated image prompt engineering  
- Automated image generation workflow  
- Casual UGC-style rendering logic  

### 🧠 Sub Agent (Email Automation)
- Executes delegated workflow tasks  
- Handles automated structured email communication  

---

## 💡 Core Design Principles

### 1️⃣ Conversational-First Design
Users interact naturally using chat instead of manual spreadsheet manipulation.

### 2️⃣ Automation-Centric Execution
n8n workflows ensure structured CRUD operations and controlled data updates.

### 3️⃣ Modular Intelligence
Each agent operates independently yet integrates seamlessly.

### 4️⃣ Extensible Multi-Agent Vision
The architecture supports seamless addition of:
- Analytics Agent  
- Monitoring Agent  
- Reporting Agent  
- Predictive AI Modules  

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|------------|
| Automation Engine | n8n |
| AI Models | OpenAI (GPT-4o mini), Gemini |
| Data Storage | Google Sheets |
| Dashboard | Lovable |
| Email Integration | Gmail API |
| Image Generation | FLUX API |
| Memory Handling | n8n Memory Modules |

---
## ⚙️ Setup Instructions

### 1️⃣ Install n8n Locally

```bash
npm install n8n -g
n8n


Or use Docker.

2️⃣ Import Workflows

Open n8n

Import JSON files from /workflows

Reconnect credentials manually

3️⃣ Configure Credentials

OpenRouter API

Google Sheets OAuth

Gmail OAuth

Image API keys

4️⃣ Activate Workflows

## 🔄 Workflow Execution Flow
User Message
      ↓
AI Agent Interpretation
      ↓
Tool Selection
      ↓
Google Sheets / Gmail / Image API Execution
      ↓
Dashboard Update
      ↓
Operational Insight

## 📈 Impact

Reduced manual coordination

Real-time operational visibility

Automated communication workflows

Improved decision-making efficiency

Structured AI-driven automation

## 🚀 Future Roadmap

AI-based stock forecasting

Predictive project timeline estimation

Role-based access control

PostgreSQL migration

Advanced analytics agent

Monitoring & reporting agents

## 👥 Team

Vala Nirav
Co-Founder & AI Automation Architect

System architecture design

n8n workflow engineering

AI orchestration logic

Automation structuring

Shruti Soni
Co-Founder & AI Systems Developer

AI agent development

Prompt engineering

Dashboard integration

Image automation workflows

This system was co-architected and developed with equal contribution by both team members.

 ##📌 Current Status

🚧 Active Development
🧠 Multi-Agent Framework (Phase 1 Complete)

## 📂 Repository Structure
innovation-village/
│
├── workflows/        # n8n workflow JSON files
├── dashboard/        # Lovable frontend code
├── docs/             # Documentation (optional)
└── README.md

## 🌱 Vision

Innovation Village is not just a collection of workflows —
it is a unified AI-driven automation framework engineered for scalable operational intelligence.

The system demonstrates how conversational AI, structured automation, and real-time analytics can converge into a cohesive multi-agent ecosystem.

## Workflow reliability checklist

For each automation path, verify the hand-off between the conversational agent, n8n workflow, Google Sheets data layer, and dashboard:

1. Validate required input fields before triggering an automation.
2. Make the workflow outcome explicit for success, validation failure, and downstream service failure.
3. Avoid creating duplicate rows when a request is retried.
4. Keep the dashboard aligned with the latest persisted data rather than an optimistic, unconfirmed result.
5. Log enough context to trace a failed run without exposing API keys or private user data.

## Automation retry and failure handling

For workflows that call external services or update operational records, treat retries as a normal execution path:

- Validate the payload before invoking an agent or downstream workflow.
- Use a stable request identifier where a retry could otherwise create duplicate records or send duplicate messages.
- Separate transient service failures from invalid input so only retryable failures are retried.
- Record the workflow execution identifier and failed step for troubleshooting.
- Confirm the dashboard reflects persisted results after a workflow finishes; do not treat a successful trigger as proof that every downstream step completed.

Keep logs useful for debugging while excluding credentials and unnecessary personal data.

## Agent tool-contract review

For each agent-to-workflow integration, keep the tool boundary explicit:

- Define required fields, optional fields, and accepted value formats for every action.
- Reject unsupported operations before calling a downstream service.
- Return structured success and error results so the orchestrator can choose the next step reliably.
- Keep agent instructions separate from authorization checks; the workflow must enforce permissions itself.
- Test ambiguous requests and missing data to ensure the agent asks for clarification instead of guessing.

## Workflow observability notes

For each automation workflow, document its trigger, required inputs, expected output, and failure state. Keep execution status and error details visible so an operator can distinguish a completed run from a partially processed one.

## Operational dashboard data checks

For each dashboard metric, document its source record, aggregation rule, and refresh behavior. Compare displayed totals with the persisted workflow results, and make empty, delayed, or failed data retrieval states clear to the operator.

## Operational dashboard data checks

For each dashboard metric, document its source record, aggregation rule, and refresh behavior. Compare displayed totals with the persisted workflow results, and make empty, delayed, or failed data retrieval states clear to the operator.

## Workflow idempotency review

Identify workflow steps that may be retried after a timeout. Use stable identifiers or persisted execution state to prevent duplicate side effects, and verify that a retry returns the existing result instead of creating a second record.

## Agent handoff contract

A multi-agent workflow is easier to inspect when each handoff has a clear contract:

- State the requested task and the expected output shape.
- Pass only the context the receiving agent needs for that task.
- Identify which agent or workflow owns the next action.
- Return a structured outcome that distinguishes success, partial completion, and failure.
- Include a concise reason when a task cannot be completed.
- Keep the dashboard's displayed status aligned with the latest recorded workflow outcome.

## Workflow retry policy

Retries should recover transient failures without creating duplicate business actions:

- Identify which failure categories are safe to retry and which require human review.
- Use a bounded retry count and a clear delay strategy.
- Reuse a stable operation identifier when retrying the same request.
- Record each attempt and its outcome for workflow inspection.
- Stop retrying when the underlying input is invalid or authorization is missing.
- Surface the final outcome in the dashboard instead of leaving a task in a permanent loading state.

## Workflow observability checklist

Make workflow execution understandable without inspecting every internal step:

- Assign a trace or execution identifier to each run.
- Record start time, completion time, and the final outcome.
- Capture the step that failed and a concise error category.
- Distinguish a workflow waiting for input from one that is actively processing.
- Avoid logging secrets or unnecessary personal data in execution details.
- Provide enough context for an operator to locate the related run from the dashboard.


## Workflow Versioning and Auditability

Record a workflow definition version with each execution so historical runs remain explainable after a workflow changes. Capture the actor, timestamp, action, and relevant status transition in activity history. Keep audit records read-only to ordinary workflow users.


## Queue and Backpressure Handling

For asynchronous workflow steps, define queue limits and behavior when consumers fall behind. Expose pending, processing, completed, and failed counts, and make retry behavior bounded. Ensure that a stalled downstream step does not silently create an unbounded backlog.


## Permission-Aware Activity Feed

Apply the same access rules to activity history that protect the underlying workflow records. Do not expose private task names, comments, or user details in dashboard feeds to people who cannot view the source item. Test the feed with multiple roles and verify both visible entries and aggregate counts.


## Workflow Retry Idempotency

Design retryable workflow actions so repeating the same request does not create duplicate records or side effects. Use a stable operation identifier, check whether the action has already completed, and preserve the original result for safe retries. Test both a timeout after success and a retry after a genuine failure.


## Workflow Cancellation Semantics

Treat cancellation as an explicit workflow outcome rather than silently deleting an in-progress run. Record who requested cancellation, the reason, and the final state; prevent new steps from starting after cancellation is accepted. Handle already-running steps safely and make partial completion visible in the dashboard.


## Event Schema Versioning

Give workflow events an explicit schema version so consumers can interpret payloads safely as fields evolve. Keep changes backward-compatible where possible, define migration behavior for breaking changes, and monitor consumers that still use older versions. Include representative old and new payloads in compatibility tests.


## Stale Workflow Status Detection

Identify workflow runs whose status has not changed within an expected interval. Distinguish a legitimately long-running step from a stalled run using step-level activity and heartbeat information. Surface the last update time and provide a clear investigation path instead of silently marking the workflow as failed.


## Dashboard Filter Persistence

Keep filter state predictable when users navigate between dashboard views or refresh the page. Persist only appropriate filter values, provide a clear reset action, and ensure the displayed counts and records use the same filter criteria. Test combinations of date, status, and owner filters for consistent results.


## Workflow Run Comparison

Allow operators to compare two workflow runs using the same workflow definition and a consistent set of step metrics. Highlight differences in duration, outcome, and retry count without hiding missing or skipped steps. Include run identifiers and timestamps so comparisons can be traced back to their source.


## Workflow Run Retention Policy

Define how long workflow run details, logs, and summaries remain available for operational review. Keep retention rules consistent with audit and troubleshooting needs, and distinguish archived history from active runs in dashboard queries. Ensure cleanup jobs are bounded, observable, and do not remove records that are still referenced by an investigation.
