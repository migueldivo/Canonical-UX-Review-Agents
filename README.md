# Canonical UX Review Agents

The Canonical UX Review Agents provide a structured first-pass review of design work before it reaches a senior designer or formal design critique. Think of the system as a code-review bot for design: it reads a Figma design, applies one or more established UX frameworks, and produces evidence-based Markdown reports with prioritised findings and recommended next steps.

The system supports both low-fidelity wireframes and high-fidelity mockups. It is intended to help designers identify issues earlier, strengthen the rationale behind their work, and arrive at human review with clearer decisions and fewer avoidable problems.

> The agents support the design process; they do not replace design judgement, user research, accessibility testing, or a formal review with a designer.

## What is in this folder?

This folder contains one user-facing orchestrator and five specialist reviewers.

| File | Agent | Responsibility |
|------|-------|----------------|
| [`ux-review-orchestrator.agent.md`](ux-review-orchestrator.agent.md) | **UX Review** | Collects context, lets you choose reviews, dispatches specialists, reconciles their findings, and writes the reports. **Run this agent.** |
| [`uac-reviewer.agent.md`](uac-reviewer.agent.md) | UAC Reviewer | Checks the design against supplied User Acceptance Criteria (UACs). |
| [`crisp-reviewer.agent.md`](crisp-reviewer.agent.md) | CRISP Reviewer | Reviews the work against Crafted, Responsive, Impactful, Systemic, and Principled. |
| [`enterprise-pillar-reviewer.agent.md`](enterprise-pillar-reviewer.agent.md) | Enterprise Pillar Reviewer | Examines enterprise readiness, including security, scale, IAM, auditability, reliability, and support. |
| [`early-stage-reviewer.agent.md`](early-stage-reviewer.agent.md) | Early-Stage Design Reviewer | Reviews low-fidelity structure, hierarchy, grouping, and flow using the Laws of UX. |
| [`high-fidelity-reviewer.agent.md`](high-fidelity-reviewer.agent.md) | High-Fidelity Reviewer | Reviews mocked-up screens using HCI criteria and Nielsen's usability heuristics. |

The specialist agents are not intended to be started directly. The **UX Review** orchestrator gives each specialist the same design and product context, then validates and combines their output.

The repository also includes a `heuristics and frameworks/` folder containing reference documentation for each framework and heuristic that the agents were built from. These files explain the exact criteria, principles, and definitions used by each specialist reviewer. You can refer to these documents to understand the foundations and methodology behind the review process.


## Purpose

The agents are designed to:

- catch usability, structural, acceptance-criteria, and enterprise-readiness issues early;
- give designers specific feedback they can act on independently;
- make review feedback traceable to visible Figma content;
- apply shared frameworks consistently across design work;
- separate demonstrated design problems from missing or unassessable evidence;
- prepare work for a senior design review or design critique.

Every finding is tied to a human-readable Figma locator, such as `Search flow > Empty results > "Clear search" button`, and mapped to the relevant framework. Findings are severity-rated only when the reviewed design provides evidence of a defect. Missing states and behaviour that cannot be judged from static frames are recorded as open questions or coverage gaps instead.

## Available reviews

| Review | Use it to answer | Best used when |
|--------|------------------|----------------|
| **UAC compliance** | Does the design satisfy each acceptance criterion? | UACs are available from Jira or supplied manually. Works at any fidelity. |
| **CRISP** | Is the work crafted, responsive, impactful, systemic, and principled? | You want a broad quality and design-rationale assessment at any fidelity. |
| **Enterprise Pillars** | Does the design support enterprise trust and operational readiness? | The workflow involves permissions, security, scale, compliance, audit, integrations, reliability, support, or cost. |
| **Early-stage / wireframe** | Is the layout and flow supported by how people perceive, decide, remember, and act? | Reviewing wireframes, initial concepts, information architecture, or an early flow. |
| **High-fidelity** | What concrete usability issues appear in the mocked-up interface? | Reviewing detailed screens, states, copy, controls, hierarchy, and interaction cues. |
| **Full UX review** | What is the combined assessment across the core and fidelity-appropriate frameworks? | The design is ready for a broad pass before senior review or critique. |

A full review runs four specialists:

- **Low fidelity:** UAC + CRISP + Enterprise Pillars + Early-Stage
- **High fidelity:** UAC + CRISP + Enterprise Pillars + High-Fidelity

The combined report also includes a UX+1 synthesis covering context, principles, and inclusivity.

## When to use it

Use the UX Review agent:

- before presenting work in a design critique;
- before requesting review from a senior designer;
- after a meaningful iteration, when the flow is coherent enough to assess;
- when checking whether designs reflect Jira acceptance criteria;
- when moving from wireframes to high fidelity;
- when reviewing an enterprise workflow with operational or trust implications;
- when you want an independent, repeatable first pass across a whole Figma section or page.

Avoid treating it as final approval. The agents cannot replace user testing, research synthesis, an accessibility audit, technical validation, or product and design sign-off. Static Figma frames also cannot prove runtime behaviour such as keyboard navigation, focus order, loading timing, screen-reader output, backend permissions, or error recovery that is not shown.

## Prerequisites

Before running a review, configure these MCP integrations in VS Code:

- **Figma MCP** is required for every review. It reads frames, sections, pages, layers, visible copy, components, properties, layout information, and available variables or tokens.
- **Jira MCP** is optional. It retrieves the problem statement, target users, constraints, and UACs when a Jira URL is supplied.

You will also need:

- a Figma **design-view** URL for a frame, selection, section, or page;
- the fidelity of the work: low fidelity or high fidelity;
- enough problem context to explain the user, task, and intended outcome;
- UACs if you want a UAC review.

Well-named Figma sections, frames, and layers improve evidence locators and review quality. If a canvas is non-linear, state the intended traversal order.

## How to set it up in VS Code

### 1. Download the repository

Download the repository from its repository page and extract the ZIP, or clone it with Git:

```bash
git clone <repository-url>
cd Canonical-UX-Review-Agent
```

Run the remaining commands from the repository root, where the `Canonical-UX-Review-Agent/` folder is located.

### 2. Install all six agents

VS Code discovers user-level custom agents from its user prompts folder. On Linux, create that folder if necessary and copy every agent definition into it:

```bash
mkdir -p ~/.config/Code/User/prompts
cp *.agent.md ~/.config/Code/User/prompts/
```
MacOS
```bash
mkdir -p ~/Library/Application\ Support/Code/User/prompts
cp *.agent.md ~/Library/Application\ Support/Code/User/prompts/
```

Windows
```bash
New-Item -ItemType Directory -Force "$env:APPDATA\Code\User\prompts"
Copy-Item *.agent.md "$env:APPDATA\Code\User\prompts"
```

If you use a VS Code variant or a different operating system, open the VS Code user prompts folder for that installation and place the six `.agent.md` files there. The exact user-data path can differ between VS Code, VS Code Insiders, and other distributions.

### 3. Configure the integrations

Configure and authenticate the **Figma MCP** in VS Code. Configure the **Jira MCP** as well if you want the agent to retrieve ticket context and UACs automatically. See [Prerequisites](#prerequisites) for what each integration provides.

### 4. Reload and verify the installation

1. Reload the VS Code window after the initial installation so the new agents are discovered.
2. Open VS Code Chat.
3. Open the agent picker.
4. Confirm that **UX Review** appears in the list.

The five specialist reviewers may also appear, but they are subagents and should not be selected directly. Start reviews through **UX Review**.

To update an existing installation after pulling repository changes, run the copy command again. Changes to agents that VS Code has already discovered normally take effect immediately; reload the window if the picker does not reflect the update.

## How to use it

1. In the VS Code Chat agent picker, select **UX Review**.
2. Ask for a review and provide any context you already have.
3. Select one or more review types, or choose a full review.
4. Provide a Jira ticket URL, or answer the agent's questions about the problem, target user, UACs, research, decisions, and constraints.
5. Provide the Figma design-view URL and confirm whether the work is low or high fidelity.
6. Confirm how to proceed if an MCP integration is unavailable. A limited review may still be possible, but its confidence will be lower.
7. Read the short result in chat, then open the generated reports in `design-reviews/` for the full evidence and recommendations.

### Example prompts

```text
<Jira ticket URL>
<Figma design-view URL>
```

```text
Run a full UX review of this high-fidelity flow.
Jira: <ticket URL>
Figma page: <design-view URL>
```

```text
Review these low-fidelity wireframes using CRISP and the early-stage review.
There is no Jira ticket. The target user is an administrator configuring access for a new team.
Figma section: <design-view URL>
```

```text
Run only a UAC compliance review.
Figma frame: <design-view URL>
The acceptance criteria are:
1. <criterion>
2. <criterion>
```

```text
Run the Enterprise Pillars and high-fidelity reviews.
Focus on permissions, auditability, and recovery from destructive actions.
Jira: <ticket URL>
Figma page: <design-view URL>
```

## How it works

```text
Designer
  -> UX Review orchestrator
       -> collects review scope, product context, UACs, and fidelity
       -> checks Figma and Jira access
       -> dispatches the selected specialist agents
       -> de-duplicates findings and resolves conflicts
       -> validates severity, verdicts, evidence, and report structure
       -> writes Markdown reports to design-reviews/
```

The agents inspect Figma node data rather than using screenshots as their primary source. This allows them to traverse nested sections and whole pages while retaining layer names, visible text, component information, and layout context.

## What the reports contain

Each specialist report includes:

- an overall verdict;
- a concise summary and specific strengths;
- the framework-specific assessment;
- findings grouped by severity;
- human-readable Figma evidence locators;
- prioritised next steps;
- an inventory of the evidence reviewed;
- a confidence score with an explanation;
- a first-pass review disclaimer.

The verdict describes the **observed design quality**. Confidence describes the **reliability of the review evidence**. These are intentionally separate.

| Verdict | Rule |
|---------|------|
| **Strong Pass** | No CRITICAL or HIGH findings |
| **Pass** | No CRITICAL findings and 1-2 HIGH findings |
| **Needs Work** | 1 CRITICAL finding or 3+ HIGH findings |
| **Fail** | 2+ CRITICAL findings |

Confidence is capped at 90% because this is an automated first-pass review. It decreases when context is incomplete, Figma coverage is limited, the design's intent is ambiguous, or important behaviour cannot be assessed from static frames.

## Output locations

- **One review:** one report directly inside `design-reviews/`
- **Several reviews:** specialist reports and a combined summary inside `design-reviews/multi-review-<design>-<date>/`
- **Full review:** four specialist reports and a combined UX+1 summary inside `design-reviews/full-review-<design>-<date>/`

Existing reports are never overwritten. Repeated runs for the same design and date receive a shared `-run-N` suffix.

## Maintaining the agents

Treat the `.agent.md` files in this folder as the editable source of truth. Keep the orchestrator and all five specialists together because the orchestrator references the specialists by agent name.

After editing the agents, copy them to the VS Code user prompts folder:

```bash
cp design-reviewer-agents/*.agent.md ~/.config/Code/User/prompts/
```

Edits to already-discovered agents take effect without reloading VS Code. A reload may be needed the first time the agents are added.
