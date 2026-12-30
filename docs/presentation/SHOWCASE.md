<p align="center"><img src="images/banner-en.png" alt="Cloud OpenClaw Management"></p>

# Cloud OpenClaw Management: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Run an OpenClaw AI gateway on your own VPS, without Docker, and manage it by API.

Download: [PowerPoint](cloud-server-open-claw-management-en.pptx) · [PDF](cloud-server-open-claw-management-en.pdf)

## What it saves you

| Before | With this project |
| --- | --- |
| Installing Node, OpenClaw, a proxy and a firewall one by one | One command with your domain name |
| Certificates fail and nobody knows why | Checks for DNS, ports and the certificate issuer |
| Editing JSON files over SSH to change a model | API calls for providers, keys, agents and channels |

## What is included

<img src="images/features-en.png" alt="One-command install; Management API; AI providers; Several agents; Chat channels; ChatGPT sign-in">

## What happens to a request

<img src="images/flow-en.png" alt="User → Caddy → Gateway → Provider">

## What is in the repository

| Part | What it does |
| --- | --- |
| install.sh, installv2.sh | Installers for a new VPS |
| bootstrap.sh | First-boot script |
| management-api/ | Node.js server behind port 9998 |
| config/ | Provider and channel templates |
| docs/, Architecture.md | Guides, mostly in Vietnamese, and design notes |
| postman_collection.json | API requests for Postman |
| version.json | Version of the management part |

## Set up a server

1. Point the DNS record of your domain to the VPS
2. Run install.sh with --domain
3. Open the pairing link that the script prints
4. Choose a provider and set its API key

```bash
# on your VPS, as root
curl -fsSLO https://raw.githubusercontent.com/hitechcloudvn/\
cloud-server-open-claw-management/main/install.sh
bash install.sh --domain claw.example.com

# afterwards
systemctl status openclaw caddy openclaw-mgmt
curl -H "Authorization: Bearer $MGMT_KEY" \
  http://localhost:9998/api/status
```

## Check these first

- **Management port uses HTTP.** Allow port 9998 only from your own addresses, or use a VPN
- **Tokens appear in links.** Do not share the pairing link; it contains the gateway token
- **Non-commercial licence.** Commercial use needs written permission
- **OpenClaw changes quickly.** Read the update guide before you upgrade a live server

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](cloud-server-open-claw-management-en.pdf)
