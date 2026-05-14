# Self-Hosted n8n Workflow Automation Hub

A self-hosted workflow automation hub built with n8n, Docker, Telegram, API integrations, JavaScript Code nodes, webhooks, and error monitoring.

This project was created as a portfolio project to demonstrate practical workflow automation skills using real tools and real use cases.

---

## Status

Completed local portfolio version.

The project includes exported workflows, documentation, screenshots, and security checks. The interactive Telegram workflow uses ngrok for local webhook testing.

---

## Project Overview

This automation hub contains three workflows:

1. Daily Weather Telegram Assistant
2. Interactive Job Posting Skill Analyzer
3. Error Alert System

Together, they demonstrate scheduled automation, interactive bot workflows, API integration, JavaScript-based data processing, webhook handling, and monitoring.

---

## Why This Project Matters

Many business processes involve repetitive manual tasks such as checking information, processing text, sending notifications, and monitoring failures.

This project demonstrates how these tasks can be automated with a self-hosted workflow automation system. It combines scheduled automations, interactive bot workflows, API integrations, and error monitoring in one Docker-based setup.

---

## Tech Stack

- n8n
- Docker
- Docker Compose
- Telegram Bot API
- Open-Meteo API
- JavaScript Code nodes
- ngrok
- Git / GitHub
- WSL / Ubuntu

---

## Features

### Daily Weather Telegram Assistant

A scheduled workflow that retrieves current weather data from the Open-Meteo API and sends a structured Telegram report.

It includes:

- city
- time
- weather condition
- temperature
- humidity
- precipitation
- wind speed
- smart recommendation
- risk level

---

### Interactive Job Posting Skill Analyzer

An interactive Telegram bot workflow where the user sends a job posting and receives an automatic skill analysis.

The workflow detects skills in categories such as:

- Programming
- Data and BI
- Databases
- Automation and DevOps
- Web and Backend
- Soft Skills

The response includes:

- detected skills
- skill categories
- strongest matching areas
- fit estimation
- recommendation

---

### Error Alert System

A monitoring workflow that sends Telegram alerts when configured workflows fail.

The alert includes:

- workflow name
- failed node
- error message
- execution ID
- time

This adds a reliability and monitoring layer to the automation hub.

---

## Project Structure

    n8n-ai-workflow-automation/
    ├── workflows/
    │   ├── daily-weather-telegram-assistant.json
    │   ├── interactive-job-posting-skill-analyzer.json
    │   └── error-alert-system.json
    ├── docs/
    │   ├── setup.md
    │   ├── telegram-bot-setup.md
    │   ├── tunnel-setup.md
    │   ├── workflow-explanations.md
    │   └── security-notes.md
    ├── screenshots/
    ├── docker-compose.yml
    ├── .env.example
    ├── .gitignore
    └── README.md

---

## Setup

Start n8n locally:

    docker compose up -d

Open n8n:

    http://localhost:5678

Stop n8n:

    docker compose down

More details are available in:

    docs/setup.md

---

## Telegram Bot Setup

This project uses a Telegram bot for sending notifications and receiving user input.

Telegram is used for:

- weather reports
- job posting input
- skill analysis output
- error alerts

More details are available in:

    docs/telegram-bot-setup.md

---

## Webhook / Tunnel Setup

The interactive Telegram workflow requires a public HTTPS webhook URL.

For local development, this project uses ngrok:

    ngrok http 5678

The generated HTTPS URL is configured in docker-compose.yml as WEBHOOK_URL.

More details are available in:

    docs/tunnel-setup.md

---

## Screenshots

### n8n Dashboard

![n8n Dashboard](screenshots/n8n-dashboard.png)

### Daily Weather Workflow

![Daily Weather Workflow](screenshots/weather-workflow.png)

### Daily Weather Telegram Output

![Daily Weather Telegram Output](screenshots/weather-telegram-output.png)

### Job Analyzer Workflow

![Job Analyzer Workflow](screenshots/job-analyzer-workflow.png)

### Job Analyzer Telegram Output

![Job Analyzer Telegram Output 1](screenshots/job-analyzer-telegram-input-output-1.png)

![Job Analyzer Telegram Output 2](screenshots/job-analyzer-telegram-input-output-2.png)

### Error Alert Workflow

![Error Alert Workflow](screenshots/error-alert-workflow.png)

### Error Alert Telegram Output

![Error Alert Telegram Output](screenshots/error-alert-telegram-output.png)

---

## Security

Secrets are not committed to this repository.

The project excludes local n8n data and environment files using .gitignore.

Important sensitive data that must not be committed:

- Telegram bot token
- local .env file
- n8n credential database
- private API keys
- private screenshots

Before publishing, workflow exports should be checked for secrets.

Recommended checks:

    grep -R "api.telegram.org" workflows/
    grep -R -E "[0-9]{8,12}:[A-Za-z0-9_-]{30,}" workflows/

More details are available in:

    docs/security-notes.md

---

## Workflow Exports

The exported n8n workflow JSON files are stored in:

    workflows/

They can be imported into another n8n instance.

---

## Documentation

Additional documentation is available in the docs folder:

- setup.md
- telegram-bot-setup.md
- tunnel-setup.md
- workflow-explanations.md
- security-notes.md

---

## What I Learned

While building this project, I practiced:

- designing automation workflows from real use cases
- connecting external APIs with n8n
- handling Telegram bot webhooks in a local Docker setup
- using JavaScript Code nodes for data transformation
- debugging webhook and Docker configuration issues
- documenting setup, security, and workflow behavior for public GitHub usage

---

## Portfolio Value

This project demonstrates:

- building and running a self-hosted automation system
- working with Docker and Docker Compose
- integrating external APIs
- building Telegram bot workflows
- processing text with JavaScript Code nodes
- handling webhooks with ngrok
- monitoring failed workflows with error alerts
- documenting and securing a GitHub portfolio project

---

## CV Description

n8n Workflow Automation Hub | n8n, Docker, JavaScript, Telegram API

- Built a self-hosted automation hub with n8n and Docker for scheduled workflows, API integrations, and Telegram bot notifications.
- Developed workflows for daily weather recommendations, interactive job posting skill analysis, and automated error monitoring.
- Used JavaScript Code nodes to transform API and text data into structured summaries, recommendations, and alerts.
- Documented workflow exports, setup instructions, screenshots, and secure credential handling in a GitHub repository.
