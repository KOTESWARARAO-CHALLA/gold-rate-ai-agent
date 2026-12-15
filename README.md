# India Gold Price Intelligence System

An AI-powered gold price intelligence system built using **n8n, OpenAI, JavaScript, and Gmail**. The system retrieves Hyderabad's 22K and 24K gold prices from 5paisa using an AI Agent and an HTTP Request Tool, processes the extracted information into structured JSON, returns the result through a webhook, and delivers a formatted HTML email report to the user.

## Project Overview

The India Gold Price Intelligence System automates the process of retrieving and reporting gold prices.

Instead of manually visiting websites to check gold prices, users can submit a request through a simple web interface. The AI Agent retrieves the available price information, JavaScript processes and validates the response, and the system returns the results in JSON format and sends an email report.

## Features

- **Simple Web Interface:** Submit gold price requests through a web form.
- **AI-Powered Price Retrieval:** Uses an OpenAI-powered AI Agent to understand the request and retrieve price information.
- **HTTP Request Tool:** Fetches gold price information from the 5paisa Hyderabad gold price page.
- **Multiple Purity Support:** Supports 22K and 24K gold price requests.
- **Structured JSON Response:** Returns gold prices in a consistent JSON format.
- **Data Processing:** Uses JavaScript to parse, normalize, and validate the AI Agent's response.
- **Email Automation:** Sends a formatted HTML gold price report through Gmail.
- **Status Validation:** Identifies incomplete data and unexpected source URLs before presenting the results.

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| OpenAI | AI Agent and language model |
| HTTP Request Tool | Retrieving gold price information |
| JavaScript | Data parsing, validation, and formatting |
| Gmail | Automated email delivery |
| HTML5 | Frontend and email structure |
| CSS3 | Frontend styling |
| JavaScript | Frontend interactions and webhook requests |
| Webhooks | Communication between frontend and n8n |

## System Architecture

```text
                  USER
                    |
                    v
             Web Frontend
                    |
                    v
              n8n Webhook
                    |
                    v
               Edit Fields
                    |
                    v
                AI Agent
                    |
             +------+------+
             |             |
             v             v
         OpenAI Model   HTTP Request Tool
                           |
                           v
                       5paisa Website
                           |
                           v
                    Gold Price Data
             |
             v
       JavaScript Processing
             |
             v
      Structured JSON Output
             |
             v
       Respond to Webhook
             |
             v
         Gmail Node
             |
             v
       HTML Email Report
```

## How It Works

1. **User Request:** The user selects the required gold purity and provides an email address through the web interface.
2. **Webhook:** The frontend sends the request to the n8n production webhook using an HTTP POST request.
3. **Edit Fields:** Extracts and prepares the incoming request data, including country, city, purity, and email.
4. **AI Agent:** Receives the request and uses the connected OpenAI Chat Model to understand the task.
5. **HTTP Request Tool:** The AI Agent calls the configured HTTP Request Tool to retrieve gold price information from 5paisa.
6. **JavaScript Processing:** Parses the AI Agent's response, converts price values into numbers, checks the required fields, and prepares the final JSON response.
7. **Webhook Response:** Returns the processed JSON data to the frontend.
8. **Gmail Automation:** Sends the formatted HTML gold price report to the user's email address.

## Data Source

Gold price information is retrieved from:

**5paisa – Hyderabad Gold Prices**

https://www.5paisa.com/commodity-trading/gold/hyderabad

The workflow is currently configured to use this source for Hyderabad gold prices.

## API Documentation

### Endpoint

```http
POST /webhook/gold-price-request
```

### Request Body

```json
{
  "request": "Get today's gold price",
  "country": "India",
  "city": "Hyderabad",
  "purity": ["22K", "24K"],
  "email": "user@example.com"
}
```

### Example JSON Response

The following values are illustrative and do not represent live market prices.

```json
{
  "status": "success",
  "country": "India",
  "city": "Hyderabad",
  "currency": "INR",
  "price_date": "DD-MM-YYYY",
  "rates": [
    {
      "purity": "22K",
      "price_1g": 10000,
      "price_10g": 100000,
      "change_10g": 0
    },
    {
      "purity": "24K",
      "price_1g": 11000,
      "price_10g": 110000,
      "change_10g": 0
    }
  ],
  "source_url": "https://www.5paisa.com/commodity-trading/gold/hyderabad"
}
```

### Response Status

| Status | Description |
|---|---|
| success | Required price information was retrieved |
| incomplete | One or more required price values are missing |
| wrong_source | Returned source URL does not match the configured source |

## Setup and Installation

### Prerequisites

- An n8n account or self-hosted n8n instance.
- OpenAI API access or an appropriately configured n8n AI model connection.
- Gmail account with OAuth2 credentials configured in n8n.
- A web browser.

### Installation Steps

1. Clone or download this repository.
2. Open your n8n instance.
3. Import `workflow.json` into n8n.
4. Configure the OpenAI Chat Model credentials.
5. Configure Gmail OAuth2 credentials.
6. Verify the HTTP Request Tool and its configured 5paisa URL.
7. Verify the webhook path and response configuration.
8. Save and activate the workflow.
9. Copy the production webhook URL.
10. Open `gold-rate-website.html` and update the `WEBHOOK_URL` variable with your production webhook URL.
11. Configure Allowed Origins (CORS) in the Webhook node if your frontend requires cross-origin access.
12. Open the frontend in a browser and submit a test request.

## Limitations

- Currently supports Hyderabad gold prices only.
- Depends on the availability and structure of the 5paisa website.
- Changes to the source website may affect data extraction.
- AI-generated extraction can contain errors or misinterpretations.
- The returned prices should be verified against the original source.
- Gold prices may change throughout the day.
- Prices are indicative and may exclude GST, making charges, and other applicable costs.
- Email delivery depends on Gmail credentials and service availability.

## Security Considerations

- Never commit API keys, OAuth tokens, passwords, or other credentials.
- Do not expose personal account identifiers unnecessarily.
- Do not publish your live production webhook URL in the repository.
- Configure appropriate CORS restrictions.
- Add rate limiting or CAPTCHA protection before making the application publicly accessible.
- Validate and sanitize incoming user input.
- Avoid exposing sensitive execution data in public responses.

## Future Enhancements

- Support additional Indian cities.
- Integrate multiple gold price data sources.
- Compare gold prices across different sources.
- Improve extraction reliability with structured output validation.
- Add historical gold price tracking.
- Introduce price trend analysis.
- Add automated daily gold price notifications.
- Implement scheduled price monitoring.
- Improve error handling and email delivery status tracking.
- Deploy the frontend and workflow as a publicly accessible application.

## Disclaimer

This project is developed for educational and informational purposes. Gold prices are indicative and may differ from actual jewellery market prices. Always verify the latest rates with a trusted jeweller or official market source before making purchasing decisions.

This system does not provide investment advice.

## Author

**Koteswara Rao**

GitHub: https://github.com/KOTESWARARAO-CHALLA

---

*Built as a practical AI Agent and workflow automation project using n8n, OpenAI, JavaScript, and Gmail.*