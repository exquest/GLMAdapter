# GLMAdapter

Run **Together AI models** — **GLM-5.2** (Z.AI's 744B reasoning model, FP8),
**GLM-5.3** (Z.AI's current flagship, 1M context, same price as GLM-5.2),
**GLM-5.3-Flash** (Z.AI's 320B-A18B multimodal reasoning model, 1M context, ~1/10th
GLM-5.2's price) and **Kimi-K3**
(Moonshot AI, 1M context) — behind one local
[LiteLLM](https://docs.litellm.ai/) proxy, so **any OpenAI-compatible client**
*and* **Claude Code** can use them, with your Together key kept in the OS
secret store and never written to disk. One proxy, one key, N models: clients
pick by model name (`glm-5.2`, `glm-5.3`, `glm-5.3-flash`, `kimi-k3`).

Nine more Together routes were added on 2026-11-18: DeepSeek's two flash tiers,
Qwen3.7-Plus and Qwen3.5-9B, MiniMax-M3, Inkling, Muse Glimmer 30B, GPT-OSS 120B
and Tev1-4B. Five more were added on 2026-12-30: Kimi-K3.1-Pro, the dated 1214
build of DeepSeek-V4.1-Flash, MiniMax-M3.1-Flash, Inkling 2 Small and Qwen4-Max.
Six routes were retired the same day, because Together no longer serves their
models. [All routes](#all-routes) lists every name the proxy answers to, and
[Retired routes](#retired-routes) the ones it has stopped answering to.

```
OpenAI clients (codex, aider, scripts) ──► http://localhost:4000/v1  ─┐
                                                                      ├─► LiteLLM ─► Together AI (glm-5.2 · glm-5.3 · glm-5.3-flash · kimi-k3)
Claude Code (`glm` / `kimi` commands)  ──► Anthropic-format ─────────┘
```

Battle-tested facts baked into this setup:

| Fact | Value |
|---|---|
| Models | `zai-org/GLM-5.2` (FP8 — best available serverless precision) · `zai-org/GLM-5.3` · `zai-org/GLM-5.3-Flash` · `moonshotai/Kimi-K3` |
| Context / max output | GLM-5.2: 256K / 131,072 tokens · GLM-5.3: 1M context · GLM-5.3-Flash: 1M context · Kimi-K3: 1M context (Together catalog) |
| Pricing (per 1M) | GLM-5.2: $1.40 in ($0.26 cached) / $4.40 out · GLM-5.3: $1.40 in / $4.40 out · GLM-5.3-Flash: $0.15 in ($0.03 cached) / $0.50 out · Kimi-K3: $3 in ($0.30 cached) / $15 out (Together catalog, 2026-09-08) |
| Reasoning models | Spend completion tokens on reasoning **before** the answer — small `max_tokens` returns *empty* content. Config defaults: 4096 (GLM-5.2), 16384 (GLM-5.3, GLM-5.3-Flash), 32768 (Kimi-K3). GLM-5.3 and GLM-5.3-Flash honour `reasoning_effort: low\|high\|max` (default max; verified to suppress reasoning at `low`) — allowed through via `allowed_openai_params`. |
| Claude Code compat | Text ✅ and agentic tool-use ✅ through LiteLLM's OpenAI→Anthropic translation (verified on GLM-5.2; note: the same translation *crashes* on DeepInfra FP4 — stick with Together) |
| Anthropic endpoint | Together has **none** (`/v1/messages` → 404). The proxy provides it. |

## All routes

A client picks a model by the name in the first column. A route costs nothing
until a client asks for it.

| Client asks for | Together model | Context | List price per 1M tokens, in / out (date recorded) |
|---|---|---|---|
| `glm-5.2` | `zai-org/GLM-5.2` | 256K | $1.40 / $4.40 (2026-09-08) |
| `glm-5.3` | `zai-org/GLM-5.3` | 1M | $1.40 / $4.40 (2026-09-08) |
| `glm-5.3-flash` | `zai-org/GLM-5.3-Flash` | 1M | $0.15 / $0.50 (2026-09-08) |
| `kimi-k3` | `moonshotai/Kimi-K3` | 1M | $3 / $15 (2026-09-08) |
| `deepseek-v4.1-flash` | `deepseek-ai/DeepSeek-V4.1-Flash` | 1M | $0.30 / $1.20 (2026-09-25) |
| `qwen3.7-plus` | `Qwen/Qwen3.7-Plus` | 1M | $0.32 / $1.28 (2026-10-14) |
| `qwen3.5-9b` | `Qwen/Qwen3.5-9B` | 256K | $0.17 / $0.25 (2026-09-25) |
| `muse-glimmer-30b` | `meta-models/Muse-Glimmer-30B` | 128K | $0.35 / $1.50 (2026-09-25) |
| `kimi-k3.1-pro` | `moonshotai/Kimi-K3.1-Pro` | 1M | $2.00 / $10.00 (2026-12-20) |
| `deepseek-v4.1-flash-1214` | `deepseek-ai/DeepSeek-V4.1-Flash-1214` | not recorded | $0.24 / $0.96 (2026-12-20) |
| `minimax-m3.1-flash` | `MiniMaxAI/MiniMax-M3.1-Flash` | 1M | $0.15 / $0.60 (2026-12-20) |
| `inkling-2-small` | `thinkingmachines/Inkling-2-Small` | not recorded | $0.30 / $1.00 (2026-12-20) |
| `qwen4-max` | `Qwen/Qwen4-Max` | 1M | $1.05 / $3.15 (2026-11-21) |

The prices are what Together listed on the date shown, not a live quote: check
the catalog before you rely on one. `qwen3.7-plus` and `qwen4-max` are served as
a stream only, so send `"stream": true`.

Two pricier Qwen tiers (`qwen3.8-flash`, `qwen3.7-max`) sit in
`litellm.config.yaml` commented out. Uncomment one and restart to serve it. Both
answered a streaming request on 2026-12-30.

**After you pull a config change, restart the proxy**, or it keeps serving the
old list: re-run `./install-service.sh` if you use the always-on service, or
stop `./run.sh` with Ctrl-C and start it again. Then check what is served:

```bash
curl -s http://localhost:4000/v1/models -H "Authorization: Bearer sk-anything"
```

### Retired routes

The proxy served these names until 2026-12-30. Together no longer serves the
models behind them, so their stanzas are commented out in `litellm.config.yaml`
and the proxy has stopped listing them.

| Name | Together model | What Together answered on 2026-12-30 |
|---|---|---|
| `deepseek-v4-pro` | `deepseek-ai/DeepSeek-V4-Pro-0813` | 404 `Model not found` |
| `deepseek-v4-flash` | `deepseek-ai/DeepSeek-V4-Flash-0731` | 400 `Endpoint has no deployments configured for routing` |
| `minimax-m3` | `MiniMaxAI/MiniMax-M3` | 400 `Endpoint has no deployments configured for routing` |
| `inkling` | `thinkingmachines/Inkling` | 404 `Model not found` |
| `gpt-oss-120b` | `openai/gpt-oss-120b` | 404 `Model not found` |
| `tev1-4b` | `together/Tev1-4B-experimental` | 404 `Model not found` |
| `qwen3.8-2.4t` (was off by default) | `Qwen/Qwen3.8-2.4T-A95B` | 404 `Model not found` |

A client that still asks for one of these names now gets `Invalid model name`
from the proxy. The nearest current routes are `minimax-m3.1-flash` for
`minimax-m3`, `inkling-2-small` for `inkling`, `deepseek-v4.1-flash-1214` for
`deepseek-v4-flash` and `qwen4-max` for `qwen3.8-2.4t`.

## Prerequisites

- Python 3.10+ and `pip install 'litellm[proxy]'`
- A [Together AI](https://api.together.ai/) account + API key
- Optional, for the `glm` command: [Claude Code](https://claude.com/claude-code)
  (`npm install -g @anthropic-ai/claude-code`)

## Quickstart

```bash
git clone https://github.com/exquest/GLMAdapter.git && cd GLMAdapter

# 1. Store your Together key in the OS secret store (preferred — never on disk)
#    macOS:
security add-generic-password -U -s TOGETHER_API_KEY -a "$USER" -w 'YOUR_KEY'
#    Linux (libsecret / GNOME Keyring):
echo -n 'YOUR_KEY' | secret-tool store --label='Together AI' service TOGETHER_API_KEY
#    Fallback (headless boxes): cp .env.example .env  # then edit — .env is gitignored

# 2. Start the proxy
./run.sh                      # serves http://localhost:4000  (GLM_PORT=4123 ./run.sh to change)

# 3. Test it
curl -s http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer sk-anything" -H "Content-Type: application/json" \
  -d '{"model":"glm-5.2","messages":[{"role":"user","content":"hi"}],"max_tokens":512}'
```

Any OpenAI-compatible tool works by pointing its base URL at
`http://localhost:4000/v1` with any bearer token (e.g. `sk-anything`) —
the proxy holds the real key; clients never see it.

## Claude Code on GLM-5.2

Add the helpers to your shell (zsh or bash):

```bash
echo "source $(pwd)/shell/glm.sh" >> ~/.zshrc   # or ~/.bashrc
source ~/.zshrc
```

Then:

```bash
glm "explain FP8 quantization in two sentences"   # text
glm --allowedTools Bash -p "use Bash to count files here"   # agentic tool-use
glm-health                                        # full stack check, incl. live generation
```

`glm` scopes `ANTHROPIC_BASE_URL`/`ANTHROPIC_API_KEY` to that one invocation —
your normal `claude` keeps using your real account. (Claude Code prints a
one-line "connectors are disabled" warning under `glm`; that's this scoping
working as intended.)

## Always-on service

```bash
./install-service.sh
```

- **macOS** → launchd LaunchAgent `com.glmadapter.litellm` (starts at login,
  self-heals via KeepAlive, logs to `proxy.log`). Runs in your GUI session, so
  it can read the Keychain.
- **Linux** → systemd user unit `glmadapter-litellm` (`Restart=always`,
  logs via `journalctl --user -u glmadapter-litellm`). Uses libsecret if your
  login unlocks the keyring; otherwise use the `.env` fallback.

Re-run the script any time — it re-renders and restarts.

## Rotating the key

Nothing on disk depends on the key's value, so rotation is two commands:

```bash
# macOS
security add-generic-password -U -s TOGETHER_API_KEY -a "$USER" -w 'NEW_KEY'
launchctl kickstart -k gui/$(id -u)/com.glmadapter.litellm

# Linux
echo -n 'NEW_KEY' | secret-tool store --label='Together AI' service TOGETHER_API_KEY
systemctl --user restart glmadapter-litellm
```

## Security notes

- The key lives **only** in the OS secret store (or an untracked `.env` as a
  last resort). It is never inlined in configs, logs, or commits —
  `litellm.config.yaml` uses `os.environ/` indirection and `.gitignore`
  blocks `.env`/`*.log`.
- The proxy sets no `master_key`, so it accepts any bearer **on localhost**.
  Don't expose port 4000 beyond your machine without setting
  `general_settings.master_key` in `litellm.config.yaml`.
- If a key ever leaks, **rotate it at Together** — don't try to scrub git
  history.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Reply has empty `content` | Reasoning model ate the budget — raise `max_tokens` (config default 4096 is safe) |
| `litellm: command not found` under the service | The installer bakes your litellm path into the service; re-run `./install-service.sh` after moving Python envs |
| `TOGETHER_API_KEY not found` | Store the key (see Quickstart step 1); on Linux, `secret-tool` needs an unlocked keyring |
| Port 4000 busy | `GLM_PORT=4123 ./run.sh` and `export GLM_PORT=4123` before using `glm`/`glm-health` |
| Claude Code errors mid-tool-use | Make sure the model is Together (`together_ai/…`) — DeepInfra FP4 breaks the OpenAI→Anthropic translation |
| `Endpoint has no deployments configured for routing` | Together is not serving that model serverless; nothing to fix locally, and it can be permanent. `minimax-m3` answered this on 2026-11-18 and was still answering it on 2026-12-30, when the route was retired. Use another route |
| `Model not found` (404) from Together | Together has removed the model. See [Retired routes](#retired-routes) |
| `Invalid model name` from the proxy | The proxy has no route by that name. Check the list with the `curl` under [All routes](#all-routes); if the name is in [Retired routes](#retired-routes), ask for a current one. If you just pulled a config change, restart the proxy |

## License

[MIT](LICENSE)
