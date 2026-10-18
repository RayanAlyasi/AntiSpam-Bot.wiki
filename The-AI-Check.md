The AI check is **optional and off by default**. This page explains what it does, what it sees and
what it costs. To switch it on: [Turn on the AI check](Turn-On-the-AI-Check).

## When it's used

Only for **uncertain** messages: suspicious, but not matching known spam closely enough to be
certain. Certain spam is handled without it, and clean messages never reach it. With no AI set up,
uncertain messages go straight to the admins.

## What the AI's answer does

| The AI says | The bot does |
|---|---|
| **Spam**, confidence at least 0.90 | Deletes the message. **The ban goes to the admins.** |
| **Not spam**, confidence at least 0.90 | Nothing. The verdict is logged. |
| **Unsure**, or confidence below 0.90 | Asks the admins. The message stays. |
| No answer: timeout, error, refusal, bad output twice, or budget used up | Asks the admins. Nothing is deleted. |

In a group set to ask before acting (`.askadmins before`), nothing is deleted until an admin decides,
whatever the AI says.

**The AI never bans on its own.** In v0.1 a ban resting on an AI verdict always goes to an admin,
in every preset, even if you list `ai` as an auto-ban source.

## What the AI sees

In v0.1, only the **one message**:

- its text, cleaned up, with phone numbers, emails, mentions and people's names masked, and cut to
  1,000 characters per text part;
- the message type (text, image, contact, …), and whether it's an edit;
- the links in it, as written;
- the names of the signals that made it look suspicious (for example, a new sender).

The text is sent as data that the model is told not to follow as instructions. The bot does not send
other members' messages, the group's name, or images. A short context of earlier messages is
planned, with a per-group switch to turn it off.

With a hosted provider (Anthropic, OpenAI) that text leaves your server. With a local model it
doesn't. Only suspicious, uncertain messages are sent.

## What it costs, and the limits

| Limit | Value |
|---|---|
| **Daily budget per group** | 200 calls (`detection.ai.daily_budget_calls`). Counted per UTC day. |
| **Timeout** | 5 seconds (`AI_TIMEOUT`). Raise it for local models. |
| **Retries** | None by the adapter. One check costs at most two calls: the second only when the first answer was invalid. |
| **Instance-wide limits** | Off unless the operator sets them. |

When a budget runs out, uncertain messages go to the admins until the next day. Nothing is deleted
because a budget ran out. The operator gets one alert when 80% of a budget is used.

**Saved answers cost nothing.** A clear verdict (spam or not spam) is kept for 30 days, so the same
message doesn't cost a second call. Near-copies of the same message, even in other groups, reuse
the first verdict, so a spam wave hitting 40 groups costs about one call. "Unsure" answers, errors
and invalid output are never saved.

## Providers

| Provider | `AI_PROVIDER` | Notes |
|---|---|---|
| Anthropic (Claude) | `anthropic` | Needs an API key. |
| Any OpenAI-compatible API | `openai_compatible` | OpenAI, or a local server: Ollama, llama.cpp server, vLLM, LM Studio. A key is optional. |

The API key is read only from the environment (`AI_API_KEY` by default), never from the config
file.

## Metrics

With the AI on, `/metrics` shows, among others: `antispam_ai_calls_total` (calls and outcomes),
`antispam_ai_tokens_total`, `antispam_ai_cost_micros_total` (estimated cost),
`antispam_ai_call_duration_seconds`, `antispam_ai_reuse_hits_total` (answers that cost nothing),
`antispam_ai_verdicts_total{label}`, `antispam_ai_budget_remaining_calls` and
`antispam_ai_budget_denied_total`. A good sign: calls are a small share of messages seen.
