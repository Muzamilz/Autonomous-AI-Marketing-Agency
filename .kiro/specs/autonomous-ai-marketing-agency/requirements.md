# Requirements Document

## Introduction

The Autonomous AI Marketing Agency (Free-Stack Edition) is a single-operator system that accepts a raw marketing idea and autonomously produces a full campaign. It orchestrates multiple AI agents through a structured phase pipeline: multi-agent internal debate, consensus formation, trend validation, sample creative generation, operator approval, and full production delivery. The system is built on Node.js, React, and n8n, using free-tier AI APIs with adaptive fallback routing to minimize cost.

## Glossary

- **System**: The Autonomous AI Marketing Agency platform as a whole
- **Orchestrator**: The backend module that controls phase sequencing and routes work to agents
- **Agent_Manager**: The backend module responsible for invoking AI model APIs and applying prompts
- **Model_Router**: The backend module that selects the appropriate AI model based on availability and rate-limit state
- **Workflow_Controller**: The backend module that triggers and monitors n8n workflows
- **Asset_Manager**: The backend module that stores and retrieves generated media assets
- **Discussion_Engine**: The multi-agent subsystem that runs the three-round debate process
- **Consensus_Engine**: The Claude-backed subsystem that synthesizes agent outputs into a final decision
- **Trend_Analyzer**: The Perplexity-backed subsystem that validates strategy against real-world signals
- **Sample_Generator**: The subsystem that produces poster, ad copy, and video concept samples
- **Production_Pipeline**: The subsystem that generates the full campaign deliverables after approval
- **Approval_Gate**: The blocking checkpoint that halts pipeline progression until the Operator acts
- **Operator**: The single human user who inputs ideas, reviews outputs, and approves or rejects campaigns
- **Campaign**: A unit of work representing one marketing idea through its full lifecycle
- **Agent**: A named AI persona (Strategist, Competitor_Analyst, Creative_Director, Media_Buyer, Copywriter, Data_Analyst) assigned a specific role in the pipeline
- **Primary_Model**: The first-choice AI model assigned to an agent role (Gemini, Claude, ChatGPT, Perplexity)
- **Fallback_Model**: A secondary AI model (Mistral, Hugging Face, DeepSeek) used when a Primary_Model is unavailable
- **n8n**: The open-source workflow automation engine used to execute parallel and sequential agent tasks
- **Asset**: A generated file (image, video, copy text, JSON) associated with a Campaign

---

## Requirements

### Requirement 1: Idea Input

**User Story:** As an Operator, I want to submit a raw marketing idea with optional context, so that the system has enough information to begin the campaign pipeline.

#### Acceptance Criteria

1. THE System SHALL provide a form that accepts a free-text idea field (required) and optional fields for target audience, region, and budget.
2. WHEN the Operator submits the idea form, THE Orchestrator SHALL normalize the inputs into a Campaign JSON object and persist it to the Campaigns table with status `created`.
3. IF the required idea field is empty when the form is submitted, THEN THE System SHALL display a validation error and prevent submission.
4. WHEN a Campaign is created, THE Orchestrator SHALL assign it a unique identifier and record the `created_at` timestamp.

---

### Requirement 2: Multi-Agent Discussion

**User Story:** As an Operator, I want the system to run an internal multi-agent debate on my idea, so that the strategy is stress-tested from multiple expert perspectives before any decision is made.

#### Acceptance Criteria

1. WHEN a Campaign reaches the `discussion` phase, THE Discussion_Engine SHALL invoke four agents in parallel: Strategist, Competitor_Analyst, Creative_Director, and Media_Buyer.
2. THE Discussion_Engine SHALL execute three sequential rounds per Campaign: Round 1 (independent outputs), Round 2 (cross-critique of other agents' Round 1 outputs), and Round 3 (refinement based on Round 2 critiques).
3. WHEN an agent produces output in any round, THE Agent_Manager SHALL persist the output to the Agent_Outputs table with the agent name, round number, and version.
4. WHEN Round 3 is complete for all four agents, THE Discussion_Engine SHALL mark the discussion phase as `complete` and notify the Orchestrator.
5. IF an agent API call fails during any round, THEN THE Model_Router SHALL retry the call up to 3 times before switching to a Fallback_Model for that agent invocation.

---

### Requirement 3: Consensus Engine

**User Story:** As an Operator, I want the system to synthesize the agent debate into a single actionable decision, so that I receive a clear strategy recommendation rather than raw conflicting opinions.

#### Acceptance Criteria

1. WHEN the discussion phase is `complete`, THE Consensus_Engine SHALL invoke Claude with all Round 3 agent outputs as context.
2. THE Consensus_Engine SHALL produce a structured output containing: Final Decision, Reasoning, Rejected Options, Identified Risks, and a Confidence score.
3. WHEN the Consensus_Engine output is produced, THE Orchestrator SHALL persist it to the Agent_Outputs table and advance the Campaign to the `trend_validation` phase.
4. IF Claude is unavailable or rate-limited, THEN THE Model_Router SHALL substitute a Fallback_Model for the consensus invocation and record the substitution in the Agent_Outputs metadata.

---

### Requirement 4: Trend Validation

**User Story:** As an Operator, I want the consensus strategy validated against current market trends and competitor activity, so that the campaign is grounded in real-world signals before samples are generated.

#### Acceptance Criteria

1. WHEN a Campaign enters the `trend_validation` phase, THE Trend_Analyzer SHALL invoke Perplexity AI with the consensus strategy as input.
2. THE Trend_Analyzer SHALL produce a structured output containing: current trends, demand signals, and competitor activity relevant to the campaign topic.
3. WHEN the Trend_Analyzer output is produced, THE Orchestrator SHALL persist it to the Agent_Outputs table and advance the Campaign to the `sample_generation` phase.
4. IF Perplexity AI is unavailable or rate-limited, THEN THE Model_Router SHALL substitute a Fallback_Model for the trend analysis invocation.

---

### Requirement 5: Sample Generation

**User Story:** As an Operator, I want to see sample creatives before committing to full production, so that I can evaluate the creative direction and request changes without wasting full production resources.

#### Acceptance Criteria

1. WHEN a Campaign enters the `sample_generation` phase, THE Sample_Generator SHALL produce three categories of samples: at least one poster image, at least one ad copy text, and at least one video concept description.
2. WHEN generating image samples, THE Sample_Generator SHALL use Gemini to produce image prompts and submit those prompts to Stable Diffusion or Leonardo AI for image generation.
3. WHEN generating video concept samples, THE Sample_Generator SHALL use Gemini to produce video concept prompts and submit those prompts to Runway or Pika for video generation.
4. WHEN all samples are generated, THE Asset_Manager SHALL store each asset and associate it with the Campaign via the Assets table, recording asset type, URL, and metadata.
5. WHEN all samples are stored, THE Orchestrator SHALL advance the Campaign to the `awaiting_approval` phase.
6. IF an image generation service fails, THEN THE Sample_Generator SHALL attempt generation with the alternate image service before marking the sample as failed.

---

### Requirement 6: Operator Approval Gate

**User Story:** As an Operator, I want to review samples and explicitly approve, request revisions, or reject the campaign, so that no production resources are consumed without my authorization.

#### Acceptance Criteria

1. WHILE a Campaign is in the `awaiting_approval` phase, THE Approval_Gate SHALL block the Production_Pipeline from executing.
2. THE System SHALL present the Operator with the consensus strategy, trend validation output, and all generated samples on the Approval Panel page.
3. WHEN the Operator selects Approve, THE Approval_Gate SHALL record `approval_status` as `approved` and notify the Orchestrator to advance the Campaign to the `production` phase.
4. WHEN the Operator selects Revise, THE Approval_Gate SHALL record `approval_status` as `revision_requested`, capture the Operator's revision notes, and return the Campaign to the `sample_generation` phase with the revision notes provided as additional context.
5. WHEN the Operator selects Reject, THE Approval_Gate SHALL record `approval_status` as `rejected` and set the Campaign status to `cancelled`, halting all further processing.

---

### Requirement 7: Production Pipeline

**User Story:** As an Operator, I want the system to produce a complete campaign package after I approve the samples, so that I receive all deliverables without manual coordination of individual tools.

#### Acceptance Criteria

1. WHEN a Campaign enters the `production` phase, THE Production_Pipeline SHALL execute the following steps in order: copy generation, prompt generation, image generation, video generation, asset composition, media plan generation, and data analysis.
2. WHEN generating production copy, THE Production_Pipeline SHALL invoke ChatGPT as the Copywriter agent with the approved consensus strategy and trend data as context.
3. WHEN generating production image prompts, THE Production_Pipeline SHALL invoke Gemini as the Prompt_Generator agent.
4. WHEN generating the media plan, THE Production_Pipeline SHALL invoke ChatGPT as the Media_Buyer agent.
5. WHEN generating the campaign data analysis, THE Production_Pipeline SHALL invoke Claude as the Data_Analyst agent.
6. WHEN all production steps are complete, THE Asset_Manager SHALL bundle all assets and metadata into a Campaign JSON deliverable and associate it with the Campaign record.
7. WHEN the Campaign JSON deliverable is ready, THE Orchestrator SHALL set the Campaign status to `complete` and notify the Operator.
8. IF any production step fails after 3 retries with the Primary_Model, THEN THE Model_Router SHALL substitute a Fallback_Model for that step and continue the pipeline.

---

### Requirement 8: Model Routing and Fallback

**User Story:** As an Operator, I want the system to automatically handle AI API failures and rate limits, so that campaigns complete without manual intervention when individual models are unavailable.

#### Acceptance Criteria

1. THE Model_Router SHALL maintain a priority order for model selection: Gemini → Claude → ChatGPT → Perplexity → Fallback_Models (Mistral, Hugging Face, DeepSeek).
2. WHEN a Primary_Model returns a rate-limit error, THE Model_Router SHALL queue the request for retry after a backoff interval OR immediately route the request to the next available Fallback_Model.
3. WHEN a Primary_Model returns a non-rate-limit failure, THE Model_Router SHALL retry the request up to 3 times before routing to a Fallback_Model.
4. WHEN a model substitution occurs, THE Model_Router SHALL record the substitution (original model, substitute model, reason) in the Agent_Outputs metadata for that invocation.
5. IF all models in the priority list are unavailable for a given agent role, THEN THE Orchestrator SHALL pause the Campaign, set its status to `blocked`, and surface an error notification to the Operator.

---

### Requirement 9: n8n Workflow Execution

**User Story:** As an Operator, I want the system's agent tasks to run through structured automation workflows, so that execution is deterministic, observable, and independently restartable.

#### Acceptance Criteria

1. THE Workflow_Controller SHALL trigger a dedicated n8n workflow for each pipeline phase: Discussion, Consensus, Trend Validation, Sample Generation, and Production.
2. WHEN the Discussion workflow is triggered, THE n8n Discussion workflow SHALL execute the four agent invocations in parallel within each round.
3. WHEN a workflow completes successfully, THE Workflow_Controller SHALL update the Campaign phase status and notify the Orchestrator.
4. IF a workflow execution fails, THEN THE Workflow_Controller SHALL capture the error, log it against the Campaign record, and surface the failure to the Orchestrator for retry or escalation.

---

### Requirement 10: Campaign Delivery and Output

**User Story:** As an Operator, I want to access all campaign deliverables in one place after production completes, so that I can download and use the outputs without navigating multiple systems.

#### Acceptance Criteria

1. WHEN a Campaign status is `complete`, THE System SHALL display all deliverables on the Output Viewer page: campaign strategy document, generated images, generated videos, ad copy, and the Campaign JSON.
2. THE System SHALL provide the Operator with the ability to download individual assets and the full Campaign JSON from the Output Viewer.
3. THE Asset_Manager SHALL retain all Campaign assets and metadata for the lifetime of the Campaign record.

---

### Requirement 11: Frontend Phase Visibility

**User Story:** As an Operator, I want to observe the system's progress through each phase in real time, so that I understand what the system is doing and can identify if something is stalled.

#### Acceptance Criteria

1. THE System SHALL provide the following pages: Idea Input, AI Discussion View, Trends View, Sample Preview, Approval Panel, Production Monitor, and Output Viewer.
2. WHILE a Campaign is actively processing in any phase, THE System SHALL display the current phase name and status on the Production Monitor page.
3. WHEN an agent produces output during the Discussion phase, THE System SHALL update the AI Discussion View to reflect the new output without requiring a full page reload.
4. WHEN a Campaign status changes to `blocked`, THE System SHALL display an error notification to the Operator on the Production Monitor page.

---

### Requirement 12: Data Persistence

**User Story:** As an Operator, I want all campaign data and agent outputs to be persisted, so that I can review history and the system can resume from failures without losing prior work.

#### Acceptance Criteria

1. THE System SHALL persist Campaign records with the fields: id, input, status, phase, approval_status, and created_at.
2. THE System SHALL persist Agent_Output records with the fields: campaign_id, agent name, output content, version, and status.
3. THE System SHALL persist Asset records with the fields: campaign_id, asset type, URL, and metadata.
4. WHEN a Campaign is resumed after a `blocked` state, THE Orchestrator SHALL reload the last persisted phase state and continue from that point without re-executing completed phases.
