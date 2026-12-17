---
title: "Get in and get connected"
short_title: "Get in and get connected"
subtitle: "From a blank window to an inbox Claude sorts your way"
description: "Install Claude, talk to it instead of typing, set up a project that knows you, connect your email on your own terms, and build your first skill."
label: ch-01-get-in-and-get-connected
---

:::{figure} ../images/ch01-opener.png
:label: fig-ch01-opener
:alt: A winding road with six numbered stops, from Sign in to First skill, the last stop and the goal.
:class: dense
:width: 80%
:align: center

The whole chapter on one page: six stops, from signing in to your first skill.
:::

:::{dropdown} Text version of this image
1. Sign in.
2. Talk.
3. Take the tour.
4. Add a project.
5. Connect.
6. First skill.

A winding road leads from each stop to the next, and the sixth stop, First skill, is the goal. The headline is the page title, "Get in and get connected".
:::

> *The first job you hand over is the hardest. The second is easy.*

It is Sunday night. You open your inbox and find forty-one messages, nine of them waiting on you. You type the same polite reply you typed on Friday. You try an AI once, get a vague answer, and close the window. Back to the slow way.

The tool was not the problem. Nobody told it who you are, what you need, or what it may touch.

This chapter fixes that. By the time you finish here, Claude is installed, you talk to it instead of typing, and it works inside a project that knows you. Your email is connected on your terms, and your first skill does the Sunday-night job: ask once, and it sorts those forty-one messages into reply today, can wait and ignore, with a one-line draft for each of the nine. Bring your three things, the jobs that ate your time this week. Then build a skill for one of them.

(sec-ch01-sign-in)=
## Sign in

What is the one job you would hand over first?

Claude is an AI assistant you talk to in plain language. To follow this book you need the Pro plan, which is Claude's paid plan for one person. It costs \$20 a month in the US, billed monthly, and an annual plan is cheaper. Pro includes projects, Claude Code and Claude in Chrome, and more room to work than the free plan. Think of it like a phone plan with an allowance: a five-hour limit and a weekly limit, shared across everything you do in Claude. **Pro is your allowance of Claude, and this book spends it on your own work.** Where the idea breaks: Claude counts work done, not minutes, so a long, complicated request uses more than a quick question.

:::{warning}
Pro is a paid plan, and prices change. Check the price on the sign-up page before you confirm, and use your own personal email and your own card. Set this up on a computer you own, not one managed by your employer, because a work-managed computer may block installing apps and connecting your email.
:::

::::{admonition} Steps: Get Claude Pro, install the desktop app and sign in
:class: note
**What you need**

- A personal email address, not a work one.
- A Mac with macOS 13 (Ventura) or newer. (Windows: Windows 10 or newer.)
- A card for the Pro plan.

**Do this**

1. In your web browser, go to [claude.ai/upgrade](https://claude.ai/upgrade). Sign up with your personal email, then choose **Pro**, billed monthly.
2. Go to [claude.com/download](https://claude.com/download). Find **macOS** and click **Download**. (Windows: find **Windows** and click **Download**.)
3. Open the file you downloaded and follow what it shows to install Claude. (Windows: if Windows asks for administrator permission, click **Yes**, because that unlocks the full app.)
4. Open **Claude** from your **Applications** folder. (Windows: open it from the Start menu.)
5. Sign in with the same account you just made. Follow the prompts until you see Claude's home screen with a message box.
6. Open **Settings** (look for it in the Claude menu at the top of the screen, or near your name at the bottom of the sidebar), then click **Usage**. The heading **Your usage** shows your plan, which should be **Pro**.

**You should see**

:::{figure} ../images/ch01-desktop-home.png
:label: fig-ch01-desktop-home
:alt: Claude home screen on the web with a sidebar of links on the left and an empty message box at the bottom
:width: 80%
:align: center

Claude, on the web, checked December 2026. Taken on a Max plan in dark mode, so your sidebar and the model shown may differ. Look for the sidebar on the left and the message box at the bottom. The row under the box shows **Auto** here, and the tour shows how to change it to **Manual**.
:::
::::

Most pictures in this chapter come from Claude on the web at [claude.ai](https://claude.ai). The ones whose caption says desktop app come from the Mac app. Your screen may look a little different, so follow the bold labels in the steps. From the home screen you need only the sidebar and the message box. Ignore the other entries for now, such as **Search**, **Your library**, **Design** and **More**. **Recents** appears once you have chats.

### Your three things

Claude saves you time when you hand it a whole job. There are four levels, and each one hands over a bigger piece of the work:

- **Ask**: one question, one answer.
- **Brief**: you give Claude context and a goal.
- **Delegate**: you hand over a whole job.
- **Systematize**: the job gets done the same way every time.

In this chapter you move from Ask to your first piece of Systematize. To choose what to hand over, you need your three things: the jobs that ate your time this week and that you wish someone else had done. Bring the list you wrote in the introduction. If you skipped it, take a minute now and write three jobs on paper. Errands, email and planning all count.

:::{admonition} Try This
:class: tip
Open [Claude](https://claude.ai) (the app or the web), paste or say your three things, and ask which one Claude could help with first and what it would need from you. Notice whether its first question is one you can answer in a sentence. A good request names the job, and these three choose what you build in the last section.
:::

With Claude installed and your three things in hand, the next job is to stop typing.

---

(sec-ch01-talk)=
## Talk

How long would your last email have taken to say out loud?

You speak faster than you type, and more background usually means a better answer. Wispr Flow is a small app that turns your voice into text in any app, including Claude. You hold a key, speak, let go, and your words appear where the cursor is. **Talk to Claude the way you would brief a sharp assistant: a long, messy, spoken request usually beats a short, typed one.** Where the idea breaks: Claude only knows what is in this chat, so say the background out loud.

Wispr Flow runs on Mac (macOS 12 or newer) and Windows. It has a free plan with a limited number of words each week, and the app shows how many you have used. Flow Pro costs \$15 a month, or \$144 a year (checked December 2026). Start on the free plan.

::::{admonition} Steps: Install Wispr Flow and send your first spoken prompt
:class: note
**What you need**

- A microphone. The built-in one works, and a wired headset is better than a Bluetooth one.
- Your personal email, for the Wispr Flow account.
- Claude open on your computer.

**Do this**

1. Go to [wisprflow.ai](https://wisprflow.ai) and download Flow for your Mac. Choose the installer that matches your Mac, Apple Silicon or Intel. (To check, open the Apple menu, then **About This Mac**. A **Chip** line with an Apple M name means Apple Silicon. A **Processor** line with Intel means Intel.) (Windows: use the Windows download button. Flow needs Windows 10 or 11 on an Intel or AMD processor. It does not run on Snapdragon or other ARM laptops.)
2. Drag **Wispr Flow** into **Applications** and open it. Its icon appears in the menu bar at the top of the screen. (Windows: run the installer, then open Flow from the Start menu. Its icon appears in the system tray.)
3. Click **Sign in via browser** and create your account with your personal email. When the browser is done, click **Open Wispr Flow** to get back to the app.
4. Answer the setup questions and choose your data setting on the Privacy screen. Choose what suits you.
5. When Flow asks for access to your microphone and Accessibility, click **Allow**. If it also asks for Input Monitoring, allow that too. If you said no by mistake, open **System Settings**, then **Privacy & Security**, then **Microphone** or **Accessibility**, and turn Flow on. (Windows: Flow asks only for the microphone. Click **Open settings**, then turn on both **Microphone access** and **Let desktop apps access your microphone**.)
6. At **Test your microphone**, speak a sentence. If Flow picked the wrong microphone, click **Change microphone** and choose your headset.
7. Test the shortcut it shows by pressing all of its keys together. Then choose the languages you speak.
8. Practice: hold the shortcut, speak, and let go. Setup is finished when the Flow Hub opens.
9. Open **Notes**, hold the shortcut, say a sentence, and let go. Your words appear where the cursor is. (Windows: open Notepad.)
10. Click in Claude's message box, hold the shortcut, and speak the prompt below. Read what appeared, then send it.

    ```text
    Hi Claude. I'm new to this. In three short bullet points, tell me what you could take off my plate at home this week.
    ```

**You should see**

:::{figure} ../images/ch01-wispr-dictation.png
:label: fig-ch01-wispr-dictation
:alt: The message box holds the dictated prompt, not yet sent. Below it, Project or folder sits on the left, and Opus 5.5, Medium and Auto on the right.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026, after dictating with Wispr Flow. Look for your spoken words in the message box, ready to send. Wispr left off the final period, so read your words first. Below the box, the app shows **Auto**.
:::
::::

Here are the shortcuts, so you can find them again. Use the shortcut Flow shows during setup if it differs.

- **Talk, then stop:** hold **fn** while you speak and let go when you are done. (A Mac without an Apple fn key: Ctrl + Opt. Windows: Ctrl + Win.)
- **Talk hands-free for a long time:** **fn + Space**. (No fn key: Ctrl + Opt + Space. Windows: Ctrl + Win + Space.)
- **Cancel what you are saying:** **Esc**, on Mac and Windows.

:::{seealso}
[](#app-e-session-1) lists these shortcuts and the other ones from this chapter in one place.
:::

### If Wispr Flow will not install or type

Use Claude's own dictation, the microphone button in your message box, as in the tour picture. If it does not, use voice mode: the sound-wave button at the lower right of the message box lets you talk with Claude out loud. Voice mode is a spoken conversation, not typing by voice, so treat it as a stopgap. If your words do not appear on Windows, close Flow, right-click it in the Start menu and choose **Run as administrator** (on Windows 11 it may be under **More**).

Now that you can talk, you need to know where everything is on the screen.

---

(sec-ch01-tour)=
## Take the tour

Where is everything, and which button matters?

Open Claude and you see a few areas, each with one job. The sidebar gets you to new chats, old chats and your projects. The message box is where you talk, add things and choose settings. Settings holds your plan and your usage. **Three places do almost everything: the sidebar, the message box and Settings.**

Claude is moving to a new layout in stages. The pictures show the newer one: the sidebar has **Plugins**, and a switch of two small icons sits at its top left. If your sidebar says **Customize** instead, or your message box shows **Chat** and **Cowork**, you have the older layout. Where buttons have two names, this book gives both.

### What is on your screen

:::{table} What is on your screen, and what each area is for
:label: tbl-ch01-tour

| Where | What it is for |
|---|---|
| Sidebar: **New**, and **Recents** once you have chats | Start fresh, or go back to an earlier chat or task. |
| Sidebar: **Projects** | Rooms with standing instructions and files (the fourth stop). |
| Sidebar: **Plugins** (older layout: **Customize**) | One page for your plugins, skills and connectors. |
| Sidebar: **Scheduled** | Jobs Claude runs on a timetable. A later chapter covers them. |
| Message box: the **+** button | Add files and reach your connectors. |
| Message box: the microphone button | Dictation, which turns your voice into text. |
| Message box: the sound-wave button | Voice mode, a spoken conversation. |
| Below the message box, on the right: the model name | The model menu, where you pick the model and the effort. |
| Below the message box, next to the model name: the permission setting | Whether Claude asks before using a tool. |
| Below the message box, on the left: **Project** (desktop app: **Project or folder**) | Pick a project, or in the desktop app a folder on your computer (the Connect stop uses both). |
| **Settings** | Your plan, **Usage** (how much of your limits is left), and **Capabilities**. |
:::

:::{figure} ../images/ch01-tour-screen.png
:label: fig-ch01-tour-screen
:alt: Claude home screen with numbered circles on the sidebar, message box, model name, voice button and permission setting
:width: 90%
:align: center

Claude, on the web, checked December 2026, in the newer layout. Numbered circles mark 1 the sidebar, 2 the message box, 3 the model name, which sits below the box, 4 the sound-wave voice button, and 5 the permission setting, which sits below the box next to the model name. The microphone beside circle 4 is dictation, and the sound-wave is voice mode.
:::

### Two settings to make now

The first setting lets Claude make files, which skills need. The second keeps Claude asking before it uses a tool such as your email.

::::{admonition} Steps: Turn on file creation
:class: note
**What you need**

- Claude open.

**Do this**

1. Open **Settings** and click **Capabilities**.
2. Find **Create and edit files** and turn it on. (Older screens call it **Code execution and file creation**.) It depends on **Artifacts**, which stays on.

**You should see**

:::{figure} ../images/ch01-settings-capabilities.png
:label: fig-ch01-settings-capabilities
:alt: Settings open at Capabilities, with Create and edit files switched on and the Use the internet while making files switch under it also on.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. Look at the **Create and edit files** switch, turned on. The **Use the internet while making files** switch under it carries a security warning. This chapter does not need it.
:::
::::

An **artifact** is anything Claude makes that you would put in front of someone: a document, a deck, a table, a dashboard or a small tool. It opens beside the chat, where you can change it, come back to it and share it. Claude keeps every artifact you make in **Your library**, on the web and in the desktop app.

::::{admonition} Steps: Set the permission to Manual
:class: note
**What you need**

- A new chat open.
- A permission setting below your message box. Not every screen has one yet.

**Do this**

1. Look below the message box, to the right of the model name, for the permission setting. It reads **Auto** or **Manual**.
2. Click it. A menu titled **Permission mode** opens. Choose **Manual**. (Older screens call it **Manually approve** or **Ask before acting**.) The menu describes it as "Claude asks before using new tools or opening new sites."
3. Check it again in every new chat that uses your email or calendar. If you last chose Manual in an app, new chats in that app keep starting in Manual, but a check takes two seconds.

No permission setting in your message box? Skip these steps. In that layout, Claude follows each tool's permission, which you set in the Connect stop.

**You should see**

:::{figure} ../images/ch01-manual-mode.png
:label: fig-ch01-manual-mode
:alt: Permission mode menu under the message box with Manual chosen and Auto listed as the other choice
:width: 80%
:align: center

Claude, on the web, checked December 2026. Look at the **Permission mode** menu, which opens from the label to the right of the model name, with Manual chosen and Auto as the other choice.
:::
::::

New chats can start in **Auto**. The menu describes it as "Claude runs on its own and pauses to ask if anything looks unsafe." In Auto, Claude keeps working without stopping to ask, and an automated check reviews most actions before they run. That check can miss risky actions. In Manual, Claude asks before it uses a tool, except tools you set to **Always allow** in the Connect stop, so Manual is the right choice while you are learning. The setting can differ between the web and the desktop app (the picture in the Talk stop shows **Auto** in the app), so check it in the app you use.

One more switch lives only in the desktop app. **Computer use** lets Claude work the apps on your computer, clicking and typing the way you would, when no connector reaches them. Claude tries a connector first, then a browser, and your screen last, because the screen is the slowest way. It asks before it uses each app. Once you allow an app, Claude can keep using it in that chat until two hours pass without use, or 24 hours at most.

::::{admonition} Steps: Turn on computer use
:class: note
**What you need**

- The Claude desktop app, updated to the latest version from [claude.com/download](https://claude.com/download).

**Do this**

1. Open **Settings** and click **Capabilities**.
2. Scroll to the **Computer use** section. (Older Settings layout: click **System** and look under **This computer**.)
3. Turn on **Enable computer use**. On some accounts it is already on. Leave the settings under it as they are for now.

On Windows, Anthropic's help page gives the same route in the Windows desktop app.

**You should see**

:::{figure} ../images/ch01-computer-use-switch.png
:label: fig-ch01-computer-use-switch
:alt: Claude desktop Settings open at Capabilities. The Computer use section shows Enable computer use switched on, with three settings under it: unhide apps, how Claude uses the apps you allow (set to Full control), and denied apps.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. Taken on a Max plan; Pro may differ. Look at the **Enable computer use** switch, turned on. Under it, **How Claude uses the apps you allow** is set to **Full control** on this account, which takes over your screen; press Esc to stop. **Background**, the default on macOS 15 or later, lets you keep working while Claude runs. A half-hidden row above **Speed** was cut.
:::
::::

The first time Claude uses computer use, it asks "Let Claude use" and your computer's name: click **Continue**, or **Not now**. Then, for each app, a card names the app and the access it gets, with **Decline** and **Allow for this session**. Read the app's name and its access before you allow it.

:::{figure} ../images/ch01-computer-use-app-prompt.png
:label: fig-ch01-computer-use-app-prompt
:alt: A permission card in the chat asking to use the Calculator app on this computer, with a Full access tag, a note on what full access allows and how long it lasts, and Decline and Allow for this session buttons. The computer's name is blanked.
:width: 70%
:align: center

Claude desktop app, on the Mac, checked December 2026. Taken on a Max plan; Pro may differ. Asked to work out 1,284 × 12 in the Calculator app, Claude shows this card. Look at the access line under the app's name: full access lets Claude change or delete files without asking first, and the approval lasts up to 24 hours. The computer's name is blanked.
:::

Computer use does not work in an incognito chat: there, Claude answers that it has no access to apps.

:::{warning}
Allow only apps you would let a new assistant sit at. Never allow banking, health or government apps, or apps that hold other people's private details, such as client or employee records. Close anything private before you start: Claude takes screenshots of the apps you allow, and they are saved with the chat. Through an app you allow, Claude can change or delete files outside the folders you connected. Its safeguards are not perfect, so watch what it does, especially at first. To stop it, click **Stop** in the chat. To turn computer use off, turn off **Enable computer use** in the same place.
:::

### Models and effort

Click the model name below the message box, on the right, to open the model menu. In the picture it reads **Fable 5.2 Extra**: the model, then the effort. The menu gives each model a one-line description, and **More models** holds the rest. Version numbers change over time, so go by the names:

- **Opus** ("For complex work and everyday tasks") is strong at thinking work. Of the models Pro's limits include, it uses your plan's limits fastest.
- **Sonnet** ("Most efficient for simpler tasks") is quicker and lighter, and good for most everyday jobs.
- **Haiku** ("Fastest for quick answers") is for simple, fast jobs.
- **Fable** ("For your toughest challenges") is not included in Pro's limits. It is paid for separately with usage credits, so skip it for now.

Below the models, **Effort** sets how hard Claude thinks. Its list is headed "Higher effort means more thorough responses, but takes longer and uses your limits faster." The levels are **Low**, **Medium**, **High**, **Extra** and **Max**, and the check mark shows the one chosen now. **Medium** carries a **Recommended** tag, and **Max** carries a warning, "3.5x or more usage". Some models show fewer levels. Low and Medium suit routine jobs and stretch your plan further. Start on the level your menu tags Recommended, and raise the effort when Claude gets something wrong by skipping steps. You can change either at any point in a chat.

:::{figure} ../images/ch01-model-menu.png
:label: fig-ch01-model-menu
:alt: Claude model menu listing four models, with the Effort levels from Low to Max open beside it
:width: 70%
:align: center

Claude model menu, on the web, checked December 2026. Taken on a Max plan; Pro may show fewer models and different limits. Look at the model list, the More models entry and the Effort levels with one tagged Recommended.
:::

### Tokens and the context window

Claude reads and writes in small pieces of words called tokens. Your plan's limits are counted in them. The five-hour limit starts with your first message and resets five hours later. The weekly limit resets at a fixed time each week. Both are shared across Claude, the Claude desktop app and Claude Code. Longer chats, bigger requests, higher effort and stronger models all use more. To see where you stand, open **Settings**, then **Usage**.

:::{figure} ../images/ch01-settings-usage.png
:label: fig-ch01-settings-usage
:alt: Usage settings with bars for the current five-hour session and the weekly limit, each with a reset time
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026, at Settings, then Usage. Taken on a Max plan; Pro may show different rows and limits. Look at the current session and the weekly limit, and when each resets.
:::

On the screen, **Current session** is your five-hour limit and **This week** is your weekly limit. Each has a bar, the percentage used, and a reset time under its name. The black tick is the **Now** marker, showing how far through the window you are, such as "1 hr 10 min of 5 hr". A **Claude Code** row sits under This week because Claude Code counts toward the same limit.

The context window is Claude's working memory for one chat, shown below as a desk. Everything in the chat sits on it: your messages, shared files, what your connectors bring back, and Claude's replies. **New task, new chat.**

> The context window is a desk. Your messages, shared files and Claude's replies all sit on it, and when the desk is full, Claude is out of room.

:::{figure} ../images/ch01-context-window-desk.png
:label: fig-ch01-context-window-desk
:alt: A desk piled with messages, shared files and replies, with one page slipping off the edge near Out of room.
:class: dense
:width: 80%
:align: center

The context window is a desk. A crowded desk makes slower, costlier, fuzzier answers, so start a new chat for a new task.
:::

:::{dropdown} Text version of this image
The context window is a desk. On the desk: Your messages. Shared files. Replies, meaning Claude's replies. At the edge of the desk: Out of room.
:::

Where the desk idea breaks: Claude does not push a page off the edge. Near the limit, it summarizes earlier messages so the chat can go on (you may see it "organizing its thoughts"), and that uses more of your limit. Connectors add to the pile too, so turn off apps a chat does not need. Chapter 4 goes deeper.

### Your defaults card

A defaults card is a small table of decisions you make once. Fill in the last column in your own words.

:::{table} My defaults card
:label: tbl-ch01-defaults

| Decision | A good start | In my words |
|---|---|---|
| My everyday model | Sonnet, the model the menu calls most efficient for simpler tasks. | |
| When I switch | Opus for a hard thinking job, such as a long report or a tricky choice. | |
| My effort | The level your menu tags Recommended. | |
| I raise effort when | Claude skips steps or gets something wrong. | |
| I start a new chat when | The task changes. | |
:::

:::{admonition} Try This
:class: tip
Open the model menu in your own [Claude](https://claude.ai) and fill in the last column of the card in your own words. Notice which effort level your menu tags Recommended. Keep the card where you can see it. A default you chose is better than a setting you never looked at.
:::

With the screen mapped and your defaults chosen, you are ready to give Claude a room that already knows you.

---

(sec-ch01-project)=
## Add a project

How many times have you explained who you are to a new assistant?

A project is a room with standing instructions and reference files, like a binder you hand every new assistant on day one. Every chat inside the project opens that binder first, so Claude already knows you. **A project means you stop repeating yourself.** Where the binder idea breaks: Claude reads the files in the project, but only you can add or change them. Claude cannot edit a project's files.

You do not write the instructions yourself. You let Claude interview you, by voice, and write them for you.

::::{admonition} Steps: Create a project that knows you
:class: note
**What you need**

- Wispr Flow working, so you can speak your answers.
- About fifteen minutes.

**Do this**

1. Click **Projects** in the sidebar, then **New project**. (If you do not see Projects, open **Your library** and look for it there.)
2. In the **New project** dialog, type **Home Base** in **Name**, or your own name for it. Leave **What do you want to work on? (optional)** and **Context (optional)** empty for now.
3. Leave **Project coordinator** as it is.
4. Create the project, then start a chat inside it from the **Threads** tab and speak this prompt, so Claude can interview you:

   ```text
   Interview me so you can write the instructions for this project. Ask one question at a time, at most ten. I want you to know my roles, what my week looks like, how I like answers, and the three things I want off my plate. When we're done, write the instructions in a box I can copy.
   ```
5. Read Claude's instructions out loud. Fix anything wrong by voice.
6. Copy the instructions from the box Claude wrote.
7. Click the gear icon at the top of the project to open **Project settings**, then click **General**.
8. Paste the instructions into the **Project instructions** box, which holds up to 32,768 characters, and click **Save changes**. (**Discard** beside it throws your edit away.)
9. Ask Claude to write an **About me** file from the interview, then download it. (It usually lands in your Downloads folder.)
10. Open the project's **Context** tab. Click the **+** at the top of the file list (its tooltip says **New**) and choose **Upload files**, then choose the About me file.
11. If you have time, do the same with a **My week** file: your usual weekly rhythm and standing commitments.
12. Test it. Open a new chat in the project and speak this:

    ```text
    Based on what you know about me, what is one thing I could hand you this week?
    ```

Older projects show a **Classic** label, and a Pro screen may differ too. If yours does, look for the same two things: the project's instructions and its files.

**You should see**

:::{figure} ../images/ch01-project-page.png
:label: fig-ch01-project-page
:alt: Claude project named Home Base with saved instructions and an About me file in its Context tab
:width: 80%
:align: center

A Claude project, on the web, checked December 2026. Look at the **Instructions** card and the **About me.md** file on the **Context** tab.
:::
::::

:::{warning}
Keep passwords, account numbers and ID numbers out of every project file and every chat. Write only what you would tell a trusted assistant.
:::

Your project now knows you, and the next stop lets Claude reach your apps.

---

(sec-ch01-connect)=
## Connect

Would you let an assistant read your inbox if you could say exactly what it may and may not do?

A connector lets Claude use one of your apps for you, such as Gmail, with permissions you control. It is a house key plus house rules: look at the mail on the table, but never send a letter without asking me. You can switch it off at any time. **Reading may run freely. Sending, deleting and changing ask you first.** Where the key idea breaks: a real key is all or nothing, but a connector lets you set the rule for each tool, one by one.

Two rules go with every connector in this book. You sign in yourself, on Google's or Microsoft's own page. And you never type a password into a chat with Claude.

> Connect in four steps: Choose a connector, Sign in, Set permissions (Ask before changes), and Ask Claude to use it.

:::{figure} ../images/ch01-connect-a-connector.png
:label: fig-ch01-connect-a-connector
:alt: Four numbered steps joined by arrows, from Choose a connector to Ask, with step 3, Set permissions, standing out.
:class: dense
:width: 90%
:align: center

Connecting is four steps, and step 3 matters most. The real screens for each step follow.
:::

:::{dropdown} Text version of this image
1. Choose a connector.
2. Sign in.
3. Set permissions: Ask before changes.
4. Ask. In the chapter this step reads Ask Claude to use the connector.

Arrows lead from each step to the next. Step 3 is marked as the step that matters most.
:::

### The permission choices

Every connector has a list of tools, and each tool can be set to one of the first four. The picture says "Ask before changes". In Claude that setting is named **Always ask**.

:::{table} The tool permission choices, as the menu words them
:label: tbl-ch01-permissions

| Choice | What the menu says | Use it for |
|---|---|---|
| **Always allow** | Claude uses the tool without asking. | Searching and reading. |
| **Needs approval** | "Claude asks before each use, except in Auto mode." | Write tools, only if you stay in Manual mode. |
| **Always ask** | "Claude asks before each use, even in Auto mode." | Sending, replying, drafting, deleting, moving, labeling, or changing anything. |
| **Blocked** | Claude never uses the tool. | Anything you never want Claude to do. |
| **Mixed** | Not a rule you pick for a tool. It is the word a group shows when its tools have different settings. | Nothing. It tells you to look at the rows. |
:::

The difference between Needs approval and Always ask depends on the permission mode from the tour. In Manual mode, both ask first. In Auto mode, an automated check blocks actions it flags as risky, but otherwise Claude may act without asking, even on tools set to Needs approval. **Always ask is the only setting that stops to ask in both modes**, so choose it for every tool that writes, if you use Auto mode at all. Needs approval is enough only when you stay in Manual. Each group of tools (**Read-only tools** and **Write/delete tools**) also has one setting that changes the whole group at once. When Claude wants to use a tool that asks, it stops and shows you a card with what it wants to do and three buttons. The card is pictured below the steps.

### Connect your email

Gmail searches your mail and can also draft, send, reply, forward, label, trash and mark as spam. Look at the real screens before you click.

:::{figure} ../images/ch01-connectors-menu.png
:label: fig-ch01-connectors-menu
:alt: The plus menu opened to Plugins and Connectors, listing Gmail and other Google connectors with switches on
:width: 80%
:align: center

Claude message box, on the web, checked December 2026. Taken on a Max plan, so your list will show your own connectors. Some rows were blanked to hide private names, which leaves gaps. Your menus list your own plugins and connectors, and a new account may list few or none. Look at the + menu opened to Plugins, then Connectors, with Gmail switched on.
:::

At the bottom of the Connectors list, **Tool access** only sets whether tools load up front. It is not where you set permissions.

::::{admonition} Steps: Connect your email with permissions set
:class: note
**What you need**

- A personal email: Gmail, or Outlook.com or Hotmail.
- Claude open, with a chat in your Home Base project and, if your message box has a permission setting, Manual chosen.

**Do this**

1. In a chat in Home Base, click **+** (its label is "Add files, connectors, and more") in the lower left of the message box, point to **Plugins**, then point to **Connectors**. A list of connectors opens, each with a switch.
2. If **Gmail** is not in the list, click **Add or manage plugins** at the bottom of the Plugins menu. The **Plugins** page opens; find **Gmail** there.
3. Find **Gmail** and click the button the page shows: **Connect**, **Connect to Claude**, **Install** or **Add**. (Outlook.com or Hotmail: follow the short list below this box in place of steps 3 and 4.)
4. Sign in to your Google account on Google's own page and allow access.
5. In the sidebar, click **Plugins**. Under **Your plugins**, click **Show all** if you do not see Gmail, then click **Gmail**. (Outlook: **Microsoft 365**. Its groups may have other names: set the reading tools to **Always allow** and the rest to **Always ask**.)
6. Click the **Permissions** tab. You see two groups, **Read-only tools** and **Write/delete tools**. Each group has its own setting at the right of its heading, and each tool has one on its row.
7. Set **Read-only tools** to **Always allow**. These tools search and read.
8. Set **Write/delete tools** to **Always ask**. These tools send, reply, forward, draft, delete, move, label and mark as spam. Gmail starts them on Needs approval, which is enough only in Manual mode.
9. For anything you never want Claude to do, open that tool's row setting and choose **Blocked**.
10. Check the permission setting below the message box in the app you use, and set it to **Manual**. In Manual, tools on **Needs approval** ask too. In **Auto**, only **Always ask** tools stop to ask, which is why step 8 matters.
11. Open a new chat in Home Base. Click **+**, point to **Plugins**, then **Connectors**, and check that the **Gmail** switch is on. (Outlook: **Microsoft 365**.)
12. Speak this:

    ```text
    Look at my email from the last three days. What needs me today? Make three groups: reply today, can wait, and ignore. One line each, with who it's from and why it's in that group.
    ```
13. Check two of the items against your real inbox. Note anything in the wrong group. You will use it in the last stop.

**You should see**

:::{figure} ../images/ch01-email-permissions.png
:label: fig-ch01-email-permissions
:alt: The Gmail page open at the Permissions tab, with Read-only tools on Always allow and the Write/delete tools group reading Mixed, its first rows on Needs approval.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. Taken on a Max plan; Pro may differ. Look at the **Permissions** tab: **Read-only tools** on Always allow, and the **Write/delete tools** group reading Mixed, because some rows further down are set differently. After step 8, yours reads **Always ask**.
:::

:::{figure} ../images/ch01-email-permissions-choices.png
:label: fig-ch01-email-permissions-choices
:alt: A menu on the Write/delete tools group lists Always allow, Needs approval, Always ask, Blocked and Mixed, with Needs approval ticked.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. Taken on a Max plan; Pro may differ. Look at the five choices for the **Write/delete tools** group, with Needs approval ticked. Choose **Always ask** for yours.
:::
::::

If you use Outlook.com or Hotmail, do these in place of steps 3 and 4. Personal Microsoft accounts are set up on the web first.

1. Open a web browser, go to [claude.ai](https://claude.ai), and sign in to your Claude account.
2. In the sidebar, click **Plugins** and find **Microsoft 365**.
3. Click **Connect**.
4. Choose **Personal account**.
5. Sign in on Microsoft's own page.
6. Go back to the Claude desktop app. The connector is there. (You can connect one Microsoft account at a time.)
7. Continue with step 5 of the box above.

On a personal Microsoft account, check every tool in steps 7 and 8, because the tools that send, change and delete may not start on **Needs approval**.

When a tool is set to ask first, Claude stops and shows a card like the one below. A draft stops for approval too, not only a send or a delete. The card says what Claude wants to use ("Claude wants to use Create draft email from Gmail") and shows the details, here the **To**, **Subject** and **Body**. It also has a **Manage connector** link and three buttons: **Decline**, **Always allow** and **Allow once**.

:::{figure} ../images/ch01-allow-once-prompt.png
:label: fig-ch01-allow-once-prompt
:alt: Claude asking to use a Gmail draft tool, with the draft shown and Decline, Always allow and Allow once buttons
:width: 80%
:align: center

Claude asking permission, on the web, checked December 2026. Look at what Claude wants to do, and at the three buttons: Decline, Always allow and Allow once.
:::

Read what Claude wants to do, including the details, before you click anything. Choose **Allow once** only when you want that exact action. Choose **Decline** to say no. Never choose **Always allow** in that card, because it switches the question off for that tool. The italic line in the picture appears only for a tool once set to Always allow, so you will not see it.

:::{warning}
Your email can contain private things. Read every draft Claude writes before it goes anywhere, and connect only your personal email on your own computer.
:::

### Connect two or three more

Now repeat the same steps on your own. For every tool that adds, changes or deletes, choose **Always ask**. Each connector also has to be switched on in the chat you use it in.

- **Calendar:** Google Calendar reads your meetings and can add, change or delete events. Outlook users get their calendar through Microsoft 365.
- **Files:** Google Drive, or OneDrive through Microsoft 365.
- **One of your choice:** browse the connector list for an app you use every week.

In a new chat, click **+**, point to **Plugins**, then **Connectors**, and check that Gmail and your calendar connector are switched on. Then ask a question that uses two of them:

```text
What's on my calendar tomorrow, and is there anything in my email I should prepare for any of it?
```

### A folder on your computer

One more connection is not an app. Your to-do list, built in the practice tasks, lives in one file in a folder on your computer that Claude can read and write. Claude reaches that folder only while the Claude desktop app is open, and by default it asks before it permanently deletes a file there. Folder steps vary between versions of the app, so follow the labels on your screen.

::::{admonition} Steps: Make a folder and connect it to Claude
:class: note
**What you need**

- The Claude desktop app, open.

**Do this**

1. Open **Finder**, then **Documents**. Choose **File**, then **New Folder**, and name it **Claude Files**. (Windows: open File Explorer, then Documents, right-click an empty space, choose **New**, then **Folder**, and name it **Claude Files**.)
2. In Claude, click **New**.
3. Below the message box, click **Project or folder**, then **Add folder**.
4. Choose **Documents**, then **Claude Files**.
5. Ask Claude to create a file called `test.md` in the folder with the word "hello" in it.
6. Ask: "What files are in this folder?"
7. Open the **Claude Files** folder in Finder and look for `test.md`. (Windows: File Explorer.)
8. Delete `test.md` yourself when you are done.

Older layout: if your message box shows **Chat** and **Cowork**, choose **Cowork** first, because only Cowork works with folders there.

**You should see**

:::{figure} ../images/ch01-folder-connected.png
:label: fig-ch01-folder-connected
:alt: A chat titled Folder file listing shows a Claude Files folder card, the question "What files are in this folder?" and Claude's reply that it holds one file, test.md. The side panel, Used in this session, lists .../Claude Files.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. Look for the **Claude Files** folder card in the chat, and for **.../Claude Files** under **Used in this session**. The device name is blanked. Claude's last sentence gets the time wrong. Check details like that in the folder yourself.
:::
::::

Claude trusts a folder once you add it. To see or remove the trusted folders:

1. Open **Settings** (Cmd + comma on a Mac; on Windows, open it the way you did in the Sign in stop).
2. Click **Desktop app**.
3. Find the **Trusted folders** row and click **Manage**.

:::{figure} ../images/ch01-trusted-folders.png
:label: fig-ch01-trusted-folders
:alt: The Trusted folders window lists one folder, /Users/, a grey block over the user name, then /Documents/Claude Files, with Add folder and Done buttons.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. Look at the **Trusted folders** window, with **Claude Files** listed. The user name in the path is covered with a grey block, and other folders were cut out of the list.
:::

The window says that trusting a folder lets Claude use it and the folders inside it, and that trusting it does not add it to new chats. If Claude asks you to allow a trusted folder when you add it to a chat, add it here again with **Add folder**.

If the folder will not connect, skip it. Keep your to-do list in one chat inside Home Base called "To-do", and run your daily brief in that same chat so it can see the list. [](#app-f-session-1-setup) has more help.

Your tools are connected and fenced in, so you can now turn what you just did into your first skill.

---

(sec-ch01-first-skill)=
## First skill

What if the inbox check you just did could run the same way every time?

A skill is a written recipe for a job Claude does the same way every time. It is like a recipe card you keep in a drawer. When a job comes up that matches the card, Claude takes it out and follows it. **A project is about you; a skill is about a task.** Where the recipe idea breaks: Claude follows a skill as written, but it is still Claude, so the wording of each result can differ from run to run.

A skill has three parts, and you will find them when you read yours:

- The **name**.
- The **description**, which is how Claude knows when to use it.
- The **steps**.

You will not write one by hand. You ask Claude in the chat where you did the work.

::::{admonition} Steps: Build, save, run and improve your email triage skill
:class: note
**What you need**

- **Create and edit files** turned on, from the tour. Check it is still on.
- The chat in Home Base where you made your inbox summary.

**Do this**

1. Open **Home Base** and, on the **Threads** tab, open the chat where you made your inbox summary.
2. Speak this:

   ```text
   Turn what we just did with my inbox into a skill called email triage. It should look at the last three days, sort everything into reply today, can wait, and ignore, and keep each line short. Ask me anything you need to know before you write it.
   ```
3. If Claude asks questions, answer them. Claude then shows a **Save plugin** card with the skill's name and description. Click **Content** to read the skill before you save it.
4. Click **Save**.
5. Click **Plugins** in the sidebar and find **Email triage** under **Your plugins**. It carries a **New** tag and the line "Skill · By you". There is no on/off switch on this list, only a **...** menu on each row.
6. Click **Email triage**. The **Overview** tab shows its name and description.
7. Click the **Files** tab, then **skills**, **email-triage** and **SKILL.md**.
8. Click the **</>** button at the top right of the file. The code view shows the three parts: the name, the description and the steps. (The eye button shows the formatted view, which hides the name and description.)
9. Open a new chat in Home Base and check that **Gmail** is switched on under **+**, then **Plugins**, then **Connectors**.
10. Run it. Ask without naming the skill:

    ```text
    What needs me in my email today?
    ```

    If Claude does not use the skill, type **/** and pick it from the list.
11. Improve it once, using what you noticed in the last stop. For example:

    ```text
    Update my email triage skill. Put anything from family, or from anyone I'm meeting this week, at the top, and for each reply-today item, add a one-line draft reply in the chat that I could send myself. Don't save drafts to my mailbox.
    ```
12. Save the new version the same way as step 4.
13. Open a new chat in Home Base, check that **Gmail** is switched on, run the skill again, and compare the two runs.

**You should see**

:::{figure} ../images/ch01-skill-save-card.png
:label: fig-ch01-skill-save-card
:alt: A request to create the email triage skill, answered by a Save plugin card for /email-triage with a Content link and Dismiss and Save buttons.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. This picture was made in a new chat with a shorter prompt, so Claude asked no questions and did not read the inbox: "Create a skill called email triage. It should look at the last three days of my email, sort everything into reply today, can wait, and ignore, and keep each line short. Don't read my inbox now, just write the skill." Your card comes after your own prompt and any questions. Look at the **Save plugin** card, with the **Content** link and the **Dismiss** and **Save** buttons.
:::

:::{figure} ../images/ch01-skill-saved.png
:label: fig-ch01-skill-saved
:alt: The Plugins page with the Skills filter chosen, listing Email triage, tagged New and "Skill · By you", between two plugins By Anthropic. Each row ends in a ... menu, with no on/off switch.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. Look at **Email triage** under **Your plugins**, tagged **New**, with the **Skills** filter chosen. A row for another plugin was cut out of the list.
:::

::::

:::{figure} ../images/ch01-skill-three-parts.png
:label: fig-ch01-skill-three-parts
:alt: The file skills/email-triage/SKILL.md in code view, with numbered circles on 1 the name line, 2 the description line and 3 the Steps heading. Two lines of the file are cut.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. Numbered circles mark 1 the name, 2 the description and 3 the steps. The picture shows part of the file: two lines are left out because they held a personal detail.
:::

A saved skill lives on the Plugins page, under the **Skills** filter tab. The app packages it as a plugin that holds one skill, which is why you see a plugin file list. If Claude gives you a file instead of a **Save plugin** card, click **Plugins**, then **Add**, then **Upload plugin**, and choose the file. (Older layout: **Customize**, then **Skills**, then **+**, then **Create skill**, then **Upload a skill**.)

If Claude does not use the skill on its own, check that it appears under **Your plugins** and that the description says clearly when the skill should be used. A clear description is what lets Claude pick the right skill.

The draft replies in your improved skill stay in the chat. Nothing is saved, sent or deleted in your mailbox, and sending still asks first.

**If you do a job more than once, make it a skill.** That is the habit this book builds. The second time you explain the same job to Claude, stop and say: "Turn what we just did into a skill."

Keep your skills tidy from the first one, the way you keep a recipe box: one job per skill, a name that says the job, and a description that says when to use it. The **Skills** filter on your Plugins page is your skill list. Once a week, read down the list, improve the skill that let you down, and delete the one you no longer use. Chapter 3 shows how to pack related skills into a plugin.

You now own a skill you built by asking, and the practice tasks below build three more.

---

(sec-ch01-summary)=
## Chapter summary

- **Sign in.** You have Claude Pro and the desktop app, on a personal account on a computer you own, and you wrote down your three things.
- **Talk.** Wispr Flow lets you speak your prompts. A long, messy, spoken request usually beats a short, typed one.
- **Take the tour.** You turned on file creation and computer use, set the permission to Manual if your screen has that setting, chose a model and an effort level, and know that a new task gets a new chat.
- **Add a project and connect.** Your Home Base project knows you, and your email and two or three more tools are connected. Reading may run freely. Sending, deleting and changing ask you first.
- **First skill.** You turned a real job into a skill, ran it, and improved it.

Next comes Chapter 2: you improve your skills and start a second brain, a private place online where your skills and notes live.

(sec-ch01-practice)=
## Practice before the next session

Use Wispr Flow for every prompt. Each skill below uses the same method: describe the outcome, let Claude ask you questions, read what it writes, run it, then improve it once.

1. Build a to-do skill that keeps your list in one file in your Claude Files folder, and use it for real for two days.
   Sample: [To-do skill](#app-a-todo).
2. Build a daily brief that reads today's calendar and the today section of your list, in under 150 words, and run it on three mornings.
   Sample: [Daily brief skill](#app-a-daily-brief).
3. Run your email triage skill on two more days, and write down one thing it gets wrong.
   Sample: [Email triage skill](#app-a-email-triage).
4. Pick the one of your three things that comes up most often, describe it to Claude the way you would explain it to a new assistant, and build a skill for it. Run it at least twice on real work and improve it once. Use the real file from that job, such as the spreadsheet or document you work from: put a copy in your Claude Files folder, add that folder to the chat with **Project or folder**, and name the file in your request. Ask for the result in the shape you hand on, such as a one-page document or a table, and Claude may open it beside the chat as an artifact. If the file is from work, check your employer's rules first and remove client and employee details from the copy.
   Sample: [First work skill](#app-d-first-work-skill).
5. Create a free GitHub account at github.com with your personal email, keep the password in your password manager and never in Claude, and turn on two-factor authentication when GitHub offers it.
   Sample: [Session 1 setup help](#app-f-session-1-setup).

If you have time, connect one more tool you use every week, with the same permission rules. Claude Academy has two short free lessons that fit this chapter: Intro to Projects, 7 minutes, and Getting started with connectors, 4 minutes. Bring four things to the next session: your four skills (email triage and the three from practice), the one thing email triage got wrong, your GitHub username (never your password), and anything that confused you or broke. That is useful, not a failure.

(sec-ch01-glossary)=
## Glossary

:::{glossary}
Pro plan
: Claude's paid plan for one person, with a five-hour limit and a weekly limit on how much you can use Claude.

Wispr Flow
: A small app that turns your voice into text in any app, including Claude.

Artifact
: Anything Claude makes that you would put in front of someone, such as a document, a deck or a dashboard, which opens beside the chat.

Computer use
: A desktop app capability, switched on in Settings, that lets Claude click and type in the apps on your computer, asking before it uses each one.

Model
: One of Claude's versions, such as Opus, Sonnet or Haiku, each with a different mix of strength and speed.

Effort
: A setting in the model menu that controls how hard Claude thinks before it answers.

Token
: A small piece of a word that Claude reads and writes, and the unit your plan's limits are counted in.

Context window
: Claude's working memory for one chat, holding your messages, files, connector results and Claude's replies.

Project
: A room with standing instructions and reference files, so every chat inside it already knows you.

Connector
: A link that lets Claude use one of your apps for you, with permissions you control.

Tool permission
: The rule for one connector tool: Always allow, Needs approval, Always ask, or Blocked.

Skill
: A written recipe for a job that Claude does the same way every time.
:::

(sec-ch01-resources)=
## Resources

- [Claude Help Center: What is the Pro plan?](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan) The price, the limits and what Pro includes.
- [Claude Help Center: Install Claude Desktop](https://support.claude.com/en/articles/10065433-install-claude-desktop) System requirements and install steps for Mac and Windows.
- [Wispr Flow Help Center: Set up Wispr Flow](https://docs.wisprflow.ai/articles/3152211871-setup-guide) Setup, permissions and the default shortcuts.
- [Wispr Flow Help Center: Use Flow hands-free](https://docs.wisprflow.ai/articles/6391241694-use-flow-hands-free) Talking for a long stretch without holding a key.
- [Claude Help Center: Change the model, effort, and thinking settings](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings) What each effort level is for.
- [Claude Help Center: How do usage and length limits work?](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) The five-hour limit, the weekly limit and the context window.
- [Claude Help Center: How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects) Projects in more detail.
- [Claude Help Center: Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) How to connect an app and manage its permissions.
- [Claude Help Center: Get started with Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) Manual and Auto modes, and "Always ask" for one tool.
- [Claude Help Center: Connect to Microsoft 365](https://support.claude.com/en/articles/15183774-connect-to-microsoft-365) Personal Microsoft accounts, including Outlook.com and Hotmail.
- [Claude Help Center: Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) Using and uploading your own skills.
- [Claude Academy: Work with Claude](https://academy.claude.com/collections/claude-for-work) Free short lessons, including Intro to Projects and Getting started with connectors.
