Add the bot to one more group and turn protection on. If this is your first group, follow
[Protect your first group](Protect-Your-First-Group) instead: it adds a test week.

## What you'll need

- The bot's number linked ([Pair a number](Pair-a-Number)).
- Admin rights in the group.
- A chat with the bot that you started (send it `start` once).

## Steps

1. **Add the bot's number to the group**, like any member.
2. **Optional: choose the mode first.** In your DM with the bot, send `.groups`, then pick the
   group by its number or by part of its name:
   ```
   .use 2
   ```
   ```
   .mode shadow
   ```
   Skip this if you want the bot to start protecting straight away.
3. **Make the bot an admin** of the group. It can't delete or remove anyone until you do.
4. **Wait for the DM.** The bot sends you *Protection is on in <group>. I stay silent there.*,
   followed by how it will ask you.
5. **Check the settings.**
   ```
   .status
   ```

## How a new group starts

A new group starts by **asking the admins before acting**:

- When the bot flags a message, the message stays up and the admins get a review case asking to
  delete it and ban the sender.
- If nobody decides within 15 minutes, the bot deletes the message without banning anyone.

To have spam deleted at once instead, send `.askadmins delete`. To let the bot act on its own,
send `.askadmins off`. See [Change group settings](Change-Group-Settings). The operator can change
how new groups start with `new_groups.ask_admins` in the [config file](Config-File).

The bot never posts in the group. All its replies come by DM, or in your
[review group](Set-Up-a-Review-Group).

> **If something goes wrong**
> - You got *I'm in <group> but I'm not an admin there*: make the bot an admin.
> - No DM at all: the bot only DMs people who have messaged it. Send it `start`.
> - Invite links don't work: in v0.1 the bot can't join from a link. Add it to the group yourself.
