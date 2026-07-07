## AI Email Summarizer with Telegram Notifications

### Overview

This project is an AI-powered automation workflow built with n8n. It monitors incoming Gmail messages, uses Google Gemini AI to generate concise summaries, and automatically sends those summaries to Telegram. The workflow helps users quickly understand new emails without opening their inbox.

## Business Problem

Managing a busy inbox can be time-consuming. Important emails may be overlooked, and reading every message individually reduces productivity.

## Solution

This workflow automatically detects new emails, summarizes their content using Google Gemini AI, and delivers the summary to Telegram, allowing users to stay informed wherever they are.

## Technologies Used

- n8n
- Gmail Trigger
- Google Gemini AI
- AI Agent
- Telegram Bot

## Workflow

Gmail Trigger → Google Gemini Chat Model → AI Agent → Telegram Bot

## Features

- Automatically detects new Gmail messages.
- Uses AI to summarize email content.
- Sends concise summaries to Telegram.
- Reduces the need to manually read every email.
- Simple, fully automated workflow.

## Screenshots

## Screenshots

### Workflow
Shows the complete n8n email summarization workflow.

![Workflow](workflow_kea.JPG)

### Successful Execution
Shows the workflow running successfully.

![Execution](execution_kea.JPG)

### Telegram Summary
Example of the AI-generated email summary delivered to Telegram.

![Telegram Summary](telegram_message_summary_kea.JPG)

## Future Improvements

- Support multiple email accounts.
- Classify emails by priority.
- Automatically label emails in Gmail.
- Store summaries in Google Sheets or a database.

## Author

Mustapha Kemi
