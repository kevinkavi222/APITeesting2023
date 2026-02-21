---
marp: true
theme: default
paginate: true
size: 16:9
title: Software Testing
description: Course presentation deck
---

# Software Testing
## Course Introduction

- Instructor: _Add instructor name_
- Term: _Add term or semester_
- Contact: _Add email or communication channel_

---

## Why Software Testing Matters

- Detect defects before users see them
- Reduce production outages and rework costs
- Increase confidence in releases
- Support maintainability and refactoring
- Protect business reputation and trust

---

## Course Learning Outcomes

By the end of this course, students should be able to:

1. Explain key software testing principles
2. Design effective test cases
3. Apply unit, integration, and system testing
4. Use automation tools in CI/CD workflows
5. Report quality risks with meaningful metrics

---

## Course Roadmap

1. Fundamentals of quality and testing
2. Test design techniques
3. Test levels and test types
4. Test automation and frameworks
5. API, UI, performance, and security testing
6. Test strategy, reporting, and process improvement

---

## Quality Assurance vs Quality Control

**Quality Assurance (QA)**
- Process-focused
- Prevents defects
- Standards, reviews, and continuous improvement

**Quality Control (QC)**
- Product-focused
- Finds defects
- Test execution and verification activities

---

## Core Testing Principles

1. Testing shows presence of defects, not their absence
2. Exhaustive testing is impossible
3. Early testing saves time and cost
4. Defects cluster in a small number of modules
5. Pesticide paradox: vary tests to keep finding issues
6. Testing is context dependent
7. Absence of errors is not enough if requirements fail

---

## Software Development Life Cycle and Testing

- **Requirements**: acceptance criteria, testability reviews
- **Design**: static analysis, walkthroughs
- **Implementation**: unit tests, code reviews
- **Integration**: interface and contract validation
- **Deployment**: smoke tests and release verification
- **Maintenance**: regression suites and monitoring feedback

---

## Static vs Dynamic Testing

**Static Testing**
- No code execution
- Reviews, inspections, linting, static analyzers
- Finds defects early in artifacts

**Dynamic Testing**
- Code is executed
- Manual and automated test runs
- Validates behavior under different conditions

---

## Test Levels

- **Unit testing**: smallest testable components
- **Integration testing**: interactions between components
- **System testing**: full application behavior
- **Acceptance testing**: fitness for business use

Each level has different scope, data needs, and ownership.

---

## Test Types

- Functional testing
- Regression testing
- Smoke and sanity testing
- Exploratory testing
- Usability testing
- Performance testing
- Security testing
- Compatibility testing

---

## Black-Box Test Design Techniques

- Equivalence partitioning
- Boundary value analysis
- Decision table testing
- State transition testing
- Use-case based testing

Goal: maximize coverage with fewer but higher-value tests.

---

## White-Box Test Design Techniques

- Statement coverage
- Branch coverage
- Path coverage
- Condition and MC/DC coverage
- Mutation testing

Useful for validating internal logic quality and robustness.

---

## Good Test Case Structure

- **ID and title**
- **Preconditions**
- **Test data**
- **Test steps**
- **Expected result**
- **Postconditions**
- **Traceability to requirement**

Keep steps clear, atomic, and reproducible.

---

## Defect Lifecycle

1. New
2. Assigned
3. In progress
4. Resolved
5. Retest
6. Closed (or Reopened)

Track severity, priority, root cause, and fix version.

---

## Test Automation Strategy

- Start with stable, repetitive, high-value scenarios
- Build a maintainable test pyramid
- Keep tests deterministic and environment-aware
- Separate test data from test logic
- Integrate into CI/CD with fast feedback

---

## The Test Pyramid

- **UI tests**: fewer, slower, end-to-end confidence
- **Service/API tests**: medium count, strong integration checks
- **Unit tests**: many, fast, isolate business logic

Balance quality signal, speed, and maintenance effort.

---

## API Testing Essentials

- Validate status codes, headers, and payload schemas
- Verify happy paths and error handling
- Test authentication and authorization boundaries
- Include data validation and idempotency checks
- Automate contract checks for backward compatibility

---

## UI Testing Essentials

- Cover key user journeys
- Use resilient selectors
- Avoid timing flakiness with explicit waits
- Validate accessibility basics
- Keep E2E tests focused on business-critical flows

---

## Performance and Security Testing

**Performance**
- Baseline latency and throughput
- Load, stress, spike, and endurance scenarios

**Security**
- OWASP Top 10 mindset
- Input validation and access control tests
- Dependency and vulnerability scanning

---

## CI/CD and Testing

- Run unit tests on every commit
- Run integration and API tests in pull requests
- Run E2E tests on protected branches and release candidates
- Block merges on critical failures
- Publish reports and trends automatically

---

## Test Metrics That Matter

- Requirement coverage
- Defect density
- Escaped defects
- Test pass rate and flakiness
- Mean time to detect and mean time to resolve

Use metrics to guide decisions, not to punish teams.

---

## Shift-Left and Shift-Right Testing

**Shift-left**
- Earlier reviews and test design
- Prevent defects before coding completes

**Shift-right**
- Testing in production-like and live environments
- Synthetic monitoring, canary analysis, and feature flags

Combine both for end-to-end quality feedback.

---

## Common Testing Challenges

- Unclear requirements
- Unstable test environments
- Flaky automated tests
- Limited test data
- Tight deadlines and scope creep

Address with better collaboration, tooling, and prioritization.

---

## Team Roles and Collaboration

- Developers: unit tests, code quality, quick fixes
- QA engineers: strategy, risk focus, exploratory depth
- Product owners: clear acceptance criteria
- DevOps: reliable pipelines and environments

Quality is a shared responsibility.

---

## Sample Weekly Course Breakdown

- Week 1: Testing fundamentals and principles
- Week 2: Test design techniques
- Week 3: Unit and integration testing
- Week 4: System and acceptance testing
- Week 5: Automation frameworks
- Week 6: API and UI testing labs
- Week 7: Performance and security testing
- Week 8: Final project presentations

---

## Assessment Model (Example)

- Quizzes: 15%
- Labs/Assignments: 35%
- Midterm exam: 20%
- Final project: 30%

Adjust percentages to your institution guidelines.

---

## Final Project Idea

Build a complete test strategy for a sample web application:

- Requirement analysis and risk matrix
- Manual test cases
- Automated API and UI smoke suite
- Defect reports
- Metrics dashboard summary

---

## Thank You

Questions and discussion

_Next step: update this deck with your course policy, tools, and lab details._
