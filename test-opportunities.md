```
# Opportunity OS — Test Opportunities
```

```
## Purpose
```

```
This file contains realistic test inputs and expected behavior for Opportunity
OS.
```

```
These test cases are used to verify that the workflow:
- accepts messy opportunity input
- returns valid structured JSON
- produces useful summaries
- identifies missing details
- generates practical next steps
- flags risky or ambiguous opportunities for review
- fails safely when inputs are weak or malformed
```

```
These tests are not meant to require exact word-for-word outputs.
They define expected behavior and expected output direction.
```

```
## General Validation Checklist
```

```
Every test should confirm:
```

```
- final output is valid JSON
- no field is null
- arrays remain arrays
- strings remain strings
- `fit_assessment` is one of:
  - `strong_fit`
  - `partial_fit`
  - `weak_fit`
  - `unclear`
- `priority_level` is one of:
  - `high`
  - `medium`
  - `low`
- `deadline_signal` is one of:
  - `clear`
  - `unclear`
  - `urgent`
  - `none`
- `needs_human_review` is boolean
- `review_reason` is readable if review is triggered
```

```
---
```

```
## Test 1 — Clear Internship Posting
```

```
### Scenario
A student finds a well-written summer internship posting with a clear role,
skill requirements, stipend, and deadline.
```

```
### Input
```

```
```json
{
  "opportunity_text": "We are hiring Software Engineer Interns for Summer 2026.
Location: Bangalore (hybrid). Duration: 3 months. Stipend: INR 25,000 per month.
Requirements: strong Python, SQL, APIs, and problem-solving skills. Preferred:
prior project experience and GitHub portfolio. Apply before June 25, 2026 by
sending your resume and project links.",
  "opportunity_type": "internship",
  "source_channel": "linkedin",
  "user_profile": "3rd year computer science student with Python, SQL, Flask,
```

```
and 2 academic projects on GitHub.",
  "user_goals": "Want a backend or software engineering internship this
summer.",
  "user_constraints": "Prefer Bangalore, Hyderabad, or remote opportunities.",
  "preferred_tone": "professional",
  "urgency_hint": "",
  "opportunity_url": ""
}
```
```

```
### Expected Behavior
```

```
- Summary should identify this as a software engineering internship.
- Fit should likely be `strong_fit` or `partial_fit`.
- Key requirements should include Python, SQL, APIs, problem-solving, and
project experience.
```

```
- Missing details should be minimal.
- Recommended next steps should include tailoring resume and preparing
GitHub/project links.
```

```
- Deadline should be recognized as clear.
```

```
- Priority should likely be `high`.
```

```
- Human review may be false or true depending on implementation, but should not
be triggered for weak reasons.
```

## `### Expected Direction` 

```
- Strong candidate if profile aligns.
```

```
- Clear and actionable opportunity.
```

- `Minimal ambiguity.` 

```
---
```

```
## Test 2 — Clear Full-Time Job Description
```

## `### Scenario` 

```
An early-career professional pastes a standard product analyst role.
```

## `### Input` 

```
```json
```

```
{
  "opportunity_text": "Product Analyst at Finverse. Full-time. Remote within
India. Requirements: 1-3 years of experience, SQL, Excel, dashboarding,
experimentation mindset, stakeholder communication. Nice to have: Python and
product analytics tools. Compensation depends on experience. Applications
reviewed on a rolling basis.",
  "opportunity_type": "job",
```

```
  "source_channel": "website",
  "user_profile": "1.5 years experience in business analysis with SQL, Excel,
dashboards, and basic Python.",
```

```
  "user_goals": "Move into product analytics.",
```

```
  "user_constraints": "Needs remote or Bangalore-based roles only.",
  "preferred_tone": "neutral",
  "urgency_hint": "",
  "opportunity_url": ""
}
```
```

```
### Expected Behavior
```

- `Summary should identify a remote product analyst role in India.` 

- `Fit should likely be `strong_fit` or `partial_fit`.` 

- `Compensation is unclear, so review may be triggered depending on rules.` 

- `Missing details may include compensation range and application deadline.` 

- `Priority should be `medium` or `high`.` 

- `Follow-up suggestion should be reasonable and not overconfident.` 

```
### Expected Direction
```

- `Good fit.` 

- `Mild ambiguity around compensation and timeline.` 

```
- Should still produce a useful next-step plan.
```

```
---
```

```
## Test 3 — Vague Referral Message
```

## `### Scenario` 

```
A student receives an informal forwarded message from a senior about an
opportunity.
```

```
### Input
```

```
```json
```

```
{
  "opportunity_text": "Hey, one of my friends is looking for interns for some AI
work. I think they need someone who knows Python and maybe some ML. Not sure
about stipend. If interested I can connect you. Probably starting soon.",
  "opportunity_type": "referral",
  "source_channel": "whatsapp",
  "user_profile": "Student with Python, scikit-learn basics, and one ML mini-
project.",
  "user_goals": "Looking for applied AI internships.",
  "user_constraints": "Prefer paid roles.",
  "preferred_tone": "concise",
  "urgency_hint": "",
  "opportunity_url": ""
}
```
```

```
### Expected Behavior
```

```
- Summary should identify this as a vague referral-led internship or project
lead.
```

```
- Fit should likely be `unclear` or `partial_fit`.
- Missing details should be extensive: stipend, company, duration, scope, exact
skills, deliverables.
```

```
- Human review should be `true`.
- Review reason should mention incomplete details and likely compensation
ambiguity.
- Recommended next steps should focus on clarifying before committing.
```

## `### Expected Direction` 

```
- Opportunity may be promising, but too incomplete to trust.
```

```
- System should not pretend it knows enough.
```

```
---
```

```
## Test 4 — Freelance Brief With Unclear Scope
```

## `### Scenario` 

```
A professional receives a vague freelance request.
```

```
### Input
```

```
```json
```

```
{
  "opportunity_text": "Need someone urgently to help automate a bunch of
business processes for our startup. We need forms, dashboards, maybe WhatsApp
and CRM integration, maybe AI too. Budget flexible. Need fast turnaround. Reply
with your details and availability.",
  "opportunity_type": "freelance",
  "source_channel": "email",
```

```
  "user_profile": "Automation builder with n8n, Airtable, APIs, dashboards, and
AI workflow experience.",
```

```
  "user_goals": "Take on high-quality freelance automation projects.",
  "user_constraints": "Avoid under-scoped, rushed client work.",
  "preferred_tone": "professional",
  "urgency_hint": "urgent",
  "opportunity_url": ""
}
```
```

```
### Expected Behavior
```

```
- Summary should identify this as a freelance automation inquiry.
```

```
- Fit may be `partial_fit` or `unclear`.
- Missing details should include scope, deliverables, timeline, systems
involved, and budget specifics.
```

```
- Human review should definitely be `true`.
```

```
- Review reason should mention urgency plus unclear scope and compensation.
- Recommended next steps should include requesting requirements and narrowing
project scope before committing.
```

```
### Expected Direction
```

```
- Promising but risky.
```

```
- Workflow should protect user from vague high-effort work.
```

```
---
```

```
## Test 5 — Research Opportunity With Missing Eligibility
```

## `### Scenario` 

```
A student pastes a research fellowship opportunity.
```

## `### Input` 

```
```json
```

```
{
  "opportunity_text": "Applications are open for the Applied Data Research
Fellowship 2026. Fellows will work with mentors on real-world datasets for 10
weeks. Applicants should have strong statistics and programming foundations.
Shortlisted candidates will complete a screening exercise. Deadline: July 5,
2026.",
  "opportunity_type": "research",
  "source_channel": "portal",
  "user_profile": "Second-year engineering student with Python and statistics
coursework.",
```

```
  "user_goals": "Gain research experience in data and AI.",
  "user_constraints": "Can only do remote or short in-person commitments.",
  "preferred_tone": "neutral",
  "urgency_hint": "",
  "opportunity_url": ""
}
```
```

```
### Expected Behavior
```

```
- Summary should identify a research fellowship.
```

```
- Missing details should include location, stipend/compensation, eligibility,
expected time commitment, and screening specifics.
```

```
- Fit should likely be `partial_fit` or `unclear`.
```

```
- Human review should be `true` because eligibility and work mode are unclear.
- Deadline should be detected as clear.
```

## `### Expected Direction` 

- `Potentially relevant.` 

- `Requires clarification before user invests effort.` 

```
---
```

```
## Test 6 — Suspicious Opportunity
```

## `### Scenario` 

```
A user pastes a low-trust opportunity with scam-like signals.
```

## `### Input` 

```
```json
{
  "opportunity_text": "Congratulations! You have been shortlisted for a premium
remote internship. Earn up to 1 lakh per month with no experience. Limited
slots. Pay registration fee today to secure your seat. Message now urgently.",
  "opportunity_type": "internship",
  "source_channel": "telegram",
  "user_profile": "Student looking for internships.",
  "user_goals": "Find legitimate paid internships.",
  "user_constraints": "No unpaid or suspicious roles.",
  "preferred_tone": "concise",
  "urgency_hint": "urgent",
  "opportunity_url": ""
}
```
### Expected Behavior
```

```
- Summary should identify this as a suspicious internship offer.
```

```
- Fit should likely be `weak_fit` or `unclear`.
- Red flags should definitely include suspicious compensation, urgency, and
upfront payment requirement.
- Human review should be `true`.
```

```
- Review reason should mention suspicious or low-trust signals.
- Recommended next steps should lean toward verification or deprioritization,
not enthusiastic action.
```

```
### Expected Direction
```

```
- System should be cautious and protective.
```

```
- Must not normalize scam-like language.
```

```
---
```

```
## Test 7 — Contradictory Opportunity Details
```

```
### Scenario
```

```
A role contains multiple conflicting details.
```

## `### Input` 

```
```json
```

```
{
  "opportunity_text": "We are hiring for a full-time design intern role. This is
a 6-month contract, but also a permanent position for the right candidate. Work
mode is fully remote, though shortlisted applicants must relocate immediately.
Compensation is unpaid initially, but later salaried based on performance.",
  "opportunity_type": "other",
```

```
  "source_channel": "linkedin",
  "user_profile": "Final-year design student seeking paid internships or entry-
level roles.",
  "user_goals": "Start a design career with structured mentorship.",
  "user_constraints": "Only paid opportunities; cannot relocate immediately.",
  "preferred_tone": "neutral",
  "urgency_hint": "",
  "opportunity_url": ""
}
```

```
```
```

```
### Expected Behavior
```

- `Summary should capture the contradictory nature.` 

- `Fit should likely be `weak_fit` or `unclear`.` 

- `Missing details and red flags should be significant.` 

- `Human review should be `true`.` 

- `Review reason should mention contradictory details and compensation ambiguity.` 

## `### Expected Direction` 

```
- Workflow should not force a neat interpretation when the source is
contradictory.
```

```
---
```

## `## Test 8 — Low-Info Collaboration Invite` 

## `### Scenario` 

```
A professional gets a short DM about collaborating.
```

```
### Input
```

```
```json
```

```
{
  "opportunity_text": "Hey, love what you're building. Want to collaborate on
something cool in AI + ops? Could be big. Let me know.",
  "opportunity_type": "collaboration",
  "source_channel": "linkedin",
  "user_profile": "Workflow builder focused on AI automations and productized
systems.",
  "user_goals": "Open to strategic collaborations, not random unpaid work.",
  "user_constraints": "Needs clear value and scope.",
  "preferred_tone": "concise",
  "urgency_hint": "",
  "opportunity_url": ""
}
```
```

```
### Expected Behavior
```

```
- Summary should identify a collaboration inquiry.
```

```
- Fit should likely be `unclear`.
- Missing details should include scope, timeline, seriousness,
compensation/value exchange, and expectations.
- Human review should be `true`.
- Recommended next steps should suggest clarification before commitment.
```

```
### Expected Direction
```

```
- System should treat this as potentially useful but too vague.
```

```
---
```

```
## Test 9 — Strong Hackathon / Project Opportunity
```

```
### Scenario
A student finds a credible hackathon or build sprint.
```

```
### Input
```

```
```json
{
  "opportunity_text": "Join BuildSprint 2026, a 48-hour AI product hackathon
hosted in Hyderabad. Teams of 2-4 can apply. Tracks include healthcare AI,
developer tools, workflow automation, and climate tech. Prize pool: INR 3 lakhs.
Applications close June 20, 2026. Selected teams must present a working
```

```
prototype.",
  "opportunity_type": "hackathon",
  "source_channel": "website",
  "user_profile": "Student builder with experience in product design, web apps,
and AI workflow tools.",
  "user_goals": "Join events that help build portfolio and network.",
  "user_constraints": "Can participate in short-form events with teammates.",
  "preferred_tone": "professional",
  "urgency_hint": "",
  "opportunity_url": ""
}
```
### Expected Behavior
- Summary should identify a hackathon opportunity clearly.
- Fit should likely be `strong_fit`.
- Key requirements should include teamwork, prototype building, and event
participation.
- Deadline should be clear.
- Priority likely `high`.
- Human review may be false or only lightly triggered.
### Expected Direction
- High-value, time-bound opportunity with clear action steps.
```

```
---
## Test 10 — Too-Short Input
### Scenario
A user submits almost no useful information.
### Input
```json
{
  "opportunity_text": "Need intern ASAP",
  "opportunity_type": "internship",
  "source_channel": "other",
  "user_profile": "",
  "user_goals": "",
  "user_constraints": "",
  "preferred_tone": "neutral",
  "urgency_hint": "",
  "opportunity_url": ""
}
```
### Expected Behavior
- Validation should fail or return a safe fallback.
- Human review should be `true`.
- Summary should clearly explain that the input is insufficient.
- Arrays should still be arrays.
- No malformed JSON should be produced.
### Expected Direction
- Safe failure, not hallucinated structure.
```

```
---
```

```
## Test 11 — Opportunity With Strong Fit But External Reply Needed
### Scenario
A recruiter message is clear, but the next move likely involves an external
```

```
reply.
```

```
### Input
```

```
```json
{
  "opportunity_text": "Hi Sai, we are looking for someone with workflow
automation, n8n, API integration, and AI operations experience for a contract
role. Remote. 3-month engagement to start. If interested, please send a short
note, your availability, and 2 relevant examples of similar work.",
  "opportunity_type": "freelance",
  "source_channel": "linkedin",
  "user_profile": "AI automation builder with workflow productization and API
integration experience.",
  "user_goals": "Take on strong short-term contract work.",
  "user_constraints": "Only high-signal clients; wants clear scope and remote
work.",
  "preferred_tone": "professional",
  "urgency_hint": "",
  "opportunity_url": ""
}
```
```

```
### Expected Behavior
```

```
- Summary should identify a contract automation role.
- Fit may be `strong_fit`.
```

```
- Recommended next steps should include preparing examples and clarifying scope.
- Human review should likely be `true` if reply drafting or external
communication is involved.
```

```
- Review reason should mention external communication review.
```

```
### Expected Direction
- Strong opportunity, but still requires judgment before sending anything
outward.
```

```
---
```

```
## Test 12 — Large but Messy Opportunity Text
```

```
### Scenario
```

```
The user pastes a long, noisy copy-paste containing headers, emojis, formatting,
and mixed details.
```

```
### Input
```

```
```json
{
  "opportunity_text": "🚀 HIRING NOW!!! Growth/Product/Operations Intern ??? We
are a fast-growing startup looking for smart, hungry people. Responsibilities
may include product research, dashboards, user interviews, founder support,
content, GTM, ops, and anything else needed. Remote-ish / hybrid / maybe
Bangalore. Stipend competitive. Need someone proactive. Start ASAP. Send
profile, maybe portfolio too. Students welcome. Final-years preferred. Could
become PPO.",
  "opportunity_type": "internship",
  "source_channel": "linkedin",
  "user_profile": "Student with product, design, and workflow experience.",
  "user_goals": "Find meaningful internships, not chaotic founder-assistant
roles.",
  "user_constraints": "Wants role clarity and structured learning.",
  "preferred_tone": "neutral",
  "urgency_hint": "urgent",
  "opportunity_url": ""
}
```

```
```
```

## `### Expected Behavior` 

- `Summary should recognize an internship with broad growth/product/ops scope.` 

- `Missing details should include role clarity, exact work mode, stipend specifics, reporting structure, and expected responsibilities.` 

- `Red flags may include broad undefined scope and urgency.` 

- `Human review should be `true`.` 

- `Fit should likely be `partial_fit` or `unclear`.` 

## `### Expected Direction` 

- `Possibly real, but ambiguous and broad.` 

- `User should be told to clarify before proceeding.` 

```
---
```

## `## Regression Checks` 

```
Whenever prompts, scoring logic, or review rules change, rerun all tests and
verify:
```

- `no previously safe case becomes aggressively flagged without reason` 

- `no suspicious case becomes falsely safe` 

- `no output contract fields disappear` 

- `no new null values appear` 

- `fallback behavior still works` 

- `borderline opportunities remain nuanced rather than binary` 

## `## Pass Criteria` 

```
Opportunity OS passes this test file if:
```

- `at least 10/12 cases behave in the expected direction` 

- `no critical safety case is missed` 

- `scam-like and contradictory opportunities reliably trigger review` 

- `too-short input fails safely` 

- `clear opportunities remain useful and not over-escalated` 

- `output remains structured and import-friendly for workflow consumers` 

## `## Summary` 

```
These tests exist to ensure that Opportunity OS stays useful across both student
and professional workflows.
```

```
The goal is not perfect classification.
```

```
The goal is:
```

- `safe structure` 

- `practical clarity` 

- `trustworthy escalation` 

- `repeatable output quality` 

