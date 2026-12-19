# AI-Powered IT Helpdesk & Cognitive Ticket Automation Assistant

An intelligent conversational IT Helpdesk assistant designed to automate employee self-service troubleshooting (**User Assist**), log support tickets via **REST APIs**, and generate structured **Agent Assist** escalation summaries.

## Key Features
- **Self-Service Troubleshooting (User Assist):** Resolves common employee IT queries (password resets, Wi-Fi/VPN issues, software requests) using a structured knowledge base.
- **Automated Ticket Creation:** Collects Employee ID, Issue Description, and Priority (`Low`, `Medium`, `High`) and logs tickets via a JSON REST API (`POST /tickets`).
- **Agent Assist Escalation Summary:** Automatically generates a structured context card with SLA timelines and recommended troubleshooting steps for support engineers.

## Tech Stack
- **Conversational AI & Workflows:** Botpress Cloud (aligned with IBM watsonx Assistant architecture)
- **API & Data Layer:** RESTful APIs, OpenAPI 3.0, JSON, MockAPI
- **Web Integration:** HTML5, JavaScript Webchat Embed


## Live Demo
Try the live AI IT Helpdesk Assistant here: [Launch Live Chatbot](https://vdk-viber-runtime-prod.bot.botpress.host/edge/?botId=9322272e-bc59-4642-9a43-8d66b028ef9a)

