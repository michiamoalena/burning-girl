<p align="center">
  <img src="assets/logo.png" alt="A girl on fire, calmly planning her month at a laptop while two cats panic" width="460">
</p>

<p align="center">
  <em>Planning your month around someone else's average.<br>It's fine. Everything's fine.</em>
</p>

# Burning Girl

**Plan the things that matter around how you're actually going to feel.**

> These are calendar estimates, not medical advice. Do not use them for contraception.

---

## What this is

If you menstruate, you already know that some weeks are easy and some weeks are not. What's hard is *acting* on that. You book the trip, agree to the negotiation, schedule the surgery, say yes to the conference — and only later find out which week you walked into.

Burning Girl puts your cycle into your Google Calendar as six named windows. Then, when you're choosing a date for something that matters, you can see what you're choosing.

That's it. It isn't a tracker — there are dozens of good trackers and this is worse than all of them at tracking. It's the step after tracking: **the part where the information finally reaches the decision.**

It's a skill for Claude. You install it once, tell it about your cycle once, and after that it lives in your calendar and messages you each morning.

---

## The six windows

Most apps show four phases. Four is the textbook version, and it's useless for planning — "luteal" covers fourteen days, and the last five of those are nothing like the first nine. So the two that actually matter get split out.

| | Window | Roughly | What people usually report |
|---|---|---|---|
| 1 | **Menstrual** | days 1–5 | Low, inward. Most people want fewer commitments here. |
| 2 | **Follicular** | after your period ends | Coming back. Energy returning, appetite for new things. |
| 3 | **Late follicular** | the run-up to ovulation | The most outgoing stretch for most people. |
| 4 | **Ovulatory** | ovulation ±1 day | Short. Often the most sociable and confident days. |
| 5 | **Luteal** | after ovulation | Steady. Good for finishing rather than starting. |
| 6 | **Late luteal** | the last 5 days | Premenstrual. This is the window worth protecting. |

Two of these are on firm ground — menstrual and late luteal are the best-evidenced. The four in the middle rest on hormonal logic and on what women consistently report, which is softer. Burning Girl treats them accordingly and won't pretend otherwise.

And over time these stop being averages. See below.

---

## What it will never tell you

Start here, because it explains everything else.

A 2025 meta-analysis across 102 studies and roughly 4,000 women found that **objective performance does not meaningfully vary across the cycle.** You are not measurably worse at thinking or working in any week. Every app that promises "your brain works better on these days" is selling something.

What *does* vary, reliably, is subjective: energy, mood, how much you want to be around people, how heavy everything feels.

Which means the only honest source of information about your cycle is **you.** Not a chart, not an average, not a study — what you actually said about how you felt, on those days, over your own cycles.

That's the whole reason there's a message every morning. It isn't a notification feature. It's the only way this can be true rather than decorative.

---

## How it works, day to day

**Every morning it writes to you.** What day of your cycle you're on, what's usually going on in your body right now, and one question about how you're doing. Two lines, one question, different every day. You don't have to answer — but the more you tell it, the more it knows.

**Tell it what you notice.** Not just "fine" or "tired" — cramps, headaches, sleep, appetite, mood swings, sore breasts, whatever's loud that day. It'll tell you how that tends to connect to where you are in your cycle, which is information most of us were simply never given.

**It reads your calendar and says something when it should.** *"You've got five calls today and yesterday you said you were wiped out — want to move a couple?"* It suggests. It never moves anything by itself, and it never tells you not to do something.

**It recalculates when things change.** Period came four days early? Tell it, in any words, and the whole calendar updates.

**After about three cycles it starts adjusting the windows to you.** Not the events — the boundaries themselves. If you've said for three cycles running that things get hard about a day before window six starts, it'll offer to move that boundary. That's the point where the calendar stops being a textbook average and becomes yours. It always asks first.

---

## The maths, in the open

```
next period = last period start + your cycle length
ovulation   = next period − 14 days
```

Most apps put ovulation on "day 14, counting forward from the start of your cycle." That's only correct if your cycle is exactly 28 days.

The luteal phase — ovulation to period — is the stable one, around 14 days for nearly everyone. The follicular phase is the part that stretches. So ovulation is anchored to your **next** period, not your last one.

On a 34-day cycle that means ovulation falls on day 21. A "day 14" model puts it on day 14 — **a week out** — and every window after it inherits the error.

If your cycle runs 28 days, both models agree and none of this matters to you. If it doesn't, it's the difference between a calendar that helps and one that quietly lies.

---

## Where it gets things wrong

**It assumes your next cycle looks roughly like your last few.** When cycles swing, predictions break. Mine run 34–35 days, except for one that ran 43. So the current cycle is calculated from a confirmed date, the next one is labelled an estimate, and nothing beyond that gets filled in at all. If your cycle is irregular, this will be wrong sometimes, and you should know that before you start.

**Personalisation needs about three cycles** before it has anything to say. Until then you're looking at textbook averages.

**Not contraception, not a diagnosis.** If something looks unusual it'll say "that's worth asking a doctor about" rather than guess.

---

## Your data

No server, no account, no sign-up, no analytics. This is a skill running inside your own assistant.

**Everything you tell it stays in your project** — cycle history, symptoms, energy, mood, health notes. It's a markdown file on your side that you can open, edit or delete.

**What reaches Google is only the labels:** six window names and their dates, in a calendar of their own. Not symptoms, not anything you said, not your history. And you can have the labels called anything — ask for the neutral set and your calendar reads "Low Tide" and "High Tide" instead of anything clinical. Someone glancing at your shared screen has nothing to read.

That's the whole trade, and it's the point of the product: the dates have to be where you actually make decisions.

---

## Setup

Four steps, about ten minutes.

**1. Install the skill.** Download `burning-girl.skill` from this repo and save it into Claude.

**2. Give it a home.** Create a project called **Burning Girl** and add the skill to it. Your cycle data then lives there rather than scattered through work chats, and the morning message has somewhere to arrive.

**3. Connect Google Calendar** in your connector settings. This one's a login, so it has to be you.

**4. Say "set up my cycle calendar"** and answer as it asks.

Along the way it needs to create a separate calendar for you, and it'll try several routes to do it — the calendar connector, an MCP server if you have one, your browser, or the API directly. It may ask you to allow something; that's a one-off. If none of it works it writes into your main calendar and tells you so.

More detail, including what to do when something breaks, in [SETUP.md](SETUP.md).

---

## Talking to it

No commands to learn. Write the way you'd write to a person.

Tell it your period started, or came early, or is late. Tell it you feel terrible. Ask when your good week is. Ask whether the 14th is a bad day to schedule something. Tell it to stop messaging you in the mornings.

The one thing worth remembering: **tell it when your period starts.** Everything else is optional; that one keeps the calendar honest.

---

## Where this is up to

Early. Built by one person for herself, now being tried by a few others. The maths and the calendar writing are solid. The part that adapts the windows to your body is a **hypothesis** — it hasn't been proven on anyone yet, including me.

Issues and pull requests welcome, especially **"this broke while I was setting it up"** and **"this was wrong about me."** Those two are worth more than any feature request.

---

## Why I want this to exist

I'd like women to stop planning their lives around an average.

Almost everything we're handed about our own bodies is a statistical middle: the 28-day cycle, day 14, the four tidy phases. None of it is *you*. And most of us have spent years arranging our weeks around a version of ourselves that came out of a textbook, quietly assuming we're the ones getting it wrong when it doesn't fit.

I think we'd all be better off leaning on what we actually notice instead. Your own record, your own weeks, your own body. That's the world I'd rather live in, and this is the smallest useful thing I could build toward it.

## Get in touch

Write to me — about anything. If you tried it and it broke. If it was wrong about you. If you just want to tell me a story about your own cycle, or say hello.

- **Telegram** — [@michiamoalena](https://t.me/michiamoalena)
- **Instagram** — [@michiamoalena](https://instagram.com/michiamoalena)
- **Email** — [michiamoalena@gmail.com](mailto:michiamoalena@gmail.com)
- **Issues** — [open one](../../issues), no need to be polite about it

One person telling me where they got stuck is worth fifty telling me it's a nice idea.

## Licence

MIT.
