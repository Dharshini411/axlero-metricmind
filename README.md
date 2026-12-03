## MetricMind: Agentic Semantic BI Engine

Governed Conversational Business Intelligence powered by Semantic Layers and Agentic AI

## OVERVIEW

Giving a Large Language Model (LLM) direct access to raw data warehouse tables for "Text-to-SQL" often leads to hallucinated table joins, inconsistent business logic, and conflicting revenue metrics across teams.

MetricMind solves this by decoupling metric definitions from the AI agent. Instead of writing raw SQL against warehouse tables, the AI agent interacts strictly with a Semantic Layer, translating natural-language business questions into governed semantic API calls and dynamic visualizations.

## BUSINESS PROBLEM & SOLUTION

- The Problem : Traditional Text-to-SQL bots produce inconsistent KPI numbers (e.g., Finance and Sales getting different quarterly margin calculations) and risk running expensive, unbounded queries on the data warehouse.
- The Solution : MetricMind enforces a single source of truth. Business metrics (Revenue, Margin, Churn) and dimensions (Time, Geography) are mathematically defined in code inside the Semantic Layer. When an executive asks "Why did our European margins drop last quarter?", the agent fetches governed metric definitions, executes multi-step root-cause breakdowns (e.g., comparing shipping vs. material costs), and renders transparent charts alongside the underlying API/query payload.

## SYSTEM ARCHITECTURE

[ Executive / Analyst ]
         │  Natural Language Query ("Why did European margins drop last quarter?")
         ▼
[ Conversational BI UI (Next.js + ECharts) ]
         │
         ▼
[ Agentic Orchestrator (LangChain / LLM) ]
         │  Translates intent into structured semantic JSON payloads (No raw SQL)
         ▼
[ Semantic Layer (Cube.dev / dbt Metrics) ]
         │  Applies governed formulas, dimensions, and query cost limits
         ▼
[ Cloud Data Warehouse (Snowflake / SQL) ]

## KEY FEATURES

- Zero SQL Hallucinations : The LLM queries governed semantic schemas rather than raw tables, guaranteeing identical numerical results for identical business questions.
- Multi-Step Root-Cause Reasoning : Automatically triggers secondary breakdowns (e.g., drilling into cost components when a margin drop is detected).
- Dynamic Chart Rendering : Parses structured JSON responses to render time-series line charts, categorical bar charts, and KPI cards dynamically.
- Full Query Transparency : Includes "View SQL / View API Call" inspection controls so analysts and finance teams can verify how every number was retrieved.
- Query Cost Governance : Enforces strict query limits to prevent unbounded exploratory queries on the underlying warehouse.

## TECH STACK

- Semantic Modeling & Warehouse : Cube.dev / dbt Semantic Layer, Snowflake / SQL
- Agentic Orchestration : Python, FastAPI, LangChain, LLM Orchestration
- Frontend & Visualization : Next.js, Tremor / ECharts
- Collaboration & DevOps : Git, GitHub (Branching, Pull Requests, Code Integration)

## MY ROLE & CONTRIBUTIONS (Team Lead)

Led a six-member cross-functional team from architecture planning through integration and final delivery:

- Managed GitHub repositories, branching workflows, pull requests, and code merging across all contributors.
- Coordinated integration between the semantic layer schema, backend orchestration logic, and frontend visualization components.
- Led end-to-end integration testing and authored the technical documentation and final project report.
  
## HOW TO RUN LOCALLY 

1. Clone the repository:
        git clone https://github.com/Dharshini411/axlero-metricmind.git
        cd axlero-metricmind
2. Configure environment variables:
        Create a .env file with your warehouse credentials, semantic layer endpoint, and LLM API key.
3. Start the Semantic Layer & Backend API:
        pip install -r requirements.txt
        uvicorn app.main:app --reload
4. Launch the Frontend Interface:
        cd frontend
        npm install
        npm run dev
