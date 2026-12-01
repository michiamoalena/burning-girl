# Setup

Two minutes for the morning. Ten more if you also want your cycle in Google Calendar.

## 1. Put her where your assistant lives

**Claude (desktop app).** Download `burning-girl.skill` from this repository and use **Save skill** on the file. Open the project or folder you want her to live in.

**ChatGPT.** Create a project called *Burning Girl*. Paste the full text of `skill/SKILL.md` into the project instructions.

**Cursor, Codex, Claude Code.** Copy the contents of `skill/` into a folder called `burning-girl` inside your working folder, so you have `burning-girl/SKILL.md` and `burning-girl/templates/`.

Already keep a planning layer (week plans, 12-week planning, a backlog)? Put the `burning-girl` folder inside or next to it. She looks around, tells you what she found, and plugs in.

## 2. Say hello

> Burning Girl

In Cursor, Codex or Claude Code: *"read burning-girl/SKILL.md and start"*.

She asks four things in one message:

**Time.** When to write to you in the morning. If your assistant can schedule tasks, she sets herself up. If it can't, she says so and you write *"morning"* when you sit down.

**Questions.** By default she asks across three vectors: base, realization, pleasure. Keep them, drop some, add your own, or ask for a single *"how are you?"*.

**Your cycle, if you want.** The date your last period started, or the dates for the last two or three months, or two or three screenshots from your period app. *"About 30"* is a fine cycle length. Say no and she never asks again.

**Your planning, if you keep one.** Tell her where it lives, or let her find it. She confirms what she sees ("this is your current week, this is your backlog, day notes go here") and writes the connection into `MY_MORNING.md`. From then on she reads today's tasks from your plan, marks what you say you did and puts new ideas into your backlog. She never rewrites your plan.

Then she sends your first morning straight away.

## 3. What appears in your folder

```
burning-girl/
  MY_MORNING.md        your time, your questions, your hypotheses
  MY_CYCLE.md          your cycle, only if you turned it on
  days/2026-12-02.md   one file per day, in your words
```

These files are everything she knows. Open them, edit them, delete them.

## 4. Optional: your cycle in Google Calendar

Say *"put my cycle in my calendar"*. You need the **Google Calendar** connector turned on, and once, **browser access**: Google's calendar API can create events but not calendars, so the browser is the reliable way to make you a separate one.

She creates a calendar called *Burning Girl*, writes six windows for this cycle and the next, marked as *free* so nobody sees you as busy. Names are medical by default. If you'd rather they weren't readable over your shoulder, ask for the neutral ones.

---

## When things go wrong

**No morning messages arriving.** Scheduled tasks aren't available everywhere, and in some apps they only run while the app is open. Ask her to check. If she can't schedule, write *"morning"* yourself.

**Two morning messages.** Something else already scheduled a morning task for the same folder. Tell her *"there are two morning tasks, keep one"*.

**She asks too much.** *"Just ask how I am."* She rewrites `MY_MORNING.md` and tells you what changed.

**Screenshots didn't read properly.** Tell her the dates instead.

**Dates look wrong.** *"My cycle is actually about N days."* If your cycles vary a lot, say so and she stops naming windows ahead.

**Couldn't create the calendar.** She falls back to your main calendar and says so. To fix it later: create a calendar in Google Calendar settings, then say *"move my cycle windows into the Burning Girl calendar."*

**Want her gone.** Remove the morning task, delete the `burning-girl` folder, remove the skill. If you used the calendar, delete the *Burning Girl* calendar in Google Calendar. Nothing is left anywhere else.
