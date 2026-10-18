`config.yaml` is optional. The bot starts without it, and every value below is the default. Keep
only the keys you change. The file is strict: a typo (an unknown key) stops the bot at start-up
instead of being ignored. Durations use `500ms`, `5s`, `1m30s`, `15m`.

The full commented template is
[`config.example.yaml`](https://github.com/RayanAlyasi/AntiSpam-Bot/blob/main/config.example.yaml).

## How to use it

1. Copy the template next to the bot's files:
   ```bash
   cp config.example.yaml config.yaml
   ```
2. Delete every key you don't change.
3. Make the file visible inside the container. Add this under `volumes:` of the `bot` service in
   `docker-compose.yml`, and set `CONFIG_FILE` in `.env`:
   ```yaml
   - ./config.yaml:/config/config.yaml:ro
   ```
   ```
   CONFIG_FILE=/config/config.yaml
   ```
4. Check it:
   ```bash
   docker compose run --rm bot -check-config
   ```
   You want `config loaded`.
5. Apply it:
   ```bash
   docker compose up -d
   ```

## `pacing`: how fast the bot writes to WhatsApp

Sending too fast is what gets numbers banned, so the defaults are low. **Raising `ceiling_per_min`
or `burst` is risky**, and the bot logs a warning if you do. See
[Staying safe on WhatsApp](Staying-Safe-on-WhatsApp).

| Key | Default | Meaning |
|---|---|---|
| `pacing.ceiling_per_min` | `20` | Writes per minute, sustained. |
| `pacing.burst` | `10` | Writes allowed at the start of a wave. |
| `pacing.spacing_base` | `1s` | Pause after each write. |
| `pacing.spacing_jitter` | `1.5s` | Random extra pause, from 0 to this. May be `0`. |
| `pacing.group_ceiling_per_min` | `10` | Writes per minute for any one group. |
| `pacing.slowdown_factor` | `0.25` | Rate multiplier on a warning sign. Between 0 and 1. |
| `pacing.min_rate_per_min` | `2` | The rate never drops below this. |
| `pacing.recovery_step_per_min` | `1` | Writes per minute regained per calm interval. |
| `pacing.recovery_interval` | `15m` | Calm time per recovery step. |
| `pacing.max_kick_batch` | `8` | Most people removed in one call. |
| `pacing.daily_alert_writes` | `7500` | Alerts the operator past this many writes in a day. Not a limit. |

## `new_groups`

| Key | Default | Meaning |
|---|---|---|
| `new_groups.ask_admins` | `before` | How a newly protected group starts. `before`: keep the message up and ask; delete without a ban after 15 minutes. `delete`: delete spam at once, ask before banning. `off`: act automatically. Admins change it per group with `.askadmins`. |

It applies to a group until that group's settings are first changed and saved. Changing it later
also affects groups that were never changed.

## `presets`

| Key | Default | Meaning |
|---|---|---|
| `presets.default` | `standard` | Documented as the preset for new groups, but nothing applies it yet in v0.1. Choose a preset per group with `.preset`. |

## `scoring`

| Key | Default | Meaning |
|---|---|---|
| `scoring.thresholds.review` | `0.60` | At or above this a message is suspicious. |
| `scoring.thresholds.delete` | `0.85` | Delete line. Reached only by certain evidence or a confident AI verdict. |
| `scoring.thresholds.ban` | `0.95` | Ban line. Auto-bans also need certain evidence and a group that allows them. |
| `scoring.weights` | `{}` | Extra or changed signal weights, `name: number`. |

Thresholds must be between 0 and 1, with `review < delete <= ban`.

## `ai`

Off unless a provider is set. The environment variables `AI_PROVIDER`, `AI_BASE_URL`, `AI_MODEL`
and `AI_TIMEOUT` override these keys. See [Turn on the AI check](Turn-On-the-AI-Check).

| Key | Default | Meaning |
|---|---|---|
| `ai.provider` | empty (off) | `anthropic` or `openai_compatible` (`google` has no adapter in v0.1). |
| `ai.base_url` | empty | API address. Required for `openai_compatible`. |
| `ai.model` | empty | Model name. Required when a provider is set. |
| `ai.api_key_env` | `AI_API_KEY` | The **name** of the variable that holds the key, in capitals. The key itself is never read from the file. |
| `ai.timeout` | `5s` | How long to wait. Local models may need `20s`–`60s`. |
| `ai.structured_output` | `auto` | `auto`, `native` or `json` (for servers without JSON-schema support). |
| `ai.spam_confidence` | `0.90` | AI confidence needed to delete. Below it, admins decide. |

> **If something goes wrong**
> - The bot exits with a message naming a key: that key is unknown or its value is out of range.
>   Fix it, or run `docker compose run --rm bot -check-config` to test.
> - `CONFIG_FILE` points at a file that doesn't exist: that's an error. Check the volume line.
