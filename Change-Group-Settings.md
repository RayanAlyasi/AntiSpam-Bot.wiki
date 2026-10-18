Change how the bot behaves in one group: its **mode**, its **preset** and when it **asks the
admins**. Each group has its own settings.

## What you'll need

- Admin rights in the group.
- A chat with the bot (send it `start` once).

## Steps

1. **Pick the group.** In your DM with the bot, send `.groups` to see your groups numbered,
   then pick one by its number or by part of its name:
   ```
   .use 2
   ```
   The bot remembers your choice for an hour. If you admin only one group, skip this. You can also
   send the commands inside the group itself: the bot deletes the command and replies by DM.

2. **Change what you need** (details below):
   ```
   .mode shadow
   ```
   ```
   .preset strict
   ```
   ```
   .askadmins delete
   ```

3. **Check the result.**
   ```
   .status
   ```

## Mode: is the bot acting?

| Command | What happens |
|---|---|
| `.mode enforce` | The bot acts: deletes, bans and asks admins. This is the default. |
| `.mode shadow` | The bot only records what it would have done. Nothing is deleted or banned. |
| `.mode pause` | The bot does nothing in this group. |

## Preset: how strict is it?

| Command | Bans | Good for |
|---|---|---|
| `.preset relaxed` | Never automatic. Mostly deletes only. | Big, trusted communities |
| `.preset standard` | A new member posting known spam is banned. Everything else goes to the admins. This is the default. | Most groups |
| `.preset strict` | Like standard, for every message type except view-once. Deletes a little sooner. | Buy/sell and announcement groups |
| `.preset ask` | Never automatic. Every ban waits for an admin. | Groups that want a person behind every ban |

Changing the preset resets the auto-ban table (see [Group settings](Group-Settings)) and keeps
your other changes.

## Ask admins: when does it check with you?

| Command | What happens |
|---|---|
| `.askadmins before` | The message stays up and the admins are asked to delete and ban. If nobody decides within 15 minutes, the message is deleted without a ban. **New groups start here.** |
| `.askadmins delete` | Spam is deleted at once. Bans wait for an admin. |
| `.askadmins off` | The bot acts on its own, following the preset. |

Changing the preset doesn't turn asking off. `.preset ask` switches it to `delete`, and only
`.askadmins off` stops it. The reply to `.preset` tells you what the bot does before acting.

## Any other setting

```
.settings
```
```
.get review.timeout
```
```
.set review.timeout 12h
```
Every key is listed in [Group settings](Group-Settings). The bot checks every value and tells you
if one isn't valid. Every change is written to the audit log.

> **If something goes wrong**
> - *Which group?*: send `.use <name>` first.
> - *There's no setting called …*: check the key name in [Group settings](Group-Settings).
> - *A timeout can't ban in ask-admins mode*: choose `keep`, `delete` or `dismiss` instead.
