# GTM System Overview

Treford Business Suite's signal-led outbound go-to-market system.

## Miro Board

**[Treford GTM System](https://miro.com/app/board/uXjVE-hZ-Rg=/)**

The interactive flow chart shows the full pipeline: signal detection, enrichment, qualification, routing, personalisation, outreach, reply handling, and the weekly feedback loop.

## System at a Glance

The system flows through three phases that snake across the board:

1. **Find and qualify accounts** (left to right): Context OS defines the ICP and signals. Clay finds companies matching buying signals (hiring PM/PMM/Design, new leadership, headcount growth, event attendees, alumni, funding, L&D budget in job posts). Companies are enriched, scored for ICP fit, and routed by vertical (Fintech, B2B SaaS, Banking) and trigger.

2. **Route the angle, find people, personalise** (right to left): Each qualified account gets an outreach angle (Scaling, Upskilling, or Compliance). Clay finds the right contact (L&D Manager, HR Director, Team Lead, or Founder by company size), verifies email, checks CRM for duplicates, and AI personalises the opener from signal, angle, and vertical.

3. **Send, sort replies, and close** (left to right): n8n sends 3-email sequences over 7 days. AI sorts replies into five outcomes (Interested, Needs timing, Wrong person, Unsubscribes, No reply), each with a defined next action. Interested replies create a deal and progress through Demo, Pilot proposed (10 seats), and Pilot live. Weekly review feeds results back into the Context OS.

## Source Documents

- [GTM System Map](../../knowledge-base/playbooks/gtm-system-map.md): full system architecture, tool stack, scoring, routing matrix, deal stages, metrics
- [Signal Matrix](../icp/signal-matrix.md): segments, signals, and planned workflows
- [Flowchart JSON spec](../../diagrams/treford-gtm-system.json): the machine-readable spec used to generate the board
- [Flowchart SVG](../../diagrams/treford-gtm-system.svg): the SVG source file

## Tool Stack

| Tool | Role |
|------|------|
| Claude Code + GitHub | Context OS: ICP, messaging, playbooks |
| Clay | Signal detection, company finding, enrichment, email verification, personalisation |
| n8n | Sequence sending and reply routing |
| HubSpot | CRM, deal pipeline, suppression |
