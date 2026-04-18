# 🚀 AI-Powered Intelligent Support Triage Engine

> An automated, enterprise-grade customer support routing system built in n8n. This workflow ingests support tickets, utilizes LLMs to analyze sentiment and urgency, and routes critical issues to the correct department in milliseconds.

**Built during the CloneX 60-Minute Technical Sprint.**

## 🧠 The Architecture

This project replaces manual ticket sorting with a 4-step intelligent pipeline:

1. **Ingestion (Webhook):** Receives incoming customer support payloads (Subject, Message, Customer Email).
2. **AI Analysis (Google Gemini):** Processes the unstructured text to extract JSON structured data:
   - `Category` (Technical, Billing, Account, General)
   - `Urgency` (Low, Medium, High)
   - `Sentiment` (Positive, Neutral, Negative)
3. **Smart Logic Layer (JavaScript):** A custom code execution node that cross-references AI sentiment with urgency. If a customer is highly frustrated (Negative Sentiment), it auto-escalates the `Priority` to High, regardless of the base category.
4. **Automated Routing (Switch & SMTP):** Routes the fully enriched JSON data to the respective departmental inbox (Tech, Billing, etc.) for immediate human resolution.

## ✨ Key Features

* **Zero-Touch Triage:** No human intervention required to read, tag, or assign incoming tickets.
* **Sentiment-Driven Escalation:** Angry customers are automatically flagged for high-priority handling.
* **Fail-Safe Fallbacks:** Built-in `try/catch` logic ensures that if the LLM API times out, the ticket is safely routed to a General Queue rather than being lost.
* **Closed-Loop Communication:** Automatically handles the hand-off to the correct internal team via email.

## 🛠️ Tech Stack

* **Workflow Engine:** [n8n](https://n8n.io/)
* **Artificial Intelligence:** Google Gemini (1.5 Pro/Flash) API
* **Custom Logic:** JavaScript (ES6)
* **Endpoints:** REST Webhooks, standard SMTP

## 📦 Installation & Setup

To run this workflow in your own n8n instance:

1. Clone this repository or download the `workflow.json` file.
2. Open your n8n workspace.
3. In a new workflow, click the options menu (three dots) in the top right and select **Import from File**.
4. Upload the `workflow.json` file.
5. **Configure Credentials:**
   * Open the **Google Gemini** node and add your Gemini API Key.
   * Open the **Send Email** nodes and configure your SMTP credentials (or use a Google App Password).
6. Activate the workflow!

## 🚀 Usage

Once the workflow is active, send a `POST` request to the Webhook URL with the following JSON structure:

```json
{
  "email": "customer@example.com",
  "subject": "System is down!",
  "message": "I cannot log into my dashboard and I am losing money right now. Fix this immediately!"
}
