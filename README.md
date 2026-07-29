# AI Systems Portfolio

An index of AI and business systems I've designed and built — some public, some private, and some paused while they are improved.

I don't rebuild everything as a public demo. The point is to show real systems: the architecture, what they do, what broke, and what I learned fixing them. Private or live-operation claims are noted as owner-confirmed unless a linked public repository provides independent deployment evidence.

## Systems

| System | What it is | Stack | Status |
|---|---|---|---|
| [LinkedIn Drafting Agent](https://github.com/kigansolutions/linkedin-trigger-agent) | Weekly agent that sources live discussion, drafts a LinkedIn post in my voice, hands it off for review | Claude Agent SDK · Trigger.dev · ClickUp API | Public — review-gated draft workflow |
| [Newsletter Automation](https://github.com/kigansolutions/newsletter-automation) | Draft-first newsletter workflow: sourcing, branded copy, charts/AI imagery, HTML build, Gmail draft | Python · Gmail API · WAT framework | Public — draft-first workflow; not approved for autonomous or bulk sending |
| Hermes — AI Agent Platform | Self-hosted platform adapted from Nous Research's open agent framework, with persistent memory (vector search) and daily automated briefings | Python · MCP · Ollama · LangGraph · CrewAI · Chroma/Qdrant · Tailscale | Private — owner-confirmed daily-use infrastructure |
| Seagulls Payroll Management Platform | SARS-compliant payroll platform for South African SMEs: PAYE/UIF/SDL automation, EMP201/IRP5 reporting, employee self-service | Django 4.2 · PostgreSQL | Private — owner-confirmed SARS-compliant and production-ready; currently paused for rework |
| n8n AI Automation Workflows | Self-hosted automation combining local LLM inference, API orchestration, and scheduled intelligence gathering | n8n · Ollama · REST APIs | Private — owner-confirmed automation workspace; production hardening not independently assessed |

## What this proves

Each system reflects a real problem I owned end to end: designed the architecture, built it, and iterated on what broke. The private systems are not open source because they run real businesses or contain sensitive operational data. The payroll platform is owner-confirmed SARS-compliant and production-ready, but currently paused while I rework outstanding issues; WhatsApp payslip delivery is not active. The newsletter workflow is draft-first and review-gated; autonomous or bulk sending remains blocked until recipient authority, consent, suppression, approval binding, and compliance controls are implemented.

## Contact

[LinkedIn](https://www.linkedin.com/in/cameron-weyers) · [GitHub](https://github.com/kigansolutions) · [kigan-website.vercel.app](https://kigan-website.vercel.app)
