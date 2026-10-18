You run your own copy of the bot, so you hold its data, and you're responsible for it. This page
says what the bot keeps and for how long. It keeps as little as it can.

## What is kept

| What | How long | Why |
|---|---|---|
| **Recent messages** (raw, in the database) | 72 hours | So the bot can process messages safely after a crash and clean up after a ban within WhatsApp's two-day delete window. |
| **Message fingerprints and details, no text** | 7 days (30 days for ones the bot acted on) | To match edits to the original, and for ban cleanup. |
| **A redacted snapshot of each deleted message** (text and thumbnail) | 30 days | So admins can review the case. Deleted at once if an admin says *not spam*. |
| **Confirmed spam**, as fingerprints plus redacted text | Fingerprints while they keep matching, the redacted text up to 180 days | So repeats are caught. |
| **Blacklisted numbers** | Until you remove them | Stored as hashes made with your `HASH_KEY`, not in the clear. |
| **Settings, case decisions and an audit log** | Until you remove them | So you can see who changed what. |
| **The WhatsApp login** | Until you unlink it | Needed to stay connected. It's in the database, which is why [backups](Back-Up-and-Restore) matter. |

## What is never kept

- **Normal conversation.** There is no collection of ordinary messages, none is used for training,
  and a message that wasn't flagged keeps no text after the 72 hours.
- **Phone numbers or message text in the logs.** Numbers are masked, like `+966 5•• ••• •12`.
- **Your `.env` secrets in the logs.** Error messages never contain the AI key.

## What leaves your server

- **Nothing**, by default.
- **With the AI check on and a hosted provider**: the redacted text of *suspicious, uncertain*
  messages, plus the links in them, to that provider. With a local model, nothing leaves. See
  [The AI check](The-AI-Check).
- **Operator alerts**, if you configure a webhook, Telegram or email: short notices about the bot's
  health, with no message text.
- **WhatsApp itself**, of course, sees the bot's connection like any linked device.

## What admins can see

- Review cases say who sent the message, how long they've been a member, and why the bot flagged
  it. The blacklist list shows numbers masked except for the last two digits.
- A case may show the redacted snapshot of the message, so use an **admins-only** review group.
  The bot warns if the review group contains people who aren't admins of the protected group.

## Removing data

- Recent messages and fingerprints expire on their own.
- Remove a blacklist entry with `.blacklist remove`.
- To wipe everything, remove the database volume. You'll need to pair again.
