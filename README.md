# Gold Rate AI Agent (n8n)

An n8n workflow that fetches Hyderabad's 22K and 24K gold prices with an AI agent, returns them as JSON and emails them to the user. Includes a simple web front end.

## Features

- Request form for purity (22K, 24K) and email address
- AI agent that reads the price page through an HTTP Request tool
- Structured JSON response
- HTML email sent through Gmail
- Status check so unverified data is not emailed

## How it works

```
Web page -> Webhook -> AI Agent -> Code -> IF -> Gmail -> Respond to Webhook
                        |                  |
          Chat model, HTTP tool,           +-> Respond to Webhook (error)
          Structured Output Parser
```

Data source: https://www.5paisa.com/commodity-trading/gold/hyderabad


## Setup

1. Import `workflow.json` into n8n.
2. Add your chat model and Gmail credentials.
3. In the Gmail node, choose HTML as the email type and paste `gold-price-email.html` into the message field in Expression mode.
4. Publish (activate) the workflow.
5. In `gold-rate-website.html`, set `WEBHOOK_URL` to your production webhook URL.
6. Open the file in a browser.

If the browser blocks the request, set **Allowed Origins (CORS)** on the Webhook node.

## API

`POST /webhook/gold-price-request`

```json
{
  "request": "Get today's gold price",
  "country": "India",
  "city": "Hyderabad",
  "purity": ["22K", "24K"],
  "email": "user@example.com"
}
```

Example response (values are illustrative):

```json
{
  "status": "success",
  "country": "India",
  "city": "Hyderabad",
  "currency": "INR",
  "price_date": "DD-MM-YYYY",
  "rates": [
    { "purity": "22K", "price_1g": 10000, "price_10g": 100000, "change_10g": 0 }
  ],
  "source_url": "https://www.5paisa.com/commodity-trading/gold/hyderabad"
}
```

## Limitations

- Supports Hyderabad only.
- A change to the source website can break extraction.
- The AI model can misread values, so check them against the source.
- Prices are indicative and are not financial advice.

## Security

Do not commit API keys, credentials or your live webhook URL. Add rate limiting or a CAPTCHA before making the site public.
