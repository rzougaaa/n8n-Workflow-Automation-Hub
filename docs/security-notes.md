# Security Notes

This project is designed as a local development and portfolio project, but secure credential handling is still important.

---

## Secrets Are Not Committed

The following secrets should never be committed to GitHub:

- Telegram bot token
- personal Telegram chat ID
- local n8n credential database
- ngrok URLs if they are temporary/private
- local `.env` file

---

## Gitignore Protection

The project uses `.gitignore` to exclude sensitive and local files.

Important ignored files and folders:

    n8n_data/
    .env
    .vscode/
    .idea/
    .DS_Store
    Thumbs.db

The `n8n_data/` folder contains local n8n data, including credentials and execution history. It must not be pushed to GitHub.

---

## Environment Variables

The public repository should use `.env.example` to show required configuration without exposing real values.

Example:

    N8N_PORT=5678
    WEBHOOK_URL=https://your-ngrok-url.ngrok-free.app/
    GENERIC_TIMEZONE=Europe/Berlin
    TELEGRAM_CHAT_ID=your_telegram_chat_id

The real `.env` file should stay local.

---

## Telegram Token Safety

The Telegram bot token must never appear in:

- workflow JSON exports
- README files
- screenshots
- Git commit history
- public GitHub issues or comments

If the token is accidentally exposed, it should be regenerated immediately using BotFather.

---

## Workflow Export Check

Before pushing to GitHub, exported workflow files should be checked for secrets.

Recommended checks:

    grep -R "api.telegram.org" workflows/
    grep -R -E "[0-9]{8,12}:[A-Za-z0-9_-]{30,}" workflows/

If these commands print a Telegram token, the token must be removed before committing.

---

## Screenshots

Screenshots should be checked before publishing.

Avoid showing:

- Telegram bot tokens
- personal private messages
- private API keys
- sensitive URLs
- private credentials

---

## Local Development Note

This project runs locally with Docker and uses ngrok for webhook testing.

For a production deployment, n8n should be hosted on a server with a stable HTTPS domain and proper access control.
