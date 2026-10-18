Every protected group has its own settings. Most groups only ever pick a preset. Change a setting
with a friendly command (`.mode`, `.preset`, `.askadmins`, …) or by key with `.set <key> <value>`,
and read one with `.get <key>`. The bot validates every value, and every change goes in the audit log.

How to change settings step by step: [Change group settings](Change-Group-Settings).

## Defaults at a glance

| Key | Default | What it does |
|---|---|---|
| `preset` | `standard` | How strict the bot is. |
| `mode` | `enforce` | `enforce`, `shadow` or `paused`. |
| `silent` | `true` | The bot posts nothing in the group. |
| `enforcement.mode` | `ask_before_action` for new groups | When the bot asks the admins. |
| `enforcement.ask_before.timeout` | `15m` | How long it waits for an admin in ask-before mode. |
| `enforcement.ask_before.on_timeout` | `delete_no_ban` | After that: `delete_no_ban` or `leave`. Never bans. |
| `enforcement.established` | 7 days and 20 clean messages | Who counts as an established member. |
| `enforcement.ban.rejoin_block` | `true` | A banned person is removed again if they rejoin. |
| `policy.action` | `delete_only` | What happens to a message that breaks the group's rules. |
| `review.destination` | no review group (cases wait for `.pending`) | Where cases go. |
| `review.timeout` | `6h` | How long a case waits for a decision. |
| `review.on_timeout` | `keep_deleted_no_ban` | What happens then. |
| `detection.thresholds` | review `0.60`, delete `0.85`, ban `0.95` | Score lines. |
| `detection.ai.enabled` | `true` | Use the AI for uncertain messages, if the operator configured one. |
| `detection.ai.daily_budget_calls` | `200` | AI calls per group per day. |
| `new_members.just_joined` | on, 24 h, weight 0.8 | An invisible signal for people who joined recently. |
| `limits.max_bans_per_hour` | `10` | More bans than this go to the admins as one case. |
| `limits.max_deletions_per_minute` | `30` | More than this pauses the group's actions and alerts the admins. |

## Modes

| Value | What happens |
|---|---|
| `enforce` | The bot acts: deletes, bans and asks the admins. |
| `shadow` | Everything runs and every would-be action is recorded. Nothing is deleted, banned or sent. |
| `paused` | The bot does nothing in the group. |

## Presets

All presets keep the bot silent, delete spam whoever sent it, send established members, possibly
hacked accounts and every `ask` cell to the admins, and delete rule-breaking messages silently with
no ban.

| Preset | Auto-ban table | Extras |
|---|---|---|
| `relaxed` | `delete_only` for most types. `links`, `documents`, `contacts`, `channel_shares` and `group_invites` are `ask`. | none |
| `standard` | Auto-ban on certain evidence for most types. `audio`, `polls`, `locations_events` and `view_once` are `ask`. | none |
| `strict` | Auto-ban on certain evidence for every type except `view_once` (`ask`). | delete line `0.80` |
| `ask_admins` (`.preset ask`) | Every type is `ask`. | `enforcement.mode = ask_delete_first` |

Switching preset resets the auto-ban table and the preset's extras, and keeps your other changes.
A group that already asks its admins keeps asking: only `.preset ask` changes the mode (to
`ask_delete_first`), and only `.askadmins off` turns asking off. If you edit the table by hand the
preset shows as `custom`.

## The auto-ban table

Rows: `text`, `links`, `images`, `videos`, `audio`, `stickers`, `documents`, `contacts`,
`channel_shares`, `group_invites`, `polls`, `locations_events`, `status`, `view_once`.

Each cell applies to spam from **new or unknown** senders:

| Cell | What happens |
|---|---|
| `auto_ban` on `known` evidence, else `ask` | Delete and ban when the evidence is certain (known spam, blocklists, the blacklist). Otherwise delete and ask the admins. |
| `ask` | Delete. The admins decide the ban. |
| `delete_only` | Delete. Never ban. |
| `allow` | Spam detection doesn't act on this type (it's still recorded). |

Change a row with `.autoban links ask`. The `ai` evidence source is ignored until the AI has a
track record, which v0.1 doesn't measure: **the AI never auto-bans in v0.1**. Heuristic rules can
never ban.

## Who is never banned automatically

- **Admins**, the bot itself and allow-listed members: never acted on.
- **Established members**: their spam is deleted, and the ban goes to the admins.
- **Possibly hacked accounts**: the spam is deleted and the admins get a "hacked?" case.
- **Any group that asks the admins**: nobody is banned without an admin, and no timeout can ban.

## Asking the admins (`enforcement.mode`)

| Value | Command | What happens |
|---|---|---|
| `ask_before_action` | `.askadmins before` | Nothing is deleted or banned until an admin decides. After `enforcement.ask_before.timeout` (15 minutes) the message is deleted with no ban (or left, if `on_timeout` is `leave`). **New groups start here.** |
| `ask_delete_first` | `.askadmins delete` | Certain spam is deleted at once. Bans go to the admins. |
| `auto` | `.askadmins off` | The bot acts by the preset's rules. |

## Messages the bot isn't sure about

A suspicious message that isn't certain, and that the AI didn't confirm, goes to the admins and
**stays visible**. It is never banned on that evidence.

## Content rules (`content.*`)

For each type, one of `allow` (default), `block`, `block_for_new` (people who joined within the
"just joined" window) or `block_for_untrusted`. Set them with `.block links`, `.blocknew links`,
`.allow links`.

Types: `links`, `group_invites`, `channel_shares`, `contacts`, `images`, `videos`, `stickers`,
`documents`, `audio`, `polls`, `locations`, `events`, `view_once`, `forwarded_many_times`,
`status_shares`, `status_mentions`, `group_status_posts`.

Also:

- `content.link_domains.allow` and `content.link_domains.block`: exempt a domain from the links
  rule, or block it even when links are allowed.
- `content.document_extensions_block` (default `apk exe scr bat js`): blocks those documents, and
  ones that hide an executable (`invoice.pdf.exe`) or whose real type is an executable.

A broken content rule isn't spam. By default (`policy.action: delete_only`) the message is deleted
silently: no ban, no strike. Set `.policy ask` or `.policy ban` to change that. An established member
is never banned for a violation.

## Reviews (`review.*`)

| Key | Default | Meaning |
|---|---|---|
| `review.destination` | no review group | Set with `.reviewgroup here` / `off`. |
| `review.timeout` | `6h` | Wait before the fallback. 15 minutes in ask-before mode. |
| `review.on_timeout` | `keep_deleted_no_ban` | `keep_deleted_no_ban`, `delete_no_ban`, `auto_ban` or `dismiss`. `auto_ban` is refused in groups that ask the admins. |
| `review.reactions.ban` | ✅ 👍 | Reactions that mean ban. |
| `review.reactions.not_spam` | ❌ 👎 | Reactions that mean not spam. |

## Safety limits (`limits`)

- `limits.max_bans_per_hour` (10): bans beyond it aren't dropped. They reach the admins as one "kick
  the remaining N?" case.
- `limits.max_deletions_per_minute` (30): more than this in a minute pauses the group's actions
  and alerts the admins and the operator.

## Bans

A ban removes the person and blocks them from rejoining **that group**. If they rejoin they're
removed again. If an admin deliberately re-adds them, the bot treats it as the admins' decision and
lifts the block, unless the person is on the [blacklist](Use-the-Blacklist). The bot never re-adds
anyone itself.

## Where changes are kept

Each change saves a new version of the group's settings and keeps every earlier one. Two admins
changing different settings at once don't overwrite each other. A group saved by an older release
still loads after an upgrade: new keys take their defaults.
