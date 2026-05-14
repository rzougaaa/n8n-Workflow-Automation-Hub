# Tunnel Setup with ngrok

The interactive Telegram workflow requires a public HTTPS webhook URL.

Because n8n is running locally inside Docker, Telegram cannot reach it directly through:

    http://localhost:5678

To solve this during local development, this project uses ngrok.

---

## Start ngrok

Run:

    ngrok http 5678

ngrok will generate a public HTTPS URL similar to:

    https://example-url.ngrok-free.app

---

## Configure n8n Webhook URL

In docker-compose.yml, set the webhook URL:

    environment:
      - WEBHOOK_URL=https://example-url.ngrok-free.app/
      - N8N_PROXY_HOPS=1

Then restart n8n:

    docker compose down
    docker compose up -d

---

## Verify the Webhook URL

Run:

    docker exec n8n-ai-workflow-automation printenv WEBHOOK_URL

The output should show the current ngrok URL.

---

## Important Notes

If ngrok is stopped, Telegram Trigger workflows will not receive new messages.

If ngrok is restarted, it may generate a new URL. In that case:

1. Copy the new ngrok HTTPS URL.
2. Update WEBHOOK_URL in docker-compose.yml.
3. Restart n8n.
4. Reactivate the Telegram Trigger workflow if needed.

---

## Production Note

ngrok is used here for local development and portfolio testing.

In a production setup, n8n should be hosted on a server with a stable HTTPS domain.
