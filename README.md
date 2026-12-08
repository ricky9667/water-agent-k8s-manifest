# water-agent

Argo CD manifests for a [Hermes Agent](https://github.com/NousResearch/hermes-agent)
Discord bot with [Honcho](https://github.com/plastic-labs/honcho) memory, in the
`water-agent` namespace.

| Component | File | Notes |
|-----------|------|-------|
| hermes-agent | `deployment.yml`, `hermes-config.yaml` | Gateway: Discord + API server on 8642 |
| honcho-api | `honcho/api-deployment.yml`, `honcho/api-service.yml` | Memory API on 8000; runs DB migrations on start |
| honcho-deriver | `honcho/deriver-deployment.yml` | Background worker that builds per-user memory |
| Postgres (`water-agent`) | `honcho/postgres-cluster.yml`, `honcho/postgres-database.yml` | CloudNativePG Cluster (PostgreSQL 19 minimal + pgvector image volume), a primary and a replica on different nodes, and the `honcho` Database |
| Secrets | `externalsecret.yml`, `image-pull-secret.yml`, `honcho/externalsecret.yml`, `honcho/postgres-role-secret.yml` | From the `bitwarden-ricky-water-agent` store |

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
| `hermes-agent-gemini-api-key` | Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey), used only by Honcho. Keep its Google Cloud project **without** a billing account so it stays on the free tier and cannot be charged |
| `hermes-agent-discord-bot-token` | The bot token from step 1 |
| `hermes-agent-discord-allowed-users` | The user IDs from step 1, comma-separated. User IDs only: a role ID here matches no one |
| `hermes-agent-discord-allowed-roles` | Role IDs (right-click a role > **Copy Role ID**), comma-separated. Anyone with one of these roles may use the bot |
| `honcho-postgres-password` | `openssl rand -hex 32`. Password of the `honcho` Postgres role |
| `dockerhub-credential-json` | Registry logins for `dhi.io` and `docker.io`, as Docker `config.json` JSON (below). Every pod pulls with it |

`dockerhub-credential-json` holds this JSON. Each `auth` is
`base64("<Docker Hub username>:<Docker Hub access token>")`. The same Docker
Hub login works for both registries:

```json
{
  "auths": {
    "dhi.io": { "auth": "<base64 of username:token>" },
    "docker.io": { "auth": "<base64 of username:token>" }
  }
}
```

To make the `auth` value:

```bash
printf '%s' '<username>:<token>' | base64
```

Then sync the app in Argo CD. To use the secrets right away instead of waiting
for the 24h refresh, run:

```bash
kubectl -n water-agent annotate externalsecret --all force-sync=$(date +%s) --overwrite
```

## 3. Sign in to ChatGPT

Hermes runs on a ChatGPT subscription through its `openai-codex` provider
(`hermes-config.yaml`), so model turns use the plan, not a per-token bill.
The sign-in is not in Git or Bitwarden: Hermes keeps it in
`/opt/data/auth.json` on the `water-agent-data` PVC and rewrites the file
when it refreshes the tokens, so it can't be a read-only Secret. Sign in once
after the first sync:

```bash
kubectl -n water-agent exec -it deploy/hermes-agent -c hermes -- sh -c 'HERMES_HOME=/opt/data hermes auth add openai-codex && chown 10000:10000 /opt/data/auth.json'
```

It prints a URL and a code (device-code login, no browser in the pod). Open
the URL on any device, sign in with the ChatGPT account and enter the code.
`kubectl exec` runs as root, so the `chown` hands the file to the UID Hermes
runs as. Then restart the pod:

```bash
kubectl -n water-agent rollout restart deploy/hermes-agent
```

Argo CD never touches the volume's contents, so syncs keep the sign-in. Sign
in again only if the PVC is lost or the sign-in is revoked. Keep `replicas: 1`:
two pods refreshing the same sign-in can log each other out.

## 4. Check the Honcho memory plugin

Hermes ships Honcho as a catalog plugin, so the image does not include it.
`hermes-config.yaml` sets `memory.provider: honcho`. When the plugin is missing,
Hermes installs it from the catalog on the first agent start, which is the
first message the bot handles. The plugin and its Python packages go to
`/opt/data` and persist across restarts and image updates. That first reply
takes longer while the install runs.

If memory does not work, read the plugin state and the gateway log:

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes memory status
```

```bash
kubectl -n water-agent logs deploy/hermes-agent
```

Check that the agent uses the ChatGPT sign-in and reaches Honcho:

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes config show
```

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes honcho status
```

## Where configuration lives

| Setting | Where | Change it by |
|---------|-------|--------------|
| Model, provider, memory provider | `hermes-config.yaml`, mounted at `/etc/hermes/config.yaml` | Editing the file in Git. The pod restarts on sync |
| ChatGPT sign-in | `/opt/data/auth.json` on the `water-agent-data` PVC | `hermes auth add openai-codex` in the pod (step 3) |
| Discord behavior | `env` in `deployment.yml` | Editing the file in Git |
| API keys and tokens | `externalsecret.yml`, `honcho/externalsecret.yml` and `honcho/postgres-role-secret.yml`, values in Bitwarden | Updating Bitwarden |
| Honcho models and settings | `honcho/honcho-config.env`, generated into the `honcho-config` ConfigMap | Editing the file in Git. honcho-api and honcho-deriver restart on sync |
| Honcho plugin code, sessions, skills | `/opt/data` on the `water-agent-data` PVC | Hermes at runtime |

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
- Only users listed in `hermes-agent-discord-allowed-users`, or with a role in
  `hermes-agent-discord-allowed-roles`, can use the bot.
  The bot has no shell or code execution (`agent.disabled_toolsets` in
  `hermes-config.yaml`), so users can't reach Honcho's API directly and read
  other people's memories.

## Security baseline

- `agent.disabled_toolsets` in `hermes-config.yaml` removes `terminal`, `code_execution` and `file` for every Discord user and every delegated subagent.
- `terminal` and `code_execution`: a shell or Python could call honcho-api directly and read other users' memories, or run whatever a crafted message asks for.
- `file`: a read of `/proc/self/environ` would return the pod's env vars, which hold `DISCORD_BOT_TOKEN` and `API_SERVER_KEY`, and a read of `/opt/data/auth.json` would return the ChatGPT sign-in.
- All other default toolsets stay on; review them before you enable new credentials or backends.

## Plugins

The `install-plugins` initContainer in `deployment.yml` installs these from the
Hermes plugin catalog (catalog names only, so each install uses the reviewed
SHA the catalog pins) into `/opt/data/plugins`. It skips a plugin whose
directory already exists. `plugins.enabled` in `hermes-config.yaml` turns them on.

| Plugin (catalog name) | Directory | Config |
|-----------------------|-----------|--------|
| `manyhands` | `/opt/data/plugins/manyhands` | `plugins.entries.manyhands.settings` in `hermes-config.yaml`. Roster, roles, per-person tools and budgets live in its SQLite file under `/opt/data/plugin-data/manyhands` and change only through `/many` commands |
| `agent-security-guard` | `/opt/data/plugins/agent-security-guard-plugin` | `guard.yaml`, generated into the `agent-security-guard-config` ConfigMap and mounted read-only at `/etc/agent-security-guard`. Audit trail in `/opt/data/state/agent-security-guard` |

manyhands has no "ask" state here: its owner approvals go to a DM, which it
cannot reach on Discord. Honcho still owns memory, so don't grant anyone
`manyhands_remember`, `manyhands_recall` or `manyhands_share`.

### Switch the guard from monitor to autonomous-safe

`guard.yaml` starts in `mode: monitor`, which only records what the guard
would have blocked. Once the audit trail looks right:

1. Change `mode: monitor` to `mode: autonomous-safe` in `guard.yaml`.
2. Commit, push and sync. The ConfigMap name changes, so the pod restarts with
   the new mode.

Neither the agent nor the guard's own mode switch can change this file. To go
back, set `mode: monitor` again. Don't use the `AGENT_SECURITY_GUARD_MODE` env
var: it overrides the file.
