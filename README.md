<div align="center">
  <img src="assets/portfolio/zenku-social.jpg" alt="ZENKU — Baratam Praneeth Gupta" width="100%" />
  <p>
    <a href="https://praneeth-zenku-portfolio.tech/">PORTFOLIO</a>
    &nbsp; / &nbsp;
    <a href="https://github.com/Praneeth0910">GITHUB</a>
    &nbsp; / &nbsp;
    <a href="https://www.linkedin.com/in/baratam-praneeth-gupta-zenku0910/">LINKEDIN</a>
    &nbsp; / &nbsp;
    <a href="mailto:praneeth.gupta09@gmail.com">EMAIL</a>
  </p>
  <sub>FULL-STACK & MOBILE · AI / AGENT SYSTEMS · RELIABILITY · QUANTUM COMPUTING</sub>
</div>

---

## 00 / About

I'm Praneeth — a Computer Science student at **SRM University-AP**, also studying through the **BS (Foundation), Data Science and Applications programme at IIT Madras**.

Most of my work sits between product engineering and research: mobile and web software, agent environments, secure execution, backend systems, and quantum experiments. I like getting close to the actual problem, writing down what the system must never do, and building from there.

I care about the interface, but I care just as much about what sits behind it: who owns the state, what happens when a dependency fails, and whether the result can be verified.

## 01 / Selected work

These are selected projects from the ZENKU portfolio. The cover art is part of the portfolio's visual system — abstract 3D artwork, **not screenshots of the applications**.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://praneeth-zenku-portfolio.tech/projects/oryzo_ai/">
        <img src="assets/portfolio/goboxd.webp" alt="GoBoxd abstract 3D project cover" width="100%" />
      </a>
      <sub>01 — SYSTEMS / TEAM SUDO / 1ST PLACE</sub>
      <h3>Goboxd</h3>
      <p>A Go code-execution service for untrusted programs, using nsjail and Docker with bounded runtime resources and a pluggable language registry.</p>
      <p><strong>Recognition:</strong> 1st Place, IITM Hackathon 2026. Team project.</p>
      <a href="https://github.com/Praneeth0910/goboxd">REPOSITORY ↗</a>
      &nbsp; · &nbsp;
      <a href="https://praneeth-zenku-portfolio.tech/projects/oryzo_ai/">CASE STUDY ↗</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://praneeth-zenku-portfolio.tech/projects/atlas_motion/">
        <img src="assets/portfolio/incident-response.webp" alt="Incident Response RL abstract 3D project cover" width="100%" />
      </a>
      <sub>02 — REINFORCEMENT LEARNING / TEAM PROJECT / FINALIST</sub>
      <h3>Incident Response RL Environment</h3>
      <p>A Gymnasium benchmark for SRE agents: investigate under partial observability, avoid red herrings, handle compound incidents, and verify fixes against environment state.</p>
      <p><strong>Recognition:</strong> Finalist, Meta × Hugging Face × PyTorch × Unsloth AI 2026. Team project.</p>
      <a href="https://github.com/Praneeth0910/incident-response-env">REPOSITORY ↗</a>
      &nbsp; · &nbsp;
      <a href="https://praneeth-zenku-portfolio.tech/projects/atlas_motion/">CASE STUDY ↗</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://praneeth-zenku-portfolio.tech/projects/of_the_oak/">
        <img src="assets/portfolio/lara.webp" alt="LARA cross-device agent abstract 3D project cover" width="100%" />
      </a>
      <sub>03 — CROSS-DEVICE / HUMAN-IN-THE-LOOP / PROTOTYPE</sub>
      <h3>LARA — Cross-Device Work Agent</h3>
      <p>A phone-and-PC agent concept: the phone handles local perception through camera and voice; the PC handles files and execution. Consequential actions stay behind user approval.</p>
      <p><strong>Context:</strong> iQOO Hackathon 2026, Productivity Track. Prototype / architecture showcase.</p>
      <a href="https://praneeth-zenku-portfolio.tech/projects/of_the_oak/">CASE STUDY ↗</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://praneeth-zenku-portfolio.tech/projects/everswap/">
        <img src="assets/portfolio/quantum-catalyst.webp" alt="Quantum Catalyst Platform abstract 3D project cover" width="100%" />
      </a>
      <sub>04 — QUANTUM / SCIENTIFIC COMPUTING / RESEARCH</sub>
      <h3>Quantum Catalyst Platform</h3>
      <p>A research prototype combining VQE, quantum-ML workflows, molecular validation with RDKit, and classical baselines for catalyst exploration.</p>
      <p><strong>Tools:</strong> Python, Qiskit, PennyLane, RDKit, Streamlit.</p>
      <a href="https://github.com/Praneeth0910/Quantum_catalyst_platform-Using-qubits-emulation-and-QML-">REPOSITORY ↗</a>
      &nbsp; · &nbsp;
      <a href="https://praneeth-zenku-portfolio.tech/projects/everswap/">CASE STUDY ↗</a>
    </td>
  </tr>
</table>

## 02 / Current engineering notes

**RelayX — [repository](https://github.com/Praneeth0910/RelayX)**

A multilingual non-delivery recovery platform. Its current repository is an **architecture-first, pre-implementation baseline**: the design separates language understanding from authorization, makes external writes durable, and treats the transport-management system as the authority for shipment state.

**SQLab — [repository](https://github.com/Praneeth0910/SQLab)**

An OpenEnv environment for agents diagnosing PostgreSQL incidents across 17 fault types. The grader checks the database state, not whether an agent merely describes the right fix; reward shaping also includes anti-reward-hacking safeguards.

**PAEORA — [repository](https://github.com/Praneeth0910/PAEORA)**

A research compendium and interactive prototype for offline-first neurological self-tracking and rehabilitation workflows. The current UI is simulated; this is not a clinically validated medical device.

Other work in the portfolio includes [Digital Inheritance](https://github.com/Praneeth0910/Digital_will), [Agentic Factory Gym](https://github.com/Praneeth0910/Agentic-Factory-Gym), [TRACE](https://github.com/Praneeth0910/Trace), [RIPTIDE](https://praneeth-zenku-portfolio.tech/projects/spatial_fusion/), EV Shuttle Optimisation research, and the [Qiskit Fall Fest 2026 technical team](https://github.com/Praneeth0910/QisKit-Fall-Fest-2026-tech-team).

## 03 / How I make engineering decisions

I don't pick an architecture because it looks modern. I want a reason for every boundary.

<div align="center">
  <img src="assets/decision-boundaries.svg" alt="RelayX architecture: interpretation, deterministic authorization, durable action, and external system of record, with human takeover and reconciliation" width="100%" />
</div>

RelayX is a useful example of how I think about consequential automation:

- **Interpretation is not authorization.** The model can extract intent and draft a response; it does not get unrestricted access to external APIs.
- **State has an owner.** The TMS owns shipment state. RelayX owns conversation state, consent intent, and its action ledger.
- **A side effect needs a durable record.** Actions use idempotency keys and an outbox so a process restart or duplicate event does not silently create a second operation.
- **An ambiguous result stays ambiguous.** A timeout is not proof that a write failed. Reconcile against the system of record before deciding what happened.
- **A human must be able to take over.** Takeover pauses automation and reminders; it is a real workflow state, not a note in the UI.

The same checks show up in my other work: explicit resource limits in sandboxing, deterministic evaluation in agent environments, human confirmation around sensitive mobile workflows, and classical baselines in quantum experiments.

## 04 / What I reach for

| Area | Tools and technologies |
|---|---|
| **Languages** | C, C++, Java, Python, Go, JavaScript, TypeScript, SQL |
| **Web & mobile** | React, Vite, Flutter, Node.js, Express, FastAPI |
| **AI & research** | PyTorch, Gymnasium, reinforcement learning, Qiskit, PennyLane, VQE, RDKit |
| **Systems** | PostgreSQL, MongoDB, Docker, Linux, Git, GitHub Actions |

I choose the tool around the constraint. The list is a map of what I've worked with, not a claim that every tool is an expert-level skill.

## 05 / Outside the editor

- **SRM University-AP** — B.Tech, Computer Science and Engineering.
- **IIT Madras** — BS (Foundation), Data Science and Applications.
- **Aanu Tattva Lab** — Executive, Quantum Computing; research around variational quantum algorithms and QML benchmarks.
- **Qiskit Fall Fest 2026** — Technical Program Cell Head; led the technical programme and final reporting.

Selected recognition: **1st Place** at IITM Hackathon 2026 (Goboxd, Team Sudo) · **Finalist** in the Meta × Hugging Face × PyTorch × Unsloth AI 2026 programme (Incident Response RL) · **2nd Place** at the SRM AP E-Cell Ideathon (TRACE).

## 06 / GitHub Wrapped 2026

<div align="center">
  <a href="https://git-wrapped.com/2026/Praneeth0910">
    <img src="https://git-wrapped.com/api/github/wrapped-card?username=Praneeth0910&theme=2" alt="Praneeth0910's GitHub Wrapped 2026" width="100%" />
  </a>
</div>

## 07 / Activity

A record of the work, not a target to optimise. The contribution animation is generated from GitHub's contribution calendar; it does not create commits.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Praneeth0910/Praneeth0910/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Praneeth0910/Praneeth0910/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/Praneeth0910/Praneeth0910/output/github-contribution-grid-snake.svg" alt="Animated GitHub contribution calendar" width="100%" />
  </picture>
</div>

<div align="center">
  <sub>ZENKU / BARATAM PRANEETH GUPTA</sub>
  <br />
  <a href="https://praneeth-zenku-portfolio.tech/">OPEN THE PORTFOLIO ↗</a>
  &nbsp; · &nbsp;
  <a href="mailto:praneeth.gupta09@gmail.com">GET IN TOUCH ↗</a>
</div>
