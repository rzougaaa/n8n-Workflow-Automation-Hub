# Setup Guide

This project is a self-hosted n8n workflow automation hub running locally with Docker.

## Requirements

- Docker Desktop
- WSL / Ubuntu
- Git
- n8n
- Telegram bot
- ngrok for public webhook testing

## Project Structure

```text
n8n-ai-workflow-automation/
├── workflows/
├── docs/
├── screenshots/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

---

## Start n8n

From the project folder, run:

```bash
cd ~/n8n-ai-workflow-automation
docker compose up -d
```

Then open n8n in the browser:

```text
http://localhost:5678
```

---

## Stop n8n

To stop the running n8n container:

```bash
docker compose down
```

---

## Check Running Containers

To check if n8n is running:

```bash
docker ps
```

or:

```bash
docker compose ps
```

---

## Workflows Included

This project contains three main workflows:

1. **Daily Weather Telegram Assistant**

   A scheduled workflow that calls the Open-Meteo API, formats the weather data with a JavaScript Code node, and sends a daily Telegram weather report.

2. **Interactive Job Posting Skill Analyzer**

   An interactive Telegram workflow where the user sends a job posting to the bot. The workflow analyzes the text, detects technical and soft skills, estimates the fit level, and sends a structured response.

3. **Error Alert System**

   A monitoring workflow that sends a Telegram alert when configured workflows fail. It reports the workflow name, failed node, error message, execution ID, and time.

---

## Exported Workflows

The exported n8n workflows are stored in:

```text
workflows/
```

The workflow files are:

```text
daily-weather-telegram-assistant.json
interactive-job-posting-skill-analyzer.json
error-alert-system.json
```

These JSON files can be imported into another n8n instance.

---

## Screenshots

Screenshots are stored in:

```text
screenshots/
```

They show the n8n dashboard, workflow structures, Telegram outputs, and error alert examples.

---

## Notes

This project is intended as a local development and portfolio project.

Secrets such as Telegram bot tokens and local n8n data are not committed to GitHub. Sensitive files are excluded using `.gitignore`.
