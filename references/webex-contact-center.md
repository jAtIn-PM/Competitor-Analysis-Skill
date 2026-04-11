# Webex Contact Center Context

Use this file for agent, supervisor, analyst, queue, routing, transcription, and post-call service workflows.

## Primary sources

- [Enable AI Assistant features in Control Hub for Webex Contact Center](https://help.webex.com/en-us/article/ndezdu5/Enable-AI-Assistant-features-in-Control-Hub-for-Webex-Contact-Center)
- [Webex AI overview](https://help.webex.com/en-us/webex-ai)
- [Magic Quadrant for Contact Center as a Service](./gartner-ccaas-notes.md) for analyst framing only

## What these sources indicate

- As of the Help Center page checked on April 11, 2026, Webex Contact Center AI features are controlled in Control Hub and depend on the relevant add-on SKU and user-profile access.
- The cited page describes configuration at organization, queue, and agent levels, which is a meaningful enterprise-readiness signal.
- The AI Assistant feature set includes generated summaries, call drop summaries, virtual agent transfer summaries, wrap-up summaries, real-time transcriptions, Real-Time Assist, agent well-being features, Auto CSAT, sentiment analysis, and topic analytics.
- Recording, desktop-layout updates, queue scope, and agent access configuration materially affect what is usable in production.

## Signals that matter in competitor analysis

- How much of the workflow is productized versus services-heavy.
- Whether AI features are scoped cleanly by queue, agent, or organization.
- Whether human-assist continuity is strong across drop, transfer, wrap-up, and post-call moments.
- Whether the vendor treats AI as an add-on monetization lever or as a category baseline.
- Whether analytics, quality, and agent assistance are unified or fragmented.

## Good competitor sets

- Genesys Cloud
- NICE CXone
- Five9
- Talkdesk
- Salesforce
- Zoom Contact Center

## Deep-dive router

Use these files when the contact-center comparison is narrower than a broad CCaaS overview:

- `webex-agent-assist.md` for live guidance and real-time assistance to agents
- `webex-supervisor-analytics.md` for reporting, topic analytics, supervisor workflows, and WFO
- `webex-self-service.md` for AI agents, IVR automation, and self-service depth

## Key questions

- Is the real battleground classic CCaaS, CRM-led service operations, or AI-agent platforms?
- Which features look like table stakes for CCaaS buyers versus emerging AI positioning?
- Where does Cisco have leverage through governance, suite integration, telephony context, or digital-plus-human handoff?
