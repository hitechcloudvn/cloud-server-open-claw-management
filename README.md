<p align="center"><img src="docs/presentation/images/banner-en.png" alt="Cloud OpenClaw Management: Run an OpenClaw AI gateway on your own VPS, without Docker, and manage it by API"></p>

# Cloud OpenClaw Management

**English** · [Tiếng Việt](README.vi.md)

An installer and a management API for [OpenClaw](https://github.com/openclaw/openclaw). The script installs Node.js 24, OpenClaw, Caddy, a firewall and fail2ban, and starts them as systemd services. After that you change providers, keys, agents and chat channels through a REST API on port 9998, or run OpenClaw commands in a web terminal.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/cloud-server-open-claw-management-en.pptx), [PDF](docs/presentation/cloud-server-open-claw-management-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What is included: One-command install; Management API; AI providers; Several agents; Chat channels; ChatGPT sign-in"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="User → Caddy → Gateway → Provider"></p>

## Install

You need a VPS with root access and a domain whose DNS record points to it.

```bash
curl -fsSL https://raw.githubusercontent.com/hitechcloudvn/cloud-server-open-claw-management/main/install.sh | \
  bash -s -- --domain claw.example.com
```

| Option | Meaning |
|---|---|
| `--domain` | Domain that points to the VPS, enables HTTPS |
| `--email` | Address for certificate notices |
| `--mgmt-key` | Key for the management API, random when omitted |

When it finishes, the script prints the pairing link, the address of the management API and its key. The pairing link approves the browser that opens it. Keep it private.

## Choose a model

```bash
MGMT_KEY=$(grep OPENCLAW_MGMT_API_KEY /opt/openclaw/.env | cut -d= -f2)
API=http://localhost:9998

curl -X PUT -H "Authorization: Bearer $MGMT_KEY" -H "Content-Type: application/json" \
  -d '{"provider":"deepseek","apiKey":"sk-..."}' $API/api/config/api-key

curl -X PUT -H "Authorization: Bearer $MGMT_KEY" -H "Content-Type: application/json" \
  -d '{"provider":"deepseek","model":"deepseek/deepseek-chat"}' $API/api/config/provider
```

`/api/providers` lists the 22 providers known to the API. For another service with an OpenAI-compatible address, use `/api/config/custom-provider`. To use a ChatGPT account, start at `/api/config/chatgpt-oauth/start`.

## Agents and channels

- `/api/channels/:name` connects `telegram`, `discord`, `slack` or `zalo`.
- `/api/agents` creates agents with their own model and key.
- `/api/bindings` decides which agent answers in which channel.

## Operate

```bash
systemctl status openclaw caddy openclaw-mgmt
journalctl -u openclaw -f
systemctl restart openclaw

curl -X POST -H "Authorization: Bearer $MGMT_KEY" $API/api/upgrade      # OpenClaw
curl -X POST -H "Authorization: Bearer $MGMT_KEY" $API/api/self-update  # management API
```

OpenClaw reads its configuration from `/opt/openclaw/config/openclaw.json`. Tokens and the domain are in `/opt/openclaw/.env`. A web terminal is available at `/terminal`.

## Architecture

```text
Internet
  |-- :80, :443 -- Caddy
  |                  |-- /login, /api/auth/*  -> management API :9998
  |                  '-- everything else      -> OpenClaw gateway :18789
  '-- :9998 ------ management API
```

| Service | Program | Port |
|---|---|---|
| `openclaw` | OpenClaw from npm | 18789 |
| `caddy` | Caddy | 80, 443 |
| `openclaw-mgmt` | `node server.js` | 9998 |

More in [Architecture.md](Architecture.md).

## Security

- Keys are 64 hexadecimal characters and are masked in API answers.
- The firewall opens SSH, 80, 443 and 9998; fail2ban watches for repeated logins.
- Ten failed logins lock an address for 15 minutes.
- Every device has to be approved before it can use the gateway.
- Port 9998 is plain HTTP. Restrict it to trusted addresses.

## Documentation

| Document | Language | Content |
|---|---|---|
| [Reference](docs/REFERENCE.md) | English | All endpoints, folders on the VPS, troubleshooting |
| [Quick start](docs/quickstart.md) | Vietnamese | First installation |
| [VPS operations](docs/quan-ly-vps.md) | Vietnamese | Daily work |
| [Configuration](docs/cau-hinh.md) | Vietnamese | All settings |
| [Channels](docs/kenh-nhan-tin.md) | Vietnamese | Telegram, Discord, Slack, Zalo |
| [Update guide](docs/update-guide.md) | Vietnamese | Upgrades |
| [API reference](docs/api-reference.md) | Vietnamese | Requests and answers |

Import [postman_collection.json](postman_collection.json) to try the API in Postman.

## Development

The management API is one Node.js server in `management-api/`. CI checks the syntax of the JavaScript and shell files and that every JSON file is valid. There is no automated test of a full installation.

## License

Source available for non-commercial use under the Pho Tue Non-Commercial Use License v1.0, see [LICENSE](LICENSE). Commercial use requires written permission. OpenClaw is a separate project with its own licence.

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
