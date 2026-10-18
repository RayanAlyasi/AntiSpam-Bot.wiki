Link the bot's WhatsApp number to your server, the same way you'd link WhatsApp Web. There are
three ways to do it. Pick the one that fits.

## What you'll need

- The bot running ([Docker Compose](Install-with-Docker-Compose) or [Coolify](Install-on-Coolify)).
- The bot's phone, with WhatsApp set up on that number.
- A neutral name and picture on that WhatsApp account, for example "Group Assistant".

## Option A: QR code (you have a terminal)

1. On the server, run:
   ```bash
   docker compose exec bot /antispam pair
   ```
2. On the bot's phone, open WhatsApp → **Settings** → **Linked devices** → **Link a device**.
3. Scan the QR code in your terminal.
4. Wait for the line that starts with `paired`.

## Option B: code in the terminal (headless server)

1. On the server, run:
   ```bash
   docker compose exec bot /antispam pair -phone +<the bot's number>
   ```
2. It prints an 8-character code.
3. On the bot's phone, open WhatsApp → **Linked devices** → **Link a device** → **Link with
   phone number**, and type the code.

## Option C: code in the logs (no terminal, e.g. Coolify)

1. Set this environment variable on the bot:
   ```
   PAIR_PHONE=+<the bot's number>
   ```
2. Apply it. With Docker Compose, run the command below. On Coolify, click **Redeploy**.
   ```bash
   docker compose up -d
   ```
   A plain restart doesn't read new variables.
3. In the bot's logs, find the line that starts with `pairing code`.
4. On the bot's phone, open **Linked devices** → **Link a device** → **Link with phone number
   instead**, and type the code.
5. When the logs say `paired by PAIR_PHONE`, remove `PAIR_PHONE` and apply again.

A code lasts about two minutes. When one expires, the bot logs a new one after a wait that grows
from 30 seconds up to 10 minutes. After 10 unused codes it stops until it's restarted.

## What pairing changes

- Pairing sends no messages.
- It sets the account's "about" text to: *Group protection assistant. Removed by mistake? Message
  me 'appeal'.*
- It lets anyone add the account to groups.
- A running bot picks up the new number within 10 seconds.

> **If something goes wrong**
> - `antispam pair` refuses: if a running bot already has that number connected, it's linked
>   already. Nothing to do.
> - The code was rejected: it probably expired. Use the next one.
> - The phone shows the bot under Linked devices but `/readyz` says `bots_connected: 0`: wait 10
>   seconds and check again, then look at the bot's logs.
> - Set `PAIR_PHONE` on one bot process only. Each process asks for its own codes.
