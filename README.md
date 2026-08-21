<p align="center">
  <img src="assets/logo.png" alt="A girl on fire, calmly checking her Google Calendar" width="420">
</p>

# Burning Girl

**Your cycle, in the calendar you already plan your life in.**

> These are calendar estimates, not medical advice. Do not use them for contraception.

---

## Why this exists

I could already see what phase I was in. I had an app. I had a browser extension that drew my cycle day right on top of Google Calendar.

None of it helped, because seeing isn't planning. The overlay was a picture in a browser tab — nothing on my phone, nothing I could move, nothing connected to my actual week. My problem turned out to be very specific:

**I could see my phase and I couldn't do anything with it.**

The moment I wanted was small and completely ordinary. Someone says *"how about we meet in October?"* — I open my calendar, I see what I'd be walking into, and I pick a different week. That requires the cycle to live in the calendar itself. Not in another app I'd have to remember to open.

So this isn't a tracker. There are dozens of good trackers and this is worse than all of them at tracking. It does one thing they don't: it puts six named windows into your calendar, keeps them true, and reads your calendar back to you when something demanding lands in a week you'll wish it hadn't.

---

## What it does

- Asks about your cycle **once**, in conversation. Screenshots from whatever app you use are enough.
- Writes six windows into a **dedicated** Google Calendar, marked *free* so nobody's invitations break.
- Messages you each morning: what day it is, what's going on in your body, and one question. Answering is optional.
- Recalculates the moment anything changes — *"it started"* is all it takes.
- **Reads your calendar and warns you** when something heavy is sitting in a hard week.
- From around the third cycle, starts moving the window boundaries to match what you've actually reported.

---

## The maths, in the open

```
ovulation      = next expected period − 14 days
fertile window = ovulation − 5  →  ovulation + 1
next period    = last period start + your cycle length
```

Most apps compute ovulation as *day 14 counting forward from the start of your cycle*. That is only right if your cycle is 28 days long.

The luteal phase — ovulation to period — is the stable one, roughly 14 days for almost everyone. The follicular phase is the part that stretches. So ovulation is anchored to your **next** period, not your last one.

Concretely, on a 34-day cycle: ovulation lands on day 21. A "day 14" model puts it on day 14. **A week out** — and that error propagates into every window after it.

If your cycle is 28 days, both models agree and this makes no difference to you. If it isn't, it's the difference between a calendar that's useful and one that quietly lies.

---

## What it will not tell you

**That your brain works better on certain days.** A 2025 meta-analysis across 102 studies and roughly 4,000 women found that objective cognitive and physical performance does **not** vary meaningfully across the cycle. Subjective energy and how you feel — those do vary, reliably.

So Burning Girl will never tell you that you're sharper this week. It will tell you what you yourself said, in this window, over your last few cycles. That's the only claim anyone can make honestly, and it happens to be the more useful one.

**It will also never tell you not to do something.** No blocked days, no "don't schedule this here." It shows you the window and you decide.

---

## Honest limits

**Predictions assume your next cycle looks roughly like your last ones.** When cycles swing, predictions are wrong. The author's own cycles run 34–35 days — except for one that ran 43. So: the current cycle is calculated from a confirmed date, the next is marked as an estimate, and nothing beyond that is filled in at all. If your cycle is irregular, this will get things wrong, and it's better to know that now.

**Personalisation needs about three cycles** before it has anything to say. Until then the windows are textbook averages.

**Not contraception.** Not a diagnosis. If something looks unusual, that's a conversation with a doctor, and Burning Girl will say so rather than guess.

---

## About your data

There's no server, no account, no sign-up and no analytics. This is a skill that runs inside your own AI assistant.

**Everything you tell it stays in your own project**, on your side: cycle history, symptoms, energy, mood, health notes. It's a markdown file you can open, edit or delete whenever you like.

**What goes to Google is just the labels** — six window names and their dates, in a separate calendar of their own. Not symptoms, not what you said, not your history. And the labels can be called anything you want: ask for the neutral set and your calendar says "Low Tide" and "High Tide" instead of anything clinical. So even if someone glances at your screen, there's nothing there to read.

That's the whole trade, and it's a small one — but it's the point of the product. The dates have to be where you actually make decisions, or none of this works.

---

## Setup

Four steps, about ten minutes.

**1. Install the skill.** Download `burning-girl.skill` from this repo and save it into Claude.

**2. Make a home for it.** Create a project — call it **Burning Girl** — and add the skill there. This isn't decoration: your cycle data lives in that project instead of scattered through work chats, and the morning message has somewhere to arrive.

**3. Connect Google Calendar.** In your connector settings. This one you have to do yourself — it's a login.

**4. Say "set up my cycle calendar"** and answer as it asks.

Somewhere in the middle it will need to create a separate calendar for you, and it will try, in order: the calendar connector, a calendar MCP server if you have one, your browser, or writing the API call directly. Whichever route it takes, it may ask you to allow something — say yes, it's a one-off. If nothing works it will write into your main calendar and tell you so.

Full details, including what to do when something breaks, in [SETUP.md](SETUP.md).

## Talking to it

There are no commands to learn. Write however you'd write to a person.

Tell it when your period starts, or came early, or is late. Ask when your good week is. Ask whether the 14th is a bad day for something. Tell it to stop messaging you in the mornings. It works out what you mean.

The one thing worth remembering: **tell it when your period starts.** Everything else is optional; that one keeps the calendar honest.

---

## Status

Early. Built by one person, for herself, and now being tried by a handful of others. The maths and the calendar writing are solid. The part that adapts windows to your body is a **hypothesis** — it hasn't been proven on anyone yet, including the author.

Issues and pull requests welcome, especially **"this broke during setup"** and **"this was wrong about me."** Those two are worth more to this project than a feature request.

## Get in touch

I'd genuinely like to hear from you — particularly if you tried it and it didn't work.

- **Telegram** — [@michiamoalena](https://t.me/michiamoalena)
- **Instagram** — [@michiamoalena](https://instagram.com/michiamoalena)
- **Email** — [michiamoalena@gmail.com](mailto:michiamoalena@gmail.com)
- **Issues** — [open one](../../issues), no need to be polite about it

If you set this up and something went wrong, please say so. One person telling me where they got stuck is worth fifty people telling me it's a nice idea.

## Credits

Built by Alëna. The luteal-anchored approach is not original to this project — see [cycle-phase-engine](https://github.com/theanalyticalmum/cycle-phase-engine) for a clean standalone implementation and a good write-up of the edge cases, and [GoogleMenstrualCycleCalendar](https://github.com/FrankieBDev/GoogleMenstrualCycleCalendar) for a Google Apps Script tool that solves the same frustration a different way.

## Licence

MIT.
