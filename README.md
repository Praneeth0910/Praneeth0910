<div align="center">
  <img src="assets/profile-hero.svg" alt="Praneeth Gupta — AI systems, reliability engineering and quantum computing" width="100%" />

  <p>
    <strong>Computer Science · AI Systems · Reliability & Security · Quantum Computing</strong>
  </p>
  <p>
    <a href="https://praneeth-zenku-portfolio.tech/">Portfolio</a> ·
    <a href="https://github.com/Praneeth0910">GitHub</a> ·
    <a href="mailto:praneeth.gupta09@gmail.com">Email</a>
  </p>
  <p>
    <img src="https://komarev.com/ghpvc/?username=Praneeth0910&style=flat&color=0f766e" alt="Profile views" />
    <img src="https://img.shields.io/badge/building-with%20intent-0f766e?style=flat" alt="Building with intent" />
    <img src="https://img.shields.io/badge/curiosity-always%20on-2563eb?style=flat" alt="Curiosity always on" />
  </p>
</div>

## Hey, I'm Praneeth.

I'm a Computer Science undergrad at **SRM University-AP** and a **BS Data Science (Foundation) learner at IIT Madras**. I build across the boundary between applied AI and dependable software: agentic systems, reinforcement-learning environments, backend platforms, security-focused tooling, and quantum-computing prototypes.

What I enjoy most is taking an ambiguous problem, figuring out what is actually true, and turning it into a system with clear boundaries, testable behaviour, and documentation that another engineer can trust.

I'm especially interested in **AI systems engineering, backend/platform engineering, reliability, security, and quantum or scientific computing**.

## What I work on

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🤖 AI & agentic systems</h3>
      Environments and tools where agents investigate, plan, act, and are evaluated against real system state—not just convincing text.
    </td>
    <td width="33%" valign="top">
      <h3>🛡️ Systems & reliability</h3>
      APIs, secure execution, stateful workflows, failure recovery, observability, and the boundaries that keep automation safe.
    </td>
    <td width="33%" valign="top">
      <h3>⚛️ Quantum & scientific computing</h3>
      Quantum simulation, VQE, quantum ML experiments, molecular workflows, and classical-versus-quantum comparisons.
    </td>
  </tr>
</table>

## Selected work

These are selected public repositories, not a claim that every idea is production software. I label the maturity of each project so the scope stays clear.

| Project | What it explores | Stage |
|---|---|---|
| [**RelayX**](https://github.com/Praneeth0910/RelayX) | A multilingual non-delivery recovery platform. The LLM interprets customer intent; deterministic policy validates actions; durable workflows perform writes; the TMS remains authoritative. Includes action lifecycle, idempotency, reconciliation, consent, and human takeover design. | **Architecture-first baseline** · implementation not started |
| [**SQLab**](https://github.com/Praneeth0910/SQLab) | An OpenEnv environment where agents diagnose and repair PostgreSQL incidents across 17 fault scenarios. Uses a deterministic grader and anti-reward-hacking safeguards instead of an LLM judge. | **Implemented environment & evaluation** |
| [**Incident Response Environment**](https://github.com/Praneeth0910/incident-response-env) | A team-built RL benchmark where agents investigate microservice incidents under partial observability, red herrings, multi-fault scenarios, and cascading failures. | **Team build / benchmark** |
| [**Agentic Factory Gym**](https://github.com/Praneeth0910/Agentic-Factory-Gym) | An industrial fault-recovery environment with 20 scenarios, multi-modal telemetry, an explicit safety shield, and FastAPI plus Gradio interfaces. | **Team build / simulation** |
| [**ClassroomGPT**](https://github.com/Praneeth0910/classroomgpt) | A Google Classroom assistant built with FastAPI and FastMCP. OAuth credentials stay server-side; read-only Classroom tools are separated from encrypted local academic context. | **Working software project** |
| [**Quantum Catalyst Platform**](https://github.com/Praneeth0910/Quantum_catalyst_platform-Using-qubits-emulation-and-QML-) | A Streamlit research prototype combining VQE, Qiskit, quantum-ML workflows, RDKit molecule validation, visualisation, and classical baselines. | **Research prototype** |
| [**PAEORA**](https://github.com/Praneeth0910/PAEORA) | An offline-first neurological self-tracking and rehabilitation concept, designed around privacy, cautious safety gates, and caregiver workflows. The current UI is illustrative/simulated—not a validated medical device. | **Research compendium & interactive prototype** |
| [**TRACE**](https://github.com/Praneeth0910/Trace) | A railway safety and traffic-intelligence prototype exploring signal-conflict detection, routing risk, and decision support using simulated operational data. | **Prototype / team work** |

For the broader project gallery, demos, and technical write-ups, see **[my portfolio](https://praneeth-zenku-portfolio.tech/projects/)**.

## How I approach engineering

I don't start with a framework choice. I start by reducing uncertainty.

<div align="center">
  <img src="assets/engineering-loop.svg" alt="Engineering loop: discover, gather evidence, model, design, build, verify, document and iterate" width="100%" />
</div>

1. **Understand the problem.** Identify the user, operating environment, failure cost, and what a useful outcome actually means.
2. **Separate evidence from assumptions.** Record what is documented, what has been observed, what is inferred, and what still needs validation.
3. **Model before scaling.** Define domain entities, state transitions, ownership, invariants, and trust boundaries before adding complexity.
4. **Design failure paths early.** Consider retries, duplicate events, partial failure, uncertain outcomes, unsafe actions, and human intervention—not only the happy path.
5. **Build in verifiable slices.** Prefer small interfaces, automated tests, reproducible experiments, and observable behaviour over impressive but untestable demos.
6. **Document as the system changes.** Keep architecture notes, decision records, setup instructions, test evidence, limitations, and next actions close to the code.
7. **Measure and revise.** Compare against a baseline, inspect failure cases, and change the design when evidence demands it.

## Engineering principles I try to follow

<div align="center">
  <img src="assets/decision-boundaries.svg" alt="AI interpretation flows through schema validation and deterministic policy before a durable workflow can execute an external side effect, with human oversight and observability" width="100%" />
</div>

- **AI can interpret; it should not automatically own authority.** For consequential actions, use constrained outputs, validation, deterministic policy, and explicit authorization.
- **Make trust boundaries visible.** Minimise sensitive data, keep credentials server-side, define who can act, and make human takeover a real system state.
- **Treat side effects as first-class records.** Use durable action state, idempotency keys, outbox patterns, and reconciliation where external systems can time out or return ambiguous results.
- **Never promote an assumption into a fact.** Label implemented, simulated, planned, observed, and unproven behaviour separately.
- **Reliability is part of the feature.** Error handling, tests, logs, metrics, recovery paths, and operational notes belong in the design—not in a last-minute polish pass.
- **Documentation is an engineering output.** Each meaningful milestone should leave behind what changed, why it changed, what was verified, what remains uncertain, and what comes next.

A few rules I keep coming back to: **a demo is not a production system; a passing test is not a production guarantee; and a model output is not authorization.**

## Tools I use

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,c,java,go,ts,js,dart,flutter,react,fastapi,postgres,redis,sqlite,docker,linux,git,github&perline=9" alt="Languages and tools" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/AI%20%26%20RL-PyTorch%20%7C%20Gymnasium-EE4C2C?style=flat-square" alt="AI and reinforcement learning" />
  <img src="https://img.shields.io/badge/Quantum-Qiskit%20%7C%20VQE-6929C4?style=flat-square" alt="Quantum computing" />
  <img src="https://img.shields.io/badge/Chemistry-RDKit-2E8B57?style=flat-square" alt="RDKit" />
  <img src="https://img.shields.io/badge/Protocols-MCP%20%7C%20OpenEnv-2563EB?style=flat-square" alt="MCP and OpenEnv" />
</div>

## GitHub activity

I care more about meaningful engineering output than a coloured contribution grid. This section is here to make the work visible—not to encourage empty commits.

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Praneeth0910&show_icons=true&hide_border=true&include_all_commits=true&rank_icon=percentile&theme=transparent" alt="GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Praneeth0910&layout=compact&langs_count=8&hide_border=true&theme=transparent" alt="Most used languages" />
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Praneeth0910&theme=github-compact&hide_border=true&area=true" alt="GitHub contribution activity graph" width="100%" />
</div>

### Contribution grid — animated

The snake animation is generated from the actual GitHub contribution calendar by a scheduled GitHub Actions workflow in this repository. It does not create commits to manufacture activity.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Praneeth0910/Praneeth0910/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Praneeth0910/Praneeth0910/output/github-contribution-grid-snake.svg" />
    <img alt="Animated snake moving through my GitHub contribution grid" src="https://raw.githubusercontent.com/Praneeth0910/Praneeth0910/output/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</div>

## A little more about me

- 🎓 **Education:** B.Tech Computer Science at SRM University-AP; BS Data Science (Foundation) track at IIT Madras.
- 🧪 **Research interests:** agent evaluation, reinforcement learning, quantum algorithms, and scientific computing.
- 🧰 **Engineering interests:** backend systems, secure runtimes, developer tooling, APIs, and reliability engineering.
- 📝 **Working habit:** keep a decision trail; update the docs after meaningful work; make the next action explicit.

<div align="center">
  <h3>Have a problem worth engineering?</h3>
  <p>I'm interested in thoughtful collaborations across AI systems, infrastructure, security, and scientific computing.</p>
  <a href="https://praneeth-zenku-portfolio.tech/">Explore my work</a> ·
  <a href="mailto:praneeth.gupta09@gmail.com">Get in touch</a>
  <br /><br />
  <sub>Built with curiosity, evidence, and a bias toward systems that hold up under pressure.</sub>
</div>
