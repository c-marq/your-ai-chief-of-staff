---
title: "Appendix E: Commands and shortcuts"
short_title: "E. Commands and shortcuts"
description: "The shortcuts, menus and spoken phrases each session uses, with Mac keys first and Windows keys in parentheses."
label: app-e-commands-shortcuts
---

(app-e)=

All people, companies and data in this appendix are invented.

Each entry lists what one session uses. Mac keys come first. Windows keys are in parentheses. Where there is no Windows version, the entry says so.

(app-e-session-1)=
## Session 1: shortcuts and commands

Session 1 needs no terminal commands. The later sessions add commands that you type at the prompt of a Claude Code session. They have their own entries below: [](#app-e-session-2), [](#app-e-session-3) and [](#app-e-session-4).

### Talk instead of type with Wispr Flow

Wispr Flow turns your voice into text in any app, including Claude. It shows the shortcut it chose for you during setup. These are the defaults.

| To do this | Press |
|---|---|
| Talk, then stop | Hold **Fn** while you speak, let go when done (Windows: hold **Ctrl + Win**). On a Mac without an Fn key: **Ctrl + Opt**. |
| Talk hands-free for a long time | **Fn + Space** (Windows: **Ctrl + Win + Space**). On a Mac without an Fn key: **Ctrl + Opt + Space**. Press it again to stop. |
| Cancel what you are saying | **Esc** (Windows: **Esc**) |
| Paste your last transcript again | **Ctrl + Cmd + V** (Windows: **Alt + Shift + Z**) |

Hold the keys, do not tap them. Two quick taps start hands-free mode. Wispr Flow warns you at 19 minutes of one recording and stops at 20.

### Quick entry in the Claude desktop app (Mac only)

Quick entry lets you reach Claude from any app on your Mac. The Claude app must be running, and it can stay in the background. Quick entry is not available on Windows.

| To do this | Press |
|---|---|
| Open Claude from any app | Double-tap **Option** (Windows: not available) |
| Dictate a new chat message | **Caps Lock** (macOS 14 or newer), once to start and once to stop. It is off until you turn it on in the settings below. (Windows: not available. Use Wispr Flow.) |
| Attach a screenshot | Open quick entry, then click and drag over what you want to share |
| Attach a window | Open quick entry, then click the window |

To change these, open **Settings**, then **Desktop app**. Next to **Quick access shortcut** you can choose **Double-tap Option**, **Option + Space**, or your own shortcut. Next to **Dictate a new chat message** you can switch Caps Lock on, set your own shortcut, or turn it off. In the older Settings layout, look under **Settings**, then **System**, under **This computer**.

The first time, your Mac asks for permissions. Quick entry uses Screen recording, Accessibility and, for dictation, Speech recognition. You can review them in **System Settings**, then **Privacy & Security**.

### Buttons and menus Session 1 uses

| To do this | Where |
|---|---|
| Add a file, or turn a connector or skill on for this chat | Click **+** at the lower left of the message box, or type **/** |
| Set connector permissions, or switch a connector on in a chat | Permissions: **Plugins** in the sidebar, then the connector, then **Permissions**. Switch on in a chat: **+**, then **Plugins**, then **Connectors**. |
| Choose how much Claude asks before acting | The permission setting in the message box, if you have one: choose **Manual** |
| Turn on file creation, which skills need | **Settings**, then **Capabilities**: **Create and edit files** (older screens: **Code execution and file creation**) |
| See how much of your plan is left | **Settings**, then **Usage** |
| Find your skills | **Plugins** in the sidebar, or go to claude.ai/plugins (older layout: **Customize**, then **Skills**) |
| Check for a new version of the Claude app | Menu bar: **Claude**, then **Check for Updates** (Windows: **Help**, then **Check for Updates**) |

### Phrases to say

These are spoken to Claude, not typed into a menu. Say them as you would to an assistant.

| To do this | Say |
|---|---|
| Add a task | "Add pick up the dry cleaning tomorrow." |
| See your list | "What's on my list today?" |
| Finish a task | "The dry cleaning is done." |
| Run your brief | "Run my daily brief." |
| Sort your inbox | "What needs me in my email today?" |
| Change a skill | "Update my daily brief. Cut the email part." |

The skills behind these phrases are in [](#app-a-todo), [](#app-a-daily-brief) and [](#app-a-email-triage).

:::{admonition} Try This
:class: tip
Open [Claude](https://claude.ai) and say one request with Wispr Flow, holding the keys the whole time you talk. Notice how much more you say out loud than you would type. Longer, messier requests give Claude more to work with, and that is the lesson of the shortcut.
:::

---

(app-e-session-2)=
## Session 2: cloud sessions, Claude in Chrome and the repository

Cloud sessions and the GitHub steps run in a browser or the phone app, so they are the same on a Mac and on Windows. A command here is typed in the message box of a Claude Code session and sent with Enter.

### Commands in a cloud session

| To do this | Type |
|---|---|
| See what is filling the session. CLAUDE.md is listed under **Memory files** | `/context` |
| Start fresh in the same session, with an empty desk | `/clear` |
| Summarize the session so far and carry on | `/compact` |
| Pick a skill from the list | `/`, then choose the skill |

All three commands work in cloud sessions.

### Buttons and menus Session 2 uses

| To do this | Where |
|---|---|
| Start a cloud session | [claude.ai/code](https://claude.ai/code), or the **Code** tab of the Claude phone app |
| Choose the repository | The repository selector, the first control under the message box |
| Choose the environment (for example **Research**) | The first control under the message box, then **Environments**. **New environment** makes another one; **Network access** (**None**, **Limited** or **Full**), then **Full**, lets a session open any site. To edit one later, click the gear icon beside its name in the session's right panel |
| Start in Plan mode | **+** in the message box, then **Permission mode**, then **Plan** (the others are **Auto** and **Accept edits**) |
| Accept a plan | On the **Claude proposed a plan** card, click the arrow beside **Accept and use auto mode** and choose **Accept**. **Revise…** changes the plan |
| Answer "Allow Claude to run this command?" | **Allow once**. **Always allow** lasts for the rest of the session; **Deny** refuses |
| Read what a session changed | **View changes** on the card in the chat, or the **Changes** tab in the panel on the right |
| Put a session's changes into your repository | Ask Claude: "Open a pull request for these changes." Then **Merge pull request** on GitHub |
| Take back Claude's access to your repository | On GitHub: your profile picture, **Settings**, **Applications**, **Installed GitHub Apps**, **Configure**, **Uninstall** |
| Add Claude in Chrome | Chrome Web Store, search **Claude in Chrome**, choose the one published by Anthropic, then **Add to Chrome**. Click the puzzle-piece icon, then the thumbtack, to pin it |
| Open the Claude panel on a page | Click the Claude icon in the Chrome toolbar |
| Choose how much the panel asks | The hand button beside **+** under the panel's message box, then **Permission mode**: **Manual** (asks before new tools or sites) or **Auto**. Leave it on **Manual** |

### Phrases to say

| To do this | Say |
|---|---|
| Plan before changing anything | "Propose a simple folder layout for it. Do not create anything yet." |
| Save a file exactly | "Create the file .claude/agents/prompt-engineer.md with exactly the text I paste next. Do not change a word." |
| Check what Claude loaded | "Which agents do you have in this repository?" |
| Use an agent | "Use the researcher to find out..." |
| Save work you can see is missing | "Commit and push." |
| Put the changes up for review | "Open a pull request for these changes." |

The agents behind these phrases are in [](#app-c-sample-agents).

(app-e-session-3)=
## Session 3: the team, plugins and keys

Everything in Session 3 is spoken to Claude except the items marked as a terminal command, which need Claude Code on your own computer.

| To do this | Where or what to type |
|---|---|
| See your plan limits and what used them | `/usage` in Claude Code on your computer. In a cloud session, use **Settings**, then **Usage** in the app |
| Name an agent in a request | Type **@** and pick it from the list, or write "Use the critic to review this draft." |
| Run the loop with a fixed orchestrator (optional, terminal command) | `claude --agent orchestrator`. Chapter 3 does not need it. See [](#app-c-orchestrator) |
| Try a plugin folder for one session (terminal command) | `claude --plugin-dir ./home-office` |
| Check that a folder is a well-formed plugin (terminal command) | `claude plugin validate ./home-office` |
| Add a plugin in the Claude desktop app | **Plugins** in the sidebar, then **Add**, then **Upload plugin**, then the zip file. See [](#app-b-add) |
| Keep a key outside the chat, in a cloud session | [claude.ai/code](https://claude.ai/code), the environment's settings, the **Network secrets** row, then **Add secret**, with the websites that may receive it |

Never type a key into a message. The rules are in [Chapter 3](#ch-03-the-team).

(app-e-session-4)=
## Session 4: guardrails and the desk

Commands in this table are typed at the prompt of Claude Code and sent with Enter. Mac and Windows are the same.

### On your own computer

These work in a terminal on your own computer. A cloud session does not offer them.

| To do this | Type or press |
|---|---|
| List every permission rule and the settings file it came from | `/permissions` |
| See your hooks. Press **Esc** to close it | `/hooks` |
| Make Claude Code ask before most changes | **Shift + Tab**, repeated until the status bar reads "manual mode on". New sessions can start in Auto. In the desktop app, use the mode selector under the prompt box |

### In a terminal or in a cloud session

| To do this | Type |
|---|---|
| See what is filling the desk | `/context` |
| Summarize the session and carry on. You can add a note on what to keep | `/compact`, or `/compact Keep the decisions and the three open items` |
| Start with an empty desk when the task changes | `/clear` |
| See plan limits and what used them | `/usage` in a terminal. In a cloud session, use **Settings**, then **Usage** in the app |

### Modes and locks

| To do this | Where |
|---|---|
| Choose how a Claude chat treats tools | The setting to the right of the model name, below the message box: **Manual** or **Auto** |
| Choose how a cloud session treats changes | **+**, then **Permission mode**: **Accept edits**, **Plan** or **Auto**. Start in **Plan** |
| Review a connector's tools | **Plugins** in the sidebar, the connector, then the **Permissions** tab: **Always allow**, **Needs approval**, **Always ask** or **Blocked** |
| See the folders Claude may use | **Settings**, then **Desktop app**, then **Trusted folders**, then **Manage** |
| Find where a rule or hook lives | `.claude/settings.json` in the project, or `~/.claude/settings.json` in your home folder (Windows: `.claude\settings.json` in your user folder). A cloud session reads only the project's file |

After you change a settings file in a cloud session, merge the change and start a new session to test it.

### Phrases to say

| To do this | Say |
|---|---|
| Write a rule or hook for you | "Add two deny rules to .claude/settings.json: Read(./Private/**) and Edit(./Private/**). Keep anything already in the file. Show me the whole file before you save it." |
| Close a session | "Wrap up this session. Write a short note with what we decided, what we finished, what is still open and the next step." |
| Open the next one | "Read my last wrap-up note, then tell me where we are." |

The full wrap-up request is in [Chapter 4](#ch-04-guardrails).

---
