---
title: PC Checkup privacy
---

# PC Checkup privacy

PC Checkup looks at your PC and tells you what could make it faster. It only reads; it never changes anything. Here's
what it does with your information.

## Where it keeps things

Everything PC Checkup saves stays in one folder on this PC. The version you download keeps it in
**%LOCALAPPDATA%\PcTuneup**, which is the folder named below. The Store version keeps it in the app's own folder, which
Windows removes when you uninstall PC Checkup; Delete saved data shows that folder's full path.

## What a scan reads

A scan reads Windows' settings, its event logs, the apps you have installed and the health of your hardware: drives,
memory, battery and so on. The results stay on this PC. Each scan is saved in **%LOCALAPPDATA%\PcTuneup\facts** so you
can see your last results when you open the app again; only the newest 10 are kept. A Deeper scan's list of what
Microsoft Defender skips (which Windows shows only to administrators) isn't saved in full: only exclusions of the kind
malware uses are, plus how many others there were. When your system drive is short of space, a scan also looks for
files of 1 GB or more in your own folders (not AppData) and installed apps you haven't opened in 6 months (from
Windows' own record of the apps you open), or, when it can't tell, your biggest installed apps. Their names and folders are only shown on screen: saved scans, feedback and
"Ask AI about this" get only how many there are and their total size. Cards you mark OK are remembered in
**%LOCALAPPDATA%\PcTuneup\marked-ok.json** (which card, a code for its result and the date, not the result's text).

## What a scan contacts

A few checks need to talk to the internet. Only these:

- **Connection test:** pings to your router, to Cloudflare (1.1.1.1) and to Google (8.8.8.8), to see where a
  connection loses data.
- **DNS speed:** looks up five popular sites (wikipedia.org, microsoft.com, amazon.com, bbc.com, github.com) through
  your PC's own DNS server, Cloudflare and Google, to see which answers fastest.
- **Clock:** asks time.windows.com, Microsoft's time server, what time it is, and looks up its address through your
  PC's DNS server.
- **App updates:** winget, Windows' own app installer, downloads Microsoft's list of app versions to see which of
  your apps have updates. Your list of apps stays on this PC.
- **Driver updates:** Windows Update's own search for driver updates. Like Windows' own check, it sends your
  hardware's IDs to Microsoft (or to your organization's update server). Nothing is downloaded or installed.

None of these send your name, files, scan results or anything else about you. No addresses or network names from
these tests are kept.

## Send feedback

If you choose Send feedback in the menu (or Submit feedback on a card), the app shows you exactly what will be sent before anything
goes. It sends:

- your latest scan, with your user name, PC name, account names, network names, web addresses and other personal
  details replaced by placeholders such as \<USER\> (printers become "Printer 1", "Printer 2" and so on), and
  without the names of the files apps crashed in (of iPhone or iPad backups, only how many there are and their
  total size rounded to 10 GB);
- your notes, with the same details removed;
- which card you meant, if you started from one;
- how many cards you marked OK, not which ones;
- if the app couldn't work out an item (or show the results), the error it hit, with the same details removed;
- if you leave "Include the error report" ticked, the newest error report: when PC Checkup ran into a problem it
  didn't expect, it saves the app version, Windows version and the technical details of the error (with the same
  details removed) in **%LOCALAPPDATA%\PcTuneup\crashes**. These reports stay on this PC unless you send one;
- your email address, only if you typed one, so the developer can reply.

It goes to PC Checkup's feedback service (a small Cloudflare Worker), where only the developer can read it. Your IP
address isn't stored, and each submission is deleted automatically after 365 days. A copy of what you sent stays on
this PC in **%LOCALAPPDATA%\PcTuneup\sent**.

## Ask AI about this

"Ask AI about this" shows you the text first, then copies it to your clipboard. It doesn't open any website, and the
app itself sends nothing. What happens next is up to you: if you paste it into an AI chat, that service's own
privacy policy applies. If Windows clipboard sync is turned on, Windows may copy the clipboard to your other devices.

## Support PC Checkup

Support PC Checkup, in the menu, opens the developer's donation page in your browser. PC Checkup sends nothing when
you use it, and payments are handled entirely by that site under its own privacy policy.

## Deleting your information

- **Saved scans:** open the "..." menu at the top right and choose Delete saved data. It says what it will remove,
  then deletes your saved scans, exports and reports saved by earlier versions, your copies of sent feedback, error reports and the cards
  you marked OK;
  your settings stay. You can
  also delete the whole %LOCALAPPDATA%\PcTuneup folder, which removes the settings too. For the Store version,
  uninstalling PC Checkup removes its folder and everything in it.
- **Feedback you sent:** it's deleted automatically after 365 days. To delete it sooner, open **Your sent feedback**
  (a link in this Privacy note and in the Send feedback window) and click Delete next to it. The app asks PC
  Checkup's feedback service to delete it, using the delete code the service gave when it was sent (kept in the
  .receipt.json file next to your copy), and then deletes your copy. If you've already deleted your copy, ask
  through Send feedback with the reference instead.

PC Checkup is a free personal project. It has no ads, no accounts and no tracking.
