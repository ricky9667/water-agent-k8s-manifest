# water-agent

Argo CD manifests for a [Hermes Agent](https://github.com/NousResearch/hermes-agent)
Discord bot with [Honcho](https://github.com/plastic-labs/honcho) memory, in the
`water-agent` namespace.

| Component | File | Notes |
|-----------|------|-------|
| hermes-agent | `deployment.yml`, `hermes-config.yaml` | Gateway: Discord + API server on 8642. An initContainer installs the Honcho plugin |
| honcho-api | `honcho/honcho.yml` | Memory API on 8000; runs DB migrations on start |
| honcho-deriver | `honcho/honcho.yml` | Background worker that builds per-user memory |
| honcho-postgres | `honcho/postgres.yml` | Postgres 17 + pgvector |
| Secrets | `externalsecret.yml`, `honcho/externalsecret.yml` | From the `bitwarden-ricky-water-agent` store |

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

## 3. Check the Honcho memory plugin

Hermes ships Honcho as a catalog plugin, so the image does not include it. The
`install-honcho-plugin` initContainer in `deployment.yml` installs it before
Hermes starts. It writes the plugin and its Python packages to `/opt/data`,
sets `memory.provider: honcho` in `/opt/data/config.yaml`, and leaves a marker
file at `/opt/data/plugins/honcho/.installed-by-k8s`. Later starts see the
marker and skip the install. To force a reinstall, delete the marker and
restart the pod.

If the pod is stuck in `Init`, read the install log:

```bash
kubectl -n water-agent logs deploy/hermes-agent -c install-honcho-plugin
```

Check that the agent uses Gemini and reaches Honcho:

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes config show
```

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes honcho status
```

## Where configuration lives

| Setting | Where | Change it by |
|---------|-------|--------------|
| Model, provider, base URL | `hermes-config.yaml`, mounted at `/etc/hermes/config.yaml` | Editing the file in Git. The pod restarts on sync |
| Discord behavior | `env` in `deployment.yml` | Editing the file in Git |
| API keys and tokens | `externalsecret.yml` and `honcho/externalsecret.yml`, values in Bitwarden | Updating Bitwarden |
| Honcho models | `honcho-config` ConfigMap in `honcho/honcho.yml` | Editing the file in Git |
| Honcho plugin, memory provider | `/opt/data`, written by the `install-honcho-plugin` initContainer | Editing `deployment.yml` |
| Sessions, skills | `/opt/data` on the `water-agent-data` PVC | Hermes at runtime |

`/etc/hermes/config.yaml` is a Hermes managed scope. Its keys override
`/opt/data/config.yaml`, and `hermes config set` refuses to change them. Keys it
does not set stay editable in the pod.

## How memory works for many users

- The bot replies in a server channel only when someone @mentions it, and it
  opens a thread for each conversation.
- Each Discord user gets their own session in a shared channel. They also get
  their own Honcho peer, named by their Discord user ID, so facts about one
  person don't end up in another person's profile.
- All peers live in the `hermes` workspace on the self-hosted Honcho.
- Only users listed in `hermes-agent-discord-allowed-users` can use the bot.
  It has terminal access inside its pod, so only list people you trust.
