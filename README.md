<p align="center">
  <img src="assets/logo.png" alt="A girl on fire, calmly planning her month at a laptop while two cats panic" width="460">
</p>

<p align="center">
  <em>Planning your life around someone else's average.<br>It's fine. Everything's fine.</em>
</p>

# Burning Girl

**A morning check-in that lives on your computer and turns your answers into your own evidence.**

Every morning she writes first: how are you, what's on today, do we go or adjust. Your answers stay as notes in your folder. After a few weeks those notes let you check your own hypotheses about how you feel and how you get things done, including, if you want, how your cycle relates to it.

> Calendar estimates and self-observation, not medical advice. Do not use for contraception.

**По-русски, коротко.** Burning Girl это скил, который каждое утро пишет тебе сам: как ты, что у нас сегодня, идём или подстроим. Спрашивает по трём векторам: база, реализация, удовольствие. И отдельно: почему ты вчера была умничка. Вопросы можно поменять на свои. Ответы лежат заметками у тебя на компьютере. Из них через несколько недель видно, что на самом деле влияет на твоё самочувствие и на то, как ты делаешь дела. Подключается к твоему планированию: показывает дела на сегодня из плана недели и отмечает сделанное. По желанию считает день цикла и показывает, как он связан с твоим состоянием. Работает в Claude, ChatGPT, Cursor, Codex. Говорит на твоём языке. Как поставить: [SETUP.md](SETUP.md). Если полезно, поставь звёздочку ⭐ этому репозиторию: github.com/michiamoalena/burning-girl

---

## What this is

Three layers. The first is the product. The other two you turn on yourself.

| | Layer | What you get |
|---|---|---|
| 1 | **The morning** | She writes to you each morning, asks a few questions, shows today's plan, files your answers. |
| 2 | **Hypotheses** | Things you want to check about yourself. Your cycle is the built-in one. |
| 3 | **The calendar** | Your cycle in Google Calendar as six windows, so you can see what a date lands in. |

It is a skill, not an app. You install it once into the assistant you already use, and it works with files on your machine.

---

## The morning

One message, in blocks, never a form.

- **A hello** that remembers yesterday. *"How's the neck?"*
- **A few questions across three vectors.** By default: **base** (sleep, body, mood), **realization** (what lit you up and what you're putting off) and **pleasure** (what's just for you). Plus one on its own: *why were you a star yesterday?* Washing the dishes counts.
- **Today's plan, from your own planning.** If you keep week plans, 12-week planning or a backlog, she plugs into it: reads today's tasks from your plan, marks what you say you did, drops new ideas into your backlog. No planning? Then one question: what's the one thing today?
- **"Go, or do we adjust?"** Slept five hours and everything hurts? Then the plan shrinks to one small step, or to nothing.

You answer in one message, by voice, out of order. She sorts it and writes the day down in your words.

**The questions are yours.** Drop any, add your own, rename the vectors, or keep a single *"how are you?"*. Say it in any words, at any time.

**She doesn't chase.** No answer, no second message. No streaks, no missed-day counts. She never asks "did you do it?".

---

## Hypotheses

This is what the notes are for.

Tell her something you suspect about yourself: *"I think I sleep worse when I scroll at night"*, *"going outside before ten changes my whole day"*. She adds one short check line to your mornings. After two weeks she lays your notes side by side:

> On the 6 mornings after scrolling you called your sleep "bad" or "so-so" 5 times. On the 8 mornings without, twice.

Then she asks what you make of it. **You draw the conclusion, not her.** She will also tell you how thin two weeks of one person is, every time.

---

## Your cycle, if you want

Give her the date your last period started, or the dates for the last two or three months, or screenshots from your period app. From then on every note carries its cycle day and window, so your answers line up with your cycle without you doing anything. Skip it and she never asks again.

### The six windows

Most apps show four phases. "Luteal" covers fourteen days, and the last five are nothing like the first nine. So the two that matter get split out.

| | Window | Roughly | What people usually report |
|---|---|---|---|
| 1 | **Menstrual** | days 1–5 | Low, inward. Most people want fewer commitments here. |
| 2 | **Follicular** | after your period ends | Coming back. Energy returning. |
| 3 | **Late follicular** | the run-up to ovulation | The most outgoing stretch for most people. |
| 4 | **Ovulatory** | ovulation and the day after | Short. Often the most confident days. |
| 5 | **Luteal** | after ovulation | Steady. Good for finishing rather than starting. |
| 6 | **Late luteal** | the last 5–6 days | Premenstrual. This is the window worth protecting. |

Menstrual and late luteal are the best-evidenced. The four in the middle rest on hormonal logic and on what women report, which is softer. She talks about them accordingly.

### The maths, in the open

```
next period = last period start + your cycle length
ovulation   = next period − 14 days
```

Most apps put ovulation on "day 14, counting forward". That is only right for a 28-day cycle. The luteal phase is the stable one, about 14 days for nearly everyone; the follicular phase is the part that stretches. On a 34-day cycle ovulation falls around day 20; a "day 14" model is **six days out**, and every window after it inherits the error.

### What she will never tell you

A 2025 meta-analysis across 102 studies and roughly 4,000 women found that **objective performance does not meaningfully vary across the cycle.** You are not measurably worse at thinking or working in any week. What does vary is subjective: energy, mood, how heavy everything feels.

So the only honest source of information about your cycle is **you**. That is why there is a message every morning, and why she only ever describes what you told her.

After about three cycles she starts offering to move the window boundaries to match what you actually said. She always asks first.

---

## The calendar, if you ask

The original idea: your cycle in Google Calendar as six windows, in a calendar of their own, marked as *free*. When you pick a date for a trip, a negotiation or a party, you can see what you're choosing.

She offers it once, when you first meet. If you say yes she creates the calendar, writes the current cycle and one predicted one, and recalculates when your period comes early or late. With the calendar connected she also reads your day and speaks up: *"You've got five calls today and yesterday you said you were wiped out. Want to move a couple?"* She suggests. She never moves anything herself.

---

## Your data

No server, no account, no sign-up, no analytics.

**Everything you tell her is a markdown file in your folder:** your questions, your days, your cycle history. Open it, edit it, delete it.

Your conversation is handled by the assistant you run her in, like any other chat with it.

**If you turn the calendar on**, the only thing that reaches Google is six window names and their dates. Not symptoms, not anything you said. And the names can be neutral: ask for them and your calendar reads "Low Tide" and "High Tide".

---

## Setup

Two minutes. Works in **Claude**, **ChatGPT**, **Cursor**, **Codex**, or anything with an agent.

**Claude.** Download `burning-girl.skill` from this repo and save it as a skill. Open the project or folder you want her to live in and say *"Burning Girl"*.

**ChatGPT.** Create a project, paste the text of [`skill/SKILL.md`](skill/SKILL.md) into the project instructions, say *"Burning Girl"*.

**Cursor, Codex, Claude Code.** Copy the contents of `skill/` into a folder called `burning-girl` inside your working folder. Say *"read burning-girl/SKILL.md and start"*.

Then answer four things: what time, which questions, whether you want the cycle, and where your planning lives if you keep one. More detail and what to do when something breaks: [SETUP.md](SETUP.md).

---

## Talking to her

No commands. Write the way you'd write to a person, in your own language.

*"Drop the energy question." "Ask me whether I went outside." "Write at nine." "My period started." "Not today, let's do it tomorrow." "What do my notes say about sleep?" "Stop the mornings."*

---

## Where this is up to

Early. Built by one person for herself, now being tried by a few others. The morning, the notes and the cycle maths are solid. The part that adapts the windows to your body and the hypothesis summaries are **hypotheses themselves**: not proven on anyone yet, including me.

**If she's useful to you, star the repo** ⭐ [github.com/michiamoalena/burning-girl](https://github.com/michiamoalena/burning-girl). It's how other people find her.

Issues and pull requests welcome, especially **"this broke while I was setting it up"** and **"this was wrong about me."** Those two are worth more than any feature request.
