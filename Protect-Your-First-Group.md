Add the bot to a group in **shadow mode**, check what it would have done for about a week, then
let it act. This is the last part of [Getting started](Getting-Started).

## What you'll need

- The bot installed and linked ([Docker Compose](Install-with-Docker-Compose) or
  [Coolify](Install-on-Coolify)).
- Admin rights in the group you want to protect.
- Optional: a second, small group with only the admins, to receive review cases.

## Part 1: start watching (10 minutes)

1. **Message the bot first.** From your own WhatsApp, send the bot's number:
   ```
   start
   ```
   It replies with three setup steps. The bot only sends DMs to people who have messaged it,
   so this opens your chat with it.

2. **Add the bot to the group, but don't make it admin yet.** Without admin rights it can't
   delete or remove anything, so nothing can go wrong before you choose shadow mode.

3. **Switch the group to shadow mode.** In your DM with the bot, send these one at a time
   (`.groups` numbers your groups; use that number, or part of the group's name):
   ```
   .groups
   ```
   ```
   .use 1
   ```
   ```
   .mode shadow
   ```
   Do this in the DM, not in the group: the bot isn't an admin yet, so it couldn't delete a
   command sent there.

4. **Choose where uncertain cases go.** Either send `.pending` in the DM from time to time, or
   [set up a review group](Set-Up-a-Review-Group): send `.reviewgroup here` in a separate
   admins-only group. Never use the protected group itself.

5. **Make the bot an admin** of the protected group. It confirms by DM that protection is on.

6. **Check the setup.** In the DM:
   ```
   .status
   ```
   It should show `mode: shadow`.

## Part 2: check what it would have done (about a week)

7. **Let normal traffic run.** About a week is a good test.

8. **List what it would have done.** On the server, run:
   ```bash
   docker compose exec bot /antispam replay -shadow -since 7d
   ```
   (On Coolify use `docker exec <bot container> …`, see
   [Running a command on Coolify](Install-on-Coolify#running-a-command-on-coolify).)

   Each line shows the time, the group, what it would have done (`would=delete+ban`) and why
   (`why=corpus.near_duplicate`). The last line totals it, for example "would have deleted 6
   messages, banned 2 people and asked admins 3 times". Message text isn't stored, so find the
   message in the group by its time.

9. **Fix anything wrong** before you switch on:
   - Reply `.ok` to a message that was wrongly flagged. The bot trusts the sender again and
     forgets that pattern.
   - Allow a type of message again, for example `.allow stickers`.
   - Pick a gentler preset: `.preset relaxed` or `.preset ask`. See
     [Change group settings](Change-Group-Settings).

## Part 3: switch on

10. **Turn on enforcement.** In the DM (after `.use`), send:
    ```
    .mode enforce
    ```
    A new group starts by **asking the admins before acting**: a flagged message stays up, you
    get a case to decide, and after 15 minutes with no decision it's deleted without a ban.

11. **Optional: let it act faster.** Once you trust its decisions, send one of these:
    ```
    .askadmins delete
    ```
    deletes spam at once and asks only about bans, or
    ```
    .askadmins off
    ```
    lets it act on its own, following the preset. See
    [Change group settings](Change-Group-Settings).

You can go back any time: `.mode shadow` to only watch, `.mode pause` to stop everything in that
group.

> **If something goes wrong**
> - The bot doesn't answer your DM: check that the number is linked (`/readyz`, see
>   [Health and metrics](Health-and-Metrics)) and that you're in `OPERATOR_PHONES` or are an
>   admin of a group the bot is in.
> - "I'm in … but I'm not an admin there": make the bot an admin of that group.
> - `.use` doesn't find the group: send `.groups` and use the number it shows.
> - More: [Troubleshooting](Troubleshooting).
