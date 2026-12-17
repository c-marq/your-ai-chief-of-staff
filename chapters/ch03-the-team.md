---
title: "The team"
short_title: "The team"
subtitle: "From one assistant to a small team that checks its own work"
description: "Hand the work to a team of agents, add a critic on a different model, run the full loop, and keep your keys secret."
label: ch-03-the-team
---

:::{figure} ../images/ch03-opener.png
:label: fig-ch03-opener
:alt: A central card showing three figures, Your team, with short spokes out to six numbered cards around it, clockwise from the top right: Orchestrator, Critic, Full loop, Recommended agents, Specialists and Keys, the one that stands out.
:class: dense
:width: 80%
:align: center

The whole chapter on one page: one team in the middle and six pieces around it.
:::

:::{dropdown} Text version of this image
Headline: The team.

Center: Your team.

1. Orchestrator.
2. Critic.
3. Full loop.
4. Recommended agents.
5. Specialists.
6. Keys.

Six short spokes join the central card to the six numbered cards, which run clockwise from the top right. Card 6, Keys, is the one that stands out.
:::

> *Nobody should check their own work, and that includes your assistant.*

It is late Friday afternoon. You asked Claude for a one-page recommendation on a new scheduling tool, and the draft looks sharp. It is also wrong in one place: it quotes a price from a page that changed in the spring. You catch it only because you happen to know the number. Next week you may not.

A good draft with one wrong number is more dangerous than a rough one, because you stop looking. What was missing was a second reader.

This chapter builds the team that does. By the time you finish here, your second brain holds a written roster of agents and a critic that runs on a different model from the one that wrote the draft. You have run one real task through the whole loop, from request to a deliverable that survived a critique. You have asked Claude which agents you need, and had two of them built. You have also seen how two specialists work, one that writes code and one that makes pictures, and you know how a key that spends money stays secret.

(sec-ch03-orchestrator)=
## The orchestrator

Who decides which helper gets which job?

A chief of staff knows who is good at what, hands out the work, and checks what comes back before it reaches you. In this book, Claude plays that role. When you talk to Claude in your second brain from Chapter 2, that main conversation is the **orchestrator**: it reads your request, decides which agents should work on it, sends them off, and puts the results together. **The orchestrator is the one that hands out the work and checks what comes back, so you talk to one assistant and a team does the job.** Where the idea breaks: a real manager can see how busy people are. Claude cannot see your plan limits, so you set the rules for how many helpers may work at once.

An agent, in the sense of Chapter 2, is a helper with its own desk. Anthropic's documentation calls these **subagents**. It gets a short job description, does the work in its own context window, and sends back only a summary. Claude decides when to hand a job to an agent from that agent's **description** (a line saying what the agent is for). You can also name an agent in your request: "Use the researcher to find out..."

### Your roster

A **roster** is the list of agents on your team, with one line each. Claude does not remember your roster between chats, so you write it where Claude reads it every time: the file `CLAUDE.md` in your second brain, from Chapter 2. A roster also tells the orchestrator how you want the team to behave.

The agent names in this book are fixed, so the book and your files say the same thing. The first three you already have from Chapter 2.

:::{table} The roster, with a starting model and effort for each agent
:label: tbl-ch03-roster

| Agent | Its job | Starting model | Effort |
|---|---|---|---|
| Orchestrator | Hands out the work and judges what comes back. This is your main conversation. | Opus | Medium |
| Researcher | Finds and reads sources, and returns notes with where each fact came from. | Sonnet | Medium |
| Creator | Writes the deliverable from the researcher's notes. | Sonnet | Medium |
| Critic | Checks the creator's work against the notes and your standards. | Opus | High |
| Prompt engineer | Writes and tunes the instructions and the description of every other agent. | Opus | High |
| Code developer | Writes and tests code when a job needs it. | Sonnet | High |
| Image creator | Writes the picture prompt and makes the call to an image model. | Haiku | Low |
| Agent recommender | Looks at your work and proposes agents you do not have yet. | Sonnet | Medium |
:::

Treat the last two columns as a starting recommendation, not a rule. They follow Anthropic's own advice: Opus for complex work, Sonnet for lighter jobs, Haiku for simple ones, and higher effort only where checking matters. The roles are this book's design. Model names and versions change over time. The orchestrator's model is the one you pick in the session's model menu. Every other agent's model is set in its own file.

### Write the roster into CLAUDE.md

You do not type the file by hand. You ask Claude to add the roster, then you read it.

::::{admonition} Steps: Write your roster into CLAUDE.md
:class: note
**What you need**

- Your second brain from Chapter 2, with a `CLAUDE.md` file in it.
- The researcher, creator and prompt engineer from Chapter 2. Step 8 widens the creator's job beyond week plans.
- Wispr Flow, so you can speak the request.

**Do this**

1. At [claude.ai/code](https://claude.ai/code), start a new session on your **second-brain** repository, the way you did in Chapter 2. This happens in a browser, so it is the same on Windows and Mac.
2. Click **+** in the message box, choose **Permission mode**, then **Plan**, as in Chapter 2, so Claude shows you the change before it makes it.
3. Speak this:

    ```text
    Open CLAUDE.md. Add a short section called "My team" that lists my agents: researcher, creator and prompt engineer, with one line each on what it does and the model and effort set in its file. Add these rules: I talk to you, the orchestrator. Send research to the researcher, drafting to the creator, and checking to the critic once I have one. Agents write documents; they never send, delete, buy or post anything. Run one agent loop at a time. Keep the section under twenty lines, and show me the change before you save it.
    ```
4. Read the proposed text on the **Claude proposed a plan** card. Fix anything that is wrong with **Revise…**, then click the arrow beside **Accept and use auto mode** and choose **Accept**, as in Chapter 2.
5. Open the **Changes** tab and check the change. Ask Claude to open a pull request, then merge it on GitHub, as in Chapter 2.
6. Start a new session on the repository and ask: "Which agents are in my roster, and which model does each use?" Claude should answer from the file.
7. If Claude says the researcher or the creator sets no model, say: "Have the prompt engineer add model: sonnet and effort: medium to the researcher and the creator." Review and merge that change too.
8. Your creator from Chapter 2 was built only for week plans. Say: "Have the prompt engineer widen the creator's job: it writes the first version of any deliverable I name, such as a week plan, a memo or a one-page recommendation, from the notes it is given. It saves week plans in plans/ and everything else in briefs/." Review and merge that change too.

**You should see**

:::{figure} ../images/ch03-claude-md-roster.png
:label: fig-ch03-claude-md-roster
:alt: The My team section of CLAUDE.md on GitHub: an opening line, one line each for the researcher, creator and prompt engineer with model and effort, and three team rules.
:width: 80%
:align: center

GitHub, in a web browser, checked December 2026. Look at the **My team** section of `CLAUDE.md`. It opens "I talk to you, the orchestrator. You hand work to my agents in .claude/agents/." Then one line per agent, each ending with its model and effort (researcher and creator "Sonnet, medium effort", prompt engineer "Opus, high effort"), then three team rules: "Send research to the researcher, drafting to the creator, and checking to the critic once I have one.", "Agents write documents. They never send, delete, buy or post anything." and "Run one agent loop at a time." Only that section is shown.
:::
::::

The orchestrator can hand out work. It still lacks someone to say no.

---

(sec-ch03-critic)=
## A critic that says no

Why does the same assistant miss the same mistake twice?

When Claude writes a draft and then reads it back, it carries its own reasoning with it. It remembers why it wrote the sentence, so the sentence looks right. A fresh reviewer has not seen that reasoning and reads only what is on the page. **A critic works because it has not seen how the draft was made.**

Go one step further: give the critic a different model, and a higher effort, from the creator. A different model has different blind spots, and a higher effort makes it more careful. Together they make a real second opinion, not the same author in a different hat. Where the idea breaks: a second model is not a guarantee. Both can be wrong, so you still read the result.

### What a good critic returns

A critic returns a document, like every agent in this book. It does not rewrite the draft, because a critic that rewrites is just a second creator. It returns a list, sorted by how much each item matters:

- **Must**: wrong, missing or unsafe. Fix before anyone reads it.
- **Should**: weak or unclear. Fix if there is time.
- **Nice to have**: polish.

Each item names where in the draft it is and what it should say instead. The critic checks the draft against two things: the researcher's notes, so a claim without a source gets flagged, and your own standards, such as "no figure without its source". A critic with no standards can only say the draft "feels fine".

Sometimes the honest answer is "No Must items". That is a valid result, not a failure: a good draft should pass. The sample critic is told to say exactly that and stop, and never to invent problems to look useful.

Here is an example of what comes back, from an invented task:

```text
Must
1. Section 2, line 3: the draft says the tool costs $8 per person a month.
   The researcher's note says $12 on the annual plan and $15 monthly.
   Replace with "$12 to $15 per person a month, depending on the plan".

Should
2. The recommendation comes before the reasons. Put the reasons first.
```

### Build the critic

You build the critic the way you built your first agents: you describe it, and Claude writes the file. The file sets its own model and effort, so you can choose them for this agent alone.

::::{admonition} Steps: Build a critic that runs on a different model
:class: note
**What you need**

- Your roster from the last section, so the critic joins it.
- The prompt engineer from Chapter 2.
- A cloud session on your **second-brain** repository, in **Plan**.

**Do this**

1. Speak this to the orchestrator:

    ```text
    I want a critic agent. Use the prompt engineer to write it. The critic never sees how a draft was made. It checks a draft against the researcher's notes and my standards, and returns a list under Must, Should and Nice to have, each item with where it is in the draft and the replacement text. It never rewrites the draft. Run it on Opus at high effort, and make it read-only: it can read files but not change them. Ask me anything you need before you write it.
    ```
2. Answer any questions. Your standards are the most useful thing you can give it. Say them out loud: "no number without a source", "plain words", "no claim the notes do not support".
3. When Claude shows you the proposed file, read it. Check four things: the name is `critic`, the description is short, the file names the model and the effort you asked for, and the tools are limited to reading.
4. Accept the plan: the arrow beside **Accept and use auto mode**, then **Accept**. Claude saves the file as `.claude/agents/critic.md` in the session's copy of your repository.
5. In the same session, say: "Add one line to the My team section of CLAUDE.md: Critic: checks drafts against the notes and my standards. Opus, high. Read-only. Also remove the words once I have one from the team rules." Otherwise Claude may point out later that the file is out of date.
6. Open the **Changes** tab. You should see two changes, the new `critic.md` and the edited `CLAUDE.md`. Ask Claude to open a pull request, then merge it on GitHub.
7. Start a new session on the repository and ask: "Which model and effort does the critic use?" Claude should answer from the file.

**You should see**

:::{figure} ../images/ch03-critic-file.png
:label: fig-ch03-critic-file
:alt: The critic agent file on GitHub: a table of its settings (name critic, a short description, tools Read, Grep, Glob, model opus, effort high, color red), a first paragraph, and the start of its Rules that never change.
:width: 80%
:align: center

GitHub, in a web browser, checked December 2026. Look at **name** critic; **description** "Reviews a draft against its brief and returns a ranked list of problems. Use after the creator, before anything is sent or shared. Reads only. Never rewrites the draft."; **tools** Read, Grep, Glob; **model** opus; **effort** high; and **color** red. Below it, the instructions begin "You are the critic on the user's team. You did not write the draft and you do not defend it." Under **Rules that never change**, one line reads: 'Praise nothing. If the draft is good, say "No Must items" and stop. Do not invent problems to look useful.' The full file is in [Appendix B](#app-b-critic).
:::
::::

If Claude says the critic does not exist, check on GitHub that `critic.md` is in `.claude/agents/`, which means the pull request was merged, then start a new session.

:::{warning}
The critic is read-only on purpose. An agent that checks work and can also change files will sooner or later "fix" something you did not ask it to touch. Chapter 4 covers the rules that keep every agent inside its lane.
:::

Your team has a creator and a critic, so it is time to run them together.

---

(sec-ch03-loop)=
## The full loop

What does the team do when you give it a real job?

A **loop** is the path one request takes through the team, from your words to a checked result. It has five steps. You ask. The team works: researchers find the facts, and the creator drafts from them. The critic checks the draft. The creator fixes what the critic found. And then you review it, because **the loop ends with you reading the result, not with the team saying it is done.** Where the idea breaks: a loop makes mistakes rarer and does not remove them. The critic only catches what it can see in the draft and the notes.

:::{figure} ../images/ch03-loop.png
:label: fig-ch03-loop
:alt: Five numbered cards on an arc, joined by curved arrows: Ask and Work climb to Critic at the top, then Fix and You review come back down. You review, the last card, stands out.
:class: dense
:width: 90%
:align: center

One loop, five steps. The orchestrator runs steps 2 to 4 and you do steps 1 and 5.
:::

:::{dropdown} Text version of this image
Headline: One full loop.

1. Ask.
2. Work.
3. Critic.
4. Fix.
5. You review.

The five cards sit on an arc, rising from Ask to Critic at the top and falling to You review. A curved arrow leads from each card to the next. Card 5, You review, stands out as the step that ends the loop.
:::

### Several researchers at once

Some questions split into parts. "Which scheduling tool should we move to?" is really two questions: what the options cost, and what could go wrong when you switch. Two researchers can work on the parts at the same time, and each returns a summary. Custom agents Claude starts from your main conversation run in the background by default, so you can queue your next message while they work.

The catch is the plan limit. Each researcher is its own stream of requests, and all of them count toward the five-hour and weekly limits from Chapter 1. Two researchers use roughly twice what one does, and a critic on Opus at high effort uses more for each run than a researcher on Sonnet. So, with Pro: **one loop at a time**, and split a question only when the parts are clearly separate. A single researcher and a critic is a perfectly good team.

### Run your first loop

Dana Reyes, our running example, is an operations manager at a small distribution company. She needs a one-page recommendation for her director: should the warehouse move its shift scheduling to a new tool? Pick your own version. It should be a real decision or a real document, with a small risk if one fact is wrong, so you can tell whether the critic helps.

::::{admonition} Steps: Run one loop from request to checked result
:class: note
**What you need**

- A cloud session on your second brain started with the **Research** environment from Chapter 2, so the researchers can read web pages. The researcher, creator and critic are in your roster.
- A real task: a one-page recommendation, a brief or a short plan.
- Room in your plan. Before you start, open **Settings**, then **Usage**, and note the **Current session** and **This week** percentages. (In Claude Code on your computer, the command `/usage` shows the same.)

**Do this**

1. Speak your request to the orchestrator. For Dana's task it sounds like this. Replace the details with your own:

    ```text
    I need a one-page recommendation for my director: should we move our warehouse shift scheduling to a new tool? We are a small distribution company with about forty part-time staff. Run this as one full loop. Split the research into two researchers, one on what the options cost and offer, one on what can go wrong when we switch. Have the creator draft from their notes. Then have the critic check the draft against the notes and these standards: no number without a source, plain words, a clear recommendation. Fix what the critic marks as Must or Should. Run each agent on the model and effort set in its file. Show me the plan first, and don't start until I say go.
    ```
2. Read the plan. Check that it names the agents, says what each one produces and which model each runs on, and runs one loop.
3. When the plan is right, choose **Accept** from the arrow beside **Accept and use auto mode**, as in Chapter 2. That is your go.
4. Watch the steps appear in the chat. A row such as **Ran 2 subagents** means the two researchers worked at the same time. The creator and the critic then run one at a time, each row tagged with its model once it finishes. The **Background tasks** tab, at the top of the right panel, lists each agent's task under **Running**, then **Finished**, with the time it took.
5. Ask to see the critic's list as well as the final draft: "Show me the critic's list and what you changed." If the critic found nothing to fix, it says "No Must items", and the draft comes to you as it stands.
6. Read the final draft yourself. Check two facts against their sources, the way you checked two items in Chapter 1.
7. Open **Settings**, then **Usage** again, and compare the percentages with the ones you noted. Write the difference on a sticky note. It is your team's cost for one loop.
8. Ask Claude to save the deliverable in `briefs/`, with the critic's list in a file next to it. Review and merge the change as in Chapter 2.

**You should see**

:::{figure} ../images/ch03-loop-running.png
:label: fig-ch03-loop-running
:alt: A cloud session mid-loop: in the chat, Ran 2 subagents, the creator's row tagged Sonnet 5.5 and the critic's row; on the right, the Background tasks panel with four finished tasks and their times.
:width: 80%
:align: center

Claude Code on the web, checked December 2026. Taken on a Max plan; Pro may differ. Look at the **Background tasks** panel: under **Finished 4**, Critique the draft recommendation (57s), Draft one-page recommendation (30s), Research risks of switching (48s) and Research tool costs and features (39s). In the chat, **Ran 2 subagents** is the two researchers. Then the creator, on **Sonnet 5.5**, and the critic. The footer reads 4m 3s, 76.9K tokens, 1 task finished. The task is an invented one.
:::
::::

Look at what the critic caught that you would have missed, and what it missed that you caught. In Dana's run, it caught enough that the orchestrator reported "All 10 Must and Should items are done and the page is 457 words." If it keeps missing the same kind of thing, add the missing standard to its instructions, with the prompt engineer's help.

### When a loop goes wrong

A critic that finds nothing on one draft may be right. If it approves every draft, including ones you later find wrong, its standards are too vague: give it a specific standard and an example of something it should have caught. If it sends back a dozen small items, tell the orchestrator to fix only the Must items and show you the rest. Allow at most two fix passes, the limit the orchestrator in Appendix B uses, then you decide, because a team that loops until it is satisfied spends your limits on polish.

:::{warning}
Review every deliverable before you act on it. A team of agents makes a draft better, not true. Anything that sends, spends, deletes or posts stays your decision.
:::

:::{admonition} Try This
:class: tip
Open [Claude Code on the web](https://claude.ai/code) on your second brain, with the **Research** environment, and run a second loop on a task you do every week, such as a client update or a weekly review. Notice what the critic marks Must, if anything, and whether you would have caught it. Keep a short list of what the team got wrong, because that list tells you which agent needs better instructions.
:::

A team that works is worth growing, so the next question is who else should join it.

---

(sec-ch03-recommend)=
## Agents Claude recommends

How do you know which agents you are missing?

Most people build the agents for jobs they already notice. Claude can do better, because it can read how you work. The **agent recommender** interviews you, reads your skills and notes, and suggests agents with a reason for each. You can run it as one request, as in the steps below, or keep it as an agent file ([Appendix B](#app-b-agent-recommender) prints one). **Ask Claude what team you need before you decide what to build.** Where the idea breaks: a job you never mention will not be on the list.

### Skill or agent?

Not every job needs an agent. Email triage, the daily brief and the to-do list are skills, as in Chapter 1 and Appendix A. A **skill** is a recipe Claude follows in your main chat. An **agent** is a worker with its own desk, and it earns that desk in three cases:

- The job would flood your chat with material you will not read again, such as twenty web pages.
- The job should run on a different model, such as a critic on Opus.
- Several copies of the job should run at the same time.

If none of these is true, keep it a skill. An agent can still load a skill, so the two work well together.

::::{admonition} Steps: Ask Claude to recommend your agents, then build two
:class: note
**What you need**

- Your roster, with the researcher, creator, prompt engineer and critic.
- Your skills from Chapters 1 and 2 and your three things from Chapter 1.
- About twenty minutes.

**Do this**

1. In a cloud session on your second brain, in **Plan**, speak this:

    ```text
    Act as my agent recommender. Read my skills, my CLAUDE.md and my project notes. Then interview me, one question at a time, at most eight, about the jobs that eat my week. Propose up to five agents that I do not have yet. For each agent give: the job in one sentence, what goes in, the document that comes out, the model and effort you would use and why, what it must never do, and whether it should be a skill instead. Put the ones that should be skills in a separate short list. Save the proposals as a file in plans/ and build nothing yet.
    ```
2. Answer the interview by voice. When the **Claude proposed a plan** card appears, choose **Accept** from the arrow beside **Accept and use auto mode**.
3. Read the proposal file in the **Changes** tab. Cross out any agent whose job you would never hand over.
4. Pick two. Choose agents that return a document you would read, such as a meeting-prep brief or a weekly review, over ones that would act on your behalf.
5. Ask: "Have the prompt engineer write the instructions and the description for these two, with the model and effort you recommended and only the tools the job needs: reading, plus writing to one folder if the agent must save a document. Show me the files before you save them."
6. Read each file with the four checks from the last section: name, a short description, model and effort, and tools that read, or write to one folder at most.
7. Say "Save both", then ask Claude to add each to the My team section of `CLAUDE.md`. Review and merge the change as in Chapter 2, then start a new session and test each agent once on a real task.
8. If an agent underperforms, send the failure back to the prompt engineer: "This agent did X when I wanted Y. Fix its instructions."

**You should see**

:::{figure} ../images/ch03-recommendation.png
:label: fig-ch03-recommendation
:alt: Proposal 1 in a saved file, invoice-checker (build first), with five labeled lines: Job, Why, Model, Tools and Never.
:width: 80%
:align: center

GitHub, in a web browser, checked December 2026. Look at **1. invoice-checker (build first)**: **Job** compare each invoice line in data/invoices.csv to data/rates.csv and list mismatches; **Why** the check shows up in three of Dana's files, and invoice 4417 already looks wrong; **Model** Opus, high effort, because money is involved; **Tools** read files, and write to briefs/ only; **Never** edit the files, contact a carrier, approve, dispute or pay an invoice, or pick between two rates. Invented data.
:::
::::

In Dana's run, the recommender proposed three agents: invoice-checker, weekly-status-assembler, with a note that a skill might be simpler, and ops-tracker. It saved them to `plans/` and built nothing.

The prompt engineer matters most in step 5: it gives every agent the same shape (rules, steps, the document to return) and, when one fails, changes the fewest lines that fix it. It runs rarely, so a higher effort costs little.

### Plugins: a team in a box

Once you own three or four agents and a few skills, you want to keep them together. A **plugin** bundles skills, connectors and agents into one package.

A plugin's agents run only in Cowork and Claude Code, not in a plain chat. A cloud session on your second brain uses the agent files in `.claude/agents/`, not a plugin's agents, so keep your team in the repository.

Appendix C holds three sample plugins you can copy: the [home office](#app-c-home-office), the [research desk](#app-c-research-desk) and the [planning desk](#app-c-planning-desk). The research desk packs the researcher, creator and critic from this chapter.

:::{warning}
A plugin can include a local connector that runs on your computer with the same permissions as any program you run. Install plugins only from sources you trust, read what a plugin contains before you turn it on, and never install one only because a web page told you to. Chapter 4 covers what an agent or plugin may touch.
:::

:::{admonition} Try This
:class: tip
Open [Claude Code on the web](https://claude.ai/code) on your second brain and ask the agent recommender for a team for just one of your three things from Chapter 1. Notice which proposed agent you would really use every week, and which one only sounds clever. Keep the first, and drop the second. A smaller team that you use beats a bigger one that you do not.
:::

You have a team you built and a team Claude proposed. Two more specialists show where the pattern leads, and you only need to watch them.

---

(sec-ch03-showcases)=
## Two specialists to watch

What happens when the job is code, or a picture?

Two agents on the roster need more than a document: the code developer and the image creator. You do not build them in this chapter. Each one touches things your researcher never does, such as your files and your money. **The more an agent can touch, the more limits it needs.**

### The code developer

Sometimes a job is best done by a small program: checking a month of invoices against a price list, cleaning up a messy spreadsheet, or pulling figures from a set of exports into one sheet. The **code developer** is an agent that writes and tests code for such jobs. You do not need to read the code. You read two things: a plain-language summary of what the program does, and the result of its tests.

It follows the loop you just ran, with one change. The creator step is the developer writing and running code, and the critic step is a reviewer reading that code and checking the tests. Both steps matter more here. A mistaken paragraph costs you a fix. A mistaken program can change every file in a folder, so this agent needs limits: the folder it may touch, the commands it may run, and a rule that it works on a copy.

What you would see, in a cloud session on her second brain, for Dana's task of checking her carrier invoices against her rate sheet. The two files, `data/invoices.csv` and `data/rates.csv`, are invented and sit in her repository:

1. Dana speaks the request. The orchestrator hands it to the code developer, on Sonnet, with a plan in plain words: a script that reads both files and lists every invoice that does not match its rate. It only reads the two files and writes one new brief.
2. The developer writes the script and runs it on the two files.
3. The critic, on Opus, reads the script and the result. In Dana's run it found no Must items, so there was no fix round. That is a valid result, as in the last section.
4. The orchestrator runs the script itself, checks that the output matches, and pushes the work to its `claude/` branch. Dana reads the summary: what the script found, and a problem in her own data that the script reported instead of hiding.

:::{figure} ../images/ch03-code-developer.png
:label: fig-ch03-code-developer
:alt: A cloud session: the developer's row on Sonnet 5.5, the critic's row on Opus 5.5, the line No Must items, so no fix round needed, then the result: one invoice overbilled and a rate sheet with two Tuesday rates for the same run.
:width: 80%
:align: center

Claude Code on the web, checked December 2026, with two invented spreadsheets. Taken on a Max plan; Pro may differ. Look at the two agent rows, **Build invoice vs rate check** on Sonnet 5.5 and **Critic reviews invoice check** on Opus 5.5, then "No Must items, so no fix round needed." The result: "Invoice 4417 (Bluewater, Harbor run, Tuesday) billed 1,240, which is more than either agreed rate." "data/rates.csv lists two Tuesday rates for Bluewater's Harbor run: 1,150 and 1,200", so the overbilling is 90 or 40, and "The check doesn't pick one, because that's your call."
:::

Notice that the script reports the two rates instead of quietly using one of them, and leaves the choice to Dana. That is the behavior to ask for in any agent that touches money.

The roster keeps the developer on Sonnet at high effort and sends its work to the critic on Opus. Code work often takes several runs and fixes, so this agent can use a large share of your plan's limits.

### The image creator

The **image creator** makes pictures, and here the pattern changes. The Claude model in this agent does not draw. It writes a good picture prompt, makes a call to Google's image model, and saves the result. Google's model does the drawing, and it needs a key (next section) that belongs to a Google account with billing, separate from your Claude plan. A lighter Claude model at a low effort is enough, because it is writing a prompt and making one call.

Google calls its newest image model Nano Banana 3, and builders reach it through the paid tier of the Gemini API. Model names and prices change fast, so check Google's own page for the current name and price before you try this yourself.

What you would see, for Dana's task of a cover picture for her recommendation:

1. Dana says what the picture is for and how it should look.
2. The image creator writes a prompt and shows it to her. She changes one word.
3. It tells her it will make one picture and waits for her yes. Then it sends the prompt to the image model, using a key that Claude never shows her and never writes into a file.
4. The picture comes back and is saved in her second brain. The critic checks it against her brief, and she looks at it herself.

Each picture costs a small amount on the Google account, and retakes add up. Google lets you set a monthly spend cap for the Gemini API in Google AI Studio, so set one before the first picture. Spend caps are not available for every account type, so check yours.

The image creator needs a key, and a key is where a team's trust is easiest to lose.

---

(sec-ch03-keys)=
## Keep your keys secret

What is the one thing you never paste into a chat?

An **API key** is a long secret string that proves to a service that a request comes from you. Services use it so programs can call them without a person signing in, and the service bills the account that owns the key. So a key works like a credit card number that is not on a card: anyone who has it can spend your money. **An API key is a password that spends money, and it never goes into a chat, a note or a repository.** Where the comparison breaks: a card issuer can often reverse a charge you did not make. A leaked key can run up a bill before you notice.

Keys leak in boring ways: pasted into a chat, saved in a notes file in a repository that is later shared, or caught in a screenshot.

### Where a key lives

A key belongs in a place made for secrets, and the agent gets it only at the moment it needs it:

- **On your computer**, in the password manager or the keychain your computer already has, or in an environment variable you set in your own terminal before the session starts, as the sample image creator does. Never in a note, and never in a file in your second brain.
- **In a cloud session**, as a **network secret**. This is a setting on the cloud environment where your session runs. The screen puts it in one line: "Requests to the hosts you add go through a proxy that adds the secret." The key is kept outside the session's machine and added only to requests for the websites you list, so the agent can use it without ever seeing it. It is available on Pro and higher plans. Once saved, the value cannot be viewed again.

The second way is the safer one for a team: the agent can use the key but never read it, because the key never enters the session. The sample image creator in Appendix B uses the first way, on your own computer. It does not run in a cloud session at claude.ai/code: there it stops and tells you its key and settings are missing.

To add a network secret, when you have a key and a reason:

1. At claude.ai/code, open a session in the environment, for example **Research**, and click the gear icon beside the environment's name in the panel on the right. **Edit cloud environment** opens. Do not click **Archive environment** on that screen.
2. Click **Network secrets**, then **Add secret**. The dialog says: "Create an account for Claude, enter its secret, and choose where it applies."
3. Choose the **Secret type**, such as **Bearer**.
4. Under **Allowed websites**, type the one website the key is for. To cover its subdomains, start with `*.`, as in `*.example.com`. **Path prefixes (optional)** narrows it further, such as `/api/v1/`; leave it empty to allow the whole site.
5. Under **Custom headers**, type the **Header name** the service's own documentation gives, such as **Authorization** or **X-API-Key**, and a **Prefix** if it needs one, such as **Bearer**. Leave **Prefix** empty if the service takes the key alone.
6. Paste the key into **Value** yourself, never into a chat, then click **Add**. Back in **Edit cloud environment**, click **Save changes**.

:::{figure} ../images/ch03-network-secret.png
:label: fig-ch03-network-secret
:alt: The Add secret dialog: Secret type Bearer, images.example.com as the allowed website, an empty Path prefixes box, and a header named Authorization with prefix Bearer and an empty Value; Add is greyed out.
:width: 80%
:align: center

Claude Code on the web, checked December 2026. Taken on a Max plan; Pro may differ. Look at the **Add secret** dialog: **Secret type** Bearer; **Allowed websites** images.example.com, with the note "Claude will only send this app's keys to these websites" and "Claude will be allowed to reach this host with this secret"; an empty **Path prefixes (optional)** box, with the grey hint /api/v1/; and under **Custom headers**, **Header name** Authorization and **Prefix** Bearer with **Value** left empty, so **Add** is still greyed out. Nothing was saved, and no key was typed.
:::

:::{figure} ../images/ch03-key-safe.png
:label: fig-ch03-key-safe
:alt: A chat panel with two empty speech bubbles stands apart on the left. A locked box holding a key sits outside it, and one arrow runs from the box to an image service in a cloud. Nothing links the box to the chat.
:class: dense
:width: 80%
:align: center

The key stays in its box and is attached to the request on its way out. It never passes through the chat.
:::

:::{dropdown} Text version of this image
Headline: The key stays outside.

On the left, a chat panel holding two empty speech bubbles. Outside it, a locked box with a key, labeled Key. One arrow runs from the box to a cloud with a picture in it, labeled Image service. No arrow runs between the box and the chat.
:::

### The rules

Keep these six rules where you will see them:

1. You create the key yourself, on the service's own website, and you sign in yourself.
2. Never paste a key into a chat, a note, a skill, an agent file, a screenshot or a repository. If Claude asks you for one, do not type it into a message. Add it yourself as a network secret, or in the form claude.ai/code shows for that purpose.
3. Put it in the place made for secrets, and list only the sites that may receive it.
4. Set a spending cap or a budget alert on the account, if the service offers one. Google does for the Gemini API.
5. Use one key for one job, so you can cancel one without breaking the others.
6. If a key has ever been in the wrong place, treat it as lost, even if you deleted the message or file: delete it on the service's website and make a new one.

You do not need a key to finish this chapter. Making one means a Google account with billing and a card, so do it on purpose, after you have read the rules.

:::{admonition} Try This
:class: tip
Open [your second brain on GitHub](https://github.com) and use its search box for the words "key", "token" and "password", and open the `notes/` folder and skim its files. Notice whether any note or file holds a secret. If one does, delete the secret on the service's own website, make a new one, and keep it in a place made for secrets. One search, once, tells you whether the habit is already safe.
:::

You now have a team, a critic, a loop, a way to grow it, and a rule for the one thing that spends money. Chapter 4 adds the fences.

---

(sec-ch03-summary)=
## Chapter summary

- **The orchestrator.** Your main conversation hands out the work and checks what comes back. Your roster, with each agent's job, model and effort, is written into `CLAUDE.md`, so it applies in every session.
- **A critic that says no.** The critic runs on a different model and a higher effort than the creator, returns Must, Should and Nice to have items, or "No Must items" when the draft is sound, and never rewrites the draft.
- **The full loop.** Ask, work, critic, fix, and then you review. One loop at a time, because a team uses a Pro plan's limits quickly.
- **Agents Claude recommends.** Ask Claude what team you need, build two of the proposals with the prompt engineer, and keep a job as a skill unless it needs its own desk. A plugin keeps skills, connectors and agents together.
- **Two specialists, and keys.** The code developer and the image creator follow the same create-and-critique pattern and need the most limits. A key is a password that spends money, and it stays out of every chat, note and repository.

Next comes Chapter 4: you put the fences around the team, with permissions, rules that cannot be skipped, and a session playbook.

(sec-ch03-practice)=
## Practice before the next session

Run the team on two real tasks, and keep a failure log: one line for every failure and surprise. The log opens the next session. Each task below follows the same method: describe the outcome, let the team ask you questions, read the result, then improve one agent.

1. Run one full loop on a real task from your week: research, draft, critic, fix, and your own read. Save the deliverable and the critic's list in your second brain.
   Sample: [Critic agent](#app-b-critic) and [Research desk plugin](#app-c-research-desk), and [First work skill](#app-d-first-work-skill) for work.
2. Run a second loop on a different kind of task, such as a weekly review, and compare what the critic caught with the first loop.
   Sample: [Planning desk plugin](#app-c-planning-desk).
3. Ask the agent recommender for your team, build the two agents you pick, and test each on a real task. Fix one failure through the prompt engineer.
   Sample: [Agent recommender](#app-b-agent-recommender) and [Prompt engineer](#app-b-prompt-engineer).
4. Write your failure log: a line for every failure, surprise or limit you hit, with the agent and the task. Check **Settings**, then **Usage** before and after each loop.
   Sample: [Orchestrator](#app-b-orchestrator), whose report ends with a cost note.

Bring three things to the next session: your roster, your failure log, and the one deliverable that survived a critic.

:::{seealso}
[](#app-e-session-3) lists this chapter's commands, and [](#app-f-session-3-setup) has setup help.
:::

(sec-ch03-glossary)=
## Glossary

:::{glossary}
Orchestrator
: The main conversation, which hands out the work to the agents on your roster and checks what comes back.

Roster
: The list of agents on your team, with the job, the model and the effort for each, kept in your CLAUDE.md file.

Critic
: An agent that checks a draft against the notes and your standards on a different model from the creator, and returns a list of fixes without rewriting the draft.

Loop
: The path one request takes through the team: ask, work, critic, fix, and your own review.

Agent recommender
: An agent, or a single request, that interviews you and proposes the agents your work needs, with a reason for each.

Subagent
: Anthropic's name, in its documentation, for an agent that Claude hands a job to from the main conversation.

API key
: A secret string that lets a program use a paid service for you, and which works like a password that spends money.

Network secret
: A setting on a cloud environment that holds a key outside the session and attaches it only to requests for the sites you list.
:::

(sec-ch03-resources)=
## Resources

- [Claude Code docs: Create custom subagents](https://code.claude.com/docs/en/sub-agents) What an agent file holds, how to choose a model and an effort, and how Claude decides when to hand off work.
- [Claude Code docs: Best practices](https://code.claude.com/docs/en/best-practices) Why a fresh reviewer helps more than asking the same agent again.
- [Claude Help Center: Use plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) What a plugin holds, where its agents run and how to add one.
- [Claude Code docs: Cloud environments](https://code.claude.com/docs/en/cloud-environments) How a network secret keeps a key outside the session.
- [Claude Code docs: Manage costs effectively](https://code.claude.com/docs/en/costs) Checking usage and keeping a team of agents inside your plan.
- [Claude Help Center: How do usage and length limits work?](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) The five-hour limit and the weekly limit your team shares.
- [Claude Academy: Introduction to subagents](https://academy.claude.com/courses/introduction-to-subagents) A free course on how agents work in their own context and hand back a summary.
