# Hermes observer profile

This folder lets a [Hermes Agent](https://hermesagent.com/docs) deployment reuse the homelab-assistant agent, skills and MCP intent. The Copilot plugin does not load anything from this folder.

A downstream deployment vendors these files at a pinned commit and runs Hermes as an observer-only Q&A bot.

## Files

| File | Source | Purpose |
| --- | --- | --- |
| `SOUL.md` | Generated | Hermes persona. Built from `observer-overlay.md`, each skill's frontmatter and selected sections of `../com.github.copilot/agents/homelab-assistant.agent.md`. |
| `skills.txt` | Generated | One skill name per line, one for each `../skills/<name>/SKILL.md`. |
| `mcp.json` | Hand-maintained | MCP server intent: pinned source, read-only tool filter, credential env var names. No hosts, URLs, tokens or secret values. |
| `observer-overlay.md` | Hand-maintained | Observer-only rules placed first in `SOUL.md`. |

Do not edit the generated files. Edit the agent, a skill or `observer-overlay.md`, then run:

```shell
python3 scripts/build-hermes-profile.py
```

CI runs `python3 scripts/build-hermes-profile.py --check` and fails when a generated file is stale, when `mcp.json` contains a forbidden key (such as `host`, `url`, `env` or `token`) or an IPv4 address, or when a server in `.github/copilot/mcp.json.example` is missing from `mcp.json`. The check does not detect hostnames or tokens placed in free-text fields, so review those by hand.

## What the generator keeps

`SOUL.md` starts with the observer-only rules from `observer-overlay.md`: Hermes may recommend changes but never applies them, uses only read-only tools, never handles credentials and keeps TLS certificate verification on. The generator then adds a knowledge-area list built from each skill's frontmatter (the same source as `skills.txt`), the agent's MCP TLS and credential rules, and the agent's Homelab Philosophy, Guidelines and Philosophy, Security Mindset and Your Boundaries sections.

It leaves out orchestration, dispatch and write workflows. It fails if the agent drops its no-mutation, TLS or credential rules, if the generated `SOUL.md` loses any observer rule from the overlay, if the persona would contain dispatch or "explicitly request" wording, or if `SOUL.md` exceeds 12,000 bytes.

## How a change reaches Hermes

1. Edit the agent, add a skill under `../skills/`, or add an MCP server to `mcp.json` here. MCP entries are added by hand on purpose: they record read-only intent separately from any Copilot MCP configuration.
2. Run the generator and open a pull request. CI must pass.
3. After merge, bump the pinned commit in the downstream deployment and add any new skill or MCP server to its allowlist.
4. Roll the updated deployment out to the Hermes host.

The downstream deployment keeps its own allowlist of skills, MCP servers, egress IP addresses and credentials. Nothing in this repository grants Hermes new network, credential or write access by itself. A new MCP server here is only a request until the deployment allows it.

Hermes loads each `SKILL.md` as written. Some contain write examples (for example `nextdns` API calls) or a Subagent Mode section; the observer rules at the top of `SOUL.md` override them, and the deployment's skill allowlist should leave out or review skills that are mostly about making changes.

Read-only access must come from read-only accounts and API roles. A tool filter alone cannot enforce it, because some servers expose generic tools.

### UniFi meta-tools

The pinned `unifi-network-mcp` 0.62.2 exposes `unifi_tool_index`, `unifi_read`, `unifi_change`, `unifi_disrupt` and `unifi_load_tools`. `mcp.json` lists `unifi_tool_index` and `unifi_read` under `required_tools` and `tools.include`, and excludes `unifi_change`, `unifi_disrupt` and `unifi_load_tools`. `unifi_read` runs another tool by name but refuses any tool whose registered effect is not read; a read-only UniFi account is still the enforcement. The generator fails if a required tool is missing from `tools.include` or if a tool is both included and excluded.

## Mapping to Hermes configuration

These Hermes behaviors are documented:

- `SOUL.md` is loaded only from `HERMES_HOME` and is the first part of the system prompt. Hermes scans and truncates it. See [Personality and SOUL.md](https://hermesagent.com/docs/user-guide/features/personality).
- Skills use the agentskills.io `SKILL.md` format. Hermes reads `~/.hermes/skills/` and any `skills.external_dirs` in `config.yaml`. See [Skills System](https://hermesagent.com/docs/user-guide/features/skills).
- MCP servers go under `mcp_servers.<name>` in `config.yaml`, with `command`, `args` and `env` for stdio servers, `tools.include` and `tools.exclude` filters and `ssl_verify`. `${VAR}` substitution applies to `command`, `args`, `url` and `headers`. See [MCP config reference](https://hermesagent.com/docs/reference/mcp-config-reference).

Needs verification:

- The byte limit at which Hermes truncates `SOUL.md`.
- Whether `${VAR}` substitution applies inside an MCP server's `env` mapping.
- Whether `tools.include` accepts glob patterns such as `pve_get_*`. The docs describe globs only for `tools.exclude`.
- Each entry under `needs_verification` in `mcp.json`, including the Proxmox credential env var names, and whether `unifi_read` reaches only read tools.

`mcp.json` uses a top-level `servers` object, not `mcpServers`, so it cannot be mistaken for a Copilot MCP configuration.
