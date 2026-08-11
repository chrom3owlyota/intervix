# Intervix

Intervix is an n8n-based Telegram workflow system for running structured AI-assisted interview practice sessions.

## Features

- Telegram onboarding and profile configuration
- Interview sessions by language and experience level
- AI-generated questions and answer evaluation through OpenRouter
- PostgreSQL-backed users, sessions, questions, and usage logs
- Automatic final-session summaries
- Scheduled cleanup of abandoned sessions

## Workflows

- `workflows/telegram-main.json` — main Telegram interaction and interview flow
- `workflows/final-session-summary.json` — final summary generation and delivery
- `workflows/cleanup-sessions.json` — scheduled stale-session cleanup

## Setup

1. Import the JSON files from `workflows/` into n8n.
2. Create Telegram, PostgreSQL, and OpenRouter credentials in n8n.
3. Select those credentials on the corresponding nodes.
4. Reconnect any workflow references represented by placeholders.
5. Review the database queries and activate the workflows.

Credentials, deployment URLs, workflow IDs, and environment-specific resource identifiers are intentionally excluded from this repository.
