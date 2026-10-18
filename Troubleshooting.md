Find your problem, try the fix. If it isn't here, check the bot's logs first:

```bash
docker compose logs --tail 100 bot
```
(On Coolify: the bot service's **Logs** tab, or `docker logs --tail 100 <bot container>` over SSH.)

## The bot won't start

Run `docker compose logs bot` and read the last line with `"level":"error"`. It names what's wrong.

| Message | Fix |
|---|---|
| `set POSTGRES_PASSWORD in .env` or `set HASH_KEY in .env` | That line in `.env` is empty. Fill it in. |
| `…: unknown key` | A typo in `config.yaml`. Fix the key named. |
| A setting named, "out of range" or "required" | Fix that variable or key: [Environment variables](Environment-Variables), [Config file](Config-File). |
| The database is at a newer migration | You started an older release on a newer database. Run the newer release, or [restore a backup](Back-Up-and-Restore). |

To test settings without starting the bot:
```bash
docker compose run --rm bot -check-config
```

## Port 8080 clashes on Coolify

Symptom: the deploy fails with *port is already allocated*. Another app on the server uses 8080.

1. Use the **Coolify** compose file, `deploy/coolify/docker-compose.yml`. It publishes no host port,
   because the health check runs inside the container.
2. Remove any `ports:` section you added.
3. Redeploy.

With the plain Docker Compose file, change the left number in `"127.0.0.1:8080:8080"`, for example to
`"127.0.0.1:8081:8080"`.

## `/readyz` returns 503

```bash
curl -s http://127.0.0.1:8080/readyz
```

| Body | Meaning | Fix |
|---|---|---|
| `"database":"ok","bots_connected":0` | No number is connected. **Normal before pairing.** | [Pair a number](Pair-a-Number). If you already paired, wait 10 seconds, then read the logs. |
| `"database":"unreachable"` | The bot can't reach Postgres. | Check the Postgres container is healthy: `docker compose ps`. |

`/healthz` can be `200` and the container `healthy` while `/readyz` is `503`. That only means the
bot is running, not that it's connected.

## The pairing code expired, or never appeared

- A code lasts about two minutes. When it expires unused, the bot logs a new one after a pause that
  grows from 30 seconds to 10 minutes.
- After **10** unused codes the bot stops asking. **Redeploy** (Coolify) or run
  `docker compose up -d --force-recreate bot` to start again.
- No `pairing code` line at all: `PAIR_PHONE` isn't set, or you only restarted. New variables need a
  **Redeploy**, or `docker compose up -d`.
- Enter the code on the bot's phone under **Linked devices** → **Link a device** → **Link with phone
  number**. Type it quickly.
- Prefer a QR code? [Pair a number](Pair-a-Number#option-a-qr-code-you-have-a-terminal).

## `HASH_KEY` lost or changed

Symptom: blacklisted numbers and numbers in confirmed spam stop matching. The bot starts fine.

1. Find the old key: your password manager, an old `.env`, or on Coolify the previous value of
   `SERVICE_PASSWORD_64_HASHKEY`.
2. Set it back and restart.
3. If the old key is gone for good, the old hashes can't be matched. Set a new `HASH_KEY`, then
   re-add your blacklisted numbers with `.blacklist add`.

Prevention: save `HASH_KEY` in a password manager on day one.

## The bot isn't an admin

Symptoms: you got *I'm in <group> but I'm not an admin there*, or nothing gets deleted, or
shadow-mode reports say `would=delete` but real spam stays.

1. Open the group's info in WhatsApp.
2. Make the bot's number an admin.
3. Send `.status` in your DM to check the group.

If the bot **loses** admin later, its pending delete and ban actions in that group fail without being
sent. Make it an admin again. The operator also gets an alert.

## The bot doesn't answer my commands

1. Send it `start` first. It only replies to people who have messaged it.
2. You must be an admin of the group (or an operator for instance-wide commands). Anyone else is
   ignored without a reply.
3. In a DM with several groups, pick one: `.groups` then `.use 1`.
4. Check the number is connected (`/readyz`, [Health and metrics](Health-and-Metrics)).
5. A typed command isn't available in v0.1? The bot says *… isn't available in this version*.
   See [Commands](Commands#not-in-v01).

## Spam wasn't deleted

- **Shadow or paused mode?** `.status` shows `mode`. Switch with `.mode enforce`.
- **Is the bot an admin?** See above.
- **Is the sender an admin or allow-listed?** The bot never acts on them.
- **Did it ask instead?** In a group that asks first, the message stays up until an admin decides.
  Send `.pending`.
- **Is it uncertain spam?** Uncertain messages go to the admins and stay visible. Reply `.spam` to
  teach the bot.

## A good message was deleted

Reply `.ok` to the message (or react ❌ on its case). The bot trusts the sender again and forgets the
pattern. If it keeps happening, use a gentler preset (`.preset relaxed`) or `.mode shadow` while you
look at it.

## Cases don't reach my review group

See [Set up a review group](Set-Up-a-Review-Group).

## The number was logged out or banned

See [Staying safe on WhatsApp](Staying-Safe-on-WhatsApp#if-whatsapp-restricts-or-bans-the-number).

## Still stuck?

Search or open an [issue](https://github.com/RayanAlyasi/AntiSpam-Bot/issues). Include the bot's
version and the relevant log lines. Logs never contain message text or full phone numbers, but
look them over before posting. **Never post `.env`, `HASH_KEY` or an API key.**
