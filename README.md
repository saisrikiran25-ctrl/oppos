```
# Opportunity OS
```

```
Opportunity OS is a productized workflow package that helps students and
professionals turn messy opportunity inputs into structured decisions and next
actions.
```

```
Instead of manually juggling:
```

```
- internship posts
```

```
- job descriptions
- freelance briefs
- recruiter messages
```

```
- referral texts
```

```
- collaboration invites
```

```
- project opportunities
```

```
Opportunity OS helps convert them into a clear, reusable decision-ready output.
```

```
This package is built as a workflow product, not just a prompt collection and
not just a random automation.
```

```
## What Opportunity OS Does
```

```
Opportunity OS takes a raw opportunity input and returns a structured output
that helps users answer:
```

```
- What is this opportunity?
- Is it relevant to me?
- What is missing or unclear?
- What should I do next?
- How urgent is it?
- Does it need human review before I act?
```

```
The final output includes:
```

```
- `opportunity_summary`
- `opportunity_type`
- `fit_assessment`
- `fit_reason`
- `key_requirements`
- `missing_or_unclear_details`
- `red_flags`
- `recommended_next_steps`
- `application_assets_needed`
- `follow_up_suggestion`
- `priority_level`
- `deadline_signal`
- `needs_human_review`
- `review_reason`
```

```
## Who This Is For
```

```
Opportunity OS is designed for:
```

```
- students applying for internships
- students evaluating project, hackathon, and research opportunities
- job seekers reviewing roles and referrals
```

```
- freelancers evaluating incoming project briefs
- professionals deciding whether to pursue collaborations or contract work
- operators building reusable workflow products for career and opportunity
intake
```

```
## Why This Exists
```

```
Most people do not have an “opportunity workflow.”
```

```
They collect links, screenshots, messages, PDFs, emails, and notes across
multiple apps and then try to decide manually:
```

- `whether an opportunity is worth pursuing` 

- `what is missing` 

- `how to respond` 

- `what assets are needed` 

- `how urgent it is` 

```
Opportunity OS turns that messy intake step into a repeatable workflow.
```

```
This package is based on one key belief:
```

```
**Productizing workflows is more useful than selling prompts.**
```

```
## What’s Included
```

```
This package contains:
```

- ``opportunity-os-spec.md` — product specification` 

- ``human-review-rules.md` — deterministic review logic` 

- ``test-opportunities.md` — sample test cases and expected behavior` 

- ``prompts.md` — prompt templates for AI extraction and fit analysis` 

- ``n8n-workflow.json` — importable workflow file` 

- ``README.md` — setup and usage documentation` 

```
Depending on the version of the package, you may also see:
```

- ``customization-checklist.md`` 

- ``scoring-rubric.md`` 

- ``sample-input.json`` 

- ``sample-output.json`` 

- ``CHANGELOG.md`` 

```
## How It Works
```

```
At a high level, the workflow does this:
```

`1. Receives an opportunity input through a webhook or manual execution` 

`2. Normalizes and validates the input` 

`3. Extracts structure from the opportunity text using AI` 

`4. Parses and validates the AI output` 

`5. Assesses fit and next steps` 

`6. Applies deterministic human-review rules` 

`7. Returns a clean structured JSON response` 

```
The workflow is designed to be helpful without being overconfident.
```

```
## Core Principle
```

```
Opportunity OS follows this rule:
```

```
**Automation organizes. Humans decide.**
```

```
The workflow can:
```

- `summarize` 

- `classify` 

- `extract requirements` 

- `identify missing details` 

- `suggest next steps` 

- `flag risk` 

```
The workflow should NOT:
```

- `auto-apply to opportunities` 

- `send emails automatically` 

```
- submit forms on behalf of users
```

```
- make irreversible decisions without human review
```

```
## Input Format
```

```
The workflow expects input like this:
```

```
```json
{
  "opportunity_text": "string, required",
  "opportunity_type": "job | internship | freelance | project | research |
hackathon | referral | collaboration | other",
  "source_channel": "linkedin | email | whatsapp | telegram | discord | slack |
portal | website | referral | other",
  "user_profile": "optional string",
  "user_goals": "optional string",
  "user_constraints": "optional string",
  "preferred_tone": "neutral | professional | concise",
  "urgency_hint": "optional string",
  "opportunity_url": "optional string"
}
```
```

```
## Example Input
```

```
```json
{
  "opportunity_text": "We are hiring Software Engineer Interns for Summer 2026.
Location: Bangalore (hybrid). Duration: 3 months. Stipend: INR 25,000 per month.
Requirements: strong Python, SQL, APIs, and problem-solving skills. Apply before
June 25, 2026.",
  "opportunity_type": "internship",
  "source_channel": "linkedin",
  "user_profile": "3rd year CS student with Python, SQL, and backend project
experience.",
  "user_goals": "Looking for backend or software internships.",
  "user_constraints": "Prefer Bangalore, Hyderabad, or remote roles.",
  "preferred_tone": "professional",
  "urgency_hint": "",
  "opportunity_url": ""
}
```
```

```
## Example Output
```

```
```json
{
  "opportunity_summary": "A software engineering internship based in Bangalore
with hybrid work, a 3-month duration, and a monthly stipend.",
  "opportunity_type": "internship",
  "fit_assessment": "strong_fit",
  "fit_reason": "The user profile aligns well with the stated Python, SQL, and
project experience requirements.",
  "key_requirements": [
    "Python",
    "SQL",
    "API knowledge",
    "Problem-solving",
    "Project experience"
  ],
  "missing_or_unclear_details": [],
  "red_flags": [],
  "recommended_next_steps": [
    "Tailor your resume to backend and API work",
```

```
    "Prepare GitHub or project links",
    "Apply before the stated deadline"
  ],
  "application_assets_needed": [
    "Resume",
    "Project links"
  ],
  "follow_up_suggestion": "If you apply, follow up once before the deadline if
the process allows.",
  "priority_level": "high",
  "deadline_signal": "clear",
  "needs_human_review": false,
  "review_reason": ""
}
```
```

```
## Setup Requirements
```

```
Before using this workflow, you need:
```

```
- an n8n instance
- access to the n8n editor
- an LLM API credential configured in n8n
- the final `n8n-workflow.json` file
- the prompt content from `prompts.md`
```

```
## How to Import the Workflow
```

```
n8n supports workflow import/export through JSON files in the editor UI.
[web:676][web:686]
```

```
### Steps
```

`1. Open your n8n instance.` 

`2. Go to the workflow editor.` 

`3. Use the top-right menu.` 

`4. Choose **Import from File**.` 

`5. Select `n8n-workflow.json`.` 

`6. Confirm that all nodes and connections appear correctly.` 

`7. Save the workflow.` 

```
After import:
```

- `verify that node connections were preserved` 

```
- reattach credentials where needed
```

- `check that the workflow name imported correctly` 

- `run a test payload before production use` 

```
## Credential Setup
```

```
This workflow should use credential-based auth rather than hardcoded secrets.
```

```
After importing:
```

`1. Open each HTTP Request node.` 

`2. Attach the correct API credential.` 

`3. Verify the endpoint and model configuration.` 

`4. Test the node with a sample input.` 

```
Important:
```

- `do not hardcode API keys inside shared workflow files` 

- `credentials often need to be reselected after import` 

- `credential names may transfer, but actual credential bindings still need verification [web:676][web:686]` 

```
## Prompt Setup
```

```
The AI nodes in the workflow are expected to use prompt content defined in:
```

- ``prompts.md`` 

```
You should:
```

`1. open the AI-related nodes` 

`2. paste the correct system prompt` 

`3. paste the correct user prompt template` 

`4. confirm that the output schema in the prompts matches the expected workflow parser logic` 

```
If you change prompt structure, retest the parser and output validation logic.
```

## `## Human Review Behavior` 

```
Opportunity OS intentionally uses a human-review layer.
```

```
Review may be triggered when:
```

- `compensation is unclear` 

- `deadlines are urgent but incomplete` 

- `eligibility is ambiguous` 

- `legal or contract language appears` 

- `external communication is involved` 

- `opportunity details are contradictory` 

- `parsing or fallback logic was used` 

- `the opportunity shows low-trust signals` 

```
Review does NOT mean the opportunity is bad.
```

```
It means the workflow believes human judgment is still needed.
```

## `## Recommended Test Flow` 

```
Before real usage, test the workflow with:
```

- `one clear internship posting` 

- `one clear job description` 

- `one vague referral message` 

- `one suspicious opportunity` 

- `one too-short input` 

- `one freelance brief with unclear scope` 

```
The expected behavior for these cases is documented in:
```

- ``test-opportunities.md`` 

## `## Safety Notes` 

```
This package is a decision-support tool, not an autonomous job-application
system.
```

```
Do not use it to:
```

- `auto-send external communication without review` 

- `auto-apply to opportunities without checking details` 

- `trust compensation or legal implications blindly` 

- `make important career decisions without verifying facts manually` 

```
Opportunity OS should help users think more clearly, not replace judgment.
```

## `## Customization` 

```
This workflow is meant to be adapted.
```

```
You can customize:
```

- `supported opportunity types` 

```
- input schema
- fit scoring logic
- review sensitivity
- priority logic
- prompt tone
- follow-up behavior
- output fields
- integrations added after the final response step
```

```
Examples of possible extensions:
- Airtable logging
- Notion tracking
- Google Sheets pipeline
- reminder/calendar sync
- opportunity ranking dashboard
- resume-tailoring companion workflow
- outreach drafting workflow
```

```
## Suggested File Order for Builders
```

```
If you are extending or rebuilding Opportunity OS, use this order:
```

```
1. `opportunity-os-spec.md`
```

```
2. `human-review-rules.md`
3. `test-opportunities.md`
4. `prompts.md`
```

```
5. `README.md`
```

```
6. `n8n-workflow.json`
```

```
This keeps the workflow grounded in product behavior rather than reverse-
engineering logic from the JSON.
```

```
## Troubleshooting
```

```
### The workflow imports but won’t run
Check:
```

```
- credentials attached correctly
```

```
- API endpoint valid
- model name configured
- required prompts pasted in AI nodes
```

```
### The output is malformed
Check:
- prompt output schema
```

```
- parser logic in code nodes
- whether the AI response includes code fences or extra commentary
```

```
### Too many opportunities are flagged for review
Check:
```

```
- human review rules
```

```
- compensation / urgency triggers
```

```
- fit ambiguity thresholds
- fallback or parser failure behavior
### The workflow feels too generic
Check:
- user profile quality
- user goals / constraints quality
- prompts for fit analysis
- opportunity-specific scoring logic
```

## `## Versioning` 

```
You should version the workflow and update docs together.
```

```
Whenever you change:
- parser expectations
- prompt structure
```

```
- review rules
- fit logic
- output schema
```

```
you should also update:
- tests
```

```
- README
- changelog
- workflow JSON
```

```
## Limitations
```

```
Opportunity OS v1 does not:
- browse the web automatically for extra company information
```

```
- verify whether an opportunity is real
- guarantee role legitimacy
- optimize resumes directly
- send follow-up emails automatically
- maintain a historical opportunity database by itself
```

```
These may be added in future versions.
```

```
## Philosophy
```

```
Opportunity OS is not “AI for job search.”
It is a **productized opportunity intake workflow**.
```

```
That distinction matters.
```

```
The value is not just in generation.
The value is in:
```

```
- structure
```

```
- repeatability
- guardrails
- decision support
```

- `reusable workflow design` 

```
## Summary
```

```
Opportunity OS helps students and professionals turn messy opportunities into
structured action.
```

```
It is most useful when treated as:
```

- `a reusable workflow package` 

- `a decision-support tool` 

- `a productized system for opportunity intake and evaluation` 

```
Not just a prompt.
```

```
Not just an automation.
```

```
A workflow product.
```

