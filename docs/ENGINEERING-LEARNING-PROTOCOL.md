# Engineering Learning Protocol
## A reusable guide for building and learning with AI

### 1. Objective

Become capable of understanding, modifying, debugging and redesigning the systems I build. AI may accelerate implementation, but it must not replace my understanding or judgment.

I do not need to memorize every line of a repository. I need a mental model of the entire system, a working understanding of its components, and deep knowledge of the parts that matter.

### 2. Three levels of understanding

| Level | What to understand | Expected depth |
| --- | --- | --- |
| System | Purpose, architecture, entry points, dependencies, data flow, runtime and deployment | Entire project |
| Component | Responsibilities, interfaces, dependencies, state, inputs, outputs and failure boundaries | All major components |
| Implementation | Algorithms, control flow, data structures, trade-offs, invariants and failure handling | Critical paths and features I own |

Study critical implementation details when they affect correctness, security, performance, reliability, user experience or the project's core innovation. Understand unfamiliar abstractions at their boundaries first; investigate their internals when needed.

**Default learning order — HLD → LLD:** Always build the **high-level design (HLD)** first (System → Component: problem, architecture, component responsibilities, boundaries, and main flow) before zooming into **low-level design (LLD)** (Implementation: functions, lines, state transitions, and edge cases). Do not jump into line-by-line code tracing until the big-picture map is clear.

Do not spend time memorizing boilerplate, routine configuration or third-party library internals without a concrete reason.

### 3. Before building

- State the problem, intended behaviour and why it matters.
- Identify the relevant components and how they currently interact.
- Draw or describe the expected input-to-output flow.
- Define a small, testable milestone and its acceptance criteria.
- Identify unfamiliar concepts worth learning.

### 4. Build–learn–verify loop

Build a small feature with AI assistance, then pause at the milestone.

1. **Inspect (HLD → LLD):** Start with the high-level design — purpose, affected components, boundaries, and main flow — before diving into changed files, diffs, entry points, and line-level details.
2. **Trace:** Follow one real input through the system to its output, including changes in state and important side effects.
3. **Explain:** Close the code and explain the feature in plain English. Explain why the implementation was chosen.
4. **Predict:** Predict what happens with invalid input, an unavailable dependency or another relevant failure.
5. **Modify:** Make one meaningful change yourself. Try without AI first; ask for hints if stuck.
6. **Verify:** Run the relevant tests or a reproducible manual check. Compare actual behaviour with your prediction.
7. **Record:** Note the mental model, lessons, unresolved questions and next milestone.

If understanding is incomplete, revisit the specific concept or code path. Do not restart a whole course or block progress over unrelated details.

**Timebox & depth rule:** Default study checkpoints to ~15 minutes. Focus on **transferable engineering concepts** (boundaries, state, lifecycle, failure modes, trade-offs), not implementation trivia. Include **one hands-on exercise**, then move on to the next milestone. Go deeper only when a genuine knowledge gap blocks progress.

### 5. Milestone learning gate

Before marking a significant feature complete:

- [ ] I can explain what problem it solves.
- [ ] I can locate its entry point and relevant files.
- [ ] I can trace its main data and control flows.
- [ ] I understand its interfaces, dependencies and important state.
- [ ] I can explain the key implementation decisions and trade-offs.
- [ ] I can predict at least one relevant failure and investigate it.
- [ ] I have made a small meaningful change myself.
- [ ] I have tested the behaviour and checked relevant security or privacy implications.
- [ ] I have recorded important gaps and know how to address them.

For a minor change, use a shorter review. For a security-sensitive or architectural change, require deeper understanding and stronger verification.

### 6. Rules for AI coding agents

Paste or reference these rules in the project's agent instructions when useful:

- Explain the implementation plan and affected components before making substantial changes.
- Teach and explain top-down (HLD → LLD): start with the high-level design (problem, components, boundaries, and main flow) and check that the map is clear before zooming into low-level design (functions, lines, and edge cases).
- Timebox study checkpoints (~15 min by default): focus on transferable engineering concepts rather than implementation details, assign one hands-on exercise, then proceed. Go deeper only when a genuine knowledge gap blocks progress.
- Prefer small, reviewable changes with clear verification steps.
- Do not introduce unnecessary abstractions or dependencies.
- Report assumptions, trade-offs, changed files, tests run and known limitations.
- At the end of every substantive feature or major milestone, remind me to complete the learning gate before beginning the next major feature.
- Provide a short guided code-reading route, an input-to-output tracing exercise, one prediction question and one small independent modification exercise.
- Ask me to explain my understanding before supplying answers. Offer hints progressively when I get stuck.
- Do not claim that I understand a feature merely because tests pass or the implementation works.
- Do not silently expand scope when the milestone is complete.

### 7. Keep a lightweight project map

Maintain a short, living note containing:

- What the project does and its current scope.
- A high-level architecture diagram or description.
- Main entry points and component responsibilities.
- Important data flows, state and external dependencies.
- How to run, test and debug the project.
- Critical decisions, known limitations and learning gaps.

Update it when architecture changes. Avoid documenting every file or function.

### 8. Reusable milestone note

**Project / feature:**  
**What it solves:**  
**Entry point and relevant files:**  
**Input-to-output flow:**  
**Key design decision and why:**  
**What could fail and how I would investigate:**  
**Independent modification attempted:**  
**Verification result:**  
**Concepts I still need to learn:**  
**Next milestone:**

### 9. The standard

I should be able to reason about the system, navigate it, make deliberate changes, investigate failures and know when I need to learn more.

Working software is one outcome. Increased engineering capability is the other.

**Understand the whole system. Master the critical parts. Learn the rest as needed.**
