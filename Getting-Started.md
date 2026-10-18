This tutorial takes you from nothing to one protected group. It takes about 30 minutes, plus a
week of testing in shadow mode before the bot acts on its own.

## What you'll need

- **A dedicated phone number** with WhatsApp: a real SIM that has been active for a while, not
  your personal number. The bot's number can be banned by WhatsApp. See
  [Staying safe on WhatsApp](Staying-Safe-on-WhatsApp).
- **The phone itself**, to link the bot (like WhatsApp Web).
- **A small Linux server** with Docker and Docker Compose 2.24 or later. 1 vCPU and 1 GB RAM at
  minimum, 2 vCPU recommended. Both ARM64 and AMD64 work.
- **Your own WhatsApp number**, to give yourself the operator role.

## The steps

1. **Install the bot.** Pick one:
   - [Install with Docker Compose](Install-with-Docker-Compose) on any server, or
   - [Install on Coolify](Install-on-Coolify) if you use Coolify.
2. **Link the bot's number.** Both install pages include this step. The details are in
   [Pair a number](Pair-a-Number).
3. **[Protect your first group](Protect-Your-First-Group):** add the bot in shadow mode, check
   what it would do, then let it act.

## How it fits together

- The bot is one container, plus a PostgreSQL container that holds everything, including the
  WhatsApp login. Back it up: see [Back up and restore](Back-Up-and-Restore).
- You run the bot from WhatsApp itself, with a few commands on the server.
- The bot only reads groups where it has been added, and it only acts in groups where it's an
  admin.
