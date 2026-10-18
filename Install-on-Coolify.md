Run the bot on [Coolify](https://coolify.io) with the ready-made compose file. Coolify generates
the secrets for you, and you link the number from the Logs tab.

## What you'll need

- A Coolify server (ARM64 or AMD64).
- SSH access to that server, for backups and the occasional command.
- The bot's phone in your hand, for step 6.

## Steps

1. **Create the resource.** In Coolify, open your project and click **+ New** → **Docker Compose
   Empty**. Paste the contents of
   [`deploy/coolify/docker-compose.yml`](https://github.com/RayanAlyasi/AntiSpam-Bot/blob/main/deploy/coolify/docker-compose.yml)
   and save.
   (You can also create a Git-based resource and point it at that file.)

   Use this file, not the `docker-compose.yml` at the top of the repository. This one publishes
   no host port, because 8080 is often taken by another app on a Coolify server.

2. **Set your operator number.** Open **Environment Variables** and set:
   ```
   OPERATOR_PHONES=+<your own number, e.g. +966501234567>
   ```

3. **Deploy.** Click **Deploy**. On the first deploy Coolify generates two secrets, which you'll
   see under Environment Variables:
   - `SERVICE_PASSWORD_POSTGRES`: the database password.
   - `SERVICE_PASSWORD_64_HASHKEY`: the bot's `HASH_KEY`.

   Coolify keeps both across deploys.

4. **Back up `HASH_KEY`.** Copy the value of `SERVICE_PASSWORD_64_HASHKEY` into your password
   manager. If it's lost or changes, blacklisted numbers stop matching.

5. **Start pairing.** Under Environment Variables, set the bot's own number:
   ```
   PAIR_PHONE=+<the bot's number>
   ```
   Then click **Redeploy**.

6. **Enter the code.** Open the bot service's **Logs** tab and find the line that starts with
   `pairing code`, for example `pairing code ABCD-EFGH`. On the bot's phone, open WhatsApp →
   **Settings** → **Linked devices** → **Link a device** → **Link with phone number**,
   and type the code.

   A code lasts about two minutes. If it expires, wait: a new one appears in the logs.

7. **Clear `PAIR_PHONE`.** Once the logs say `paired by PAIR_PHONE`, delete the `PAIR_PHONE` value and click
   **Redeploy**. (It does nothing once a number is linked, but it shouldn't stay set.)

8. **Set up backups.** Coolify may not back up the database of a Docker Compose app. Set up the
   nightly backup in [Back up and restore](Back-Up-and-Restore) now.

**Next:** [Protect your first group](Protect-Your-First-Group).

## Running a command on Coolify

The bot's image has no shell, so Coolify's **Terminal** tab can't run commands in it. Use SSH
and `docker exec` instead:

1. SSH into the server.
2. Find the bot's container name:
   ```bash
   docker ps --format '{{.Names}}' | grep bot
   ```
3. Run the command, for example the shadow-mode report:
   ```bash
   docker exec <bot container> /antispam replay -shadow -since 7d
   ```

> **If something goes wrong**
> - No `pairing code` line: check that `PAIR_PHONE` is set and that you clicked **Redeploy**. A
>   plain restart doesn't pick up new variables.
> - The codes stopped coming: after 10 unused codes the bot stops asking. Redeploy to start again.
> - "Port is already allocated": you pasted the root `docker-compose.yml`. Use
>   `deploy/coolify/docker-compose.yml`.
> - More: [Troubleshooting](Troubleshooting).
