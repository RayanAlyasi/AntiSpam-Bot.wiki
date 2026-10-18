> **This is an unofficial WhatsApp client.** It isn't made by, or endorsed by, WhatsApp or Meta, and
> using an unofficial client is against WhatsApp's terms. **The bot's number can be banned.** The
> bot is built to lower that risk, not to remove it.

## What you can do

1. **Use a dedicated number.** A real SIM that has been active for a while, never your personal
   number. Expect that you might lose it.
2. **Keep a spare** number ready.
3. **Give the account a neutral name and picture**, such as "Group Assistant".
4. **Don't message strangers** or use the number for anything else.
5. **Start in shadow mode.** See [Protect your first group](Protect-Your-First-Group).
6. **Don't raise the pacing limits.** See below.
7. **Keep the bot updated.** WhatsApp changes its protocol, and only newer releases keep up.

## How the bot protects the number

Everything the bot makes WhatsApp do (a delete, a removal, a message to you) goes through **one
slow queue** per number. The queue controls how fast things reach WhatsApp.

| Setting | Default |
|---|---|
| Writes per minute, sustained | 20 |
| Burst at the start of a wave | 10 |
| Pause after each write | 1 s plus up to 1.5 s random |
| Writes per minute for any one group | 10 |
| People removed in one call | at most 8 |

- **It's silent.** The bot posts nothing in protected groups, which is both safer and quieter.
- **Urgent first.** Raid response and high-confidence scams go first, then spam deletions, then
  bans, then messages to admins. Within a level, groups take turns, so one raided group can't
  starve the rest.
- **It only slows down.** On a warning sign (a rate-limit error, unusual errors, slow answers) the
  rate drops to a quarter, never below 2 writes a minute. It recovers by one write a minute for
  every 15 calm minutes, and never goes above the ceiling by itself.
- **A circuit breaker.** On a temporary ban, a logout, a replaced session or three warning signs
  in ten minutes, almost everything pauses. Detection continues and work waits. The operator is
  alerted and has to close the breaker by hand.
- **No repeats.** An action is never done twice, and the bot doesn't send the same text twice in a
  row to different chats.
- **Work that no longer matters is dropped**, such as a delete older than about 48 hours.
- **A daily alert.** If the bot passes 7,500 writes in a day, the operator is told. It's a warning,
  not a limit.
- **The queue survives restarts.** The slowed rate, an open breaker and the queue itself are saved,
  so a restart never puts the bot back at full speed.

## Raising the limits

`pacing.ceiling_per_min` and `pacing.burst` can be raised in the [config file](Config-File), and the
bot logs a warning if you do. It raises the chance of a ban. Only do it with measurements from your
own number, in small steps.

## If WhatsApp restricts or bans the number

1. The bot stops writing, keeps reading, and alerts the operator (if alerts are set up).
2. Don't restart over and over. Look at the logs and at `/metrics` (`wa_temp_ban_total`, `wa_account_problems_total`) to see whether it was a temporary ban, a logout or a replaced session.
3. For a temporary ban, wait for it to end. Then the operator closes the breaker by hand, once the
   cause is gone (the steps are in the repository's
   [action queue notes](https://github.com/RayanAlyasi/AntiSpam-Bot/blob/main/docs/action-queue.md#circuit-breaker-and-kill-switch)).
   For a permanent ban, use your spare number and [pair it](Pair-a-Number). Your settings and
   blacklist stay in the database.
