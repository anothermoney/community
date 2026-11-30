---
title: Privacy policy
slug: privacy-policy
order: 90
nav: footer
---

# Privacy Policy

**Last updated: 30 November 2026**

another.money is a personal-finance app built to keep your financial data on
**your** devices and under **your** control. This policy explains, in plain
terms, what happens to your data — and, more importantly, what does *not*.

## The short version

- Your accounts, transactions, budgets, and plans live **on your device**. By
  default they are never sent to us.
- We do **not** require you to create an account with us to use the app.
- We run **no analytics, tracking, or advertising**. Crash reports exist, but
  by default they are **held on your device until you choose to send one** —
  nothing is sent without your tap.
- Optional features that leave your device — **cloud backup** and
  **collaboration** — are designed so that we (and our servers) **cannot read
  your financial data**: it is encrypted before it leaves your device.
- **Linked documents** (receipts, statements) are stored in **your own**
  Google Drive or Dropbox, never by us. The book keeps only a link to each
  file.
- We do not sell or share your data with anyone.

The rest of this document is the detail behind those statements.

## Who we are

another.money (“we”, “us”) is operated by **Stéphane Mojon**, Chemin des
Rosiers 2, 1052 Le Mont-sur-Lausanne, Switzerland. If you have any question
about this policy or your data, contact us at
**[privacy@another.money](mailto:privacy@another.money)**.

For the purposes of data-protection law, Stéphane Mojon is the data controller
for the limited data described below.

## Data stored on your device

When you add accounts, transactions, categories, budgets, payees, and recurring
plans, that information is stored **locally on your device** in the app’s
database. It is not transmitted to us.

**Encryption.** When you protect a book with a password, its database is
encrypted at rest on your device:

- On Android and iOS, using SQLCipher (AES-256), with your password stretched
  through a strong key-derivation function (PBKDF2-SHA512, ≥600,000 iterations).
- In the web app, using AES-GCM with your password stretched through Argon2id
  (OWASP “high” parameters).

**Books without a password are not encrypted.** The app lets you create a book
without setting a password; if you do, that book is stored unencrypted on your
device and relies on your device’s own security. You can add a password later to
encrypt it. We recommend setting a password, especially before enabling cloud
backup or collaboration.

**Biometric unlock.** If you turn it on, the app uses your device’s biometric
authentication (fingerprint / Face ID) to unlock an encrypted book. Your
biometric data never leaves your device and is never seen by us — the app only
asks the operating system to confirm a match.

**Passkey unlock (web app).** In the web app you can unlock an encrypted book
with a passkey instead of typing the password. This uses your browser’s or
device’s passkey (WebAuthn) support; the key material that unlocks the book is
derived on your device and stored only in your browser. We never receive it.

## Optional cloud backup and sync

You can choose to connect **your own** Google Drive or Dropbox account to back up
and sync a book. This is off by default and entirely optional.

- Your data is stored in **your own** cloud account, not on any server operated
  by us. We never receive a copy.
- We request the **minimum** access needed: on Google Drive, the `drive.file`
  scope, which limits the app to only the files it creates — it cannot see any
  of your other Drive files. On Dropbox, access is limited to the app’s own
  folder. We also read your account’s email address to show you which account is
  connected.
- If your book has a password, the file uploaded to your cloud account is
  **encrypted** (the same encryption described above) before it leaves your
  device. A book without a password is uploaded without that encryption — so,
  again, set a password before syncing anything sensitive.
- The app stores the authentication tokens for your cloud account **locally on
  your device** so it can sync without asking you to sign in each time. Your
  cloud provider’s own privacy policy governs how they handle your data:
  [Google Privacy Policy](https://policies.google.com/privacy) ·
  [Dropbox Privacy Policy](https://www.dropbox.com/privacy).

In the web app, signing in to Google passes through a small helper on our
website (`app.another.money/api/oauth`) that adds the app’s Google client
secret to the token exchange and hands the result straight back to your
browser. It stores and logs nothing.

You can disconnect cloud sync at any time from the app’s settings. Removing the
app’s files from your Drive/Dropbox is done through your cloud provider.

## Optional linked documents

You can attach documents — receipts, statements, invoices — to your
transactions. This is off until you connect a storage for it in *Book
settings → Linked documents*, and the connection belongs to that device only
(each device, and each person sharing a book, connects their own account).

- **We never store your documents.** They are uploaded to **your own** Google
  Drive or Dropbox account, into a folder named `another.money/Book-…` (a
  neutral name — never the book’s or a person’s name). The same minimum
  access applies as for cloud backup: Google Drive `drive.file` (only files the
  app created) and Dropbox’s app folder.
- **Your documents are protected by Google or Dropbox** under your account
  with them. Unlike your books, they are **not** end-to-end encrypted by
  another.money.
- **What the book stores about each document:** its file name, type and size,
  two checksums (to notice if the file is later changed), the provider’s link
  to it, its folder, and the connected account shown partly hidden (for
  example `s•••@gmail.com`). This link information is part of your book: it is
  encrypted with the book when the book has a password, and it travels with
  the book to your backups, your other devices and the people you share the
  book with. To open a document, each of them uses their own Google or
  Dropbox access.
- **Photos you take** are made smaller on your device before upload; PDFs and
  other files are uploaded unchanged.
- **Offline copies.** Documents you view or attach are kept on your device so
  they open without a connection — encrypted with a key that stays on the
  device, never synced, limited to a size you choose (200 MB by default).
  Disconnecting the storage deletes them.
- **A link you paste** (for example to a file on another website) is only
  stored as text and opened in your browser; the app never downloads it.

Disconnecting the storage on a device forgets its sign-in there; your
documents and the links in your book stay. Deleting the documents themselves is
done through Google Drive or Dropbox.

## Optional collaboration (sharing a book across devices)

You can choose to share a book so it stays in sync across your own devices or
with people you invite. This uses a **relay server** we operate at
`sync.another.money` to pass changes between devices. It is off by default.

The relay is **zero-knowledge by design**:

- Everything the relay stores about your book’s contents is **end-to-end
  encrypted**. The encryption keys are derived on each device from the shared
  book password and never travel to the server. **The relay cannot decrypt or
  read your financial data.**
- What the relay does hold, per shared book, is the encrypted change history and
  snapshot plus limited **operational metadata**: a per-book identifier (a hash,
  not a name), participating device identifiers and the device labels you set
  (for example “My phone”), public keys, and timestamps such as when a device
  last connected.
- Invitations to join a book expire automatically after **one hour**.
- All traffic to the relay is encrypted in transit (TLS 1.3).

**Retention.** A shared book’s encrypted data stays on the relay while the
book is shared. When its owner **stops sharing** it, the relay deletes that
data **30 days later**. A shared book that **no device has contacted for 12
months** is closed and its data deleted. What remains of a deleted book is a
small marker — the book’s public key, its revocation list and two dates —
so that a device coming back is told the book was closed instead of starting
it again. You can also revoke a single device’s access at any time from the
app, which removes its ability to sync, or ask us to delete a book’s relay
data sooner.

The relay is hosted in **Switzerland**, on a server rented from Infomaniak. Its software can be self-hosted
(its source code is being prepared for publication under an open-source
licence), so technically-inclined users may run their own relay instead of
using ours.

## Crash reports

If the app crashes or hits an unexpected error, it can produce a **crash
report** so we can fix the bug. You decide what happens to it, in
*App settings → Privacy*:

- **Ask each time** (the default). The report is **kept on your device**. The
  app tells you it is there; you can read exactly what it contains, then
  **send** it or **discard** it. Nothing is sent without your tap.
- **Always send.** Reports are sent as they happen. This is also the only
  setting that can report crashes in the app’s native layer, which happen too
  abruptly to ask first.
- **Never.** No reports are produced or kept.

A crash report contains: the error message and stack trace, the app version
and build, your platform and operating-system version, the device model, and
the sequence of screens that led to the crash (screen names only — no
parameters). It **never** contains anything from your books — no amounts,
account or payee names, notes, categories — and no account identity such as
your e-mail address. Browser addresses are reduced to the page path.

Reports you send go to our error-tracking service, operated for us by
**Sentry** (Functional Software, Inc.) and hosted in **the European Union (Germany)**, where
they are kept for **up to 90 days** and then deleted. Sentry processes them
under the [Sentry Privacy Policy](https://sentry.io/privacy/). You can change
your choice at any time; switching to *Never* also deletes any reports still
held on your device.

## Bug reports

If you choose to use the in-app **“Report an issue”** feature, the report you
submit is turned into an issue in our issue tracker on GitHub. The tracker
may be publicly visible, so don't include personal or financial details you
wouldn't want others to read. The report includes what you type, and — to help us reproduce the problem — the app version
and build, your platform, browser/device user-agent string, current theme and
language, the database schema version, and a **sanitised** reference to the
screen you were on (it deliberately excludes your account and record IDs). If
you add your **email address**, it is included so we can follow up; leaving it
out is fine. Bug reports are optional and only sent when you tap to send one.
GitHub processes this data as described in the
[GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Analytics, tracking, and advertising

There are none. The app contains no analytics, advertising, or third-party
tracking SDKs, and no usage statistics are collected beyond the update-check
counts described below. The only diagnostic
channel is the crash report described above, under your control. (Browsers
may also send our website automatic **security-violation reports** when a
page tries to load something our security rules forbid; they describe the
page and the blocked code, with your book names and invite codes removed,
and are kept only in short-lived server logs.)

**Update checks.** To tell you about new versions, the apps ask for the
latest version information: the web app fetches a small version file from
our website shortly after it starts, every six hours, and when you come
back to it; the Android and iOS apps ask our update service, **Expo**, at
start-up. Like any web request, these reveal your IP address and device
type to the server that answers. The Android and iOS update request also
carries the app version and a **random installation identifier** that the
update library creates on your device (it is not linked to your name,
e-mail or books, and changes if you reinstall). Expo uses it to deliver
updates and count installations per version. No data from your books is
sent. We do not
build a profile of you and we have no mechanism to track your behaviour across
apps or websites.

## Payments

The basic app is **free**: one book on your device, backup and restore,
imports, exports, reports and plans. **Premium** and **Team** are optional
subscriptions. [While the beta lasts, every Premium feature is unlocked for
free — delete this sentence when billing goes live.]

- **On Android and iPhone**, you buy through **Google Play** or the **App
  Store**; they handle payment, and we never see or store your card details.
  Our billing provider, **RevenueCat**, receives the store's confirmation of
  your subscription (product, dates, renewal state) so the app can unlock
  Premium.
- **No account.** The app doesn't ask who you are. Your first purchase
  creates a random **Premium key** — a meaningless code, not linked to your
  name or e-mail — and the subscription is recorded under it. Entering that
  key on another device (or scanning its QR code) unlocks the same Premium
  there. The key is stored on your device in its secure storage; keep it to
  yourself, since anyone with it gets your Premium.
- **What RevenueCat holds:** the Premium key, the store's purchase records for
  it, and technical data the store passes along (country, app version,
  device type). It never receives anything from your books.
- **In the web app**, Premium bought in the app applies when you enter your
  key; the web app then asks RevenueCat whether that key has an active
  subscription.
- You manage or cancel a subscription in your Google Play or App Store
  account (the app links there). Store and tax records are kept by the store
  as the law requires.

## Permissions we request

On Android and iOS, the app requests **biometric / Face ID** permission, used
solely to unlock encrypted books via your device’s authentication, and —
only if you turn on reminders — **notification** permission, used to show the
reminders you set for upcoming plans. Those reminders are scheduled on your
device; no notification service of ours is involved. Only when you tap
**Take photo** or **Choose photo** to attach a document, it asks for the
**camera** or **photo library** permission; the picture goes to your own
storage as described under “Optional linked documents”. The app does not
request location, contacts, microphone, or similar permissions.

## Data retention and deletion

- **On your device:** deleting a record, a book, or the app removes that data
  from your device. (Within a book, deletions are retained internally as
  tombstones so that changes reconcile correctly across your synced devices;
  they are excluded from backups and are gone once the book is deleted.)
- **In your cloud account:** managed by you, through your Google Drive or Dropbox
  account — book backups and linked documents alike.
- **Offline document copies:** deleted when you disconnect the documents
  storage, clear them in *Linked documents*, or remove the app.
- **On the relay:** see “Retention” above; revoke device access or stop sharing
  to remove data from our relay.

Because your primary data lives on your device and in your own cloud account, in
most cases you can exercise deletion directly, without needing to contact us.

## Your rights

Depending on where you live, you may have rights over personal data we hold —
such as to access, correct, or delete it, or to object to or restrict its
processing. Given the app’s design, the only personal data that reaches us is
the limited collaboration-relay metadata described above and any email you
include in a bug report; we do not hold your financial records. To make a
request, contact **[privacy@another.money](mailto:privacy@another.money)**. This policy and any such request are
governed by the laws of **Switzerland**, in particular the Swiss Federal Act on Data Protection (FADP).

## Children

another.money is not directed to children under **18**, and we do
not knowingly collect personal data from them. If you believe a child has
provided us personal data, contact **[privacy@another.money](mailto:privacy@another.money)** and we will delete it.

## Service providers

We use **Cloudflare** to host our website and web app. When you connect them, we
use **Google Drive** or **Dropbox** (your own account) for cloud backup and
linked documents,
**GitHub** to receive bug reports you choose to send, **Sentry** to receive
crash reports you choose to send, **Expo** (650 Industries, Inc.) to deliver
app updates, **Infomaniak** to host the sync relay, and — for subscriptions —
**Google Play**, the **App Store** and **RevenueCat**. Each processes data under its own privacy
policy. We do not use any other third-party processors for your data.

## Where your data is processed

- **Switzerland:** the sync relay (Infomaniak).
- **European Union (Germany):** crash reports you send (Sentry).
- **United States and other countries:** our website and web app are served
  through Cloudflare’s worldwide network; bug reports (GitHub), update checks
  (Expo) and subscription records (RevenueCat, Google Play, the App Store)
  are processed by companies based in the United States.

Where data goes to a country without an adequate level of data protection
under Swiss law, we rely on the provider’s certification under the
Swiss‑U.S. Data Privacy Framework or on standard contractual clauses.

## Changes to this policy

We may update this policy as the app evolves. When we make material changes, we
will update the “Last updated” date above and, where appropriate, notify you in
the app. Significant changes — such as introducing paid features — will be made
before the corresponding feature ships.

## Contact

Questions, requests, or concerns: **[privacy@another.money](mailto:privacy@another.money)**.
