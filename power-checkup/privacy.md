---
title: Power Checkup privacy
---

# Power Checkup privacy

Power Checkup looks at what Windows has recorded about your PC's battery, sleep and wake-ups, and explains it. It only
reads; it never changes anything. Here's what it does with your information.

## What a scan reads

A scan reads your PC's maker and model, Windows' battery report, its System event log (wake-ups, sleep, shutdowns, power plan changes, USB
devices keeping the PC from its lowest-power state), your power settings, the scheduled tasks and devices allowed to
wake the PC, whether Windows' automatic maintenance may wake it, and the names of those USB devices from Windows'
device list. A Deeper scan, which Windows asks you to allow, also reads what's keeping the PC awake right now,
Windows' sleep study, the wake timers set right now, and Windows' record of slow sleeps and wakes (it keeps the names
of the apps, drivers and devices involved, not their folders). The battery report includes your
PC's name and the battery's serial number: Power Checkup never keeps either.

A scan contacts nothing on the internet.

## Where it keeps things

Everything Power Checkup saves stays in one folder on this PC: the app's own folder, which Windows removes when you
uninstall Power Checkup (Delete saved data shows its full path; a copy run outside the Microsoft Store uses
**%LOCALAPPDATA%\PowerCheckup**). It holds:

- **scans:** each scan, so you can see your last results when you open the app again. Only the newest 10 are kept.
  They include the names of your scheduled tasks, devices and power plans, as the cards show them.
- **sent:** a copy of each piece of feedback you send, with the code that lets you delete it later.
- **crashes:** if the app runs into an error it didn't expect, a short error report (when, the app and Windows
  versions, and the error with where in the app it happened), with your user name, your name, your PC's name and
  folder paths replaced by placeholders. Only the newest 10 are kept.
- **window.json:** the window's size and place, so it opens the way you left it.

Delete saved data in the menu removes the saved scans and error reports.

## Send feedback

If you choose Send feedback in the menu (or Submit feedback on a card), the app shows you exactly what will be sent
before anything goes. It sends:

- your latest scan, with your user name, your name, your PC's name, folder paths and web addresses replaced by
  placeholders such as \<USER\>;
- your notes, with the same details removed;
- which card you meant, if you started from one;
- the newest error report, if there is one and you leave "Include the error report" ticked, with web addresses in
  its messages also replaced;
- your email address, only if you typed one, so the developer can reply.

It goes to the feedback service Power Checkup shares with PC Checkup (a small Cloudflare Worker), where only the
developer can read it. Your IP address isn't kept. Feedback is deleted after 365 days, or sooner: **Your sent
feedback** in the menu lists what you sent, and Delete removes it from the service and from this PC.

## Ask AI about this

Some cards have **Ask AI about this**. It shows you a question about that card (instructions for the AI, your PC's
maker and model, whether it uses Modern Standby, and the card's text), with your user name, your name, your PC's name,
folder paths and web addresses replaced by placeholders, as in feedback. Copy to clipboard copies it, and you paste it
into whichever AI chat you use. Power Checkup doesn't open or send anything: what happens to it after you paste it is
up to that AI service and its privacy policy.

Nothing else ever leaves your PC, unless you paste it somewhere yourself.
