Move the bot, with its WhatsApp login, settings and blacklist, to another server without pairing
again.

## What you'll need

- SSH access to the old and the new server.
- The `HASH_KEY` from the old server. **The new server must use the same one.**
- Docker and Docker Compose 2.24 or later on the new server.
- A few minutes of downtime.

> Never run the bot on two servers at once with the same database or the same number. WhatsApp
> sees two logins and can replace or log out the session.

## Steps

1. **Stop the old bot.**
   ```bash
   docker compose stop bot
   ```
2. **Dump the database on the old server.**
   ```bash
   docker compose exec -T postgres pg_dump -U antispam antispam | gzip > antispam-move.sql.gz
   ```
3. **Copy the dump to the new server** (for example with `scp`).
4. **Install the bot on the new server** as in [Install with Docker Compose](Install-with-Docker-Compose)
   or [Install on Coolify](Install-on-Coolify), up to the step where you start it, but:
   - set `HASH_KEY` to the **old** value (on Coolify, edit `SERVICE_PASSWORD_64_HASHKEY`),
   - skip the pairing step.
5. **Start only the database.** With Docker Compose:
   ```bash
   docker compose up -d postgres
   ```
6. **Load the dump.**
   ```bash
   gunzip -c antispam-move.sql.gz | docker compose exec -T postgres psql -U antispam -d antispam -v ON_ERROR_STOP=1 -q
   ```
7. **Start the bot.**
   ```bash
   docker compose up -d
   ```
8. **Check it.**
   ```bash
   curl -s http://127.0.0.1:8080/readyz
   ```
   You want `"bots_connected":1`. Then send `.status` in a DM with the bot.
9. **Leave the old server stopped** for a few days, then delete it.

> **If something goes wrong**
> - `bots_connected` stays 0 after a minute: read the bot's logs. If WhatsApp logged the number
>   out, pair again: [Pair a number](Pair-a-Number).
> - Blacklisted numbers don't match: the `HASH_KEY` differs. Set the old one and restart.
> - The password in the compose file is different from the one in the dump: that's fine. The
>   database user's password comes from the new `POSTGRES_PASSWORD`, set when the new database was
>   created.
