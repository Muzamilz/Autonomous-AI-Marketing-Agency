# Design Document: Autonomous AI Marketing Agency

## Overview

The Autonomous AI Marketing Agency is a single-operator system that takes a raw marketing idea and autonomously produces a full campaign package. It orchestrates multiple AI agents through a structured phase pipeline using Node.js (backend), React (frontend), and n8n (workflow automation). Free-tier AI APIs are used with adaptive fallback routing to minimize cost.

The system is designed around a linear phase state machine:

```
Idea Input → Discussion → Consensus → Trend Validation → Sample Generation → Awaiting Approval → Production → Complete
```

Each phase is executed by a dedicated n8n workflow, coordinated by the backend Orchestrator. The Operator interacts through a React frontend that reflects real-time phase state.

---

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph Frontend ["React Frontend"]
        UI_Idea[Idea Input]
        UI_Discussion[AI Discussion View]
        UI_Trends[Trends View]
        UI_Sample[Sample Preview]
        UI_Approval[Approval Panel]
        UI_Monitor[Production Monitor]
        UI_Output[Output Viewer]
    end

    subgraph Backend ["Node.js Backend (Express)"]
        Orchestrator
        Agent_Manager
        Model_Router
        Workflow_Controller
        Asset_Manager
        Discussion_Engine
        Consensus_Engine
        Trend_Analyzer
        Sample_Generator
        Production_Pipeline
        Approval_Gate
    end

    subgraph Automation ["n8n Workflows"]
        WF_Discussion[Discussion Workflow]
        WF_Consensus[Consensus Workflow]
        WF_Trend[Trend Validation Workflow]
        WF_Sample[Sample Generation Workflow]
        WF_Production[Production Workflow]
    end

    subgraph AI_Primary ["Primary AI Models"]
        Gemini
        Claude
        ChatGPT
        Perplexity
    end

    subgraph AI_Fallback ["Fallback AI Models"]
        Mistral
        HuggingFace[Hugging Face]
        DeepSeek
    end

    subgraph Visual ["Visual Generation"]
        StableDiffusion[Stable Diffusion]
        Leonardo
        Runway
        Pika
    end

    subgraph DB ["Database (SQLite / PostgreSQL)"]
        Campaigns
        Agent_Outputs
        Assets
    end

    Frontend -->|REST + WebSocket| Backend
    Backend -->|Webhook trigger| Automation
    Automation -->|HTTP calls via Agent_Manager| AI_Primary
    Automation -->|HTTP calls via Agent_Manager| AI_Fallback
    Automation -->|HTTP calls| Visual
    Backend --> DB
```

### Phase State Machine

```mermaid
stateDiagram-v2
    [*] --> created
    created --> discussion
    discussion --> consensus
    consensus --> trend_validation
    trend_validation --> sample_generation
    sample_generation --> awaiting_approval
    awaiting_approval --> production : approved
    awaiting_approval --> sample_generation : revision_requested
    awaiting_approval --> cancelled : rejected
    production --> complete
    discussion --> blocked : all models unavailable
    consensus --> blocked : all models unavailable
    trend_validation --> blocked : all models unavailable
    sample_generation --> blocked : all models unavailable
    production --> blocked : all models unavailable
    blocked --> discussion : operator retry
    blocked --> consensus : operator retry
    blocked --> trend_validation : operator retry
    blocked --> sample_generation : operator retry
    blocked --> production : operator retry
    complete --> [*]
    cancelled --> [*]
```

---

## Components and Interfaces

### Backend Modules

#### Orchestrator

Central coordinator. Owns the campaign state machine and delegates to subsystems.

```typescript
interface Orchestrator {
  createCampaign(input: CampaignInput): Promise<Campaign>;
  advancePhase(campaignId: string): Promise<void>;
  blockCampaign(campaignId: string, reason: string): Promise<void>;
  resumeCampaign(campaignId: string): Promise<void>;
  onWorkflowComplete(campaignId: string, phase: Phase): Promise<void>;
  onWorkflowFailed(campaignId: string, phase: Phase, error: Error): Promise<void>;
}
```

#### Agent_Manager

Handles prompt construction and AI API invocation for each agent role.

```typescript
interface AgentManager {
  invokeAgent(params: AgentInvocationParams): Promise<AgentOutput>;
}

interface AgentInvocationParams {
  campaignId: string;
  agentRole: AgentRole;
  round?: number;
  context: Record<string, unknown>;
  preferredModel?: ModelId;
}
```

#### Model_Router

Selects the appropriate model based on availability and rate-limit state.

```typescript
interface ModelRouter {
  selectModel(role: AgentRole, preferred?: ModelId): Promise<ModelId>;
  recordFailure(modelId: ModelId, reason: FailureReason): void;
  recordSubstitution(params: SubstitutionRecord): void;
  isAvailable(modelId: ModelId): boolean;
}

type FailureReason = 'rate_limit' | 'error' | 'timeout';

interface SubstitutionRecord {
  campaignId: string;
  agentOutputId: string;
  originalModel: ModelId;
  substituteModel: ModelId;
  reason: FailureReason;
}
```

#### Workflow_Controller

Triggers and monitors n8n workflows via webhook.

```typescript
interface WorkflowController {
  triggerWorkflow(phase: Phase, campaignId: string, payload: unknown): Promise<string>; // returns executionId
  getExecutionStatus(executionId: string): Promise<WorkflowStatus>;
  onWebhookCallback(executionId: string, result: WorkflowResult): Promise<void>;
}
```

#### Asset_Manager

Stores and retrieves generated media assets.

```typescript
interface AssetManager {
  storeAsset(params: StoreAssetParams): Promise<Asset>;
  getAssetsByCampaign(campaignId: string): Promise<Asset[]>;
  bundleCampaignDeliverable(campaignId: string): Promise<CampaignDeliverable>;
}

interface StoreAssetParams {
  campaignId: string;
  type: AssetType;
  url: string;
  metadata: Record<string, unknown>;
}
```

### Frontend Pages

| Page | Route | Purpose |
|------|-------|---------|
| Idea Input | `/` | Submit new campaign idea |
| AI Discussion View | `/campaign/:id/discussion` | Real-time agent debate output |
| Trends View | `/campaign/:id/trends` | Trend validation results |
| Sample Preview | `/campaign/:id/samples` | Preview generated samples |
| Approval Panel | `/campaign/:id/approval` | Approve / Revise / Reject |
| Production Monitor | `/campaign/:id/monitor` | Live phase status + error alerts |
| Output Viewer | `/campaign/:id/output` | Download all deliverables |

### REST API Endpoints

```
POST   /api/campaigns                          Create campaign
GET    /api/campaigns/:id                      Get campaign state
GET    /api/campaigns/:id/outputs              Get agent outputs
GET    /api/campaigns/:id/assets               Get assets
POST   /api/campaigns/:id/approve              Approve campaign
POST   /api/campaigns/:id/revise               Request revision
POST   /api/campaigns/:id/reject               Reject campaign
POST   /api/campaigns/:id/retry                Retry blocked campaign
GET    /api/campaigns/:id/deliverable          Download campaign JSON
POST   /api/n8n/callback                       n8n workflow callback webhook
WS     /ws/campaigns/:id                       Real-time phase updates
```

---

## Data Models

### Campaigns Table

```sql
CREATE TABLE campaigns (
  id            TEXT PRIMARY KEY,          -- UUID
  idea          TEXT NOT NULL,
  audience      TEXT,
  region        TEXT,
  budget        TEXT,
  status        TEXT NOT NULL DEFAULT 'created',
  phase         TEXT NOT NULL DEFAULT 'created',
  approval_status TEXT,                    -- approved | revision_requested | rejected | null
  revision_notes TEXT,
  created_at    TEXT NOT NULL,
  updated_at    TEXT NOT NULL
);
```

Valid `status` values: `created`, `discussion`, `consensus`, `trend_validation`, `sample_generation`, `awaiting_approval`, `production`, `complete`, `cancelled`, `blocked`

### Agent_Outputs Table

```sql
CREATE TABLE agent_outputs (
  id            TEXT PRIMARY KEY,          -- UUID
  campaign_id   TEXT NOT NULL REFERENCES campaigns(id),
  agent_name    TEXT NOT NULL,             -- Strategist | Competitor_Analyst | etc.
  phase         TEXT NOT NULL,
  round         INTEGER,                   -- 1 | 2 | 3 | null for non-discussion phases
  content       TEXT NOT NULL,             -- JSON string of structured output
  model_used    TEXT NOT NULL,
  version       INTEGER NOT NULL DEFAULT 1,
  status        TEXT NOT NULL DEFAULT 'complete',
  metadata      TEXT,                      -- JSON: substitution records, timing, etc.
  created_at    TEXT NOT NULL
);
```

### Assets Table

```sql
CREATE TABLE assets (
  id            TEXT PRIMARY KEY,          -- UUID
  campaign_id   TEXT NOT NULL REFERENCES campaigns(id),
  asset_type    TEXT NOT NULL,             -- poster | ad_copy | video_concept | video | image | media_plan | analysis | campaign_json
  url           TEXT NOT NULL,
  metadata      TEXT,                      -- JSON: dimensions, duration, prompt used, etc.
  created_at    TEXT NOT NULL
);
```

### TypeScript Domain Types

```typescript
type Phase =
  | 'created' | 'discussion' | 'consensus' | 'trend_validation'
  | 'sample_generation' | 'awaiting_approval' | 'production'
  | 'complete' | 'cancelled' | 'blocked';

type AgentRole =
  | 'Strategist' | 'Competitor_Analyst' | 'Creative_Director'
  | 'Media_Buyer' | 'Copywriter' | 'Data_Analyst' | 'Prompt_Generator';

type ModelId =
  | 'gemini' | 'claude' | 'chatgpt' | 'perplexity'
  | 'mistral' | 'huggingface' | 'deepseek';

type AssetType =
  | 'poster' | 'ad_copy' | 'video_concept' | 'video'
  | 'image' | 'media_plan' | 'analysis' | 'campaign_json';

interface Campaign {
  id: string;
  idea: string;
  audience?: string;
  region?: string;
  budget?: string;
  status: Phase;
  phase: Phase;
  approvalStatus?: 'approved' | 'revision_requested' | 'rejected';
  revisionNotes?: string;
  createdAt: string;
  updatedAt: string;
}

interface AgentOutput {
  id: string;
  campaignId: string;
  agentName: AgentRole | 'Consensus_Engine' | 'Trend_Analyzer';
  phase: Phase;
  round?: number;
  content: unknown;
  modelUsed: ModelId;
  version: number;
  status: 'complete' | 'failed';
  metadata?: {
    substitution?: SubstitutionRecord;
    durationMs?: number;
  };
  createdAt: string;
}

interface Asset {
  id: string;
  campaignId: string;
  assetType: AssetType;
  url: string;
  metadata?: Record<string, unknown>;
  createdAt: string;
}
```

---

## n8n Workflow Design

Each phase maps to a dedicated n8n workflow triggered via webhook by the Workflow_Controller.

### Discussion Workflow

```mermaid
graph LR
    Trigger --> Round1_Parallel
    subgraph Round1_Parallel ["Round 1 (parallel)"]
        R1_Strategist
        R1_Competitor
        R1_Creative
        R1_Media
    end
    Round1_Parallel --> Round2_Parallel
    subgraph Round2_Parallel ["Round 2 (parallel, cross-critique)"]
        R2_Strategist
        R2_Competitor
        R2_Creative
        R2_Media
    end
    Round2_Parallel --> Round3_Parallel
    subgraph Round3_Parallel ["Round 3 (parallel, refinement)"]
        R3_Strategist
        R3_Competitor
        R3_Creative
        R3_Media
    end
    Round3_Parallel --> Callback[POST /api/n8n/callback]
```

- Each agent node calls `POST /api/agent/invoke` on the backend (Agent_Manager)
- Parallel execution uses n8n's Split In Batches or parallel branch nodes
- Each round waits for all four agents before proceeding to the next round

### Consensus Workflow

```mermaid
graph LR
    Trigger --> FetchRound3[Fetch Round 3 outputs]
    FetchRound3 --> InvokeClaude[Invoke Claude via Agent_Manager]
    InvokeClaude --> PersistOutput[Persist to Agent_Outputs]
    PersistOutput --> Callback[POST /api/n8n/callback]
```

### Trend Validation Workflow

```mermaid
graph LR
    Trigger --> FetchConsensus[Fetch Consensus output]
    FetchConsensus --> InvokePerplexity[Invoke Perplexity via Agent_Manager]
    InvokePerplexity --> PersistOutput[Persist to Agent_Outputs]
    PersistOutput --> Callback[POST /api/n8n/callback]
```

### Sample Generation Workflow

```mermaid
graph LR
    Trigger --> Parallel
    subgraph Parallel ["Parallel sample generation"]
        GenImagePrompts[Gemini: image prompts] --> GenImages[Stable Diffusion / Leonardo]
        GenAdCopy[Gemini: ad copy]
        GenVideoPrompts[Gemini: video prompts] --> GenVideo[Runway / Pika]
    end
    Parallel --> StoreAssets[Asset_Manager: store all]
    StoreAssets --> Callback[POST /api/n8n/callback]
```

### Production Workflow

```mermaid
graph LR
    Trigger --> CopyGen[ChatGPT: Copywriter]
    CopyGen --> PromptGen[Gemini: Prompt_Generator]
    PromptGen --> ImageGen[Stable Diffusion / Leonardo]
    ImageGen --> VideoGen[Runway / Pika]
    VideoGen --> Compose[Asset_Manager: compose]
    Compose --> MediaPlan[ChatGPT: Media_Buyer]
    MediaPlan --> DataAnalysis[Claude: Data_Analyst]
    DataAnalysis --> Bundle[Asset_Manager: bundle deliverable]
    Bundle --> Callback[POST /api/n8n/callback]
```

---

## Model Routing Logic

### Priority Order

```
Primary:  Gemini → Claude → ChatGPT → Perplexity
Fallback: Mistral → Hugging Face → DeepSeek
```

### Role-to-Model Assignments

| Agent Role | Primary Model | Fallback |
|------------|--------------|---------|
| Strategist | Gemini | Mistral → HuggingFace → DeepSeek |
| Competitor_Analyst | ChatGPT | Mistral → HuggingFace → DeepSeek |
| Creative_Director | Gemini | Mistral → HuggingFace → DeepSeek |
| Media_Buyer | ChatGPT | Mistral → HuggingFace → DeepSeek |
| Consensus_Engine | Claude | Mistral → HuggingFace → DeepSeek |
| Trend_Analyzer | Perplexity | Mistral → HuggingFace → DeepSeek |
| Copywriter | ChatGPT | Mistral → HuggingFace → DeepSeek |
| Prompt_Generator | Gemini | Mistral → HuggingFace → DeepSeek |
| Data_Analyst | Claude | Mistral → HuggingFace → DeepSeek |

### Routing Decision Flow

```mermaid
flowchart TD
    Start([Request for model]) --> CheckPrimary{Primary model available?}
    CheckPrimary -->|Yes| UsePrimary[Use primary model]
    CheckPrimary -->|No - rate limit| Backoff{Backoff queue or immediate fallback?}
    Backoff -->|Backoff| Queue[Queue with exponential backoff]
    Backoff -->|Immediate| NextModel[Try next model in priority list]
    CheckPrimary -->|No - error| Retry{Retry count < 3?}
    Retry -->|Yes| RetryPrimary[Retry primary]
    Retry -->|No| NextModel
    NextModel --> CheckNext{Next model available?}
    CheckNext -->|Yes| UseNext[Use next model + record substitution]
    CheckNext -->|No| CheckMore{More models?}
    CheckMore -->|Yes| NextModel
    CheckMore -->|No| BlockCampaign[Block campaign + notify operator]
```

### Rate Limit State

The Model_Router maintains an in-memory map of model availability with TTL-based reset:

```typescript
interface ModelState {
  modelId: ModelId;
  available: boolean;
  rateLimitedUntil?: number;  // epoch ms
  consecutiveErrors: number;
  lastChecked: number;
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Campaign creation record completeness

*For any* valid campaign input submitted by the Operator, the persisted Campaign record must contain a unique non-null `id`, `status` equal to `created`, and a non-null `created_at` timestamp.

**Validates: Requirements 1.2, 1.4, 12.1**

---

### Property 2: Empty idea rejection

*For any* idea string composed entirely of whitespace characters (including the empty string), submitting the campaign form must be rejected, and no Campaign record must be created in the database.

**Validates: Requirements 1.3**

---

### Property 3: Discussion produces complete agent outputs

*For any* campaign that completes the discussion phase, the Agent_Outputs table must contain exactly 12 records for that campaign (4 agents × 3 rounds), covering all combinations of {Strategist, Competitor_Analyst, Creative_Director, Media_Buyer} × {round 1, round 2, round 3}.

**Validates: Requirements 2.1, 2.2, 2.4**

---

### Property 4: Agent output schema invariant

*For any* agent output record persisted to the Agent_Outputs table, the record must contain non-null values for `campaign_id`, `agent_name`, `content`, `version`, and `status`.

**Validates: Requirements 2.3, 12.2**

---

### Property 5: Model fallback and retry behavior

*For any* agent invocation where the primary model returns a failure, the Model_Router must retry the primary model up to 3 times for non-rate-limit errors, and must route to the next available model in the priority list before the invocation is considered failed. The final agent output record must reflect the model that ultimately succeeded.

**Validates: Requirements 2.5, 3.4, 4.4, 7.8, 8.2, 8.3**

---

### Property 6: Substitution recorded in metadata

*For any* agent invocation where a model substitution occurs, the resulting Agent_Output record's `metadata` field must contain a substitution record with non-null `originalModel`, `substituteModel`, and `reason` fields.

**Validates: Requirements 8.4**

---

### Property 7: Consensus output structure

*For any* campaign that completes the consensus phase, the persisted consensus Agent_Output must parse to a JSON object containing all five required fields: `finalDecision`, `reasoning`, `rejectedOptions`, `identifiedRisks`, and `confidenceScore`.

**Validates: Requirements 3.2**

---

### Property 8: Trend output structure

*For any* campaign that completes the trend validation phase, the persisted trend Agent_Output must parse to a JSON object containing all three required fields: `currentTrends`, `demandSignals`, and `competitorActivity`.

**Validates: Requirements 4.2**

---

### Property 9: Phase transition invariant

*For any* campaign, when a phase's workflow completes successfully, the campaign's `phase` field must advance to exactly the next expected phase in the sequence: discussion → consensus → trend_validation → sample_generation → awaiting_approval → production → complete.

**Validates: Requirements 3.3, 4.3, 5.5, 7.7, 9.3**

---

### Property 10: Sample generation produces all asset types

*For any* campaign that completes the sample generation phase, the Assets table must contain at least one record of each type: `poster`, `ad_copy`, and `video_concept`, all associated with that campaign.

**Validates: Requirements 5.1**

---

### Property 11: Asset storage round-trip

*For any* asset stored via the Asset_Manager, querying assets by `campaign_id` must return that asset with non-null `asset_type`, `url`, and `campaign_id` fields, and the asset must remain retrievable for the lifetime of the Campaign record.

**Validates: Requirements 5.4, 10.3, 12.3**

---

### Property 12: Image service failover

*For any* image generation request where the primary image service (Stable Diffusion or Leonardo) returns a failure, the Sample_Generator must attempt generation with the alternate image service before marking the sample as failed.

**Validates: Requirements 5.6**

---

### Property 13: Approval gate blocks production

*For any* campaign in the `awaiting_approval` phase, any attempt to trigger the production workflow must be rejected and the campaign phase must remain `awaiting_approval`.

**Validates: Requirements 6.1**

---

### Property 14: Approve action state transition

*For any* campaign in `awaiting_approval`, when the Operator submits an approve action, the campaign's `approval_status` must become `approved` and `phase` must become `production`.

**Validates: Requirements 6.3**

---

### Property 15: Revise action state transition

*For any* campaign in `awaiting_approval`, when the Operator submits a revise action with revision notes, the campaign's `approval_status` must become `revision_requested`, `phase` must return to `sample_generation`, and the revision notes must be persisted.

**Validates: Requirements 6.4**

---

### Property 16: Reject action state transition

*For any* campaign in `awaiting_approval`, when the Operator submits a reject action, the campaign's `approval_status` must become `rejected` and `status` must become `cancelled`, with no further phase transitions possible.

**Validates: Requirements 6.5**

---

### Property 17: All-models-unavailable blocks campaign

*For any* agent invocation where every model in the priority list is unavailable, the campaign's `status` must be set to `blocked` and no further phase processing must occur until the Operator retries.

**Validates: Requirements 8.5**

---

### Property 18: Model priority selection

*For any* model selection request, the Model_Router must return the highest-priority available model in the order: Gemini → Claude → ChatGPT → Perplexity → Mistral → Hugging Face → DeepSeek.

**Validates: Requirements 8.1**

---

### Property 19: Workflow triggered per phase

*For any* campaign phase transition that requires automation (discussion, consensus, trend_validation, sample_generation, production), the Workflow_Controller must trigger exactly one corresponding n8n workflow execution.

**Validates: Requirements 9.1**

---

### Property 20: Workflow failure logged

*For any* n8n workflow execution that fails, the error must be logged against the Campaign record and the Orchestrator must be notified, resulting in the campaign entering a `blocked` or error state.

**Validates: Requirements 9.4**

---

### Property 21: Campaign bundle completeness

*For any* campaign that completes the production phase, the Asset_Manager must produce a `campaign_json` asset that references all other assets generated for that campaign (copy, images, videos, media plan, analysis).

**Validates: Requirements 7.6**

---

### Property 22: Resume does not re-execute completed phases

*For any* campaign resumed from a `blocked` state, the count of Agent_Output records for phases that were already complete before blocking must not increase after resumption.

**Validates: Requirements 12.4**

---

### Property 23: WebSocket event on agent output

*For any* agent output created during the discussion phase, a WebSocket event must be emitted to connected clients for that campaign, containing the agent name, round number, and output content.

**Validates: Requirements 11.3**

---

### Property 24: WebSocket event on blocked status

*For any* campaign whose status transitions to `blocked`, a WebSocket event must be emitted to connected clients for that campaign containing the error details.

**Validates: Requirements 11.4**

---

## Error Handling

### Model API Failures

| Failure Type | Behavior |
|---|---|
| Rate limit (429) | Exponential backoff queue OR immediate fallback to next model |
| Non-rate-limit error (5xx, timeout) | Retry up to 3 times, then fallback |
| All models unavailable | Campaign → `blocked`, operator notified |
| Substitution | Recorded in Agent_Output metadata |

### Visual Generation Failures

| Failure Type | Behavior |
|---|---|
| Primary image service fails | Retry with alternate image service (SD ↔ Leonardo) |
| Primary video service fails | Retry with alternate video service (Runway ↔ Pika) |
| Both services fail | Sample marked as failed, campaign continues with partial samples |

### n8n Workflow Failures

| Failure Type | Behavior |
|---|---|
| Workflow execution error | Error logged to Campaign record, Orchestrator notified |
| Webhook callback timeout | Workflow_Controller polls n8n execution status API |
| Partial completion | Campaign phase not advanced; operator can retry from last checkpoint |

### Input Validation

- Idea field: required, must contain at least one non-whitespace character
- Optional fields (audience, region, budget): no validation beyond max length (500 chars each)
- Approval actions: only valid when campaign is in `awaiting_approval` phase; other states return 409 Conflict

### Campaign Resume

When a blocked campaign is retried:
1. Orchestrator reads current `phase` from DB
2. Loads all existing Agent_Outputs for that phase
3. Determines which sub-steps are incomplete
4. Re-triggers only the incomplete sub-steps
5. Completed phases are never re-executed

---

## Testing Strategy

### Dual Testing Approach

Both unit tests and property-based tests are required. They are complementary:
- Unit tests catch concrete bugs in specific scenarios and integration points
- Property-based tests verify universal correctness across all inputs

### Property-Based Testing

**Library**: [fast-check](https://github.com/dubzzz/fast-check) (TypeScript/Node.js)

Each property-based test must:
- Run a minimum of **100 iterations**
- Be tagged with a comment referencing the design property
- Tag format: `// Feature: autonomous-ai-marketing-agency, Property N: <property_text>`

Each correctness property (P1–P24) must be implemented by exactly one property-based test.

Example test structure:

```typescript
import fc from 'fast-check';

// Feature: autonomous-ai-marketing-agency, Property 2: Empty idea rejection
test('empty or whitespace idea is rejected', () => {
  fc.assert(
    fc.property(
      fc.stringMatching(/^\s*$/),  // whitespace-only strings
      async (emptyIdea) => {
        const result = await createCampaign({ idea: emptyIdea });
        expect(result.success).toBe(false);
        const count = await db.campaigns.count({ where: { idea: emptyIdea } });
        expect(count).toBe(0);
      }
    ),
    { numRuns: 100 }
  );
});
```

### Unit Testing

Unit tests focus on:
- Specific integration points (e.g., Orchestrator calling Workflow_Controller on phase advance)
- Edge cases (e.g., campaign with all optional fields null)
- Error conditions (e.g., n8n webhook callback with malformed payload)
- Approval gate enforcement (approve/revise/reject from wrong phase returns 409)

Avoid writing unit tests that duplicate what property tests already cover (e.g., don't write 100 unit tests for different input strings when a property test handles that).

### Test Coverage Targets

| Layer | Approach | Target |
|---|---|---|
| Model_Router | Property tests (P5, P6, P17, P18) | All routing paths |
| Orchestrator state machine | Property tests (P9, P14, P15, P16, P22) | All transitions |
| Agent_Manager | Property tests (P4, P5) + unit tests for prompt construction | Core paths |
| Asset_Manager | Property tests (P11, P21) | Storage + retrieval |
| Discussion_Engine | Property test (P3) | Round completion |
| Consensus/Trend output parsing | Property tests (P7, P8) | Schema validation |
| Frontend WebSocket | Property tests (P23, P24) | Event emission |
| Input validation | Property test (P2) + unit test for form render | Validation logic |
