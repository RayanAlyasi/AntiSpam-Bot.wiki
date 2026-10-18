Run the bot and its database on any Linux server with Docker.

## What you'll need

- A server with Docker and Docker Compose 2.24 or later, and SSH access to it.
- `git` and `openssl` on the server.
- The bot's phone in your hand, for step 6.

## Steps

1. **Download the files.**
   ```bash
   git clone https://github.com/RayanAlyasi/AntiSpam-Bot.git
   cd AntiSpam-Bot
   cp env.example .env
   ```

2. **Make two secrets.** Run each command and keep both outputs:
   ```bash
   openssl rand -hex 24
   ```
   ```bash
   openssl rand -hex 32
   ```

3. **Fill in `.env`.** Open it in an editor:
   ```bash
   nano .env
   ```
   Set these three lines:
   ```
   POSTGRES_PASSWORD=<the first secret>
   HASH_KEY=<the second secret>
   OPERATOR_PHONES=+<your own number, e.g. +966501234567>
   ```
   Everything else can stay as it is. Never commit `.env`: git already ignores it.

4. **Save `HASH_KEY` in your password manager.** The bot stores blacklisted phone numbers as
   hashes made with this key. If you lose or change it, those numbers stop matching.

5. **Start the bot.**
   ```bash
   docker compose up -d
   ```
   After a minute, check that both services say `healthy`:
   ```bash
   docker compose ps
   ```

6. **Link the bot's number.** On the server, run:
   ```bash
   docker compose exec bot /antispam pair
   ```
   A QR code appears. On the bot's phone, open WhatsApp → **Settings** → **Linked devices** →
   **Link a device**, and scan it. For other ways to pair, see [Pair a number](Pair-a-Number).

7. **Check that it's connected.**
   ```bash
   curl -s http://127.0.0.1:8080/readyz
   ```
   You should see `"bots_connected":1`. A `503` with `"bots_connected":0` means no number is
   linked yet.

**Next:** [Protect your first group](Protect-Your-First-Group).

## Good to know

- The bot's web port (8080) only listens on `127.0.0.1`, and Postgres isn't published at all.
- The image tag `:0.1` gets bug-fix releases automatically when you pull. See [Upgrade](Upgrade).
- Before the first release image is published, build the bot from source instead:
  `docker compose up -d --build`.

> **If something goes wrong**
> - `set POSTGRES_PASSWORD in .env` or `set HASH_KEY in .env`: that line in `.env` is still empty.
> - The bot restarts over and over: run `docker compose logs bot` and look at the last `error`
>   line. It names the setting that is wrong.
> - `port is already allocated`: another app uses port 8080. Change the left side of
>   `127.0.0.1:8080:8080` in `docker-compose.yml`, for example to `127.0.0.1:8081:8080`.
> - More: [Troubleshooting](Troubleshooting).
