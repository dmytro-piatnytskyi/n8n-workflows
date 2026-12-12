# Karkas Remont AI Email Hub

AI email assistant for a renovation company (fictional company "Karkas Remont"), built in n8n.
It reads every incoming email, sorts it, writes reply drafts and alerts the owner in Telegram about urgent issues.

## The problem

A renovation company gets dozens of emails a day: client complaints, new leads, supplier invoices, newsletters and spam.
Urgent issues like a leak on a site get lost among routine emails, and the owner spends hours on the inbox.

## The solution

An AI assistant that works with Gmail around the clock: it understands each email, decides what to do with it and keeps a log of everything.

## How it works

1. A new email arrives in Gmail
2. Duplicates are skipped by checking the log in Google Sheets
3. The workflow loads the last messages of the thread for context
4. Personal data (IBAN, card numbers, phones, emails) is hidden before the text goes to AI
5. AI sorts the email into a category: urgent, new lead, needs reply, invoice, info, spam, with priority, summary and confidence
6. Each category gets its own action:
 - urgent: instant Telegram alert to the owner
 - new lead and needs reply: AI writes a reply draft in Gmail
 - info and spam: archived automatically
 - invoice: logged for the owner
7. If AI is not confident, the owner gets a Telegram message with buttons and decides himself
8. Every action is written to the log in Google Sheets
9. Every day at 19:00 AI sends the owner a short daily report in Telegram

## Safety

- Personal and payment data are hidden before being sent to AI
- AI never sends emails by itself, it only writes drafts for the owner to check
- Telegram buttons work only for the owner's account

## Tech stack

n8n, Gmail, Google Gemini, OpenRouter, Google Sheets, Telegram, JavaScript

## Setup

1. Import the JSON file into n8n
2. Create your own credentials: Gmail, Google Sheets, Telegram, Gemini, OpenRouter
3. Replace the placeholders: YOUR_TELEGRAM_CHAT_ID, YOUR_SHEET_ID, YOUR_GMAIL_LABEL_ID

No API keys or personal data are included in this file.
