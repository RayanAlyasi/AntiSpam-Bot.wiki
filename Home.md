**AntiSpam Bot** is a self-hosted, open-source bot that keeps WhatsApp groups free of spam. It runs
on your own server with its own phone number. You make it an admin of your groups, and it deletes spam
and removes spammers. It never posts anything in those groups.

## What it does

- **Asks before acting, by default.** A new group starts by asking its admins: a flagged message
  stays up until an admin decides, and after 15 minutes it's deleted without a ban. You can switch
  a group to delete certain spam at once, or to act on its own. See
  [Change group settings](Change-Group-Settings).
- **Bans with care.** In a group that acts on its own, a new member who posts known spam (or anyone
  on the blacklist) is removed and kept out. An established member is never banned automatically.
- **Asks when it isn't sure.** A message that looks suspicious but isn't certain goes to the
  admins, or to an optional AI check first.
- **Stays silent in the group.** Admins talk to the bot in a private chat (DM) or in a separate
  review group.
- **Has a test mode.** In shadow mode the bot only records what it *would* have done.

## What it doesn't do

- It doesn't welcome, warn or reply to members inside the group.
- It doesn't keep your group's normal conversation. See [Privacy](Privacy).
- It doesn't need an AI. The AI check is off unless you turn it on.
- It isn't an official WhatsApp product. See [Staying safe on WhatsApp](Staying-Safe-on-WhatsApp).

## Where to start

| You are… | Start here |
|---|---|
| **Setting up the bot** on a server | [Getting started](Getting-Started) |
| **A group admin** whose group already has the bot | [Admin guide](Admin-Guide) |
| Looking for one setting or command | [Commands](Commands), [Group settings](Group-Settings), [Environment variables](Environment-Variables) |
| Stuck | [Troubleshooting](Troubleshooting) and [FAQ](FAQ) |

> **Version.** This wiki describes v0.1. Anything marked *coming in the next release* isn't in
> v0.1 yet.

> **Language.** The wiki is in English for now. An Arabic version may follow. The bot itself
> already answers in Arabic when you use the Arabic commands.
