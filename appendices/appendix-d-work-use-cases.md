---
title: "Appendix D: Use cases for work"
short_title: "D. Use cases for work"
description: "Ideas and worked examples for using Claude in your own job: building a first skill, and finding and using the skills your employer's Claude account already provides."
label: app-d-work-use-cases
---

(app-d)=

All people, companies and data in this appendix are invented.

These entries are for your job, not your home. Use your employer's rules first. If your employer gives you a Claude account, do work in that account. If you only have a personal account, keep client names, customer data and anything marked confidential out of it unless your employer's policy says you may. Claude's help pages say that if you use Claude at work and at home, a separate account for each keeps them apart, and shared logins are not supported.

(app-d-first-work-skill)=
## Your first skill for work, and the skills your employer already gave you

**The situation.** Dana Reyes is an operations manager at a small distribution company. Every week she writes a one-page status note for her director from her team's scattered updates. It takes her an hour. She wants to give that hour back. She also suspects that her company's Claude account already holds skills she has never opened.

This entry has two parts. Part 1 builds one skill for one repeated job. Part 2 finds and uses the skills your employer already provides.

### Part 1: Build a first skill for one job

**Pick the right job.** A good first skill is a job you do again and again, where you know what a good result looks like. Look at your three things from Chapter 1 and pick the one that comes up most often. The weekly status note is a good example: same shape each week, different facts.

**Describe the job as you would to a new assistant.** Write down four things before you ask Claude to build anything:

- How you do the job today, step by step.
- What you start from: where the facts come from.
- What a good result looks like. A finished example is the best way to show this.
- What Claude must never do, such as inventing a number or naming a customer.

**The skill text.** This is the skill that Dana and Claude end up with.

````markdown
---
name: weekly-status-note
description: Turns pasted team updates into a one-page weekly status note for the user's director. Use for the weekly status note, the Friday update, or "write up this week".
---

# Weekly status note

## Input

The user pastes or attaches the week's updates: messages from the team, meeting notes, and anything else they want counted. If nothing was provided, ask for it. Do not write a note from memory or from guesses.

## Write

Write one page, in plain words, in this order:

1. **Headline**: one sentence. The state of the week: on track, at risk, or off track, and the main reason.
2. **Done this week**: up to five bullets. Each starts with a verb and names the result, not the effort.
3. **At risk**: up to three bullets. For each: what is at risk, what is needed, and from whom.
4. **Next week**: up to five bullets, in order of importance.
5. **Decisions needed**: only decisions the director must make. Leave the heading out if there are none.

## Rules

- Use only facts that are in the updates the user provided. If a number or a date is missing, write "[to confirm]" in its place and list every item to confirm at the end.
- Do not name individual team members in the "At risk" section. Write the team or the function.
- Do not name customers, prices or contract terms. Write "a key customer" or "the supplier".
- Keep the note under 300 words.
- After the note, add a short list: "Left out on purpose", with anything you dropped because it was minor.
````

::::{admonition} Steps: Build your first work skill by interview
:class: note
**What you need**

- A job you repeat, and the facts you would use for one run of it, with anything confidential removed or covered by your employer's policy.
- The Claude desktop app, signed in, with **Create and edit files** on.

**Do this**

1. Open Claude and start a new chat in your project. Speak the request with Wispr Flow.
2. Say or type this, filling in your own job:

   > I want a skill for my weekly status note to my director. Here's how I do it today: I read my team's updates, pick the five that matter, and write one page. Here's what a good result looks like: a one-sentence headline, what got done, what is at risk, what's next. Interview me until you can write the skill.
3. Answer every question. Paste one good finished example when Claude asks for one.
4. Read the skill. Check the description says when to use it, and that your never rules are in it.
5. Save it and turn it on as you did in Appendix A: click the save or add button if Claude shows one.
6. If Claude gives you a file instead, download it, then upload it at **Plugins**, **Add**, **Upload plugin**.
7. Run it twice on real work.
8. Improve it once. Ask for the change in plain words, for example: "Update my skill. Put the headline in my own voice, shorter."

**You should see**

A one-page note in the shape you asked for, with [to confirm] where a fact was missing. If Claude invents a fact, add a stricter rule and run it again.
::::

**A sample run.** Dana pastes five team messages and asks for the note.

> **Dana says:** Write up this week. Updates are below.
>
> **Claude replies:**
>
> **Headline:** On track, with one risk: the second dock door repair is waiting on a part.
>
> **Done this week**
>
> - Cut average truck turnaround by moving the morning check-in earlier.
> - Closed the three open safety walk items.
> - Trained two new loaders on the scanners.
>
> **At risk**
>
> - Dock door repair: needs the part to arrive, depends on the supplier.
>
> **Next week**
>
> - Confirm the part's delivery day.
> - Start the cycle count in Bay 3.
>
> **Decisions needed**
>
> - Approve weekend overtime if the repair slips. [to confirm] the number of hours.
>
> Left out on purpose: two small scheduling swaps.
>
> To confirm: the number of overtime hours.

**Change it.** Skills get better in small steps. After each run, say what was wrong and ask Claude to change the skill. Keep a note of what you changed and why. When a skill grows past one page of rules, split it into two skills.

### Part 2: Find and use the skills your employer already provides

If your employer uses Claude on a Team or Enterprise plan, its owner can put skills in front of you. They may be installed for everyone, offered in a directory, or shared with you by a colleague. They are written by people who know your company's templates and rules. Look before you build, because the skill you need may already exist.

**Where they show up.** On Team and Enterprise plans, your skills list is organized into three sections: your own personal skills, skills shared with you, and organization skills. Skills an owner has installed for everyone appear in your list with a team marker, and you can switch them on or off. Skills that colleagues share with you stay off until you turn them on. Skills published to the organization are installed from the directory.

::::{admonition} Steps: Find, turn on and use a skill your employer provides
:class: note
**What you need**

- Your work Claude account, signed in on the Claude desktop app or at claude.ai. If you use a personal account at home, keep it separate.

**Do this**

1. Click **Plugins** in the sidebar, or go to claude.ai/plugins. (Older layout: **Customize**, then **Skills**.)
2. Read your list of skills. Look for the sections for shared and organization skills. Read the name and the description of each one.
3. For a skill shared with you, switch it on in the **Shared with you** section.
4. For an organization skill, open the directory. In Cowork, click **Customize** in the sidebar (or **Explore**, or **Plugins**, whichever your sidebar shows), then click **+**.
5. In the directory, open the **Skills** tab, find the skill and click **Install**.
6. Before you use a skill that a colleague wrote, open it and read its instructions.
7. Look for anything that sends data somewhere or that does more than its description says.
8. Start a new chat and ask for the job in plain words, without naming the skill.
9. If Claude does not use it, type **/** and look for the skill in the list.
10. Check the result against what the skill says it does. If it is wrong, tell the skill's owner. You cannot edit a skill that was shared with you.

**You should see**

The skill's switch on in your list, and a reply in the shape the skill describes. If a reply ignores the skill, name it: "Use the monthly report skill."
::::

**If you cannot find any.** Your owner may not have added any yet, or your organization may have skills turned off. Skills need **Code execution and file creation** to be on. On Team and Enterprise plans an owner sets this in the organization settings. If the option to create or upload a skill is missing, your organization may have turned it off. You can still use skills your owner provides. Ask your owner, or your IT team, which skills exist.

**Share your own skill.** If sharing is on for your organization, open your skill, click the three dots next to it and choose **Share**, then choose people. Shared skills are view-only for the people you share with. If your owner has turned on publishing, you can also click **Publish to org**, and the owner may review it first. Skills you upload are private to you until you share them, though your admins can see the skill's name and whether it is shared.

**What to keep out of a skill.** Passwords, API keys, account numbers and ID numbers. Customer names and contract terms, unless your employer's policy allows them. A skill is a file that others may read.

:::{admonition} Try This
:class: tip
Open [your Claude skills list](https://claude.ai/plugins) in your work account and read the name and description of every skill you can see. Notice which one you would use this week, and which job of yours has no skill yet. That gap is your first skill.
:::

---
