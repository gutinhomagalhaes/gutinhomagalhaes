# Gustavo Magalhães

**Software Architect · Rust Backend Engineer · Open-Source Maintainer**

I'm a software architect and hands-on backend engineer based in Brazil, with 18+ years of experience across IT and software engineering, including 5+ years working with Rust. I build reliable, maintainable systems with a focus on correctness, explicit domain models, explainability, and operational resilience. I've also led remote engineering teams and delivered cloud-native solutions from architecture through production.

## Featured project — RuleFlow

[RuleFlow](https://github.com/ruleflow-br) is my open-source decision automation and workflow orchestration project, originally developed for a commercial AWS-based platform and now published under Apache-2.0. Its Rust engine evaluates business rules, executes deterministic workflows, and compiles state machines to Amazon States Language. The same core runs natively and in WebAssembly.

**[Try the interactive Workflow Studio](https://ruleflow-br.github.io/ruleflow-wasm-oss/workflow.html) · [Explore the decision playground](https://ruleflow-br.github.io/ruleflow-wasm-oss/) · [Read the technical portfolio](https://github.com/ruleflow-br/.github/blob/main/PORTFOLIO.md)**

| Repository | What to explore |
| --- | --- |
| [ruleflow-engine-oss](https://github.com/ruleflow-br/ruleflow-engine-oss) | Ten-crate Rust workspace, typed models, expression evaluation, decision tables, workflow interpreter, ASL compiler and native tests. |
| [ruleflow-wasm-oss](https://github.com/ruleflow-br/ruleflow-wasm-oss) | Browser-based workflow editor, real asynchronous debugger, scoped breakpoints, execution timeline and variable inspector. |
| [ruleflow-examples-oss](https://github.com/ruleflow-br/ruleflow-examples-oss) | Reproducible decision models, test cases and workflow compilation examples. |
| [integrations](https://github.com/ruleflow-br/integrations) | Local HTTP integration and documented API contracts. |

The browser demo uses compiled Rust/WASM, not a scripted imitation of the engine. It runs entirely client-side on GitHub Pages without an active backend or AWS deployment. The public project includes native and WASM tests, browser regression checks, CI and dependency/license scanning. Service and human tasks in the demo are simulated; the original commercial service is no longer hosted.

## Engineering focus

- **Rust:** ownership and borrowing, typed error handling, async execution, serialization, modular crates, deterministic evaluation and WebAssembly.
- **Backend and distributed systems:** REST APIs, event-driven services, idempotency, messaging, observability and resilient service design.
- **Cloud-native architecture:** AWS, Kubernetes, Terraform, containers and automated CI/CD.
- **Data and integration:** PostgreSQL, Redis, MongoDB, API gateways, identity and access management.
- **Engineering leadership:** architecture decisions, technical documentation, code review, testability and mentoring.

**Languages and tools:** Rust · Go · Java · TypeScript/Node.js · Python · SQL

## Start here

For a technical review of my Rust work, I recommend starting with the [engine source](https://github.com/ruleflow-br/ruleflow-engine-oss), then following the [five-minute portfolio walkthrough](https://github.com/ruleflow-br/.github/blob/main/PORTFOLIO.md) to see the interpreter, debugger, automated tests and live demo together. I value reproducible builds, documented design trade-offs, and transparent verification over unsupported claims.

Thanks for visiting! Feel free to explore the repositories and share engineering feedback through GitHub issues.
