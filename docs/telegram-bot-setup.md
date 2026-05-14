# Telegram Bot Setup

This project uses a Telegram bot to send notifications and receive interactive user input.

## Purpose

The Telegram bot is used for:

- sending daily weather reports
- receiving job postings from the user
- returning skill analysis results
- sending workflow error alerts

## Create a Telegram Bot

1. Open Telegram.
2. Search for `BotFather`.
3. Start a chat with BotFather.
4. Use:

```text
/newbot
```

5. Choose a bot name and username.
6. BotFather will generate a bot token.

---

## Add Telegram Credential in n8n

1. Open n8n:

```text
http://localhost:5678
```

2. Go to **Credentials**.
3. Create a new **Telegram API** credential.
4. Paste the Telegram bot token.
5. Save the credential.

---

## Security Notes

The Telegram bot token must never be committed to GitHub.

Safe example:

```text
Telegram account
```

Not safe example:

```text
1234567890:ABCdef...
```

If the token is accidentally exposed, regenerate it immediately using BotFather.

---

## Chat ID

Some workflows need a Telegram chat ID to know where to send messages.

For public GitHub repositories, avoid hardcoding personal chat IDs if possible. Use an environment variable instead:

```text
{{$env.TELEGRAM_CHAT_ID}}
```

---

## Workflows Using Telegram

This project uses Telegram in:

1. **Daily Weather Telegram Assistant**
2. **Interactive Job Posting Skill Analyzer**
3. **Error Alert System**

---

## Notes

The Telegram credential is stored inside the local n8n instance and is not included directly in the exported workflow JSON files.

Before publishing the project, exported workflows should be checked to make sure they do not contain bot tokens or private URLs.

