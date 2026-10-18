The blacklist bans known spammer phone numbers in your group: now if they're a member, and again
if they ever come back.

## What you'll need

- Admin rights in the group, and the group picked with `.use` if you're in a DM.
- The spammer's number, in any common format.

## Steps

1. **Add the number.** In your DM with the bot, or in the review group:
   ```
   .blacklist add +966551234567 scam
   ```
   The last word is an optional reason. You can list several numbers at once. These formats all
   work: `+966 55 123 4567`, `0551234567`, `00966…`, Arabic digits and `wa.me/…` links.

2. **Read the reply.** It lists what was blacklisted, what was already listed, what wasn't a valid
   number, and how many were banned right now.

3. **Check the list when you need to.**
   ```
   .blacklist list
   ```
   ```
   .blacklist check +966551234567
   ```
   The list shows numbers masked except the last two digits. `check` says whether a number is
   listed here or instance-wide, and whether it's in the group now.

4. **Remove a number** if you listed it by mistake:
   ```
   .blacklist remove +966551234567
   ```
   This also lifts that number's rejoin block.

## What the blacklist does

- A listed member who is in the group when you add the number is banned quietly.
- A message from that number, or with it in text, a contact card or a `wa.me` link, counts as
  known spam and is deleted.
- If a listed person joins later, they're removed. Their join requests are rejected in groups that
  approve new members (checked every 5 minutes).
- If an admin re-adds a listed person, the list still wins. Remove the number first to let them
  back.
- The bot never acts on group admins. It tells you instead.
- Nothing happens in groups that are in shadow or paused mode.
- With `.askadmins` set to ask, the group's own entries still apply directly.

## The operator's instance-wide list

The operator (a number in `OPERATOR_PHONES`) can list a number for every group with the bot:
```
.blacklist add +966551234567 scam --instance
```
Other admins get *Only the operator can change the instance-wide blacklist*.

> **If something goes wrong**
> - *… isn't a valid phone number*: include the country code, for example `+966`.
> - A listed number wasn't banned: it may be an admin of the group, or the group is in shadow or
>   pause mode. Check `.status`.
> - Numbers stopped matching after a move: the `HASH_KEY` changed. See
>   [Troubleshooting](Troubleshooting#hash_key-lost-or-changed).
