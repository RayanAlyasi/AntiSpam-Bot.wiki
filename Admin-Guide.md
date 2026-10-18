For group admins. You don't need to know how the server works: you talk to the bot in WhatsApp.

## The idea

- The bot **never posts in your group**. No welcome, no warnings, no replies.
- It deletes known spam and removes spammers by itself, within the rules of your group's
  [preset](Group-Settings#presets).
- When it isn't sure, or when a ban needs a person, it opens a **case** with a short code like
  `#K7Q2`. You decide it.
- It never acts on group admins, or on itself.

## Where you can talk to the bot

| Where | Which group the command is about |
|---|---|
| **In the protected group** | That group. The bot deletes your command message and answers by DM. |
| **In a DM with the bot** | Your only group, or the one you picked with `.use`. |
| **In the review group** | The group named in the case you reply to, or the only group it serves. |

Only current admins of the group are obeyed. Everyone else is ignored.

The bot only sends DMs to people who have messaged it first. Send it `start` once.

## First steps for a new admin

1. Send the bot `start` in a DM.
2. Send `.help` to see the commands.
3. Send `.groups`, then `.use 1` (or the number you want) if you admin several groups.
4. Send `.status` to see how the group is set up.

## What to read next

| I want to… | Read |
|---|---|
| See every command | [Commands](Commands) |
| Decide a case | [Review cases](Review-Cases) |
| Get cases in a group, not in a DM | [Set up a review group](Set-Up-a-Review-Group) |
| Make the bot stricter or gentler | [Change group settings](Change-Group-Settings) |
| Ban a known spammer's number | [Use the blacklist](Use-the-Blacklist) |
| Understand why a message was deleted | [How detection works](How-Detection-Works) |

## Arabic

The bot also understands Arabic commands and then replies in Arabic. See
[Commands](Commands#arabic-commands).
