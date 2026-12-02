---
project_outline: "[[00-project/01-project-outline]]"
title: "Least Privilege on a Budget · Presentation 2"
h1-scale: 80%
text-scale: 85%
table-scale: 85%
---

<!-- @slide Title -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @set-align left -->
<!-- @set-width 80% -->

<!-- @scale 160% -->
# Least Privilege on a Budget

### An agent-native operating system for AI agents on low-cost hardware

<!-- @gap 4 -->

**Olt Bajrami**

Neptun: P3FEII · Supervisor: Dr. Storcz Tamás · Project ID: 2026-ST-06

Project course · Presentation 2

<!-- @note -->
> Good morning. I'm Olt Bajrami, and this is the second presentation of **Least Privilege on a Budget**.
>
> Last time I promised that technical decisions come in presentation 2. Today: a short summary of the specification, the requirements, my technical proposal with the reason and the alternative for each choice, the plan for semester 2, and the open risks.

---

<!-- @slide Specification summary -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @set-align left -->

<!-- @scale 70% -->
## Specification summary

# Recap: one keycard per job

<!-- @columns 3 4 -->

### _The problem_
Personal AI agents run with the owner's full permissions and read untrusted content all day.

<!-- @col-break -->

### _The idea_
The agent may be fooled, but it **cannot act outside its permissions**.

<!-- @col-break -->

### _The goal_
A working system on a Raspberry Pi 5, compared with a Mac mini and a standard Linux Pi.

<!-- @columns -->

<!-- @reveal -->
<!-- @callout info -->
# Rules that hold no matter what the agent asks
> 🤖 The agent is never trusted · 🚫 Everything is denied unless allowed · 🪪 Task permissions can only shrink

<!-- @note -->
> A quick reminder. Agents like OpenClaw run with all of the owner's permissions while reading content written by strangers. My system accepts that the agent may be fooled, but makes sure it cannot act outside the current task's permissions. And the goal is a fair three-way comparison.
>
> The specification now has five actors, eight use cases, sixteen functional requirements and ten business rules.
>
> **[next]** Three rules carry the design: the agent is never trusted, everything is denied unless allowed, and a task's permissions can only shrink.

---

<!-- @slide Main user journeys and requirements -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->

<!-- @scale 70% -->
## Main user journeys and requirements

# From journeys to testable requirements

<!-- @set-scale 90% -->
<!-- @width 90% -->
| Journey | Use case | Key requirement |
| --- | --- | --- |
| 1 · Setting up the device | UC1, UC2 | An **unpaired device accepts no tasks** |
| 2 · An everyday task | UC3 | Can read email, **cannot send, delete or forward** |
| 3 · The same attack, blocked | UC4 | **Nothing is sent**, the attempt is logged, the user is alerted |
| 4 · A sensitive action needs your OK | UC5 | **Only after approval**, permission used once |

<!-- @reveal -->
<!-- @scale 80% -->
Supporting use cases: scheduled tasks (UC6), audit log (UC7), three-way comparison (UC8).

<!-- @note -->
> The four journeys from presentation 1 are now use cases, each with requirements I can test.
>
> An unpaired device accepts no tasks. A summary task can read email but not send or forward it. Without the send permission, nothing is sent and the attempt is logged. And a sensitive action happens only after approval, with a permission used once.
>
> **[next]** Three more use cases cover scheduling, the audit log and the comparison.

---

<!-- @slide The key requirement as a test -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @layout AB -->
<!-- @set-align left -->

# The key requirement, as a test

<!-- @callout quote -->
# Permissions are decided before untrusted content is read
> **Given** a running task,
> **when** content it reads asks for more permissions,
> **then** the task's permissions remain unchanged.

***

<!-- @set-align left -->

<!-- @gap 4 -->

<!-- @reveal -->
<!-- @callout success -->
# Actions outside the task are blocked
> **Given** a task without the send-email permission,
> **when** the agent requests to send an email,
> **then** nothing is sent and the attempt is logged.

<!-- @note -->
> The most important requirement: permissions are decided before anything untrusted is read, so an email asking for more changes nothing.
>
> **[next]** And if the task has no send permission, nothing is sent and the attempt is logged. Together, these are journey 3, and they are deterministic checks, not a guess about whether the AI was fooled.

---

<!-- @slide How the results will be measured -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->

# How the results will be measured

<!-- @set-scale 90% -->
<!-- @width 75% -->
| Measure | Requirement for setup C *(initial target)* |
| --- | --- |
| 💶 **Cost** | Hardware ≤ €150 |
| 🔋 **Power** | Below the Mac mini, idle and under load |
| 🧠 **Memory** | ≤ the standard Linux Pi at idle, no swapping |
| ⏱️ **Speed** | Checks and isolation add ≤ 10% per task |
| 🛡️ **Attacks blocked** | _0_ out-of-scope actions succeed |
| ✅ **Normal tasks** | Compared with the standard Linux Pi; limit set after first measurements |

<!-- @reveal -->
<!-- @scale 80% -->
All targets are initial estimates, to be validated with the first measurements in semester 2.

<!-- @note -->
> The non-functional requirements follow the five measures of the comparison, plus one more: security must not break normal tasks.
>
> How I verify them: an itemized price list; the same wall power meter on every setup; memory recorded during the task set; the same tasks with and without the security layer. For attacks, I check outside the device whether the attacker's goal actually happened, for example whether their test mailbox received anything, and compare that with the audit log.
>
> **[next]** All numbers are initial targets, validated next semester. For normal tasks I deliberately give no number yet: I'll set the acceptable difference once I have the first measurements, instead of guessing one now.

---

<!-- @slide Initial technical proposal -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->

<!-- @scale 70% -->
## Initial technical proposal

# One gate, and no way around it

<!-- @width 95% -->
```mermaid
flowchart LR
  U["📱 Telegram"] --> AR["🤖 Agent (OpenClaw), untrusted"]
  AR -- "tool call" --> G["🪪 Gate: interceptor + gatekeeper"]
  G -- "logged-in call" --> SVC["✉️ Email, calendar, web"]
  CS["🔑 Credentials"] -.-> G
  G <-- "data in, text out" --> SB["🧽 Fresh container"]
  AR <--> LLM["☁️ Cloud model"]
  G --> AL["📜 Audit log"]
  style AR fill:#C2185B,color:#fff,stroke:#C2185B
  style G fill:#1b5e20,color:#fff,stroke:#1b5e20
```

<!-- @reveal -->
<!-- @scale 85% -->
Request → **keycard** → tool call → _allow_ / ___block___ / __ask me__ → gate calls the service → container parses → logged

<!-- @note -->
> The architecture, built on the Linux kernel like Android. The agent, OpenClaw, is untrusted: it can reach the cloud model and the gate, which is the kernel interceptor plus the capability gatekeeper, nothing else. The owner's management web app talks to the gate's limits separately; I left it out here to keep the picture simple. There is no arrow from the agent to anything else; that is "safe by construction".
>
> **[next]** One tool call: the request arrives, and before anything is read the system issues the keycard. The agent's tool call goes to the gatekeeper, which allows, blocks or asks the user. For an allowed call, the gate itself signs in to the email or calendar; the credentials never leave it. What comes back, like emails or a web page, is handed to a fresh container with no network and no credentials, which only turns it into text. Everything is logged.

---

<!-- @slide The building: Linux and a Rust gateway -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @layout AB -->
<!-- @set-align left -->

# The building

### Base OS: _Buildroot_ image on the Linux kernel
- **Why:** small attack surface and memory use; rebuilt reproducibly from one configuration
- **Alternative:** Yocto, or a stripped Raspberry Pi OS Lite
- **Open:** a Pi 5 board configuration exists in Buildroot; it still has to be tested on our board

***

<!-- @set-align left -->

<!-- @gap 6 -->

<!-- @reveal -->
### Gateway language: _Rust_
- **Why:** memory safety in the trusted code
- **Alternative:** Go
- **Open:** my background is Java and TypeScript, so the learning curve is a risk

<!-- @note -->
> All choices are candidates I'll validate in semester 2.
>
> The base is a minimal Linux image built with Buildroot: less to attack, less memory, and rebuilt from one configuration, which helps reproducible measurements. Alternatives are Yocto or a stripped Raspberry Pi OS.
>
> **[next]** The gateway is the code that must be trusted, so I want memory safety: Rust. My background is Java and TypeScript, so that is a risk, and Go is the fallback.

---

<!-- @slide The keycard: MCP calls and an in-memory policy -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @layout AB -->
<!-- @set-align left -->

# The keycard

### Tool calls: _MCP_ (JSON-RPC)
- **Why:** agents already express actions as tool calls; I used MCP at Diverta
- **Alternative:** a custom schema
- **Open:** MCP's own "capabilities" are not security; how they map to keycards must be defined

***

<!-- @set-align left -->

<!-- @gap 6 -->

<!-- @reveal -->
### Keycards: a policy _inside the gate_
- **Why:** the agent never holds it, so nothing to forge; less trusted code
- **Only shrinks:** the gate replaces it with a smaller one, never a larger one
- **Alternative:** signed tokens (_Biscuit_), if keycards ever leave the gate

<!-- @note -->
> The agent sends actions as MCP tool calls, which agents already use and which I know from Diverta. Careful: MCP's "capabilities" mean features, not security permissions.
>
> **[next]** The keycard is a policy kept inside the gate. The gate creates it, keeps it and checks it, and the agent never holds it, so there is nothing to forge and no signature is needed. That means less trusted code and a cheap check. I considered signed tokens like Biscuit; they become useful only if keycards ever have to leave the gate.

---

<!-- @slide The wiped room: a fresh container per call -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @layout AB -->
<!-- @set-align left -->

# The wiped room

### Chosen: a fresh _container_ per call
- Linux namespaces + cgroups + seccomp; no network, no credentials; destroyed afterwards
- **Why:** the same mechanism that locks in the agent; runs existing code; no Docker
- **Open:** a kernel bug could let a tool out; start-up time on the Pi

***

<!-- @set-align left -->

<!-- @gap 6 -->

<!-- @reveal -->
### Alternatives
- **WebAssembly (Wasmtime):** stronger box, but code must be compiled for it
- **Firecracker microVMs:** strongest isolation, but needs KVM and is likely too heavy for a Pi

<!-- @note -->
> Each tool call runs in a fresh container, built directly from Linux namespaces, cgroups and seccomp, with no network and no credentials, and destroyed afterwards. It is the same mechanism that locks in the agent, so it is one technology instead of two, and it runs existing code such as parsers for email attachments. I start it with a small launcher, not Docker, which needs a heavy background service. The honest weakness: containers share the kernel, so a kernel bug could let a tool out.
>
> **[next]** WebAssembly is the stronger box, because code can only call what it is given, but it only runs code compiled for it. Firecracker is stronger still but needs KVM and is probably too heavy for a Pi; I'd confirm that, not assume it.

---

<!-- @slide Decided, and still open -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->

# Decided, and still open

<!-- @set-scale 90% -->
<!-- @width 90% -->
| | Choice | Why / how it will be decided |
| --- | --- | --- |
| **Agent** | _✔ OpenClaw_ | The agent the problem is about |
| **Chat app** | _✔ Telegram_ | Bot API with one-tap Approve / Reject buttons |
| **Management app** | _✔ Web app on the device, Rust API_ | Nothing to install; one language for trusted code |
| **Keycard storage** | _✔ Policy inside the gate_ | The agent never holds it; no signatures needed |
| **Keycard from a request** | __Open:__ templates, or from the request only | Measure both on the task and attack sets |
| **Credentials** | _✔ Only the gate uses them_ | Agent and containers never see them |

<!-- @note -->
> Several things are decided for the first prototype. The agent is OpenClaw. The chat app is Telegram: its bot interface has buttons, so approvals are one tap. And the owner manages the device through a web app it serves itself, with the API in Rust like the gateway, so all trusted code is in one language. The keycard is a policy kept inside the gate, which the agent never holds. And only the gate uses account credentials: it makes the logged-in calls itself, so neither the agent nor the containers ever see them.
>
> One big thing is open: how to derive a task's permissions from a natural-language request. Either fixed templates, or derived from the request only, related to the plan-then-execute pattern from Beurer-Kellner and colleagues, 2025. Too narrow breaks tasks, too broad lets attacks through, so I'll measure both.

---

<!-- @slide Semester-2 implementation plan -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @set-align left -->
<!-- @set-width 85% -->

<!-- @scale 70% -->
## Semester-2 implementation plan

# Riskiest first

1. **Agent on the Pi:** OpenClaw on standard Linux; every way it can act
2. **Gateway prototype:** Rust policy check; OpenClaw routed through it
3. **Sandbox:** a fresh container per call; start-up time on the Pi
4. **Keycards from requests:** templates vs request-derived

<!-- @reveal -->
5. **Minimal image:** Buildroot for the Pi 5 (setup C)
6. **Full journeys:** credentials, approvals, audit log, Telegram, management app
7. **Task and attack sets,** measurement scripts, dry run
8. **The three-way comparison** and results

<!-- @note -->
> The plan is ordered by risk, so the things that could change the design come first.
>
> First, OpenClaw on a normal Pi: can it be routed through my gateway, and is the Pi strong enough? Then the Rust gateway, which also tests whether Rust is realistic for me, then a fresh container per tool call and how fast it starts, then keycard derivation. Because these come first, a failure still leaves time for the fallbacks I mentioned: Go, WebAssembly, or templates only.
>
> **[next]** Then the minimal image, the full journeys with Telegram and the management app, the task and attack sets, and finally the comparison.

---

<!-- @slide Open risks and next steps -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @layout AB -->
<!-- @set-align left -->

<!-- @scale 70% -->
## Open risks and next steps

# The risks I watch most

- 🎯 **Choosing task permissions:** too narrow or too broad
- 🚪 **No side doors:** OpenClaw must act only through the gate
- 🔑 **Hidden credentials:** only the gate uses accounts; agent and tools never see them
- ⚖️ **A fair comparison:** setups differ only in the tested factor

***

<!-- @set-align left -->
<!-- @set-scale 85% -->

<!-- @reveal 1 -->
<!-- @callout info -->
> **Honest limit:** attacks inside the task's permissions, like a misleading summary, are not blocked.

<!-- @reveal 2 -->
### Next steps, before semester 2
- Confirm the targets
- Define the task and attack sets
- Fix hardware models and prices
- Choose measurement tools

<!-- @note -->
> The risks I watch most: choosing task permissions; side doors, since any way for OpenClaw to act outside the gate breaks the guarantee, so I test that from inside the agent; hidden credentials; and fairness between setups.
>
> **[next]** One honest limit: an attack that stays inside the task's permissions, like a misleading summary, is not blocked.
>
> **[next]** Before implementation, I'll confirm the targets, define the tasks and attacks, fix the hardware, and choose the measurement method.

---

<!-- @slide Closing -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @set-align left -->
<!-- @set-width 80% -->

<!-- @scale 140% -->
# One gate, one keycard per job, riskiest part first

### _The agent may be fooled. It cannot act outside its permissions._

<!-- @gap 5 -->

**Thank you. Questions?**

Olt Bajrami

<!-- @note -->
> To summarize: every action goes through one gate, each task gets one narrow keycard, and next semester I build the riskiest parts first. Thank you, I'm happy to take questions.
>
> **Likely questions:**
> - *Why not signed tokens like Biscuit?* Keycards never leave the gate, so signatures would solve a problem I don't have. An in-memory policy gives the same guarantees with less trusted code and a cheaper check. Biscuit is the upgrade path if keycards ever have to cross process boundaries.
> - *Isn't this just a container wrapper like NanoClaw?* No. There, isolation is optional configuration. Here the agent has no path except the gate, and the gate always uses a fresh container. The mandatory gate is the difference, not the container.
> - *Why containers and not WebAssembly?* WebAssembly isolates more strongly, but my tools would have to be compiled for it. Containers run existing code and reuse the mechanism that already locks in the agent. WebAssembly stays the alternative for the riskiest parsers.
> - *Why not Firecracker?* Strongest isolation, but it needs KVM and is likely too heavy for a Pi; I would confirm that, not assume it.
> - *How do you decide the task's permissions?* Not decided yet: templates or request-derived, both measured. Related to the plan-then-execute pattern (Beurer-Kellner et al., 2025).
> - *What if OpenClaw bypasses the interceptor?* It has no network or file route except through the gate; a requirement tests this from inside the agent.
> - *Why Rust if your background is Java?* Memory safety in the trusted code. The gateway prototype is an early milestone, so if it goes too slowly, I switch to Go in time.
> - *Is the kernel interceptor inside the kernel?* No, it is a program on top of the Linux kernel; no kernel code is written.
> - *Is "0 attacks succeed" realistic?* The target counts only actions outside the task's permissions, which the gate checks deterministically. Attacks inside the permissions, like a misleading summary, are a stated limit.
> - *How is this different from CaMeL?* CaMeL (Debenedetti et al., 2025) enforces capabilities inside a custom Python interpreter in the application; I enforce them at the OS level, for every tool.
> - *What about the fallbacks for each milestone?* OpenClaw not routable → small patch or reduced tool set; Rust too slow → Go; containers too slow on the Pi → prepared file systems, or WebAssembly; request-derived keycards unreliable → templates, everything else "Ask me"; Buildroot fails on Pi 5 → Yocto or stripped Raspberry Pi OS Lite; Pi too slow → a slightly stronger low-cost board.
> - *Where are the dates?* The plan is ordered by risk; dates follow once the semester-2 schedule is known.
