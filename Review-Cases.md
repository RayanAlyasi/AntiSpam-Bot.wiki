When the bot flags a message and needs a person to decide, it opens a **case** with a short code
such as `#K7Q2`. This page shows what a case looks like and how to decide it.

## Where cases appear

- In your **review group**, if you [set one up](Set-Up-a-Review-Group), as each case comes in.
- Otherwise they **wait**. Send `.pending` to list them.

## What a case card shows

An example (the wording is the bot's; the details are made up):

```
🛡️ Review #K7Q2 · Riyadh Cars Market
Who: +966 5•• ••• •12 (member for 2 days, 3 earlier messages)
What: link
Why: <the reason the bot flagged it>
Score: 0.91
Source: known
Message: deleted ✔
Decide: react ✅ to ban or ❌ if it's not spam,
or reply ban, ok or delete only.
Auto-decision in 6 h: keep deleted, no ban
```

- **Who:** the sender's number is masked. The bot also says how long they've been a member.
- **Message:** *deleted ✔* or *still visible*. In a group that asks first, a flagged message stays
  up until you decide.
- **Source:** *known* means certain evidence, such as a copy of confirmed spam or a blocklisted link.
- **The line at the bottom** says what happens if nobody decides.

The title tells you the kind of case: *ban?*, *have a look*, *hacked account?*, *waiting for you*,
*listed elsewhere*, *appeal* or *notice*. A *hacked account?* case means a member's account may have
been taken over. Its card adds a `clear` choice that keeps the account.

## How to decide

**With a reaction** on the card:

| Reaction | Decision |
|---|---|
| ✅ or 👍 | Ban |
| ❌ or 👎 | Not spam |

**With a reply** to the card: `ban`, `kick`, `طرد` or `حظر` (all mean ban); `ok`, `not spam` or
`ليس سبام`; `delete only` (delete, no ban); or `clear` for a hacked account.

**With a command**, anywhere:
```
.review K7Q2 ban
```
```
.review K7Q2 ok
```
```
.review K7Q2 delete only
```

Rules:

- Only current admins of the protected group count.
- **The first valid decision wins.** Later voters get a 👌 and *Already handled by <name>*.
- The card is edited to show the outcome (`Handled by <name> · banned`) within 20 minutes. After
  that, the bot replies with a follow-up.
- *Not spam* trusts the sender again, forgets the pattern, and deletes the saved message text at once.

## If nobody decides

After a time, a fallback applies. The default is 6 hours and *keep deleted, no ban*. In a group
that asks before acting, it's 15 minutes and *delete, no ban*.

| Fallback | Meaning |
|---|---|
| `keep` | Keep it deleted, ban no one. |
| `delete` | Delete it, ban no one. |
| `ban` | Ban. Refused in groups that ask the admins. |
| `dismiss` | Treat it as not spam and restore trust. |

Change it with `.review timeout 6h keep` (or `delete`, `ban`, `dismiss`). A timeout **never** bans
in a group that asks the admins, nor an established member, nor an admin, nor a possibly hacked
account.

## What the bot keeps

Every deletion keeps a redacted snapshot of the message (text and thumbnail) for **30 days**, so
you can review it. See [Privacy](Privacy).

> **If something goes wrong**
> - *No review #K7Q2*: the code is wrong or the case belongs to another group. Send `.use` to pick
>   the group, then `.pending`.
> - Your reaction did nothing: only admins of the protected group count, and someone may already
>   have decided.
> - Cases don't reach the review group: see [Set up a review group](Set-Up-a-Review-Group).
