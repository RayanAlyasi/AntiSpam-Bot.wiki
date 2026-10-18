> **Coming in the next release.** Importing a dataset isn't in v0.1. This page says what to do
> today. When the feature ships, this page will have the steps.

A new bot starts with an empty memory of spam. It learns only from messages that your admins
confirm: reply `.spam` to a spam message, or decide a case in [Review cases](Review-Cases).

The planned import feature lets you start with a spam collection you already have (for example an
export of a group that contains only spam), so the bot catches known spam from day one. Preparing
and cleaning that collection will be your job, and the bot won't collect anything for you.

## What to do today

1. Run the bot in [shadow mode](Protect-Your-First-Group) for a week.
2. Reply `.spam` to every spam message you see. Each one teaches the bot.
3. Add repeat spammers' numbers with [the blacklist](Use-the-Blacklist).
