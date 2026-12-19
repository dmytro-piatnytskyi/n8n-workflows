# Motor+ AI Lead Scoring -> HubSpot

An n8n workflow for a car service (fictional "Motor+") that reads every new service request, scores it with AI as hot, warm or cold, saves it to HubSpot CRM and instantly alerts the manager in Telegram about hot leads.

## The problem

A car service gets many requests from its website. Some clients need help today (the car does not start, the brakes are failing), others only ask about prices for next spring. When all requests look the same, the manager calls in random order and urgent clients go to competitors.

## What the workflow does

1. A client fills in a form on the website: name, email, phone, problem description.
2. AI reads the request and returns a score (hot, warm or cold) and a one-sentence reason.
3. Every lead is created or updated in HubSpot, with the score and reason in custom fields. No duplicates: HubSpot matches contacts by email.
4. Only hot leads trigger a Telegram message to the manager with the name, phone, problem and why it is urgent.

## Workflow

n8n Form -> Edit Fields -> Basic LLM Chain (Gemini) + Structured Output Parser -> HubSpot (Create or Update) -> Filter (only hot) -> Telegram

## Scoring rules

- hot: the car does not drive or start, dangerous problem (brakes, fuel smell, smoke), the client wants help today or tomorrow
- warm: a specific problem or service, but no rush
