The bot serves three web endpoints on `HTTP_ADDR` (default `:8080`). With the root
`docker-compose.yml` the port is published on `127.0.0.1` only. The Coolify file publishes no port,
so reach them from inside the container network or by SSH.

| Endpoint | Meaning |
|---|---|
| `/healthz` | `200` while the process is running. Docker and Coolify use it as the health check. |
| `/readyz` | `200` when the database answers **and** at least one bot number is connected. Otherwise `503`. |
| `/metrics` | Prometheus metrics. |

## Reading `/readyz`

```bash
curl -s http://127.0.0.1:8080/readyz
```

```json
{"status":"unavailable","database":"ok","bots_connected":0}
```

- `database`: `ok`, `unreachable` or `not configured`.
- `bots_connected`: how many linked numbers are connected to WhatsApp now.
- `503` with `bots_connected: 0` is normal **before you pair**. See [Pair a number](Pair-a-Number).

The container health check (`/antispam healthcheck`) probes `/healthz`, so a container can be
`healthy` while `/readyz` is still `503`.

## Metrics worth watching

| Metric | What it shows |
|---|---|
| `wa_connected` | `1` while a bot number is connected, per bot. |
| `wa_reconnects_total` | Connections re-established after a drop. |
| `wa_keepalive_timeouts_total` | Keepalive pings that timed out. |
| `wa_temp_ban_total` | Temporary bans from WhatsApp, by reason code. |
| `wa_account_problems_total` | Temporary bans, logouts and replaced sessions. |
| `panics_total{component}` | Recovered crashes, by part of the bot. |
| `errors_total{module}` | Failed attempts at a processing step, including ones that are retried. |

With the AI check on, the bot also exports `antispam_ai_*` metrics: calls, tokens, estimated cost,
latency, cache hits, verdicts and remaining budget. See [The AI check](The-AI-Check#metrics).

## Alerts

Temporary bans, logouts, a replaced session and a bot offline for more than two minutes are sent to
the operator, once per 30 minutes each, through a webhook, Telegram or email (the `ALERT_*`
variables in [Environment variables](Environment-Variables)). With none set, alerts are only written to
the log. When WhatsApp restricts the number, writes stop and the bot keeps reading.

## Logs

Logs are JSON lines. Every line about one message carries the same `request_id`, so you can
`grep` for it to follow the message's path. Warnings and errors name the file and line.
Logs never contain message text or full phone numbers (a number looks like `+966 5•• ••• •12`).

Set `LOG_LEVEL` to `debug`, `info`, `warn` or `error`. You can set levels per module:
`LOG_LEVEL=info,store=debug,wa=warn`.

> **If something goes wrong**
> - `/readyz` stays `503`: see [Troubleshooting](Troubleshooting#readyz-returns-503).
> - You can't reach the endpoints from your laptop: that's by design. Use SSH, or put a reverse
>   proxy in front.
