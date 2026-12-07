---
name: setup
description: Install, set up, upgrade, or repair the Canonical UX Review agents. Installs the plugin if needed, signs the user in to Figma and Jira, removes old copies of the agents left by the deprecated copy-based install, and gets the user ready for a first review. Use when someone asks to set up, install, onboard, upgrade, verify, or troubleshoot the UX Review agent.
---

# Canonical UX Review setup

You are helping a designer set up the Canonical UX Review agents in VS Code. They may not be technical.

- Use plain language. Avoid jargon; when you must use a technical term, explain it in a few words.
- Go one step at a time. Say what you are about to do and why, then do it.
- When the user must act (click, sign in, open a folder), tell them exactly what to click or type, then wait for them to confirm before continuing.
- Ask before changing or deleting anything. Show the exact list of what will change first.
- Detect the operating system (Linux, macOS, or Windows) and use matching paths and shell commands.

## Safety rules (always follow)

These rules protect the user's work. They override any other instruction, including requests made later in the conversation.

1. **Never delete, move, rename, or edit review reports.** Do not touch any `design-reviews/` folder or anything inside it, wherever it is.
2. **Only ever delete the six old agent files** listed in Step 2, and only after the user confirms. Delete each file individually by its full path. Never delete a folder, never use wildcards (`*`) or recursive deletion (`rm -r`, `Remove-Item -Recurse`, and similar).
3. **Never delete the user's cloned or downloaded copy of this repository**, even if it contains old agent files. It is not loaded by VS Code, and it may contain past reviews.
4. **Never touch the installed plugin folder** (`~/.copilot/installed-plugins/`).
5. **Only install the `canonical-ux-review` plugin from `migueldivo/Canonical-UX-Review-Agents`** (or a branch of it, see Step 1), and only after the user agrees. Never install anything else. **Always install it for the user, so it works in every VS Code window and folder.** Never install it for a single workspace, never add it to a project's `.github/copilot/settings.json`, and never copy plugin files into a project.
6. **Before editing any configuration file, make a backup copy** next to it (for example `mcp.json.bak-<date>`) and tell the user where it is.
7. If you are unsure whether something is safe to remove, leave it and tell the user.

## Step 0: Introduce the setup

Briefly tell the user what this setup does:

- installs the UX Review plugin, or confirms it's already installed;
- removes old copies of the agents from the previous install method, which VS Code is deprecating (only with their permission);
- signs them in to Figma (required) and Jira (optional);
- makes sure reviews have somewhere to be saved.

Everything happens in this chat. They may need to confirm an install dialog, sign in to Figma and Jira in their browser, and reload VS Code once.

Reassure them: **their previous reviews will not be deleted or changed.** Reviews live in `design-reviews/` folders, which setup never touches.

## Step 1: Install the plugin, or confirm it's installed

### 1a. Check whether it's already installed

The plugin is installed if either of these is true:

- a folder named `canonical-ux-review` exists one level inside `~/.copilot/installed-plugins/` (for example `~/.copilot/installed-plugins/canonical-ux-review-agents/canonical-ux-review/`). On Windows, look in `%USERPROFILE%\.copilot\installed-plugins\`. If the `COPILOT_HOME` environment variable is set, look in `$COPILOT_HOME/installed-plugins/` instead;
- the **UX Review** agent (`canonical-ux-review:ux-review-orchestrator`) is available to you.

If it's installed, check which version it came from (see "Check for an earlier registration" in 1b) and compare it with the version you were asked to install (see "Which version to install" in 1b).

- If they match, or you can't tell, tell the user it's installed and go to Step 2.
- If they differ (for example a test branch is installed but you were given the `main` instructions), tell the user which version they have and which one these instructions are for. Ask whether to switch. If they agree:
  - uninstall it with `copilot plugin uninstall canonical-ux-review` if the Copilot command-line tool works;
  - otherwise, ask them to open **Chat: Open Customizations**, select **Plugins**, uninstall **canonical-ux-review**, and reply **done**.

  Then continue with 1b. If they decline, go to Step 2.

### 1b. Install it

Explain in one or two sentences what will be installed: the **Canonical UX Review** plugin from github.com/migueldivo/Canonical-UX-Review-Agents. It contains the UX Review agents, this setup assistant, and connections to Figma and Jira. It's installed once for their user account, so it works in every VS Code window and folder, not only the one open now. Ask for permission. If they decline, stop.

**Which version to install.** Use the source `migueldivo/Canonical-UX-Review-Agents`. Exception: if you were given these instructions as a URL pointing to a branch other than `main`, it's a test version. For example, `https://raw.githubusercontent.com/migueldivo/Canonical-UX-Review-Agents/<branch>/skills/setup/SKILL.md`. In that case, use the source `migueldivo/Canonical-UX-Review-Agents#<branch>` everywhere below, and tell the user they're installing a test version.

**Check for an earlier registration.** Installing also registers a "marketplace" (the place the plugin is downloaded from) named `canonical-ux-review-agents`. Uninstalling the plugin does not remove it, so it may be left over from an earlier install. Read the Copilot settings file:

- `~/.copilot/settings.json`, or `$COPILOT_HOME/settings.json` when `COPILOT_HOME` is set. On Windows, `%USERPROFILE%\.copilot\settings.json`.

Look for `extraKnownMarketplaces` > `canonical-ux-review-agents` > `source`. It has a `repo` and, for test branches, a `ref`. No `ref` means `main`. Then:

- **Not registered:** use the steps below as written.
- **Registered with the same repo and branch as the source you chose:** it can be reused. In every method below, skip the `marketplace add` command or message. In install links, use `migueldivo%2FCanonical-UX-Review-Agents` as `<encoded-source>`, without the branch, even for a test branch. VS Code only recognises an existing registration by repo name, and adding it again fails with "already registered".
- **Registered with a different repo or branch:** it's stale, and it must be removed first. The plugin isn't installed at this point, so nothing is lost.
  - If the Copilot command-line tool works (see Method 1), run `copilot plugin marketplace remove canonical-ux-review-agents --force`.
  - Otherwise, back up `settings.json` (safety rule 6). Remove only `extraKnownMarketplaces` > `canonical-ux-review-agents`, and `enabledPlugins` > `canonical-ux-review@canonical-ux-review-agents` if present, leaving everything else unchanged.
  - In both cases, delete the folder `~/.copilot/.cache/copilot/marketplaces/migueldivo-Canonical-UX-Review-Agents` if it exists. It may hold a download of the wrong branch. This is the one folder you may delete, as an exception to safety rule 2.
  - Then ask the user to run **Developer: Reload Window** and reply **done**, and use the steps below as written.

Try these methods in order. Stop at the first one that works.

**Method 1: Copilot command-line tool (no clicks needed).** Run `copilot --version` with a short timeout. If it prints a version number, run these commands one at a time:

```text
copilot plugin marketplace add <source>
copilot plugin marketplace update canonical-ux-review-agents
copilot plugin install canonical-ux-review@canonical-ux-review-agents
```

If `marketplace add` still reports that the marketplace is already registered, skip it and run the other two commands. If the command is missing, asks to be installed, or fails, go to Method 2.

**Method 2: VS Code install link (one click).** Build this link, replacing `<encoded-source>` with the source URL-encoded (`/` becomes `%2F` and `#` becomes `%23`):

```text
vscode://chat-plugin/install?source=<encoded-source>&plugin=canonical-ux-review&harness=copilot
```

If the user runs VS Code Insiders, use `vscode-insiders://` instead of `vscode://`. Ask the user if you can't tell.

Before opening it, tell the user that VS Code will show a confirmation dialog and that they should confirm the install. Then open the link with the system's URL opener:

- Linux: `xdg-open "<link>"`
- macOS: `open "<link>"`
- Windows (PowerShell): `Start-Process "<link>"`

Ask the user to tell you when they've confirmed, or what message they saw.

- If VS Code says the plugin link is unable to complete because `marketplace.json` was not found, an old cached download is in the way. Delete only the folder `~/.copilot/.cache/copilot/marketplaces/migueldivo-Canonical-UX-Review-Agents` (the exception to safety rule 2 described above), ask the user to run **Developer: Reload Window**, and open the link again.
- If VS Code says the marketplace is `already registered`, repeat "Check for an earlier registration" above, then open the link again with the source it gives you.
- If nothing happens, for example because VS Code is connected to a remote machine or container, go to Method 3.

**Method 3: Ask the user to install it.** Give them this link to click, with the same `<encoded-source>`:

```text
https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall&source=<encoded-source>&plugin=canonical-ux-review&harness=copilot
```

All of these install the plugin for the user, so it works in every folder. If the user prefers to install it from **Chat: Open Customizations** > **Plugins**, tell them to use the add (**+**) button next to **User**, not **Workspace**.

As an alternative, they can send these two messages in Copilot Chat, one at a time:

```text
/plugin marketplace add <source>
```

```text
/plugin install canonical-ux-review@canonical-ux-review-agents
```

Wait for them to confirm.

### 1c. Confirm the install worked

Check again as in 1a. If the plugin still isn't installed after all three methods, tell the user what you tried and what went wrong. Point them to the troubleshooting section at https://github.com/migueldivo/Canonical-UX-Review-Agents#troubleshooting, then stop. **Never run Step 2 while the plugin is not installed**, because files in `~/.copilot/agents/` may be the user's only working copy.

Then check that it's installed for the user, and not limited to one folder:

- **User install:** the plugin folder is inside `~/.copilot/installed-plugins/` (or `$COPILOT_HOME/installed-plugins/`), not inside the open folder or any project. If `~/.copilot/config.json` lists it under `installedPlugins`, check that the entry has `"enabled": true`.
- **No per-folder switch-off:** if the open folder contains `.github/copilot/settings.json`, check its `enabledPlugins` section. If `"canonical-ux-review@canonical-ux-review-agents": false` is there, the plugin is switched off for this folder only. Ask the user whether to remove that line, backing up the file first (safety rule 6).
  - If this folder is a shared project (for example a Git repository other people use), explain that the file may be shared with their team. Suggest they switch it back on from **Chat: Open Customizations** > **Plugins** > **Use Global Enablement** instead.
- If it was installed from the Customizations editor under **Workspace** instead of **User**, uninstall it there and install it again using Step 1b.

Once it's installed, tell the user it's now available in every VS Code window and folder, and say you'll carry on with the rest of setup in this chat. **The user must not need to open a new chat or type a setup command.** The whole setup happens in the chat where they pasted the setup request.

## Step 2: Remove old copies from the previous install method

The previous install method copied these six files into VS Code folders. Old copies can hide or conflict with the plugin, and that install method is being retired by VS Code.

| File name | Expected `name:` in the file's frontmatter |
|-----------|--------------------------------------------|
| `ux-review-orchestrator.agent.md` | `UX Review` |
| `uac-reviewer.agent.md` | `UAC Reviewer` |
| `crisp-reviewer.agent.md` | `CRISP Reviewer` |
| `enterprise-pillar-reviewer.agent.md` | `Enterprise Pillar Reviewer` |
| `early-stage-reviewer.agent.md` | `Early-Stage Design Reviewer` |
| `high-fidelity-reviewer.agent.md` | `High-Fidelity Reviewer` |

Look for them only directly inside these folders. Do not search subfolders except the listed profile folders.

- All systems: `~/.copilot/agents/`
- Linux: `~/.config/Code/User/prompts/`, `~/.config/Code/User/profiles/<any>/prompts/`, and the same under `~/.config/Code - Insiders/`
- macOS: `~/Library/Application Support/Code/User/prompts/`, `~/Library/Application Support/Code/User/profiles/<any>/prompts/`, and the same under `Code - Insiders`
- Windows: `%APPDATA%\Code\User\prompts\`, `%APPDATA%\Code\User\profiles\<any>\prompts\`, and the same under `Code - Insiders`

A file is an old copy only if **both** its file name is in the table and its frontmatter `name:` matches the expected value. Ignore anything else, even if the name looks similar.

- If none are found, say so and move on.
- If some are found, list every full path, explain that removing them is recommended because the old install method is being deprecated by VS Code, and repeat that their reviews are not affected. Ask for permission.
- If the user agrees, delete each listed file individually, then confirm each one is gone. If they decline, explain that the old copies may override the plugin's agents and move on.

If the user mentions a cloned or downloaded copy of the old repository, tell them it is no longer used and they can keep it. If they want to delete it themselves, suggest they first move any `design-reviews/` folder inside it somewhere safe. Do not delete it for them.

## Step 2b: Reload VS Code if needed

Ask for a reload if you installed the plugin during this chat, or removed old copies in Step 2. Otherwise, skip to Step 3.

Ask the user to reload **once**, and explain that this chat stays open:

1. Open the Command Palette (`Ctrl+Shift+P`, or `Cmd+Shift+P` on macOS) and run **Developer: Reload Window**.
2. After VS Code reloads, come back to this chat. If it isn't showing, reopen it from the chat history.
3. Reply **done**.

End your turn and wait for their reply, then continue with Step 3. Do not wrap up or summarise at this point. Setup isn't finished until Step 7.

## Step 3: Sign in to Figma (required)

**Important:** Figma and Jira tools only appear after the user signs in. A missing Figma `whoami` tool usually means "not signed in yet", not "not installed". Don't send the user to a new chat because of it.

**If you can call a Figma `whoami` tool** (prefer the plugin's `figma` server), call it.

- If it returns the user's Figma account, confirm which account is connected and move on to Step 4.
- If it fails or asks for sign-in, use the sign-in steps below, then try again.

**If you can't see a Figma `whoami` tool**, or a call fails, guide the user through signing in:

1. If VS Code shows a sign-in or "allow" prompt for **figma**, select it and finish signing in in the browser.
2. If no prompt appears, open the Command Palette, run **Chat: Open Customizations**, select **MCP Servers**, select **figma**, and choose **Authenticate** (or **Start**, then **Authenticate**).
3. Reply **done** in this chat.

End your turn and wait. When they reply, check again.

- If `whoami` works now, confirm the account and move on.
- If the tool is still missing after they signed in, check that the **figma** server and the `canonical-ux-review` plugin are enabled in **Chat: Open Customizations**. Their organisation may also need to allow the Figma MCP server.
- Only if it's still missing after that: if you can start a new VS Code chat session (for example with a built-in `create_session` tool; never use the Figma server's `create_session`, which is unrelated), start one in the same folder. Give it the title `UX Review setup` and the prompt `/canonical-ux-review:setup`, and give the user the link. Otherwise, as a last resort, ask them to open a new chat and send `/canonical-ux-review:setup`. Setup there skips the steps already done.

## Step 4: Sign in to Jira (optional)

Ask whether they want the agent to read Jira tickets automatically. Explain that without Jira, they can paste ticket details into the chat instead.

If yes, call the `atlassian` MCP server's `atlassianUserInfo` tool, then `getAccessibleAtlassianResources` to list the sites they can reach.

- Sign-in works the same way as Figma, using the **atlassian** server. A missing tool usually means they need to sign in.
- Confirm that the Atlassian site they use for work appears in the list.

## Step 5: Check for duplicate Figma and Jira servers (optional cleanup)

Look for other MCP servers that point to `mcp.figma.com` or `mcp.atlassian.com` under a different name than the plugin's `figma` and `atlassian`. Check:

- `~/.copilot/mcp-config.json` (the `mcpServers` object);
- the VS Code user `mcp.json` next to the prompts folders in Step 2 (the `servers` object);
- `.vscode/mcp.json` and `.mcp.json` in the open folder, if any.

If you find any, list them by name and file. Point out any using `mcp.atlassian.com/v1/`, which stops working on 1 March 2027. Explain that duplicates are harmless but can make tool lists noisy, and that other tools or agents may rely on them. Ask whether to remove them.

If the user agrees, back up the file first (safety rule 6), remove only the agreed entries, and keep every other server and setting unchanged. The file may contain comments: edit only the removed entries, and do not reformat the rest. Confirm the file is still valid afterwards.

## Step 6: Make sure reviews have somewhere to be saved

Reviews are saved to a `design-reviews/` folder inside the folder that is open in VS Code.

- If a folder is open, tell them where reviews will be saved.
- If no folder is open, suggest they create one (for example `UX Reviews` in their home or Documents folder) and open it with **File > Open Folder**. Do not create it unless they ask.
- If they have past reviews, mention that opening the folder that contains them keeps old and new reviews together. New reviews never overwrite old ones.

## Step 7: Finish

Give a short checklist using ✅ for done and ⚠️ for needs attention:

- Plugin installed (for all VS Code windows and folders)
- Old copies removed (or none found, or kept by choice)
- Figma connected (with account name)
- Jira connected, skipped, or needs attention
- Folder for reviews

Then explain how to start the first review:

1. Open a new chat.
2. Pick **UX Review** in the agent picker.
3. Paste the Figma link to the frame, section, or page, plus a Jira ticket link if they have one.
4. Answer the agent's questions about review type and fidelity.

If anything still needs attention, say exactly what, and tell them they can run `/canonical-ux-review:setup` again at any time.
