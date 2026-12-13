# Munshi

**Your shop's khata, kept by voice.** The owner talks the way they talk at the counter, and Munshi writes it down.

- **Try it:** [munshi-xi.vercel.app](https://munshi-xi.vercel.app)
- **Android app:** grab `Munshi.apk` from the [latest release](../../releases/latest)
- **Pitch deck:** [`pitch/Munshi-Finale.pptx`](pitch/Munshi-Finale.pptx)
- **Demo video (1:55):** [`video/Munshi-demo.mp4`](video/Munshi-demo.mp4)

---

## The problem

India has about 1.3 crore kirana stores, and they sell around 91% of the country's groceries (Redseer, 2026). Most are run by the owner and maybe one family member.

Udhaar, or credit, keeps these shops going. Regulars take goods now and pay at the end of the week or the month. But the owner is weighing dal and handing over change while the next customer waits. So the credit goes into a notebook if there's time, or just into memory. At month end comes the question every shopkeeper knows: *"Ramesh ne kal 400 ka saaman liya tha... ya 500?"*

Khata apps exist, but they ask a busy owner to stop and type, often on English-heavy screens. Plenty of owners are slow on a phone keyboard, more so in their own script. Every one of them can talk.

## The solution

Munshi is a khata you speak to. The owner says what happened, Munshi reads it back, and it's saved once they say *haan*. Then Munshi helps get the money back. It runs on the web and as an Android app.

## Features

### Talk to your khata

- **Udhaar, payments, sales and expenses, all by voice.** "Ravi ko 200 udhaar", "Sunita ne 300 diye", "50 ka doodh becha", "bijli ka bill 800".
- **Several entries in one sentence.** "Ravi ko 200 udhaar, aur Sunita ne 300 diye" becomes two entries, read back together and saved with one *haan*.
- **Nothing saved without a yes.** Every name and amount is read back out loud first. Anything over ₹5,000 needs a second yes, and an amount the owner never said is never saved.
- **In the owner's language.** Hindi, Gujarati, Marathi, Bengali, Tamil, Telugu, Kannada, Malayalam, Punjabi, Odia and English, plus Hinglish and other mixes. Munshi answers out loud in the same language.
- **Names matched by sound.** Ramesh, रमेश and રમેશભાઈ are the same customer, and close calls become a question instead of a guess.
- **Anjaan Grahak.** "200 udhaar" with no name goes to one bucket for customers the owner can't name, with the time of each entry. Later, "anjaan wali 200 Ravi ki thi" moves it to Ravi.
- **Fix it by voice.** "Sunita wala 500 nahi, 50 tha" corrects an older entry. Entries can be deleted the same way.
- **Aur kuch?** After answering, Munshi asks if there's more and keeps listening. "Bas" ends it.

### Reminder calls

- **Munshi makes the call.** Say "Ravi ko call karke yaad dilao" and Munshi rings Ravi's phone for real.
- **In its own voice.** It greets him by name, says which shop is calling and how much is due, in the shop's language.
- **One key for an answer.** Ravi presses 1 if he'll pay today or 2 for this week, and the promise is written into his khata straight away.
- **The owner sees it happen.** The call shows on screen as it goes (ringing, picked up, what he pressed), and Munshi tells the owner the result.
- **Straight to payment.** If Ravi pressed 1, a WhatsApp message with the amount and a UPI pay link is ready for the owner to send with one tap.
- **The owner decides.** Reminder calls are a switch in the account settings. With it off, "yaad dila do" sends a WhatsApp reminder instead. Any customer can be marked as "no reminders".

### Getting paid

- **WhatsApp reminders and statements.** Polite, with the exact balance, sent from the owner's own WhatsApp.
- **UPI pay link.** Opens the customer's UPI app with the amount already filled in.
- **UPI payments from bank SMS (Android).** A payment that comes in is joined to the entry the owner spoke, or saved as a sale of its own. Only the payment details leave the phone, never the message.

### See the shop

- **Ask out loud.** "Aaj kitna bika?", "sabse zyada kiska baaki hai?", "Ravi ka is mahine ka hisaab". Munshi answers out loud and shows it on screen.
- **Dashboard and khata.** Today's sales, dues and payments at a glance, and each customer's full history with the time of every entry.
- **Stock and expiry.** "Kya expire hone wala hai?" gets a spoken answer, and a 9 am phone notification warns before stock goes bad.
- **Export.** The whole khata, whenever the owner wants it.

### Always on, and safe

- **Web and Android, in sync.** Two phones can share one khata, and the latest shows up whenever you switch screens.
- **Keeps working.** If the AI service is down, a simpler backup keeps entries going. With no network, typed entries wait on the phone and sync later.
- **Locked to the owner.** The Android app can sit behind the phone's fingerprint or screen lock.
- **No recordings kept.** Voice entries keep no audio. Only confirmed entries are saved.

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
video/   Munshi-demo.mp4        1:55 demo video
```

The Android app is attached to each [release](../../releases).
