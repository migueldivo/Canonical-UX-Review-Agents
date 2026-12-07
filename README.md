# Canonical UX Review Agents

The Canonical UX Review Agents provide a structured first-pass review of design work before it reaches a senior designer or formal design critique. Think of the system as a code-review bot for design: it reads a Figma design, applies one or more established UX frameworks, and produces evidence-based Markdown reports with prioritised findings and recommended next steps.

The system supports both low-fidelity wireframes and high-fidelity mockups. It is intended to help designers identify issues earlier, strengthen the rationale behind their work, and arrive at human review with clearer decisions and fewer avoidable problems.

> The agents support the design process; they do not replace design judgement, user research, accessibility testing, or a formal review with a designer.

## Quick start

The agents ship as a **GitHub Copilot plugin** that bundles all six agents, a setup assistant, and the Figma and Atlassian (Jira) MCP servers. You need VS Code with GitHub Copilot, signed in to GitHub.

You install it once for your user account, and it works in every VS Code window and folder. You don't need to set it up again for each project.

> **Used the old version?** If you previously copied or cloned these agents into VS Code, setup removes those old agent copies after asking you. This is recommended because VS Code is deprecating the old install method. **Your previous reviews are not deleted or changed**, and neither is your cloned copy of the repository. See [Upgrading from the old version](#upgrading-from-the-old-version).

Choose one route:

### Option A: Assisted setup (recommended)

**1. Paste this into Copilot Chat.** Open Copilot Chat in VS Code, make sure the session target is **Copilot**, then paste and send:

```text
Set up the Canonical UX Review agents for me by following the instructions at https://raw.githubusercontent.com/migueldivo/Canonical-UX-Review-Agents/main/skills/setup/SKILL.md
```

Copilot walks you through the whole setup in that one chat, one step at a time, and asks before changing anything. It will:

- install the plugin. If VS Code shows a confirmation dialog, confirm it;
- find old copies of the agents and offer to remove them;
- sign you in to Figma (required) and Jira (optional) in your browser;
- check for duplicate Figma or Jira connections;
- make sure you have a folder open where reviews can be saved.

It may ask you to reload VS Code once. The chat stays open, so just reply **done** when it asks you to.

**2. Run a review.** Pick **UX Review** in the Chat agent picker and paste your Figma link (and Jira link, if you have one). See [How to use it](#how-to-use-it).

To check or repair your setup later, send `/canonical-ux-review:setup` in any chat.

### Option B: Manual setup

1. **Install the plugin.** Click **[Install in VS Code](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall&source=migueldivo%2FCanonical-UX-Review-Agents&plugin=canonical-ux-review&harness=copilot)**, or send these two messages in Copilot Chat, one at a time:

   ```text
   /plugin marketplace add migueldivo/Canonical-UX-Review-Agents
   ```

   ```text
   /plugin install canonical-ux-review@canonical-ux-review-agents
   ```

2. **Reload VS Code** with **Developer: Reload Window**, then open **Chat: Open Customizations** > **Plugins**. Check that **canonical-ux-review** is listed under **User**, and that it's switched on, before removing anything.
3. **Remove old copies** if you used the old version. Keep or back up any you edited. See [Upgrading from the old version](#upgrading-from-the-old-version).
4. **Sign in to Figma and Jira.** See [Sign in to Figma and Jira](#sign-in-to-figma-and-jira).
5. **Open a folder** for your reviews with **File > Open Folder**. Reports are saved to `design-reviews/` inside it.
6. **Check it works.** See [Verify the installation](#verify-the-installation), then run a review as described in [How to use it](#how-to-use-it).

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
| [`plugin.json`](plugin.json) | Plugin manifest: name, version, and where the agents, skills, and MCP servers live. |
| [`skills/setup/SKILL.md`](skills/setup/SKILL.md) | The setup assistant. It runs from the Quick start prompt before install, or as `/canonical-ux-review:setup` afterwards. Installs the plugin, removes old copies safely, and handles Figma and Jira sign-in. |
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

All the methods above install the plugin for your user account, so it's available in every VS Code window and folder. If you install from **Chat: Open Customizations** > **Plugins** > **+** instead, choose **User**, not **Workspace**.

You can also manage the plugin from **Chat: Open Customizations** > **Plugins**. VS Code automatically picks up plugins installed with the Copilot CLI. Manage the plugin from the same place you installed it, because `/plugin` commands and the Customizations editor keep separate plugin lists.

### Sign in to Figma and Jira

The plugin adds two MCP servers, `figma` and `atlassian`. Each one asks you to sign in through your browser the first time it is used. The `/canonical-ux-review:setup` assistant triggers both sign-ins for you. To do it manually, open **Chat: Open Customizations** > **MCP Servers**, select the server, and choose **Authenticate**.

### Verify the installation

1. Open a new Copilot Chat.
2. Open the agent picker and confirm that **UX Review** appears.
3. Send `Check that you can reach Figma` to the **UX Review** agent.

The five specialist reviewers are hidden from the picker. They run as subagents of **UX Review**.

### Upgrading from the old version

Earlier versions of this README asked you to clone or download this repository and copy the six `.agent.md` files into a VS Code `prompts` folder. That install method relies on VS Code's Local chat mode, which VS Code is deprecating and will remove in February 2027. Old copies can also hide or conflict with the plugin's agents, so removing them is recommended.

**What setup removes**, after showing you the list and asking for permission:

- only these six files: `ux-review-orchestrator.agent.md`, `uac-reviewer.agent.md`, `crisp-reviewer.agent.md`, `enterprise-pillar-reviewer.agent.md`, `early-stage-reviewer.agent.md`, and `high-fidelity-reviewer.agent.md`;
- only when the file's agent name also matches, so unrelated files with the same name are left alone;
- only when the file's content exactly matches a released version, so nothing is lost. You can always download it again from this repository;
- only after setup has confirmed the plugin is installed, switched on, and available in every folder;
- only from these folders:
  - `~/.copilot/agents/`
  - Linux: `~/.config/Code/User/prompts/`
  - macOS: `~/Library/Application Support/Code/User/prompts/`
  - Windows: `%APPDATA%\Code\User\prompts\`
  - the matching VS Code profile and VS Code Insiders folders.

**Customised copies are kept.** If you edited one of these agents, or have a version that doesn't match any released version, setup keeps it by default and tells you. It may cause a second, older **UX Review** to appear in the agent picker. If you agree, setup moves it to a dated `UX Review agent backup` folder in your home folder. Your changes are kept, and VS Code stops loading it. Setup never deletes a customised copy.

**What setup never touches:**

- your previous reviews, in any `design-reviews/` folder;
- your cloned or downloaded copy of this repository. It is no longer used, so you can keep it or delete it yourself. If you delete it, first move any `design-reviews/` folder inside it somewhere safe;
- any other agents, prompts, or files;
- any old copies at all if it can't confirm the plugin is working. This prevents setup from removing your only working agents.

**To remove old copies manually:**

1. Make sure the plugin works first. Install it and reload the window. Then check that **canonical-ux-review** is listed under **User** in **Chat: Open Customizations** > **Plugins**, and that it's switched on.
2. Find the six files in the folders above.
3. If you never edited them, delete them.
4. If you edited any of them, or aren't sure, move them to a backup folder outside those folders instead of deleting them.
5. Run **Developer: Reload Window**.

If you also configured Figma or Jira MCP servers yourself under other names, setup lists them and asks whether to remove them. It backs up the configuration file first. Duplicates are harmless, so keeping them is fine. Connections using `mcp.atlassian.com/v1/` stop working on 1 March 2027.

### Troubleshooting

| Problem | Fix |
|---------|-----|
| `/plugin` is not recognised, or the install link does nothing | Make sure Chat uses the **Copilot** session target and that `chat.plugins.enabled` is on. Your organisation's Copilot policy may block plugins. In that case, use [Install without the plugin](#install-without-the-plugin). |
| Install fails with `marketplace.json` not found, or `No plugin.json found in repository` | Copilot reused an old download of the wrong version. Run the setup prompt from [Option A](#option-a-assisted-setup-recommended), which clears it. To fix it by hand, delete the folder `~/.copilot/.cache/copilot/marketplaces/migueldivo-Canonical-UX-Review-Agents`, run **Developer: Reload Window**, and install again. |
| The install link says `Marketplace "canonical-ux-review-agents" already registered` | An earlier install left the plugin's marketplace registered, even if you uninstalled the plugin. Run the setup prompt from [Option A](#option-a-assisted-setup-recommended), which handles this. To fix it by hand, send `/plugin install canonical-ux-review@canonical-ux-review-agents` in Copilot Chat. |
| **UX Review** works in one folder but not another | The plugin may be switched off for that folder. In **Chat: Open Customizations** > **Plugins**, open **canonical-ux-review**. If it shows a **This Workspace** badge, choose **Use Global Enablement**. If it was installed under **Workspace**, uninstall it and reinstall it using the [Quick start](#quick-start). |
| `/canonical-ux-review:setup` does nothing or isn't listed | Open a new chat after installing. Check that Chat uses the **Copilot** session target. If it still doesn't appear, send `Run the canonical-ux-review setup skill` instead. |
| **UX Review** is missing from the agent picker | Reload the window (**Developer: Reload Window**). Confirm the plugin is enabled in **Chat: Open Customizations** > **Plugins**. Remove old copies of the agents (see [Upgrading from the old version](#upgrading-from-the-old-version)). |
| Figma or Jira calls fail | Authenticate the `figma` or `atlassian` server (see [Sign in to Figma and Jira](#sign-in-to-figma-and-jira)). Check that your account can open the file or ticket in the browser. |
| Reports are not saved | Open a folder in VS Code (**File > Open Folder**) before starting a review. |

### Install without the plugin

If plugins are unavailable, copy the six files from [`agents/`](agents/) into `~/.copilot/agents/`. Then add the two servers from [`.mcp.json`](.mcp.json) to the `mcpServers` object in `~/.copilot/mcp-config.json`, merging rather than replacing existing entries. The setup assistant only works with the plugin installed. With this method, you need to repeat the copy step yourself to get updates.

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

To let someone test a branch before it's merged, push the branch, then send them this prompt with `<branch>` replaced in **both** places:

```text
Set up the Canonical UX Review agents for me by following the instructions at https://raw.githubusercontent.com/migueldivo/Canonical-UX-Review-Agents/<branch>/skills/setup/SKILL.md

This is a test version: install it from the <branch> branch, not main.
```

Don't send testers the **Install in VS Code** button or the Option B steps. Those install `main`, which doesn't have the branch's changes. If `main` doesn't have the plugin yet, they fail with `marketplace.json` not found. Once you merge, testers who paste the released prompt from the [Quick start](#quick-start) are offered a switch to the released version.

To publish a change:

1. Bump `version` in both [`plugin.json`](plugin.json) and [`.github/plugin/marketplace.json`](.github/plugin/marketplace.json).
2. If you changed any file in `agents/`, add the new version's fingerprint to the table in Step 2 of [`skills/setup/SKILL.md`](skills/setup/SKILL.md), so setup recognises copies people made with [Install without the plugin](#install-without-the-plugin) as unmodified. Get the fingerprint with `tr -d '\r' < agents/<file> | sha256sum`.
3. Merge to `main`.
4. Tell users to update the plugin (see [Install, update, and remove](#install-update-and-remove)).
