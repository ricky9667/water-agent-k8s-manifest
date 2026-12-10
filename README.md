# water-agent

Argo CD manifests for a [Hermes Agent](https://github.com/NousResearch/hermes-agent)
Discord bot with [Honcho](https://github.com/plastic-labs/honcho) memory, in the
`water-agent` namespace.

| Component | File | Notes |
|-----------|------|-------|
| hermes-agent | `deployment.yml`, `hermes-config.yml` | Gateway: Discord + API server on 8642 |
| openai-oauth-proxy | `openai-oauth-proxy/` | [OpenAI-compatible proxy](https://github.com/Xanonymous-GitHub/openai-oauth-proxy) signed in to a ChatGPT subscription. Hermes's model on 8080; sign-in page on the tailnet |
| honcho-api | `honcho/api-deployment.yml`, `honcho/api-service.yml` | Memory API on 8000; runs DB migrations on start |
| honcho-deriver | `honcho/deriver-deployment.yml` | Background worker that builds per-user memory |
| Postgres (`water-agent`) | `honcho/postgres-cluster.yml`, `honcho/postgres-database.yml` | CloudNativePG Cluster (PostgreSQL 19 minimal + pgvector image volume), a primary and a replica on different nodes, and the `honcho` Database |
| Secrets | `externalsecret.yml`, `image-pull-secret.yml`, `honcho/externalsecret.yml`, `honcho/postgres-role-secret.yml`, `openai-oauth-proxy/externalsecret.yml` | From the `bitwarden-ricky-water-agent` store |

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
| `openai-oauth-proxy-token` | `openssl rand -hex 32`. Hermes's bearer token for the model proxy |
| `openai-oauth-proxy-metrics-token` | `openssl rand -hex 32`, different from the one above. Protects the proxy's `/metrics` |
| `openai-oauth-proxy-admin-origin` | `https://openai-proxy-ricky.<tailnet>.ts.net`, with your tailnet's MagicDNS name (Tailscale admin console > **DNS**). Exact, no trailing slash: the sign-in page refuses any other origin |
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

Hermes runs on a ChatGPT subscription through
[openai-oauth-proxy](https://github.com/Xanonymous-GitHub/openai-oauth-proxy)
(`openai-oauth-proxy/`), so model turns use the plan, not a per-token bill.
The proxy runs OpenAI's Codex App Server, which does the sign-in and the
token refresh. The sign-in is not in Git or Bitwarden: it lives on the
`openai-proxy-ricky-data` PVC. Hermes only holds the proxy's bearer token.

Sign in once after the first sync, from a device on your tailnet:

1. In Argo CD, wait for the `openai-proxy-ricky` Ingress to get its
   address. The Tailscale operator names the device `openai-proxy-ricky`.
2. Open `https://openai-proxy-ricky.<tailnet>.ts.net`. It must be the
   same origin as the `openai-oauth-proxy-admin-origin` Bitwarden entry.
3. Start the device sign-in. The page shows a code and a link to
   `auth.openai.com/codex/device`. Sign in there with the ChatGPT account and
   enter the code.

Until then the bot's model calls fail with `503 authentication_required`.
The `openai-proxy-ricky-0` pod still shows as ready in Argo CD (since proxy
v0.1.1, `/readyz` does not wait for the sign-in, so the Service keeps
routing to the sign-in page). Calls work as soon as the sign-in is done: no
restart needed, for the proxy or for Hermes.

Argo CD never touches the volume's contents, so syncs keep the sign-in. Sign
in again only if the PVC is lost or the sign-in is revoked; model calls
failing with `authentication_required`, or `proxy_auth_ready` at 0 on the
proxy's `/metrics`, is the sign. Log out from the same page. Keep
`replicas: 1`.

The sign-in page has no password. The Tailscale Ingress keeps it on your
tailnet and `openai-oauth-proxy/networkpolicy.yml` lets in only the Tailscale
operator's proxy pods, from the `tailscale` namespace. If your operator runs
in another namespace, change it there. Never expose port 8081 on a public
Ingress.

## 4. Check the Honcho memory plugin

Hermes ships Honcho as a catalog plugin, so the image does not include it.
`hermes-config.yml` sets `memory.provider: honcho`. When the plugin is missing,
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

Check that the agent uses the proxy and reaches Honcho:

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes config show
```

```bash
kubectl -n water-agent exec deploy/hermes-agent -- hermes honcho status
```

## Where configuration lives

| Setting | Where | Change it by |
|---------|-------|--------------|
| Model, provider, memory provider | `hermes-config.yml`, mounted at `/etc/hermes/config.yaml` | Editing the file in Git. The pod restarts on sync |
| ChatGPT sign-in | `/data/codex` on the `openai-proxy-ricky-data` PVC | The proxy's sign-in page on the tailnet (step 3) |
| Model proxy version | `images:` in `openai-oauth-proxy/kustomization.yml`, pinned by digest | Editing the digest in Git |
| Discord behavior | `env` in `deployment.yml` | Editing the file in Git |
| API keys and tokens | `externalsecret.yml`, `honcho/externalsecret.yml`, `honcho/postgres-role-secret.yml` and `openai-oauth-proxy/externalsecret.yml`, values in Bitwarden | Updating Bitwarden |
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
  `hermes-config.yml`), so users can't reach Honcho's API directly and read
  other people's memories.

## Security baseline

- `agent.disabled_toolsets` in `hermes-config.yml` removes `terminal`, `code_execution` and `file` for every Discord user and every delegated subagent.
- `terminal` and `code_execution`: a shell or Python could call honcho-api directly and read other users' memories, or run whatever a crafted message asks for.
- `file`: a read of `/proc/self/environ` would return the pod's env vars, which hold `DISCORD_BOT_TOKEN`, `API_SERVER_KEY` and `OPENAI_PROXY_API_KEY`. The ChatGPT sign-in is not in this pod: it stays in the `openai-proxy-ricky` pod.
- All other default toolsets stay on; review them before you enable new credentials or backends.

## Plugins

The `install-plugins` initContainer in `deployment.yml` installs these from the
Hermes plugin catalog (catalog names only, so each install uses the reviewed
SHA the catalog pins) into `/opt/data/plugins`. It skips a plugin whose
directory already exists. `plugins.enabled` in `hermes-config.yml` turns them on.

| Plugin (catalog name) | Directory | Config |
|-----------------------|-----------|--------|
| `manyhands` | `/opt/data/plugins/manyhands` | `plugins.entries.manyhands.settings` in `hermes-config.yml`. Roster, roles, per-person tools and budgets live in its SQLite file under `/opt/data/plugin-data/manyhands` and change only through `/many` commands |
| `agent-security-guard` | `/opt/data/plugins/agent-security-guard-plugin` | `guard.yml`, generated into the `agent-security-guard-config` ConfigMap and mounted read-only at `/etc/agent-security-guard`. Audit trail in `/opt/data/state/agent-security-guard` |

manyhands has no "ask" state here: its owner approvals go to a DM, which it
cannot reach on Discord. Honcho still owns memory, so don't grant anyone
`manyhands_remember`, `manyhands_recall` or `manyhands_share`.

### Switch the guard from monitor to autonomous-safe

`guard.yml` starts in `mode: monitor`, which only records what the guard
would have blocked. Once the audit trail looks right:

1. Change `mode: monitor` to `mode: autonomous-safe` in `guard.yml`.
2. Commit, push and sync. The ConfigMap name changes, so the pod restarts with
   the new mode.

Neither the agent nor the guard's own mode switch can change this file. To go
back, set `mode: monitor` again. Don't use the `AGENT_SECURITY_GUARD_MODE` env
var: it overrides the file.
