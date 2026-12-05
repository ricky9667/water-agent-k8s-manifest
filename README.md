# water-agent

Argo CD manifests for a [Hermes Agent](https://github.com/NousResearch/hermes-agent)
Discord bot with [Honcho](https://github.com/plastic-labs/honcho) memory, in the
`water-agent` namespace.

| Component | File | Notes |
|-----------|------|-------|
| hermes-agent | `deployment.yml` | Gateway: Discord + API server on 8642 |
| honcho-api | `honcho.yml` | Memory API on 8000; runs DB migrations on start |
| honcho-deriver | `honcho.yml` | Background worker that builds per-user memory |
| honcho-postgres | `honcho-postgres.yml` | Postgres 17 + pgvector |
| Secrets | `externalsecret.yml` | From the `bitwarden-ricky-water-agent` store |

## 1. Create the Discord bot

1. In the [Discord Developer Portal](https://discord.com/developers/applications),
   create an application and open **Bot**.
2. Reset and copy the **Token**.
3. Under **Privileged Gateway Intents**, turn on **Message Content Intent** and
   **Server Members Intent**.
4. Under **OAuth2 > URL Generator**, tick the scopes `bot` and
   `applications.commands`. Then tick the permissions View Channels, Send
   Messages, Send Messages in Threads, Create Public Threads, Read Message
   History, Embed Links, Attach Files and Add Reactions. Open the generated URL
   to add the bot to your server.
5. Turn on Developer Mode (User Settings > Advanced). Then right-click each
   person who may use the bot and choose **Copy User ID**.

## 2. Add the Bitwarden secrets

| Bitwarden key | Value |
|---------------|-------|
| `hermes-agent-api-server-key` | `openssl rand -hex 32` |
| `hermes-agent-gemini-api-key` | Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey), used by both Hermes and Honcho. Use a project with billing enabled: free-tier limits run out after a few agent turns |
| `hermes-agent-discord-bot-token` | The bot token from step 1 |
| `hermes-agent-discord-allowed-users` | The user IDs from step 1, comma-separated |
| `honcho-postgres-password` | `openssl rand -hex 32` |

Then sync the app in Argo CD. To use the secrets right away instead of waiting
for the 24h refresh, run:

```bash
kubectl -n water-agent annotate externalsecret --all force-sync=$(date +%s) --overwrite
```

## 3. One-time setup on the data volume

These settings live in `/opt/data` and persist across restarts and image
updates.

Point Hermes at Gemini. The `config.yaml` that Hermes creates on first boot
defaults to OpenRouter:

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes config set model.provider gemini
```

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes config set model.base_url https://generativelanguage.googleapis.com/v1beta
```

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes config set model.default gemini-3.8-flash
```

Hermes ships Honcho as a catalog plugin. Install it:

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes plugins install honcho --enable --yes-deps
```

```bash
kubectl -n water-agent rollout restart deploy/hermes-agent
```

Then check that the agent uses Gemini and reaches Honcho:

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes config show
```

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes honcho status
```

## How memory works for many users

- The bot replies in a server channel only when someone @mentions it, and it
  opens a thread for each conversation.
- Each Discord user gets their own session in a shared channel. They also get
  their own Honcho peer, named by their Discord user ID, so facts about one
  person don't end up in another person's profile.
- All peers live in the `hermes` workspace on the self-hosted Honcho.
- Only users listed in `hermes-agent-discord-allowed-users` can use the bot.
  It has terminal access inside its pod, so only list people you trust.
