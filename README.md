# Canonical UX Review Agents

The Canonical UX Review Agents provide a structured first-pass review of design work before it reaches a senior designer or formal design critique. Think of the system as a code-review bot for design: it reads a Figma design, applies one or more established UX frameworks, and produces evidence-based Markdown reports with prioritised findings and recommended next steps.

The system supports both low-fidelity wireframes and high-fidelity mockups. It is intended to help designers identify issues earlier, strengthen the rationale behind their work, and arrive at human review with clearer decisions and fewer avoidable problems.

> The agents support the design process; they do not replace design judgement, user research, accessibility testing, or a formal review with a designer.

## Quick start

The agents ship as a **GitHub Copilot plugin** that bundles all six agents plus the Figma and Atlassian (Jira) MCP servers. You need VS Code with GitHub Copilot, signed in to GitHub.

**1. Install the plugin.** Click **[Install in VS Code](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall&source=migueldivo%2FCanonical-UX-Review-Agents&plugin=canonical-ux-review&harness=copilot)** and confirm the prompts, or type these two lines (one at a time) into VS Code Copilot Chat:

```text
/plugin marketplace add migueldivo/Canonical-UX-Review-Agents
/plugin install canonical-ux-review@canonical-ux-review-agents
```

**2. Let Copilot finish the setup.** Open a new Copilot Chat and paste this prompt. Copilot checks the install, signs you in to Figma and Jira, cleans up old copies, and tells you anything you still need to do:

```text
Set up the Canonical UX Review agents in VS Code for me. I'm a designer, so explain anything I need to do in plain language, one step at a time, and ask before changing or deleting anything. Setup details: https://github.com/migueldivo/Canonical-UX-Review-Agents#readme

1. Plugin: check that the "canonical-ux-review" plugin is installed and the "UX Review" agent is available. If not, install plugin "canonical-ux-review@canonical-ux-review-agents" from the marketplace "migueldivo/Canonical-UX-Review-Agents". If you can't install it yourself, tell me exactly what to type or click, then wait for me.
2. Old copies: look for older manually copied versions of these files: ux-review-orchestrator.agent.md, uac-reviewer.agent.md, crisp-reviewer.agent.md, enterprise-pillar-reviewer.agent.md, early-stage-reviewer.agent.md, high-fidelity-reviewer.agent.md. Check ~/.copilot/agents/ and the VS Code user prompts folder for my OS (Linux: ~/.config/Code/User/prompts, macOS: ~/Library/Application Support/Code/User/prompts, Windows: %APPDATA%\Code\User\prompts, plus the "Code - Insiders" equivalents). If you find any, offer to delete them so they don't override the plugin.
3. Figma (required): confirm the plugin's "figma" MCP server is running and signed in by calling its whoami tool. If I need to sign in or allow access, tell me what to click and wait.
4. Jira (optional): ask whether I want Jira tickets read automatically. If yes, confirm the plugin's "atlassian" MCP server is signed in by fetching my Atlassian user info. If I need to sign in, tell me what to click and wait.
5. Duplicates: if I also have other Figma or Atlassian/Jira MCP servers configured under different names, list them and ask whether I want to keep them.
6. Workspace: reviews are saved to a design-reviews/ folder inside the folder open in VS Code. If no folder is open, suggest I create one (for example "UX Reviews" in my home folder) and open it with File > Open Folder.
7. Finish with a short checklist of what is ready and what still needs action, then explain how to start my first review with the "UX Review" agent.
```

**3. Run a review.** Pick **UX Review** in the Chat agent picker and paste your Figma link (and Jira link, if you have one). See [How to use it](#how-to-use-it).

## What is in this repository?

This repository is a Copilot plugin with one user-facing orchestrator and five specialist reviewers.

| File | Agent | Responsibility |
|------|-------|----------------|
| [`agents/ux-review-orchestrator.agent.md`](agents/ux-review-orchestrator.agent.md) | **UX Review** | Collects context, lets you choose reviews, dispatches specialists, reconciles their findings, and writes the reports. **Run this agent.** |
| [`agents/uac-reviewer.agent.md`](agents/uac-reviewer.agent.md) | UAC Reviewer | Checks the design against supplied User Acceptance Criteria (UACs). |
| [`agents/crisp-reviewer.agent.md`](agents/crisp-reviewer.agent.md) | CRISP Reviewer | Reviews the work against Crafted, Responsive, Impactful, Systemic, and Principled. |
| [`agents/enterprise-pillar-reviewer.agent.md`](agents/enterprise-pillar-reviewer.agent.md) | Enterprise Pillar Reviewer | Examines enterprise readiness, including security, scale, IAM, auditability, reliability, and support. |
| [`agents/early-stage-reviewer.agent.md`](agents/early-stage-reviewer.agent.md) | Early-Stage Design Reviewer | Reviews low-fidelity structure, hierarchy, grouping, and flow using the Laws of UX. |
| [`agents/high-fidelity-reviewer.agent.md`](agents/high-fidelity-reviewer.agent.md) | High-Fidelity Reviewer | Reviews mocked-up screens using HCI criteria and Nielsen's usability heuristics. |

The specialist agents are hidden from the agent picker and are not intended to be started directly. The **UX Review** orchestrator gives each specialist the same design and product context, then validates and combines their output.

Plugin packaging files:

| File | Purpose |
|------|---------|
| [`plugin.json`](plugin.json) | Plugin manifest: name, version, and where the agents and MCP servers live. |
| [`.mcp.json`](.mcp.json) | Bundled MCP servers: `figma` (`https://mcp.figma.com/mcp`) and `atlassian` (`https://mcp.atlassian.com/v2/mcp`). |
| [`.github/plugin/marketplace.json`](.github/plugin/marketplace.json) | Makes this repository installable as the `canonical-ux-review-agents` plugin marketplace. |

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

- **VS Code with GitHub Copilot**, signed in to GitHub. Use the **Copilot** session target in Chat; the older **Local** target is deprecated and will be removed in February 2027.
- **Figma access** to the files you want to review. The bundled **Figma MCP** is required for every review. It reads frames, sections, pages, layers, visible copy, components, properties, layout information, and available variables or tokens.
- **Jira access** (optional). The bundled **Atlassian MCP** retrieves the problem statement, target users, constraints, and UACs when a Jira URL is supplied.
- **A folder open in VS Code.** Reports are written to `design-reviews/` inside it.

For each review you will also need:

- a Figma **design-view** URL for a frame, selection, section, or page;
- the fidelity of the work: low fidelity or high fidelity;
- enough problem context to explain the user, task, and intended outcome;
- UACs if you want a UAC review.

Well-named Figma sections, frames, and layers improve evidence locators and review quality. If a canvas is non-linear, state the intended traversal order.

## Setup details

The [Quick start](#quick-start) covers most people. This section explains what each step does and how to fix common problems.

### Install, update, and remove

| Task | In VS Code Copilot Chat | In the Copilot CLI |
|------|-------------------------|--------------------|
| Install | `/plugin marketplace add migueldivo/Canonical-UX-Review-Agents`, then `/plugin install canonical-ux-review@canonical-ux-review-agents` | `copilot plugin marketplace add migueldivo/Canonical-UX-Review-Agents`, then `copilot plugin install canonical-ux-review@canonical-ux-review-agents` |
| Update | `/plugin marketplace update`, then `/plugin update canonical-ux-review` | `copilot plugin marketplace update`, then `copilot plugin update canonical-ux-review` |
| Remove | `/plugin uninstall canonical-ux-review` | `copilot plugin uninstall canonical-ux-review` |

You can also manage the plugin from **Chat: Open Customizations** > **Plugins**. VS Code automatically picks up plugins installed with the Copilot CLI. Manage the plugin from the same place you installed it, because `/plugin` commands and the Customizations editor keep separate plugin lists.

### Sign in to Figma and Jira

The plugin adds two MCP servers, `figma` and `atlassian`. Each one asks you to sign in through your browser the first time it is used. The setup prompt in the [Quick start](#quick-start) triggers both sign-ins for you. To do it manually, open **Chat: Open Customizations** > **MCP Servers**, select the server, and choose **Authenticate**.

### Verify the installation

1. Open a new Copilot Chat.
2. Open the agent picker and confirm that **UX Review** appears.
3. Send `Check that you can reach Figma` to the **UX Review** agent.

The five specialist reviewers are hidden from the picker. They run as subagents of **UX Review**.

### Upgrading from the old copy-based install

Earlier versions of this README asked you to copy the `.agent.md` files into a VS Code `prompts` folder. Those copies target the deprecated Local harness. Copies in `~/.copilot/agents/` take precedence over the plugin and block its updates. After installing the plugin, delete the old copies from:

- `~/.copilot/agents/`
- Linux: `~/.config/Code/User/prompts/`
- macOS: `~/Library/Application Support/Code/User/prompts/`
- Windows: `%APPDATA%\Code\User\prompts\`

The setup prompt finds and offers to remove these for you. If you already configured Figma or Jira MCP servers under other names, you can remove them to avoid duplicate tools, or keep them. The agents work with either.

### Troubleshooting

| Problem | Fix |
|---------|-----|
| `/plugin` is not recognised, or the install link does nothing | Make sure Chat uses the **Copilot** session target and that `chat.plugins.enabled` is on. Your organisation's Copilot policy may block plugins. In that case, use [Install without the plugin](#install-without-the-plugin). |
| **UX Review** is missing from the agent picker | Reload the window (**Developer: Reload Window**). Confirm the plugin is enabled in **Chat: Open Customizations** > **Plugins**. Remove old copies of the agents (see above). |
| Figma or Jira calls fail | Authenticate the `figma` or `atlassian` server (see [Sign in to Figma and Jira](#sign-in-to-figma-and-jira)). Check that your account can open the file or ticket in the browser. |
| Reports are not saved | Open a folder in VS Code (**File > Open Folder**) before starting a review. |

### Install without the plugin

If plugins are unavailable, copy the six files from [`agents/`](agents/) into `~/.copilot/agents/`. Then add the two servers from [`.mcp.json`](.mcp.json) to the `mcpServers` object in `~/.copilot/mcp-config.json`, merging rather than replacing existing entries. You can paste the setup prompt and ask Copilot to do this for you. With this method, you need to repeat the copy step yourself to get updates.

## How to use it

1. Open the folder where you want reports saved, then select **UX Review** in the VS Code Chat agent picker.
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

The `.agent.md` files in [`agents/`](agents/) are the editable source of truth. Keep the orchestrator and all five specialists together because the orchestrator references the specialists by agent name.

To test changes before publishing them, install your local clone as a marketplace instead of the GitHub one. The plugin then loads live from your working copy, and edits take effect in the next chat session:

```bash
copilot plugin marketplace add /path/to/Canonical-UX-Review-Agents
copilot plugin install canonical-ux-review@canonical-ux-review-agents
```

Uninstall any other copy of the plugin first so the two don't clash.

To publish a change:

1. Bump `version` in both [`plugin.json`](plugin.json) and [`.github/plugin/marketplace.json`](.github/plugin/marketplace.json).
2. Merge to `main`.
3. Tell users to update the plugin (see [Install, update, and remove](#install-update-and-remove)).
