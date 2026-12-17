---
title: "Skills and a second brain"
short_title: "Skills and a second brain"
subtitle: "From notes in six places to one private place Claude can reach from anywhere"
description: "Make your skills sharper, let Claude browse for you with care, keep your notes in a private GitHub repository, write the CLAUDE.md file, and add your first agents."
label: ch-02-skills-and-a-second-brain
---

:::{figure} ../images/ch02-opener.png
:label: fig-ch02-opener
:alt: A wide filing cabinet with five numbered drawers in two rows: Sharpen a skill, Browse and Second brain on top, CLAUDE.md and First agents below. Drawer 3, Second brain, is pulled out with folders inside.
:class: dense
:width: 80%
:align: center

The whole chapter on one cabinet: five drawers, top row first.
:::

:::{dropdown} Text version of this image
Headline: Skills and a second brain.

1. Sharpen a skill.
2. Browse.
3. Second brain.
4. CLAUDE.md.
5. First agents.

A wide filing cabinet with five drawers in two rows, read left to right, top row first: drawers 1 to 3 on top, drawers 4 and 5 below. Drawer 3, Second brain, is pulled out with folders showing inside, and it is the one that stands out.
:::

> *A second brain is not a bigger memory. It is one drawer where everything goes.*

It is a Wednesday morning and Dana Reyes is on the train with only her phone. She wants the three promises she made to the Okafor team last week. One is in a chat she cannot find. One is in a note on her laptop at home. One is buried in an email thread. Claude is on her phone, and so are her skills, but there is no one place for Claude to look.

Her tools were fine. Her work had no home.

This chapter gives your work a home. By the time you finish here, your email triage skill is sharper than the one you built in Chapter 1, and you know when to let Claude drive your browser and when to keep it away. You also have a private place online for your notes, open from your phone, with a short file that tells Claude how you like to work, and your first agents, each leaving a file you read before you trust it.

(sec-ch02-sharpen)=
## Sharpen a skill

Is your email triage skill as good as it will ever be?

You built it in one conversation, from one week of mail, and next month's mail is different. A skill is a recipe card. **A skill gets better the way a recipe does: you cook it, notice what was off, and fix that one thing.** Where the idea breaks: Claude does not learn from a bad run unless you change the skill.

In Chapter 1 you wrote down one thing your triage skill got wrong. That note is the raw material. Dana's was this: a newsletter from a client's company landed in "reply today", and a short message from her manager, asking for one number by noon, landed in "can wait".

### Fix one thing at a time

Change one thing, then run the same test again, so you know what helped.

Four kinds of fix cover most cases:

- **Add a rule.** A plain sentence in the steps: "Anything from my sister or my manager is always in reply today." Rules suit things that are always true.
- **Add an example.** Two or three lines showing a message and its group. Examples teach a pattern a rule cannot say, such as "a receipt from a client is not a request".
- **Add a side file.** Put a long list, such as the people who matter, in a file inside the skill, and have the steps read it first.
- **Sharpen the description.** The description is how Claude decides to use the skill at all. Say when to use it and, if it helps, when not to. A saved skill's description is limited to 200 characters, so write it tight.

### Improve it from one mistake

You tell Claude what went wrong and let it propose the change. You read it before it is saved.

::::{admonition} Steps: Fix one mistake in your email triage skill
:class: note
**What you need**

- Your email triage skill, saved in Chapter 1.
- The one thing it got wrong, written down. If you have none, run the skill once more on the last three days and pick the item you disagree with most.
- A chat in your Home Base project, with **Gmail** switched on (**+**, **Plugins**, **Connectors**).

**Do this**

1. Open a new chat in **Home Base**. Speak this, with your own mistake in place of the example:

   ```text
   My email triage skill got one thing wrong. A newsletter from a client's company went into reply today, and a short note from my manager asking for one number by noon went into can wait. Look at the skill, tell me in two sentences why that probably happened, and propose the smallest change that fixes it. Show me the change before you save anything.
   ```
2. Read Claude's two sentences. If its reason does not match what you know about your mail, say so and ask again.
3. Read the proposed change. It should be a few lines, not a rewrite. If it is long, ask: "Smaller. Change only the lines that matter."
4. Ask Claude to save the new version of the skill. A **Save plugin** card appears, as in Chapter 1. Click **Save**.
5. Open **Plugins**, **Email triage**, **Files**, then **SKILL.md**, and click **</>**. The version menu above the files now reads one number higher, such as **Email triage v3 · current**; older versions stay in it.
6. Open a new chat in **Home Base**, check that **Gmail** is switched on under **+**, then **Plugins**, then **Connectors**, and run the skill on the same three days as before. Ask without naming the skill: "What needs me in my email today?"
7. Compare the two runs. Is the one item now in the right group? Did anything else move? If so, ask Claude to remove the change that caused it.

**You should see**

:::{figure} ../images/ch02-skill-improved.png
:label: fig-ch02-skill-improved
:alt: The Email triage skill page in the desktop app, Files tab, version menu Email triage v3 · current, and SKILL.md in code view with a new Always-urgent rule at the top of the steps.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. Taken on a Max plan; Pro may differ. Look at line 16, under `## Steps`: "**Always-urgent rule:** anything from the user's sister or their manager always goes in Reply today, whatever it says. This overrides the sorting rules in step 3." Above the files, the version menu reads **Email triage v3 · current**, after two fixes. The skill was built with invented details.
:::
::::

:::{seealso}
[Appendix A](#app-a-email-triage) prints the full email triage skill, with the two locks that make it safe: the text of the skill, and the permissions on your email connector.
:::

### Record a skill on a Mac

On a Mac, you can also show Claude a job instead of describing it. You do the job once while Claude records your screen and your voice, and Claude writes the skill. **Record a skill** sits in the **+** menu of the message box in the Mac desktop app.

:::{figure} ../images/ch02-record-a-skill-menu.png
:label: fig-ch02-record-a-skill-menu
:alt: The plus menu under an empty message box in the desktop app, open, with Record a skill fourth in the list, just below Add folder.
:width: 60%
:align: center

Claude desktop app, on the Mac, checked December 2026. Taken on a Max plan; Pro may differ. Look at **Record a skill**, fourth in the menu, after **Upload**, **Drive and artifacts** and **Add folder**. The rest of the page was cut.
:::

:::{figure} ../images/ch02-record-capture-bar.png
:label: fig-ch02-record-capture-bar
:alt: A dark floating bar with a red dot, the word Capturing and the elapsed time 0:13, a microphone level, and Discard and Done buttons.
:width: 60%
:align: center

Claude desktop app, on the Mac, checked December 2026. Taken on a Max plan; Pro may differ. Look at the bar while a recording runs: the time, the microphone, **Discard** and **Done**.
:::

::::{admonition} Steps: Record a skill
:class: note
**What you need**

- The Claude desktop app on a Mac, on a Pro, Max, Ultra or Team plan. Not on Windows.
- The file for the job open on screen, and nothing private on screen.

**Do this**

1. Click **New**, then **+** in the message box, then **Record a skill**.
2. A **Record a skill** box opens. Leave the microphone on and click **Start recording**. The first time, your Mac may ask for Accessibility and Screen recording permissions.
3. Do the job the way you always do, and say out loud what you are doing and why: "I open the overtime report, add up each person's hours, and flag anyone over ten." A bar reading **Capturing** and the time stays on screen while you work.
4. Click **Done** on the bar, or **Discard** to throw the recording away.
5. Wait while Claude reviews the recording. It proposes a new skill on a **Save plugin** card, or a change to a skill you already have.
6. Expand **Content** and read the skill. Then click **Save** (or **Update**), or **Dismiss**.

**You should see**

:::{figure} ../images/ch02-record-skill-proposal.png
:label: fig-ch02-record-skill-proposal
:alt: A chat that opens with an automatic message about a recorded demonstration and a Recorded demonstration chip of 48.9 seconds, then a Save plugin card for /overtime-flag-report with its description, Content, Dismiss and Save.
:width: 80%
:align: center

Claude desktop app, on the Mac, checked December 2026. Taken on a Max plan; Pro may differ. Look at the **Save plugin** card for **/overtime-flag-report** and its description, written from a 49-second recording. The **Recorded demonstration** chip above it holds the screenshots Claude kept.
:::
::::

Claude does more than copy your clicks. For the card above, it checked each total, noticed that the note to the manager was never written, and caught a name misspelled in what was typed. A recording can run for up to about ten minutes. It captures everything on your screen and everything you say, so never type a password while it runs. The recording becomes a chat with a **Recorded demonstration** chip, which keeps a set of screenshots from it; deleting that chat removes them. In the older layout, where the message box shows **Chat** and **Cowork**, choose **Cowork** first, then follow the steps. On Windows, describe the job in a chat as you did in Chapter 1.

:::{admonition} Try This
:class: tip
Open [Claude](https://claude.ai) and pick the skill you use most. Tell Claude what it got wrong the last time you used it, and ask for the smallest change that fixes it. Notice how small the right fix is. **Better skills come from many small fixes, not one big rewrite.**
:::

Your skill is sharper, and now you can give Claude a job that needs the open web.

---

(sec-ch02-browse)=
## Browse with Claude

What if Claude could open the page and click for you?

So far Claude has worked on things you handed it: a chat, a file, a folder, a connector. **Claude in Chrome** is a browser extension that lets Claude read, click and move through websites alongside you, in your own Chrome. It is like a colleague who takes the mouse while you watch. **It can do what you could do in a tab, so keep it to tabs where a mistake costs you nothing.** Where the idea breaks: a colleague knows what is private, and a browser tool knows only the rules you give it.

Claude in Chrome is available on the paid plans, including Pro, and works only in Google Chrome, not other browsers or phones. Anthropic describes it as "still risky" and asks you to read its safety guidance first.

### Install it and try one safe task

::::{admonition} Steps: Add Claude in Chrome and run one read-only task
:class: note
**What you need**

- Google Chrome on your computer.
- Your Claude account, signed in.
- Best, a separate Chrome profile with no banking, health or government accounts signed in. Anthropic recommends one. Install the extension in that profile.

**Do this**

1. In Chrome, open the Chrome Web Store, search for Claude in Chrome, and choose the one whose publisher is Anthropic.
2. Click **Add to Chrome**.
3. Sign in with your Claude account when asked.
4. Click the puzzle-piece icon in the Chrome toolbar, then the thumbtack next to **Claude**.
5. Grant the permissions it asks for.
6. Open a public reference page with nothing personal on it, such as an encyclopedia article.
7. Click the Claude icon in the toolbar. A side panel opens beside the page.
8. Click the hand button beside **+** under the panel's message box. Under **Permission mode**, leave it on **Manual**: "Claude asks before using new tools or opening new sites." Do not choose **Auto**, which "runs on its own and pauses to ask if anything looks unsafe."
9. Type or speak this request:

   ```text
   Read this page and tell me, in three bullet points, what it says. Do not click anything and do not fill in anything.
   ```
10. If the panel asks for permission, allow it for this one time only.

**You should see**

:::{figure} ../images/ch02-chrome-side-panel.png
:label: fig-ch02-chrome-side-panel
:alt: Chrome with the Wikipedia article Filing cabinet on the left and the Claude side panel on the right: the request, Claude's reply, and the Permission mode menu open with Manual ticked.
:width: 80%
:align: center

Claude in Chrome, on the Mac, checked December 2026. Taken on a Max plan; Pro may differ. Look at the panel on the right: the request, a **Read page text** row, the reply "I just read the text on the page. I didn't click or type anything." and the first bullet. The **Permission mode** menu is open, with **Manual** ticked and **Auto** below it. Page: Wikipedia, "Filing cabinet", text CC BY-SA 4.0; photo "Metal File Cabinet.jpg" by Verloren Hoop, CC BY-SA 3.0, Wikimedia Commons. Neither is under this book's license. Browser bars are cut.
:::
::::

An older version of the extension names the choices differently, such as **Manually approve** or **Ask before acting**: choose the one that asks first.

### Where not to use it

Claude in Chrome can capture what is on the screen in the tabs it works in. So: **keep it away from anything you would not hand to a stranger standing behind you.** In practice:

- **Banking, investing and card numbers.** Money moves with a click.
- **Health, legal and tax portals.**
- **Your email in the browser.** Use your email connector, with the permissions you set tool by tool.
- **Pages where one click cannot be undone.** Buying, sending, deleting, submitting, posting, accepting terms.
- **Client files, employee records and other people's private details.**
- **Sign-in pages.** You sign in yourself. Never ask Claude to type a password.
- **Any page you would not want stored.** In the newer side panel, the conversation, with what Claude saw, is saved to your Claude history.

A page can also hide orders meant for an AI. Treat what a page says as information, never as an order. If Claude starts opening sites you did not expect, or asks for private details, stop the task.

### Good first jobs

Start with read-only work on public pages, such as comparing three venues in a table. After a few go well, let Claude fill in a form, but stop before the last button. **You press the final button, always.**

The habit from Chapter 1 holds in the browser too. When you catch yourself doing the same browser job a second time, ask Claude in the side panel to turn it into a skill. This works in the newer side panel, which saves its conversations to your Claude history, and a skill you save there runs in the desktop app as well. The newer panel reaches Pro accounts in stages. In the older, classic panel, save the request as a shortcut instead, and type "/" in the panel to use it again.

:::{admonition} Try This
:class: tip
Open [Google Chrome](https://www.google.com/chrome/), click the Claude icon on a public page that matters to your week, and ask it to compare three options in a table. Notice the one thing you would not have trusted it to do. **Add it to your own list of tabs Claude stays out of.**
:::

Next you give your work a home, so what Claude makes does not vanish when the chat closes.

---

(sec-ch02-second-brain)=
## Build a second brain

Where do your notes, your skills and your finished work live right now?

For most people the answer is "in six places". A second brain is one private place where your notes, skills and finished work all go, so that you and Claude both know where to look. **A second brain is a habit, one place for everything, plus a place Claude can read.** Where the idea breaks: a brain remembers by itself, and this one holds only what you or Claude put in it.

This book makes the place a **private GitHub repository**. A repository, or repo, is a folder that keeps every version of every file, stored on GitHub's servers. Private means only you can see it. It is free, you reach it from your computer, a browser and your phone, and Claude can work inside it in the cloud with your laptop closed.

You type no commands and install nothing. Claude runs every command for you. This part happens in a browser or the phone app, so it is the same on Windows and Mac.

You need the free GitHub account from Chapter 1's practice. If you have none, make one first, with two-factor authentication on.

### Make the repository and connect Claude

::::{admonition} Steps: Create a private repository called second-brain
:class: note
**What you need**

- Your GitHub account, signed in on [github.com](https://github.com).

**Do this**

1. At github.com, click the **+** at the top right, then **New repository**.
2. On the **Create a new repository** page, in **Repository name**, type **second-brain**, or a name of your own. GitHub confirms "second-brain is available."
3. Under **Choose visibility**, choose **Private**. This is the most important click. A public repository can be read by anyone.
4. Switch **Add README** to **On**. Cloud sessions need a repository with at least one file in it.
5. Leave **Description** empty and **Add .gitignore** and **Add license** as they are (**No .gitignore**, **No license**), and click **Create repository**. You land on its page, with **README.md** listed.

**You should see**

:::{figure} ../images/ch02-github-new-repo.png
:label: fig-ch02-github-new-repo
:alt: GitHub's Create a new repository page with the name second-brain marked available, visibility set to Private and Add README switched On.
:width: 80%
:align: center

GitHub, in a web browser, checked December 2026. Look at **Repository name** set to second-brain, **Choose visibility** set to **Private**, and **Add README** switched **On**. The **Owner** box, which shows your account name, is covered.
:::
::::

**Connect GitHub to Claude, once.** Claude's GitHub app must see a private repository, and you choose which ones. This is the access rule for the whole book: **give Claude the one repository it needs, not your whole GitHub account.**

::::{admonition} Steps: Let Claude reach only your second-brain repository
:class: note
**What you need**

- A paid Claude plan. Cloud sessions are on Pro and above.
- The repository from the last box.

**Do this**

1. In a web browser, go to [claude.ai/code](https://claude.ai/code) and sign in with your Claude account.
2. Click the button to connect GitHub. GitHub opens its own page.
3. Sign in to GitHub there if asked, and approve the request. You never give your GitHub password to Claude.
4. When Claude asks you to install the Claude GitHub App, continue. Do not skip it: a private repository works only when the app is installed on it.
5. Under **Repository access**, choose **Only select repositories**, not **All repositories**. Open **Select repositories** and pick **second-brain**. GitHub shows "Selected 1 repository." and the repository below it.
6. Click the green button at the bottom. If the app was already on your account, GitHub shows this section on its configure page and the button reads **Save**, as in the picture. GitHub sends you back to Claude, which sets up a starting environment for you (the documentation calls it **Default**).

**You should see**

:::{figure} ../images/ch02-github-app-install.png
:label: fig-ch02-github-app-install
:alt: GitHub's Repository access section with Only select repositories chosen, Selected 1 repository, the private second-brain repository listed, and the Save and Cancel buttons.
:width: 80%
:align: center

GitHub, in a web browser, checked December 2026. Look at **Only select repositories**, "Selected 1 repository." and **second-brain** with its lock icon, above **Save** and **Cancel**. Your account name, before the repository name, is covered.
:::
::::

To take the access back, on GitHub click your profile picture, then **Settings**, **Applications** and **Installed GitHub Apps**. Click **Configure** next to the Claude app, then **Uninstall**.

### Work in the cloud

A cloud session is a Claude Code session that runs on Anthropic's computers instead of yours. You describe a task, Claude works in a copy of your repository, and the result waits for your review. It keeps running after you close your laptop. It counts toward your plan's limits, with no separate charge for the machine.

Start the first session, which lays out your folders, in the safest mode. **Plan** means Claude explains what it intends to do before it changes anything. Start every new kind of job in Plan.

::::{admonition} Steps: Start a cloud session in Plan mode and lay out your folders
:class: note
**What you need**

- Claude connected to your **second-brain** repository.

**Do this**

1. At [claude.ai/code](https://claude.ai/code), click the first control under the message box, the repository selector, and choose **second-brain**. Leave the environment as it is.
2. Click **+** in the message box, choose **Permission mode**, then **Plan**. (Cloud sessions offer **Auto**, **Accept edits** and **Plan**, and no mode that asks before every change. Plan is the nearest one.)
3. Speak this:

   ```text
   This repository is my second brain. Propose a simple folder layout for it: a folder for notes, one for projects, one for people, one for deliverables Claude produces, and a place for skills and agents. Explain each folder in one line. Do not create anything yet.
   ```
4. Claude answers with a card, **Claude proposed a plan**. Read it. To change it, click **Revise…** and say what to change, such as "call the deliverables folder briefs". **Reject** throws the plan away.
5. When the plan is right, do not click the big button, **Accept and use auto mode**: it switches the session to Auto. Click the arrow beside it and choose **Accept**. The mode below the message box now reads **Accept edits**.
6. If Claude asks "Allow Claude to run this command?", read the command, then click **Allow once**. **Always allow** lasts for the rest of this session, and **Deny** refuses. Keep to **Allow once** while you learn.
7. Wait for the session to finish. A card such as **Create 4 files** appears in the chat, with each new file and its added lines, and the **Changes** tab opens in the panel on the right. (If the panel is closed, click **View changes** on the card.)

**You should see**

:::{figure} ../images/ch02-code-session.png
:label: fig-ch02-code-session
:alt: A cloud session: Claude's reply and a Create 4 files card with four README.md files on the left, the Changes tab with each file's one added line on the right, and second-brain, Cloud and Accept edits below the message box.
:width: 80%
:align: center

Claude Code on the web, checked December 2026. Taken on a Max plan; Pro may differ. Look at the **Create 4 files** card, with **View changes**, and the **Changes** tab on the right, with each new README.md and its one added line. The mode below reads **Accept edits**. Claude's reply says it did not open a pull request. The message box holds a reply that was being typed.
:::
::::

GitHub does not keep an empty folder, so Claude puts a one-line README.md in each new folder, as in the picture. Claude may also warn that a README.md inside `.claude/agents/` could be read as an agent, and suggest a name like `_README.md`. Either way works.

Dana's layout, once all her folders were in place:

```text
second-brain/
  README.md
  CLAUDE.md          (written in the next section)
  notes/             what I want to remember
  projects/          one file or folder per project
  people/            who matters, and what I owe them
  briefs/            research Claude has done for me
  plans/             plans Claude has written for me
  archive/           old files, never deleted
  .claude/
    skills/          skills that live only in this repository
    agents/          my agents, as files
```

**Review the changes, then accept them.** A cloud session does not write straight into your repository's main copy. It commits and pushes its work on its own to a separate branch, named **claude/** and a few random words, which is a side copy of the repository. It never merges. You decide whether the work goes in. **A cloud session proposes. You accept.**

::::{admonition} Steps: Review a session's changes and accept them
:class: note
**What you need**

- A finished session with new files listed in its **Changes** tab.

**Do this**

1. In the session, click **View changes** on the card in the chat, or the **Changes** tab in the panel on the right.
2. Read each file. Added lines are marked in green, with a count such as **+1** beside the file name. You should see only the folders and files you agreed to.
3. If something is wrong, say so in your next message. Claude fixes it and pushes again.
4. When you are happy, ask Claude: "Open a pull request for these changes." Claude opens it on GitHub. A pull request is GitHub's way of saying "here are some changes, please accept them". (The **Changes** panel also has a **Create PR** button, but in our test it did not produce a pull request. Asking Claude worked every time.)
5. Open the pull request from the link Claude gives, or from your repository's **Pull requests** tab on GitHub. Read the description Claude wrote, and click **Files changed** to look once more. Click **Merge pull request**, then confirm.
6. Open your repository's page in a new tab and check that the folders are there.

**You should see**

:::{figure} ../images/ch02-github-merge.png
:label: fig-ch02-github-merge
:alt: A GitHub pull request with Claude's description of the new folders, one commit marked Verified, the message No conflicts with base branch, and the green Merge pull request button.
:width: 80%
:align: center

GitHub, in a web browser, checked December 2026. Look at the tabs, with **Files changed 4**, the description Claude wrote, starting "Adds the starting folder layout for the second brain", and the green **Merge pull request** button under "No conflicts with base branch". The name and avatar of the account that opened it are covered.
:::
::::

If a file you expect is missing, the changes may not be pushed yet. The **Changes** panel shows **Pushed commits only**. Ask Claude to commit and push.

### Take it with you

**Reach it from your phone.** Your second brain follows you. In the phone app's **Code** tab you can start a session, send a message to a running one, or read what a finished one did. Install the Claude app, sign in with the same account, open the **Code** tab, start a session on **second-brain**, set the mode to **Plan** if the app shows a mode menu, and dictate: "List the folders in this repository." Then open the same session at claude.ai/code. It is the same conversation, with the same model and environment.

:::{figure} ../images/ch02-phone-code-tab.png
:label: fig-ch02-phone-code-tab
:alt: The Claude iPhone app on the Code tab, in a session titled Weekly operations status note, with Claude's list of the repository's folders and the message box below.
:width: 60%
:align: center

Claude phone app, on an iPhone, checked December 2026. Taken on a Max plan; Pro may differ. Look at the **Code** tab, third in the bottom bar, and the reply: "The repository has 12 folders:", starting with .claude/, .claude/agents/, .claude/hooks/, Locked/, Private/, briefs/, data/ and notes/. Below, **Opus 5.5 High**, the same chip as on the web. The session is a later one, so it holds folders from Chapters 3 and 4. The picture joins three parts of one screen; the status bar and the prompt, "List the folders in this repository.", are cut.
:::

:::{dropdown} Optional: keep a backup of your skills in the repository
Cloud sessions load the skills turned on in your Claude account, so a copy here is only for comparing versions. Keep it in `notes/skills-backup/`, not `.claude/skills/`, so a session never sees two skills with one name.

1. In the desktop app, open **Plugins**, your skill, **Files**, then **SKILL.md**. Click **</>** and copy the text.
2. In a cloud session, ask: "Create notes/skills-backup/email-triage/SKILL.md with exactly this text," and paste it. Review and accept the change.

If a session ignores a skill, name it, or type **/** and pick it.
:::

**A few rules for the repository.** Never put a password, card number, API key or ID number in it, even though it is private. Keep other people's private details out. Sessions share your plan's limits, so run one at a time while you learn. An idle session can expire, but reopening it at claude.ai/code brings the conversation back.

:::{admonition} Try This
:class: tip
Open [your second-brain repository](https://github.com) and, in a cloud session, add one real note, such as the three promises you made last week, by dictating them. Review the change, accept it, and then open the repository from your phone. **A second brain starts with one real note.**
:::

Your second brain exists. Next you write the file that tells Claude how you like to work.

---

(sec-ch02-claude-md)=
## Write CLAUDE.md

How many times have you told Claude the same thing about how you work?

In Chapter 1, your Home Base project held standing instructions for your chats. A cloud session on your repository does not open that project. Its briefing is a file named **CLAUDE.md** at the top of the repository, which Claude Code reads at the start of every session. It is a note on your office door. **CLAUDE.md is the briefing Claude reads before every session in this repository.** Where the idea breaks: Claude treats it as guidance, not as a lock. It usually follows the file, but it can miss a line, so nothing that must never happen belongs only in CLAUDE.md. Chapter 4 shows how to make a rule stick.

### What goes in it

Keep it short: Anthropic advises under 200 lines, and instructions concrete enough to check. "Put research in the briefs folder" is useful. "Stay organized" is not. Cover who you are, where things go, how you like answers, and what Claude may and may not do. A sample, in Dana's words:

```text
# Second brain: Dana Reyes

## Who I am
I am an operations manager at a small distribution company. I am not a developer.
Explain things in plain words.

## How this repository works
- notes/ holds what I want to remember. people/ holds who matters.
- briefs/ holds research you do for me. plans/ holds plans you write.
- Every task you finish leaves one file in briefs/ or plans/. Name it
  with the date and a short title, such as YYYY-MM-DD-venue-options.md,
  with today's date.

## How I like answers
- Short. Lead with the answer. Put every web claim next to its link.
  If you could not check something, say so.

## Rules
- Never put a password, card number, key or ID number in any file.
- Do not delete files. Move them to archive/. Plan first.
- I review and accept every change. Never merge anything yourself.
```

### Let Claude interview you

You do not write it yourself. You let Claude ask the questions, as you did for your project.

::::{admonition} Steps: Write CLAUDE.md by interview and check that Claude reads it
:class: note
**What you need**

- A cloud session on your **second-brain** repository, in **Plan** mode.
- Wispr Flow or your phone's dictation.

**Do this**

1. Start a new session on your repository, in **Plan**.
2. Speak this:

   ```text
   Interview me to write the CLAUDE.md file for this repository. Ask one question at a time, at most ten: who I am, what this repository is for, how I like answers, what you may and may not do here, and what skills and agents live here. Then show me the file, under 100 lines, in plain words. Do not save it until I say so.
   ```
3. Answer by voice.
4. When Claude shows the file, read it aloud and fix anything wrong.
5. Say: "Save it as CLAUDE.md at the top of the repository." When the **Claude proposed a plan** card appears, click the arrow beside **Accept and use auto mode** and choose **Accept**, as before.
6. Open the **Changes** tab and check the file. Ask Claude to open a pull request, then merge it on GitHub, as in the last section.
7. Start a new session on the repository. Ask: "What do you know about how I want you to work here?" Claude's answer should repeat the rules you wrote.
8. Optional, in the same new session: type **/context** and look for CLAUDE.md under **Memory files**.

**You should see**

:::{figure} ../images/ch02-claude-md-diff.png
:label: fig-ch02-claude-md-diff
:alt: The Changes tab showing a new CLAUDE.md with 21 added lines in green, from the heading Second brain: Dana Reyes through the sections Who I am, How this repository works, How I like answers and Rules.
:width: 80%
:align: center

Claude Code on the web, checked December 2026. Taken on a Max plan; Pro may differ. Look at **CLAUDE.md** with **A +21** beside it: all 21 lines are new, shaded green, and they are the invented sample from this section, word for word.
:::
::::

Change it any time: add a line when you notice you said something twice, and remove one that no longer applies. The repository keeps the history.

:::{admonition} Try This
:class: tip
Open [your repository on GitHub](https://github.com), read your CLAUDE.md, and delete one line that is vague. Replace it with one rule that is concrete enough to check, such as a folder name or a file name format. **A rule you can check beats a wish.**
:::

The briefing is in place, so the repository can host workers with jobs of their own.

---

(sec-ch02-agents)=
## Meet your first agents

You have skills, a place to keep them, and a briefing. What is still missing?

Claude is your chief of staff, and these are the first members of its team. An **agent** is a helper Claude hands a piece of work to, which works in its own space, with its own instructions, and hands back a result. **A skill is how a job is done, and an agent is who does it.** Where the idea breaks: an agent is still Claude underneath, so it makes the same kinds of mistakes and needs the same review.

This chapter builds three: the **researcher**, the **creator** and the **prompt engineer**. Chapter 3 adds the orchestrator, who runs the team, and the critic, who checks the work.

### Agents are files

An agent is a plain text file. It lives in the `.claude/agents/` folder of your repository. The top has a short block, called frontmatter, with the agent's name and a one-line description. Below it are the instructions in plain words.

The top of the prompt engineer you will copy from Appendix B looks like this:

```text
---
name: prompt-engineer
description: Writes or reviews the instructions and description for another agent or skill. Use when building a new agent or when one gives weak results. Returns the finished file and a short review.
tools: Read, Write, Glob, Grep
model: opus
effort: high
color: purple
---
```

Three things to take from it. The **description** is how Claude decides when to hand work to this agent, so keep it short and careful. The **tools** line limits what the agent may use, so a researcher can read and search but cannot change your files. And **model** sets which Claude does this job, which is how you keep a team inside a Pro plan's limits. **Effort** sets how hard that model thinks, from low to max.

A cloud session loads the agents in your repository's `.claude/agents/` folder, not ones kept only on your computer.

**Start with the prompt engineer.** Before you write any other agent, copy in the one that writes the instructions for the rest. The **prompt engineer** is an agent whose only job is to write and improve the instructions and the one-line description of other agents.

[Appendix B](#app-b-prompt-engineer) prints a ready-made prompt engineer you can copy as it stands. Chapter 3 explains how it works inside.

::::{admonition} Steps: Add the prompt engineer to your repository
:class: note
**What you need**

- A cloud session on your **second-brain** repository, in **Plan** mode.
- The prompt engineer's text from [Appendix B](#app-b-prompt-engineer).

**Do this**

1. Open the [Appendix B entry for the prompt engineer](#app-b-prompt-engineer) and copy the whole file, from the first line of frontmatter to the end.
2. In a new cloud session, ask:

   ```text
   Create the file .claude/agents/prompt-engineer.md with exactly the text I paste next. Do not change a word.
   ```
3. Paste the text and send it. If the **Claude proposed a plan** card appears, read it, then choose **Accept** from the arrow beside **Accept and use auto mode**.
4. Open the **Changes** tab. Check that the file begins with three dashes and a name line.
5. Ask Claude to open a pull request, then merge it on GitHub.
6. Start a new session on the repository, so it loads the new file. Ask: "Which agents do you have in this repository?" Claude should name the prompt engineer, with its model and effort. It may also list built-in agents, such as general-purpose, Explore and Plan, and then your skills.

**You should see**

:::{figure} ../images/ch02-agents-in-repo.png
:label: fig-ch02-agents-in-repo
:alt: The second-brain repository on GitHub open at .claude/agents, listing README.md and six agent files, from agent-recommender.md to researcher.md.
:width: 80%
:align: center

GitHub, in a web browser, checked December 2026. Look at the files in `.claude/agents`. The picture was taken after every agent in Chapters 2 and 3 was added: README.md, agent-recommender.md, code-developer.md, creator.md, critic.md, prompt-engineer.md and researcher.md. After this step, yours holds README.md and prompt-engineer.md. The commits are by the invented Dana Reyes.
:::
::::

### Build the researcher

The researcher takes a question and returns a sourced brief, saved in `briefs/`.

**Let research sessions read the web.** Every cloud session runs in an environment, a saved setting for what the session may reach. **Network access** has three levels: **None**, **Limited** and **Full**. The starting environment Claude made for you has limited access: it can search the web, but it can open only a short list of sites, such as GitHub and software libraries. A researcher there finds titles and links but cannot read the pages. Make a second environment for research, once:

1. At [claude.ai/code](https://claude.ai/code), on the screen where you start a session, click the first control under the message box, the repository selector.
2. Choose **Environments**, then **New environment**. (The menu also lists **Auto** and **Other machines**.)
3. In **Name**, type **Research**.
4. Click **Network access** and choose **Full**.
5. Leave **Repositories**, **Network secrets**, **Setup script** and **Environment variables** as they are.
6. Click **Add environment**.

:::{figure} ../images/ch02-research-environment.png
:label: fig-ch02-research-environment
:alt: The New environment dialog with Name set to Research, no repositories yet, Network access set to Full, the other settings unset, and the Cancel and Add environment buttons.
:width: 80%
:align: center

Claude Code on the web, checked December 2026. Taken on a Max plan; Pro may differ. Look at **Name** set to **Research** and **Network access** set to **Full**, before you click **Add environment**. The other rows read **No repositories yet.**, **Network secrets** None, **Setup script** Not set and **Environment variables** None.
:::

Use **Research** only for research, and for everything else leave a session on the environment it starts with. A session that can reach any site can also send what it reads to any site, which is one more reason your repository never holds a password, a card number or anyone's private details.

A good question names what you will do with the answer: not "tell me about venues" but "I need a room for twelve on a weekday morning, near a train line, under a set price. Compare three options." Use a real question of your own.

::::{admonition} Steps: Build a researcher agent and get its first brief
:class: note
**What you need**

- The prompt engineer in your repository.
- A real question you want researched, which needs facts from the web.

**Do this**

1. Start a cloud session on your repository, in **Plan**. Speak this:

   ```text
   Use the prompt-engineer agent to write a new agent called researcher. Its job: take a question, search the web, read the pages, and return a sourced brief. It reads and searches only and never changes a file. Every claim must have a link next to it, and anything it could not check must be marked as unchecked. Keep the description under two sentences. Show me the file before saving it.
   ```
2. Read the file Claude shows: the description, the tools line and the rules about links.
3. Ask for changes by voice.
4. Say: "Save it as .claude/agents/researcher.md." When the **Claude proposed a plan** card appears, choose **Accept** from the arrow beside **Accept and use auto mode**.
5. Review and merge the change, as before.
6. Start a new session on your repository. In the first control under the message box, choose **Environments**, then **Research**. Set the mode to **Plan**, and ask your real question:

   ```text
   Use the researcher agent. My question: <your question, with what you will do with the answer>. When it returns, save its brief as a file in briefs/, named with today's date and a short title.
   ```
7. Read the plan, choose **Accept** from the arrow beside **Accept and use auto mode**, and wait. The brief appears as a new file in the **Changes** tab.
8. Read the brief. Click two of its links and check that each says what the brief claims. Do not skip this: when we checked the ten links in the brief in the picture, one led to an error page.
9. Ask Claude to open a pull request, merge it on GitHub, then open the file from your phone.

**You should see**

:::{figure} ../images/ch02-brief-file.png
:label: fig-ch02-brief-file
:alt: A brief titled Team lunch for 12: three public venues in Chicago, with a checked date, a short answer, and a table comparing three venues by booking, cost and food, a link beside each claim and some facts marked Unchecked.
:width: 80%
:align: center

GitHub, in a web browser, checked December 2026. Look at the line under the title, 'Checked 2026-12-16. "Unchecked" means I could not confirm it from a source.', the **Answer**, and the table of three Chicago venues by **How to book**, **Cost** and **Food allowed?**. The sales kit PDF link was the dead one. The question is invented; the venues are real, so check prices and rules first.
:::
::::

Read the tools line of the file Claude shows you. A researcher needs to search, open pages and read, so its line should hold WebSearch, WebFetch, Read, Grep and Glob, and nothing that writes, sends or deletes. **An agent should have only the tools its job needs.**

### Build the creator

The creator makes the thing: a plan, a draft, a summary. Its first job is a plan for the week ahead in `plans/`, from a copy of your to-do list.

::::{admonition} Steps: Build a creator agent that writes a week-ahead plan
:class: note
**What you need**

- A copy of today's to-do list in the repository, as `notes/todo.md`. Your to-do skill still keeps the real list; the plan works from this copy, so copy it again before each weekly plan. To make the copy, open `todo.md` in your Claude Files folder, copy all of it, and in a cloud session ask Claude to create `notes/todo.md` with exactly that text.

**Do this**

1. In a new cloud session, in **Plan**, speak this:

   ```text
   Use the prompt-engineer agent to write a new agent called creator. Its job: read the copy of my to-do list in notes/todo.md and write a plan for the week ahead as a file in the plans folder. It may read anything but must write only in plans. The plan lists the top three things for each day, and what to drop if the week runs short. Keep the description under two sentences. Show me the file before saving it.
   ```
2. Read the file and ask for changes.
3. Save it as `.claude/agents/creator.md`, accepting the plan the same way, then review and merge.
4. Open a new session and ask: "Use the creator agent to write my plan for next week."
5. When it finishes, type **/context** to see how much of the session is in use, then **/clear** before the next task, so the next job starts with empty context. Both work in cloud sessions.
6. Read the plan in the **Changes** tab. Is every item from your list? Did it invent a meeting? Fix anything wrong by voice, then ask for a pull request and merge it.

**You should see**

:::{figure} ../images/ch02-plan-file.png
:label: fig-ch02-plan-file
:alt: A file headed Week plan, with a heading for each day from Monday to Friday and three numbered items under each.
:width: 80%
:align: center

GitHub, in a web browser, checked December 2026. Look at **Week plan**: a heading for each day, Monday to Friday, and three numbered items under each, such as "Confirm the dock schedule with the night shift lead." Only the days are shown. If your plan leaves out the list of what to drop, ask for it. The plan, the companies and the people are invented.
:::
::::

Read the creator's tools line too: Read and Write, and nothing that sends or deletes. Write can change any file, not only files in `plans/`, so read the changes before you merge. It cannot see your calendar, so paste your meetings into the request.

Two rules hold for every run:

- **Every run leaves a file.** A brief goes in `briefs/`, a plan in `plans/`. An answer that exists only in the chat is gone when the session closes.
- **You read it before you act on it.** Click the links. Check a number. Ask yourself: what would I do if this were wrong? Chapter 3 adds a critic to share this check, but the check is never skipped.

:::{admonition} Try This
:class: tip
Open the **Code** tab in the Claude app on your phone and, in a session that uses your **Research** environment, if the app shows the menu, ask the researcher a question you really have this week. Notice whether you could use what it returns as it stands. **An agent that leaves a file you can use is worth ten answers you have to retype.**
:::

You have a researcher and a creator, working from a second brain you can reach from anywhere. In the next chapter, you add the people who run them and check them.

---

(sec-ch02-summary)=
## Chapter summary

- **Sharpen a skill.** You improved your email triage skill with one small change, tested on the same mail, and the old version stays in the version menu.
- **Browse with Claude.** You ran one read-only task. Keep it off money, health, email and any page where a click cannot be undone.
- **Build a second brain.** Your private repository holds your notes and finished work. A cloud session proposes, and you accept.
- **Write CLAUDE.md.** A short file in plain words tells Claude who you are and how this repository works. It is guidance, not a lock.
- **Meet your first agents.** A prompt engineer, a researcher and a creator, and each run leaves a file you read.

Next comes Chapter 3: you add an orchestrator to run the team and a critic to check its work.

(sec-ch02-practice)=
## Practice before the next session

1. Run the researcher and the creator on two real tasks each, and start at least one from your phone. Every run must leave a file in the repository.
   Sample: [Researcher](#app-b-researcher), [Creator](#app-b-creator), and [First work skill](#app-d-first-work-skill) for work.
2. Fix one more mistake in a skill, the same way: one mistake, one small change, the same test, and a note of what you changed.
   Sample: [Daily brief skill](#app-a-daily-brief).
3. Try one Claude in Chrome task on a public page with nothing sensitive on it, and write down the one thing you would not let it do.
   Sample: the list under [Browse with Claude](#sec-ch02-browse) in this chapter.
4. Read your CLAUDE.md out loud once. Delete one vague line and add one rule you can check.
   Sample: [Prompt engineer](#app-b-prompt-engineer), whose standard for instructions also suits CLAUDE.md.

Bring your briefs and plans, the one place an agent got something wrong, and anything that broke.

(sec-ch02-glossary)=
## Glossary

:::{glossary}
Claude in Chrome
: A browser extension that lets Claude read, click and move through websites in your own Chrome, alongside you.

Repository
: A folder that keeps every version of every file, stored on GitHub. Also called a repo.

Cloud session
: A Claude Code session that runs on Anthropic's computers instead of yours, and keeps running when your laptop is closed.

Branch
: A side copy of a repository where changes wait until you accept them.

Pull request
: GitHub's way of saying "here are some changes, please accept them". You read the changes and merge them into the main copy.

CLAUDE.md
: A short file at the top of a repository that Claude reads at the start of every session, to learn who you are and how you want it to work.

Researcher
: An agent that turns a question into a sourced brief.

Creator
: An agent that makes the deliverable, such as a plan or a draft.

Prompt engineer
: An agent whose only job is to write and improve the instructions of other agents.
:::

(sec-ch02-resources)=
## Resources

- [Claude Help Center: Get started with Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) Availability, install steps and the side panel.
- [Claude Code Docs: Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web) GitHub access, cloud sessions, the Changes panel and expiry.
- [Claude Code Docs: How Claude remembers your project](https://code.claude.com/docs/en/memory) What goes in CLAUDE.md, and how long it should be.
- [Claude Code Docs: Create custom subagents](https://code.claude.com/docs/en/sub-agents) The agent file, its fields and how Claude chooses an agent.
- [Claude Help Center: Use Claude in Chrome safely](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) The risks, prompt injection and what to avoid.
- [Claude Code Docs: Configure cloud environments](https://code.claude.com/docs/en/cloud-environments) Network access, and what a session loads from your repository and account.
- Picture credit for the Claude in Chrome figure: [Wikipedia, "Filing cabinet"](https://en.wikipedia.org/wiki/Filing_cabinet), text under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); photo ["Metal File Cabinet.jpg"](https://commons.wikimedia.org/wiki/File:Metal_File_Cabinet.jpg) by Verloren Hoop, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) (also GFDL 1.2), via Wikimedia Commons.
