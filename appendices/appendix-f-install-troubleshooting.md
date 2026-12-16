---
title: "Appendix F: Install and troubleshooting"
short_title: "Install and troubleshooting"
description: "How to install each tool the sessions use, and what to try when something does not work, with Mac steps and the Windows differences."
label: app-f-install-troubleshooting
---

(app-f)=

All people, companies and data in this appendix are invented.

Each entry covers one session's setup. Mac steps come first, with the Windows difference in parentheses or on a line that starts "Windows:". Screens change. If a screen differs from what is written here, follow the screen.

(app-f-session-1-setup)=
## Session 1 setup: install and troubleshooting

This entry covers the Claude desktop app and sign-in, Wispr Flow, connectors, and the folder for your to-do list.

### Install the Claude desktop app and sign in

::::{admonition} Steps: Install Claude and sign in
:class: note
**What you need**

- A Mac with macOS 13 (Ventura) or newer (Windows: Windows 10 or newer).
- A Claude account. Connecting a folder on your computer needs a paid plan, such as Pro.
- Your own personal computer, not one managed by your employer.

**Do this**

1. Go to the Claude downloads page at claude.com/download.
2. Find **macOS** and click **Download**. (Windows: find **Windows** and click **Download**.)
3. Open the downloaded file to finish the install.
4. Open Claude from your **Applications** folder. (Windows: from the Start menu.)
5. Sign in with your account.

**You should see**

The Claude home screen with a message box. If your sidebar has **Plugins**, you have the newer layout. If it says **Customize** instead, or your message box shows the words **Chat** and **Cowork**, you have the older layout. Both work for these sessions, and this book names both where a button differs.
::::

### Install Wispr Flow

Wispr Flow needs macOS 12 (Monterey) or newer, on Apple Silicon or Intel, and a working microphone. On Windows it needs Windows 10 or 11 on an x64 processor (Intel or AMD). It does not run on Windows on ARM or Snapdragon laptops.

::::{admonition} Steps: Install Wispr Flow and test your voice
:class: note
**What you need**

- A microphone. A built-in or wired one works best. Bluetooth earbuds can cause trouble.
- An email address for your Wispr Flow account.

**Do this**

1. Go to wisprflow.ai and download Flow.
2. Drag **Wispr Flow** into your **Applications** folder and open it. Its icon appears in the menu bar. (Windows: run the installer and open Flow from the Start menu. Its icon appears in the system tray.)
3. Click **Sign in via browser** and sign in. When the browser is done, click **Open Wispr Flow** to return to the app.
4. Answer the setup questions and choose your data setting on the Privacy screen.
5. Grant microphone access. Click **Allow** when asked. (Windows: click **Open settings** and turn on both **Microphone access** and **Let desktop apps access your microphone**.)
6. On a Mac, also grant Accessibility. Click **Allow** when asked. (Windows: nothing more is requested.)
7. At **Test your microphone**, speak a sentence. If the wrong microphone is chosen, click **Change microphone**.
8. Press the shortcut shown on the screen to test it. Hold the keys. (Mac default: **Fn**. Windows default: **Ctrl + Win**.)
9. Open any text box, such as the Claude message box.
10. Hold the shortcut, say a sentence and let go.

**You should see**

Your words appear where the cursor is, a moment after you let go.
::::

The free plan has a weekly word limit. The app shows how many you have used.

### Connect your email, calendar and files

::::{admonition} Steps: Connect Gmail and set its permissions
:class: note
**What you need**

- A Gmail account. You sign in yourself, on Google's page. Never type a password into a chat with Claude.
- The Claude app open, with the permission setting in the message box on **Manual** if you have one.

**Do this**

1. Click **+** at the lower left of the message box, point to **Plugins**, then point to **Connectors**. A list of connectors opens, each with a switch.
2. If **Gmail** is not in the list, click **Add or manage plugins** at the bottom of the Plugins menu. On the Plugins page, find **Gmail** and click the button the page shows: **Connect**, **Connect to Claude**, **Install** or **Add**.
3. Sign in to your Google account on Google's page and allow access.
4. In the sidebar, click **Plugins**, then **Gmail** under **Your plugins** (click **Show all** if needed), then the **Permissions** tab.
5. Set the tools that search and read to **Always allow**. Set every tool that sends, replies, drafts, deletes, moves, labels or changes anything to **Always ask**. If you do not see **Always ask**, choose **Needs approval**, which asks only in Manual mode, so keep the permission setting on **Manual**.

**You should see**

Gmail in your connectors list, with its switch on. When Claude later wants to send or change something, it stops and shows you the request with an **Allow once** button. Read it first. Never choose **Always allow** in that pop-up, because it switches the question off for that tool.
::::

Google Calendar and Google Drive connect the same way. Look for them in the same list, and set the permissions the same way.

**Outlook.com or Hotmail.** Do this one in a web browser at claude.ai, signed in to your Claude account. In the sidebar, click **Plugins**, find **Microsoft 365**, click **Connect**, and choose **Personal account**. Then sign in on Microsoft's page. Back in the Claude app, the connector is there. You can connect one Microsoft account at a time. On a personal Microsoft account the tools that send, change and delete start switched on. Open the connector's list of tools and set each of them to **Always ask**.

### Make and connect the Claude Files folder

Your to-do list lives in one file, `todo.md`, in a folder on your computer. Claude reaches that folder only while the Claude app is open on your computer. It asks before it permanently deletes any file in a folder you have connected.

::::{admonition} Steps: Make and connect the Claude Files folder
:class: note
**What you need**

- The Claude desktop app, open.

**Do this**

1. Open **Finder**, then **Documents**.
2. Choose **File**, then **New Folder**, and name it **Claude Files**. (Windows: open File Explorer, then Documents. Right-click an empty space, choose **New**, then **Folder**, and name it **Claude Files**.)
3. In Claude, click **New**.
4. Below the message box, click **Project or folder**, then **Add folder**, and choose **Documents**, then **Claude Files**. (Older layout: if your message box shows **Chat** and **Cowork**, choose **Cowork** first.)
5. Test it: ask Claude to create a file called `test.md` in the folder with the word "hello" in it. Open the folder and look.

**You should see**

A file called `test.md` in your Claude Files folder. The folder is also listed in **Settings**, then **Desktop app**, under **Trusted folders** (click **Manage**). Delete the test file yourself when you are done.
::::

If the folder will not connect, use the fallback in [](#app-a-todo): keep the list in one chat called "To-do".

### When something goes wrong

**Wispr Flow**

| What happens | Try this |
|---|---|
| Your words do not appear | Check that your cursor is in a text box while you talk. Press **Ctrl + Cmd + V** to paste your last transcript (Windows: **Alt + Shift + Z**). Open **Recent Activity** in Flow to see whether the text is there. |
| Flow cannot hear you | Mac: open **System Settings**, then **Privacy & Security**, then **Microphone** and turn Wispr Flow on. Do the same under **Accessibility**. Windows: open Settings, then **Privacy & security**, then **Microphone**, and turn on both **Microphone access** and **Let desktop apps access your microphone**. |
| The wrong microphone is used | Click **Change microphone** during setup, and pick your headset. Wired or built-in microphones work better than Bluetooth. |
| Sign-in does not return to the app | Click **Open Wispr Flow** on the browser page. If that does nothing, use **Copy sign-in link**, or click **Sign in via browser** again after the five-minute timeout. |
| Flow quits and says "Unsupported MacOS Version" or "Incorrect App Version" | Your macOS is too old, or you installed the Intel app on a Mac with Apple Silicon. Download the installer that matches your Mac. Keep the app named "Wispr Flow" in your **Applications** folder. |
| Flow quits on Windows and says "Unsupported Windows Architecture" | Your laptop uses an ARM or Snapdragon processor, which Flow does not support. Use Claude's own dictation or voice mode. |
| Windows says "Update admin settings to paste!" | Close Flow. Right-click it in the Start menu and choose **Run as administrator** (on Windows 11 it may be under **More**). |
| You cannot dictate, and the app says words are used up | The free plan has a weekly word limit. Wait for the weekly reset, or use Claude's own dictation. |
| Flow will not install at all | Use Claude's own dictation: on a Mac, turn on **Dictate a new chat message** in **Settings**, then **Desktop app**, and press **Caps Lock** (macOS 14 or newer). Or use voice mode, the sound-wave button at the lower right of the message box. Voice mode is a spoken conversation, not typing by voice, so treat it as a stopgap. |

**Claude app, connectors and skills**

| What happens | Try this |
|---|---|
| The skills page is missing, or skills are greyed out | Open **Settings**, then **Capabilities**, and turn on **Code execution and file creation** (newer layout: **Create and edit files**). |
| Claude does not use a skill | Check that the skill is listed under **Your plugins** on the Plugins page. Check its description says clearly when to use it. Say what you want more directly, for example "Use my to-do skill." |
| A skill will not upload | The usual causes: the ZIP file is too big, the folder's name does not match the skill's `name`, there is no `SKILL.md` file in the folder, or the name or description contains characters that are not allowed. A skill name may use only lowercase letters, numbers and hyphens. A description may be at most 200 characters. |
| You cannot see **Always ask** | It is rolling out in stages. Choose **Needs approval** instead, and keep the message box on **Manual**. |
| Claude sent or changed something without asking | Open the connector's list of tools and set that tool back to **Always ask**. Check that you did not choose **Always allow** in a pop-up. Then switch the message box to **Manual**. |
| A connector button says something different | The button can be **Connect**, **Connect to Claude** or **Add**. Choose whichever the page shows. |
| You have no **Manual** setting | Not every screen has it. Then Claude follows each connector tool's own permission, so set those carefully. |
| Claude cannot reach `todo.md` | The folder is reachable only while the Claude app is open on your computer. Open the app, then ask again. If it still fails, use the "To-do" chat fallback, and tell the person running your session what happened. |
| Everything is slow or fuzzy in a long chat | Start a new chat. A new task gets a new chat. |

**If a screen is different from this book.** Claude is moving to a new layout in stages, and some buttons have two names while that happens. Follow the screen, and write down what differs so it can be fixed.

:::{admonition} Try This
:class: tip
Open [Claude](https://claude.ai) and go to your connectors. Pick one you have connected and read its list of tools, one tool at a time. Notice any tool that sends, changes or deletes and is set to **Always allow**. Set it back to **Always ask**, because the setting is the lock and the pop-up is only the question.
:::

---
