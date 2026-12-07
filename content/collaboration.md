---
title: Collaboration
slug: collaboration
order: 3
---

# Sharing a book across devices

another.money can keep one book in sync across several devices — your phone and
laptop, or two people sharing a household budget — while staying
**end-to-end encrypted**. The sync relay only ever stores ciphertext; it can't
read your accounts, amounts, or names.

> Collaboration is an optional, premium feature. A single local book never needs
> it and never talks to a server.

## How it works

1. **Invite.** On the device that owns the book, open **Set up collaboration**
   and tap **Create invite**. You get a QR code and a link — both do the same
   thing. An invite works for one hour and for one device.
2. **Join.** The other device opens the link or scans the code, then chooses
   **its own password** for the book on that device. Nobody has to share a
   password, and nothing secret is in the invite.
3. **Approve.** The owner's device asks whether to let the new device in. Check
   that the code on the new device matches the one you see, then approve. You
   don't have to wait on the invite screen: the request shows up the next time
   you open the app.
4. **Keep the app open for a minute.** After you approve, your device sends the
   book on its next sync. Until then, the new device shows an empty book with a
   note saying it is waiting.
5. **Sync.** From then on, both devices sync on their own: changes go through
   the relay, encrypted, and merge on each device.

## Offline-friendly

Every device works fully offline and merges cleanly when it reconnects —
edits made on different devices combine without clobbering each other, and
deletes are respected. You can keep using the app on a plane and it'll catch up
later.

## Good to know

- **Each device has its own password.** It only unlocks the book on that device.
  A device gets access because the owner approved it, not because it knows a
  password.
- **Keep the recovery phrase safe.** The owner gets a 24-word recovery phrase.
  If every device is lost, it brings the book back on a new one.
- **Removing a device.** The owner can remove a device. The book then switches
  to a new key that device never gets, so it can't read anything added after.
- **It's still your data.** Even while shared, the book stays a local encrypted
  file on each device. Turning sync off leaves each device with its own copy.
