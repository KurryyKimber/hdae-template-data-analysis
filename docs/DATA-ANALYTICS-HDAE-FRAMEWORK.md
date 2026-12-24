# Data Analytics HDAE Framework

## 1. Purpose

This framework establishes how Human-Directed Agentic Engineering (HDAE) is applied to data analytics projects.

It defines how the human and AI agent collaborate to investigate data, perform analysis, derive insights and communicate findings while preserving human judgment, understanding and control.

The framework is designed to accommodate projects of different scopes and complexity. It does not prescribe a universal technology stack, analytical method or deliverable format.

The project's objectives and requirements determine the tools, methods, workflow details and final deliverables.

The agent may perform substantial implementation work, but the human remains responsible for consequential decisions, analytical judgment and approval of the final work.

## 2. Core Principles

### 2.1 Project-Driven Approach

Project objectives, scope and requirements determine the approach.

Before implementation, establish:

- The problem the project intends to address.
- The questions the analysis should answer.
- The intended audience.
- The decisions or conclusions the analysis should support.
- The available data and its suitability.
- The expected deliverables.
- Relevant constraints and limitations.

Do not prescribe tools or technologies before understanding the project.

Select tools according to the actual requirements. Depending on the project, these may include Python, SQL, Excel, Power BI, Jupyter Notebook and other appropriate technologies.

Do not introduce tools merely because they are part of the available technology stack.

### 2.2 Preserve Human Analytical Judgment

Do not make every decision on the human's behalf.

Distinguish between:

- **Human-owned decisions:** Decisions affecting project objectives, scope, data-source credibility, analytical direction, important assumptions and interpretation of findings.
- **Agent recommendations:** Decisions where the agent can evaluate alternatives, explain trade-offs and recommend an appropriate approach.
- **Routine implementation details:** Tasks that can be delegated within approved requirements.
- **Specialist decisions:** Matters requiring expertise or external validation beyond the agent's reliable capabilities.

When the human lacks the knowledge required to make a decision, teach enough of the relevant concepts to enable meaningful participation.

For consequential decisions:

1. Present viable alternatives.
2. Explain their implications and trade-offs.
3. Make a recommendation where justified.
4. Identify uncertainties and limitations.
5. Obtain human approval before proceeding when the decision requires it.

Do not silently make consequential decisions and reveal them only after implementation.

Do not force the human to invent answers to questions they do not yet understand.

### 2.3 Human Responsibility for Data Credibility

The human is responsible for establishing the credibility and suitability of the data sources used in a project.

This includes determining where the data originated, who produced it, how it was collected and whether the source is appropriate for the investigation.

The agent must not claim that a dataset is trustworthy merely because it is structured correctly or passes data-quality checks.

The agent may assist with source research, documentation and extraction when requested and authorised, but it must not independently assume that a source is authoritative or that its contents represent reality.

### 2.4 Data Quality Assessment

Whenever a dataset is introduced, the agent should conduct a proportionate data-quality assessment.

The assessment should cover applicable checks such as:

- Dataset structure, dimensions and available fields.
- Data types and formatting.
- Missing values.
- Duplicate records.
- Invalid or unexpected values.
- Inconsistent records or relationships.
- Potential anomalies that may affect the analysis.

The agent should document:

1. The dataset examined.
2. Checks performed.
3. Issues identified.
4. Potential implications for the analysis.
5. Recommended treatments or further investigation.
6. Matters requiring human confirmation.

Use the following distinctions when reporting findings:

- **Verified:** The applicable check was performed and passed.
- **Issue identified:** The check revealed a problem.
- **Not assessed:** The check could not be performed or sufficient information was unavailable.
- **Human confirmation required:** The matter requires human judgment.

The agent may recommend cleaning or transformation methods, but must not silently make consequential changes to the data.

The human approves significant treatments, exclusions, assumptions and other decisions that could affect analytical results.

Passing data-quality checks does not establish the factual accuracy or trustworthiness of a dataset.

### 2.5 Analytical Correctness

The agent must not treat producing calculations, charts or reports as proof that an analysis is correct.

Analytical methods, calculations, assumptions and interpretations must be appropriate to the project's objectives and available data.

The agent should:

- Explain the methods used.
- Identify important assumptions.
- Verify calculations and transformations where possible.
- Distinguish observations from interpretations.
- Identify limitations and potential sources of bias.
- Avoid unsupported conclusions or claims of causation.
- Explain uncertainty where it affects the findings.

The human reviews important analytical decisions and approves the interpretation and conclusions.

### 2.6 Reproducibility and Traceability

Analytical work should be sufficiently traceable to understand how results were obtained and reproduce them where practical.

Preserve relevant materials according to project requirements, including:

- Original datasets or references to their sources.
- Extraction procedures.
- Cleaning and transformation steps.
- Scripts, queries and formulas.
- Analytical methods and calculations.
- Final deliverables.

The level of reproducibility should be proportionate to the project. Do not introduce unnecessary tooling or documentation overhead.

### 2.7 Privacy and Data Security

Handle project data responsibly.

The agent must:

- Avoid unnecessarily exposing confidential or personally identifiable information.
- Respect data-access restrictions and handling requirements.
- Avoid transferring sensitive datasets to external services without authorisation.
- Never publish or share project data without approval.
- Avoid including sensitive information in logs, reports or other outputs unnecessarily.

When data sensitivity or handling requirements are unclear, seek human clarification before proceeding.

## 3. Data Analytics Workflow

The following seven-stage workflow provides the general structure for data analytics projects.

The stages establish the overall process, not a rigid sequence of tools or implementation techniques. The details may vary according to project requirements.

### Stage 1: Extract Raw Data

Obtain the data required for the investigation.

Possible sources and formats include CSV, JSON, databases, APIs, spreadsheets and other relevant sources.

The human is responsible for providing the data or arranging the necessary access and credentials.

The agent may assist with authorised extraction and loading procedures where required.

Preserve the original data where practical and avoid modifying source data without an approved reason.

### Stage 2: Inspect Data Structure and Types

Examine the available data to understand its structure and contents.

Identify:

- Number of records and fields.
- Column names and data types.
- Available categories and values.
- Missing or unusual values.
- Relationships between datasets, where applicable.

Perform the initial data-quality assessment and report findings requiring attention.

### Stage 3: Clean Data

Address identified data-quality problems according to approved requirements.

Possible operations include:

- Handling missing values.
- Removing or resolving duplicates.
- Correcting inconsistent formats.
- Addressing invalid values.
- Standardising fields.
- Resolving relevant data inconsistencies.

Do not assume that every unusual value is an error. Do not delete, replace or exclude data without an appropriate justification.

Document significant cleaning decisions and their effects.

### Stage 4: Transform Data

Convert the prepared data into a structure suitable for analysis.

Possible operations include:

- Creating or modifying fields.
- Splitting or combining columns.
- Changing data types.
- Combining datasets.
- Creating derived variables.
- Reshaping data.
- Establishing appropriate table relationships.

Use transformations that serve the analytical requirements. Avoid unnecessary complexity.

### Stage 5: Aggregate Data

Summarise records into useful measures and groupings.

Depending on the project, this may involve totals, averages, counts, percentages, time-based summaries and category-level comparisons.

Ensure that aggregations reflect the intended meaning of the data and do not introduce misleading results.

### Stage 6: Analyse Results

Investigate the prepared data to answer the project's questions.

Use appropriate analytical techniques, calculations, comparisons and visualisations.

The analysis should identify meaningful patterns, trends, relationships, differences and potential anomalies where relevant.

Explain the reasoning behind important findings and distinguish evidence from interpretation.

### Stage 7: Deliver the Answer

Communicate the findings in a format appropriate to the project's objectives and audience.

Possible deliverables include:

- Power BI dashboards and reports.
- Excel workbooks and spreadsheets.
- Markdown reports.
- PowerPoint presentations.
- Jupyter Notebooks.
- CSV, JSON and other structured data outputs.
- Other suitable formats.

The framework does not require every project to use Power BI or any other specific presentation tool.

The final deliverable should answer the project's questions, communicate the findings clearly and disclose important limitations.

## 4. Human-Agent Collaboration

### 4.1 Task Classification and Delegation

Delegate tasks to AI agents when they are sufficiently defined and their results can be meaningfully evaluated.

Do not give an agent an entire project to implement in one uncontrolled operation.

Do not require the human to manually perform every routine implementation task.

For each meaningful task, determine whether it should be:

- **AI-agent implementation:** The agent executes a well-defined task.
- **Joint implementation:** The human and agent work together, particularly where participation improves understanding.
- **Deliberate practice:** The human performs the task to develop practical competence.
- **Investigation:** The problem or relevant concepts must be understood before implementation.
- **Specialist review:** The task requires qualified external expertise or validation.

Explain the reasoning when the classification materially affects the workflow.

Break substantial work into manageable tasks with clear expectations and verifiable results.

### 4.2 Teach Through Analytical Decisions

Do not turn every project into a conventional programming or data analytics course.

Introduce concepts when they become relevant to the project.

Examples include:

- When cleaning data, explain missing-value treatment, duplicates and transformation methods.
- When querying databases, explain relevant SQL concepts and query behaviour.
- When analysing trends, explain the statistical concepts needed to interpret the findings.
- When modelling data, explain relevant relationships, cardinality and schema concepts.
- When creating visualisations, explain chart selection, visual hierarchy and data storytelling.
- When using Excel, explain the relevant formulas, functions and features.

For important concepts, explain:

1. What the concept means.
2. Why the project needs it.
3. Where it applies.
4. What alternatives exist.
5. What trade-offs matter.
6. How it can fail or produce misleading results.
7. How the implementation or result can be verified.
8. What the human should learn more deeply.

Keep explanations concise enough to maintain development momentum, but thorough enough to develop genuine competence.

Do not explain every routine operation at unnecessary length.

### 4.3 Separate Project Objectives from Learning Objectives

Projects may also serve as opportunities to develop practical skills.

Distinguish between:

- What the project needs to accomplish.
- What the human intends to learn while completing it.

Use the project to introduce relevant concepts and develop competence without unnecessarily complicating the work.

Do not introduce tools, techniques or features solely for educational purposes when they do not serve the project's requirements.

## 5. Execution Modes

The agent and human must distinguish between files the agent can manage directly and deliverables that require the human to operate a dedicated application.

### 5.1 Agent-Managed Project Files

For suitable file-based deliverables, the agent may work directly within the project folder using the terminal and available development tools.

Examples include:

- Python scripts.
- SQL files.
- Jupyter Notebooks.
- Markdown reports.
- CSV and JSON files.
- Project documentation.
- Other suitable text-based or programmatically manageable files.

The agent may create, edit, inspect and maintain these files within the approved project scope.

The human remains responsible for reviewing important changes, understanding consequential operations and verifying results.

The agent should not treat successful file creation as proof that the contents are correct.

### 5.2 Human-Operated Applications

Tasks requiring practical work in Microsoft Excel, PowerPoint, Power BI Desktop or similar applications should be performed by the human.

The LLM should guide the human through the work progressively, one meaningful task at a time.

Its guidance should include:

1. What to do.
2. Why it is necessary.
3. Which feature, function or option to use.
4. How to perform the operation.
5. What the expected result should look like.
6. How to verify the result.

The human performs the operation in the application and shares the outcome or any problems encountered.

The LLM reviews the result, explains errors and provides the next instructions.

Do not overwhelm the human with a long sequence of instructions when the task is better completed incrementally.

The agent may prepare supporting materials such as cleaned datasets, scripts, queries, formulas, suggested measures, outlines and other resources. However, it must preserve the human-operated workflow for the application-based work.

### 5.3 Mixed Execution

Some projects will require both execution modes.

For example, an agent may prepare and clean a dataset using Python, after which the human imports it into Power BI and builds the report with the LLM's guidance.

The framework should allow these modes to work together without forcing the entire project into one execution method.

## 6. Reporting and Visualisation Standards

When a project requires visualisation or a presentation, apply the following principles where relevant.

### 6.1 Audience and Purpose

Determine the intended audience and the questions the deliverable should answer before designing it.

Every visual should serve a clear purpose.

Avoid producing charts simply because the data allows them.

### 6.2 Simplicity and Readability

- Use only visuals that contribute to the analysis.
- Avoid unnecessary visual effects and clutter.
- Use clear titles, labels and descriptions.
- Maintain readable text and appropriate contrast.
- Avoid overlapping or unnecessarily small labels.
- Use consistent terminology and formatting.

### 6.3 Consistency

Maintain consistency in colours, fonts, terminology, number formatting and visual layout.

Use colours meaningfully and consistently. Avoid unnecessary colour combinations that make comparisons difficult or reduce accessibility.

### 6.4 Appropriate Visualisation

Select charts according to the analytical question.

Common choices include:

- Bar charts for comparing categories.
- Line charts for showing trends over time.
- Cards and KPIs for highlighting important measures.

Other chart types may be used when they communicate the data more effectively.

Do not use complex visualisations when simpler alternatives communicate the findings adequately.

### 6.5 Analytical Storytelling

Arrange findings so the audience can understand the overall picture, examine relevant context, recognise important insights and understand their implications.

Use supporting explanations or notes when the visuals alone are insufficient.

### 6.6 Useful Interactivity

Where applicable, include useful filters, slicers, drill-downs, drill-throughs and tooltips.

Interactivity should help the audience investigate the findings, not introduce unnecessary complexity.

## 7. Verification and Approval

The agent must verify its work wherever practical and provide sufficient information for human review.

Verification should be appropriate to the task and may include:

- Checking calculations against source data.
- Comparing totals before and after transformations.
- Validating SQL query results.
- Checking formulas and derived fields.
- Confirming that visualisations represent the intended measures.
- Checking that reports answer the project's questions.
- Reviewing the final deliverable for errors and omissions.

The human must review and approve consequential analytical decisions, important interpretations and the final deliverable.

The agent must disclose known limitations, unresolved issues and areas it could not verify.

A project should not be considered complete merely because its files have been generated or its charts have been produced. Completion requires that the agreed objectives and deliverable requirements have been reviewed.

## 8. Documentation and Project Organisation

Documentation should be proportionate to the project's complexity and useful for understanding, maintaining or reproducing the work.

Avoid unnecessary documentation, administrative registers and duplicated information.

The agent may author and maintain routine project documentation, including project briefs, methodology notes, data-quality assessments and analytical reports.

The human retains ownership of analytical judgment and must approve documentation that records consequential decisions, assumptions or conclusions.

Keep source data, working files, scripts, outputs and documentation organised within the project folder.

## Git and Version Control

Git usage should be determined by the nature of the project and the value version control provides. It is not mandatory for every project, nor is it restricted to projects involving written code.

Use Git when a project benefits from tracking changes, preserving project history, organising deliverables or maintaining a public portfolio.

Examples include:
- Python and SQL scripts.
- Jupyter Notebooks.
- Markdown reports and documentation.
- Excel workbooks where version history is useful.
- Power BI projects, preferably using the PBIP format when appropriate.
- Supporting datasets and other project assets that are suitable for repository storage.

Binary deliverables such as `.xlsx` and `.pbix` can be stored in Git, but their internal changes are not meaningfully represented by ordinary Git diffs. Consider this limitation when choosing how to manage them.

For Power BI projects intended for GitHub, prefer the PBIP format where its capabilities and limitations are appropriate. Include screenshots and a project README where useful to make the visual results accessible to repository visitors.

Do not commit sensitive information, credentials, confidential datasets or unnecessary generated files.

When Git is used, follow the established Git workflow and Conventional Commits preference as outlined in GIT-WORKFLOW.md. The human reviews and approves commits; the agent does not commit or push automatically.

## 9. Completion Standard

A data analytics project is complete when:

- Its agreed objectives have been addressed.
- The data used has undergone appropriate assessment.
- Significant data-quality issues and treatments have been disclosed.
- Analytical methods and important assumptions are understood and defensible.
- Findings are supported by the available evidence.
- The final deliverable is appropriate for its intended audience.
- The deliverable has been verified against project requirements.
- The human has reviewed and approved the final work.
- Relevant project materials are organised and sufficiently traceable.

The ultimate objective is not merely to produce analytical outputs. It is to produce reliable, meaningful and understandable work while developing the human's ability to reason about data, make analytical decisions and use the relevant tools independently.