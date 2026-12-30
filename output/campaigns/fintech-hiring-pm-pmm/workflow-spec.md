# W1: Fintech Hiring PM/PMM/Design

**Status:** COPY-APPROVED 2026-11-21

---

## Section 1: Mother Intent (Trigger) [ENGINE]

**Companies hiring for PM, PMM, or design roles, detected via active job postings.**

Signal-led: the job posting is the trigger. The vertical (fintech) and company attributes are filters, not the intent. Any company posting these roles enters the workflow; ICP filters decide who stays.

Catalog match: "Hiring for [role]" from the Mother Intent Catalog (knowledge-base/playbooks/workflow-anatomy.md).

---

## Section 2: Inclusion / Exclusion [ICP]

### Include

**ICP box:**
- **Industry:** Fintech (primary), adjacent financial services (secondary)
- **Size:** 50-500 employees (primary), 10-49 employees (secondary, founder-led outreach only)
- **Geography:** Nigeria (primary), Kenya, Ghana, South Africa (secondary), UK/US/Canada (tertiary, only if Africa-operating)
- **Non-engineering teams:** Must have or be building product, marketing, or design functions

**Trigger definition:**
- Active job posting for: Product Manager, Product Marketing Manager, Product Designer, UX Designer, UX Researcher, or close variants
- Job post age: less than 30 days old
- Source: Apollo via Clay "Discover Jobs" with keyword filters
- Keywords: "product manager", "product marketing", "product designer", "UX designer", "UX researcher" (title match, not description match)

**Recipient (who we contact):**
1. Head of People / L&D Manager / HR Director (primary buyer), if exists
2. VP Product / VP Marketing / Head of Design (champion), if no L&D function
3. Founder / CEO (at companies under 100 employees)

Priority: contact the most senior person with budget authority for training. At companies with an L&D function, that is the L&D/HR leader. Without one, it is the team lead or founder.

### Exclude

- **Competitors:** Treford, AltSchool Africa, Decagon, any company that sells training/upskilling as its product
- **Existing customers:** Any company already in HubSpot as "Customer" or "Pilot Active"
- **Active pipeline:** Any company with an open HubSpot deal (stage: Contacted through Pilot Proposed). Add new signal as note, do not re-enter
- **Blocklist:** Any company or contact previously marked "Do Not Contact" in HubSpot
- **Non-tech hiring:** Companies posting these titles for non-tech roles (e.g., "Product Manager" at a consumer goods company with no tech product)

---

## Section 3: Sources [ENGINE]

| Source | What it provides | Tool / Action | Cost estimate |
|---|---|---|---|
| Apollo via Clay "Discover Jobs" | Active job postings matching title keywords | Clay action | ~$0.001-0.01/query |
| Apollo via Clay "Enrich Company" | Company firmographics: name, domain, industry, headcount, location, funding | Clay action | ~$0.001-0.01/company |
| Apollo via Clay "Find Person" | Recipient: name, title, email, LinkedIn URL | Clay action | ~$0.001-0.01/person |
| Crunchbase via Clay "Find Organization" | Recent funding rounds (for S5 context-clause) | Clay action | ~$0.01/company |
| Treg email verify (treg.people.email.verify) | Email verification before outreach | Treg call | ~$0.001/verification |
| HubSpot (CRM check) | Dedup: is this company/contact already in pipeline? | HubSpot API or Clay HubSpot integration | Free |

---

## Section 4: Signals Table [ENGINE]

| # | Signal | Role | How it's read | Output |
|---|---|---|---|---|
| S1 | Active job posting for PM/PMM/Design | **Trigger** | Apollo "Discover Jobs" with title keyword match, posted within 30 days | Boolean: TRUE (enters workflow) or FALSE (does not enter) |
| S2 | Open role count (PM/PMM/Design titles) | **Router** | Count of matching open roles per company from Apollo results | Count, clustered: **1** (single hire) / **2-4** (building a team) / **5+** (scaling fast) |
| S3 | Has L&D function | **Router** | Apollo "Find Person" search for titles containing "Learning", "L&D", "Training", "Head of People" at the company. If found: TRUE. If none found: FALSE | Boolean: **TRUE** / **FALSE** |
| S4 | Role type | **Router** | Keyword classification of the job title that triggered S1. "product manager" (not marketing) = PM. "product marketing" = PMM. "designer" or "UX" = DESIGN | Enum: **PM** / **PMM** / **DESIGN** |
| S5 | Recent funding (past 6 months) | **Context-clause** | Crunchbase "Find Organization": last funding date within 180 days | Boolean: TRUE adds a funding reference line. FALSE: omit. **Never routes.** |
| S6 | Headcount growth (past 6 months) | **Context-clause** | Apollo "Enrich Company": compare current headcount to 6-month-ago headcount. Growth > 20% = TRUE | Boolean: TRUE adds a growth reference line. FALSE: omit. **Never routes.** |

---

## Section 5: Routing Matrix with Angles [ENGINE]

Three routing axes: S2 (role count) x S3 (has L&D) x S4 (role type).

S4 (role type) changes only the curriculum reference line, not the angle logic. The real routing is **S2 x S3 = 6 cells**. S4 swaps the curriculum line within each cell. S5 and S6 add optional context-clause lines when TRUE.

### The 6 cells

| Cell | S2 (Roles) | S3 (L&D) | What it tells us (inferred situation) | The angle it earns |
|---|---|---|---|---|
| **A1** | 1 (single hire) | No L&D | Filling one specific gap, probably a replacement or a first-ever PM/PMM/designer. No training infrastructure. This person will learn by doing, with no structured support. The hiring manager will be their only coach. | **"Your new {{role_title}} will learn by trial and error unless you give them structure."** The company has no training system. One new hire, left alone, takes 3-6 months to be productive. Treford's self-paced courses give them a structured ramp from day one, without the company having to build anything. |
| **A2** | 1 (single hire) | Has L&D | One targeted hire, and the company already invests in development. L&D is probably using a generic platform (Udemy, Coursera) or running ad hoc training. The gap is not training in general, it is Africa-specific fintech training. | **"Your L&D team covers the basics. But does your platform teach {{role_type_specific_skill}}?"** Acknowledge the existing investment. Position Treford as the specialist layer: fintech-specific, Africa-specific content that generic platforms don't carry. Complement, don't replace. |
| **B1** | 2-4 (building) | No L&D | Deliberate investment in a function. 2-4 hires means someone decided to build a team. No L&D means these people will all be onboarded ad hoc, learning different things in different ways. No shared language, no shared frameworks. | **"You're building a {{role_title}} team from scratch. If they each learn differently, they'll work differently."** Treford gives the whole team the same curriculum, the same frameworks, the same language. A shared foundation from week one, without hiring an L&D person to build it. |
| **B2** | 2-4 (building) | Has L&D | Building a team, L&D exists. The L&D manager is probably scrambling to onboard 2-4 people into a function they may not deeply understand (fintech PM is niche). They need ready-made content, not more work. | **"Your L&D team has {{open_role_count}} new {{role_title}}s to onboard. Treford is the curriculum they don't have to build."** Speak to the L&D manager's workload. Treford is plug-and-play: assign courses, track progress, report to leadership. The L&D team looks good without building content from scratch. |
| **C1** | 5+ (scaling fast) | No L&D | Rapid growth, no training infrastructure. This company is scaling so fast that onboarding is probably a Notion doc and a Slack channel. The pain is acute: every new hire takes months to be productive, and there's no one to train them. Knowledge is trapped in founders' heads. | **"You're hiring {{open_role_count}} {{role_title}}s with no training system. That's {{open_role_count}} people learning by Slack messages and Notion pages."** The scale makes the problem undeniable. At 5+ hires, the cost of unstructured onboarding is multiplied. Treford gives them a structured onboarding program they can stand up this week. |
| **C2** | 5+ (scaling fast) | Has L&D | Rapid growth, L&D exists but is overwhelmed. The L&D team was built for a smaller company. Now they need to onboard 5+ new hires into specialized roles, fast. They need scale, not more tasks. | **"Your L&D team is built for a team of {{current_headcount}}. You're about to add {{open_role_count}} people. Treford scales with you."** The L&D manager is the buyer here and they're drowning. Position Treford as instant scale: {{courses_count}} courses, live programs, admin dashboard, reporting. Everything they'd need 6 months to build, available now. |

### S4 (Role type) swaps within each cell

- **PM:** "...courses on fintech product management, payment systems, and regulatory compliance, taught by practitioners from {{instructor_companies}}."
- **PMM:** "...courses on product marketing, positioning, and GTM for African markets, taught by practitioners from {{instructor_companies}}."
- **DESIGN:** "...courses on product design, fintech UX, and user research for African users, taught by practitioners from {{instructor_companies}}."

### S5 (Recent funding) context-clause, used when TRUE

Adds: "With your recent raise, you're in the window where every new hire's ramp time compounds."

### S6 (Headcount growth) context-clause, used when TRUE

Adds: "Your team has grown {{headcount_growth_pct}}% in the past six months."

---

## Section 6: Variables Contract [ENGINE]

| Variable | Source field | Exists in branches |
|---|---|---|
| `{{company_name}}` | Clay: company enrichment, name | All cells |
| `{{company_domain}}` | Clay: company enrichment, domain | All cells |
| `{{role_title}}` | S4: role type label ("Product Manager" / "Product Marketing Manager" / "Product Designer") | All cells |
| `{{role_type_specific_skill}}` | S4 lookup: PM = "fintech product management, payment systems, and regulatory compliance" / PMM = "product marketing, positioning, and GTM for African markets" / DESIGN = "product design, fintech UX, and user research for African users" | All cells |
| `{{open_role_count}}` | S2: count of open PM/PMM/design roles | All cells |
| `{{first_name}}` | Clay: people enrichment, recipient first name | All cells |
| `{{recipient_title}}` | Clay: people enrichment, recipient job title | All cells |
| `{{current_headcount}}` | Clay: company enrichment, employee count | All cells |
| `{{headcount_growth_pct}}` | S6: headcount growth percentage (past 6 months) | Only when S6 = TRUE |
| `{{funding_round}}` | S5: most recent funding round type (e.g., "Series A") | Only when S5 = TRUE |
| `{{instructor_companies}}` | Static: "Flutterwave, Interswitch, and Moniepoint" (source: live.treford.africa program pages) | All cells |
| `{{peer_company}}` | Clay: similar company in same vertical, ideally a Treford customer. If no customer data, use placeholder | All cells (fallback to placeholder) |
| `{{courses_count}}` | Static: "100+" (source: treford.africa) | All cells |
| `{{professionals_trained}}` | Static: "25,000+" (source: live.treford.africa, unverified) | All cells |
| `{{sender_first_name}}` | Sending tool: sender profile first name | All cells |

---

## Section 7: Cadence & Channel [ENGINE]

- **Periodicity:** Always-on. Weekly signal pull (Apollo via Clay "Discover Jobs"). New matches enter the sequence every week.
- **Channel:** Email (primary). LinkedIn connect + DM for high-value targets (200+ employees, VP+ title, or banking sector).
- **Sequence:** 3-step email, spaced over 10-14 days (Day 0, Day 4-5, Day 10-14). LinkedIn touchpoint between Email 1 and Email 2 for high-value targets only.
- **Volume cap:** 30-50 emails/day per sending address during ramp. Rotate 3-5 sending addresses.
- **Re-entry:** Contacts who complete the sequence with no reply are archived. Re-enter only on a new signal (new job posting, funding round) after 90 days minimum.

---

## Definition of Done Checklist

- [x] Mother intent: one sentence, signal-led, matched to catalog
- [x] Inclusion: ICP box + trigger definition + recipient, tagged [ICP]
- [x] Exclusion: who's out and why
- [x] Sources: trigger + every enrichment
- [x] Signals table: every read deterministic (boolean/count/regex), every signal's ROLE declared (trigger/router/context-clause)
- [x] Count clusters declared for any count that routes (S2: 1 / 2-4 / 5+)
- [x] Routing matrix WITH the angle column complete (6 cells)
- [x] Branch coverage: every cell's angle survives on the data that exists in that cell
- [x] Variables contract: every {{variable}} mapped to its source field
- [x] Engine/ICP markers on every section
- [x] Cadence & channel declared

---

## Copy

### Email 1 (Day 0, new thread)

**Subject (static, spintax):**
`{{{company_name}} + onboarding|{{company_name}} + new hires|{{company_name}} + team training}`

**Body template:**
```
{{first_name}},

{{e1l1}}

{{e1_context}}

{{e1l2}}

{Worth a conversation?|Open to exploring this?|Relevant to what you're building?}

{Best,|Cheers,}
{{sender_first_name}}
```

#### {{e1l1}} waterfall (S2 x S3, 6 variants, exhaustive)

**+ A1 (S2=1, S3=FALSE):**
{{company_name}} is hiring a {{role_title}}. Most of the fintech-specific knowledge for that role takes months to learn on the job.

**+ A2 (S2=1, S3=TRUE):**
{{company_name}} is hiring a {{role_title}}. Your L&D team probably has the general onboarding covered, but fintech-specific training is harder to find on a standard platform.

**+ B1 (S2=2-4, S3=FALSE):**
{{company_name}} is hiring {{open_role_count}} {{role_title}}s. When each person picks up different tools and frameworks from different sources, building shared standards gets harder as the team grows.

**+ B2 (S2=2-4, S3=TRUE):**
{{company_name}} is bringing on {{open_role_count}} {{role_title}}s. Building onboarding for that many specialized roles is a lot of content to create, even for an established L&D team.

**+ C1 (S2=5+, S3=FALSE):**
{{company_name}} is hiring {{open_role_count}} {{role_title}}s. At that scale, the time between hiring someone and having them fully productive adds up fast.

**+ C2 (S2=5+, S3=TRUE):**
{{company_name}} is adding {{open_role_count}} {{role_title}}s. That's a big batch for any L&D team to onboard into specialized fintech roles.

#### {{e1_context}} waterfall (S5/S6, optional amplifiers)

**+ S5=TRUE, S6=FALSE:**
You raised recently, so getting new hires productive fast probably matters more right now than usual.

**+ S5=FALSE, S6=TRUE:**
Your team has grown {{headcount_growth_pct}}% in the past six months, so you're probably feeling this more acutely.

**+ S5=TRUE, S6=TRUE:**
You raised recently, and your team has grown {{headcount_growth_pct}}% in six months. The pressure on ramp time is probably real.

**+ S5=FALSE, S6=FALSE:**
*(no line)*

#### {{e1l2}} waterfall (S4, 3 variants, exhaustive)

**+ PM:**
Treford runs courses on fintech product management, payment systems, and compliance, taught by practitioners from Flutterwave, Interswitch, and Moniepoint.

**+ PMM:**
Treford runs courses on product marketing, positioning, and GTM for African markets, taught by practitioners from Flutterwave, Interswitch, and Moniepoint.

**+ DESIGN:**
Treford runs courses on product design, fintech UX, and user research for African users, taught by practitioners from Flutterwave, Interswitch, and Moniepoint.

#### Assembled sample (Cell B1 + PM + no context clauses)

```
Subject: acme payments + onboarding

Adaeze,

Acme Payments is hiring 3 Product Managers. When each person picks up
different tools and frameworks from different sources, building shared
standards gets harder as the team grows.

Treford runs courses on fintech product management, payment systems,
and compliance, taught by practitioners from Flutterwave, Interswitch,
and Moniepoint.

Worth a conversation?

Best,
Wole
```

Word count: 52

---

### Email 2 (Day 4-5, same thread)

**Subject:** Re: {same subject as E1} (same thread, automatic)

**Body template:**
```
{{first_name}},

{{e2l1}}

{Should I send over what the {{role_title}} curriculum covers?|Want to see what the {{role_title}} track looks like?}

{Best,|Cheers,}
{{sender_first_name}}
```

#### {{e2l1}} waterfall (S3, 2 variants, exhaustive)

**+ S3=FALSE (no L&D):**
Courses are self-paced, and live bootcamps are designed to run alongside a day job. You assign the tracks, your team learns, and you see their progress on a dashboard. Teams start at 10 seats.

**+ S3=TRUE (has L&D):**
Courses are self-paced, and live bootcamps are designed to run alongside work. Your L&D team assigns tracks by role, monitors completion, and pulls reports from the admin dashboard. Teams start at 10 seats.

#### Assembled sample (Cell B1 + PM, S3=FALSE)

```
Subject: re: acme payments + onboarding

Adaeze,

Courses are self-paced, and live bootcamps are designed to run alongside
a day job. You assign the tracks, your team learns, and you see their
progress on a dashboard. Teams start at 10 seats.

Should I send over what the Product Manager curriculum covers?

Best,
Wole
```

Word count: 47

---

### Email 3 (Day 10-14, same thread)

**Subject:** Re: {same subject as E1} (same thread, automatic)

**Body template (static, heavy spintax):**
```
{{first_name}},

{If someone else at {{company_name}} handles training for new hires, happy to connect with them instead.|If there's someone else at {{company_name}} who owns training decisions, feel free to point me their way.} {If the timing is just off, no worries.|If now's not the right time, all good.}

{Best,|Cheers,}
{{sender_first_name}}
```

No dynamic routing. E3 is a referral ask + graceful close.

#### Assembled sample (Cell B1 + PM)

```
Subject: re: acme payments + onboarding

Adaeze,

If someone else at Acme Payments handles training for new hires, happy
to connect with them instead. If the timing is just off, no worries.

Best,
Wole
```

Word count: 26

---

### LinkedIn (high-value targets only: 200+ employees, VP+ title, or banking sector)

**Touch 0: Connection request**
Empty, no note.

**Touch 1: DM 1 (1-2 days after accepted)**

Dynamic by S3, 2 variants:

**+ S3=FALSE (no L&D):**
{{first_name}}, for the new {{role_title}} roles, are you building onboarding in-house or exploring external training?

**+ S3=TRUE (has L&D):**
{{first_name}}, for the new {{role_title}} hires, is your L&D team handling the fintech-specific training in-house or bringing in something external?

**Touch 2: DM 2 (3-5 days after DM 1, static)**
Asking because Treford has fintech-specific tracks for {{role_title}}s, taught by practitioners from Flutterwave and Interswitch. Happy to share what the curriculum covers if useful.

No Touch 3. Two DMs maximum.
