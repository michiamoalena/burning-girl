# Setup

Ten minutes, most of it answering questions about yourself.

## Before you start

- **Claude**, with the **Google Calendar** connector turned on
- **Browser access**, once — Google's calendar API can create events but not calendars, so the only way to make you a separate one is through the browser. After setup you'll never need this again.

## 1. Install the skill

Download `burning-girl.skill` from this repository and save it. In Claude, use **Save skill** on the file.

Prefer to do it by hand? Copy the contents of `skill/` into your skills directory.

## 2. Make a home for it

Create a project and call it **Burning Girl**. Add the skill to it.

This isn't strictly required, but it's worth it: your cycle data stays in one place instead of scattered through work chats, and the morning check-in has somewhere to live.

## 3. Say hello

> set up my cycle calendar

Then answer as they come:

**Your cycle.** Send two or three screenshots from whatever period app you use — it'll read the dates out of them. No app? Just say when your last period started, how long it usually lasts, and roughly how long your cycle runs. "About 30" is a fine answer.

**Browser access.** It'll ask, create a calendar called *Burning Girl*, and come back. If that fails it'll ask you to make one yourself, and if that fails too it'll write into your main calendar and tell you it did.

**Morning check-in.** It'll ask whether you want a message each morning and at what time. Say no if you want — you'll just need to tell it yourself when your period starts.

**Window names.** Medical by default. If you'd rather they weren't readable over your shoulder, ask for the neutral ones.

## 4. Look at your calendar

Six windows across this cycle and the next, marked as *free* so nobody sees you as busy.

Try it straight away — pick something you need to schedule in the next month or two, and see which window it lands in. That's the whole product.

---

## When things go wrong

**Screenshots didn't read properly.** Just tell it the dates instead.

**Couldn't create the calendar.** It'll fall back to your main calendar. To fix it later: create a calendar in Google Calendar settings, then say *"move my cycle windows into the Burning Girl calendar."*

**No morning messages arriving.** Scheduled tasks aren't available everywhere. Ask it to check — if it can't, you're in manual mode, and *"it started"* is the phrase that matters.

**Dates look wrong.** Say *"my cycle is actually about N days"* and it'll redo everything. If your cycles vary a lot, say so — it'll stop predicting so far ahead.

**Want it gone.** Delete the *Burning Girl* calendar in Google Calendar, delete `MY_CYCLE.md`, remove the skill. Nothing is left anywhere else.
