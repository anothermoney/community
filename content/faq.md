---
title: FAQ
slug: faq
order: 6
---

# Frequently asked questions

### Is another.money free?

The app is in beta and free to try, on the web and on Android. Core
personal-finance use is the heart of the app; some advanced features (like multi-device collaboration) are
premium. Pricing will be announced before general availability.

### Do I need an account to use it?

No. There's no sign-up. You create a local book with a password and start using
it immediately. An account is only relevant if/when you opt into cloud features.

### Where is my data stored?

In an encrypted book file on your device. On the web that's in your browser's
local storage; on mobile it's in the app's storage. Use **Back up** to keep a
portable copy.

### What if I forget my book password?

There's no reset — the password encrypts the data and there's no backdoor. If
you lose it, the book can't be opened. Keep your password safe and keep a backup.

### Can I use it on my phone and computer together?

Yes — see [Collaboration](/collaboration). Multiple devices can share one book,
end-to-end encrypted, and sync automatically.

### Can I import from my old app or bank?

Yes. another.money imports **QIF, OFX, MT940, CAMT.053, and CSV** (with
ready-made column mappings for several popular budgeting apps), and backups
from the 2014 *anMoney* Android app restore directly. If your app's format is
missing, [open a ticket](https://github.com/anothermoney/community/issues)
with a small sample export.

### Does it support multiple currencies?

Yes. Accounts can be in different currencies, and cross-currency amounts convert
using the transaction's own date so historical figures stay accurate.

### Is there an iOS / Android app?

Android: yes —
[get it on Google Play](https://play.google.com/store/apps/details?id=money.another.app).
An iPhone app is on the way; until then the web app works on any phone or
computer.

### My sync says it's connected but changes aren't showing up.

Make sure both devices are online, and try **Sync now**. A device that just
joined waits until the owner's device sends the book: open the app on the
owner's device and keep it open for a minute. If it persists, please report
it (below) with what you were doing on each device.

### How do I report a bug or suggest a feature?

The app has a built-in bug-report option, and this site's content lives in a
public repository you can open issues and pull requests against. Friendly,
specific reports help a lot.

### Is another.money open source?

Yes. The app's source code is public under the **AGPL-3.0-or-later** licence:
<https://github.com/anothermoney/app>. You can read how your data is stored and
encrypted, build the app yourself, and suggest changes. The community content
(this site, guides, FAQ) is open for contributions too. See the repository's
`CONTRIBUTING` guide.
