# Munshi

**Your shop's khata, kept by voice.** The owner talks the way they talk at the counter, and Munshi writes it down.

- **Try it:** [munshi-xi.vercel.app](https://munshi-xi.vercel.app)
- **Android app:** grab `Munshi.apk` from the [latest release](../../releases/latest)
- **Pitch deck:** [`pitch/Munshi-Finale.pptx`](pitch/Munshi-Finale.pptx), plus the round 1 deck
- **Demo video (1:55):** [`video/Munshi-demo.mp4`](video/Munshi-demo.mp4)

---

## The problem

India has about 1.3 crore kirana stores, and they sell around 91% of the country's groceries (Redseer, 2026). Most are run by the owner and maybe one family member.

Udhaar, or credit, keeps these shops going. Regulars take goods now and pay at the end of the week or the month. But the owner is weighing dal and handing over change while the next customer waits. So the credit goes into a notebook if there's time, or just into memory. At month end comes the question every shopkeeper knows: *"Ramesh ne kal 400 ka saaman liya tha... ya 500?"*

Khata apps exist, but they ask a busy owner to stop and type, often on English-heavy screens. Plenty of owners are slow on a phone keyboard, more so in their own script. Every one of them can talk.

## The solution

Munshi is a khata you speak to.

- **Say it, hear it, confirm it.** "Ravi ko 200 udhaar, aur Sunita ne 300 diye." Munshi reads both entries back and saves them only after the owner says *haan*. Anything over ₹5,000 needs a second yes.
- **In the owner's language.** Hindi, Gujarati, Hinglish and eight more Indian languages, mixed however people actually speak.
- **Built for a messy counter.** No name? The entry goes to *Anjaan Grahak* and can be moved later by voice. Wrong amount? Just say so. UPI payments are picked up from bank SMS. "Aaj kitna bika?" gets a spoken answer and a dashboard.
- **Getting paid.** Munshi can phone a customer and tell them what's due in its own voice. They press 1 to pay today or 2 for this week, and the promise lands in their khata. If they press 1, a WhatsApp message with the amount and a UPI pay link is ready for the owner to send with one tap.
- **Keeps working.** If the AI is unavailable a simpler backup keeps entries going, and typed entries wait on the phone when there's no network.

It runs on the web and as an Android app, and the same khata stays in sync across phones.

## Our approach

We started from the owner's day, not from the technology.

1. **Voice first, because hands are busy.** Talking costs the owner nothing extra in the middle of a sale. Typing does.
2. **Trust before convenience.** A misheard amount is worse than no ledger at all. So every entry is read back, nothing is saved without a yes, and the rules about money are fixed, not left to a guess.
3. **Their language, their words.** Names, items and amounts are understood the way shopkeepers say them, across scripts and with mixed Hindi and English.
4. **Collecting matters as much as recording.** A khata that doesn't help the money come back is only half useful, which is why reminders, calls and pay links are part of the core.

## Counter mode (beta)

Today the owner talks to Munshi. The next step is Munshi listening to the counter itself.

In counter mode Munshi follows the conversation at the counter and tells the owner's voice apart from each customer's. Small cash sales save themselves. Udhaar, or anything Munshi isn't sure about, waits for the owner's one tap or *haan*. Audio is only streamed while someone is actually speaking, and the owner can read back the whole conversation, speaker by speaker.

The long-term plan is a **Munshi Box**: a small device for the counter, like the UPI soundboxes that are already on so many counters, with its own microphones. It would know who is speaking, clean up shop noise on the device itself, and announce every entry out loud.

## What's in this repository

This repo is a showcase. The source code is private.

```
pitch/   Munshi-Finale.pptx     finale deck, one slide per judging area
         Munshi-Round1.pptx     round 1 deck
video/   Munshi-demo.mp4        1:55 demo video
```

The Android app is attached to each [release](../../releases).
