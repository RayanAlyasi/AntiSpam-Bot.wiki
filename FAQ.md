## About the bot

**Does the bot post in my group?**
No. It never posts in a protected group. Admins talk to it by DM or in a separate review group.

**Is it official?**
No. It's an unofficial WhatsApp client, and using one is against WhatsApp's terms. The number can be
banned. Read [Staying safe on WhatsApp](Staying-Safe-on-WhatsApp).

**Can I use my own number?**
Don't. Use a dedicated number you can afford to lose.

**Does it read my private chats?**
It sees what its number receives: groups it's in, and DMs sent to it. It only acts in groups where
it's an admin. Normal messages are kept for 72 hours and then deleted: [Privacy](Privacy).

**Does it work in Arabic?**
The bot understands Arabic commands and replies in Arabic. It matches Arabic and English spam. This
wiki is in English for now.

**Is there a website or dashboard?**
Not in v0.1. You run everything from WhatsApp and a few server commands.

**How many groups can one bot protect?**
Many. WhatsApp pacing, not the server, is the limit. Add the bot to each group.

## Setting up

**What server do I need?**
Docker and Docker Compose 2.24 or later, 1 vCPU and 1 GB RAM at minimum (2 vCPU recommended). ARM64
and AMD64 both work.

**Do I need an AI?**
No. It's off by default. [Turn on the AI check](Turn-On-the-AI-Check) if you want it.

**Does the AI cost money?**
With a hosted provider, yes, per call. The bot only calls it for uncertain messages, at most 200
calls per group per day by default, with saved answers. A local model costs only your server's
power. See [The AI check](The-AI-Check).

**Can I run it without Docker?**
The supported way is the image. You can build the program from the repository, but you then run
Postgres and the settings yourself.

**Why does the Coolify setup have no port?**
So it can't clash with another app on port 8080. The health check runs inside the container.

## Using it

**Why did the bot ask me instead of deleting?**
New groups start by asking the admins first: the message stays up until an admin decides, and after
15 minutes it's deleted without a ban. Send `.askadmins delete` to delete spam at once, or
`.askadmins off` to let the bot act alone. See [Change group settings](Change-Group-Settings).

**Will it ban an admin or a long-time member?**
It never acts on admins. A long-time member's spam is deleted, but the ban goes to the admins.

**Can the AI ban someone?**
No. In v0.1 a ban never rests on an AI verdict alone.

**How do I stop it in one group?**
Send `.mode pause`. For good, remove the bot from the group.

**How do I stop it everywhere?**
Stop the bot: `docker compose stop bot`. Nothing acts while it's stopped.

**How do I teach it a new kind of spam?**
Reply `.spam` to a message. It deletes it, bans the sender, and remembers the pattern.

**How do I undo a mistake?**
Reply `.ok` to the message. The member is trusted again. `.unban <number>` lifts a ban.

**Can I add a blocked word or domain?**
Not yet: `.word` and `.domain` aren't in v0.1. Use `.block links` for a type of message, or reply
`.spam` to an example.

## Running it

**How do I update it?** [Upgrade](Upgrade).

**How do I back it up?** [Back up and restore](Back-Up-and-Restore). Everything is in Postgres.

**What if I lose `HASH_KEY`?**
Blacklisted numbers stop matching. See [Troubleshooting](Troubleshooting#hash_key-lost-or-changed).

**Where do I report a bug or ask for a feature?**
[GitHub issues](https://github.com/RayanAlyasi/AntiSpam-Bot/issues).

**Licence?**
MIT. The WhatsApp library it uses (whatsmeow) is MPL-2.0.
