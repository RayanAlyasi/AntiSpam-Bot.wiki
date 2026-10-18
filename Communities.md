A WhatsApp community is a set of linked groups. The bot knows which community each group belongs to,
and lets you change all your groups in a community with one command.

## What you'll need

- The bot linked and added to the community's groups, as an admin of each one you want protected. The
  bot never joins groups on its own.
- Admin rights in those groups.
- A chat with the bot (send it `start` once).

## Steps

1. **List your groups.** In your DM with the bot:
   ```
   .groups
   ```
   Communities are numbered, with your groups indented under them, then groups that aren't in a
   community:
   ```
   1. *Riyadh Market* (community, 2 groups)
      2. Cars
      3. Phones
   4. Shop
   ```
2. **Pick the community** by number, name or part of the name:
   ```
   .use 1
   ```
   The bot remembers it for an hour.
3. **Change settings once for all groups.** These commands now apply to every group in the
   community that you admin: `.mode`, `.preset`, `.askadmins`, `.block`, `.blocknew`,
   `.allow <type>`, `.set` and `.blacklist add` / `remove`. For example:
   ```
   .mode shadow
   ```
4. **Read the reply.** You get one message: how many groups changed, which didn't and why, and which
   groups of the community the bot can't protect because it isn't in them or isn't an admin there.
   Add the bot to those yourself.
5. **Check each group:**
   ```
   .status
   ```
   On a community, it gives one line per group.

## What to know

- Each group keeps its own settings, history and admin check. A group where you aren't an admin is
  never changed.
- Other commands (like `.pending` or `.spam`) work on one group at a time and ask you to pick one
  with `.use`.
- What you set on a community is also saved as the community's **defaults**. When the bot is added
  to, or made admin in, a new group of that community, and the group has no settings yet, it starts
  with those defaults instead of the usual ones. Groups that already have settings keep them.
  Blacklisted numbers aren't copied.
- The community's announcement group isn't listed: only admins post there, so there's nothing to
  protect.

> **If something goes wrong**
> - Your community isn't in `.groups`: the bot must be in at least one of its groups. Add it, make it
>   an admin, and send `.groups` again.
> - A group is listed as "not protected": the bot isn't in it, or isn't an admin there.
> - A group didn't change: you aren't an admin of it.
