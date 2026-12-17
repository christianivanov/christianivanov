**Senior Backend Engineer** · Java in production · Rust in open source

8+ years designing and running Java services for high-volume, real-time sports data platforms. In Rust I build
security tooling, tested and released like production software.
I care about correctness, security and systems that are easy to operate.

**Open to** senior backend roles  
**Contact** [LinkedIn](https://www.linkedin.com/in/christian-ivanov-del-real-11552643) · [Blog](https://christianivanov.github.io)

<img src="assets/terminal-v3.svg" width="680" alt="Terminal recording: Christian Ivanov del Real, senior backend engineer; at work Java, Spring Boot, Kafka, PostgreSQL, Kubernetes; open source in Rust with Tokio, Axum, rustls; Resguardo refuses a request carrying an AWS key with 403 SENSITIVE_DATA and the signed audit log verifies OK. It types, scans, blocks and clears in a loop">

### Open source

Security tooling I design and maintain, written in Rust:

- **[Resguardo](https://github.com/christianivanov/resguardo)**: HTTP egress gateway for LLM APIs.
  Request scanning and redaction, policy enforcement, streaming, hash-chained signed audit log,
  reproducible releases with provenance attestations.
- **[Probative](https://github.com/christianivanov/probative)**: reproduces memory-safety
  vulnerability reports in a sandbox and issues a signed verdict anyone can re-run.

Performance tooling, in Java:

- **[flightcheck](https://github.com/christianivanov/flightcheck)** *(in progress)*: catches
  performance regressions in Java pull requests. Records JUnit scenarios with JDK Flight Recorder
  on `main` and on the PR, compares allocations, I/O, lock contention and exceptions with proper
  statistics, points at the changed lines, and explains the finding in a PR comment.

Developer tooling, also in Rust:

- **[jloop](https://github.com/christianivanov/jloop)**: fast Java test feedback for AI coding
  agents. Compiles Maven projects without Maven, runs only the tests a change affects and returns
  a summary short enough for an agent to read. In early development.
- **[molde](https://github.com/christianivanov/molde)**: measures how much of a crate's behavior
  its tests actually determine. AI agents rebuild the code from the tests alone; every behavioral
  difference from the original is a gap in the spec, with a proposed test to close it. Research
  prototype, in early development.

Creative coding:

- **[verbia](https://github.com/christianivanov/verbia)**: Conway's Game of Life where every
  cell is a word. Words survive, blend and die by their neighbours and by what they mean
  (word embeddings), and a small local language model turns the phrases the board produces into
  verse. A terminal piece in Rust, in English and Spanish.
