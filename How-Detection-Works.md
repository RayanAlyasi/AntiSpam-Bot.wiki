The bot sorts every message into one of three groups by **how sure it is**. Being sure is what
allows it to act alone. Being unsure sends the question to a person.

## The three bands

| Band | What puts a message here | What happens |
|---|---|---|
| **Certain** | An exact or near-exact copy of spam an admin confirmed. A blocklisted link, domain, phone number, channel or invite. A number on the [blacklist](Use-the-Blacklist). A broken [content rule](Group-Settings#content-rules-content). | The bot **acts at once**. Spam follows the group's [auto-ban table](Group-Settings#the-auto-ban-table). A broken rule is deleted silently with no ban. |
| **Uncertain** | Looks suspicious, but isn't certain: a message close to known spam but not close enough, odd wording, unknown links, a brand-new member posting links. | If the **AI check** is on, it looks at the message ([details](The-AI-Check)). Otherwise it goes to the admins. |
| **Still unsure** | The AI says "unsure", or isn't confident, or isn't configured, or ran out of budget, or failed. | **The admins decide.** The message stays visible by default. |

Clean messages, which are nearly all of them, are never looked at beyond the quick checks, and
never reach the AI.

## Why "certain" is strict

The bot keeps **no collection of normal messages**, so it can't measure how often a loose rule
would hit innocent people. So "certain" is deliberately tight, and anything looser goes to the AI
or to you. Only operators can loosen it.

## What the bot checks

1. **Your rules first.** Blocked message types, allow-lists, blocked domains and the blacklist.
2. **Known spam.** Exact copies, and near-copies of confirmed spam, even with small changes.
3. **Cheap signals.** Cleaned-up text (the bot undoes tricks such as look-alike letters, hidden
   characters and spaced-out words), links, how new the sender is, repeated posting.
4. **The AI**, only for the uncertain band, only if you turned it on.

Signals add up to a score from 0 to 1. Three lines matter: **review** (0.60, suspicious),
**delete** (0.85) and **ban** (0.95). Reaching them also needs the right kind of evidence: a high
score from weak signals doesn't delete or ban.

## What can ban, and what can't

- **Only certain evidence auto-bans**, and only in groups and for senders the table allows.
- **Heuristics alone never delete or ban.** They only send a message to the AI or the admins.
- **An AI-only spam verdict never bans.** At most it deletes the message. A ban always goes to an
  admin.
- **Established members, admins and possibly hacked accounts are never banned automatically.**
- **Groups that ask the admins** never ban without one.

## How the bot learns

It learns only from what admins confirm:

- `.spam` or a ✅ on a case: the message becomes a known-spam pattern, so repeats are caught at
  once, even with small changes.
- `.ok` or a ❌: the pattern is forgotten, the sender is trusted again, and the message text is
  deleted.

There is no training on normal chat.

## Shadow mode

In [shadow mode](Group-Settings#modes) every step runs and every would-be action is recorded, but
nothing is done. It's how you check the bot on your own group's traffic before you let it act.

## Where to go next

- [The AI check and its limits](The-AI-Check)
- [Privacy](Privacy): what is stored
- [Review cases](Review-Cases): what you decide
