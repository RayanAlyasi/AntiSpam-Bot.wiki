Every command starts with a dot (`.`). They're grouped the way `.help` groups them. Send `.help`,
`.help moderation`, `.help reviews`, `.help settings` or `.help blacklist` in WhatsApp for the
bot's own short version.

**Where to send them:** in a DM with the bot (pick the group first), in the review group, or in the
protected group itself. See [Admin guide](Admin-Guide#where-you-can-talk-to-the-bot).

## Getting around

| Command | What it does |
|---|---|
| `start` | The bot's welcome and three setup steps. Send it once, so the bot may DM you. |
| `.help` | The menu. `.help moderation`, `.help reviews`, `.help settings`, `.help blacklist` give a page each, with examples. |
| `.groups` | Lists your groups, numbered. |
| `.use 2` or `.use cars` | Picks the group the next commands are about. A number picks from the `.groups` list. Part of a name works if only one group matches. An exact name wins over a number. The bot remembers it for one hour. |

## Moderation

Reply to the message (or @mention the person).

| Command | What it does |
|---|---|
| `.spam` (reply) | Deletes the message, bans the sender (even an established member) and remembers it as confirmed spam. |
| `.ok` or `.notspam` (reply) | Not spam. Trusts the sender again, forgets the pattern, and removes the snapshot of the message text. |
| `.ban spam` or `.ban other` | Bans: removes the person and blocks them from rejoining. Only `spam` feeds learning. With no reason it still bans at once as `other`, and asks; answer `spam` by DM within 10 minutes to upgrade it. |
| `.kick` | Removes the person. They can rejoin. |
| `.unban +966551234567` | Lifts a ban. The bot never adds anyone back: the person needs an invite. |

Example: reply `.ban spam` to an ad.

## Reviews

| Command | What it does |
|---|---|
| `.pending` | Lists the cases waiting for you, with their codes. |
| `.review K7Q2 ban` | Bans the sender of case #K7Q2. |
| `.review K7Q2 ok` | Case #K7Q2 isn't spam. |
| `.review K7Q2 delete only` | Deletes the message, bans no one. |
| `.reviewgroup here` | Sent in a separate admins-only group: cases for the protected group come here. Add a number or name if you admin several groups. |
| `.reviewgroup off` | Stops posting to the review group. Cases wait for `.pending`. |
| `.review timeout 6h keep` | After 6 hours with no decision, keep it deleted and ban no one. Instead of `keep`: `delete`, `ban` or `dismiss`. |

How cases look and what the reactions mean: [Review cases](Review-Cases).

## Settings

| Command | What it does |
|---|---|
| `.status` | How the group is set up, and how many cases wait for a decision. |
| `.settings` | The main settings. |
| `.mode enforce` / `shadow` / `pause` | Act / only record / do nothing. |
| `.preset relaxed` / `standard` / `strict` / `ask` | How strict the bot is. Resets the [auto-ban table](Group-Settings#the-auto-ban-table). |
| `.askadmins before` / `delete` / `off` | When the bot asks you before acting. See [Change group settings](Change-Group-Settings). |
| `.block links` | Deletes a type of message: `links`, `invites`, `channels`, `contacts`, `images`, `videos`, `stickers`, `documents`, `audio`, `polls`, `locations`, `events`, `view_once`. |
| `.blocknew links` | Deletes that type only from people who joined recently. |
| `.allow stickers` | Allows a type of message again. |
| `.autoban` | Shows the auto-ban table. |
| `.autoban links auto` | Per message type: `auto`, `ask`, `delete` or `allow`. Add `known` to ban only on certain evidence. |
| `.policy delete` / `ask` / `ban` | What happens to a message that breaks the group's rules (not spam). |
| `.silent on` / `off`, `.newsignal on` / `off`, `.ladder on` / `off` | Switch a setting on or off. |
| `.get review.timeout` | Shows one setting by name. |
| `.set review.timeout 12h` | Changes one setting. The bot checks the value. |

Every setting and its default: [Group settings](Group-Settings).

## Blacklist

| Command | What it does |
|---|---|
| `.blacklist add +966551234567 scam` | Bans the number here, now and if they come back. Several numbers work; the last word is a reason. |
| `.blacklist remove +966551234567` | Takes it off the list. |
| `.blacklist list` | The list for this group, with numbers masked. |
| `.blacklist check +966551234567` | Is it listed? Is it in the group? |

Details: [Use the blacklist](Use-the-Blacklist).

## Communities

`.groups` lists each community with its groups indented under it. `.use` can pick a whole
community, and then `.mode`, `.preset`, `.askadmins`, `.block`, `.blocknew`, `.allow <type>`, `.set`
and `.blacklist add` / `remove` change every group of it that you admin. See [Communities](Communities).

## Not in v0.1

These reply *isn't available in this version*: `.undo`, `.unallow`, `.domain`, `.word`, `.login`,
`.allow` for a member (it only takes a message type), joining a group from an invite link, and
today's counts in `.status`.

## Arabic commands

Arabic commands work too, and the reply is in Arabic:

| Arabic | Same as |
|---|---|
| `.مساعدة` | `.help` |
| `.حالة` | `.status` |
| `.حظر` | `.ban` |
| `.طرد` | `.kick` |
| `.سبام` | `.spam` |
| `.ليس_سبام` | `.notspam` |
| `.سليم` | `.ok` |
| `.مراجعة` | `.review` |
| `.معلق` | `.pending` |
| `.القائمة_السوداء` | `.blacklist` |
| `.استخدم` | `.use` |
| `.مجموعات` | `.groups` |
| `.اعدادات` | `.settings` |

Help pages: `.مساعدة الإشراف`, `.مساعدة المراجعات`, `.مساعدة الإعدادات`, `.مساعدة القائمة_السوداء`.
