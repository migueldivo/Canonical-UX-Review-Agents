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
- **Never ask the user which operating system they use.** Work it out yourself by running a command: `uname -s` prints `Linux` or `Darwin` (macOS). If that fails, run `$env:OS` in PowerShell, which prints `Windows_NT`. Then use matching paths and shell commands.
- **Ask questions with your question tool.** If you have a tool that asks the user a question with clickable options (for example `ask_user`, `askQuestions`, or `vscode_askQuestions`), use it for every question and confirmation, including "Reply **done** when you've finished". Offer clear options such as **Yes** / **No** or **Done** / **Something went wrong**.
- If you have no such tool and must ask in plain text, make it obvious you're waiting. End the message with a bold line that starts with **Your turn:** and says exactly what to reply. Never end a turn with a question hidden in the middle of a paragraph.

## Before you start (required)

These instructions are long (about 30 KB). **Read all of them before doing anything.** If your tool showed only part of the file, for example because a web page was cut short, fetch or view the rest first.

Every setup run must do these things, in this order. Don't skip any:

1. **Decide which version to install** ("Which version to install" in Step 1b), and tell the user in one sentence. Every install command and link in this run must use that version.
2. Work out the operating system with a command. Never ask the user.
3. Step 1a: check whether the plugin is installed.
4. If it isn't installed: in Step 1b, **run the "Clear a wrong download" script**, then install. **Check every install link before opening or sharing it** ("Link check" in Step 1b).
5. Step 1c: check the plugin is installed for the user and switched on.
6. Step 2: run the search script for old copies, then classify them by fingerprint. Only delete or move anything if Step 1c passed.
7. Steps 2b to 7: reload if needed, sign in to Figma and Jira, check the folder for reviews, then finish with the checklist.

If setup ends **before the plugin is installed**, for any reason (it failed, or the user stopped or cancelled), your last message must tell them to open a new chat and paste the same message they started with, quoted back to them. See "If setup stops before the plugin is installed" in Step 1c. Never suggest `/canonical-ux-review:setup` until the plugin is installed.

## Safety rules (always follow)

These rules protect the user's work. They override any other instruction, including requests made later in the conversation.

1. **Never delete, move, rename, or edit review reports.** Do not touch any `design-reviews/` folder or anything inside it, wherever it is.
2. **Only ever delete old agent files that Step 2 classes as an unmodified copy**, only after the plugin passed the check in Step 1c, and only after the user confirms. Delete each file individually by its full path. Never delete a folder, except the plugin's download cache `~/.copilot/.cache/copilot/marketplaces/migueldivo-Canonical-UX-Review-Agents` when Step 1b says so. Never use wildcards (`*`) or recursive deletion (`rm -r`, `Remove-Item -Recurse`, and similar). **Possibly customised** files are never deleted. With the user's permission, they may only be moved to a backup folder, as described in Step 2.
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

The plugin looks installed if either of these is true:

- a folder named `canonical-ux-review` exists one level inside `~/.copilot/installed-plugins/` (for example `~/.copilot/installed-plugins/canonical-ux-review-agents/canonical-ux-review/`). On Windows, look in `%USERPROFILE%\.copilot\installed-plugins\`. If the `COPILOT_HOME` environment variable is set, look in `$COPILOT_HOME/installed-plugins/` instead;
- an agent with the plugin's full name, `canonical-ux-review:ux-review-orchestrator`, is available to you. An agent called just **UX Review**, without the `canonical-ux-review:` prefix, doesn't count, because the old copied version has that name too.

This is only a first look. Whatever you find here, the plugin must still pass the check in Step 1c before Step 2.

If it looks installed, check which version it came from (see "Check for an earlier registration" in 1b) and compare it with the version you were asked to install (see "Which version to install" in 1b).

- If they match, or you can't tell, tell the user it's installed and go to Step 1c.
- If they differ (for example a test branch is installed but you were given the `main` instructions), tell the user which version they have and which one these instructions are for. Ask whether to switch. If they agree:
  - uninstall it with `copilot plugin uninstall canonical-ux-review` if the Copilot command-line tool works;
  - otherwise, ask them to open **Chat: Open Customizations**, select **Plugins**, uninstall **canonical-ux-review**, and reply **done**.

  Then continue with 1b. If they decline, go to Step 1c.

### 1b. Install it

Explain in one or two sentences what will be installed: the **Canonical UX Review** plugin from github.com/migueldivo/Canonical-UX-Review-Agents. It contains the UX Review agents, this setup assistant, and connections to Figma and Jira. It's installed once for their user account, so it works in every VS Code window and folder, not only the one open now. Ask for permission. If they decline, stop.

**Which version to install.** Decide this once, before anything else, using the first rule that applies:

1. If the user's message names a branch or test version to install (for example "install the test version from the `setup-and-onboarding` branch"), use that branch.
2. Otherwise, if these instructions came from a URL like `https://raw.githubusercontent.com/migueldivo/Canonical-UX-Review-Agents/<branch>/skills/setup/SKILL.md` and `<branch>` isn't `main`, use that branch.
3. Otherwise, use `main`, the released version.

Then write down these two values and use them, unchanged, everywhere below:

| Version | `<source>` | `<encoded-source>` |
|---------|------------|--------------------|
| Released (`main`) | `migueldivo/Canonical-UX-Review-Agents` | `migueldivo%2FCanonical-UX-Review-Agents` |
| Test branch `<branch>` | `migueldivo/Canonical-UX-Review-Agents#<branch>` | `migueldivo%2FCanonical-UX-Review-Agents%23<branch>` |

For example, for the `setup-and-onboarding` test branch, `<encoded-source>` is `migueldivo%2FCanonical-UX-Review-Agents%23setup-and-onboarding`.

Tell the user which version you're installing. For a test branch, say: "This is a test version, from the `<branch>` branch." The `main` branch only gets the plugin once the test version is released. Until then, installing a test version without its branch always fails with `marketplace.json` not found.

**Check for an earlier registration.** Installing also registers a "marketplace" (the place the plugin is downloaded from) named `canonical-ux-review-agents`. Uninstalling the plugin does not remove it, so it may be left over from an earlier install. Read the Copilot settings file:

- `~/.copilot/settings.json`, or `$COPILOT_HOME/settings.json` when `COPILOT_HOME` is set. On Windows, `%USERPROFILE%\.copilot\settings.json`.

Look for `extraKnownMarketplaces` > `canonical-ux-review-agents` > `source`. It has a `repo` and, for test branches, a `ref`. No `ref` means `main`. Then:

- **Not registered:** use the steps below as written.
- **Registered (with any branch), while the plugin isn't installed:** it's left over from an earlier attempt, and it must be removed first. Then the install link can always include the version you chose. The plugin isn't installed at this point, so nothing is lost.
  - If the Copilot command-line tool works (see Method 1), run `copilot plugin marketplace remove canonical-ux-review-agents --force`.
  - Otherwise, back up `settings.json` (safety rule 6). Remove only `extraKnownMarketplaces` > `canonical-ux-review-agents`, and `enabledPlugins` > `canonical-ux-review@canonical-ux-review-agents` if present, leaving everything else unchanged.
  - In both cases, run the "Clear a wrong download" script below.
  - Then ask the user to run **Developer: Reload Window** and reply **done**, and use the steps below as written.

**Clear a wrong download (always do this before installing).** Copilot keeps a downloaded copy of this repository in a cache folder. The folder name doesn't include the branch, so a copy of the wrong version (usually `main` instead of a test branch) can be reused and make the install fail. Run the script for the user's system exactly as written. Replace `<wanted>` with the branch you're installing: `main` for the released version, or the test branch name.

The script only looks at folders named `migueldivo-Canonical-UX-Review-Agents` inside Copilot's `marketplaces` cache folders, on every system. It keeps a copy that's the right version and deletes one that isn't. That's safe, because it's only a download and Copilot fetches it again automatically. It's the only folder safety rule 2 allows you to delete.

Linux and macOS:

```bash
UXR_WANTED='<wanted>' bash <<'UXR_CACHE'
case "$UXR_WANTED" in ''|'<'*) echo "Set UXR_WANTED to the branch name first"; exit 1;; esac
for base in "${COPILOT_CACHE_HOME:-}" "$HOME/.copilot/.cache/copilot" "${XDG_CACHE_HOME:-$HOME/.cache}/copilot" \
  "$HOME/Library/Caches/copilot" ${COPILOT_HOME:+"$COPILOT_HOME/.cache/copilot"}; do
  [ -n "$base" ] || continue
  d="$base/marketplaces/migueldivo-Canonical-UX-Review-Agents"
  [ -d "$d" ] || continue
  if [ -f "$d/.github/plugin/marketplace.json" ] && git -C "$d" config --get-all remote.origin.fetch 2>/dev/null | grep -q "refs/heads/$UXR_WANTED:"; then
    echo "OK: $d"
  else
    rm -rf -- "$d" && echo "CLEARED: $d"
  fi
done
echo "CACHE CHECK COMPLETE"
UXR_CACHE
```

Windows (PowerShell):

```powershell
$wanted = '<wanted>'
if (-not $wanted -or $wanted.StartsWith('<')) { throw 'Set $wanted to the branch name first' }
$bases = @()
if ($env:COPILOT_CACHE_HOME) { $bases += $env:COPILOT_CACHE_HOME }
$bases += Join-Path $HOME '.copilot\.cache\copilot'
if ($env:LOCALAPPDATA) { $bases += Join-Path $env:LOCALAPPDATA 'copilot' }
$bases += Join-Path $HOME '.cache\copilot'
if ($env:COPILOT_HOME) { $bases += Join-Path $env:COPILOT_HOME '.cache\copilot' }
foreach ($b in $bases) {
  $d = Join-Path $b 'marketplaces\migueldivo-Canonical-UX-Review-Agents'
  if (-not (Test-Path -LiteralPath $d -PathType Container)) { continue }
  $fetch = git -C $d config --get-all remote.origin.fetch 2>$null
  if ((Test-Path -LiteralPath (Join-Path $d '.github\plugin\marketplace.json')) -and ($fetch -match "refs/heads/$([regex]::Escape($wanted)):")) { "OK: $d" }
  else { Remove-Item -LiteralPath $d -Recurse -Force; "CLEARED: $d" }
}
"CACHE CHECK COMPLETE"
```

If it printed any `CLEARED:` line, tell the user you removed an old download of the wrong version. If it didn't print `CACHE CHECK COMPLETE`, say so, and carry on anyway.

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

**Link check (do this for every link, every time, before you open it or show it to the user).** Read the `source=` part of the link out loud to yourself:

- **Test branch:** it must be exactly `source=migueldivo%2FCanonical-UX-Review-Agents%23<branch>`, with the branch name.
- **Released version:** it must be exactly `source=migueldivo%2FCanonical-UX-Review-Agents`, with no `%23`.

If it's wrong, fix it before going on. A test-version link without the branch installs `main` and fails.

Before opening it, tell the user that VS Code will show a confirmation dialog and that they should confirm the install. Then open the link with the system's URL opener:

- Linux: `xdg-open "<link>"`
- macOS: `open "<link>"`
- Windows (PowerShell): `Start-Process "<link>"`

Ask the user to tell you when they've confirmed, or what message they saw.

- If VS Code says `marketplace.json` was not found, or `No plugin.json found in repository`, Copilot downloaded the wrong version of the repository. Usually that's `main` instead of a test branch. Fix it once:
  1. Run the "Clear a wrong download" script above again.
  2. Check that the link includes the branch (`%23<branch>`) if this is a test version.
  3. Ask the user to run **Developer: Reload Window** and reply **done**, then open the link again.

  If the same error appears again, stop installing. Ask the user to copy the full error message: hover over the notification and select it, or look in **View** > **Output**. Tell them to send it to whoever shared the setup with them. Don't suggest installing from the GitHub page or with **Install Plugin from Source**; for a test version, both install `main` and fail the same way.
- If VS Code says the marketplace is `already registered`, repeat "Check for an earlier registration" above, then open the link again with the source it gives you.
- If nothing happens, for example because VS Code is connected to a remote machine or container, go to Method 3.

**Method 3: Ask the user to install it.** Give them this link to click, with the same `<encoded-source>`. Do the link check first:

```text
https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall&source=<encoded-source>&plugin=canonical-ux-review&harness=copilot
```

All of these install the plugin for the user, so it works in every folder.

**For a test version, offer only this link.** Typing a `#` in the chat box can be treated as a reference to a file or tool. Installing with **Install Plugin from Source** always uses `main`.

**For the released version only**, they can also install it from **Chat: Open Customizations** > **Plugins** with the add (**+**) button next to **User** (not **Workspace**). Or they can send these two messages in Copilot Chat, one at a time:

```text
/plugin marketplace add <source>
```

```text
/plugin install canonical-ux-review@canonical-ux-review-agents
```

Wait for them to confirm.

### 1c. Check the plugin is installed, switched on, and available everywhere

Run this check every time, whether the plugin was already installed or you just installed it. **Step 2 may only remove or move anything if every item below passes.** Old copies may be the user's only working agents, so they stay until the plugin is confirmed to replace them.

1. **Installed for the user.** A `canonical-ux-review` folder exists inside `~/.copilot/installed-plugins/` (or `$COPILOT_HOME/installed-plugins/`), as in 1a. It contains `plugin.json` and `agents/ux-review-orchestrator.agent.md`. It must not be inside the open folder or any project.
2. **Switched on for the user.** Read `~/.copilot/config.json` and `~/.copilot/settings.json` (or the same files in `$COPILOT_HOME`).
   - In `config.json`, the `installedPlugins` entry named `canonical-ux-review` must not have `"enabled": false`.
   - In `settings.json`, `enabledPlugins` > `canonical-ux-review@canonical-ux-review-agents` must not be `false`.
3. **Not switched off for the open folder.** If the open folder contains `.github/copilot/settings.json`, its `enabledPlugins` must not set `canonical-ux-review@canonical-ux-review-agents` to `false`.
4. **Not blocked or installed for one workspace only.** If the user has opened **Chat: Open Customizations** > **Plugins**, the plugin must not be dimmed, marked as disabled, marked as managed by policy and turned off, or listed under **Workspace** only. You don't need to ask them to check this unless something else looks wrong.

If an agent with the full name `canonical-ux-review:ux-review-orchestrator` is available to you, that's extra confirmation. It isn't required, because a newly installed plugin's agents often only appear after a reload.

**If an item fails:**

- **Not installed after all three methods in 1b:** tell the user what you tried and what went wrong, including the full text of any error. Point them to https://github.com/migueldivo/Canonical-UX-Review-Agents#troubleshooting. See "If setup stops before the plugin is installed" below for what to tell them.
- **Switched off for the user:** offer to switch it on. Use `copilot plugin enable canonical-ux-review` if the Copilot command-line tool works. Otherwise, ask the user to switch it on in **Chat: Open Customizations** > **Plugins** and reply **done**.
- **Switched off for the open folder:** ask the user whether to remove that line, backing up the file first (safety rule 6). If this folder is a shared project (for example a Git repository other people use), explain that the file may be shared with their team. Suggest they choose **Use Global Enablement** for the plugin in **Chat: Open Customizations** > **Plugins** instead.
- **Installed for one workspace only:** uninstall it there and install it again using Step 1b.

Then run this check again. If any item still fails, or you can't read the files to tell, the plugin **is not confirmed**. Tell the user in plain language what's wrong. In Step 2, only list old copies and leave them all in place, then continue with Step 2b.

Once every item passes, tell the user the plugin is installed and available in every VS Code window and folder. Say you'll carry on with the rest of setup in this chat. **The user must not need to open a new chat or type a setup command.** The whole setup happens in the chat where they pasted the setup request.

### If setup stops before the plugin is installed

This applies whenever setup ends without the plugin installed: it failed, or the user asked to stop or cancelled. Tell the user exactly this:

- to try again, open a new chat and paste the **same message they started with**, including the link to these instructions. Quote it back to them so they can copy it;
- if it keeps failing, send the full error message to whoever shared the setup with them.

**Don't** suggest `/canonical-ux-review:setup` (it only exists once the plugin is installed). **Don't** describe any other way to install, such as searching for the plugin in VS Code's plugin browser. It isn't listed there, and other routes install the wrong version.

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

Look for them only directly inside these folders. Do not search subfolders except the listed profile folders. Folder names are case-sensitive on Linux and macOS (`Code`, with a capital C).

- All systems: `~/.copilot/agents/` (and `$COPILOT_HOME/agents/` if `COPILOT_HOME` is set)
- Linux: `~/.config/Code/User/prompts/`, `~/.config/Code/User/profiles/<any>/prompts/`, and the same under `~/.config/Code - Insiders/`
- macOS: `~/Library/Application Support/Code/User/prompts/`, `~/Library/Application Support/Code/User/profiles/<any>/prompts/`, and the same under `Code - Insiders`
- Windows: `%APPDATA%\Code\User\prompts\`, `%APPDATA%\Code\User\profiles\<any>\prompts\`, and the same under `Code - Insiders`

**Run the search script for the user's system exactly as written.** Don't retype the folder paths yourself, because a small typo makes old copies invisible. Each script prints every folder it checked, then one line per file it found: the full path, the file's `name:` line, and its SHA-256 fingerprint. The fingerprint ignores Windows line endings (carriage-return characters), so a copy made on Windows matches its original.

Linux and macOS (it runs in `bash` even if the terminal uses `zsh`):

```bash
bash <<'UXR_SEARCH'
fp() { tr -d '\r' < "$1" | { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; } | cut -d' ' -f1; }
for d in "$HOME/.copilot/agents" ${COPILOT_HOME:+"$COPILOT_HOME/agents"} \
  "$HOME/.config/Code/User/prompts" "$HOME/.config/Code - Insiders/User/prompts" \
  "$HOME/.config/Code/User/profiles/"*/prompts "$HOME/.config/Code - Insiders/User/profiles/"*/prompts \
  "$HOME/Library/Application Support/Code/User/prompts" "$HOME/Library/Application Support/Code - Insiders/User/prompts" \
  "$HOME/Library/Application Support/Code/User/profiles/"*/prompts "$HOME/Library/Application Support/Code - Insiders/User/profiles/"*/prompts; do
  [ -d "$d" ] || continue
  echo "CHECKED: $d"
  for n in ux-review-orchestrator uac-reviewer crisp-reviewer enterprise-pillar-reviewer early-stage-reviewer high-fidelity-reviewer; do
    f="$d/$n.agent.md"
    [ -f "$f" ] && printf 'FOUND: %s | %s | %s\n' "$f" "$(grep -m1 '^name:' "$f" | tr -d '\r')" "$(fp "$f")"
  done
done
echo "SEARCH COMPLETE"
UXR_SEARCH
```

Windows (PowerShell):

```powershell
$names = 'ux-review-orchestrator','uac-reviewer','crisp-reviewer','enterprise-pillar-reviewer','early-stage-reviewer','high-fidelity-reviewer'
$dirs = @("$HOME\.copilot\agents")
if ($env:COPILOT_HOME) { $dirs += "$env:COPILOT_HOME\agents" }
foreach ($v in 'Code', 'Code - Insiders') {
  $dirs += "$env:APPDATA\$v\User\prompts"
  $dirs += Get-ChildItem -LiteralPath "$env:APPDATA\$v\User\profiles" -Directory -ErrorAction SilentlyContinue | ForEach-Object { Join-Path $_.FullName 'prompts' }
}
foreach ($d in $dirs) {
  if (-not (Test-Path -LiteralPath $d -PathType Container)) { continue }
  "CHECKED: $d"
  foreach ($n in $names) {
    $f = Join-Path $d "$n.agent.md"
    if (Test-Path -LiteralPath $f -PathType Leaf) {
      $text = [IO.File]::ReadAllText($f) -replace "`r", ""
      $hash = -join ([Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::UTF8.GetBytes($text)) | ForEach-Object { $_.ToString('x2') })
      $nameLine = (Select-String -LiteralPath $f -Pattern '^name:' | Select-Object -First 1).Line
      "FOUND: $f | $nameLine | $hash"
    }
  }
}
"SEARCH COMPLETE"
```

If the script doesn't print `SEARCH COMPLETE`, or fails, don't report "no old copies". Tell the user the search didn't finish, leave everything in place, and continue with Step 2b.

A file is a **candidate** only if **both** its file name is in the table and its frontmatter `name:` matches the expected value. Ignore anything else, even if the name looks similar.

**Classify each candidate by its content.** A candidate is an **unmodified copy** if its fingerprint matches one of the released versions listed below for that file name. It also counts if its content is identical, ignoring carriage returns, to the same file in the installed plugin's `agents/` folder. Everything else, including any file you couldn't fingerprint, is **possibly customised**.

| File name | Fingerprints of released versions |
|-----------|-----------------------------------|
| `ux-review-orchestrator.agent.md` | `1e1edf88758a292b3c95c8d979854bbebc1ac24ab4e60bb7132ebff3d51fa8ea`, `814a2787b233b3c3471fe6ffce2b3b6130a0be0168e4172a927364b3ebbad872` |
| `uac-reviewer.agent.md` | `08bc35454a121cda23e392708ca2716ea87bf85671a72e9d0befe57a946550ba`, `e38fb9fafa2636f8ddae39de50c1178266c74bf2468cac9e6c42686ae2afe2b8` |
| `crisp-reviewer.agent.md` | `1b9bafb09b5e77480b47df711fe2300b848dfe2e3810bbaca93fb78d9817da02`, `30ebc79c61a7431b4a65f8314068500b080588ea93dbd2306002e334870bede3` |
| `enterprise-pillar-reviewer.agent.md` | `2895097eb2c0f0816d1131708f31906439c37767a4867ac45724db7f6f52c4f3`, `532a6f82442301c74b61b849b335603d2e4547f21d5d1b17766c0c3ba54fdd81` |
| `early-stage-reviewer.agent.md` | `1c2083357bda670033f63ab4cf24372330ac4c9159b7d166076eaf92499fcb60`, `44381ac25abea629467298437fd13d4d411048366047425917a5039082a32a40` |
| `high-fidelity-reviewer.agent.md` | `504fe119d918674be87f89b8b2f187bf08d0d59404893694fba5da376ed150ef`, `f9757b8abdd40f6a76e878105fc7289934a3c1427748f31adceaa036b139579e` |

**If the plugin did not pass Step 1c,** list any candidates found, explain that they stay in place until the plugin is working (because they may be the user's only working agents), and continue with Step 2b. Do not delete or move anything.

**If the plugin passed Step 1c:**

- **No candidates:** say so and move on.
- **Unmodified copies:** list every full path. Explain that each is an exact copy of a released version, so nothing is lost by removing it, and that removing them is recommended because VS Code is deprecating the old install method. Repeat that their reviews are not affected. Ask for permission. If they agree, delete each file individually, then confirm each one is gone. If they decline, explain that old copies may override the plugin's agents and move on.
- **Possibly customised copies:** list them separately. Explain that each one differs from every released version, so it may contain the user's own changes, or come from an older version that wasn't released here. **Keep them by default.** Explain that keeping them may show a second, older **UX Review** in the agent picker. Offer to move them to a backup folder, which keeps their content but stops VS Code from loading them. Only move them if the user explicitly agrees:
  - Create `UX Review agent backup <YYYY-MM-DD>` in the user's home folder, or add `-2`, `-3`, and so on if it already exists. Never put it inside any of the folders listed above.
  - Move each file into it individually. If two files have the same name, put them in separate subfolders named after where they came from (for example `prompts` and `copilot-agents`).
  - Confirm each file arrived in the backup folder and is gone from its original folder, and tell the user where the backup is.

If the user mentions a cloned or downloaded copy of the old repository, tell them it is no longer used and they can keep it. If they want to delete it themselves, suggest they first move any `design-reviews/` folder inside it somewhere safe. Do not delete it for them.

## Step 2b: Reload VS Code if needed

Ask for a reload if you installed or switched on the plugin during this chat, or removed or moved old copies in Step 2. Otherwise, skip to Step 3.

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
- Old copies: removed, moved to a backup folder (with its location), kept because they may be customised, kept because the plugin isn't confirmed yet, or none found
- Figma connected (with account name)
- Jira connected, skipped, or needs attention
- Folder for reviews

Then explain how to start the first review:

1. Open a new chat.
2. Pick **UX Review** in the agent picker.
3. Paste the Figma link to the frame, section, or page, plus a Jira ticket link if they have one.
4. Answer the agent's questions about review type and fidelity.

If anything still needs attention, say exactly what. If the plugin is installed, tell them they can run `/canonical-ux-review:setup` again at any time. If it isn't, follow "If setup stops before the plugin is installed".
