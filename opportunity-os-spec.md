```
# Opportunity OS — Product Specification
```

## `## Overview` 

```
Opportunity OS is a productized workflow package that helps students and
professionals turn scattered opportunities into structured decisions and next
actions.
```

```
An "opportunity" can be:
```

- `an internship` 

- `a job posting` 

```
- a freelance brief
```

- `a research role` 

- `a project collaboration` 

- `a hackathon` 

- `a referral message` 

- `a cold outreach reply` 

- `a project invitation` 

- `any semi-structured opportunity that may be worth pursuing` 

```
The core purpose of Opportunity OS is not to "generate text."
Its purpose is to help users evaluate opportunities faster, reduce missed
follow-ups, clarify fit, and make better decisions with a repeatable workflow.
```

```
This product is built as a reusable workflow package, not just a one-off
automation.
```

```
The workflow itself is only one part of the product.
The full product includes:
```

- `workflow logic` 

- `prompts` 

- `review rules` 

- `scoring logic` 

- `tests` 

- `setup documentation` 

## `## Problem` 

```
Students and professionals often manage opportunities in messy, fragmented ways.
```

```
Common problems:
```

```
- Job or internship links are saved but never reviewed properly
- Opportunities arrive through multiple channels: LinkedIn, email, WhatsApp,
Telegram, Discord, Slack, career portals, friends, alumni, recruiters
```

```
- Users do not know whether an opportunity is a strong fit, weak fit, or not
worth pursuing
- Important details like deadlines, location, compensation, eligibility, or
required skills are often missing or buried
```

- `People delay applying because they do not know the exact next steps` 

```
- Follow-ups are forgotten
```

- `Users waste time applying blindly to low-fit roles` 

```
- Students especially struggle to convert internships, projects, hackathons, and
referrals into structured action plans
```

```
- Professionals often lose freelance, collaboration, or internal opportunities
due to poor tracking and inconsistent follow-through
```

```
The result:
```

- `missed opportunities` 

```
- low-quality applications
```

- `weak prioritization` 

- `inconsistent follow-up` 

- `decision fatigue` 

```
## Goal
```

```
Opportunity OS should turn a raw opportunity input into a structured, decision-
ready output.
```

```
The product should help users answer:
```

`1. What is this opportunity?` 

`2. Is this relevant to me?` 

`3. What is missing or unclear?` 

`4. What should I do next?` 

`5. How urgent is it?` 

`6. Do I need human review before acting?` 

`7. What materials or actions are required to move forward?` 

## `## Target Users` 

## `### Primary users` 

- `Students applying to internships` 

- `Students looking for project opportunities` 

- `Students applying to jobs after graduation` 

- `Students participating in hackathons, fellowships, or research programs` 

- `Early-career professionals evaluating job or freelance opportunities` 

- `Professionals evaluating collaborations, contracts, project-based work, or role transitions` 

```
### Secondary users
```

- `Career coaches` 

- `placement cells` 

- `mentors` 

- `founders hiring interns` 

- `agencies or operators who productize workflows for clients` 

```
## Core Use Cases
```

```
Opportunity OS should support these use cases in v1:
```

## `1. Internship intake` 

```
A student pastes an internship posting and receives a structured summary, fit
estimate, missing info, and next steps.
```

## `2. Job intake` 

```
A user pastes a job description and gets a clear opportunity brief plus action
checklist.
```

## `3. Freelance/project brief intake` 

```
A user pastes a client brief or collaboration invite and gets scope
understanding, red flags, and response prep steps.
```

## `4. Referral / outreach message intake` 

```
A user pastes a recruiter or collaborator message and gets an interpretation of
the ask plus recommended actions.
```

## `5. Opportunity triage` 

```
A user submits multiple opportunities separately and uses the output to decide
which ones deserve attention first.
```

## `## Non-Goals for v1` 

```
Opportunity OS v1 should NOT:
```

- `auto-apply to jobs` 

- `automatically send emails or messages` 

- `submit forms on behalf of the user` 

- `scrape protected sites that require login` 

- `guarantee that an opportunity is legitimate` 

- `make final career decisions for the user` 

```
- replace resume building tools
```

```
- replace ATS optimization tools
```

```
- replace full CRM systems
```

```
- replace human judgment in high-stakes decisions
```

```
The workflow should support action and clarity, not autonomous execution.
```

```
## Product Principle
```

```
Opportunity OS follows this rule:
**Automation organizes. Humans decide.**
The workflow should automate:
- summarization
- extraction
- structuring
- classification
- checklist generation
- reminder recommendation
- fit estimation
- red-flag detection
The workflow should NOT autonomously perform:
- final application decisions
- compensation negotiation
- legal interpretation
- external outreach without review
- acceptance or rejection decisions
```

## `## Input Types` 

```
Opportunity OS should accept any of the following as raw input:
```

```
- job description text
- internship description text
- freelance project brief
- collaboration proposal
- recruiter message
- referral message
- pasted email body
- opportunity notes
- opportunity link metadata
- manually entered structured details
### Possible source channels
- LinkedIn
- Email
- WhatsApp
- Telegram
- Discord
- Slack
- career portal
- company website
- Notion doc
- PDF text pasted manually
- direct referral from a friend or mentor
```

```
## Input Contract
```

```
The workflow should expect an input payload like this:
```

```
```json
{
```

```
  "opportunity_text": "string, required, min 30 chars, max 12000 chars",
  "opportunity_type": "job | internship | freelance | project | research |
hackathon | referral | collaboration | other",
  "source_channel": "linkedin | email | whatsapp | telegram | discord | slack |
portal | website | referral | other",
  "user_profile": "string, optional",
  "user_goals": "string, optional",
  "user_constraints": "string, optional",
  "preferred_tone": "neutral | professional | concise",
  "urgency_hint": "optional string",
  "opportunity_url": "optional string"
}
```
```

```
## Input Rules
```

```
- `opportunity_text` is required
```

```
- `opportunity_text` must be trimmed
```

```
- minimum length: 30 characters
- maximum length: 12000 characters before normalization/truncation
- `opportunity_type` should default to `other` if missing or invalid
- `source_channel` should default to `other` if missing or invalid
- `preferred_tone` should default to `neutral`
- optional fields must always become strings, never null
```

```
- the workflow must handle incomplete, vague, and messy input gracefully
```

## `## Output Contract` 

```
The final output should always be a structured JSON object like this:
```

```
```json
{
  "opportunity_summary": "string",
  "opportunity_type": "string",
  "fit_assessment": "strong_fit | partial_fit | weak_fit | unclear",
  "fit_reason": "string",
  "key_requirements": ["string"],
  "missing_or_unclear_details": ["string"],
  "red_flags": ["string"],
  "recommended_next_steps": ["string"],
  "application_assets_needed": ["string"],
  "follow_up_suggestion": "string",
  "priority_level": "high | medium | low",
  "deadline_signal": "clear | unclear | urgent | none",
  "needs_human_review": true,
  "review_reason": "string"
}
```
## Output Rules
```

```
- All strings must always be strings
- All arrays must always be arrays
- No null values
- `needs_human_review` must always be boolean
- `fit_assessment` must always be one of the allowed values
- `priority_level` must always be one of the allowed values
- `deadline_signal` must always be one of the allowed values
- If the model fails, the workflow must return a safe fallback structure
- The workflow must never return malformed JSON as the final output
```

```
## Workflow Stages
```

```
Opportunity OS v1 should follow this high-level workflow:
```

```
1. Capture input
Receive the opportunity payload from webhook or manual execution.
```

## `2. Normalize input` 

```
Trim fields, set defaults, clean enums, cap oversized inputs if needed.
```

```
3. Validate input
Reject empty or too-short opportunity content and return safe fallback output.
```

## `4. Extract structure` 

```
Use AI to extract the basic opportunity structure:
- role or opportunity type
```

```
- company or person
- skills required
- location
- compensation if mentioned
- timeline or deadline if mentioned
- deliverables if relevant
- any obvious ambiguity
```

```
5. Parse and validate extraction output
Ensure JSON shape is correct.
Fallback safely if the AI output is malformed.
```

```
6. Assess fit and next steps
Use either deterministic logic, AI, or a hybrid step to produce:
- fit direction
```

- `fit reason` 

- `next steps` 

- `application assets needed` 

- `follow-up recommendation` 

- `deadline signal` 

`7. Apply deterministic review rules` 

```
Force human review when risk or ambiguity is present.
```

## `8. Format final response` 

```
Return the exact final JSON contract.
```

```
## Review Philosophy
```

```
Human review is essential when:
```

- `compensation is mentioned but unclear` 

- `deadlines are mentioned but incomplete` 

- `legal or contractual language appears` 

- `work authorization or eligibility is unclear` 

- `location or mode of work is ambiguous` 

- `outreach or response drafting is generated` 

- `the opportunity looks suspicious, incomplete, or contradictory` 

- `fit is borderline or unclear` 

- `the workflow produces weak confidence outputs` 

```
The workflow should always err on the side of caution when the opportunity has
career, legal, or financial consequences.
```

```
## Fit Assessment Philosophy
```

```
Fit assessment in v1 should be useful, not overconfident.
```

```
The workflow should classify opportunities into:
```

- ``strong_fit`` 

- ``partial_fit`` 

- ``weak_fit`` 

```
- `unclear`
```

```
This assessment should be based on:
```

- `user profile and goals, if provided` 

- `overlap between opportunity requirements and user context` 

- `clarity of role expectations` 

- `obvious alignment or mismatch` 

- `uncertainty caused by missing details` 

```
The workflow must not pretend to know more than it does.
If data is incomplete, the result should become `unclear` or trigger review.
```

## `## Red Flags` 

```
The workflow should identify red flags such as:
```

```
- vague compensation
```

```
- unclear deliverables
```

```
- no deadline but high urgency language
```

```
- unrealistic scope for pay offered
```

- `unpaid work framed as “great exposure”` 

- `suspicious or contradictory details` 

```
- missing company identification
```

```
- unclear work terms
```

- `pressure tactics` 

- `missing eligibility information` 

- `odd communication quality in supposed professional opportunities` 

```
Red flags should be helpful warnings, not absolute judgments.
```

## `## Recommended Next Steps` 

```
The workflow should generate next steps that are concrete and actionable.
```

```
Examples:
```

- `tailor resume for X requirement` 

- `prepare project examples related to Y` 

```
- ask for deadline clarification
```

- `confirm stipend / salary range` 

- `verify location and work mode` 

- `reply with interest and request more details` 

```
- prepare portfolio links
```

```
- gather proof of specific skills
```

```
- prioritize this opportunity within 24 hours
```

- `deprioritize unless missing details are clarified` 

```
The workflow should avoid generic advice like:
```

```
- “work hard”
```

- `“do your best”` 

- `“consider applying”` 

```
## Priority Logic
```

```
Priority should be inferred from:
```

```
- deadline urgency
```

- `opportunity quality` 

- `fit direction` 

- `effort required` 

- `clarity of next steps` 

- `seriousness of the opportunity` 

## `Suggested interpretation:` 

- ``high`: strong or urgent opportunity with clear action path` 

```
- `medium`: potentially valuable but needs clarification or prep
```

- ``low`: weak fit, low clarity, or lower-value opportunity` 

```
## Fallback Behavior
```

```
If validation fails, return safe output such as:
```

```
```json
{
  "opportunity_summary": "Input validation failed. Please provide a more
complete opportunity description.",
  "opportunity_type": "other",
  "fit_assessment": "unclear",
  "fit_reason": "Not enough valid input was provided.",
  "key_requirements": [],
  "missing_or_unclear_details": [],
  "red_flags": [],
  "recommended_next_steps": [],
  "application_assets_needed": [],
  "follow_up_suggestion": "",
  "priority_level": "low",
  "deadline_signal": "none",
  "needs_human_review": true,
  "review_reason": "Opportunity text missing or too short."
}
```
```

```
If AI parsing fails, return a safe, minimal structure and force review.
```

## `## Constraints` 

- `Must be designed as a reusable workflow package` 

- `Must be importable as an n8n workflow JSON` 

- `Must not hardcode secrets` 

- `Must support credential-based auth` 

- `Must fail softly` 

- `Must be maintainable through prompt file updates` 

- `Must separate AI judgment from deterministic review rules` 

- `Must not require a frontend` 

- `Must be useful for both students and professionals` 

- `Must support partial and messy data` 

## `## Success Criteria` 

```
Opportunity OS v1 is successful if it can reliably:
```

- `convert raw opportunity text into structured output` 

- `help users understand whether the opportunity deserves attention` 

- `highlight missing details before the user acts` 

- `reduce follow-up and decision friction` 

- `give concrete next steps` 

- `safely flag risky or ambiguous cases for review` 

- `operate as a reusable workflow package, not a one-off experiment` 

## `## Verification Criteria` 

```
The workflow should be tested against:
```

- `clear internship posting` 

- `clear job description` 

- `vague referral message` 

- `freelance brief with unclear scope` 

- `research opportunity with missing eligibility` 

- `suspicious or low-quality posting` 

- `malformed or too-short input` 

```
Each case should confirm:
```

- `final JSON shape is valid` 

- `no nulls appear` 

- `arrays remain arrays` 

- `fit assessment is plausible` 

- `review flags trigger appropriately` 

- `fallback behavior works safely` 

## `## Future Extensions` 

```
Possible v2 extensions:
```

- `batch opportunity ranking` 

- `opportunity comparison mode` 

- `resume tailoring companion workflow` 

- `outreach draft workflow` 

- `interview prep workflow` 

- `reminder/calendar integration` 

- `portfolio asset generation` 

- `company or opportunity enrichment from URLs` 

- `dashboard or history layer` 

## `## Summary` 

```
Opportunity OS is a workflow product that transforms messy opportunity inputs
into clear, structured, decision-ready outputs.
```

```
It is designed for students and professionals who need help evaluating
opportunities consistently and acting on them intelligently.
```

```
The key idea is not “AI-generated text.”
```

```
The key idea is **productized workflow infrastructure for opportunity intake,
evaluation, and next-step planning.**
```

