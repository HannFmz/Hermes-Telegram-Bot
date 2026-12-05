# Hermes-Telegram-Bot

Welcome to my repo, I'm just showing you my process of setting up Hermes Telegram Bot

A personal assistant on Telegram, running [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/docker) in Docker with Claude Haiku 5.5 on a prepaid API key (US$5 a month cap).

- **[SETUP-RECORD.md](SETUP-RECORD.md)**: the full setup record (requirements, every step and command, problems and fixes, cost, security, next steps).
- **[docker-compose.yml](docker-compose.yml)**: starts the bot gateway, same as the `docker run` command in step 5.

## Run it

The settings, API key and bot token live in the `hermes-data` Docker volume, never in this repo. Do the setup wizard first (steps 1 to 5 of the record), then:

```powershell
docker compose up -d
```

If a container named `hermes` already exists from `docker run`, remove it first with `docker rm -f hermes` (the volume and its settings stay).
