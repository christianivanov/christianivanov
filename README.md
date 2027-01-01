**Senior Backend Engineer** · Java in production · Rust in open source

8+ years designing and running Java services for high-volume, real-time sports data platforms. In Rust I build
security tooling, tested and released like production software.
I care about correctness, security and systems that are easy to operate.

**Open to** senior backend roles  
**Contact** [LinkedIn](https://www.linkedin.com/in/christian-ivanov-del-real-11552643) · [Blog](https://christianivanov.github.io)

### Open source

Security tooling I design and maintain, written in Rust:

- **[Resguardo](https://github.com/christianivanov/resguardo)**: HTTP egress gateway for LLM APIs.
  Request scanning and redaction, policy enforcement, streaming, hash-chained signed audit log,
  reproducible releases with provenance attestations.
- **[Probative](https://github.com/christianivanov/probative)**: reproduces memory-safety
  vulnerability reports in a sandbox and issues a signed verdict anyone can re-run.

Performance tooling, in Java:

- **[flightcheck](https://github.com/christianivanov/flightcheck)**: catches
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

### After hours

I'm passionate about video games: I play them in my spare time, and now I'm making my own.

<a href="https://github.com/christianivanov/sima"><img src="assets/sima-clip.webp" width="680" alt="Sima: a sorceress crosses a crypt, a colossus of melted wax with a bell for a head rises from the floor, she blows out her candles and its blue eye opens, a fight in the forge, a frozen vigil, and the colossus bursting into light"></a>

- **[Shadeweaver](https://github.com/christianivanov/shadeweaver)**: my own WebGPU engine for action
  games, where light is part of the rules: it bounces, it casts a shadow for every enemy in the
  horde, and the game can ask it who is lit and who is hidden. Global illumination in real time,
  crowds of thousands and pixel art with real depth underneath, written from scratch in JavaScript
  and WGSL.
- **[Sima](https://github.com/christianivanov/sima)**: a bottomless baroque action RPG that runs in a
  browser tab. A dependency-free Rust core in WebAssembly and a custom WebGPU renderer, with no
  engine and no asset files: every creature, sound and note of music is computed. Light is a rule of
  the game: it decides who is exposed and who is hidden, and you can blow it out so the dead fight
  for you. Every day there is one dungeon, the same for everyone, and one life to go down it.
  [Play it](https://christianivanov.github.io/sima/), in English and Spanish.
- **[verbia](https://github.com/christianivanov/verbia)**: Conway's Game of Life where every
  cell is a word. Words survive, blend and die by their neighbours and by what they mean
  (word embeddings), and a small local language model turns the phrases the board produces into
  verse. A terminal piece in Rust, in English and Spanish.
