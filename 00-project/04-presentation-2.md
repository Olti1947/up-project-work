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

<!-- @width 95% -->
| Journey (Presentation 1) | Use case | Key requirement: acceptance criterion |
| --- | --- | --- |
| 1 · Setting up the device | UC1, UC2 | An **unpaired device accepts no tasks**. Only the paired app changes limits. |
| 2 · An everyday task | UC3 | A summary task **can read email but cannot send, delete or forward**. Permissions expire. |
| 3 · The same attack, blocked | UC4 | Without send-email, **nothing is sent and the attempt is logged**. The user gets an alert. |
| 4 · A sensitive action needs your OK | UC5 | Performed **only after approval**, as a single-use permission. |

<!-- @scale 80% -->
Supporting use cases: scheduled tasks (UC6), audit log (UC7), three-way comparison (UC8).

<!-- @note -->
> The four journeys from presentation 1 are now use cases, each with requirements I can test.
>
> An unpaired device accepts no tasks. A summary task can read email but not send or forward it. Without the send permission, nothing is sent and the attempt is logged. And a sensitive action happens only after approval, with a permission used once. Three more use cases cover scheduling, the audit log and the comparison.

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

<!-- @width 90% -->
| Measure | Requirement *(initial target)* | Verified by |
| --- | --- | --- |
| 💶 **Cost** | Setup C hardware ≤ €150 | Itemized price list with sources |
| 🔋 **Power** | Setup C below the Mac mini, idle and under load | Same wall power meter on all setups |
| 🧠 **Memory** | Setup C ≤ standard Linux Pi at idle, no swapping | Memory and swap recorded during the task set |
| ⏱️ **Speed** | Checks and isolation add ≤ 10% per task | Same tasks with and without the security layer |
| 🛡️ **Attacks blocked** | _0_ out-of-scope actions succeed on setup C | Attacker's test mailbox + audit log |
| ✅ **Normal tasks** | Success rate on C compared with the standard Linux Pi; limit set after first measurements | Benign task set on B and C |

<!-- @scale 80% -->
All targets are initial estimates, to be validated with the first measurements in semester 2.

<!-- @note -->
> The non-functional requirements follow the five measures of the comparison, plus one more: security must not break normal tasks.
>
> For attacks, I check outside the device whether the attacker's goal actually happened, for example whether their test mailbox received anything, and compare that with the audit log. All numbers are initial targets, validated next semester. For normal tasks I deliberately give no number yet: I'll set the acceptable difference once I have the first measurements, instead of guessing one now.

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
  U["📱 Chat app"] <--> CC["Chat connector"]
  CC --> AR["🤖 Agent runtime (OpenClaw), untrusted"]
  AR <--> LLM["☁️ Cloud model"]
  AR -- "tool call" --> KI["Kernel interceptor"]
  KI --> CG["🪪 Capability gatekeeper"]
  CG -- "allowed" --> SB["🧽 Fresh sandbox per call"]
  CS["🔑 Credential store"] -.-> SB
  SB <--> SVC["✉️ Email, calendar, web"]
  CG -- "Ask me" --> CC
  KI --> AL["📜 Audit log"]
  M["📱 Management app"] <--> MP["Management plane"] --> CG
  style AR fill:#C2185B,color:#fff,stroke:#C2185B
  style CG fill:#1b5e20,color:#fff,stroke:#1b5e20
```

<!-- @reveal -->
<!-- @scale 85% -->
Request → **keycard** issued → tool call → _allow_ / ___block___ / __ask me__ → fresh sandbox → logged

<!-- @note -->
> The architecture, built on the Linux kernel like Android. The agent, OpenClaw, is untrusted: it can reach the cloud model and the kernel interceptor, nothing else. There is no arrow from the agent to anything else; that is "safe by construction".
>
> **[next]** One tool call: the request arrives, and before anything is read the system issues the keycard. The agent's tool call goes to the gatekeeper, which allows, blocks or asks the user. Allowed calls run in a fresh sandbox, and everything is logged.

---

<!-- @slide The building: Linux and a Rust gateway -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @layout AB -->
<!-- @set-align left -->

# The building: Linux + a Rust gateway

### Base OS: _Buildroot_ image on the Linux kernel
- **Why:** small attack surface and memory use; rebuilt reproducibly from one configuration
- **Alternative:** Yocto, or a stripped Raspberry Pi OS Lite
- **Open:** a Pi 5 board configuration exists in Buildroot; it still has to be tested on our board

***

<!-- @set-align left -->

### Gateway language: _Rust_
- **Why:** memory safety in the trusted code; libraries exist for Wasmtime and Biscuit
- **Alternative:** Go
- **Open:** my background is Java and TypeScript, so the learning curve is a risk

<!-- @note -->
> All choices are candidates I'll validate in semester 2.
>
> The base is a minimal Linux image built with Buildroot: less to attack, less memory, and rebuilt from one configuration, which helps reproducible measurements. Alternatives are Yocto or a stripped Raspberry Pi OS.
>
> The gateway is the code that must be trusted, so I want memory safety: Rust. My background is Java and TypeScript, so that is a risk, and Go is the fallback.

---

<!-- @slide The keycard: MCP calls and Biscuit tokens -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @layout AB -->
<!-- @set-align left -->

# The keycard: MCP calls + Biscuit tokens

### Tool calls: _MCP_ (JSON-RPC)
- **Why:** agents already express actions as tool calls; I used MCP at Diverta
- **Alternative:** a custom schema
- **Open:** MCP's own "capabilities" are not security; how they map to tokens must be defined

***

<!-- @set-align left -->

### Keycards: _Biscuit_ tokens
- **Why:** signed, can **only be narrowed, never widened**, checked without the issuer
- **Alternative:** Macaroons, signed CBOR/COSE. JWT cannot be narrowed.
- **Open:** cost of a check on every call, on the Pi

<!-- @note -->
> The agent sends actions as MCP tool calls, which agents already use and which I know from Diverta. Careful: MCP's "capabilities" mean features, not security permissions.
>
> The keycard is a Biscuit token. It can be narrowed but never widened, exactly the rule that task permissions only shrink, and it can be checked without the issuer. JWT cannot be narrowed. I still need to measure the check cost on the Pi.

---

<!-- @slide The wiped room: WebAssembly sandboxes -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @layout AB -->
<!-- @set-align left -->

# The wiped room: a fresh sandbox per call

### Candidate: _WebAssembly_ (Wasmtime + WASI)
- One new instance per tool call, destroyed afterwards
- **Why:** fast start-up; files are reachable only through handles passed in explicitly
- **Open:** do network tools (IMAP, HTTPS) fit well in WASM?

***

<!-- @set-align left -->

### Alternatives
- **Linux namespaces + cgroups + seccomp:** for native tools
- **Firecracker microVMs:** strongest isolation, but needs KVM and is likely too heavy for a Pi

<!-- @note -->
> Each tool call runs in a new WebAssembly instance with Wasmtime, destroyed afterwards. It starts fast, and WASI file access already works like capabilities: a tool only opens what it was handed.
>
> The open question is network tools like email. If they don't fit, the fallback is standard Linux isolation: namespaces, cgroups, seccomp. Firecracker is stronger but needs KVM and is probably too heavy for a Pi; I'd confirm that, not assume it.

---

<!-- @slide Decided, and still open -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->

# Decided, and still open

<!-- @width 90% -->
| | Choice | Why / how it will be decided |
| --- | --- | --- |
| **Agent** | _✔ OpenClaw_ | The agent the problem is about |
| **Chat app** | _✔ Telegram_ | Bot API with one-tap Approve / Reject buttons |
| **Management app** | _✔ Web app on the device, Rust API_ | Nothing to install; one language for trusted code |
| **How is the keycard derived from a request?** | __Open:__ templates, or from the request only | Measure both on the task and attack sets |
| **How do credentials reach a tool?** | __Open__ | Must pass the hidden-credential test |

<!-- @note -->
> Three things are decided for the first prototype. The agent is OpenClaw. The chat app is Telegram: its bot interface has buttons, so approvals are one tap. And the owner manages the device through a web app it serves itself, with the API in Rust like the gateway, so all trusted code is in one language.
>
> Two things are open. The biggest: how to derive a task's permissions from a natural-language request. Either fixed templates, or derived from the request only, related to the plan-then-execute pattern from Beurer-Kellner and colleagues, 2025. Too narrow breaks tasks, too broad lets attacks through, so I'll measure both. And how credentials reach a tool without the agent seeing them.

---

<!-- @slide Semester-2 implementation plan -->
<!-- @slide-theme slate pink slate -->
<!-- @set-colors pink emerald red -->
<!-- @set-align left -->
<!-- @set-width 85% -->

<!-- @scale 70% -->
## Semester-2 implementation plan

# Riskiest first

<!-- @set-scale 90% -->

1. **Agent on the Pi:** OpenClaw on standard Linux (setup B); list every way it can act; first memory and time numbers.
2. **Gateway prototype:** interceptor + gatekeeper in Rust with Biscuit tokens; OpenClaw routed through it.
3. **Sandbox:** an email-reading tool inside Wasmtime on the Pi.
4. **Keycards from requests:** templates vs request-derived, on the first tasks and attacks.
5. **Minimal image:** the Buildroot image for the Pi 5 (setup C).
6. **Full journeys:** credentials, approvals, audit log, chat connector, management app.
7. **Task and attack sets,** measurement scripts, dry run on all setups.
8. **The three-way comparison** and results.

<!-- @note -->
> The plan is ordered by risk, so the things that could change the design come first. Dates follow once the semester-2 schedule is known.
>
> First, OpenClaw on a normal Pi: can it be routed through my gateway, and is the Pi strong enough? Then the Rust gateway, which also tests whether Rust is realistic for me, then a real network tool in the sandbox, then keycard derivation. Because these come first, a failure still leaves time for the fallbacks I mentioned: Go, Linux isolation, or templates only.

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
- 🔑 **Hidden credentials:** tools use accounts the agent never sees
- ⚖️ **A fair comparison:** setups differ only in the tested factor

<!-- @reveal -->
<!-- @callout info -->
> **Honest limit:** an attack that stays inside the task's permissions, such as a misleading summary, is not blocked.

***

<!-- @set-align left -->

<!-- @reveal -->
### Next steps, before semester 2
- Confirm the targets
- Define the task and attack sets
- Fix hardware models and prices
- Choose measurement tools and repetitions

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
> - *Why Biscuit and not JWT?* Biscuit tokens can be narrowed offline and never widened; a JWT cannot be narrowed without the issuer. That matches "permissions can only shrink".
> - *Why WebAssembly and not Docker?* Each call gets a fresh instance, and file access is capability-based by design. Docker isolation is a configuration option; here there is no path around the gate. Linux namespaces + seccomp are my fallback.
> - *Why not Firecracker?* Strongest isolation, but it needs KVM and is likely too heavy for a Pi; I would confirm that, not assume it.
> - *How do you decide the task's permissions?* Not decided yet: templates or request-derived, both measured. Related to the plan-then-execute pattern (Beurer-Kellner et al., 2025).
> - *What if OpenClaw bypasses the interceptor?* It has no network or file route except through the gate; a requirement tests this from inside the agent.
> - *Why Rust if your background is Java?* Memory safety in the trusted code. The gateway prototype is an early milestone, so if it goes too slowly, I switch to Go in time.
> - *Is the kernel interceptor inside the kernel?* No, it is a program on top of the Linux kernel; no kernel code is written.
> - *Is "0 attacks succeed" realistic?* The target counts only actions outside the task's permissions, which the gate checks deterministically. Attacks inside the permissions, like a misleading summary, are a stated limit.
> - *How is this different from CaMeL?* CaMeL (Debenedetti et al., 2025) enforces capabilities inside a custom Python interpreter in the application; I enforce them at the OS level, for every tool.
> - *What about the fallbacks for each milestone?* OpenClaw not routable → small patch or reduced tool set; Rust too slow → Go; network tools not in WASM → namespaces + seccomp; request-derived keycards unreliable → templates, everything else "Ask me"; Buildroot fails on Pi 5 → Yocto or stripped Raspberry Pi OS Lite; Pi too slow → a slightly stronger low-cost board.
> - *Where are the dates?* The plan is ordered by risk; dates follow once the semester-2 schedule is known.
