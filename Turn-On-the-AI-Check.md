The AI check is **optional and off by default**. Turn it on if you want a model to look at the
messages that seem suspicious but aren't certain, before they go to the admins. How it works and
what it costs: [The AI check and its limits](The-AI-Check).

## What you'll need

- Either an **Anthropic API key**, or a **local model server** that speaks the OpenAI API (Ollama,
  llama.cpp server, vLLM, LM Studio) or an OpenAI-compatible hosted API.
- Access to the bot's environment variables (`.env` for Docker Compose, **Environment Variables**
  in Coolify).

> **Privacy:** with a hosted provider, the text of suspicious messages leaves your server. With a
> local model it doesn't. Only suspicious, uncertain messages are ever sent.

## Option A: Anthropic

1. Create an API key in your Anthropic account.
2. Set these variables:
   ```
   AI_PROVIDER=anthropic
   AI_MODEL=claude-haiku-5-5
   AI_API_KEY=<your API key>
   ```
   Keep the key in the environment only. The bot never reads it from `config.yaml`.
3. Apply the change. Docker Compose:
   ```bash
   docker compose up -d
   ```
   On Coolify, click **Redeploy**.

## Option B: a local model (or any OpenAI-compatible API)

1. Run the model server so the bot's container can reach it. For example, Ollama on the same
   Docker network is at `http://ollama:11434/v1`.
2. Set these variables:
   ```
   AI_PROVIDER=openai_compatible
   AI_BASE_URL=http://ollama:11434/v1
   AI_MODEL=<the model's name>
   AI_TIMEOUT=30s
   ```
   `AI_API_KEY` is optional. Most local servers need none. Local models on a small CPU-only
   server can take tens of seconds, so raise `AI_TIMEOUT` (the default is 5 s).
3. Apply the change as in Option A.

If the server doesn't support JSON-schema output, add this to `config.yaml`, under `ai:`:
```yaml
ai:
  structured_output: json
```

## Check that it's on

```bash
docker compose logs bot | grep "config loaded"
```
The line should contain `"ai":true`. If it says `"ai":false`, `AI_PROVIDER` isn't set.

## Turn it off for one group

In your DM with the bot, after `.use`:
```
.set detection.ai.enabled false
```
Messages that would have gone to the AI go straight to the admins instead.

To turn it off everywhere, remove `AI_PROVIDER` and apply the change.

## Limits you can change

- **Daily budget per group:** 200 calls. Change it with
  `.set detection.ai.daily_budget_calls 100`. When a budget runs out, uncertain messages go to
  the admins until the next day (UTC). Nothing is deleted because a budget ran out.
- **Timeout:** `AI_TIMEOUT`, 5 s by default.

> **If something goes wrong**
> - The bot won't start: the logs name the missing setting. A provider needs `AI_MODEL`;
>   `anthropic` needs `AI_API_KEY`; `openai_compatible` needs `AI_BASE_URL`.
> - `google` is accepted in the settings but has no adapter in v0.1: the bot refuses to start with it.
> - Many messages still go to the admins: a timeout, an error or an unsure answer always sends the
>   message to the admins and never deletes it. Check the logs and your timeout.
> - The AI never bans on its own in v0.1. A ban from an AI verdict always waits for an admin.
