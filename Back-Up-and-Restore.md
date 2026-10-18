Everything the bot knows lives in its PostgreSQL database, **including the WhatsApp login**. If
you lose it you must pair again and lose all settings. Back it up every night, and keep a copy off
the server.

## What you'll need

- SSH access to the server.
- A place to copy backups to, such as another machine or a cloud drive.
- Your `HASH_KEY` saved in a password manager. A database backup is useless for blacklisted
  numbers without it.

## Back up by hand

1. **Dump the database.** With Docker Compose, from the folder that holds `docker-compose.yml`:
   ```bash
   docker compose exec -T postgres pg_dump -U antispam antispam | gzip > antispam-$(date +%F).sql.gz
   ```
2. **Check the file** isn't empty:
   ```bash
   ls -la antispam-*.sql.gz
   ```
3. **Copy it off the server.**

## Back up every night (cron)

On Coolify, scheduled backups cover standalone databases but may not cover a Docker Compose
application's database, so don't rely on them. Check, and add this job if in doubt.

1. SSH into the server and make a folder:
   ```bash
   mkdir -p /root/backups
   ```
2. Find the Postgres container's name:
   ```bash
   docker ps --format '{{.Names}}' | grep postgres
   ```
3. Open the crontab:
   ```bash
   crontab -e
   ```
4. Add this line, with your container name:
   ```
   0 3 * * * docker exec <postgres container> pg_dump -U antispam antispam | gzip > /root/backups/antispam-$(date +\%F).sql.gz
   ```
   The `\%` is needed: a bare `%` means something else in a crontab.
5. Next morning, check that a file appeared in `/root/backups` and isn't empty. Then copy the
   folder off the server too (for example with `rsync`).

## Restore

This replaces the whole database with the backup. Restoring over a running bot is unsafe, so stop
it first.

1. **Stop the bot** (keep Postgres running):
   ```bash
   docker compose stop bot
   ```
2. **Make an empty database.**
   ```bash
   docker compose exec postgres psql -U antispam -d postgres -c "DROP DATABASE antispam" -c "CREATE DATABASE antispam OWNER antispam"
   ```
3. **Load the backup.**
   ```bash
   gunzip -c antispam-2026-10-18.sql.gz | docker compose exec -T postgres psql -U antispam -d antispam -v ON_ERROR_STOP=1 -q
   ```
   Use your file's name.
4. **Start the bot.**
   ```bash
   docker compose start bot
   ```
5. **Check it's connected.**
   ```bash
   curl -s http://127.0.0.1:8080/readyz
   ```

On Coolify, replace `docker compose exec …` with `docker exec …` and your container names, and stop
and start the bot from the Coolify page.

The bot refuses to start on a database made by a **newer** release. If you restore an old backup,
run the release it came from, or a newer one: migrations only go forward.

> **If something goes wrong**
> - `database "antispam" is being accessed by other users`: the bot is still running. Stop it
>   first (step 1).
> - The restore ran but `bots_connected` is 0: wait 10 seconds and check again. If it stays 0,
>   see [Troubleshooting](Troubleshooting).
> - Blacklisted numbers don't match after a restore: you're using a different `HASH_KEY` than the
>   one the backup was made with. See [Troubleshooting](Troubleshooting#hash_key-lost-or-changed).
