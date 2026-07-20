# AI Systems Portfolio

An index of AI and business systems I've designed, built, and operate — some open, some running privately in production.

I don't rebuild everything as a public demo. The point is to show real, operated systems: the architecture, what they do, what broke and what I learned fixing it.

## Systems

| System | What it is | Stack | Status |
|---|---|---|---|
| [LinkedIn Drafting Agent](https://github.com/kigansolutions/linkedin-trigger-agent) | Weekly agent that sources live discussion, drafts a LinkedIn post in my voice, hands it off for review | Claude Agent SDK · Trigger.dev · ClickUp API | Public, in production |
| [Newsletter Automation](https://github.com/kigansolutions/newsletter-automation) | Research-to-send pipeline: sourcing, branded copy, charts/AI imagery, HTML build, Gmail draft | Python · Gmail API · WAT framework | Public, in production |
| Hermes — AI Agent Platform | Self-hosted platform adapted from Nous Research's open agent framework: 6 MCP servers, 40+ tools, persistent memory with vector search, daily automated briefings | Python · MCP · Ollama · LangGraph · CrewAI · Chroma/Qdrant · Tailscale | Private — infrastructure I run on daily |
| Seagulls Payroll Management Platform | SARS-compliant payroll for South African SMEs: PAYE/UIF/SDL automation, EMP201/IRP5 reporting, employee self-service with WhatsApp payslip delivery | Django 4.2 · PostgreSQL · WhatsApp integration | Private — production, running monthly payroll |
| n8n AI Automation Workflows | Self-hosted automation combining local LLM inference, API orchestration, and scheduled intelligence gathering | n8n · Ollama · REST APIs | Private — production |

## What this proves

Each system was a real problem I owned end to end: designed the architecture, built and deployed it, operated it under real load, fixed what broke. The private systems aren't open source because they run real businesses, not because they're unfinished — the payroll platform runs actual monthly payroll under South African tax law.

## Contact

[LinkedIn](https://www.linkedin.com/in/cameron-weyers) · [GitHub](https://github.com/kigansolutions) · [kigan-website.vercel.app](https://kigan-website.vercel.app)
