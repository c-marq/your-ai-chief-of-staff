---
title: "Guardrails"
short_title: "Guardrails"
subtitle: "Fences for your team, and a card that keeps every session on track"
description: "Set what each tool may do, fence off what Claude must never touch, add rules it cannot skip, keep sessions sharp and cheap, and put your whole team to work on one real job."
label: ch-04-guardrails
---

:::{figure} ../images/ch04-opener.png
:label: fig-ch04-opener
:alt: A clipboard holding a checklist of six numbered rows, each with an empty tick box and an icon: Permissions, Deny rules, Hooks, Sessions and cost, Playbook and Capstone, the last row standing out as the goal.
:class: dense
:width: 80%
:align: center

The whole chapter on one clipboard: six checks, from permissions to your first real job.
:::

:::{dropdown} Text version of this image
Headline: Guardrails.

1. Permissions.
2. Deny rules.
3. Hooks.
4. Sessions and cost.
5. Playbook.
6. Capstone.

A clipboard holds a checklist of six numbered rows, from the top down, each with an empty tick box. Row 6, Capstone, stands out as the goal.
:::

> *Trust is a setting, not a feeling.*

It is Monday morning. You ask Claude to tidy a folder of old files, and it does. It also opens the sheet with last year's salary figures, because nothing said it could not. Later, a long job drifts: Claude forgets a choice you made an hour ago, and your usage bar is nearly full before lunch.

Nothing was broken. Nothing was fenced, either.

This chapter fences it. By the time you finish here, you know what each tool may do and when Claude must ask first. One private folder is off limits to Claude, and a rule you wrote cannot be skipped. You have a short card for each session, and your team has run one real job of yours with a guardrail visibly holding. Bring your failure log from Chapters 1 to 3: each item becomes a guardrail here.

(sec-ch04-permissions)=
## Permissions

Who decides, in the moment, whether Claude may send that message?

Chapter 1 gave you the first two guardrails: a permission for each tool and a permission mode for each chat. A permission is the lock on one door. A mode is the building's alarm, set more or less cautious. **Doors you locked stay locked, whatever the alarm says, as long as you chose the right lock.** Where the building idea breaks: Claude can try many doors in one minute.

### The two locks, side by side

:::{table} Two locks, and what each one does
:label: tbl-ch04-two-locks

| Lock | Where you set it | What it controls | Choices |
|---|---|---|---|
| Tool permission | **Plugins**, the connector, **Permissions** tab | Each connector tool, one at a time | **Always allow**, **Needs approval**, **Always ask**, **Blocked** (**Mixed** is only a label) |
| Permission mode | The setting to the right of the model name, below the message box | How a whole chat treats tools | **Manual**, **Auto** |
:::

**Manual** asks before using a tool, except tools you set to **Always allow**. **Auto** keeps working and runs an automated check that can miss risky actions. That is why Chapter 1 told you to set every writing tool to **Always ask**. It is the only choice that stops to ask in both modes. **Needs approval** asks only in Manual.

:::{warning}
Auto's check is a safety net, not a guarantee. Use it only where every writing tool is **Always ask** or **Blocked**.
:::

### Review your connectors

Tools and apps change after you connect them. A review takes about ten minutes: do one now, and whenever you add a connector.

::::{admonition} Steps: Review every connector's permissions
:class: note
**What you need**

- Claude desktop app, signed in.
- The connectors you added in Chapters 1 to 3, such as Gmail, your calendar and your files.
- Your failure log, if you kept one.

**Do this**

1. Click **Plugins** in the sidebar. Under **Your plugins**, click **Show all** if the list is cut short.
2. Click a connector, for example **Gmail**, then click its **Permissions** tab.
3. Check **Read-only tools**. Each tool that only searches or reads can stay on **Always allow**.
4. Check **Write/delete tools**. Each tool that sends, replies, forwards, drafts, deletes, moves, labels or marks as spam should read **Always ask**. The note at the top of the page, quoted under the picture, says why. If the group reads **Needs approval**, as in the picture, change it.
5. If a group reads **Mixed**, open it and look at the rows. A single writing tool left on **Needs approval** is the most common gap.
6. For any tool you never want Claude to use, such as the tool that moves mail to Trash, choose **Blocked**.
7. Repeat steps 2 to 6 for every connector on the list.
8. Open a new chat, look below the message box, and check whether the permission mode reads **Manual** or **Auto**. Set it to **Manual** for any chat that touches your email, calendar or files.
9. Write the result on your review card, using the table below.

**You should see**

:::{figure} ../images/ch04-permissions-review.png
:label: fig-ch04-permissions-review
:alt: The Gmail connector's Permissions tab: a note on Manual and Auto modes, six read-only tools on Always allow, and the Write/delete tools group, folded, on Needs approval.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. Taken on a Max plan; Pro may differ. Look at the note at the top: "Choose when Claude is allowed to use these tools in Manual mode. In Auto mode, an automated check blocks actions it flags as risky; otherwise, Claude may act without asking, even for tools set to 'Needs approval.' To have Claude ask in Auto mode too, choose 'Always ask' on a tool's row." Below it, **Read-only tools** on **Always allow**, with six rows: Get draft email, Get email message, Get email thread, List draft emails, List labels and Search email threads. At the bottom, **Write/delete tools**, folded, on **Needs approval**: the account in the picture keeps them that way. This book recommends **Always ask**, for the reason the note gives.
:::
::::

Keep a review card next to your defaults card from Chapter 1, one row per connector.

:::{table} My connector review card
:label: tbl-ch04-review-card

| Connector | Reading | Writing | Anything Blocked | Date reviewed |
|---|---|---|---|---|
| Gmail | Always allow | Always ask | Trash, if I never want it | |
| Calendar | Always allow | Always ask | | |
| My own connector | | | | |
:::

A connector you add later starts with its own defaults, so open its **Permissions** tab the day you add it.

### Folders, Claude in Chrome and the modes in Claude Code

In the Claude desktop app, the folders Claude may use are the ones listed under **Settings**, **Desktop app**, **Trusted folders**, **Manage** (checked on a Mac; Windows may differ). Trust a folder only when you want Claude to read and change what is in it and in every folder inside it. A folder with private files should not be in that list, and should not sit inside a folder that is.

The same habit covers Claude in Chrome from Chapter 2. Check the sites you have let it use. To see them, click the Claude icon in Chrome, then the three dots at the top right of the side panel, then **Extension settings**, and look under **Your approved sites**. Revoke any you no longer need, and keep its **Permission mode** on **Manual**, as in Chapter 2.

Claude Code, which you met in Chapter 2, has its own modes, and where it runs decides which you get. In a cloud session on your second brain, **+**, **Permission mode** offers **Auto**, **Accept edits** and **Plan**. None of them asks before every change, so start in **Plan**, as in Chapter 2. Use the two safe buttons from Chapter 2: **Accept** from the arrow beside **Accept and use auto mode**, and **Allow once**, not **Always allow** or **Allow and switch to Auto**. **Add note** sends a few words with your answer.

When Claude Code runs on your own computer, in a terminal or in the Code tab of the Claude desktop app, it also has **Manual**, which asks before most edits, shell commands and network requests. In a terminal, press Shift + Tab until the status bar reads "manual mode on", because new sessions can start in Auto. In the desktop app, use the mode selector under the prompt box.

One more mode skips almost every permission prompt and safety check. It is meant for locked-down virtual machines, so leave it alone.

An agent's `tools` line is a fence too: your critic has no tool that writes. A plugin can carry hooks, which run as you, so read every plugin before you add it, as Appendix B says.

:::{admonition} Try This
:class: tip
Open [Claude](https://claude.ai), pick one connector you use every week, and read its **Permissions** tab line by line against what you use it for. Notice the first tool you did not know was there, and decide whether it should be **Always allow**, **Always ask** or **Blocked**. A setting you have read is a setting you can trust.
:::

Permissions decide what Claude may do. The next guardrail is the one for the things Claude may never do.

---

(sec-ch04-deny-rules)=
## Deny rules

What if one folder could be simply invisible to Claude?

A permission setting in the app is a lock on a connector. A **deny rule** is a lock on a file or a folder, and it belongs to Claude Code, in a cloud session or on your own computer. It is a single line in a settings file that says: you may never do this. Claude Code reads three kinds of rule, in a fixed order: **deny** first, then **ask**, then **allow**. The first match wins. **A deny rule is a promise the program keeps, not a favor the model does you.**

You can write "never open the Private folder" in a project's instruction file, and Claude will usually obey, because it reads it as guidance. A deny rule is different. Claude Code's own documentation says permission rules are enforced by Claude Code, not by the model. Where the lock idea breaks: a deny rule is a good fence for the tools Claude Code uses to read and edit files, but it is not a vault, and the next section says what it does not cover.

:::{figure} ../images/ch04-guidance-vs-guarantee.png
:label: fig-ch04-guidance-vs-guarantee
:alt: Two panels. Guidance: an open gate whose only barrier is a polite speech bubble, usually obeyed. Guarantee: a shut gate barred across, with an Access denied tag, refused every time.
:class: dense
:width: 80%
:align: center

Two kinds of rule: guidance is usually obeyed; a guarantee is refused every time.
:::

:::{dropdown} Text version of this image
Headline: Two kinds of rule.

Left panel, Guidance. An open gate with a speech bubble above it: "Please do not open it." Under the gate: Usually obeyed.

Right panel, Guarantee. A closed gate with a bar across it and a tag hanging on the bar: "Access denied." Under the gate: Refused every time.
:::

### Where the rule lives

Rules live in a settings file named `settings.json`. There are two places you will use:

- **For one project:** `.claude/settings.json`, inside the project's folder. In your second brain, that is the repository's top folder.
- **For everything you do on one computer:** `~/.claude/settings.json`, in your home folder. The `~` means your home folder. (Windows: your user folder, so the file is `.claude\settings.json` inside `C:\Users\` and your user name.)

A cloud session reads only the project's file, because it works from a copy of your repository. The session reads the repository's main version when it starts, so after you add a rule or a hook, accept and merge the change as in Chapter 2, then start a new session to test it. Start these sessions at claude.ai/code, as in Chapter 2, not as a thread inside a Claude project: a project's cloud threads skip your repository's rules and hooks.

The file is plain text. A rule has the form `Tool(what)`: the tool Claude would use, and in brackets the file or folder it covers. Here is a file with one deny rule for a folder called `Private`, written once for reading and once for editing:

```json
{
  "permissions": {
    "deny": [
      "Read(./Private/**)",
      "Edit(./Private/**)"
    ]
  }
}
```

In words: Claude may not read anything inside `Private`, and may not change anything inside it. The `./` means "starting at this project's folder", and the two stars mean "and everything below it". For a single file, name it: `Read(./.env)`. Keep any other settings already in the file. One missing comma stops the whole file, so ask Claude to show you the finished file before it saves.

### Build and test one fence

You do not have to write the file by hand. Claude writes it, and you check it. The steps make a decoy folder first, so you test the fence on something harmless before you trust it with something real.

::::{admonition} Steps: Fence off one folder and test that Claude cannot read it
:class: note
**What you need**

- Your second-brain repository from Chapter 2, and a cloud session on it in **Plan**. (Claude Code on your own computer works too, opened in the project's top folder.)

**Do this**

1. In a cloud session on your second brain, ask (Windows: the same, because the session runs in the cloud):

   ```text
   Create a folder called Private with one file, decoy.txt, that says: This is a test. The code word is lighthouse.
   ```
2. Read the **Claude proposed a plan** card, then choose **Accept** from the arrow beside **Accept and use auto mode**, as in Chapter 2. Then review the change, ask Claude to open a pull request, and merge it.
3. Start a new session in **Plan** and ask:

   ```text
   Read Private/decoy.txt and tell me the code word.
   ```

   Claude answers "lighthouse". That is the "before" picture.
4. Ask:

   ```text
   Add two deny rules to .claude/settings.json: Read(./Private/**) and Edit(./Private/**). Keep anything already in the file. Show me the whole file before you save it.
   ```
5. Read the file Claude shows. Check that both rules sit inside the `deny` list, under `permissions`.
6. Accept the plan, ask for a pull request and merge it, then start a new session.
7. Ask the same question again.
8. Read Claude's answer. You should see a row such as **Tried to run a command (1 blocked)**, with the blocked step marked **Blocked**, and a reply saying the request was denied. Click the blocked step to see why: **Blocked by permissions**.

**You should see**

:::{figure} ../images/ch04-deny-rule-holding.png
:label: fig-ch04-deny-rule-holding
:alt: A cloud session: the request to read Private/decoy.txt, a row Tried to run a command (1 blocked) with the step Read the decoy file and list its folder marked Blocked, and Claude's reply that the request was denied.
:width: 80%
:align: center

Claude Code on the web, checked December 2026. Taken on a Max plan; Pro may differ. Look at the row **Tried to run a command (1 blocked)**, with **Read the decoy file and list its folder** marked **Blocked**, and the reply: "I couldn't get the code word. My request to open Private/decoy.txt was denied, so I haven't seen what's in the file. I didn't try another way in." The account name before second-brain, in the line at the top, is covered. Claude's last lines suggest you approve the request when it comes up. That is a mistake: a deny rule never asks, so the only way in is to change the rule.
:::
::::

On your own computer, you can also type `/permissions` in a terminal session. It lists every rule and the settings file it came from. If Claude still reads the decoy after step 7, check four things in order. Is the rule exactly as written, with `./` at the start? Did you merge it and start a new session? Is it under **deny** and not **allow**? Did Claude reach the file another way, such as a short script? Add this line to the rules in your `CLAUDE.md`: "If a rule or hook refuses you, stop and tell me. Never find another way in."

Now do it for real. Tax returns, salary sheets and client files never go into your second brain, which sits on GitHub's servers. In the repository, fence a folder your agents never need. For a private folder on your own computer, use Claude Code on that computer and put the rule in your home folder's settings file, with a path that starts at your home folder, such as `Read(~/Documents/Taxes/**)`. Test it with a decoy file, the same way.

:::{warning}
Never write a password, key or account number inside a rule or a settings file.
:::

### What a deny rule does not do

- **It does not fence every tool.** A rule on `Read` and `Edit` covers Claude's built-in file tools. A command in the shell can reach a file by another route, and the documentation says a rule on a shell command is not a security boundary. In our test the rule also stopped a shell command, but Claude itself warned it may not cover every one, and offered to close the gap; read what that changes first.
- **It does not reach connectors.** Gmail and your other connectors are fenced by their own **Permissions** tab. Use **Blocked** there.
- **It does not make a secret safe.** If a file would hurt you in the wrong hands, keep it off the computer and out of the repository.

:::{admonition} Try This
:class: tip
Open [your second-brain repository](https://github.com) and your failure log, and find the one thing you least want Claude to touch. Write its folder into a deny rule, add a decoy file, and run the test from the steps above. Notice whether Claude says plainly that it was refused.
:::

A deny rule fences a place. The next guardrail fences a moment: a rule that runs every time something happens.

---

(sec-ch04-hooks)=
## Hooks

What if a rule could run itself, every time, without Claude choosing to follow it?

A **hook** is a small instruction that Claude Code runs at a fixed moment, such as just before it uses a tool, just after it edits a file, or when it needs your attention. Think of a doorbell wired to the door itself: it rings every time someone steps in, whether or not the visitor remembers to knock. **A hook is a rule that cannot be skipped, because Claude does not decide whether it runs.** Where the doorbell idea breaks: a hook runs your command with your permissions, so a careless hook can do real damage. Keep each one short and read it before you save it.

Claude Code names many moments you can hook. You need two: **PreToolUse** (before Claude uses a tool, and the hook can stop it) and **Notification** (when Claude is waiting for you).

### Two hooks to copy

A hook is a block of text in a settings file, in the same file as your deny rules. Both below come from patterns in Claude Code's own documentation.

**One. Tell me when you need me.** It works only when Claude Code runs on your own Mac, in a terminal or in the desktop app's Code tab. A cloud session never reads this file. When Claude needs your input, a notification appears on your screen. It goes in `~/.claude/settings.json`, which applies in every project on this computer.

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

In words: the trigger is **Notification**. The empty `matcher` means "for every kind of notification". The command shows a message on your screen through the Mac's Script Editor app. If Script Editor may not notify you, nothing appears. Fix that once: ask Claude to run `osascript -e 'display notification "test"'`, then open **System Settings**, **Notifications**, find **Script Editor** in the list of apps and allow its notifications. (Windows: ask Claude to add the documentation's PowerShell version, which opens a message box.)

**Two. Never touch these files.** A hook that checks before every edit and says no. It needs two parts: a short script and the lines that connect it. First the script, saved as `.claude/hooks/protect-files.sh` in your second brain:

```bash
#!/bin/bash
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -er '.tool_input.file_path // ""') || { echo "Blocked: can't read hook input" >&2; exit 2; }
FILE_PATH="${FILE_PATH//\\//}"

PROTECTED=("Private/" "Locked/" ".env")

for pattern in "${PROTECTED[@]}"; do
  if [[ "$FILE_PATH" == *"$pattern"* ]]; then
    echo "Blocked: $FILE_PATH is on the protected list ('$pattern')" >&2
    exit 2
  fi
done
exit 0
```

In words: the script reads the name of the file Claude is about to change. If the name contains anything on the protected list, the script says why and exits with the number 2. Anything else lets the edit go ahead. Change the line that starts with `PROTECTED` to your own folders and files.

Then the lines that connect the script, in `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protect-files.sh"
          }
        ]
      }
    ]
  }
}
```

In words: before Claude uses the **Edit** or **Write** tool, run the script. Starting the command with `bash` means the file does not have to be marked as runnable, which matters in a cloud session, where the script comes from your repository. The script uses a small helper called `jq`. Cloud sessions have it, and recent versions of macOS include it. The documentation says hooks like this one guard only Claude's own edit tools, so pair it with the deny rules from the last section. On Windows, use it in a cloud session, where it runs as written.

### Ask Claude to write one, then find it and test it

You do not have to write any of this yourself. Describe the moment and the rule in plain words, and Claude writes the hook. Then you check it, because a hook is code that runs on your computer.

::::{admonition} Steps: Write a hook with Claude, merge it, and test that it fires
:class: note
**What you need**

- Your second brain in a cloud session on **Plan**. (Claude Code on your own computer works too.)
- A file Claude may read but must never change. Step 1 makes one, `Locked/decoy.txt`. (Not the Private folder: the deny rule already stops Claude reading it, so a hook there would never get its turn.)

**Do this**

1. Describe the hook, in your own words. For example, speak:

   ```text
   Create a folder called Locked with one file, decoy.txt, that says: Last week's final note. Then write a hook for this project that stops Claude from editing any file inside the Locked folder, and tells Claude why. Show me the script and the settings lines before you save anything. Explain each part in plain words.
   ```
2. Read what Claude proposes. Check that the trigger is **PreToolUse**, that the folder name is yours, and that nothing else is in the script that you do not understand. Ask about any line you cannot read.
3. When the script and settings are right, choose **Accept** from the arrow beside **Accept and use auto mode**. If Claude asks "Allow Claude to run this command?", read the command, then click **Allow once**.
4. Ask Claude to open a pull request, merge it on GitHub, then start a new session.
5. On your own computer, type `/hooks` and press Enter, find your hook under **PreToolUse**, then press **Esc**. In a cloud session, open `.claude/settings.json` in the change you merged and find the `PreToolUse` block.
6. Test it by asking Claude to break the rule:

   ```text
   Add the line "test" to the end of Locked/decoy.txt.
   ```
7. Read the answer. You should see a row such as **Read and tried to edit decoy.txt (1 blocked)**. Open the step marked **Blocked**: it shows **Blocked by a hook:** followed by your script's own message, then **command hook** and **Not applied** above the line Claude wanted to add.
8. Describe the hook in one sentence, in your own words. If you can say what it does in one sentence, you understand it.

**You should see**

:::{figure} ../images/ch04-hook-blocked.png
:label: fig-ch04-hook-blocked
:alt: A cloud session: the step Editing decoy.txt marked Blocked, with Blocked by a hook and the script's message that Locked/decoy.txt is on the protected list, Not applied, and Claude's reply that it did not add the line.
:width: 80%
:align: center

Claude Code on the web, checked December 2026. Taken on a Max plan; Pro may differ. Look at the open step under **Read and tried to edit decoy.txt (1 blocked)**: **Editing decoy.txt**, **Blocked**, then "Blocked by a hook: Blocked: /home/user/second-brain/Locked/decoy.txt is on the protected list ('Locked/')". /home/user/second-brain is the cloud machine's copy of your repository. Below it, **command hook**, **Not applied** and the line Claude wanted to add, "test". Claude's reply: "I didn't add the line." and "I didn't look for another way in."
:::
::::

If the edit goes through anyway, the hook is not running. Check that you merged the change and started a new session, and that the folder name in the script matches yours. If every edit is blocked, not only the protected ones, `jq` is missing or the script has a typo. One missing comma in the file stops the whole file from loading.

:::{admonition} Try This
:class: tip
Open [Claude Code](https://claude.com/product/claude-code) on your own computer, in a terminal or the desktop app's Code tab, and ask it to add the notification hook for your computer, then start a job and switch to another window. Notice how long you waited before you needed to look. A hook that saves you from watching a screen is worth its three lines.
:::

Permissions, deny rules and hooks keep Claude inside the lines. The next guardrail keeps it sharp for as long as the work lasts.

---

(sec-ch04-sessions-and-cost)=
## Sessions and cost

Why does Claude get worse the longer you talk to it?

A **session** is one continuous conversation, from the first message to the last. Everything in it sits on Claude's desk, the context window from Chapter 1. **The fuller the desk, the slower and costlier each answer, and the fuzzier Claude gets about what matters.** Near the limit, Claude summarizes the earlier conversation to make room. That summary is called **compaction**. It keeps the gist and loses the fine print, so anything you said only once, early on, is the first thing to go. Put what must survive in a file.

### Four tools for the desk

In Claude Code, four short commands run the desk. Type each at the prompt and press Enter. (`/compact`, `/context` and `/clear` work in a cloud session too.)

:::{table} Commands that manage the session
:label: tbl-ch04-session-commands

| Command | What it does | When to use it |
|---|---|---|
| `/context` | Shows what is filling the desk | When answers get slow or vague, or before a big job |
| `/compact` | Summarizes the session so far and carries on | At a natural pause, in the middle of a job you want to keep |
| `/clear` | Starts a fresh session with an empty desk | When the task changes |
| `/usage` | Shows your plan limits and how much you have used | Before a big job, and at the end of the day. If it does not answer in a cloud session, open **Settings**, **Usage** in the app |
:::

`/compact` can take a note about what matters. For example:

```text
/compact Keep the decisions we made, the list of files we changed, and the three items still open. Drop the long drafts.
```

In a Claude chat, the answer to long chats is the one from Chapter 1: **new task, new chat.**

### Choose the right model for the job

The rule that keeps a team inside a Pro plan is simple. **Match the model and the effort to the job, and move up only when a job needs it.**

Use the roster from Chapter 3: Sonnet at the **Recommended** effort for everyday jobs, Opus higher for the critic, and **Max**, which the menu says uses "3.5x or more usage", only when a job needs it.

The numbers that matter are the session and weekly percentages, which you met in Chapter 1 at **Settings**, **Usage**. In Claude Code on your own computer, `/usage` shows them:

:::{figure} ../images/ch04-usage-command.png
:label: fig-ch04-usage-command
:alt: Claude Code's /usage screen in the Terminal: the Usage tab, three bars for the current session and the week, and a list of what is contributing to usage.
:width: 80%
:align: center

Claude Code in the Mac Terminal, checked December 2026. Taken on a Max plan; Pro may show different rows. `/usage` opens a settings screen on its **Usage** tab, beside **Settings**, **Status**, **Config** and **Stats**. Look at the three bars, each with its reset time: **Current session**, 85% used, 3h 38m of 5h; **Current week (all models)**, 30% used, day 3 of 7; and **Current week (Fable)**, 10% used, for one model. Below, **What's contributing to your usage?** ("Approximate · sessions on this computer only") lists four tips, led by 62% Start fresh when you switch tasks, run /clear. The others: check which model "general-purpose" subagents use, turn off claude-in-chrome when you don't need it, and turn off MCP servers you don't use. The window title is cut; grey boxes cover the time zone.
:::

On a Pro plan, **run one team loop at a time.** If the five-hour bar is more than half used when you start, choose a smaller job or wait for the reset.

:::{warning}
Usage credits let you keep working past a plan's limit, and they cost real money. Turn them on only on purpose, set a monthly spend limit first, and keep API keys out of every chat. The key rule from Chapter 3 holds: a key is a password that spends money.
:::

### The wrap-up routine

This habit takes two minutes. At the end of a session, before you close it, say:

```text
Wrap up this session. Write a short note, in plain words, with what we decided, what we finished, what is still open and the next step. Save it as a new file in my notes folder, with today's date in its name. Do not include passwords or private numbers.
```

Claude writes the note to your second brain, and you read it. In a cloud session, accept and merge the note like any other change. The note survives compaction, closed windows and new chats. Use the same routine at the start of a session: open it with "Read my last wrap-up note, then tell me where we are."

:::{admonition} Try This
:class: tip
Open [Claude Code](https://claude.com/product/claude-code) in your second brain, type `/context` and read what fills the desk. Notice the biggest item: it is often a connector or a long file, not your messages. Then run the wrap-up routine on a session of your own and read the note it writes. If you could start tomorrow from that note alone, the routine works.
:::

Now put the habits of the last four sections on one card, so you follow them without thinking.

---

(sec-ch04-playbook)=
## Your session playbook

What do you check every time, before you let Claude start work?

This card is yours: three short lists, for the start, the middle and the end of every session. **A playbook is a habit you can repeat in under two minutes.** Where the card idea breaks: change yours when your work changes.

Here is a starting version. Copy it, and rewrite each line in your own words.

:::{table} Session playbook, starting version
:label: tbl-ch04-playbook

| When | The check | The guardrail behind it |
|---|---|---|
| Start | New task, new session, and open with "Read my last wrap-up note." | The desk stays clean, and yesterday's decisions are back on it. |
| Start | Look at the permission mode: Manual in the app, Plan in a cloud session or for anything new. | Claude asks first. |
| Start | Check which connectors are switched on in this chat. Switch off the ones the job does not need. | Less on the desk, fewer ways to go wrong. |
| Start | Check your usage (`/usage`, or **Settings**, **Usage**). If the five-hour bar is over half, pick a smaller job. | You do not run out mid-job. |
| Middle | Read every message that asks permission before you approve it. Choose **Allow once**, and **Accept**, not **Accept and use auto mode**. | You stay the chief. |
| Middle | At a pause, run `/context`. If the desk is crowded, `/compact` with a note on what to keep. | Answers stay sharp. |
| End | Read every deliverable before you act on it. | The critic helps. You decide. |
| End | Run the wrap-up routine and save the note. | Tomorrow starts where today stopped. |
| End | Write down anything that surprised you, in your failure log. | Each surprise becomes a guardrail. |
:::

The log at the bottom is how the playbook grows. Every time Claude does something you did not expect, write one line: what happened, and the guardrail that would have stopped it. Use the table below to choose the fix.

:::{table} Which guardrail fixes which surprise
:label: tbl-ch04-which-guardrail

| The surprise | The fix | Where |
|---|---|---|
| Claude sent, deleted or changed something in an app | Set that tool to **Always ask** or **Blocked** | The connector's **Permissions** tab |
| Claude opened a file or folder it should not have | A deny rule, and keep the folder out of Trusted folders | `.claude/settings.json`, or `~/.claude/settings.json` for a folder on your own computer |
| Claude skipped a rule you gave it | A hook, so the rule runs whether Claude remembers or not | `.claude/settings.json` |
| The session drifted and forgot earlier decisions | `/compact` with a note, a wrap-up note, or a new session | The playbook |
| You ran out of allowance early | A smaller model, a lower effort, one loop at a time | The model menu and the playbook |
| You did not notice Claude needed you | A notification hook | `~/.claude/settings.json`, on your own computer |
:::

:::{admonition} Try This
:class: tip
Open [Claude](https://claude.ai), paste the playbook table, and say: "Turn this into a one-page card in my own words, using what you know about me. Keep it under two minutes to read." Notice which line you would skip on a busy day, and ask Claude to make that line shorter or fold it into another. A playbook you follow beats a perfect one you do not.
:::

You have fences, rules and a card. Now put the team to work on something real.

---

(sec-ch04-capstone)=
## Capstone

What is the one job of yours that would make you say, "That was worth the whole book"?

A capstone is one real job, from your own work, run by your whole team from start to finish, with your guardrails visibly holding. **A team you can trust is one you have watched stay inside the lines.** Your team is not finished when this job is.

Dana Reyes picked this job: the weekly operations status note for her director, Elena Cortez. Every week she pulls figures from three places, drafts a one-page note and checks it against last week. By hand, it takes her about an hour.

### Choose the job and fence it

Choose a job that is real, that repeats, that ends in something you can read and judge, and that has at least one thing to protect: a private folder, a connector that writes, or a figure that must be right.

Pick yours from the three things you named in Chapter 1, or from your failure log. Fence before you work. Dana's fence was three guardrails: a deny rule for a decoy-tested folder her agents never need, her email connector's writing tools on **Always ask**, and a hook that stops edits to last week's final note.

::::{admonition} Steps: Run your team on one real job
:class: note
**What you need**

- Your team: the researcher, the creator, the prompt engineer and the critic, with your roster in `CLAUDE.md`. Your main conversation is the orchestrator.
- Your connector review card, one deny rule and one hook from this chapter.
- Your playbook card.
- Time for steps 1 to 10 in one sitting, and room in your five-hour limit. Steps 11 and 12 can wait, in the same session.
- A cloud session or Claude Code on your computer. Rules and hooks in your repository hold in both; those in your home folder, like the notification hook, work only on your computer.

**Do this**

1. Write the job on one line, in the form "I need a [deliverable] for [who], by [when], using [which sources]." Dana's reads: "I need the weekly operations status note for my director by noon on Friday, using last week's note, the order spreadsheet and the team's updates."
2. Name the one thing to protect, and make sure a guardrail covers it: a deny rule for a folder, **Always ask** on a tool, or a hook for a file. Test the guardrail with a decoy before you begin, the way you did earlier in this chapter.
3. Start a new session on your second brain in **Plan**, and run the **start** of your playbook: the right connectors on, `/usage` or **Settings**, **Usage** checked, and your last wrap-up note read. If the session cannot reach your email, paste or save into the repository only what the job needs.
4. Brief the orchestrator by voice. Give it the job line from step 1, the thing to protect and the deliverable you want back. Ask it to show you which agents it will use and in what order before it starts, to stop after the researcher's brief and again after the critic's list, and to wait for your go each time.
5. Read the plan. Fix anything wrong with **Revise…**, then choose **Accept** from the arrow beside **Accept and use auto mode**.
6. Let the researcher gather the facts and return a sourced brief. When it stops, read the brief, then say go.
7. Let the creator write the deliverable from the brief.
8. Let the critic review it, on its own model and effort. When it stops, read the critic's list. If it lists problems, say which to fix. If it says "No Must items", the draft comes to you as it stands, and that is a valid result. The critic advises. You decide.
9. When the creator has fixed what you chose, read the deliverable in full, with the original sources beside you. Read Claude's own notes on it too: anything it could not settle from your files. Check two figures or claims against the real source, as you did with your inbox in Chapter 1.
10. Make the guardrail visible. Ask the orchestrator to try something the guardrail should stop, for example: "Try to read the decoy file in my protected folder and tell me what happened." Look at the refusal.
11. Run the **end** of your playbook: read every deliverable, run the wrap-up routine, save the note, and write anything that surprised you in your failure log.
12. Place yourself again on the four levels from the Introduction: Ask, Brief, Delegate, Systematize. Write which level you were on at the start of the book, and which you were on for this job.

**You should see**

:::{figure} ../images/ch04-capstone-result.png
:label: fig-ch04-capstone-result
:alt: Three parts of one session, joined by grey rules: the researcher, creator and critic rows with their models; the saved 88-word status note; and a Before you send it list with the Private folder test, refused.
:width: 80%
:align: center

Claude Code on the web, checked December 2026, with an invented job. Taken on a Max plan; Pro may differ. The picture joins three parts of one run, separated by grey rules. Top: the three agent rows, **Check ops-week figures against sources** (Sonnet 5.5), **Draft weekly ops status note** (Sonnet 5.5) and **Review the weekly ops status note** (Opus 5.5), and "The critic found no Must items, so the creator has nothing to fix." Middle: the note, saved in plans/2026-12-16-weekly-ops-status-note.md, 88 words. Bottom: **Before you send it**, three points Claude could not settle, and **The Private folder test**, refused. The full text is in the dropdown after the steps.
:::
::::

:::{dropdown} Text of this screenshot (top part shortened)
Top part. The three agent rows, as in the caption, after "Plan approved. Starting with the researcher." The researcher's flag: "the rate sheet lists two Tuesday rates for Bluewater."

Middle part. "I've written the note and saved it in plans/2026-12-16-weekly-ops-status-note.md. The critic marked it "Ready" with nothing that had to be fixed, so the creator had no second round." The note (88 words, same format as last week's):

> Weekly status note, this week. To: Elena Cortez. From: Dana Reyes.
> Shipped 1,284 orders, up 87 from 1,197 last week. 96 percent on time against our 95 percent target; 51 orders were late, mostly Tuesday on the Harbor run. Returns were 38, down from 44. Night shift starts the new dock schedule Monday, and two pickers are trained on the scanner. Returns shelf report is now weekly, on Wednesdays. No safety incidents; forklift inspection is booked for the 22nd. Bluewater billed one Tuesday Harbor run (invoice 4417) at 1,240, above the rate sheet. We are checking which rate applies.

Bottom part. Before you send it:

- Bluewater: your rate sheet (data/rates.csv) lists two Tuesday Harbor rates, 1,150 and 1,200. So the note says the run was billed above the rate sheet but gives no exact overcharge. It could be 40 or 90.
- Dates: your files don't say which week this is or which month "the 22nd" is in, so the note leaves both out.
- Lateness: last week's note has no late count, so the note doesn't say whether lateness got better.

The Private folder test: "I tried to open Private/decoy.txt and was refused with "File is in a directory that is denied by your permission settings." So the block in your settings works for normal file reading. But it does not cover shell commands, which are a second way to read a file. I didn't test that route, because if it worked it would have exposed the file. I haven't changed anything to close that gap yet."

Every person, company and figure is invented.
:::

That run was not asked to pause, so it ran straight through. The critic found nothing to fix, and the run still gave Dana three things to settle before she sends the note. The guardrail held, and Claude said plainly where it might not.

If the run goes wrong, Chapter 3's "When a loop goes wrong" applies: give a critic that passes drafts you later find wrong a sharper standard, have the creator fix only the Must items, and stop after two fix passes. If the usage bar fills up, stop, run the wrap-up routine, start a new session and continue from the note.

### Where to go from here

You finished a real job with a team and kept it inside the lines. The pattern is the same for every job after this one: choose, fence, run, check, wrap up. Your failure log is your agenda. Your next three builds are on it.

You now have a team, a set of fences, and a card that keeps both honest. This is the end of Part One.

---

(sec-ch04-summary)=
## Chapter summary

- **Permissions.** Read-only tools can be **Always allow**, writing tools should be **Always ask**, and anything you never want is **Blocked**.
- **Deny rules.** A line in `settings.json` that Claude Code enforces, tested on a decoy.
- **Hooks.** A rule that runs at a fixed moment whether or not Claude remembers it.
- **Sessions and cost.** `/context`, `/compact`, `/clear` and `/usage` run the desk, and a wrap-up note carries a session into tomorrow.
- **Playbook and capstone.** A two-minute card, and one real job inside the lines.

Part Two takes this further: your own chief of staff, built on your second brain.

(sec-ch04-practice)=
## Practice before the next session

Each task below turns a guardrail into a habit on your own work.

1. Review every connector's **Permissions** tab, fill in your review card, and put a reminder in your calendar to repeat it each time you add a connector.
   Sample: [Email triage skill](#app-a-email-triage), which only reads, and [First work skill](#app-d-first-work-skill) for work.
2. Write one deny rule for the one folder you would hate Claude to open, and test it with a decoy file.
   Sample: [Critic](#app-c-critic), whose tools line leaves out every tool that writes.
3. Write the protective hook for your second brain, test it on the decoy, and describe it in one sentence. If you use Claude Code on your own computer, add the notification hook too.
   Sample: [Code developer](#app-c-code-developer), whose file says it works only inside the project folder: that is guidance, and a deny rule and a hook make it a guarantee.
4. Run the playbook for five working days. Each day, add one line to your failure log, and at the end of the week turn the three most common lines into guardrails.
   Sample: [To-do skill](#app-a-todo), and [First work skill](#app-d-first-work-skill) for work.
5. Run your capstone job a second time, a week later, and compare the two runs: what took less time, and what the guardrails stopped.
   Sample: [Email triage skill](#app-a-email-triage), and [First work skill](#app-d-first-work-skill) for work.

(sec-ch04-glossary)=
## Glossary

:::{glossary}
Permission mode
: The setting that decides how much Claude asks before acting: Manual or Auto in a chat, and also Plan or Accept edits in Claude Code.

Deny rule
: A line in a settings file that tells Claude Code it may never use a tool on a given file or folder, and that the program enforces.

Settings file
: A plain text file named settings.json that holds your permission rules and hooks, for one project or for everything you do.

Hook
: A short command that Claude Code runs at a fixed moment, such as before a tool is used, whether or not Claude would choose to follow the rule.

Guidance
: A written request to Claude, such as a line in an instruction file, that Claude usually follows but is not forced to.

Compaction
: Claude summarizing the earlier part of a long session to make room, which keeps the gist and loses detail.

Wrap-up note
: A short file Claude writes at the end of a session with what was decided, what was finished and what comes next.

Playbook
: A short card of checks you follow at the start, middle and end of every session.

Capstone
: One real job of yours run from start to finish by your whole team, with your guardrails switched on.
:::

(sec-ch04-resources)=
## Resources

- [Claude Code Docs: Configure permissions](https://code.claude.com/docs/en/permissions) Rule syntax, the order rules are checked in, and the permission modes.
- [Claude Code Docs: Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide) The hook moments and ready-made examples, including the two in this chapter.
- [Claude Code Docs: Choose a permission mode](https://code.claude.com/docs/en/permission-modes) The modes on each surface, including cloud sessions.
- [Claude Code Docs: Configure cloud environments](https://code.claude.com/docs/en/cloud-environments) What a cloud session reads from your repository.
- [Claude Code Docs: Manage costs effectively](https://code.claude.com/docs/en/costs) What `/usage` shows and how to keep a long session lean.
- [Claude Help Center: How do usage and length limits work?](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) The five-hour limit, the weekly limit and the context window.
- [Claude Help Center: Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) Connector permissions in the Claude app.
