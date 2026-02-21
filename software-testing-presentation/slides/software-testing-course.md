---
marp: true
theme: default
paginate: true
size: 16:9
title: Software Testing - Complete Professional Programme
description: Muchuo's Centre For Training and Development
footer: "© Muchuo's Centre For Training and Development"
style: |
  section {
    font-family: "Segoe UI", Arial, sans-serif;
    font-size: 27px;
    color: #f4f7ff;
    background-color: #0b1f3a;
    background-image:
      linear-gradient(135deg, rgba(255, 255, 255, 0.05) 0%, rgba(255, 255, 255, 0) 45%),
      repeating-linear-gradient(
        60deg,
        rgba(212, 175, 55, 0.12) 0px,
        rgba(212, 175, 55, 0.12) 1px,
        rgba(0, 0, 0, 0) 1px,
        rgba(0, 0, 0, 0) 24px
      );
    padding: 58px 72px 72px 72px;
  }
  section::before {
    content: "Muchuo's CTD";
    position: absolute;
    top: 16px;
    right: 24px;
    font-size: 16px;
    letter-spacing: 0.08em;
    border: 1px solid rgba(212, 175, 55, 0.75);
    border-radius: 6px;
    padding: 5px 10px;
    color: #d4af37;
    background: rgba(11, 31, 58, 0.7);
  }
  h1, h2, h3 {
    color: #d4af37;
  }
  strong {
    color: #ffe28c;
  }
  code, pre {
    font-size: 0.78em;
  }
  table {
    font-size: 0.72em;
  }
  table th {
    background: #d4af37;
    color: #0b1f3a;
  }
  table td {
    background: rgba(255, 255, 255, 0.08);
  }
  section.section {
    text-align: center;
    justify-content: center;
  }
  section.section h1, section.section h2 {
    color: #ffe28c;
  }
---

# Software Testing
## Complete Professional Programme

Muchuo's Centre For Training and Development  
Instructor: **Kevin K.**

<!--
Explanation script: Welcome learners and position this as a job-ready programme.
Real-world example: Mention how structured testing prevented release failures in fintech.
Common mistakes: Jumping into tools before understanding workflow and quality goals.
Engagement question: What testing challenge do you face most right now?
-->

---

## Programme Promise

- Instructor-led and practice-driven
- Manual + automation tracks
- Real project workflow from idea to release
- Industry tools used in class
- Assessments, labs, and capstone delivery

<!--
Explanation script: Explain that this is a complete system, not isolated theory.
Real-world example: Teams that combine process and tooling ship more reliable products.
Common mistakes: Treating testing as a last-day activity.
Engagement question: Which promise is most valuable to your current role?
-->

---

## How This Course Runs

| Format | What Happens |
| --- | --- |
| Live Sessions | Concepts, whiteboarding, demos |
| Guided Labs | Hands-on tasks with coaching |
| Studio Hours | Bug triage and framework support |
| Reviews | Demo, feedback, and release readiness |

<!--
Explanation script: Set expectations for cadence, interaction, and accountability.
Real-world example: Weekly demo rituals improve delivery confidence.
Common mistakes: Waiting until deadline week to start practicals.
Engagement question: Which learning format helps you most?
-->

---

## Master Curriculum Map

1. Introduction and software basics
2. Testing fundamentals
3. Tool stack and environments
4. Methodologies and delivery models
5. API testing track
6. UI testing track
7. Test case design and quality reporting
8. Azure DevOps workflow and bug management
9. Practical exercises and portfolio
10. Automation foundations and framework design

<!--
Explanation script: Walk through the modules and show the progression logic.
Real-world example: Hiring managers value breadth plus one deep specialization.
Common mistakes: Skipping foundation modules and struggling later.
Engagement question: Which module do you most want to master first?
-->

---

## Learning Outcomes

By completion, learners can:

- Design robust test cases and suites
- Test APIs and UIs professionally
- Manage work items in Azure DevOps
- Report and triage defects effectively
- Build starter automation frameworks
- Present demo-ready quality evidence

<!--
Explanation script: Tie outcomes to daily responsibilities in QA and software teams.
Real-world example: A clear test strategy reduces escaped defects in production.
Common mistakes: Measuring success by test count instead of risk coverage.
Engagement question: Which outcome is most important for your career goals?
-->

---

## Delivery Timeline (Example)

```text
Week 1-2   Foundations + software/testing basics
Week 3-4   Tools + methodologies + API basics
Week 5-6   UI testing + test case writing + workflow
Week 7-8   Manual project execution + bug lifecycle
Week 9-10  Automation fundamentals + framework design
Week 11-12 Capstone build, demo, and final assessment
```

<!--
Explanation script: Show that delivery is staged, cumulative, and practical.
Real-world example: Layered training prevents overload and improves retention.
Common mistakes: Ignoring homework and falling behind labs.
Engagement question: What schedule constraints should we account for?
-->

---

## Assessment and Certification Path

- Quizzes and concept checks
- Practical lab submissions
- Test case portfolio
- Defect reporting quality
- Final capstone demonstration

Certification criterion: **demonstrated competency**, not attendance alone.

<!--
Explanation script: Clarify that performance is evidence-based and practical.
Real-world example: Portfolio artifacts accelerate hiring conversations.
Common mistakes: Submitting screenshots without test evidence context.
Engagement question: Which assessment format challenges you most?
-->

---

<!-- _class: section -->
# Section 1
## What Is Software?

<!--
Explanation script: Transition to fundamentals so everyone shares the same language.
Real-world example: Misaligned definitions create poor requirements and bad tests.
Common mistakes: Assuming all participants interpret software terms similarly.
Engagement question: How do you currently define software at work?
-->

---

## What Is Software?

Software is a collection of programs, data, and instructions that tell systems what to do.

- It solves business or user problems
- It changes over time through releases
- It must be verified for quality and reliability

<!--
Explanation script: Keep the definition simple and practical.
Real-world example: Banking transfer software handles logic, security, and audit events.
Common mistakes: Thinking software is only visible screens.
Engagement question: What hidden logic powers your favorite app?
-->

---

## Software Everywhere

- Social: Facebook, Instagram, WhatsApp
- Productivity: Zoom, Slack, Google Workspace
- Commerce: Shopify stores, payment gateways
- Media: Netflix, Spotify, YouTube
- Banking: mobile wallets and loan platforms

<!--
Explanation script: Connect software concepts to everyday tools learners already know.
Real-world example: A checkout flow includes UI, APIs, and payment services.
Common mistakes: Testing only what users see and ignoring service layers.
Engagement question: Which app failure has affected you personally?
-->

---

## Types of Software

| Web Applications | Mobile Applications | Desktop Applications |
| --- | --- | --- |
| Browser based | Android and iOS | Installed locally |
| Example: Facebook | Example: Instagram | Example: Zoom desktop |
| URL updates | App store releases | Installer updates |

<!--
Explanation script: Explain differences in deployment, compatibility, and testing scope.
Real-world example: Web bug fix can deploy quickly, mobile may need store review.
Common mistakes: Applying one release strategy to all software types.
Engagement question: Which software type do you test most often?
-->

---

## Software Architecture Layers

```text
[User Interface]
      |
[API / Service Layer]
      |
[Business Logic]
      |
[Database / Storage]
      |
[Monitoring + Logs]
```

<!--
Explanation script: Introduce layered architecture to prepare for API and UI modules.
Real-world example: Login button triggers API auth and database validation.
Common mistakes: Blaming UI for failures caused by backend validation.
Engagement question: Which layer is hardest to debug in your projects?
-->

---

## The Release Value Chain

```text
Idea -> Requirement -> Design -> Build -> Test -> Demo -> Release -> Monitor
```

- Quality gates exist at every step
- Testing supports decisions, not only defect counting

<!--
Explanation script: Show testing as part of full product flow, not an isolated phase.
Real-world example: Requirement ambiguity creates defects before coding starts.
Common mistakes: Waiting for complete build before thinking about test strategy.
Engagement question: Where do most of your defects originate today?
-->

---

## Roles Around Software Quality

| Role | Primary Quality Contribution |
| --- | --- |
| Product Owner | Acceptance criteria clarity |
| Developer | Unit quality and code reviews |
| QA Engineer | Risk-based verification and reporting |
| DevOps Engineer | Stable environments and pipelines |
| Stakeholder | Release acceptance and feedback |

<!--
Explanation script: Reinforce that quality is a team responsibility.
Real-world example: Clear acceptance criteria reduce rework across squads.
Common mistakes: Treating QA as the only owner of quality.
Engagement question: Which role needs stronger collaboration in your team?
-->

---

## Quality Attributes to Test

- Functional correctness
- Performance and scalability
- Security and privacy
- Reliability and availability
- Usability and accessibility
- Maintainability and observability

<!--
Explanation script: Explain why quality is multi-dimensional.
Real-world example: A fast app that leaks data still fails quality standards.
Common mistakes: Equating high pass rate with complete quality.
Engagement question: Which attribute gets ignored most in your releases?
-->

---

<!-- _class: section -->
# Section 2
## What Is Testing?

<!--
Explanation script: Transition from software concepts into testing discipline.
Real-world example: Teams with no test strategy rely on luck at release.
Common mistakes: Defining testing as only clicking through screens.
Engagement question: What does successful testing mean in your context?
-->

---

## Software Testing Defined

Software testing is the process of evaluating software to confirm expected behavior and uncover defects, risks, and gaps.

- Validate requirements
- Expose failures early
- Inform release decisions

<!--
Explanation script: Emphasize testing as evaluation and risk management.
Real-world example: Testing catches mismatched business rules before customer impact.
Common mistakes: Running tests without clear expected outcomes.
Engagement question: How do you currently decide a build is ready?
-->

---

## Why Testing Matters to Business

- Prevent revenue loss from production defects
- Protect customer trust and brand reputation
- Reduce cost of late-stage fixes
- Support confident, frequent releases

<!--
Explanation script: Translate testing outcomes into business language.
Real-world example: Failed checkout flow can block daily sales immediately.
Common mistakes: Reporting defects without impact severity context.
Engagement question: Which business metric does quality most influence for you?
-->

---

## Manual vs Automation Testing

| Manual Testing | Automation Testing |
| --- | --- |
| Human executes steps | Script executes scenarios |
| Best for exploration | Best for repetitive checks |
| High adaptability | High speed and repeatability |
| Learning heavy for domain | Learning heavy for code/tooling |

<!--
Explanation script: Position both methods as complementary, not competing.
Real-world example: Exploratory testing finds UX gaps automation misses.
Common mistakes: Trying to automate unstable scenarios too early.
Engagement question: Which scenarios in your product are repetitive enough to automate?
-->

---

## Levels of Testing

```text
Unit -> Feature -> Integration -> End-to-End -> Acceptance
```

- Unit: one function or class
- Feature: one user capability
- End-to-End: complete business flow

<!--
Explanation script: Show increasing scope and complexity across levels.
Real-world example: Login unit check differs from full checkout journey.
Common mistakes: Overloading E2E tests with all validations.
Engagement question: Which level gives your team fastest useful feedback?
-->

---

## Testing Types Matrix

| Goal | Typical Test Types |
| --- | --- |
| Correctness | Functional, regression, smoke |
| Experience | Usability, accessibility, compatibility |
| Stability | Reliability, failover, resilience |
| Speed | Performance, load, stress |
| Protection | Security, authorization, input validation |

<!--
Explanation script: Differentiate level from type to avoid planning confusion.
Real-world example: You can run performance checks at API or system level.
Common mistakes: Labeling every test as regression.
Engagement question: Which test type is least mature in your project?
-->

---

## Core Principles (1/2)

1. Testing shows presence of defects, not absence
2. Exhaustive testing is impossible
3. Early testing saves time and cost
4. Defect clustering is real

<!--
Explanation script: Cover foundational principles with practical interpretation.
Real-world example: Most severe bugs often concentrate in a few modules.
Common mistakes: Spending equal effort on all components regardless of risk.
Engagement question: Where does your defect cluster usually appear?
-->

---

## Core Principles (2/2)

5. Pesticide paradox: refresh tests continuously
6. Testing is context dependent
7. No defects does not mean user value is met

Focus on outcomes, not checklist completion.

<!--
Explanation script: Explain why stale suites lose value over time.
Real-world example: Same smoke pack passes while new edge case bugs escape.
Common mistakes: Reusing old tests without reviewing changing requirements.
Engagement question: How often do you retire or redesign tests?
-->

---

## Shift-Left and Shift-Right

```text
Shift-Left: Requirement review -> Test design -> Early checks
Shift-Right: Canary release -> Monitoring -> Production feedback
```

- Combine prevention and observation
- Build quality before and after deployment

<!--
Explanation script: Show that modern quality includes production learning.
Real-world example: Canary alerts can detect latency regressions missed pre-release.
Common mistakes: Treating production as no-test zone.
Engagement question: What production signals do you track after release?
-->

---

## Risk-Based Testing

- Identify high-impact business flows
- Estimate likelihood and impact
- Prioritize test depth by risk score
- Revisit priorities each sprint

Risk-based testing = smarter coverage with limited time.

<!--
Explanation script: Teach prioritization under real schedule constraints.
Real-world example: Payment and login deserve deeper coverage than profile color themes.
Common mistakes: Using equal test effort across low and high impact features.
Engagement question: Which flow in your product is highest risk?
-->

---

## Defect Lifecycle Overview

```text
New -> Active -> Resolved -> Retest -> Closed
                 \-> Reopened
```

- Capture severity and priority
- Track root cause and fix version

<!--
Explanation script: Introduce lifecycle before deep bug management section.
Real-world example: Reopened defects often signal incomplete fixes.
Common mistakes: Closing defects without retest evidence.
Engagement question: Which lifecycle transition causes most delays for your team?
-->

---

## Tester Mindset and Professional Ethics

- Be curious and evidence-based
- Challenge assumptions respectfully
- Report facts, not blame
- Protect user trust and data
- Communicate risk clearly

<!--
Explanation script: Position tester as quality advocate and team partner.
Real-world example: Clear neutral reports reduce conflict in triage meetings.
Common mistakes: Writing emotional or vague defect descriptions.
Engagement question: Which communication habit improves collaboration most?
-->

---

<!-- _class: section -->
# Section 3
## Tools We Will Use

<!--
Explanation script: Introduce practical toolchain that powers labs and assignments.
Real-world example: Tool consistency enables repeatable training outcomes.
Common mistakes: Installing tools without understanding role in workflow.
Engagement question: Which tools do you already use in your current role?
-->

---

## Professional Tool Stack

| Category | Primary Tool | Purpose |
| --- | --- | --- |
| API Testing | Postman, Swagger | Request, validate, document APIs |
| Work Management | Azure DevOps | Epics, stories, tasks, bugs |
| Version Control | GitHub | Code, pull requests, history |
| Evidence Capture | OBS Studio | Demo and defect recording |
| Automation IDE | Visual Studio, Rider | Build and run automation suites |

<!--
Explanation script: Explain each tool as part of one connected workflow.
Real-world example: Bug links to story, commit, and test evidence in one chain.
Common mistakes: Keeping evidence in disconnected folders and chats.
Engagement question: Which category currently has tooling gaps in your team?
-->

---

## API Testing Tools: Postman and Swagger

- **Postman**: interactive API client + tests + collections
- **Swagger**: API contract and endpoint exploration UI
- Use both for speed and traceability

> Screenshot placeholder: Postman collection run  
> Screenshot placeholder: Swagger endpoint documentation

<!--
Explanation script: Differentiate exploratory endpoint checks and repeatable collections.
Real-world example: Swagger clarifies schema while Postman verifies runtime behavior.
Common mistakes: Testing endpoints without reading contracts first.
Engagement question: Do you rely more on docs or live traffic for API testing?
-->

---

## API Request-Response Model

```text
[Client/Test Tool] -> [API Gateway] -> [Service] -> [Database]
       ^                                              |
       +-------------------- Response ----------------+
```

- Validate status, headers, body, and timing

<!--
Explanation script: Explain how requests travel across system boundaries.
Real-world example: 500 errors may originate in database timeout, not API route code.
Common mistakes: Assuming failing API means request was formatted correctly.
Engagement question: Which response fields do you check first and why?
-->

---

## Azure DevOps for Work Management

- Create and track epics, features, stories, tasks
- Manage test cases and bugs in one board
- Maintain sprint visibility and ownership
- Connect testing evidence to delivery artifacts

<!--
Explanation script: Show ADO as workflow backbone for manual testing operations.
Real-world example: Linking bug to user story improves re-test clarity.
Common mistakes: Creating tasks without acceptance criteria or ownership.
Engagement question: What board fields are mandatory in your team?
-->

---

## GitHub in the Testing Workflow

- Source code history and change review
- Pull request quality gates
- CI status visibility
- Collaboration across dev and QA

```text
Story -> Branch -> Commit -> Pull Request -> Review -> Merge
```

<!--
Explanation script: Explain why testers should read diffs and CI outputs.
Real-world example: PR review catches missing negative test before merge.
Common mistakes: Testing binaries without understanding code changes.
Engagement question: How often do you inspect pull request changes directly?
-->

---

## OBS Recorder for Test Evidence

- Record reproducible bug evidence
- Capture environment, steps, and timestamps
- Support asynchronous review by developers
- Improve triage speed and confidence

> Screenshot placeholder: OBS scene setup for QA evidence recording

<!--
Explanation script: Teach evidence quality standards for remote collaboration.
Real-world example: One clear recording can replace long chat back-and-forth.
Common mistakes: Recording without showing build version or environment details.
Engagement question: What details must appear in every bug recording?
-->

---

## Environment and Data Utilities

- Test environment matrix (dev, QA, staging)
- Seed data strategy and reset scripts
- Mock services for unstable dependencies
- Log viewers and monitoring dashboards

<!--
Explanation script: Explain why environment quality affects test reliability.
Real-world example: Shared test data collisions produce false failures.
Common mistakes: Running critical tests in unstable shared environments.
Engagement question: Which environment issue slows your testing most?
-->

---

## Toolchain Integration Map

```text
Requirement -> ADO Story -> Dev Commit (GitHub) -> Build -> Deploy QA
     -> Execute Tests (Postman/UI) -> Record Evidence (OBS) -> Bug in ADO
     -> Retest -> Demo -> Release Decision
```

<!--
Explanation script: Present end-to-end tooling as one professional operating model.
Real-world example: Traceability chain supports audit and governance needs.
Common mistakes: Losing links between test result and work item.
Engagement question: Which link in this chain breaks most often in your team?
-->

---

<!-- _class: section -->
# Section 4
## Methodologies and Delivery Models

<!--
Explanation script: Transition into process models that shape testing timing.
Real-world example: Testing tactics differ heavily between waterfall and agile.
Common mistakes: Applying same test plan template to every methodology.
Engagement question: Which delivery model does your organization currently use?
-->

---

## Waterfall Model

```text
Requirements -> Design -> Development -> Testing -> Release
```

- Linear flow with staged sign-off
- Testing concentrated after build completion

<!--
Explanation script: Explain sequencing, strengths, and risks of waterfall model.
Real-world example: Regulatory projects may require formal phase gates.
Common mistakes: Ignoring requirement testability during early phases.
Engagement question: Where do waterfall projects usually accumulate risk?
-->

---

## Agile Sprint Loop

```text
Backlog -> Sprint Planning -> Build -> Test -> Demo -> Feedback -> Backlog
```

- Short cycles, continuous validation
- Testing embedded throughout sprint activities

<!--
Explanation script: Show iterative delivery with frequent feedback and adaptation.
Real-world example: API and UI checks happen daily in active sprint.
Common mistakes: Pushing testing to final sprint day.
Engagement question: Which ceremony improves quality most in your team?
-->

---

## Scrum Roles and Quality Responsibilities

| Role | Quality Focus |
| --- | --- |
| Product Owner | Clear acceptance criteria |
| Scrum Master | Process health and blockers |
| Developer | Build quality and unit tests |
| Tester/QA | Verification depth and risk reporting |
| Stakeholders | Demo feedback and release trust |

<!--
Explanation script: Clarify quality ownership by role in sprint context.
Real-world example: Missing PO acceptance criteria creates test ambiguity.
Common mistakes: Confusing task ownership with quality ownership.
Engagement question: Which role needs more quality accountability?
-->

---

## Definition of Ready vs Done

```text
Ready: story clear, criteria defined, dependencies known
Done: code merged, tests passed, evidence attached, PO accepted
```

- Prevents workflow confusion
- Supports predictable sprint outcomes

<!--
Explanation script: Explain gate criteria before start and before closure.
Real-world example: Story enters sprint only when testable.
Common mistakes: Marking done when only dev task is complete.
Engagement question: What is your team's current done definition gap?
-->

---

## User Story Anatomy

As a **[user]**, I want **[capability]**, so that **[value]**.

- Add measurable acceptance criteria
- Include negative and edge behavior
- Map test cases from criteria directly

<!--
Explanation script: Show how good stories produce good tests.
Real-world example: Login story must include lockout and error messaging behavior.
Common mistakes: Writing stories without user value or acceptance criteria.
Engagement question: Which part of story writing is hardest for your team?
-->

---

## Acceptance Criteria with Given-When-Then

```text
Given user is registered
When user submits valid credentials
Then access token is issued and dashboard loads
```

- Makes tests readable and traceable
- Aligns PO, dev, and QA expectations

<!--
Explanation script: Demonstrate behavior specification style for shared clarity.
Real-world example: Same criteria drives API and UI tests.
Common mistakes: Writing vague criteria like "system should work fast."
Engagement question: Can your current criteria be directly tested?
-->

---

## Traceability Matrix

| Requirement | Story | Test Case | Defect | Status |
| --- | --- | --- | --- | --- |
| R-101 Login security | US-12 | TC-044 | BUG-220 | Retest |
| R-102 Password reset | US-13 | TC-051 | - | Passed |

Traceability gives confidence and audit readiness.

<!--
Explanation script: Explain how traceability supports governance and release decisions.
Real-world example: Quickly answer "which requirements are still at risk?"
Common mistakes: Maintaining matrix manually without regular updates.
Engagement question: Do you currently map defects back to requirements?
-->

---

<!-- _class: section -->
# Section 5
## API Testing Track

<!--
Explanation script: Begin dedicated backend service testing module.
Real-world example: API reliability often determines UI stability.
Common mistakes: Treating API checks as optional once UI passes.
Engagement question: Which API failure pattern appears most in your logs?
-->

---

## What Is API Testing?

API testing validates backend service behavior, contracts, and reliability without relying on UI.

- Faster feedback than full UI paths
- Strong coverage of business logic
- Essential for integration confidence

<!--
Explanation script: Position API testing as high-leverage quality practice.
Real-world example: Checkout API can be validated before web frontend is ready.
Common mistakes: Only checking status code and ignoring response correctness.
Engagement question: What API endpoints are business critical in your product?
-->

---

## API Architecture Context

```text
[Frontend] -> [Auth Service] -> [Order Service] -> [Payment Service]
      \-----------------------------------------------> [Database]
```

- Verify each boundary and data handoff
- Observe dependencies and failure propagation

<!--
Explanation script: Teach interface boundary thinking for integration tests.
Real-world example: Auth token expiry can break downstream order requests.
Common mistakes: Testing services in isolation without dependency scenarios.
Engagement question: Which boundary causes most production incidents?
-->

---

## HTTP Methods and Expected Behavior

| Method | Typical Use | Test Focus |
| --- | --- | --- |
| GET | Read resource | Response shape, filtering, caching |
| POST | Create resource | Validation, duplicate handling |
| PUT/PATCH | Update resource | Partial update rules, conflicts |
| DELETE | Remove resource | Authorization, idempotency |

<!--
Explanation script: Link method semantics to targeted test design.
Real-world example: DELETE should remain safe on repeated requests.
Common mistakes: Using only happy path payloads for POST.
Engagement question: Which method gives your team most defects?
-->

---

## Status Code Strategy

- 2xx success with business correctness
- 4xx client input or authorization issues
- 5xx server-side failure conditions
- Validate consistent error payload model

```text
Do not stop at code check -> inspect message, error code, trace id.
```

<!--
Explanation script: Explain that protocol success is not business success.
Real-world example: 200 response with empty required field is still defect.
Common mistakes: Treating any 2xx as full pass.
Engagement question: What error fields are mandatory in your API standard?
-->

---

## Postman Collection Workflow

```text
Create Environment -> Build Requests -> Add Assertions -> Run Collection
-> Export Results -> Link Evidence to ADO
```

- Reuse variables and test scripts
- Version control collections when possible

<!--
Explanation script: Demonstrate professional repeatable Postman execution flow.
Real-world example: Environment variables prevent hardcoded secrets.
Common mistakes: Duplicating requests instead of parameterizing data.
Engagement question: Are your collection assertions reusable across environments?
-->

---

## Swagger-First Exploration Workflow

1. Review endpoint contract and schema
2. Identify required/optional fields
3. Send sample and edge payloads
4. Compare response with documented contract
5. Raise contract mismatches immediately

<!--
Explanation script: Use documentation-driven testing to reduce ambiguity.
Real-world example: Swagger says field optional but runtime rejects empty value.
Common mistakes: Skipping contract review and guessing payloads.
Engagement question: How often does implementation drift from docs in your team?
-->

---

## Authentication and Authorization Scenarios

- Valid token -> expected data access
- Expired token -> 401 with clear error
- Missing role -> 403 forbidden
- Token for wrong tenant -> access denied
- Rate-limited token -> throttle behavior

<!--
Explanation script: Separate authentication from permission logic in tests.
Real-world example: Admin role can export reports, regular user cannot.
Common mistakes: Testing auth with only one privileged account.
Engagement question: Which auth edge case is most often overlooked?
-->

---

## Positive and Negative API Cases

| Positive Cases | Negative Cases |
| --- | --- |
| Valid payload creates resource | Missing required field |
| Query returns expected records | Invalid type in payload |
| Authorized user gets data | Unauthorized role access |
| Update respects business rule | Constraint violation conflict |

<!--
Explanation script: Balance confidence checks with failure-path resilience checks.
Real-world example: Invalid phone format must fail gracefully.
Common mistakes: Underestimating negative path coverage.
Engagement question: What negative path caused recent production defects?
-->

---

## Schema and Contract Validation

- Validate field presence, type, and format
- Assert enum and boundary constraints
- Catch breaking changes early in CI
- Maintain consumer-producer alignment

```text
Contract test objective: fail fast before downstream systems break.
```

<!--
Explanation script: Explain why schema checks protect integration ecosystems.
Real-world example: Renamed JSON key breaks mobile clients silently.
Common mistakes: Relying only on manual eyeballing of responses.
Engagement question: Do you version API contracts explicitly?
-->

---

## API Performance Basics

- Baseline endpoint latency
- Throughput at normal and peak load
- Error rate under stress
- Response time percentiles (p50, p95, p99)

<!--
Explanation script: Introduce performance as part of API quality, not separate concern.
Real-world example: Search endpoint p95 latency spikes during campaigns.
Common mistakes: Reporting average latency only.
Engagement question: Which percentile does your team track for SLAs?
-->

---

## API Security Checks

- Input sanitization and injection defense
- Broken authorization checks
- Sensitive data exposure prevention
- Rate limiting and abuse controls

> Screenshot placeholder: API security checklist worksheet

<!--
Explanation script: Highlight security checks expected from testing teams.
Real-world example: Debug stack traces in response reveal internals.
Common mistakes: Assuming security is only a penetration testing task.
Engagement question: Which security check can be automated quickly?
-->

---

## API Test Report Template

| Section | Required Content |
| --- | --- |
| Scope | Endpoints and environments tested |
| Results | Pass, fail, blocked counts |
| Defects | Severity summary and links |
| Risks | Open concerns before release |
| Recommendation | Go / no-go rationale |

<!--
Explanation script: Teach concise decision-ready reporting format.
Real-world example: Leaders need risk summary, not raw logs.
Common mistakes: Sending report without release recommendation.
Engagement question: What report section receives most stakeholder attention?
-->

---

<!-- _class: section -->
# Section 6
## UI Testing Track

<!--
Explanation script: Move from backend confidence to user-facing behavior quality.
Real-world example: Perfect API still fails users if UI flow is broken.
Common mistakes: Testing UI only visually without behavior validation.
Engagement question: Which UI flow causes most support tickets?
-->

---

## What Is UI Testing?

UI testing validates visible behavior and user interactions.

- Navigation and workflow continuity
- Form validation and messaging
- Responsiveness and usability
- Accessibility essentials

<!--
Explanation script: Define UI scope clearly and relate it to user trust.
Real-world example: Disabled checkout button creates direct revenue loss.
Common mistakes: Ignoring empty-state and error-state UI behavior.
Engagement question: Which user journey is your top testing priority?
-->

---

## UI Testing in the Test Pyramid

```text
          [Few] End-to-End UI
      [Some] API and integration tests
 [Many] Unit and component tests
```

- Keep UI suite focused and stable
- Use API checks for broader coverage

<!--
Explanation script: Explain why UI tests should be fewer but high-value.
Real-world example: Large UI suites become slow and flaky quickly.
Common mistakes: Automating every tiny UI variant at E2E level.
Engagement question: What percentage of your suite is UI today?
-->

---

## UI Functional Checklist

- Buttons trigger intended action
- Forms validate required and format rules
- Error and success messages are clear
- Session timeout and re-login behavior works
- Critical journeys complete without blockers

<!--
Explanation script: Provide practical baseline checklist for manual and automated UI checks.
Real-world example: Incorrect error message confuses users and increases tickets.
Common mistakes: Checking happy path only.
Engagement question: Which checklist item fails most frequently in your releases?
-->

---

## Form Validation Scenarios

| Input Field | Valid Case | Invalid Case |
| --- | --- | --- |
| Email | user@domain.com | missing @ or domain |
| Password | Meets policy | Too short or weak |
| Phone | Country format valid | Letters in numeric field |
| Date | Allowed range | Past/future out of range |

<!--
Explanation script: Show boundary-focused form validation design.
Real-world example: Registration failures often come from client-side validation bugs.
Common mistakes: Not checking server-side validation consistency.
Engagement question: Which form field is most error-prone in your app?
-->

---

## Cross-Browser and Device Matrix

| Browser/Device | Smoke | Core Flow | Regression |
| --- | --- | --- | --- |
| Chrome Desktop | Yes | Yes | Yes |
| Edge Desktop | Yes | Yes | Selected |
| Safari Mobile | Yes | Yes | Selected |
| Android Chrome | Yes | Yes | Selected |

Focus on user traffic profile and risk.

<!--
Explanation script: Explain matrix selection based on business usage data.
Real-world example: Safari-only payment bug can affect premium customers.
Common mistakes: Testing all combinations equally without usage insight.
Engagement question: Do you track browser/device analytics for prioritization?
-->

---

## Accessibility Smoke Checks

- Keyboard navigation order
- Focus visibility and traps
- Color contrast minimums
- Meaningful labels and alt text
- Error messages accessible to screen readers

<!--
Explanation script: Position accessibility as baseline quality requirement.
Real-world example: Keyboard-only users must complete signup successfully.
Common mistakes: Treating accessibility as optional polish.
Engagement question: Which accessibility check can your team add this week?
-->

---

## Flaky UI Tests: Causes and Controls

| Common Cause | Control Strategy |
| --- | --- |
| Unstable selectors | Use semantic stable locators |
| Timing issues | Explicit waits on state |
| Shared test data | Isolated data per run |
| Environment drift | Versioned test environments |

<!--
Explanation script: Explain operational discipline needed for reliable automation.
Real-world example: Dynamic CSS classes break fragile selectors.
Common mistakes: Retrying tests endlessly without root cause analysis.
Engagement question: Which flaky pattern appears most in your pipeline?
-->

---

## UI Evidence Standards

For each defect or failed flow, capture:

- Build/version and environment
- Exact reproduction steps
- Screenshots or video clip
- Expected vs actual behavior
- Browser/device details

<!--
Explanation script: Reinforce evidence completeness to speed fix cycles.
Real-world example: Missing browser version leads to non-reproducible bugs.
Common mistakes: Submitting "not working" without reproducible detail.
Engagement question: What is the minimum evidence your team accepts?
-->

---

<!-- _class: section -->
# Section 7
## Writing High-Quality Test Cases

<!--
Explanation script: Transition to structured documentation and execution quality.
Real-world example: Good test cases enable onboarding and consistent execution.
Common mistakes: Writing long unclear steps with no expected outcomes.
Engagement question: How do you currently standardize test case quality?
-->

---

## What Is a Test Case?

A test case is a structured instruction set to verify one behavior under defined conditions.

- Traceable to requirement or story
- Reproducible by another tester
- Decision-ready with clear status outcome

<!--
Explanation script: Define test case purpose and characteristics.
Real-world example: Same case should yield same result across testers.
Common mistakes: Merging multiple objectives into one test case.
Engagement question: What makes a test case hard to execute in your context?
-->

---

## Standard Test Case Template

| Field | Description |
| --- | --- |
| Test Case ID | Unique reference |
| Title | What is validated |
| Preconditions | Required setup state |
| Steps | Action sequence |
| Expected Result | Intended behavior |
| Actual Result | Observed behavior |
| Status | Pass / Fail / Blocked |

<!--
Explanation script: Walk through template fields and why each matters.
Real-world example: Missing preconditions cause false failures.
Common mistakes: Leaving expected results vague.
Engagement question: Which template field is most often skipped?
-->

---

## Example: Login Test Case

```text
ID: TC-LOGIN-001
Title: Valid user can log in
Precondition: Registered user account exists
Steps: Open login page -> enter valid credentials -> click Sign In
Expected: Dashboard loads and session token created
```

<!--
Explanation script: Demonstrate concise, complete, and reproducible style.
Real-world example: Attach run evidence and environment in actual result.
Common mistakes: Not specifying exact credentials/data profile.
Engagement question: What additional validation would you add here?
-->

---

## Example: Registration Test Case

```text
ID: TC-REG-003
Title: Registration rejects duplicate email
Precondition: Existing account with target email
Steps: Open registration -> submit same email
Expected: User sees duplicate email message; no new account created
```

<!--
Explanation script: Show negative scenario design for data integrity.
Real-world example: Duplicate accounts can trigger billing conflicts.
Common mistakes: Validating UI message but not backend side effects.
Engagement question: How would you verify no duplicate row was created?
-->

---

## Example: Password Reset Test Case

```text
ID: TC-RESET-005
Title: Reset link expires after policy duration
Precondition: User requested reset email
Steps: Wait beyond expiry -> open reset link
Expected: Expired link message with secure retry option
```

<!--
Explanation script: Cover time-based and security-sensitive behavior.
Real-world example: Expired token handling is common security requirement.
Common mistakes: Not validating token reuse behavior after success.
Engagement question: What abuse case should also be tested here?
-->

---

## Boundary and Edge Case Design

- Minimum and maximum allowed values
- Empty, null, and whitespace inputs
- Special characters and encoding
- Time zone and locale differences
- Concurrent user actions

<!--
Explanation script: Teach where defects hide beyond normal flows.
Real-world example: Date parsing bugs appear on locale boundaries.
Common mistakes: Testing only sample happy path values.
Engagement question: Which edge case caused recent incidents in your app?
-->

---

## Test Suite Prioritization

```text
Tier 1: Smoke (must-pass core flows)
Tier 2: Critical regression (high business impact)
Tier 3: Extended regression (broader coverage)
Tier 4: Exploratory and non-functional deep dives
```

- Execute by risk and release timeline

<!--
Explanation script: Explain layered execution strategy under time pressure.
Real-world example: Tier 1 failure blocks release immediately.
Common mistakes: Running full regression always, delaying feedback.
Engagement question: How do you define your current smoke suite?
-->

---

## Assignment 1 (Starter)

Create **5 test cases each** for:

- Login
- Registration
- Password reset

Deliverables:
- Test case sheet
- Execution result
- At least 2 defects or risk observations

<!--
Explanation script: Introduce first structured assignment with clear outputs.
Real-world example: Encourage pairing to review test case clarity.
Common mistakes: Submitting cases without run evidence.
Engagement question: Which feature do you want to start with and why?
-->

---

## Assignment 2 (Professional Depth)

Build a **50 test case** suite for the course website:

- Functional scenarios
- Negative scenarios
- Boundary scenarios
- Security-sensitive scenarios
- Regression tags and priorities

<!--
Explanation script: Move learners toward portfolio-level artifact quality.
Real-world example: Strong 50-case suites can be shown in interviews.
Common mistakes: Padding count with duplicate low-value cases.
Engagement question: How will you ensure case uniqueness and coverage?
-->

---

## Test Case Peer Review Rubric

| Criterion | Checkpoint |
| --- | --- |
| Clarity | Step sequence is unambiguous |
| Coverage | Story and risk areas covered |
| Traceability | Requirement link is present |
| Reproducibility | Another tester can execute reliably |
| Value | Case detects meaningful failure modes |

<!--
Explanation script: Use peer review to raise standard before execution.
Real-world example: Review process catches ambiguous wording early.
Common mistakes: Focusing on grammar only, not defect-detection power.
Engagement question: Which rubric criterion is hardest to enforce?
-->

---

<!-- _class: section -->
# Section 8
## Azure DevOps Workflow and Bug Management

<!--
Explanation script: Introduce complete operating workflow used in real teams.
Real-world example: Traceable workflow accelerates demo and release approvals.
Common mistakes: Keeping quality activities outside project management system.
Engagement question: Which workflow stage currently has least visibility?
-->

---

## End-to-End Delivery Workflow

```text
Epic -> Feature -> User Story -> Dev Task -> Testing Task -> Demo -> Release
```

- Every stage has entry and exit criteria
- Testing is embedded, not isolated

<!--
Explanation script: Reinforce required workflow sequence from business to release.
Real-world example: Missing testing task often causes late surprises.
Common mistakes: Jumping straight from dev done to release candidate.
Engagement question: Which handoff between stages is weakest today?
-->

---

## Epic to Feature Mapping

| Epic | Features |
| --- | --- |
| Customer Onboarding | Registration, KYC verification |
| Account Access | Login, MFA, Password reset |
| Payments | Add card, transfer, receipts |

- Epics define business outcomes
- Features define shippable capabilities

<!--
Explanation script: Clarify decomposition from strategic intent to deliverable pieces.
Real-world example: One epic can span multiple sprints.
Common mistakes: Writing epics as technical tasks.
Engagement question: How granular are your current features?
-->

---

## Feature to User Story Breakdown

```text
Feature: Login and Session Management
  -> Story 1: User logs in with valid credentials
  -> Story 2: User sees error on invalid credentials
  -> Story 3: Account locks after failed attempts
```

- Stories should be testable and value-oriented

<!--
Explanation script: Show decomposition that supports focused development and testing.
Real-world example: Lockout story requires both security and UX validations.
Common mistakes: Combining multiple outcomes in one oversized story.
Engagement question: Are your stories currently too large to test in one sprint?
-->

---

## Story to Dev and Testing Tasks

| Story | Dev Task | Testing Task |
| --- | --- | --- |
| Login success path | Implement auth endpoint | Validate success and session behavior |
| Invalid login handling | Error responses and UI messaging | Validate negative paths and lockout |

- Parallel tasks improve sprint flow

<!--
Explanation script: Demonstrate explicit QA tasks tied to each story.
Real-world example: Testing task starts with criteria review, not only execution.
Common mistakes: Creating only development tasks and assuming QA later.
Engagement question: How do you estimate testing effort today?
-->

---

## Board Workflow Statuses

```text
New -> Active -> In Development -> Ready for Test -> In Test
   -> Blocked (if needed) -> Ready for Demo -> Done
```

- Keep status definitions explicit
- Avoid hidden work in informal channels

<!--
Explanation script: Show standard board states and operational discipline.
Real-world example: Clear "ready for test" criteria reduce ping-pong.
Common mistakes: Moving to done without demo evidence.
Engagement question: Which status transition causes most delays?
-->

---

## Bug Lifecycle (Detailed)

```text
New -> Active -> Resolved -> Retest -> Closed
            \-> Rejected / Duplicate / Cannot Reproduce
            \-> Reopened
```

- Always include evidence and reproduction data

<!--
Explanation script: Clarify acceptable resolution paths and retest obligations.
Real-world example: Duplicate bugs still need linkage for trend analysis.
Common mistakes: Closing defects without verifying fixed environment.
Engagement question: What qualifies a bug as cannot reproduce in your team?
-->

---

## Severity vs Priority

| Severity | Priority |
| --- | --- |
| Technical impact of defect | Urgency to fix for business |
| Example: data corruption = critical | Example: release blocker = highest |
| Usually assessed by QA + dev | Usually aligned with product owner |

<!--
Explanation script: Differentiate impact and urgency to improve triage quality.
Real-world example: Minor visual bug on homepage may still be high priority.
Common mistakes: Using severity and priority interchangeably.
Engagement question: Who sets final priority in your current process?
-->

---

## Good Bug Report vs Weak Bug Report

| Good Report | Weak Report |
| --- | --- |
| Clear title and context | Vague title: "Not working" |
| Reproducible steps | Missing steps |
| Expected vs actual | No expected behavior |
| Environment/build details | Unknown environment |
| Screenshots or video | No evidence |

<!--
Explanation script: Model reporting quality expected from professionals.
Real-world example: Strong bug reports shorten fix cycle significantly.
Common mistakes: Missing exact data input used during reproduction.
Engagement question: Which report field causes most back-and-forth?
-->

---

## Defect Triage Meeting Flow

```text
Review New Bugs -> Validate Reproducibility -> Assign Severity/Priority
-> Decide Owner and Sprint -> Track ETA -> Retest and Close
```

- Keep triage focused and evidence-driven
- Separate debate from execution decisions

<!--
Explanation script: Explain triage as decision workflow, not blame session.
Real-world example: Daily short triage keeps queues healthy.
Common mistakes: Accepting bugs without reproducibility check.
Engagement question: How frequently should triage run in your context?
-->

---

## Retest and Regression Control

- Retest verifies specific bug fix
- Regression confirms no side effects elsewhere
- Use targeted + smoke + impacted suites
- Require closure evidence

```text
Fix -> Deploy -> Retest -> Regression -> Close
```

<!--
Explanation script: Distinguish retest and regression responsibilities clearly.
Real-world example: Fixing login can break remember-me session behavior.
Common mistakes: Closing after retest only, skipping regression.
Engagement question: What regression scope is mandatory for critical bugs?
-->

---

## Demo and Sign-Off Workflow

```text
Build Ready -> QA Evidence Pack -> Sprint Demo -> Stakeholder Feedback
-> Acceptance Decision -> Release Gate
```

- Demo focuses on value + quality signal
- Capture open risks transparently

<!--
Explanation script: Prepare learners to present quality evidence professionally.
Real-world example: Demo includes bug trend and unresolved risk summary.
Common mistakes: Demoing features without discussing known limitations.
Engagement question: What must be shown to earn sign-off in your organization?
-->

---

## Release Readiness Checklist

- Critical tests passed
- Blocking defects resolved
- Known risks documented and accepted
- Monitoring and rollback plan ready
- Stakeholder sign-off recorded

Release decision = risk decision, not pass-rate decision only.

<!--
Explanation script: Anchor release decisions in risk transparency and governance.
Real-world example: High pass rate can still hide critical unresolved issue.
Common mistakes: Releasing without rollback rehearsal.
Engagement question: Which checklist item is usually rushed?
-->

---

<!-- _class: section -->
# Section 9
## Practical Exercises (Manual Testing Track)

<!--
Explanation script: Move from concepts into step-by-step practical execution.
Real-world example: Portfolio evidence comes from disciplined lab completion.
Common mistakes: Skipping setup steps and failing later labs.
Engagement question: What setup support do you need before starting labs?
-->

---

## Lab 1: Account and Environment Setup

1. Create Postman account
2. Create Azure DevOps account
3. Join shared class project space
4. Verify access to QA environment
5. Configure evidence recording workspace

<!--
Explanation script: Ensure everyone is operationally ready before testing tasks.
Real-world example: Setup gaps consume more time than test execution itself.
Common mistakes: Using personal unmanaged environments for graded labs.
Engagement question: Which setup step might block learners most?
-->

---

## Lab 2: Swagger API Exploration

- Open documented endpoints
- Identify required headers and payload fields
- Execute sample requests
- Record observed response patterns
- Raise first contract mismatch observation

<!--
Explanation script: Start with contract literacy before advanced API checks.
Real-world example: Early contract mismatch reports prevent downstream confusion.
Common mistakes: Running requests without understanding auth prerequisites.
Engagement question: What contract detail is easiest to misread?
-->

---

## Lab 3: Postman Collection Validation

```text
Import collection -> Configure environment -> Execute run
-> Capture failures -> Export report -> Attach to ADO
```

- Validate status, body, schema, and timing

<!--
Explanation script: Train repeatable API execution and reporting behavior.
Real-world example: Shared collection run standardizes team validation.
Common mistakes: Hardcoding tokens inside requests.
Engagement question: How will you keep collection data environment-safe?
-->

---

## Lab 4: Azure DevOps Project Setup

- Create project and sprint board
- Add area paths and iteration paths
- Configure work item templates
- Set workflow states and team ownership
- Create dashboard widgets for quality metrics

<!--
Explanation script: Build foundational project management structure for workflow labs.
Real-world example: Good board design enables clean reporting.
Common mistakes: Starting execution without workflow state definitions.
Engagement question: Which board metric do stakeholders ask for most?
-->

---

## Lab 5: Create Delivery Work Items

Create linked work items for one feature:

- Epic
- Feature
- User Story
- Development Task
- Testing Task
- Test Case
- Bug (if found)

<!--
Explanation script: Practice full traceability chain in ADO.
Real-world example: Linked artifacts simplify audit and release notes.
Common mistakes: Creating unlinked items that break visibility.
Engagement question: Which links are mandatory for your process?
-->

---

## Lab 6: Execute Manual Test Cases

- Run planned test suite in QA environment
- Mark pass, fail, or blocked with evidence
- Log defects with severity and priority
- Update story quality status
- Prepare summary for daily stand-up

<!--
Explanation script: Emphasize execution discipline and communication cadence.
Real-world example: Clear blocked reasons help remove dependencies quickly.
Common mistakes: Delaying result updates until end of sprint.
Engagement question: What is your rule for blocked test escalation?
-->

---

## Lab 7: Bug Reporting with Evidence

Evidence pack for each bug:

- Reproduction steps
- Expected vs actual
- Environment and build info
- Screenshot or OBS recording
- Impact assessment note

<!--
Explanation script: Raise reporting standard to production-team expectations.
Real-world example: Impact note helps prioritize issue rapidly.
Common mistakes: Missing exact input data used during failure.
Engagement question: Which evidence type helps developers most?
-->

---

## Lab 8: Sprint Demo Simulation

```text
Select completed stories -> Present quality evidence
-> Show known defects and risk profile -> Capture stakeholder feedback
-> Update release recommendation
```

- Demo confidence matters as much as demo functionality

<!--
Explanation script: Teach professional communication in demo and review events.
Real-world example: Honest risk narrative builds trust with leadership.
Common mistakes: Hiding unresolved risks during demos.
Engagement question: What is your release recommendation for this sprint?
-->

---

## Manual Track Deliverables

- 50 test case portfolio
- API execution report
- UI execution report
- Defect log with evidence
- Workflow artifacts in Azure DevOps
- Demo summary and release recommendation

<!--
Explanation script: Clarify expected artifacts for grading and portfolio use.
Real-world example: Combined artifacts demonstrate end-to-end testing competency.
Common mistakes: Submitting partial artifacts with missing traceability.
Engagement question: Which deliverable needs template support from instructor?
-->

---

<!-- _class: section -->
# Section 10
## Automation Fundamentals and Framework Design

<!--
Explanation script: Transition from manual operations to scalable automation capability.
Real-world example: Automation handles repetitive checks while testers focus on risk.
Common mistakes: Attempting automation without stable manual baseline.
Engagement question: Which repetitive test should be automated first in your context?
-->

---

## What Is Automation Testing?

Automation testing uses code to execute and verify tests repeatedly with speed and consistency.

- Best for stable, repeatable checks
- Enables CI/CD quality gates
- Complements exploratory manual testing

<!--
Explanation script: Frame automation as force multiplier, not replacement.
Real-world example: Nightly regression runs catch breakages early.
Common mistakes: Expecting automation to cover all exploratory learning.
Engagement question: What outcome do you expect most from automation?
-->

---

## When to Automate vs Not Automate

| Automate | Keep Manual |
| --- | --- |
| High-frequency regression | New feature exploration |
| Stable business rules | Rapidly changing UI prototypes |
| Data-driven validations | Usability and visual nuance |
| Repetitive API checks | One-time niche scenarios |

<!--
Explanation script: Help learners make practical ROI-based automation decisions.
Real-world example: Frequent smoke checks are prime automation candidates.
Common mistakes: Automating low-value or unstable scenarios first.
Engagement question: Which manual case from your suite is automation-ready?
-->

---

## Automation Toolchain

- IDE: Visual Studio or JetBrains Rider
- Language and test framework chosen by team standard
- Assertion libraries and reporting tools
- CI runner for scheduled and pull-request execution

> Screenshot placeholder: IDE solution explorer for test project

<!--
Explanation script: Explain toolchain components and integration expectations.
Real-world example: Standardized toolchain reduces onboarding friction.
Common mistakes: Mixing too many frameworks in one project.
Engagement question: Which language stack aligns with your product team?
-->

---

## What Is a Test Framework?

A framework is a structured architecture that organizes tests, data, utilities, execution, and reporting.

- Promotes maintainability
- Improves readability
- Supports scaling and reuse

<!--
Explanation script: Define framework as architecture, not just folder naming.
Real-world example: Reusable clients reduce duplicated API setup code.
Common mistakes: Writing tests directly in one large file.
Engagement question: What framework pain point do you face today?
-->

---

## API Framework Structure (Sample)

```text
api-tests/
  tests/
  clients/
  contracts/
  utilities/
  config/
  reports/
```

- Keep endpoint logic separate from test assertions

<!--
Explanation script: Present clean modular API framework baseline.
Real-world example: Client wrappers simplify auth token handling.
Common mistakes: Hardcoding URLs and credentials in test files.
Engagement question: Which folder do teams usually over-couple in your experience?
-->

---

## UI Framework Structure (Sample)

```text
ui-tests/
  page-objects/
  tests/
  fixtures/
  runners/
  utilities/
  reports/
```

- Page objects encapsulate UI interactions

<!--
Explanation script: Explain maintainability benefits of page object separation.
Real-world example: Locator updates occur in one page file, not every test.
Common mistakes: Embedding selectors directly in test assertions.
Engagement question: Do you currently use a page object model?
-->

---

## Page Object Model Diagram

```text
Test Case -> Page Object -> UI Element Actions -> Browser/App
```

- Tests describe intent
- Page objects handle implementation details

<!--
Explanation script: Clarify abstraction boundary in UI automation architecture.
Real-world example: Login test calls loginPage.signIn(), not raw click chains.
Common mistakes: Over-abstracting tiny actions and reducing readability.
Engagement question: Which UI flow is best first candidate for page objects?
-->

---

## Test Data Management in Automation

- Use generated or seeded data
- Avoid shared mutable test accounts
- Isolate data per test run when possible
- Clean up test artifacts automatically

<!--
Explanation script: Show that data strategy determines automation reliability.
Real-world example: Shared user accounts cause non-deterministic failures.
Common mistakes: Reusing stale IDs across environments.
Engagement question: What data creation method is feasible for your team?
-->

---

## Automation in CI/CD

```text
Commit -> Build -> Unit Tests -> API Smoke -> UI Smoke -> Report -> Merge/Block
```

- Fast feedback on pull requests
- Scheduled full regression outside peak hours

<!--
Explanation script: Explain where automation gates should run in pipeline.
Real-world example: PR smoke failures block risky merges.
Common mistakes: Running full UI suite on every commit and slowing teams.
Engagement question: Which stage should your first automation gate protect?
-->

---

## Reporting and Dashboards

- Pass/fail and trend history
- Flaky test rate
- Runtime and bottleneck analysis
- Defect linkage and traceability
- Release readiness summary

<!--
Explanation script: Teach metrics that drive action, not vanity.
Real-world example: Flaky trend dashboard guides stabilization work.
Common mistakes: Reporting counts without impact interpretation.
Engagement question: Which automation metric would most help your stakeholders?
-->

---

## Automation Coding Standards

- Naming conventions for tests and helpers
- One clear assertion intent per check block
- Reusable utilities with documentation
- Peer review for test code quality
- Linting and formatting rules

<!--
Explanation script: Emphasize that test code is production code for quality systems.
Real-world example: Naming standards improve triage from failing pipelines.
Common mistakes: Copy-paste tests creating maintenance debt.
Engagement question: What coding standard should be mandatory from day one?
-->

---

## Flaky Automation Control Plan

```text
Detect -> Tag -> Investigate root cause -> Fix -> Monitor recurrence
```

- Quarantine only as temporary measure
- Track mean time to stabilize

<!--
Explanation script: Provide systematic approach for flaky suite governance.
Real-world example: Repeated timeout failures may indicate environment saturation.
Common mistakes: Ignoring flaky tests until confidence collapses.
Engagement question: Who owns flaky test backlog in your team?
-->

---

## Framework Maintenance Strategy

- Refactor quarterly for readability
- Review obsolete tests after feature changes
- Keep dependencies updated
- Enforce ownership and documentation
- Align with architecture evolution

<!--
Explanation script: Explain long-term care required for automation assets.
Real-world example: Framework drift makes onboarding and debugging harder.
Common mistakes: Treating framework as one-time setup.
Engagement question: How often should framework health reviews occur?
-->

---

<!-- _class: section -->
# Section 11
## Capstone and Professional Readiness

<!--
Explanation script: Shift to final integration project and presentation readiness.
Real-world example: Capstone mirrors real release cycle expectations.
Common mistakes: Building artifacts without cohesive quality narrative.
Engagement question: What capstone domain interests you most?
-->

---

## Capstone Project Brief

Deliver a complete testing strategy and execution package for a sample product:

- Requirements and risk matrix
- Manual test suite
- API test evidence
- UI test evidence
- Defect and triage log
- Demo and release recommendation

<!--
Explanation script: Define full-scope project boundaries and expected outputs.
Real-world example: Same package can be adapted for professional portfolio.
Common mistakes: Focusing on execution without strategy rationale.
Engagement question: Which capstone artifact will require most effort?
-->

---

## Capstone Milestones

```text
Milestone 1: Scope + risk mapping
Milestone 2: Test case design and review
Milestone 3: Execution and defect reporting
Milestone 4: Automation starter proof
Milestone 5: Final demo and release decision
```

<!--
Explanation script: Break capstone into manageable delivery checkpoints.
Real-world example: Milestones reduce last-minute rush and quality drops.
Common mistakes: Delaying evidence collection until final week.
Engagement question: Which milestone should include peer review?
-->

---

## Capstone Scoring Rubric

| Category | Weight |
| --- | --- |
| Test strategy quality | 20% |
| Test case depth and traceability | 20% |
| Execution evidence quality | 20% |
| Defect reporting and triage quality | 20% |
| Demo communication and recommendation | 20% |

<!--
Explanation script: Explain objective grading and quality expectations.
Real-world example: Balanced rubric rewards both technical and communication skills.
Common mistakes: Ignoring documentation quality in technical submissions.
Engagement question: Which rubric category will you prioritize first?
-->

---

## Instructor Facilitation Toolkit

- Session plan and timing guide
- Demo scripts and sample datasets
- Review checklists for assignments
- Feedback templates for learner coaching
- Progress dashboard for learner risk tracking

<!--
Explanation script: Equip instructor delivery for consistency and quality.
Real-world example: Standard feedback templates speed grading and improve fairness.
Common mistakes: Inconsistent coaching criteria across cohorts.
Engagement question: Which facilitation asset should be built first?
-->

---

## Common Programme Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| Environment instability | Pre-session health checks |
| Tool onboarding delays | Setup clinic before week 1 |
| Late assignment submissions | Milestone reminders and office hours |
| Weak evidence quality | Mandatory evidence template |
| Automation overwhelm | Phase-based ramp-up |

<!--
Explanation script: Proactively address operational risks for programme success.
Real-world example: Early setup clinic can save multiple teaching hours.
Common mistakes: Reacting to recurring risks without root-cause fixes.
Engagement question: Which risk is most likely in your learner cohort?
-->

---

## Delivery Options for Different Cohorts

- 5-day intensive bootcamp
- 4-week evening programme
- 8-12 week professional track
- Corporate customized onsite delivery

Each format uses the same core quality framework.

<!--
Explanation script: Show flexibility in delivery without compromising outcomes.
Real-world example: Corporate cohorts may prioritize workflow and reporting modules.
Common mistakes: Shortening course by removing practical labs entirely.
Engagement question: Which format best matches your audience needs?
-->

---

## Final Call to Action

From this programme, learners should leave able to:

- Think like quality engineers
- Execute like disciplined testers
- Communicate like release decision partners
- Build foundations for automation leadership

<!--
Explanation script: Reinforce professional identity and career outcomes.
Real-world example: Strong QA communication influences release confidence.
Common mistakes: Viewing testing role as only defect reporting.
Engagement question: What professional habit will you adopt immediately?
-->

---

# Thank You
## Questions, Discussion, and Next Cohort Planning

Instructor: **Kevin K.**  
Muchuo's Centre For Training and Development

<!--
Explanation script: Close with interaction, feedback collection, and next steps.
Real-world example: Invite learners to map current projects to this framework.
Common mistakes: Ending without action plan and support channel.
Engagement question: Which module should we deepen in the next session?
-->
