Update the bot to a newer release. Keep it updated: when WhatsApp changes its protocol, only a
newer release keeps connecting.

## What you'll need

- SSH access (or the Coolify page).
- A fresh backup: [Back up and restore](Back-Up-and-Restore).
- 10 minutes to read the release notes.

## Which image to run

The image is `ghcr.io/rayanalyasi/antispam-bot`.

| Tag | Meaning |
|---|---|
| `0.1.3` | One exact release. It never changes. |
| `0.1` | The newest stable patch of that minor. **Recommended.** |
| `latest` | The newest stable release of any minor. **Don't use it:** it can jump to a version that breaks your setup. |
| `edge` | Built from every push to the development branch. For testing only. |

The compose files use `:0.1`, so a pull brings in safe fixes.

## Steps

1. **Read the release notes** on the
   [Releases page](https://github.com/RayanAlyasi/AntiSpam-Bot/releases). A *minor* upgrade (for
   example 0.1 → 0.2) can change settings. Look for "BREAKING CHANGES" and follow the steps given.
2. **Back up the database.**
   ```bash
   docker compose exec -T postgres pg_dump -U antispam antispam | gzip > antispam-$(date +%F).sql.gz
   ```
3. **Pull the new image.**
   ```bash
   docker compose pull
   ```
4. **Restart.**
   ```bash
   docker compose up -d
   ```
5. **Check it.**
   ```bash
   docker compose ps
   ```
   ```bash
   curl -s http://127.0.0.1:8080/readyz
   ```
   You want `healthy` and `"bots_connected":1`.

**On Coolify:** do step 2 over SSH, then click **Redeploy** (change the image tag in the compose
file first if you moved to a new minor).

A short restart is fine: messages sent while the bot is down are delivered when it reconnects.

## Rolling back

- Within the same minor (0.1.4 → 0.1.3), switch the image tag back. This keeps working.
- Across a minor, restore the backup you made in step 2: [Back up and restore](Back-Up-and-Restore).
  The bot refuses to start on a database from a newer release, so a mistaken downgrade fails
  safely and doesn't corrupt anything.

Migrations run on start and only go forward. You can skip releases within a major version (for
example 0.1.2 → 0.3.0), because migrations run in order.

> **If something goes wrong**
> - The bot exits with a message about the database being at a newer migration: you started an
>   older release on a newer database. Start the newer release again, or restore a backup.
> - It starts but doesn't connect: see [Troubleshooting](Troubleshooting).
