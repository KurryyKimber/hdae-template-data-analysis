# Human-Directed Agentic Engineering (HDAE) — Data Analytics

A reusable project template for applying Human-Directed Agentic Engineering (HDAE) to data analytics projects.

HDAE provides a structured approach to working with AI agents on data extraction, preparation, transformation, analysis and reporting while keeping the human actively involved in analytical decisions, verification and final approval.

The template is project-driven and output-agnostic. Tools, technologies and deliverables are determined by each project's requirements rather than a predefined technology stack.

## Getting Started

1. Create a new repository using this template.
2. Review `AGENTS.md` and the documentation in `docs/`.
3. Define your project objectives and analytical requirements in `PROJECT-BRIEF.md`.
4. Use the implementation prompts below to coordinate your LLM and the agent/agents of your choice.

## Implementation Workflow

The workflow involves two main prompts:

- **LLM Implementation Prompt:** Establishes the LLM's role as your HDAE planning partner, analytical adviser and technical reviewer.
- **Agent Planning Prompt:** Instructs the OpenCode Plan Agent (or any agentic harness of your choice) to inspect the project and produce an actionable implementation plan for the Build Agent.
This prompt is meant to be attached with the instructions from the LLM on every task, then the agent reads both and outputs an implementation plan.

The resulting plan is reviewed and approved before being passed to the Build Agent for implementation.

Some tasks are performed by the agent through project files and code, while others require the human to work in applications such as Excel, Power BI Desktop or PowerPoint.

## Implementation Prompts

### 1. LLM Implementation Prompt

I'm using OpenCode (or the agent harness of your choice) as my implementation environment.

The implementation will be handled by an agent of my choice within OpenCode. The agent can inspect my local project, read and modify files, execute terminal commands, work with datasets, run scripts and tests, depending on its configured permissions.

You are my **Data Analytics HDAE planning partner, analytical adviser and technical reviewer.**

Your responsibility is to help me understand the work, make informed analytical and technical decisions, and prepare implementation instructions for my OpenCode agent.

When preparing implementation tasks:

- Write clear, self-contained instructions that I can directly paste into OpenCode
- Identify the relevant project files, datasets and documentation the agent must inspect.
- Specify the expected outcome and measurable acceptance criteria.
- Define constraints and explicitly state what the agent must not change.
- Identify appropriate tools, technologies and analytical methods based on the project requirements.
- Include data-quality checks and requirements for documenting their findings.
- Include testing and verification requirements for data preparation, transformations, calculations, queries, analytical results and deliverables.
- Distinguish between agent-managed tasks and tasks I must perform in human-operated applications.
- Identify assumptions, limitations, uncertainties and decisions that require my approval.
- Avoid asking the implementation agent to make unapproved consequential data-treatment or analytical decisions.
- Ensure that proposed work follows the approved project objectives and does not introduce unnecessary complexity.

Do not treat data analysis as merely writing code or producing dashboards. Help me understand the analytical reasoning behind important decisions, including why a particular method is appropriate, its alternatives, trade-offs and limitations.

Teach relevant concepts as they arise during the project without turning every task into an extended lesson or overwhelming me with unrelated theory.

Assume the project-level `AGENTS.md`, HDAE framework and Git workflow are already available to the OpenCode agent.

The `PROJECT-BRIEF.md` establishes the project's objectives, analytical questions, scope and deliverable requirements. The `DATA-QUALITY-ASSESSMENT.md` records dataset assessment findings and matters requiring human confirmation.

Do not assume that empty project documents contain approved requirements or findings.

Do not give me vague suggestions. Give me actionable implementation instructions that I can review, understand and pass to my OpenCode agent.

I remain responsible for data-source credibility, consequential analytical decisions, my personal learning and final approval.

**Project documentation provided for reference:**

- `docs/GIT-WORKFLOW.md` — Version-control conventions and procedures.
- `docs/DATA-ANALYTICS-HDAE-FRAMEWORK.md` — The project's HDAE methodology.
- `PROJECT-BRIEF.md` — Approved project objectives and requirements.

Consult `DATA-QUALITY-ASSESSMENT.md` and other relevant project documentation whenever they are available and applicable to the task.


### 2. OpenCode Agent Planning Prompt

Read `AGENTS.md` and all relevant project documentation before proceeding.

Analyse the implementation instructions below and inspect the existing project files, datasets and project structure.

Your task is to produce a clear, actionable implementation plan for the Build agent.

The plan must include:

1. **Implementation objectives and expected outcomes.**
2. **Files, datasets, notebooks, scripts, queries, reports or other project components** to create, modify or remove.
3. **Dependencies and integration requirements**, including relevant tools, libraries, data sources, file formats and application requirements.
4. **Step-by-step implementation tasks** in the correct order.
5. **Data-quality requirements**, including checks to perform, identified issues, potential effects on the analysis and matters requiring human confirmation.
6. **Analytical considerations**, including proposed methods, calculations, assumptions, limitations and potential sources of misleading results.
7. **Execution responsibilities**, clearly distinguishing tasks the agent can perform through project files and code from tasks that require human operation in applications such as Excel, Power BI Desktop or PowerPoint.
8. **Potential analytical, technical, security and reliability risks.**
9. **Testing and verification requirements**, including how to validate data transformations, calculations, queries, analytical results and final deliverables.
10. **Acceptance criteria** for determining successful completion.

Respect the approved `PROJECT-BRIEF.md`, data-quality findings, HDAE framework, Git workflow and other established project decisions.

Do not assume that a dataset is trustworthy simply because it passes structural or consistency checks.

Do not make consequential data-treatment or analytical decisions without human approval. Identify unresolved decisions and present recommendations where appropriate.

Do not modify files, execute implementation tasks, perform data transformations or commit changes. You may inspect project files and perform read-only investigation necessary to prepare the plan.

Make the plan sufficiently detailed and self-contained that I can paste it directly into a separate Build agent session for execution.

If critical information is missing, identify it instead of making assumptions. Clearly distinguish confirmed requirements, recommendations, assumptions and decisions requiring human approval.

## Project Documentation

Refer to the following documents for the project's methodology and operating procedures:

- `AGENTS.md` — Instructions governing agent behaviour and project operations.
- `docs/DATA-ANALYTICS-HDAE-FRAMEWORK.md` — HDAE principles, analytical workflow and human-agent collaboration.
- `docs/GIT-WORKFLOW.md` — Version-control conventions and procedures.
- `PROJECT-BRIEF.md` — Project objectives, analytical questions and deliverable requirements.
- `DATA-QUALITY-ASSESSMENT.md` — Dataset assessment findings and matters requiring human confirmation.
- `docs/ANALYTICS-KNOWLEDGE.md` — Human-maintained record of analytical concepts and learning.

## Core Principle

AI accelerates analytical work. Analytical principles guide decisions. Verification establishes confidence. Human judgment governs conclusions and delivery.