# Workflow Explanations

This document explains the three workflows included in the self-hosted n8n automation hub.

---

## 1. Daily Weather Telegram Assistant

### Purpose

This workflow sends a daily weather report to Telegram.

It demonstrates:

- scheduled automation
- external API integration
- data transformation with JavaScript
- Telegram notification output

### Workflow Structure

    Manual Trigger
    Schedule Trigger
        ↓
    HTTP Request to Open-Meteo API
        ↓
    Code node
        ↓
    Telegram Send Message

### API Used

The workflow calls the Open-Meteo API to retrieve current weather data.

The request includes:

- temperature
- humidity
- precipitation
- weather code
- wind speed
- timezone

### Code Node Logic

The JavaScript Code node transforms the raw API response into a readable Telegram report.

It creates:

- city
- time
- weather condition
- temperature
- humidity
- precipitation
- wind speed
- smart recommendation
- risk level

### Output

The final message is sent to Telegram as a professional daily weather report.

---

## 2. Interactive Job Posting Skill Analyzer

### Purpose

This workflow allows the user to send a job posting to the Telegram bot and receive an automatic skill analysis.

It demonstrates:

- interactive Telegram bot input
- text processing
- JavaScript-based logic
- structured output generation

### Workflow Structure

    Telegram Trigger
        ↓
    Code node
        ↓
    Telegram Send Message

### Code Node Logic

The Code node reads the job posting text from Telegram and compares it with predefined skill categories.

The categories include:

- Programming
- Data and BI
- Databases
- Automation and DevOps
- Web and Backend
- Soft Skills

The workflow detects matching skills and calculates a basic fit estimation.

### Output

The Telegram response includes:

- detected skills
- skill categories
- strongest matching areas
- fit estimation
- recommendation

This workflow is useful as a portfolio example because it shows how automation can support job application preparation.

---

## 3. Error Alert System

### Purpose

This workflow monitors selected workflows and sends a Telegram alert when an error occurs.

It demonstrates:

- workflow monitoring
- error handling
- operational reliability
- automatic alerting

### Workflow Structure

    Error Trigger
        ↓
    Code node
        ↓
    Telegram Send Message

### Code Node Logic

The Code node formats error information into a readable Telegram alert.

The alert includes:

- workflow name
- failed node
- error message
- execution ID
- time

### Output

If a configured workflow fails, the user receives a Telegram error alert.

This improves the project because it shows not only successful automation, but also monitoring and reliability thinking.

---

## Overall Project Value

Together, these workflows demonstrate a complete automation hub:

- one scheduled API workflow
- one interactive Telegram bot workflow
- one monitoring and error alert workflow

This combination shows practical experience with n8n, Docker, Telegram, APIs, JavaScript Code nodes, webhooks, and secure workflow documentation.
