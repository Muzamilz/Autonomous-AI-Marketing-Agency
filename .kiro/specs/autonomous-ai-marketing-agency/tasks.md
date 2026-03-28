# Implementation Plan: Autonomous AI Marketing Agency

## Overview

Incremental implementation of the full campaign pipeline: project scaffolding → data layer → backend modules → n8n workflows → REST/WebSocket API → React frontend → integration wiring. Each task builds on the previous and ends with all components connected.

## Tasks

- [ ] 1. Project scaffolding and core types
  - [ ] 1.1 Initialize monorepo structure with backend (Node.js/Express/TypeScript) and frontend (React/TypeScript/Vite) packages
    - Create `backend/` with `tsconfig.json`, `package.json` (express, better-sqlite3 or pg, uuid, ws, fast-check, vitest)
    - Create `frontend/` with Vite React-TS template, react-router-dom, socket.io-client
    - Add root `package.json` with workspaces
    - _Requirements: 1.1, 11.1_

  - [ ] 1.2 Define all shared TypeScript domain types
    - Create `backend/src/types.ts` with `Phase`, `AgentRole`, `ModelId`, `AssetType`, `Campaign`, `AgentOutput`, `Asset`, `SubstitutionRecord`, `ModelState`, `CampaignInput`, `CampaignDeliverable`
    - _Requirements: 12.1, 12.2, 12.3_

- [ ] 2. Database schema and persistence layer
  - [ ] 2.1 Create database migration and schema
    - Create `backend/src/db/schema.sql` with `campaigns`, `agent_outputs`, `assets` tables as specified in design
    - Create `backend/src/db/index.ts` that initializes SQLite (or PostgreSQL) and runs migrations on startup
    - _Requirements: 12.1, 12.2, 12.3_

  - [ ] 2.2 Implement Campaign repository
    - Create `backend/src/db/campaignRepo.ts` with `create`, `findById`, `updateStatus`, `updatePhase`, `updateApproval` functions
    - _Requirements: 1.2, 1.4, 12.1_

  - [ ] 2.3 Implement AgentOutput repository
    - Create `backend/src/db/agentOutputRepo.ts` with `create`, `findByCampaign`, `findByPhase`, `countByPhaseAndRound` functions
    - _Requirements: 2.3, 12.2_

  - [ ] 2.4 Implement Asset repository
    - Create `backend/src/db/assetRepo.ts` with `create`, `findByCampaign`, `findByType` functions
    - _Requirements: 5.4, 12.3_

  - [ ]* 2.5 Write property test for Campaign record completeness (Property 1)
    - **Property 1: Campaign creation record completeness**
    - **Validates: Requirements 1.2, 1.4, 12.1**

  - [ ]* 2.6 Write property test for empty idea rejection (Property 2)
    - **Property 2: Empty idea rejection**
    - **Validates: Requirements 1.3**

  - [ ]* 2.7 Write property test for agent output schema invariant (Property 4)
    - **Property 4: Agent output schema invariant**
    - **Validates: Requirements 2.3, 12.2**

  - [ ]* 2.8 Write property test for asset storage round-trip (Property 11)
    - **Property 11: Asset storage round-trip**
    - **Validates: Requirements 5.4, 10.3, 12.3**

- [ ] 3. Model_Router implementation
  - [ ] 3.1 Implement Model_Router with in-memory availability state
    - Create `backend/src/modules/ModelRouter.ts`
    - Implement `selectModel`, `recordFailure`, `recordSubstitution`, `isAvailable`
    - Maintain `ModelState` map with TTL-based reset for rate-limited models
    - Enforce priority order: Gemini → Claude → ChatGPT → Perplexity → Mistral → HuggingFace → DeepSeek
    - _Requirements: 8.1, 8.2, 8.3, 8.4_

  - [ ]* 3.2 Write property test for model priority selection (Property 18)
    - **Property 18: Model priority selection**
    - **Validates: Requirements 8.1**

  - [ ]* 3.3 Write property test for model fallback and retry behavior (Property 5)
    - **Property 5: Model fallback and retry behavior**
    - **Validates: Requirements 2.5, 3.4, 4.4, 7.8, 8.2, 8.3**

  - [ ]* 3.4 Write property test for substitution recorded in metadata (Property 6)
    - **Property 6: Substitution recorded in metadata**
    - **Validates: Requirements 8.4**

  - [ ]* 3.5 Write property test for all-models-unavailable blocks campaign (Property 17)
    - **Property 17: All-models-unavailable blocks campaign**
    - **Validates: Requirements 8.5**

- [ ] 4. Agent_Manager implementation
  - [ ] 4.1 Implement Agent_Manager with prompt construction and API invocation
    - Create `backend/src/modules/AgentManager.ts`
    - Implement `invokeAgent(params: AgentInvocationParams): Promise<AgentOutput>`
    - Build role-specific prompt templates for all 7 agent roles
    - Integrate Model_Router for model selection and retry/fallback logic (up to 3 retries)
    - Persist output to `agent_outputs` table via agentOutputRepo
    - _Requirements: 2.3, 2.5, 8.2, 8.3, 8.4_

  - [ ] 4.2 Implement AI provider adapters
    - Create `backend/src/providers/` with one adapter per model: `gemini.ts`, `claude.ts`, `chatgpt.ts`, `perplexity.ts`, `mistral.ts`, `huggingface.ts`, `deepseek.ts`
    - Each adapter exposes `complete(prompt: string, options?: object): Promise<string>`
    - Handle 429 rate-limit detection and surface as `FailureReason = 'rate_limit'`
    - _Requirements: 8.1, 8.2, 8.3_

  - [ ]* 4.3 Write unit tests for Agent_Manager prompt construction
    - Test that each agent role produces a non-empty prompt with campaign context injected
    - Test that substitution metadata is written when fallback is used
    - _Requirements: 2.3, 8.4_

- [ ] 5. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 6. Discussion_Engine implementation
  - [ ] 6.1 Implement Discussion_Engine with three-round sequential logic
    - Create `backend/src/modules/DiscussionEngine.ts`
    - Implement `runDiscussion(campaignId: string): Promise<void>`
    - Round 1: invoke Strategist, Competitor_Analyst, Creative_Director, Media_Buyer in parallel
    - Round 2: invoke same four agents with Round 1 outputs as cross-critique context
    - Round 3: invoke same four agents with Round 2 critiques as refinement context
    - After Round 3 completes, emit `discussion_complete` event to Orchestrator
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

  - [ ]* 6.2 Write property test for discussion produces complete agent outputs (Property 3)
    - **Property 3: Discussion produces complete agent outputs**
    - **Validates: Requirements 2.1, 2.2, 2.4**

- [ ] 7. Consensus_Engine implementation
  - [ ] 7.1 Implement Consensus_Engine
    - Create `backend/src/modules/ConsensusEngine.ts`
    - Implement `runConsensus(campaignId: string): Promise<AgentOutput>`
    - Fetch all Round 3 outputs for the campaign, invoke Claude via Agent_Manager
    - Validate output parses to `{ finalDecision, reasoning, rejectedOptions, identifiedRisks, confidenceScore }`
    - Persist result to `agent_outputs` table
    - _Requirements: 3.1, 3.2, 3.3, 3.4_

  - [ ]* 7.2 Write property test for consensus output structure (Property 7)
    - **Property 7: Consensus output structure**
    - **Validates: Requirements 3.2**

- [ ] 8. Trend_Analyzer implementation
  - [ ] 8.1 Implement Trend_Analyzer
    - Create `backend/src/modules/TrendAnalyzer.ts`
    - Implement `runTrendAnalysis(campaignId: string): Promise<AgentOutput>`
    - Fetch consensus output, invoke Perplexity via Agent_Manager
    - Validate output parses to `{ currentTrends, demandSignals, competitorActivity }`
    - Persist result to `agent_outputs` table
    - _Requirements: 4.1, 4.2, 4.3, 4.4_

  - [ ]* 8.2 Write property test for trend output structure (Property 8)
    - **Property 8: Trend output structure**
    - **Validates: Requirements 4.2**

- [ ] 9. Asset_Manager implementation
  - [ ] 9.1 Implement Asset_Manager
    - Create `backend/src/modules/AssetManager.ts`
    - Implement `storeAsset`, `getAssetsByCampaign`, `bundleCampaignDeliverable`
    - `bundleCampaignDeliverable` must produce a `campaign_json` asset referencing all other campaign assets
    - _Requirements: 5.4, 7.6, 10.3, 12.3_

  - [ ]* 9.2 Write property test for campaign bundle completeness (Property 21)
    - **Property 21: Campaign bundle completeness**
    - **Validates: Requirements 7.6**

- [ ] 10. Sample_Generator implementation
  - [ ] 10.1 Implement Sample_Generator with image and video service failover
    - Create `backend/src/modules/SampleGenerator.ts`
    - Implement `runSampleGeneration(campaignId: string, revisionNotes?: string): Promise<void>`
    - Use Gemini to generate image prompts → submit to Stable Diffusion; on failure retry with Leonardo
    - Use Gemini to generate ad copy text
    - Use Gemini to generate video prompts → submit to Runway; on failure retry with Pika
    - Store all assets via Asset_Manager
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

  - [ ] 10.2 Implement visual generation provider adapters
    - Create `backend/src/providers/stableDiffusion.ts`, `leonardo.ts`, `runway.ts`, `pika.ts`
    - Each exposes `generate(prompt: string): Promise<string>` returning asset URL
    - _Requirements: 5.2, 5.3_

  - [ ]* 10.3 Write property test for sample generation produces all asset types (Property 10)
    - **Property 10: Sample generation produces all asset types**
    - **Validates: Requirements 5.1**

  - [ ]* 10.4 Write property test for image service failover (Property 12)
    - **Property 12: Image service failover**
    - **Validates: Requirements 5.6**

- [ ] 11. Approval_Gate implementation
  - [ ] 11.1 Implement Approval_Gate logic
    - Create `backend/src/modules/ApprovalGate.ts`
    - Implement `approve(campaignId)`, `revise(campaignId, notes)`, `reject(campaignId)`
    - `approve`: set `approval_status = approved`, advance phase to `production`
    - `revise`: set `approval_status = revision_requested`, persist notes, return phase to `sample_generation`
    - `reject`: set `approval_status = rejected`, set status to `cancelled`
    - Guard: all three actions must throw 409 if campaign is not in `awaiting_approval`
    - Block production trigger if campaign is in `awaiting_approval`
    - _Requirements: 6.1, 6.3, 6.4, 6.5_

  - [ ]* 11.2 Write property test for approval gate blocks production (Property 13)
    - **Property 13: Approval gate blocks production**
    - **Validates: Requirements 6.1**

  - [ ]* 11.3 Write property test for approve action state transition (Property 14)
    - **Property 14: Approve action state transition**
    - **Validates: Requirements 6.3**

  - [ ]* 11.4 Write property test for revise action state transition (Property 15)
    - **Property 15: Revise action state transition**
    - **Validates: Requirements 6.4**

  - [ ]* 11.5 Write property test for reject action state transition (Property 16)
    - **Property 16: Reject action state transition**
    - **Validates: Requirements 6.5**

- [ ] 12. Production_Pipeline implementation
  - [ ] 12.1 Implement Production_Pipeline sequential steps
    - Create `backend/src/modules/ProductionPipeline.ts`
    - Implement `runProduction(campaignId: string): Promise<void>`
    - Steps in order: ChatGPT Copywriter → Gemini Prompt_Generator → image generation → video generation → Asset_Manager compose → ChatGPT Media_Buyer → Claude Data_Analyst → Asset_Manager bundle deliverable
    - Each step uses Agent_Manager (with fallback) for AI calls and visual provider adapters for media
    - On any step failure after 3 retries + fallback exhaustion, block campaign
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.7, 7.8_

  - [ ]* 12.2 Write unit tests for Production_Pipeline step ordering
    - Verify steps execute in the correct sequence
    - Verify campaign status becomes `complete` after all steps succeed
    - _Requirements: 7.1, 7.7_

- [ ] 13. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 14. Orchestrator and phase state machine
  - [ ] 14.1 Implement Orchestrator with full phase state machine
    - Create `backend/src/modules/Orchestrator.ts`
    - Implement `createCampaign`, `advancePhase`, `blockCampaign`, `resumeCampaign`, `onWorkflowComplete`, `onWorkflowFailed`
    - `advancePhase` enforces the linear sequence: created → discussion → consensus → trend_validation → sample_generation → awaiting_approval → production → complete
    - `resumeCampaign` reads current phase from DB, loads existing outputs, re-triggers only incomplete sub-steps
    - _Requirements: 1.2, 3.3, 4.3, 5.5, 7.7, 12.4_

  - [ ]* 14.2 Write property test for phase transition invariant (Property 9)
    - **Property 9: Phase transition invariant**
    - **Validates: Requirements 3.3, 4.3, 5.5, 7.7, 9.3**

  - [ ]* 14.3 Write property test for resume does not re-execute completed phases (Property 22)
    - **Property 22: Resume does not re-execute completed phases**
    - **Validates: Requirements 12.4**

- [ ] 15. Workflow_Controller and n8n integration
  - [ ] 15.1 Implement Workflow_Controller
    - Create `backend/src/modules/WorkflowController.ts`
    - Implement `triggerWorkflow`, `getExecutionStatus`, `onWebhookCallback`
    - `triggerWorkflow` sends POST to n8n webhook URL with `{ campaignId, phase, payload }`
    - `getExecutionStatus` polls n8n execution API as fallback for missed callbacks
    - On callback: call `Orchestrator.onWorkflowComplete` or `onWorkflowFailed`
    - _Requirements: 9.1, 9.3, 9.4_

  - [ ]* 15.2 Write property test for workflow triggered per phase (Property 19)
    - **Property 19: Workflow triggered per phase**
    - **Validates: Requirements 9.1**

  - [ ]* 15.3 Write property test for workflow failure logged (Property 20)
    - **Property 20: Workflow failure logged**
    - **Validates: Requirements 9.4**

- [ ] 16. n8n workflow definitions
  - [ ] 16.1 Create Discussion n8n workflow JSON
    - Create `n8n/workflows/discussion.json`
    - Webhook trigger → parallel branch for 4 agents (Round 1) → wait all → parallel Round 2 → wait all → parallel Round 3 → wait all → POST `/api/n8n/callback`
    - Each agent node calls `POST /api/agent/invoke` with `{ campaignId, agentRole, round, context }`
    - _Requirements: 9.1, 9.2_

  - [ ] 16.2 Create Consensus n8n workflow JSON
    - Create `n8n/workflows/consensus.json`
    - Webhook trigger → fetch Round 3 outputs → invoke Claude via Agent_Manager → POST `/api/n8n/callback`
    - _Requirements: 9.1_

  - [ ] 16.3 Create Trend Validation n8n workflow JSON
    - Create `n8n/workflows/trend-validation.json`
    - Webhook trigger → fetch consensus output → invoke Perplexity via Agent_Manager → POST `/api/n8n/callback`
    - _Requirements: 9.1_

  - [ ] 16.4 Create Sample Generation n8n workflow JSON
    - Create `n8n/workflows/sample-generation.json`
    - Webhook trigger → parallel: image prompts+generation, ad copy, video prompts+generation → store assets → POST `/api/n8n/callback`
    - _Requirements: 9.1_

  - [ ] 16.5 Create Production n8n workflow JSON
    - Create `n8n/workflows/production.json`
    - Webhook trigger → sequential steps: copy → prompts → images → video → compose → media plan → analysis → bundle → POST `/api/n8n/callback`
    - _Requirements: 9.1_

- [ ] 17. REST API and WebSocket server
  - [ ] 17.1 Implement Express REST API routes
    - Create `backend/src/routes/campaigns.ts` with all endpoints:
      `POST /api/campaigns`, `GET /api/campaigns/:id`, `GET /api/campaigns/:id/outputs`, `GET /api/campaigns/:id/assets`, `POST /api/campaigns/:id/approve`, `POST /api/campaigns/:id/revise`, `POST /api/campaigns/:id/reject`, `POST /api/campaigns/:id/retry`, `GET /api/campaigns/:id/deliverable`
    - Create `backend/src/routes/n8n.ts` with `POST /api/n8n/callback` and `POST /api/agent/invoke`
    - Wire routes to Orchestrator, ApprovalGate, WorkflowController, AgentManager, AssetManager
    - Return 409 for approval actions on wrong-phase campaigns
    - _Requirements: 1.1, 6.1, 6.3, 6.4, 6.5, 10.1, 10.2_

  - [ ] 17.2 Implement WebSocket server for real-time updates
    - Create `backend/src/ws/wsServer.ts` using the `ws` package
    - Expose `emitToClients(campaignId: string, event: object): void`
    - Emit event on every agent output created during discussion phase (agent name, round, content)
    - Emit event when campaign status transitions to `blocked` (with error details)
    - Emit event on every phase transition
    - _Requirements: 11.2, 11.3, 11.4_

  - [ ]* 17.3 Write property test for WebSocket event on agent output (Property 23)
    - **Property 23: WebSocket event on agent output**
    - **Validates: Requirements 11.3**

  - [ ]* 17.4 Write property test for WebSocket event on blocked status (Property 24)
    - **Property 24: WebSocket event on blocked status**
    - **Validates: Requirements 11.4**

  - [ ]* 17.5 Write unit tests for REST API approval gate enforcement
    - Test approve/revise/reject return 409 when campaign is not in `awaiting_approval`
    - _Requirements: 6.1_

- [ ] 18. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 19. React frontend — routing and shared components
  - [ ] 19.1 Set up React Router with all seven routes
    - Configure routes: `/`, `/campaign/:id/discussion`, `/campaign/:id/trends`, `/campaign/:id/samples`, `/campaign/:id/approval`, `/campaign/:id/monitor`, `/campaign/:id/output`
    - Create shared `CampaignLayout` wrapper that fetches campaign state and provides context
    - Create shared `useWebSocket(campaignId)` hook that connects to `WS /ws/campaigns/:id`
    - _Requirements: 11.1_

  - [ ] 19.2 Implement Idea Input page (`/`)
    - Form with required `idea` textarea and optional `audience`, `region`, `budget` fields
    - Client-side validation: prevent submit if idea is empty or whitespace-only, show error message
    - On submit: `POST /api/campaigns`, redirect to `/campaign/:id/monitor`
    - _Requirements: 1.1, 1.3_

- [ ] 20. React frontend — campaign phase pages
  - [ ] 20.1 Implement AI Discussion View (`/campaign/:id/discussion`)
    - Display agent outputs grouped by round (Round 1, 2, 3) and agent role
    - Subscribe to WebSocket events; append new agent outputs without full page reload
    - _Requirements: 11.3_

  - [ ] 20.2 Implement Trends View (`/campaign/:id/trends`)
    - Display trend validation output: `currentTrends`, `demandSignals`, `competitorActivity`
    - _Requirements: 4.2_

  - [ ] 20.3 Implement Sample Preview (`/campaign/:id/samples`)
    - Display generated poster images, ad copy text, and video concept descriptions
    - Fetch from `GET /api/campaigns/:id/assets`
    - _Requirements: 5.1_

  - [ ] 20.4 Implement Approval Panel (`/campaign/:id/approval`)
    - Display consensus strategy, trend validation output, and all samples
    - Three action buttons: Approve, Revise (with revision notes textarea), Reject
    - Call `POST /api/campaigns/:id/approve|revise|reject` on action
    - _Requirements: 6.2, 6.3, 6.4, 6.5_

  - [ ] 20.5 Implement Production Monitor (`/campaign/:id/monitor`)
    - Display current phase name and status, updated via WebSocket
    - Show error notification banner when campaign status is `blocked`
    - _Requirements: 11.2, 11.4_

  - [ ] 20.6 Implement Output Viewer (`/campaign/:id/output`)
    - Display all deliverables: strategy document, images, videos, ad copy, Campaign JSON
    - Download buttons for individual assets and full Campaign JSON
    - Fetch from `GET /api/campaigns/:id/assets` and `GET /api/campaigns/:id/deliverable`
    - _Requirements: 10.1, 10.2_

- [ ] 21. Integration wiring and end-to-end connection
  - [ ] 21.1 Wire Orchestrator into Express app startup and phase event handlers
    - Create `backend/src/app.ts` that initializes DB, Orchestrator, WorkflowController, WebSocket server, and mounts all routes
    - Ensure `Orchestrator.onWorkflowComplete` calls the correct engine (Discussion/Consensus/Trend/Sample/Production) for each phase
    - Ensure `Orchestrator.blockCampaign` triggers WebSocket `blocked` event
    - _Requirements: 1.2, 9.3, 11.4_

  - [ ] 21.2 Wire Agent_Manager internal invoke endpoint
    - Ensure `POST /api/agent/invoke` (called by n8n nodes) routes to `AgentManager.invokeAgent` and returns persisted `AgentOutput`
    - Ensure WebSocket event is emitted after each discussion-phase agent output is persisted
    - _Requirements: 2.3, 11.3_

  - [ ]* 21.3 Write integration tests for full campaign happy path
    - Mock all AI provider adapters and n8n callbacks
    - Drive a campaign from `POST /api/campaigns` through all phases to `complete`
    - Assert final campaign status, agent output count, asset types, and deliverable bundle
    - _Requirements: 1.2, 2.4, 3.3, 4.3, 5.5, 7.7_

- [ ] 22. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Property tests use fast-check with `numRuns: 100` minimum and must be tagged `// Feature: autonomous-ai-marketing-agency, Property N: <text>`
- Unit tests and property tests are complementary — do not duplicate coverage
- n8n workflow JSONs can be imported directly into a self-hosted n8n instance
- Visual generation providers (Stable Diffusion, Leonardo, Runway, Pika) require API keys configured via environment variables
