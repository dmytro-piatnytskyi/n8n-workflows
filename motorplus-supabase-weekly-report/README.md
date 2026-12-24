# Motor+ Weekly Report from Supabase

Every Monday at 9:00 the car service owner gets a short Telegram report: how many requests came in during the last 7 days and how many of them are hot, warm or cold. The data is stored in a Supabase database.

Demo project for a fictional car service "Motor+".

## The problem

Requests come in every day, but the owner has no time to count them by hand. Without numbers it is hard to see if the week was good or bad, and whether the team is losing hot clients.

## What the workflow does

1. A schedule trigger starts the workflow every Monday at 9:00
2. The Supabase node takes all requests created in the last 7 days from the `leads` table
3. A Code node counts the total and how many requests are hot, warm and cold
4. The report is sent to the team's Telegram group

## Workflow

| Node | What it does |
| --- | --- |
| Щопонеділка 9:00 | Schedule Trigger, every week on Monday at 9:00 |
| Заявки за 7 днів | Supabase, Get Many rows from `leads` where `created_at` is in the last 7 days |
| Порахувати заявки | Code node, counts total, hot, warm and cold and builds the message |
| Надіслати звіт | Telegram, sends the report to the team group |

## Supabase table `leads`

| Column | Type |
| --- | --- |
| id | int8, primary key |
| created_at | timestamptz, default now() |
| name | text |
| phone | text |
| car | text |
| service | text |
| score | text (hot, warm or cold) |

## Security

- Row Level Security is enabled on the table, so the public key cannot read the data
- n8n connects with a separate secret key that is stored only in n8n Credentials
- "Always Output Data" is on, so the workflow still sends a report with zeros when there were no requests

## Setup

1. Create the `leads` table in Supabase with the columns above
2. Import the JSON file into n8n
3. Create your own credentials: Supabase (Host and Secret Key) and Telegram
4. Replace `YOUR_TELEGRAM_CHAT_ID` with your group chat ID

No API keys or personal data are included in this file.
