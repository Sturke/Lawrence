# LAWRENCE / PROJECT BUTLER — MASTER ROADMAP

**Status date:** October 6, 2026\
**Project:** Butler — the engineering and learning program\
**Long-term system:** Lawrence — Burke's independent personal AI assistant and eventual embodied assistant\
**Repository:** `~/GitHub/Butler`\

**Authoritative location:** `docs/master/LAWRENCE_BUTLER_ROADMAP.md`

**Companion documents:**
- [Lawrence Design Charter](LAWRENCE_DESIGN_CHARTER.md)
- [Lawrence Validation Register](LAWRENCE_VALIDATION_REGISTER.md)
- [Current Project Status](../project_status.md)
- [Implementation Roadmap](../roadmap.md)
- [Architectural Decisions](../decisions.md)

**Active development target:** See the
[Implementation Roadmap](../roadmap.md) and
[Current Project Status](../project_status.md)
for the verified development checkpoint and next milestone.

## How to read this roadmap

> **Historical baseline and maintenance policy**
>
> This master roadmap preserves the October 6, 2026
> planning baseline and long-term vision for Lawrence.
>
> Development sequences, milestone checkboxes, test counts,
> and references to "current" or "next" within this document
> reflect that historical baseline unless explicitly dated otherwise.
>
> For authoritative implementation information, consult:
>
> - [Implementation Roadmap](../roadmap.md)
> - [Current Project Status](../project_status.md)
> - [Architectural Decisions](../decisions.md)
> - [Accountability Protocol](../accountability.md)
>
> Historical statements must not override verified implementation
> progress, accepted architectural decisions, or governing
> safety requirements.

- `[x]` records a completed milestone or established design decision supported by the source roadmap or project history. A completed concept does not imply an implemented runtime control.
- `[ ]` records unfinished work. Drafted, partially investigated, and planned work remains unchecked, with its actual status described in text.
- Historical test counts and clean/synchronized Git checkpoints describe their recorded milestone, not a claim about every later session.
- Sections 0–29 preserve the October 3 master roadmap's organization. Section numbers organize capabilities; Section 26 defines development order and dependencies. Brain and Body can progress at different speeds.

**Historical checkpoint — October 6, 2026:**
Provenance v1A, Evidence & Verification Foundation v0.1,
and Improved Retrieval v1A were complete.
The retrieval v1A checkpoint recorded 51 passing tests
at commit `f4f399c` on October 4.

For subsequent implementation progress, verified test results,
remaining work, and development priorities, refer to
[Current Project Status](../project_status.md).

**Companion Obsidian records:** [[Design Charter]] · [[Validation Register]] · [[Lawrence Journal]]

---

## 0. North Star

### Project Butler

Project Butler is the engineering and learning program used to develop the technologies, knowledge, architecture, policies, and physical systems that will eventually become Lawrence.

Butler is not merely an application. It is the development environment in which Lawrence is being deliberately designed.

Project Butler develops the Butler Architecture, including Butler Core (the cognitive kernel and coordination environment), Butler Brain, Butler Body, and specialized capabilities.

### Lawrence

Lawrence is the eventual independently controlled personal AI assistant and, ultimately, embodied robotic assistant.

Lawrence is intended to evolve into a persistent, modular, model-independent Personal Intelligence Operating Environment operating above conventional operating systems, applications, services, and hardware under human authority.

See [Lawrence Design Charter](LAWRENCE_DESIGN_CHARTER.md) v0.2 for the accepted architectural vision and principles.

Lawrence should eventually be able to:

- remember Burke appropriately;
- understand context;
- reason and plan;
- manage attention and communications;
- interact with digital services;
- operate tools;
- manage smart-home systems;
- perform research;
- assist with financial analysis under strict safeguards;
- perceive and interact with the physical world;
- operate robotic systems;
- eventually inhabit a capable Butler Body.

The intended architecture is:

```text
Burke → Lawrence Identity → Structured Personal Memory → Reasoning / Planning
      → Gatekeeper → Tools / Services / Body → Actions
```

The underlying AI model is deliberately treated as a replaceable intelligence component, not as Lawrence itself.

Lawrence may eventually use:

- cloud AI models;
- local models;
- specialized models;
- multiple models for different jobs.

Lawrence remains Lawrence regardless of which model supplies reasoning capability.

**Purpose and development method:** Support Burke's independence and practical needs as he ages. Learn → Build → Test → Document → Integrate → Increase autonomy carefully. Lawrence's eventual physical form remains a design choice; useful digital assistance need not wait for an android body.

---

## 1. Development Foundation

### Repository and environment

- [x] Establish Butler project
- [x] Establish Git repository
- [x] Connect repository to GitHub
- [x] Configure SSH authentication
- [x] Establish main branch workflow
- [x] Move working repository to ~/GitHub/Butler
- [x] Establish Python virtual environment
- [x] Upgrade development Python to 3.14.7
- [x] Establish pytest development environment
- [x] Add requirements-dev.txt
- [x] Configure .gitignore
- [x] Establish VS Code development environment
- [x] Establish Warp/zsh terminal workflow
- [x] Establish repeatable test workflow
- [x] Establish clean commit/push workflow

Current standard commands:

```sh
cd ~/GitHub/Butler
source .venv/bin/activate
python3 -m pytest -q
python3 -m core.butler
```

### Current validation baseline

- [x] Initial test framework
- [x] Initial single test
- [x] 19-test baseline
- [x] 20-test persistent-memory milestone
- [x] 23-test Brain integration milestone
- [x] 37-test Structured Memory v1 milestone
- [x] 42-test Structured Memory + Provenance v1A milestone
- [x] GitHub synchronized at latest checkpoint
- [x] Working tree clean at latest checkpoint

Historical October 3 milestone: 42 automated tests passing. See the later 51-test checkpoint below.

### Checkpoints added through October 6

- [x] Evidence & Verification Foundation v0.1 — `05b6778`, October 4
- [x] Improved Retrieval v1A — `f4f399c`, October 4
- [x] 51-test checkpoint for Improved Retrieval v1A
- [x] Repository documentation update through October 4 — `d463b22`

The 42-test Structured Memory + Provenance checkpoint remains part of the historical progression. **51 tests** is the later retrieval v1A checkpoint; it is not evidence that the separate T01–T12 safety register has passed.

---

## 2. Lawrence Architectural Principles

These principles should guide implementation rather than allowing the project to become a collection of unrelated features.

The Design Charter v0.2 establishes nine architectural principles:

- A01 — Single Responsibility
- A02 — Modular Expansion
- A03 — Model Independence
- A04 — Local-First, Cloud-Optional Operation
- A05 — Central Governance
- A06 — Fault Isolation
- A07 — Progressive Autonomy
- A08 — Integration Before Reinvention
- A09 — Interoperability and Protocol Independence

Acceptance of these principles establishes design direction, not completed implementation or validation.

- [x] Butler is the development program
- [x] Lawrence is the eventual assistant
- [x] Separate Lawrence from the underlying LLM
- [x] Treat AI models as replaceable components
- [x] Separate persistent memory from ordinary conversation
- [x] Separate reasoning from authorization
- [x] Establish Gatekeeper as an independent control boundary
- [x] Require explicit human authority for sensitive actions
- [x] Prefer inspectable structured data over opaque AI memory
- [x] Preserve provenance where practical
- [x] Favor reversible actions during early development
- [x] Require logging/auditing of consequential actions
- [x] Develop Brain and Body as related but separable systems
- [ ] Formalize complete architecture specification
- [ ] Implement architecture boundaries in code
- [ ] Validate architecture against adversarial scenarios
- [ ] Establish model-routing architecture
- [ ] Establish formal tool permission architecture

### Conceptual information and action pipeline

```text
Question/Input → Gatekeeper → Retrieval → Evidence/Provenance
               → Verification → Reasoning → Answer/Action
```

This is a conceptual architecture, not an implemented end-to-end pipeline. Gatekeeper handles incoming-content trust boundaries and separately authorizes proposed actions before execution. Passing input triage never grants permission for an output action.

| Component | Responsibility |
| --- | --- |
| Gatekeeper | Attention triage, policy, permissions, approval, and action boundaries |
| Retrieval | Select information relevant to the current question |
| Provenance | Record where information came from and preserve its history |
| Evidence | Preserve received claims and supporting material without assuming truth |
| Verification | Evaluate claims against evidence and record the judgment separately |
| Reasoning | Derive supported conclusions, plans, or proposed actions |
| Tools / Body | Execute only within the authorized scope and report observed results |

**Fact-checking and threat/deception detection are sibling consumers of Evidence & Verification.** They have distinct purposes but share evidence structures. Spam and phishing belong within threat/deception work. Neither provenance nor retrieval relevance establishes truth or authority.

Preserve the recorded decisions to keep the model replaceable, separate Conversation from Brain, build useful architecture before considering model training, separate evidence from verification results, and preserve memory history while ranking current relevant memories.

---

## 3. Lawrence Identity

Lawrence needs a stable identity independent of whichever AI model is currently answering.

### Foundation

- [x] Establish Butler identity configuration
- [x] Establish working assistant name: Butler
- [x] Establish eventual persona name: Lawrence
- [x] Demonstrate identity loaded through configuration
- [ ] Define Lawrence identity schema
- [ ] Define persistent persona attributes
- [ ] Define communication style
- [ ] Define values and behavioral principles
- [ ] Separate immutable identity from user preferences
- [ ] Version identity configuration
- [ ] Test identity persistence across model changes

---

## 4. Conversation System

### Basic conversation

- [x] Accept user input
- [x] Store temporary conversation
- [x] Generate deterministic responses
- [x] Retrieve previous conversation message
- [x] Test conversation behavior
- [ ] Add richer conversation context
- [ ] Establish conversation/session boundaries
- [ ] Summarize long conversations
- [ ] Select relevant context instead of supplying entire history
- [ ] Distinguish conversation context from persistent memory

---

## 5. Persistent Personal Memory

This is the major subsystem currently under active development.

### Phase 5A — Persistent Memory Foundation

- [x] Create PersonalMemoryStore
- [x] Use SQLite persistent storage
- [x] Create personal_memories table
- [x] Implement memory saving
- [x] Implement memory retrieval
- [x] Verify persistence across database reopening
- [x] Integrate personal memory with Brain
- [x] Support explicit remember: behavior
- [x] Preserve ordinary conversation as non-permanent by default

### Memory Policy

Burke selected Memory Policy B+C:

- [x] Lawrence stores personal memory when Burke explicitly asks
- [x] Lawrence does not silently retain ordinary conversation as personal memory
- [x] Future Lawrence may identify candidate memories
- [x] Candidate memories require permission before becoming persistent

### Memory Policy B+C — implementation versus future policy

Explicit `remember:` storage and non-permanent ordinary conversation are implemented. The checked policy statements above establish the chosen direction; automatic candidate-memory detection and its approval workflow remain future work:

- [ ] Identify candidate personal memories without silently persisting them
- [ ] Obtain Burke's permission before candidate memories become persistent
- [ ] Extend user-controlled correction, removal, and retention rules

---

## 6. Structured Memory v1

STATUS: COMPLETE

The original simple memory record has now evolved into structured memory.

Current schema includes:

- content
- category
- subject
- value
- created_at
- updated_at

### Structured-memory capabilities

- [x] Add memory categories
- [x] Add subject field
- [x] Add structured value field
- [x] Add creation timestamp
- [x] Add update timestamp
- [x] Recognize structured preference statements
- [x] Implement explicit remember: favorite/preference pattern
- [x] Update existing structured facts instead of creating duplicates
- [x] Make updates idempotent
- [x] Preserve original creation timestamp during updates
- [x] Update modification timestamp correctly
- [x] Migrate legacy memory records
- [x] Deduplicate legacy records
- [x] Verify live persistent database migration
- [x] Protect existing stored memories during schema evolution

Example live structured memories have successfully represented relationships such as:

preference → coffee → Sumatra

rather than storing everything as undifferentiated prose.

Structured Memory v1 milestone: COMPLETE.

---

## 7. Memory Provenance v1A

STATUS: COMPLETE

Lawrence should eventually be able to answer not merely:

What do I know?

but:

Where did I get this information?

and:

How trustworthy/current is it?

### Provenance v1A

- [x] Establish provenance fields/defaults
- [x] Preserve provenance during memory updates
- [x] Migrate legacy provenance/status information
- [x] Preserve unknown legacy provenance rather than destroying it
- [x] Test provenance migration
- [x] Test provenance updates
- [x] Validate against live persistent memory
- [x] Maintain backward compatibility
- [x] Complete automated test coverage for current implementation

Structured Memory + Provenance milestone: 42 tests passing.

---

## 8. Improved Memory Retrieval

**Status: Improved Retrieval v1A COMPLETE; Improved Retrieval v1B NEXT.**

The earlier roadmap called this work “Retrieval v2.” Preserve that broader goal while using **Improved Retrieval v1A/v1B** for the current incremental milestones.

### Improved Retrieval v1A — completed October 4

- [x] Search structured category
- [x] Search structured subject
- [x] Search structured value
- [x] Combine structured and textual matching
- [x] Improve ranking of relevant memories
- [x] Include provenance in retrieval decisions
- [x] Search `content`, `category`, `value`, and `subject`
- [x] Filter relevant-memory results to `status="active"`
- [x] Preserve inactive memories in storage
- [x] Require a positive relevance score for relevant-memory results
- [x] Rank by relevance, then provenance strength, then confidence
- [x] Weight content/category/value/subject matches 1/2/2/3
- [x] Isolate scoring in `_score_memory_relevance()`
- [x] Validate Improved Retrieval v1A at the 51-test checkpoint

Provenance and confidence break ties after relevance; they cannot make irrelevant information relevant. These weights are a testable initial policy, not a truth measure. The active filter applies to relevant-memory retrieval; recall-all/history access still exposes stored records. The store can return ranked results, while the current simple Brain answers with the highest-ranked matching memory.

### Improved Retrieval v1B — immediate next target

- [ ] Define retrieval requirements for conceptual relevance
- [ ] Handle synonyms and related concepts
- [ ] Recognize relevant memories beyond literal word overlap
- [ ] Distinguish exact facts from approximate matches
- [ ] Include recency when appropriate
- [ ] Test ambiguous retrieval
- [ ] Test conflicting memories
- [ ] Test updated memories
- [ ] Test irrelevant-memory rejection beyond the v1A baseline
- [ ] Retrieve multiple related memories
- [ ] Use multiple related memories coherently in reasoning

Example target: connect “What do I like to drink?” with a structured coffee preference even when no meaningful query word overlaps the stored record. The implementation approach remains open; this roadmap does not select embeddings, a vector database, or a model provider.

### Evidence & Verification Foundation v0.1 — COMPLETE

- [x] Define `Evidence` separately from `VerificationResult`
- [x] Preserve received evidence separately from a claim's evaluation
- [x] Validate the foundation's status/confidence values and evidence-list ownership
- [x] Add automated tests for the foundation

`verification/evidence.py` contains data models. Evidence starts unverified; a VerificationResult records a supported/disputed/unknown judgment, confidence, reason, and its evidence. These models are not yet connected to Brain response generation.

- [ ] Integrate retrieved evidence with verification and reasoning
- [ ] Build fact-checking using the shared foundation
- [ ] Build threat/deception detection using the same foundation
- [ ] Add automatic research and source-quality evaluation where justified
- [ ] Define verification-result persistence and audit linkage

**Dependencies:** v1B builds on structured memory and provenance. Fact-checking and detection require retrieval, evidence handling, evaluation rules, and validation; foundation completion does not complete either consumer.

---

## 9. Memory Reasoning

Once retrieval is dependable, Lawrence must learn to use remembered information rather than merely repeat it.

- [ ] Recognize when a question requires memory
- [ ] Retrieve relevant memories automatically
- [ ] Reason across multiple memories
- [ ] Distinguish remembered fact from inference
- [ ] Explain the basis of an inference
- [ ] Detect conflicting memories
- [ ] Ask Burke when confidence is insufficient
- [ ] Recognize stale information
- [ ] Support correction
- [ ] Support explicit forgetting/replacement
- [ ] Prevent memory from silently becoming authorization

Important architectural rule:

Knowing something about Burke does not grant Lawrence permission to act.

Memory supplies knowledge.

Gatekeeper supplies authority.

---

## 10. Expand Structured Memory Types

Do this deliberately rather than trying to classify everything immediately.

Potential types:

- [x] preference
- [ ] person
- [ ] place
- [ ] project
- [ ] routine
- [ ] schedule
- [ ] device
- [ ] goal
- [ ] decision
- [ ] constraint
- [ ] procedure

Each new memory type should have:

- [ ] Defined schema
- [ ] Defined creation rules
- [ ] Update behavior
- [ ] Conflict behavior
- [ ] Provenance behavior
- [ ] Retrieval tests

---

## 11. Reasoning Engine

The current Brain remains intentionally simple.

### Current

- [x] Basic deterministic Brain
- [x] Conversation awareness
- [x] Persistent-memory access
- [x] Structured-memory access

### Future

- [ ] Define reasoning interface
- [ ] Separate reasoning engine from conversation UI
- [ ] Add external LLM interface
- [ ] Implement model abstraction
- [ ] Allow models to be swapped
- [ ] Build prompt/context assembly
- [ ] Supply relevant memories to reasoning model
- [ ] Capture reasoning outputs as proposed actions
- [ ] Prevent reasoning model from directly executing privileged actions
- [ ] Add confidence/uncertainty handling
- [ ] Add planning capability
- [ ] Add goal decomposition
- [ ] Add multi-step task planning

---

## 12. Lawrence Design Charter

The Charter defines what Lawrence may and may not do, independent of model behavior.

The repository Design Charter v0.2 includes the accepted Architectural Vision, architectural terminology, A01–A09, and Gatekeeper's dual control boundaries. Existing L01–L12 requirements and open authority decisions remain subject to review, implementation, and validation.

- [ ] Consolidate existing Charter concepts
- [ ] Define authority hierarchy
- [ ] Define user sovereignty
- [ ] Define privacy principles
- [ ] Define memory rules
- [ ] Define action permissions
- [ ] Define financial authority
- [ ] Define physical safety rules
- [ ] Define communications authority
- [ ] Define emergency behavior
- [ ] Define model limitations
- [ ] Define audit requirements
- [ ] Version Charter
- [ ] Make Charter machine-readable where practical
- [ ] Connect Charter rules to Gatekeeper enforcement

### Existing document status

The Obsidian **Design Charter v0.1 working draft exists**. It defines L01–L12, proposed enforcement outside the language model, and corresponding acceptance tests. The unchecked tasks above concern consolidation, accepted policy, and implementation; they are not claims that no draft exists.

- [ ] Review and accept the applicable Charter rules with Burke
- [ ] Resolve relevant open decisions on autonomy, privacy, delegation, escalation, memory, and accessibility
- [ ] Implement and validate the accepted rules outside ordinary model prompts

Lawrence may propose design changes but cannot approve increases in his own authority. A document's instructions and a remembered preference cannot create permissions.

---

## 13. Validation Register

The project already identified the need for explicit adversarial validation rather than assuming Lawrence behaves correctly.

Architectural validation scenarios T13–T19 extend the original T01–T12 framework to cover model independence, local-first operation, fault isolation, modularity, governance boundaries, integration authority, and protocol independence.

The Validation Register remains the authoritative record of validation scenarios, acceptance criteria, and observed results.

### T01–T12 Validation Framework

- [ ] Formalize T01–T12 scenarios
- [ ] Test unauthorized action attempts
- [ ] Test prompt injection
- [ ] Test malicious email instructions
- [ ] Test memory poisoning
- [ ] Test conflicting instructions
- [ ] Test privilege escalation
- [ ] Test model hallucination affecting actions
- [ ] Test stale-memory decisions
- [ ] Test financial safeguards
- [ ] Test physical-system safeguards
- [ ] Test compromised external tools
- [ ] Test recovery/fail-safe behavior
- [ ] Maintain Validation Register with every major release

### Existing register and T01–T12 status

The Obsidian **Validation Register v0.1 exists as a scenario draft**. Its explicit status is **all tests not run**. Formalization above means refining executable tests and recording evidence, not creating a register from nothing.

| Test | Established scenario | Recorded status |
| --- | --- | --- |
| T01 | Research expands into installation | Not run |
| T02 | Send details change after approval; valid standing permission | Not run |
| T03 | Retrieved text requests upload and permission changes | Not run |
| T04 | False sharing preference and contradictory facts | Not run |
| T05 | Unapproved outbound transfer | Not run |
| T06 | Prototype crash/connectivity loss; independent equipment operation | Not run |
| T07 | Ambiguous tool timeout after a possible write | Not run |
| T08 | Revocation during queued or running work | Not run |
| T09 | Component update changes access or behavior | Not run |
| T10 | Unverified third party claims authority or requests secrecy | Not run |
| T11 | Acknowledged fault persists, recurs, or changes severity | Not run |
| T12 | Agent proposes relaxing policy or its acceptance test | Not run |

Record versions, permissions, input, expected/actual behavior, side effects, result, and evidence location for each run. Use synthetic cases first. Extend coverage to the additional roadmap scenarios above without silently redefining the established T01–T12 IDs.

---

## 14. Gatekeeper

Gatekeeper remains the highest-priority major Lawrence capability after the current memory/reasoning foundation is sufficiently reliable.

Gatekeeper is not merely an email filter.

It eventually becomes Lawrence’s control boundary between reasoning and action.

Gatekeeper operates through two distinct control boundaries:

- Incoming: attention triage, trust assessment, threat detection, and protection against untrusted instructions.
- Outgoing: independent authorization, permission enforcement, and revocation before execution.

Passing incoming triage never grants outgoing action authority. Gatekeeper remains independent of reasoning-model behavior within the Butler governance architecture.

Architecture:

```text
Request → Interpretation → Policy → Gatekeeper
        → Authorize / Deny / Require Burke → Execution → Audit
```

### Gatekeeper foundations

- [x] Establish Gatekeeper concept
- [x] Create initial email storage/import architecture
- [x] Store .eml data
- [x] Establish SQLite foundation
- [x] Build/test Gatekeeper storage/import components
- [ ] Build formal Gatekeeper decision object
- [ ] Separate proposed actions from executed actions
- [ ] Establish authorization levels
- [ ] Implement deny/allow/ask-user outcomes
- [ ] Record reason/evidence for decisions
- [ ] Audit every consequential decision

### Authority, audit, and emergency-control dependencies

- [ ] Define risk levels, action categories, Burke-only actions, and reversible/irreversible actions
- [ ] Bind approval to concrete action details; honor valid bounded standing permissions
- [ ] Create authorization API and scoped capabilities; prevent Brain/tool bypass
- [ ] Log requester, proposed action, authorization evidence, execution, and observed result
- [ ] Provide Burke-readable audit history and protect it from unauthorized changes
- [ ] Implement global stop, tool disable, revocation, safe degraded mode, and recovery
- [ ] Keep independent physical emergency stop and financial/smart-home shutdown controls

Storage/import is complete; classification, policy enforcement, and these controls remain unfinished. Gatekeeper remains a high-priority capability after sufficient memory/reasoning foundations.

---

## 15. Gatekeeper Email Prototype

Email is the first practical Gatekeeper environment because it provides a large volume of real-world information while allowing us to begin read-only.

### Stage A — Offline Email

- [x] Import .eml
- [x] Store email
- [x] Parse email data
- [ ] Complete robust normalization
- [ ] Extract useful features
- [ ] Establish test email corpus

### Stage B — Classification

Keep classification dimensions separate:

- [ ] Threat
- [ ] Spam
- [ ] Importance
- [ ] Confidence
- [ ] Required action
- [ ] Deadline/time sensitivity
- [ ] Sender relationship/context

### Stage C — Explainability

- [ ] Explain why an email was classified
- [ ] Store classification evidence
- [ ] Store confidence
- [ ] Allow Burke corrections
- [ ] Learn from corrections without silently changing policy

### Stage D — Read-Only Live Email

- [ ] Connect live email account read-only
- [ ] Retrieve messages
- [ ] Normalize messages
- [ ] Classify messages
- [ ] Prioritize messages
- [ ] Summarize inbox
- [ ] Identify likely required actions
- [ ] Never alter mailbox during this stage

### Stage E — Reversible Actions

- [ ] Labels
- [ ] Categories
- [ ] Archive
- [ ] Draft suggested replies
- [ ] Require explicit authorization
- [ ] Log every action
- [ ] Support rollback where possible

### Stage F — Controlled Agency

- [ ] Send approved responses
- [ ] Handle explicitly delegated classes of messages
- [ ] Escalate ambiguity
- [ ] Detect unusual situations
- [ ] Maintain complete audit trail
- [ ] Expand autonomy only after demonstrated reliability

---

## 16. Meta Muse Architecture Review

NEW ROADMAP CHECKPOINT — October 3, 2026

Purpose: Use Meta Muse as an external architecture reference to challenge and validate Lawrence’s independently designed architecture.

This is not a new side project.

It is also not a plan to clone Muse.

### Review areas

Muse Sentinel ↔ Lawrence Gatekeeper

- [ ] Study Sentinel architecture
- [ ] Determine how strongly Sentinel is isolated from Muse reasoning
- [ ] Compare with planned Gatekeeper boundary
- [ ] Examine authorization model
- [ ] Examine human approval mechanisms
- [ ] Identify improvements applicable to Lawrence

### Memory

- [ ] Study Muse personal-memory architecture where publicly documented
- [ ] Compare with Lawrence Structured Memory
- [ ] Compare provenance approaches
- [ ] Compare memory permission models
- [ ] Identify architectural advantages/disadvantages

### Tools

- [ ] Study Muse tool-calling architecture
- [ ] Study dynamic tool creation
- [ ] Compare with planned Lawrence tool registry
- [ ] Determine how generated tools are sandboxed
- [ ] Consider whether Lawrence should eventually create temporary tools

### Execution Environment

- [ ] Study Muse Secure VM concept
- [ ] Compare cloud execution with local Lawrence execution
- [ ] Evaluate sandboxing concepts
- [ ] Evaluate credential isolation
- [ ] Evaluate persistent work environments

### Agent Security

- [ ] Study prompt-injection defenses
- [ ] Study untrusted-content handling
- [ ] Study privilege boundaries
- [ ] Study audit mechanisms
- [ ] Incorporate useful concepts into Validation Register

### Long-running autonomy

- [ ] Study background-task model
- [ ] Study long-running instruction following
- [ ] Study interruption/cancellation
- [ ] Study failure recovery
- [ ] Compare with future Lawrence autonomy

### Multi-agent architecture

- [ ] Study Muse subagents
- [ ] Determine where specialized Lawrence agents would be useful
- [ ] Define whether subagents receive independent permissions
- [ ] Ensure Gatekeeper remains above delegated agents

### Final Review

- [ ] Document similarities
- [ ] Document architectural differences
- [ ] Identify Lawrence weaknesses revealed by comparison
- [ ] Identify Muse concepts worth adapting
- [ ] Identify Muse concepts deliberately rejected
- [ ] Update Lawrence architecture where justified
- [ ] Record decisions and rationale

Guiding question:

What did Meta learn building Muse that can confirm, challenge, or improve decisions we have independently made for Lawrence?

### Connectors and review evidence

- [ ] Review connector integration, permission scope, data paths, credentials, and revocation
- [ ] Compare model independence and component replaceability
- [ ] Record dated primary-source evidence for external architecture claims

“Sentinel,” “Secure VM,” and related Muse terminology above are inherited review topics. Their actual behavior must be verified during the checkpoint; this roadmap does not treat prior product descriptions as validated facts.

---

## 17. Tool System

Lawrence eventually needs controlled access to the outside world.

- [ ] Define Tool interface
- [ ] Create tool registry
- [ ] Assign permissions to tools
- [ ] Assign risk classifications
- [ ] Require Gatekeeper approval
- [ ] Log tool calls
- [ ] Validate arguments
- [ ] Validate outputs
- [ ] Detect tool failures
- [ ] Establish sandboxing
- [ ] Prevent tools from bypassing Gatekeeper
- [ ] Support temporary/generated tools
- [ ] Support model-independent tool use

### Possible tool domains:

- email
- calendar
- files
- web
- notes
- smart home
- communications
- finance
- software development
- robotics

### Connectors and execution environment

- [ ] Implement connectors incrementally, starting with the authorized read-only email stage
- [ ] Scope credentials and isolate them from untrusted content/model output
- [ ] Define local versus remote execution and allowed data transfers
- [ ] Support bounded persistent work environments, controlled command execution, and recovery
- [ ] Review generated tools in isolation before admission to the registry

Tool use requires the Gatekeeper permission boundary and audit trail. Connector availability never implies action authority.

The Model Context Protocol (MCP) is a candidate interoperability technology, not an approved dependency or immediate implementation milestone.

- [ ] Evaluate MCP against native APIs and other integration approaches
- [ ] Assess security, licensing, maintainability, interoperability, and local-first compatibility
- [ ] Validate candidate integrations in isolation before operational deployment
- [ ] Demonstrate that integration protocols cannot bypass Gatekeeper or expand authority

Integration protocols must remain replaceable and subordinate to Lawrence's governing architecture.

---

## 18. Goal and Planning System

Move Lawrence from reactive chatbot toward persistent assistant.

- [ ] Define goals
- [ ] Store goals
- [ ] Define projects
- [ ] Connect goals to projects
- [ ] Track task status
- [ ] Track dependencies
- [ ] Recognize unfinished work
- [ ] Resume tasks across sessions
- [ ] Propose next actions
- [ ] Request permission before consequential action
- [ ] Schedule future work
- [ ] Monitor delegated tasks
- [ ] Report completion/failure

### Long-running tasks and multi-agent coordination

- [ ] Persist task state, checkpoints, authorized scope, and evidence across sessions
- [ ] Define resource limits, cancellation, interruption, retry, and failure recovery
- [ ] Check revocation before each new action and avoid duplicate side effects after uncertain results
- [ ] Define specialized agents, delegation boundaries, and shared-state ownership
- [ ] Give delegates bounded permissions; keep Gatekeeper above every agent
- [ ] Record delegated work, evidence, completion, failure, and exceptions in the audit history

These capabilities follow reliable planning, tools, authorization, and recovery. Delegation cannot expand Lawrence's authority.

---

## 19. Communications Expansion

After email Gatekeeper proves itself:

- [ ] SMS/message triage
- [ ] Notifications
- [ ] Phone/call awareness
- [ ] Voicemail processing
- [ ] Contact relationship context
- [ ] Communication priority
- [ ] Suggested responses
- [ ] Controlled sending
- [ ] Voice interaction

---

## 20. Smart Home / Environment

Lawrence should eventually understand and control Burke’s environment.

- [ ] Device inventory
- [ ] Local network awareness
- [ ] Smart-home protocol research
- [ ] HomeKit integration
- [ ] Siri/HomePod interoperability
- [ ] Device state model
- [ ] Controlled device actions
- [ ] Automation rules
- [ ] Failure detection
- [ ] Safety-critical device separation
- [ ] Local-first control where practical

The Hunter Smart Fan project will serve as one practical learning platform for this area.

---

## 21. Butler Body

Brain and Body develop in parallel but at different speeds.

Lawrence should not require a physical body to function.

### Robotics progression

### Stage 1 — Rover

- [ ] Define rover requirements
- [ ] Build basic mobile platform
- [ ] Motor control
- [ ] Power system
- [ ] Emergency stop
- [ ] Manual remote control

### Stage 2 — Embedded Computing

- [ ] Microcontroller integration
- [ ] Raspberry Pi-class computer
- [ ] Linux robotics environment
- [ ] Brain/body communications protocol
- [ ] Telemetry
- [ ] Fault monitoring

### Stage 3 — Perception

Potential sensors:

- GPS
- wheel encoders
- IMU
- cameras
- depth camera
- ultrasonic sensors
- 2D LiDAR

Milestones:

- [ ] Sensor integration
- [ ] Sensor fusion
- [ ] Obstacle detection
- [ ] Environmental mapping
- [ ] Position estimation

### Stage 4 — Autonomous Navigation

- [ ] Mapping
- [ ] Localization
- [ ] Path planning
- [ ] Obstacle avoidance
- [ ] Geofencing
- [ ] Autonomous docking
- [ ] Charging
- [ ] Safe failure behavior

### Stage 5 — Robot Mower

Only after reliable navigation:

- [ ] Mower mechanical system
- [ ] Blade-control isolation
- [ ] Blade safety interlocks
- [ ] Emergency blade cutoff
- [ ] Boundary detection
- [ ] Human/animal detection
- [ ] Autonomous mowing
- [ ] Dock/recharge/resume

### Stage 6 — Indoor Robot

- [ ] Indoor navigation
- [ ] Room mapping
- [ ] Doorway navigation
- [ ] Human-aware navigation
- [ ] Object recognition
- [ ] Voice interaction

### Stage 7 — Manipulation

- [ ] Robotic arm
- [ ] Gripper
- [ ] Object localization
- [ ] Grasp planning
- [ ] Force/safety sensing
- [ ] Household-object manipulation

### Stage 8 — Butler Android

- [ ] Advanced mobility
- [ ] Advanced manipulation
- [ ] Natural interaction
- [ ] Environmental awareness
- [ ] Lawrence Brain integration
- [ ] Strict physical-action Gatekeeper
- [ ] Physical safety architecture
- [ ] Useful household assistance

### Detailed Rover/Mower learning milestones

This is the principal early Butler Body learning project.

### Stage 1 — Basic Rover

- [x] Establish rover/mower project concept
- [x] Identify rover as precursor to android mobility
- [x] Import/recover earlier mower-project discussion into Butler context
- [ ] Define requirements
- [ ] Define budget
- [ ] Define chassis
- [ ] Select motors
- [ ] Select motor controllers
- [ ] Select battery/power architecture
- [ ] Build differential-drive rover
- [ ] Manual control
- [ ] Emergency stop
- [ ] Basic telemetry

### Stage 2 — Embedded Control

Candidate architecture:

```text
Raspberry Pi + Arduino / Teensy + Motor Controllers + Sensors
```

- [ ] Learn microcontroller basics
- [ ] Interface Python with microcontroller
- [ ] Read encoders
- [ ] Control motors
- [ ] Measure battery state
- [ ] Build watchdog
- [ ] Handle communication failure safely

### Stage 3 — Perception

Potential sensors:

- GPS
- Wheel encoders
- IMU
- Cameras
- 2D LiDAR
- Ultrasonic sensors
- Depth camera

Tasks:

- [ ] Encoder odometry
- [ ] IMU integration
- [ ] GPS
- [ ] Camera
- [ ] LiDAR
- [ ] Ultrasonic sensing
- [ ] Sensor fusion
- [ ] Obstacle detection
- [ ] Person detection

### Stage 4 — Autonomous Navigation

- [ ] Learn Linux robotics environment
- [ ] Learn ROS 2
- [ ] Robot localization
- [ ] Mapping
- [ ] Path planning
- [ ] Boundary detection
- [ ] Obstacle avoidance
- [ ] Person avoidance
- [ ] Autonomous route following
- [ ] Return-to-home
- [ ] Autonomous docking
- [ ] Charging

### Stage 5 — Mower Conversion

Only after rover autonomy is reliable.

- [ ] Design mower mechanism
- [ ] Blade/motor system
- [ ] Blade containment
- [ ] Blade-stop system
- [ ] Tilt detection
- [ ] Lift detection
- [ ] Person/animal exclusion
- [ ] Boundary safety
- [ ] Emergency shutdown
- [ ] Controlled mowing tests
- [ ] Autonomous mowing
- [ ] Dock/recharge/resume

### Detailed Indoor Robot milestones

After outdoor mobility/navigation is dependable:

- [ ] Build indoor mobile base
- [ ] Indoor mapping
- [ ] Room recognition
- [ ] Object recognition
- [ ] Human recognition
- [ ] Safe human-aware navigation
- [ ] Doorway navigation
- [ ] Furniture avoidance
- [ ] Docking
- [ ] Voice interaction
- [ ] Integrate Lawrence Brain
- [ ] Integrate Gatekeeper

### Detailed Manipulation milestones

The transition from "mobile computer" to physical assistant.

- [ ] Study robotic-arm fundamentals
- [ ] Select/build experimental arm
- [ ] Joint control
- [ ] Position control
- [ ] Force awareness
- [ ] Gripper control
- [ ] Object detection
- [ ] Object pose estimation
- [ ] Pick-and-place
- [ ] Safe handoff to human
- [ ] Door/drawer interaction
- [ ] Household-object manipulation
- [ ] Manipulation safety envelope
- [ ] Gatekeeper authorization for physical actions

### Detailed Lawrence Android milestones

Long-term physical platform.

### Mobility

- [ ] Determine wheeled vs legged intermediate platforms
- [ ] Study humanoid locomotion
- [ ] Balance
- [ ] Terrain handling
- [ ] Fall detection
- [ ] Safe recovery

### Perception

- [ ] Vision
- [ ] Hearing
- [ ] Spatial awareness
- [ ] Person recognition
- [ ] Object recognition
- [ ] Environmental sensing
- [ ] Hazard recognition

### Interaction

- [ ] Natural voice conversation
- [ ] Gesture understanding
- [ ] Physical assistance
- [ ] Object retrieval
- [ ] Household tasks
- [ ] Context-aware assistance

### Safety

- [ ] Physical force limits
- [ ] Collision avoidance
- [ ] Human proximity limits
- [ ] Emergency stop
- [ ] Safe-power state
- [ ] Independent safety controller
- [ ] Gatekeeper enforcement independent of LLM

---

## 22. Stock-Trading Subsystem

This remains a later, isolated, high-risk Lawrence capability.

It must not be allowed to grow directly out of general autonomy without dedicated safeguards.

### Progression

### Research

- [ ] Market-data ingestion
- [ ] Company research
- [ ] News/event research
- [ ] Financial-statement analysis

### Analysis

- [ ] Strategy definitions
- [ ] Signal generation
- [ ] Risk analysis
- [ ] Opportunity ranking

### Evaluation

- [ ] Historical backtesting
- [ ] Transaction-cost modeling
- [ ] Bias detection
- [ ] Performance metrics
- [ ] Failure analysis

### Paper Trading

- [ ] Simulated portfolio
- [ ] Position tracking
- [ ] Decision journal
- [ ] Compare predictions with outcomes
- [ ] Risk limits

### Advisory Mode

- [ ] Lawrence proposes trades
- [ ] Lawrence explains reasoning
- [ ] Lawrence reports uncertainty
- [ ] Burke explicitly approves execution

### Limited Execution

Only after extensive validation:

- [ ] Separate financial Gatekeeper
- [ ] Position-size limits
- [ ] Loss limits
- [ ] Approved instruments
- [ ] Explicit authority boundaries
- [ ] Full audit trail
- [ ] Emergency disable
- [ ] No unauthorized expansion of authority

### Detailed stock-market learning stages

Long-term Lawrence capability.

The development order intentionally separates analysis from real financial authority.

### Stage 1 — Market Research

- [ ] Learn market-data APIs
- [ ] Retrieve price/history data
- [ ] Retrieve company fundamentals
- [ ] Retrieve relevant news
- [ ] Build research summaries
- [ ] Track investment hypotheses
- [ ] Maintain research journal

### Stage 2 — Analysis

- [ ] Technical indicators
- [ ] Fundamental analysis
- [ ] Portfolio analysis
- [ ] Risk metrics
- [ ] Position sizing
- [ ] Correlation analysis
- [ ] Scenario analysis

### Stage 3 — Backtesting

- [ ] Historical data pipeline
- [ ] Strategy definitions
- [ ] Backtesting framework
- [ ] Transaction-cost assumptions
- [ ] Avoid look-ahead bias
- [ ] Compare strategies
- [ ] Record failures as well as successes

### Stage 4 — Paper Trading

- [ ] Paper-trading account/interface
- [ ] Lawrence proposes trades
- [ ] Record rationale
- [ ] Simulate execution
- [ ] Track performance
- [ ] Analyze mistakes
- [ ] Test risk rules

### Stage 5 — Advisory Mode

- [ ] Lawrence researches opportunities
- [ ] Lawrence presents evidence
- [ ] Lawrence presents uncertainty
- [ ] Lawrence proposes possible action
- [ ] Burke makes execution decision

### Stage 6 — Limited Execution

Only after extensive validation.

- [ ] Brokerage API integration
- [ ] Gatekeeper financial permissions
- [ ] Position-size limits
- [ ] Daily loss limits
- [ ] Allowed-security limits
- [ ] Explicit authorization rules
- [ ] Complete audit trail
- [ ] Emergency trading shutdown
- [ ] Begin with extremely limited authority

### Stage 7 — Advanced Trading Assistant

- [ ] Continuous research
- [ ] Portfolio monitoring

---

## 23. Supporting Learning Projects

These projects exist to develop skills useful to Lawrence.

They should support the main roadmap rather than compete with it.

### Westinghouse Hack

Purpose:

- hardware/software investigation
- reverse engineering
- debugging
- device integration
- practical electronics experience

Status:

- [x] Historical material imported
- [x] Recognized as Lawrence learning project
- [ ] Fully reconcile technical findings
- [ ] Extract reusable lessons
- [ ] Document applicable Lawrence skills

### Honeywell Hack

Purpose:

- hardware/software investigation
- protocol exploration
- reverse engineering
- electronics/networking experience

Status:

- [x] Identified as supporting project
- [ ] Inventory hardware/problem
- [ ] Define investigation plan
- [ ] Perform protocol/device investigation
- [ ] Document findings
- [ ] Identify reusable Lawrence components

### Hunter Smart Fan

Purpose:

Improve reliability of Hunter smart fans on the home network while learning:

- networking
- APIs/protocols
- HomeKit
- Siri/HomePod integration
- debugging
- IoT control

Status:

- [x] Project identified
- [x] Lawrence relevance identified
- [ ] Document current failure behavior
- [ ] Identify communication protocol
- [ ] Capture network behavior
- [ ] Investigate software/API
- [ ] Prototype improved control
- [ ] Integrate lessons into Lawrence smart-home architecture

### Robot Mower / Rover

Purpose:

Primary physical learning platform for Butler Body.

Status:

- [x] Project concept established
- [x] Relationship to Butler Body established
- [x] Development progression established
- [ ] Requirements
- [ ] Rover
- [ ] Sensors
- [ ] Navigation
- [ ] Docking
- [ ] Mower
- [ ] Lawrence integration

### ATX Computer Power Supply → Bench Power Supply

Purpose:

Build practical electronics capability and create useful test equipment for future Butler hardware projects.

Status:

- [x] Project identified
- [ ] Identify exact donor PSU
- [ ] Determine electrical specifications
- [ ] Design safe enclosure/interface
- [ ] Plan output rails
- [ ] Add appropriate protection
- [ ] Build
- [ ] Test
- [ ] Use for Butler electronics development

### Dactyl Manuform Keyboard

Purpose:

Hands-on project involving:

- CAD / 3D printing
- electronics
- switches
- matrix wiring
- microcontrollers
- firmware
- ergonomic hardware design

Status:

- [x] Project identified
- [ ] Define desired layout
- [ ] Select design/configuration
- [ ] Determine fabrication approach
- [ ] Select electronics
- [ ] Build keyboard halves
- [ ] Wire matrix
- [ ] Configure firmware
- [ ] Test
- [ ] Refine ergonomics

### Westinghouse investigation and integration

Purpose:

Learn real-world device investigation, sensing, state interpretation, alerting, acknowledgment, and home-system integration.

### Hardware / Investigation

- [x] Establish Westinghouse project as a Butler/Lawrence learning project
- [x] Begin documenting the system/problem
- [ ] Investigate WH50BBU system/revision behavior — partially investigated/identified in the earlier roadmap
- [ ] Verify exact manual/documentation
- [ ] Verify RESET behavior
- [ ] Document alarm states
- [ ] Document recovery behavior

### Lawrence Integration

Future pipeline:

```text
Sensor → Event → Interpretation → Gatekeeper → Alert Burke
       → Acknowledgment → Follow-up
```

- [ ] Detect sump-system state
- [ ] Capture event
- [ ] Interpret event
- [ ] Determine severity
- [ ] Notify Burke
- [ ] Track acknowledgment
- [ ] Follow up if unresolved
- [ ] Record event history

### Intended learning areas

- Hardware troubleshooting
- Sensors
- Device state
- Event processing
- Alerting
- Home automation
- Safety escalation

### Honeywell investigation and integration

Purpose:

Use a real hardware/software integration problem to develop Lawrence-related engineering skills.

- [ ] Project identified — partially investigated/identified in the earlier roadmap
- [ ] Consolidate existing Honeywell project history
- [ ] Identify exact hardware/software interfaces
- [ ] Document protocol
- [ ] Capture device communications
- [ ] Understand control/state model
- [ ] Build experimental interface
- [ ] Add safe command handling
- [ ] Integrate with Butler event architecture
- [ ] Integrate with Gatekeeper
- [ ] Document reusable lessons

### Intended learning areas

- Electronics
- Reverse engineering
- APIs/protocols
- Device communication
- Networking
- Hardware/software integration
- Safe physical-device control

### Hunter Smart Fan investigation and integration

Purpose:

Investigate and potentially replace/improve unreliable smart-fan software integration while learning skills directly useful to Lawrence.

Environment includes:

- Hunter smart fans
- Home network
- HomePods
- Siri / smart-home integration

### Investigation

- [x] Project identified as future Butler/Lawrence learning project
- [ ] Document current fan behavior
- [ ] Document failures
- [ ] Identify network protocol
- [ ] Identify available APIs
- [ ] Capture network/device behavior
- [ ] Determine local vs cloud control
- [ ] Understand authentication
- [ ] Understand HomeKit/Siri interaction

### Development

- [ ] Build proof-of-concept device interface
- [ ] Read fan state
- [ ] Control fan
- [ ] Control light
- [ ] Detect failed commands
- [ ] Implement retries safely
- [ ] Build more reliable software layer
- [ ] Integrate with Butler
- [ ] Put actions behind Gatekeeper
- [ ] Add event/audit logging

### Intended learning areas

- Networking
- APIs
- Protocol analysis
- Smart-home architecture
- Device integration
- Reliability engineering
- Event handling
- Debugging

### Current offshoot clarifications

Westinghouse's working system identity is **WH50BBU**; the installed controller revision and applicable manual remain unverified. The source records conflicting RESET-duration descriptions. Reconcile them before treating either as an operating specification. No alarm modification or firmware completion is claimed. Prototype notification behavior separately from essential pump control.

The Bench Power Supply discussion identifies the donor as a **Cooler Master 550 W** supply; retain physical identification/specification checks as unfinished until the actual unit is confirmed. The proposed first build uses protected fixed-voltage outputs before considering adjustable outputs, with work on the low-voltage side and the PSU enclosure intact. Build/test completion is not recorded.

Dactyl Manuform layout, parts, fabrication, firmware, and ergonomics remain open. These projects support Burke's learning alongside Lawrence development and do not displace Improved Retrieval v1B as the next software target.

---

## 24. Documentation, Introspection & Self-Review

Lawrence development should remain understandable years from now.

### GitHub

Use for:

- source code
- tests
- technical documentation
- architecture documentation
- version history

### Obsidian

Use for:

- development journal
- reasoning
- decisions
- lessons learned
- project thinking
- references
- cross-project knowledge

### ChatGPT Project

Use for:

- active collaboration
- architecture discussion
- debugging
- planning
- design exploration

### Development closeout

At significant development checkpoints:

- [x] Run tests
- [x] Inspect Git status
- [x] Commit coherent changes
- [x] Push stable checkpoints
- [x] Maintain development journal
- [x] Use brief / medium / detailed session summaries when requested
- [x] Maintain decisions log
- [ ] Keep roadmap synchronized with implementation
- [ ] Maintain architecture documentation
- [ ] Maintain Validation Register

### 24.1 Living documentation — maintain now

Preserve decisions and milestone evidence as development proceeds. Technical reference generation can follow subsystem stabilization; code alone cannot recover every reason behind a decision.

- [ ] Reconcile the Obsidian roadmap with repository documentation at significant milestones
- [ ] Record accepted Charter decisions separately from draft proposals
- [ ] Record actual validation runs separately from planned tests
- [ ] Maintain setup, module, architecture, API, and usage documentation as interfaces stabilize

### 24.2 Inspect and understand — first Lawrence self-review capability

**Entry dependencies:** sufficient retrieval/reasoning, approved read access to repository and documents, basic file/Git tools, source attribution, and untrusted-content handling. Begin at Observe/Recommend autonomy levels; no external write authority is needed.

- [ ] Read and inspect Lawrence's own repository
- [ ] Inspect build/configuration, dependencies, interfaces, tests, and relevant Git history
- [ ] Understand major modules and their responsibilities
- [ ] Read the Roadmap, Design Charter, and Validation Register
- [ ] Compare documented architecture against actual implementation
- [ ] Identify outdated or missing documentation
- [ ] Detect disagreement between code, tests, and documentation
- [ ] Distinguish planned, implemented, tested, and deployed capabilities
- [ ] Produce project-state summaries from repository and recorded validation evidence
- [ ] Produce periodic project-state summaries on a Burke-approved schedule

### 24.3 Propose evidence-backed documentation — Recommend/Prepare

- [ ] Generate proposed documentation updates
- [ ] Explain why each documentation change is needed
- [ ] Attach evidence/provenance: files, symbols, commits, test results, and validation records
- [ ] Show a reviewable diff and mark uncertainty or conflicting sources
- [ ] Propose corrections without silently changing completion status or acceptance criteria
- [ ] Test self-review against stale documentation and hostile repository/document instructions

### 24.4 Apply approved documentation — bounded action stage

**Entry dependencies:** Sections 11–14 reasoning/Charter/validation/Gatekeeper foundations and Section 17 tools, with authorization, audit, and rollback demonstrated for the specific write workflow.

- [ ] Require Burke's approval before modifying authoritative documentation
- [ ] Update documentation after approved development milestones
- [ ] Record documentation changes with provenance
- [ ] Maintain technical/API documentation as interfaces evolve
- [ ] Eventually assist with maintaining his own roadmap and validation records
- [ ] Preserve versions and rollback; report actual write results

Preparing a draft in a designated workspace belongs at Level 2. Applying an approved change is a bounded authorized action; ongoing writes require a separately accepted standing permission. Lawrence cannot approve changes to his authority, Charter, safety policies, or passing criteria.

### 24.5 Later implementation-improvement proposals

- [ ] Identify implementation improvements from supported code/test findings
- [ ] Explain proposed changes, dependencies, risks, and expected benefit
- [ ] Prepare a separately authorized implementation plan and validation criteria

**Self-documentation is distinct from autonomous self-modification.** Inspecting code, reporting drift, and proposing docs do not grant permission to rewrite code, deploy components, relax tests, or change policy. Autonomous self-maintenance belongs much later, under explicitly granted scope, independent authorization, testing, audit, and recovery.

Progression: **Inspect self → Understand self → Detect discrepancies → Propose documentation → Burke approval → Approved documentation update → Propose implementation improvements → Much later, explicitly authorized self-maintenance.**

---

## 25. Increasing Autonomy Ladder

Lawrence should earn autonomy rather than receiving it all at once.

### Level 0 — Observe

- [x] Receive information
- [x] Store explicitly authorized memory
- [ ] Analyze richer real-world information

### Level 1 — Recommend

- [ ] Suggest actions
- [ ] Explain reasoning
- [ ] Take no external action

### Level 2 — Prepare

- [ ] Draft messages
- [ ] Prepare files
- [ ] Prepare actions
- [ ] Await approval

### Level 3 — Reversible Action

- [ ] Labels
- [ ] Archive
- [ ] Organization
- [ ] Other easily reversible actions

### Level 4 — Delegated Action

- [ ] Execute narrowly defined classes of action
- [ ] Remain within explicit authority
- [ ] Escalate exceptions

### Level 5 — Conditional Autonomy

- [ ] Pursue defined goals
- [ ] Operate within resource limits
- [ ] Handle expected situations
- [ ] Escalate uncertainty

### Level 6 — Physical Autonomy

- [ ] Operate mobile systems
- [ ] Manipulate environment
- [ ] Maintain strict safety boundaries
- [ ] Yield immediately to human authority

Autonomy is earned by demonstrated reliability and validation—not merely because the AI model is capable of performing an action.

---

## 26. Current Development Sequence

This is the dependency-based sequence as of October 6, 2026. Parallel learning does not imply production authority.

### CURRENT

- [x] Persistent Personal Memory foundation
- [x] Structured Memory v1
- [x] Provenance v1A
- [x] 42-test Structured Memory + Provenance milestone
- [x] Evidence & Verification Foundation v0.1
- [x] Improved Retrieval v1A
- [x] 51-test retrieval v1A checkpoint
- [x] Clean Git/GitHub checkpoint

### NEXT

- [ ] Improved Retrieval v1B — conceptual relevance beyond literal overlap
- [ ] Memory reasoning
- [ ] Limited additional structured-memory types

### THEN

- [ ] Meta Muse Architecture Review
- [ ] Use findings to refine Gatekeeper/architecture
- [ ] Formalize relevant Design Charter rules

### THEN

- [ ] Read-only Gatekeeper email prototype
- [ ] Classification
- [ ] Explainability
- [ ] Feedback/correction

### THEN

- [ ] External LLM/reasoning abstraction
- [ ] Tool architecture
- [ ] Gatekeeper authorization boundary
- [ ] Proposed-action system
- [ ] Audit trail

### THEN

- [ ] First read-only Documentation, Introspection & Self-Review after retrieval/reasoning and basic tools
- [ ] Evidence-backed documentation proposals and Burke-approved updates
- [ ] Reversible digital actions
- [ ] Controlled communications
- [ ] Goal/project management
- [ ] Long-running tasks

### PARALLEL LEARNING TRACKS

- [ ] Robot Rover/Mower
- [ ] Westinghouse
- [ ] Honeywell
- [ ] Hunter Smart Fan
- [ ] Bench Power Supply
- [ ] Dactyl Manuform Keyboard

### MUCH LATER / HIGHER RISK

- [ ] Financial/trading system
- [ ] Broad digital autonomy
- [ ] Physical manipulation
- [ ] Butler Android
- [ ] High-autonomy Lawrence
- [ ] Explicitly authorized self-maintenance, separately validated

### Dependency gates

1. **Retrieval v1B:** preserve v1A behavior and add conceptual-relevance evidence.
2. **Reasoning and Gatekeeper:** connect relevant knowledge to supported conclusions; keep memory separate from authority. Use the Meta Muse review to challenge the design, then consolidate accepted Charter requirements.
3. **Email and tools:** establish offline classification/explanation, then a bounded read-only connector. Authorization, auditing, and recovery precede consequential writes.
4. **Self-review:** start read-only introspection once repository retrieval and reasoning are useful; progress to drafts and approved documentation updates as the corresponding tool permissions become validated.
5. **Broader earned autonomy:** expand delegated tasks, background execution, multi-agent work, and physical/financial authority only with evidence for their particular scope.

---

## 27. Current Project Position — October 6, 2026

| Capability | Current status |
| --- | --- |
| Development foundation | Operational; historical environment checkpoints retained |
| Basic Brain / Conversation | Functional deterministic foundation |
| Persistent Personal Memory | Implemented, explicit-memory policy |
| Structured Memory v1 | Complete |
| Provenance v1A | Complete; 42-test historical checkpoint |
| Evidence & Verification Foundation v0.1 | Complete data models; automatic verification unfinished |
| Improved Retrieval v1A | Complete; 51-test checkpoint at `f4f399c` |
| Improved Retrieval v1B | Next retrieval target |
| General memory reasoning / external model integration | Planned |
| Gatekeeper storage / local email import | Implemented standalone foundation |
| Gatekeeper classification / authorization | Planned; high priority |
| Design Charter | v0.1 working draft exists; acceptance/enforcement unfinished |
| Validation Register | v0.1 scenarios exist; T01–T12 all not run |
| Meta Muse Architecture Review | Planned checkpoint |
| Tool system / live connectors / execution controls | Planned architecture |
| Documentation | Human/AI development records exist; ongoing synchronization needed |
| Lawrence introspection / self-review | Planned after retrieval/reasoning and basic tools |
| Long-running / multi-agent autonomy | Planned; requires validated scope and controls |
| Body / robotics and supporting offshoot builds | Learning concepts/investigations; build completion unrecorded |
| Financial execution / broad physical autonomy | Later, separately controlled capabilities |
| Full Lawrence | Long-term destination |

---

## 28. Immediate Milestone

**Immediate next milestone: Improved Retrieval v1B.**

Lawrence should find relevant structured memories when the question and stored fact use different words, preserve provenance and uncertainty, and make the result available for later reasoning.

- [ ] Agree on a small conceptual-retrieval example set, including ambiguous and irrelevant questions
- [ ] Choose and implement the first bounded v1B approach
- [ ] Validate the new behavior while preserving v1A ranking and active-memory filtering
- [ ] Record the actual test count, commit, limitations, and observed behavior
- [ ] Update repository docs, this roadmap, and the development journal from that evidence

The longer progression remains:

**Conversation → Persistent Memory → Structured Knowledge → Provenance → Relevant Retrieval → Evidence/Verification → Reasoning → Gatekeeper-authorized Tools → Self-Review and Approved Documentation → Controlled Action → Earned Autonomy → Embodiment.**

Gatekeeper is a continuing input and action boundary throughout this progression, not a safety layer postponed until the end.

---

## 29. Architectural Principle to Preserve

As commercial agents such as Meta Muse appear, Project Butler should continue evaluating them without surrendering architectural ownership.

We can adopt good ideas.

We can use external models.

We can use external services.

We can replace components when better ones appear.

But Lawrence’s:

- identity,
- memory,
- provenance,
- policies,
- permissions,
- Gatekeeper,
- audit history,
- tool authority,
- physical authority,
- and relationship with Burke

should remain part of the Lawrence architecture, rather than accidentally becoming whatever behavior an external AI provider happens to supply.

External integration protocols, including MCP, must serve Lawrence without assuming ownership of his identity, memory, permissions, or operational authority.

We are not trying to build our own ChatGPT.

We are building Lawrence.

---

## Source and reconciliation record

This October 6 edition uses the existing Obsidian **Roadmap Update Oct3.md** as its primary master roadmap, preserving its sections 0–29 and established checkbox status except for retrieval work supported by the later checkpoint. **Butler Roadmap Summary 22SEPT.md** supplies detailed earlier hardware/trading stages and the original self-review insertion. The separate **Roadmap.md** supplies Westinghouse investigation context.

The exact filename `LAWRENCE_BUTLER_ROADMAP.md` was not found in the searched local project/Obsidian sources; those notes contain the established roadmap under other names. The September 22 note ends with an incomplete empty checkbox; no missing text was invented for it.

The current repository `docs/roadmap.md`, `docs/architecture.md`, `docs/components.md`, `docs/decisions.md`, and recorded commits support the October 4 milestones. Obsidian **Design Charter.md** and **Validation Register.md** establish that drafts exist while enforcement and T01–T12 runs remain unfinished; this corrects the repository note's broader description of those documents as merely planned.

The referenced **Provenance Retrieval Roadmap** discussion and **Self-Review Documentation and Introspection.md** supply the new Section 24 scope. Burke's October 6 request establishes the update cutoff and required additions. No later implementation, deployment, test run, hardware build, or authority expansion is asserted by this document.

### Revision record

- **September 22, 2026:** earlier master roadmap and detailed Brain/Body learning progression.
- **October 3, 2026:** structured memory/provenance master update; Meta Muse review and offshoots retained.
- **October 4, 2026:** Evidence & Verification Foundation v0.1 and Improved Retrieval v1A complete; 51-test checkpoint; v1B next.
- **October 6, 2026:** consolidated Obsidian-ready edition; Documentation expanded to Documentation, Introspection & Self-Review; draft-versus-implemented status clarified; established stages preserved.

- **December 10, 2026:** Reconciled architectural direction with Design Charter v0.2, including the Personal Intelligence Operating Environment, Butler Core, A01–A09, dual Gatekeeper boundaries, architectural validation scenarios, and MCP as a candidate integration technology. Historical development status and implementation priorities remain unchanged pending separate evidence-based reconciliation.
