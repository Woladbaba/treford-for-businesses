# GTM System Map: Treford for Businesses

**Last updated:** 2026-11-21
**Status:** Draft. Reflects planned system architecture, not live infrastructure.

---

## System Overview

```
 SIGNAL DETECTION          ENRICHMENT & QUALIFY         OUTREACH               PIPELINE              FEEDBACK
 ┌────────────────┐       ┌────────────────────┐       ┌──────────────┐       ┌──────────────┐      ┌──────────────┐
 │                │       │                    │       │              │       │              │      │              │
 │  Job boards    │──┐    │  Clay: Enrich      │──┐    │  Email       │──┐    │  HubSpot CRM │──┐   │  Reply       │
 │  Apollo        │  │    │  company + people   │  │    │  (Instantly  │  │    │              │  │   │  analysis    │
 │  Crunchbase    │  ├──▶ │                    │  ├──▶ │  or similar) │  ├──▶ │  Deal stages │  ├─▶ │              │
 │  News/RSS      │  │    │  Clay: Score &     │  │    │              │  │    │              │  │   │  Learnings   │
 │  Event lists   │  │    │  qualify (ICP fit)  │  │    │  LinkedIn    │  │    │  Reporting   │  │   │  fed back    │
 │  Alumni data   │──┘    │                    │──┘    │  (manual or  │──┘    │              │──┘   │  to context  │
 │                │       │  Clay: Route to    │       │  semi-auto)  │       │              │      │              │
 └────────────────┘       │  copy angle        │       └──────────────┘       └──────────────┘      └──────────────┘
                          └────────────────────┘
```

---

## Stage 1: Signal Detection

**Purpose:** Find companies showing a buying signal right now.
**Frequency:** Weekly for high-velocity signals (hiring), monthly for lower-velocity (leadership changes, funding).
**Owner:** GTM operator (you).

### Signal Sources (from Signal Matrix)

| Signal | Source | Tool | Frequency | Volume |
|---|---|---|---|---|
| Hiring PM/PMM/Design | Job boards | Apollo via Clay "Discover Jobs" | Weekly | 50-200/month |
| New leadership (90d) | People data | Apollo via Clay "Find Person" | Monthly | 10-30/month |
| Headcount growth >20% | Company data | Apollo via Clay "Enrich Company" | Quarterly | 20-50/quarter |
| Event attendees | Event platforms | Apify scrapers | Per event | 50-200/event |
| Alumni at companies | Treford data | Internal export + Clay match | Monthly | Unknown |
| Funding rounds | Crunchbase | Clay "Find Organization" | Bi-weekly | 15-30/quarter |
| Competitor in job posts | Job boards | Apify + keyword filter | Weekly | 5-15/month |
| CBN license events | CBN gazette | Clay HTTP scrape | Quarterly | 10-20/quarter |
| Bank IT spend news | TechCabal, BusinessDay | RSS + Clay HTTP | Monthly | 5-10/quarter |

### How signals enter the system

```
Signal detected (Clay pull or n8n trigger)
    │
    ▼
Deduplicate against existing contacts in HubSpot
    │
    ├── Already in pipeline? ──▶ Update record, add new signal as note. Do not re-enter.
    │
    └── New? ──▶ Move to Stage 2 (Enrichment)
```

---

## Stage 2: Enrichment & Qualification (Clay)

**Purpose:** Turn a raw signal into a qualified, routable lead with enough context to personalize outreach.
**Tool:** Clay (primary), with enrichment providers via Clay actions.

### Enrichment waterfall

For each new signal match, Clay runs these enrichments in order:

```
Step 1: Company enrichment
    ├── Company name, domain, industry, headcount, location, funding stage
    ├── Source: Apollo or Crunchbase via Clay
    └── Cost: ~$0.001-0.01 per company

Step 2: ICP qualification gate
    ├── Does company match ICP filters?
    │   ├── Industry: fintech, SaaS, banking, healthtech/agritech
    │   ├── Size: 50-500 employees (primary), 10-50 or 500+ (secondary)
    │   ├── Geography: Nigeria, Kenya, Ghana, South Africa, UK, US, Canada
    │   └── Has non-engineering teams (product, marketing, design)
    │
    ├── PASS ──▶ Continue to Step 3
    └── FAIL ──▶ Tag as "out of ICP", archive. Do not contact.

Step 3: People enrichment (find the right contact)
    ├── Find: Head of People / L&D Manager / HR Director (primary buyer)
    ├── Find: Team Lead / VP Product / VP Marketing (champion)
    ├── Find: Founder / CEO (at companies <100 employees)
    ├── Source: Apollo or Prospeo via Clay "Find Person"
    └── Cost: ~$0.001-0.01 per person

Step 4: Email verification
    ├── Verify found emails before any outreach
    ├── Source: treg.people.email.verify or Clay email verification
    └── Cost: ~$0.001 per verification

Step 5: Secondary enrichment (for copy routing)
    ├── Does the company have an existing L&D program? (inferred from team titles)
    ├── What specific roles are they hiring for? (from original signal)
    ├── How many open PM/marketing roles? (signal strength indicator)
    ├── Recent funding? (secondary context for angle)
    └── Tech stack: any detectable L&D tools? (BuiltWith, low reliability)
```

### Qualification scoring

| Factor | Points | How detected |
|---|---|---|
| In primary ICP vertical (fintech, SaaS) | +3 | Company enrichment |
| In secondary vertical (banking, healthtech) | +1 | Company enrichment |
| 50-500 employees | +3 | Company enrichment |
| Hiring 3+ PM/marketing roles | +3 | Job signal |
| Has no L&D manager or Head of Training | +2 | People enrichment (absence of title) |
| New Head of People/HR in past 90 days | +2 | People enrichment |
| Recently funded (past 6 months) | +1 | Crunchbase |
| Nigeria-based | +1 | Company enrichment |
| **Threshold: 6+ points = qualified** | | |

### Routing matrix

After qualification, Clay routes to a copy angle:

| Signal Combination | Route | Copy Angle |
|---|---|---|
| Hiring PM/PMM + no L&D function | Route A | "You're growing fast but have no training infrastructure. Treford gets new hires productive in weeks." |
| Hiring PM/PMM + has L&D function | Route B | "Your L&D team is stretched. Treford's ready-made curriculum covers what generic platforms can't." |
| New Head of People + fintech | Route C | "You're 90 days into the role. Here's how to stand up a training program your fintech team will actually use." |
| Funding round + hiring | Route D | "With fresh capital and a growing team, the gap between hiring and competence is where you lose momentum." |
| Competitor (Udemy/Coursera) in job post | Route E | "You already invest in training. But does your current platform cover NIBSS, CBN compliance, or African market GTM?" |
| Bank + IT spend news | Route F | "You spent billions on systems. How much went to training the people who run them?" |

---

## Stage 3: Outreach

**Purpose:** Reach qualified leads with personalized, signal-referenced messages.
**Channels:** Email (primary), LinkedIn (secondary for high-value targets).

### Email (primary channel)

```
Qualified lead from Clay
    │
    ▼
Push to email sending tool (Instantly, Smartlead, or similar)
    │
    ▼
Sequence: 3-step, spaced over 10-14 days
    │
    ├── Email 1: Signal reference + value prop (day 0)
    │   "I noticed [company] is hiring [X role]. Treford trains [role] specifically for African [industry]..."
    │
    ├── Email 2: Proof point + soft CTA (day 4-5)
    │   "Companies like [peer] use Treford to get new hires productive in [X] weeks..."
    │
    └── Email 3: Direct ask (day 10-14)
        "Worth a 15-minute call to see if Treford fits your team's needs?"
```

### LinkedIn (secondary channel)

Used for:
- High-value targets (VP+, banking sector, 200+ employee companies)
- Contacts where email verification failed
- Event follow-ups (warm context)

```
Connect request with note (keep under 300 chars)
    │
    ├── Accepted ──▶ DM with signal reference + value prop
    │                   Wait 2-3 days
    │                   Follow-up DM if no reply
    │
    └── Not accepted ──▶ No further LinkedIn action. Email only.
```

### Deliverability rules

- Warm up sending domains before any volume
- Max 30-50 emails/day per sending address during ramp
- Rotate 3-5 sending addresses
- Monitor bounce rate: pause at >3%
- Monitor spam rate: pause at >0.1%
- Use inbox placement testing before scaling (skill: inbox-placement-test)

---

## Stage 4: Pipeline & CRM (HubSpot)

**Purpose:** Track every lead from first touch to closed deal. Report on what's working.

### Deal stages

```
Signal Detected ──▶ Enriched ──▶ Contacted ──▶ Replied ──▶ Meeting Booked ──▶ Pilot Proposed ──▶ Pilot Active ──▶ Closed Won
                                                   │                                                                │
                                                   ├── Replied negative ──▶ Nurture (re-enter in 90 days)           ├── Closed Lost
                                                   │                                                                │
                                                   └── No reply (after sequence) ──▶ Archive (re-enter on new signal)└── Churned
```

### HubSpot properties to track

| Property | Type | Purpose |
|---|---|---|
| signal_source | Dropdown | Which signal triggered this lead (W1-W8) |
| signal_date | Date | When the signal was detected |
| segment | Dropdown | Which matrix cell (e.g., "Fintech x Scaling") |
| copy_route | Dropdown | Which copy angle was used (Route A-F) |
| seats_requested | Number | How many seats the prospect asked about |
| deal_value | Currency | Estimated deal value |
| pilot_start_date | Date | When the pilot began |
| pilot_end_date | Date | When the pilot ends |
| courses_assigned | Number | Courses assigned during pilot |
| completion_rate | Percentage | Learner completion rate during pilot |

### Lifecycle stages

```
Subscriber ──▶ Lead ──▶ MQL ──▶ SQL ──▶ Opportunity ──▶ Customer ──▶ Evangelist
                         │
                         └── Signal detected + ICP qualified = auto-MQL
                              Meeting booked = SQL
                              Pilot proposed = Opportunity
                              Pilot converts = Customer
```

---

## Stage 5: Feedback Loop

**Purpose:** Every outbound cycle improves the next one. Learnings feed back into context docs.

### What to measure per workflow

| Metric | Target | Action if below target |
|---|---|---|
| Signal volume | 50+ leads/month per workflow | Expand keyword filters or add signal sources |
| ICP qualification rate | >40% of signals pass ICP gate | Tighten signal filters upstream |
| Email deliverability | >95% delivery rate | Check domain health, reduce volume, rotate senders |
| Open rate | >40% | Test subject lines |
| Reply rate | >5% | Test copy angles, check signal relevance |
| Positive reply rate | >2% | Refine copy, check persona targeting |
| Meeting book rate | >1% of contacted | Improve CTA, add LinkedIn touchpoint |
| Pilot conversion rate | >30% of pilots | Improve onboarding, check curriculum fit |

### Feedback cadence

| Frequency | Action |
|---|---|
| Weekly | Check reply rates, pause underperforming sequences, log learnings |
| Bi-weekly | Review pipeline metrics, adjust copy angles, update routing matrix |
| Monthly | Full workflow review: which signals are producing pipeline? Kill or expand. Update signal matrix. |
| Quarterly | Review ICP and positioning docs against actual closed deals. Update context/. |

### Where learnings are stored

- **What worked/didn't work per campaign:** `knowledge-base/learnings/`
- **Copy iteration notes:** `output/campaigns/<workflow-slug>/` changelog
- **ICP refinements:** `context/icp/icp.md` and `context/icp/signal-matrix.md`
- **Messaging updates:** `context/messaging/messaging.md`

---

## Tool Stack

```
┌─────────────────────────────────────────────────────────────┐
│                        GTM TOOL STACK                        │
├──────────────┬──────────────┬───────────────┬───────────────┤
│  DETECTION   │  ENRICHMENT  │   OUTREACH    │   PIPELINE    │
├──────────────┼──────────────┼───────────────┼───────────────┤
│ Apollo       │ Clay         │ Email tool    │ HubSpot CRM   │
│ Crunchbase   │ (orchestrates│ (Instantly,   │               │
│ Apify        │  all enrich- │  Smartlead,   │ HubSpot       │
│ LinkedIn     │  ment via    │  or similar)  │ Reporting     │
│ Job boards   │  providers)  │               │               │
│ RSS/news     │              │ LinkedIn      │               │
│ CBN gazette  │ Treg         │ (manual or    │               │
│              │ (catalog     │  semi-auto)   │               │
│ n8n          │  calls for   │               │               │
│ (automation  │  verification│ n8n           │               │
│  triggers)   │  and deep    │ (sequence     │               │
│              │  enrichment) │  triggers)    │               │
├──────────────┴──────────────┴───────────────┴───────────────┤
│  ORCHESTRATION: n8n (connects all stages, runs on schedule) │
│  CONTEXT: This repo (signal matrix, copy, playbooks)        │
│  DIAGRAMS: Miro (visual system map, shared with team)       │
│  DOCS: Notion (finished docs published for wider team)      │
└─────────────────────────────────────────────────────────────┘
```

---

## System Flow (End to End)

```
Week 1: DETECT
    n8n runs scheduled signal pulls (Clay jobs query, Crunchbase, RSS)
    New signals land in Clay "Signals" table
    Dedup against HubSpot contacts

Week 1: ENRICH & QUALIFY
    Clay waterfall enriches each signal (company → ICP gate → people → email verify)
    Qualified leads scored and routed to copy angle
    Pushed to email tool with personalized fields

Week 1-2: OUTREACH
    3-step email sequence fires (day 0, 4, 10)
    LinkedIn touches for high-value targets
    Replies monitored daily

Week 2-3: PIPELINE
    Positive replies → HubSpot deal created → Meeting booked
    Negative replies → Nurture list (re-enter on new signal in 90 days)
    No reply → Archive (re-enter on new signal)

Week 3-4: CONVERT
    Meeting → Pilot proposal (10 seats, 30 days)
    Pilot → Track completion rates, satisfaction
    Pilot succeeds → Expand to full team

Week 4+: FEEDBACK
    Log learnings to knowledge-base/learnings/
    Update copy angles based on reply analysis
    Update signal matrix if signals aren't producing
    Repeat cycle
```

---

## First Workflow to Build: W1 (Fintech Hiring PM/PMM)

This is the recommended starting point from the signal matrix. The build order:

1. **Clay table:** Companies table with Apollo job signal pull, ICP qualification, people enrichment, email verification, copy routing
2. **Email sequences:** 3 templates (Route A and Route B), 3 steps each
3. **HubSpot pipeline:** Deal stages, properties, lifecycle stage automation
4. **n8n workflow:** Weekly trigger to pull new job signals, push qualified leads to email tool
5. **Monitoring:** Reply tracking, bounce monitoring, weekly metrics review

**Next step:** Run `/build-workflow-spec` on W1 to create the detailed spec.
