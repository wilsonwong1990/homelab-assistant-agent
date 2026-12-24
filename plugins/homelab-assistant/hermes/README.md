# Hermes observer profile

This folder lets a [Hermes Agent](https://hermesagent.com/docs) deployment reuse the homelab-assistant agent, skills and MCP intent. The Copilot plugin does not load anything from this folder.

A downstream deployment vendors these files at a pinned commit and runs Hermes as an observer-only Q&A bot.

## Files

| File | Source | Purpose |
| --- | --- | --- |
| `SOUL.md` | Generated | Hermes persona. Built from `observer-overlay.md`, each skill's frontmatter and selected sections of `../com.github.copilot/agents/homelab-assistant.agent.md`. |
| `skills.txt` | Generated | One skill name per line, one for each `../skills/<name>/SKILL.md`. |
| `mcp.json` | Hand-maintained | MCP server intent: pinned source, exact read-only tool names, required safety settings and credential env var names. No hosts, URLs, tokens or secret values. |
| `observer-overlay.md` | Hand-maintained | Observer-only rules placed first in `SOUL.md`. |

Do not edit the generated files. Edit the agent, a skill or `observer-overlay.md`, then run:

```shell
python3 scripts/build-hermes-profile.py
```

CI runs `python3 scripts/build-hermes-profile.py --check` and fails when a generated file is stale, when `mcp.json` contains a forbidden key (such as `host`, `url`, `env` or `token`) or an IPv4 address in a key or value, or when a server in `.github/copilot/mcp.json.example` is missing from `mcp.json`. It also fails on a source without its repository or package name and pin, a `tools.include` that is not a non-empty list of exact tool names (globs are rejected), a malformed `tools.exclude`, `required_tools` or `env_names` group, or a `required_settings` value other than `"true"` or `"false"`. The check does not detect hostnames or tokens placed in free-text fields, so review those by hand.

`advisory_servers` records intent for in-repo bridges that need separate downstream launch configuration; it gets the manifest-wide forbidden-key and IPv4 checks, but not the `servers` schema checks.

## What the generator keeps

`SOUL.md` starts with the observer-only rules from `observer-overlay.md`: Hermes may recommend changes but never applies them, uses only read-only tools, never handles credentials and keeps TLS certificate verification on. The generator then adds a knowledge-area list built from each skill's frontmatter (the same source as `skills.txt`), the agent's MCP TLS and credential rules, and the agent's Homelab Philosophy, Guidelines and Philosophy, Security Mindset and Your Boundaries sections.

It leaves out orchestration, dispatch and write workflows. It fails if the agent drops its no-mutation, TLS or credential rules, if `observer-overlay.md` loses any of its observer rules (including stopping at a recommendation when a write is needed), if the persona would contain dispatch or "explicitly request" wording, or if `SOUL.md` exceeds 12,000 bytes.

## How a change reaches Hermes

1. Edit the agent, add a skill under `../skills/`, or add an MCP server to `mcp.json` here. MCP entries are added by hand on purpose: they record read-only intent separately from any Copilot MCP configuration.
2. Run the generator and open a pull request. CI must pass.
3. After merge, bump the pinned commit in the downstream deployment and add any new skill or MCP server to its allowlist.
4. Restrict Hermes's built-in tools as well as MCP servers. The default platform toolsets (for example [`hermes-discord` at revision `036cbdf`](https://github.com/hermes-agent-org/hermes/blob/036cbdfa0a3158454a0a2a7a7388cf70353326b4/toolsets.py#L31-L294)) include terminal, file, code execution and delegation tools. Set `platform_toolsets` for each interface the deployment uses to a read-only allowlist, which may need to be empty (Needs verification: see below).
5. Set each server's `required_settings` from `mcp.json` in the deployment's environment.
6. Roll the updated deployment out to the Hermes host, then list the effective tools on each deployed interface and confirm that only read-only tools remain.

`SOUL.md` guides the agent but cannot restrict its permissions. The deployment's tool allowlists, accounts and network policy do.

The downstream deployment keeps its own allowlist of skills, MCP servers, egress IP addresses and credentials. Nothing in this repository grants Hermes new network, credential or write access by itself. A new MCP server here is only a request until the deployment allows it.

Hermes loads each `SKILL.md` as written. Some contain write examples (for example `nextdns` API calls) or a Subagent Mode section; the observer rules at the top of `SOUL.md` override them, and the deployment's skill allowlist should leave out or review skills that are mostly about making changes.

Read-only access must come from read-only accounts and API roles. A tool filter alone cannot enforce it, because some servers expose generic tools.

### Server settings

Hermes's `ssl_verify` applies to remote MCP connections, not to how a stdio server connects to its controller, so `tls_verify: true` in `mcp.json` records intent only. `required_settings` lists the environment settings that put each server in its safe mode:

- `proxmox-mcp`: `PROXMOX_READ_ONLY=true` hides and blocks every non-GET tool, and `PROXMOX_ALLOW_SELF_SIGNED=false` keeps certificate verification on (use `PROXMOX_CA_CERT` for a private CA). The server exits unless `PROXMOX_HOST`, `PROXMOX_TOKEN_ID` and `PROXMOX_TOKEN_SECRET` are set. Use a token with a read-only role; `PROXMOX_READ_ONLY` is an extra guard. `tools.include` lists the 20 GET-only tools at the pinned commit.
- `unifi-network`: 0.62.2 [defaults certificate verification to off](https://github.com/sirkirby/unifi-mcp/blob/network/v0.62.2/apps/network/README.md#L130-L137). Set `UNIFI_NETWORK_VERIFY_SSL=true` and make the controller certificate trusted by the server before enabling it.

### UniFi meta-tools

The pinned `unifi-network-mcp` 0.62.2 exposes `unifi_tool_index`, `unifi_read`, `unifi_change`, `unifi_disrupt` and `unifi_load_tools`. `mcp.json` lists `unifi_tool_index` and `unifi_read` under `required_tools` and `tools.include`, and excludes `unifi_change`, `unifi_disrupt` and `unifi_load_tools`. `unifi_read` runs another tool by name but refuses any tool whose registered effect is not read; a read-only UniFi account is still the enforcement. The generator fails if a required tool is missing from `tools.include` or if a tool is both included and excluded.

## Mapping to Hermes configuration

These Hermes behaviors are documented:

- `SOUL.md` is loaded only from `HERMES_HOME` and is the first part of the system prompt. Hermes scans and truncates it. See [Personality and SOUL.md](https://hermesagent.com/docs/user-guide/features/personality).
- Skills use the agentskills.io `SKILL.md` format. Hermes reads `~/.hermes/skills/` and any `skills.external_dirs` in `config.yaml`. See [Skills System](https://hermesagent.com/docs/user-guide/features/skills).
- MCP servers go under `mcp_servers.<name>` in `config.yaml`, with `command`, `args` and `env` for stdio servers, `tools.include` and `tools.exclude` filters and `ssl_verify` for remote servers. At [revision `036cbdf`](https://github.com/hermes-agent-org/hermes/blob/036cbdfa0a3158454a0a2a7a7388cf70353326b4/tools/mcp_tool.py#L1656-L1766) both filters match exact tool names, and a filter that is not a string or list is ignored, which registers every tool. `${VAR}` substitution applies to `command`, `args`, `url` and `headers`. See [MCP config reference](https://hermesagent.com/docs/reference/mcp-config-reference).

Needs verification:

- The byte limit at which Hermes truncates `SOUL.md`.
- Whether `${VAR}` substitution applies inside an MCP server's `env` mapping.
- Whether `platform_toolsets` also limits MCP tools, or only built-in toolsets.
- The value format of `platform_toolsets`, which built-in toolsets have no write, terminal, code-execution or delegation tools, and the command that lists a deployed interface's effective tools.
- Each entry under `needs_verification` in `mcp.json`, including whether `unifi_read` reaches only read tools.

`mcp.json` uses a top-level `servers` object, not `mcpServers`, so it cannot be mistaken for a Copilot MCP configuration.
