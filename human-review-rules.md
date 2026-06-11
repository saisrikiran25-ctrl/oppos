```
# Opportunity OS — Human Review Rules
```

## `## Purpose` 

```
This file defines the deterministic review and escalation rules for Opportunity
OS.
```

```
The purpose of these rules is to make sure the workflow does not rely entirely
on model judgment for decisions that may carry:
```

```
- career risk
```

```
- financial risk
```

- `legal risk` 

- `reputational risk` 

- `eligibility risk` 

- `timing risk` 

```
These rules sit after the AI extraction and fit-analysis steps.
```

```
The AI can:
```

- `summarize` 

```
- extract structure
```

- `suggest fit` 

- `identify possible red flags` 

- `recommend next steps` 

```
But deterministic review rules decide when:
```

- `the output is too risky to trust without oversight` 

- `the user should be warned explicitly` 

- `human review must be forced` 

- `the workflow should avoid overconfident recommendations` 

## `## Core Principle` 

```
**AI can assist. Humans approve.**
```

```
Opportunity OS must always prefer caution over fluency.
```

```
If the workflow is uncertain in ways that could materially affect a user’s:
```

- `application decision` 

- `time investment` 

- `reputation` 

- `communication` 

- `finances` 

- `work eligibility` 

- `project commitment` 

```
then the workflow must set:
```

- ``needs_human_review = true`` 

- ``review_reason = "<clear explanation>"`` 

```
## Review Output Contract
```

```
Whenever review is triggered, the final output must:
```

- `set `needs_human_review` to `true`` 

- `include a readable `review_reason`` 

- `keep `review_reason` concise and meaningful` 

- `avoid raw internal stack traces in the final output` 

- `avoid vague reasons like "AI uncertain"` 

- `prefer business-language explanations` 

```
Good examples:
```

- `"Compensation details are unclear."` 

- `"Deadline appears urgent but is incomplete."` 

- `"Eligibility requirements are ambiguous."` 

- `"External response drafting requires review."` 

- `"Opportunity details appear contradictory."` 

```
Bad examples:
```

- `"Model output confidence low."` 

- `"Parse issue maybe."` 

- `"Potential uncertainty."` 

## `## Review Categories` 

```
Review rules are grouped into these categories:
```

`1. Input quality risk` 

`2. Missing critical details` 

`3. Deadline and urgency risk` 

`4. Compensation and financial risk` 

`5. Legal / contract / policy risk` 

`6. Eligibility and location risk` 

`7. External communication risk` 

`8. Suspicious or scam-like opportunity signals` 

`9. Contradictory or low-confidence outputs` 

`10. Borderline fit / high-effort ambiguity` 

`11. System and parsing failures` 

```
## Rule Priority
```

```
Rules should be applied in this order:
```

`1. Hard failures` 

`2. Missing critical information` 

`3. High-risk content signals` 

`4. Contradictions` 

`5. Communication or commitment generation` 

`6. Borderline fit ambiguity` 

`7. Soft caution signals` 

```
If multiple review conditions match:
```

- `review must remain `true`` 

- `reasons should be deduplicated` 

- `only top 2–4 user-readable reasons should be returned` 

- `reason text should be normalized for clarity` 

```
## Category 1 — Input Quality Risk
```

```
Force review if:
```

- ``opportunity_text` is barely above the minimum threshold and lacks substance` 

- `input is extremely fragmented` 

- `source appears to be partial copy/paste with broken context` 

- `the text is too noisy to determine the real opportunity` 

- `the opportunity appears to be missing the main body of the posting or message` 

```
Examples:
```

- `a one-line forwarded message with no context` 

- `a role title with no details` 

- `a copied post that excludes deadline, company, or ask` 

```
Suggested review reasons:
```

- `"Opportunity details are too incomplete for a confident assessment."` 

- `"The input appears partial or fragmented."` 

```
## Category 2 — Missing Critical Details
```

```
Force review if any of the following are materially missing while the
```

```
opportunity still looks actionable:
```

- `company or organization identity` 

- `role title or opportunity type` 

- `deadline or application window` 

- `expected deliverables` 

- `compensation or stipend clarity when compensation is implied` 

- `location / remote / hybrid / on-site information where relevant` 

- `eligibility criteria` 

- `duration for internship / project / freelance work` 

```
- time commitment expectations
```

```
Examples:
```

```
- "Paid internship" but no stipend range
```

```
- "Urgent freelance work" but no scope
```

- `"Apply soon" with no date` 

- `"Remote preferred" without saying whether remote is allowed` 

```
Suggested review reasons:
```

- `"Important opportunity details are missing or unclear."` 

```
- "Deadline or requirements are incomplete."
```

- `"Work terms are not clear enough to act confidently."` 

```
## Category 3 — Deadline and Urgency Risk
```

```
Force review if the text contains urgency language but the timing is incomplete
or risky.
```

```
Trigger phrases include:
- urgent
```

```
- immediately
```

```
- apply now
- today
- tomorrow
```

```
- this week
- by Friday
- ASAP
- closing soon
```

```
- limited slots
```

```
Force review when:
```

```
- urgency is mentioned but no exact deadline is present
```

```
- a deadline is mentioned but ambiguous
```

```
- the opportunity looks high-priority but timing is unclear
```

```
- contradictory timing statements appear
```

```
- user may need to act within 24–72 hours
```

```
Suggested review reasons:
```

- `"Deadline appears urgent but is unclear."` 

- `"Timing is important and should be verified before acting."` 

```
## Category 4 — Compensation and Financial Risk
```

```
Force review if compensation appears in any unclear, suspicious, or
consequential way.
```

```
Keywords and patterns:
```

```
- stipend
```

- `salary` 

- `compensation` 

- `payment` 

- `paid` 

- `unpaid` 

- `equity` 

```
- commission
- revenue share
```

```
- performance-based
- negotiable
- token payment
- exposure
- certificate only
```

```
Force review if:
- compensation is mentioned but amount is unclear
- compensation is absent in a serious work request
```

```
- the scope looks too large for the pay offered
- unpaid work is framed ambiguously
- compensation language conflicts with workload
```

```
- payment timing is vague
- “great exposure” appears instead of a clear compensation model
```

```
Suggested review reasons:
- "Compensation details are unclear."
```

```
- "Pay and scope may be misaligned."
- "The opportunity has financial terms that should be reviewed."
```

```
## Category 5 — Legal / Contract / Policy Risk
```

```
Always force review if any legal or contractual signals appear.
```

```
Keywords:
```

```
- contract
- agreement
- NDA
- non-compete
- clause
- liability
- legal
- policy
- compliance
- terms
- intellectual property
- IP ownership
- confidentiality
```

```
Force review if:
```

```
- the opportunity references contracts or legal documents
```

```
- the role includes policy-sensitive obligations
```

```
- ownership of work is implied but unclear
```

```
- confidentiality or exclusivity is mentioned
```

- `the user may commit to something legally meaningful` 

```
Suggested review reasons:
```

- `"Legal or contractual language is present."` 

- `"Work terms may have legal implications."` 

- `"This opportunity includes policy or agreement-related risk."` 

```
## Category 6 — Eligibility and Location Risk
```

```
Force review if the opportunity includes unclear or restrictive criteria around:
```

- `degree / year / graduation timeline` 

- `citizenship` 

- `visa / work authorization` 

- `geographic restrictions` 

- `on-site requirements` 

- `remote eligibility` 

- `age or qualification cutoffs` 

- `portfolio / experience thresholds that are implied but not explicit` 

```
Examples:
```

- `"Final years preferred" but user status unknown` 

- `"US only" or "India only"` 

- `"Must be available on-site" without location clarity` 

- `"Open globally" but asks for local availability later` 

```
Suggested review reasons:
```

- `"Eligibility requirements are ambiguous."` 

- `"Location or work mode needs verification."` 

- `"Application constraints may affect fit."` 

```
## Category 7 — External Communication Risk
```

```
Always force review if the workflow generates or recommends outward-facing
communication that could be sent to another person.
```

```
Examples:
```

- `follow-up email draft` 

- `response draft to recruiter` 

- `clarification request` 

- `outreach message` 

- `application message` 

- `proposal reply` 

## `Rules:` 

- `If `follow_up_suggestion` is transformed into a sendable message draft, review is mandatory` 

- `If the workflow recommends replying but the ask is unclear, review is mandatory - If the AI interprets tone or intent in a sensitive message, review is mandatory` 

```
Suggested review reasons:
```

- `"External communication should be reviewed before sending."` 

- `"Reply intent is unclear and needs human judgment."` 

```
## Category 8 — Suspicious or Scam-like Signals
```

```
Force review if the opportunity includes any signals commonly associated with
low-trust or scam-like opportunities.
```

```
Potential signals:
```

- `vague company identity` 

- `unrealistic compensation claims` 

- `poor grammar combined with high-pressure urgency` 

- `no clear deliverables` 

- `payment request from applicant` 

- `unclear contact identity` 

- `suspicious redirect behavior` 

- `role sounds too broad or too good to be true` 

- `recruiter or sender refuses to provide basic details` 

- `multiple contradictions in pay / role / timeline` 

## `Suggested review reasons:` 

- `"Opportunity contains suspicious or low-trust signals."` 

- `"Role details appear inconsistent or potentially unreliable."` 

```
## Category 9 — Contradictory or Low-Confidence Outputs
```

## `Force review if:` 

- `extracted details contradict the source text` 

- `the opportunity type is unclear` 

- `company and role are inconsistent` 

- `deadline signal conflicts with summary` 

- `fit assessment is made from obviously incomplete data` 

- `AI output contains hesitant language and weak evidence` 

- `multiple plausible interpretations exist` 

## `Examples:` 

- `role described as full-time in one place and internship in another` 

- `remote and on-site both appear` 

- `paid and unpaid signals both appear` 

- `urgent but no deadline and low specificity` 

## `Suggested review reasons:` 

- `"Opportunity details appear contradictory."` 

- `"The workflow could not determine a confident interpretation."` 

```
## Category 10 — Borderline Fit / High-Effort Ambiguity
```

## `Force review if:` 

- `fit is `unclear`` 

- `fit is `partial_fit` with missing core requirements` 

- `effort to pursue appears high but fit evidence is weak` 

- `role may require significant tailoring with uncertain return` 

- `the opportunity is interesting but under-specified` 

```
This category is important because users often waste time on opportunities that
are neither clearly good nor clearly bad.
```

## `Suggested review reasons:` 

- `"Fit is borderline and requires human judgment."` 

- `"This opportunity may require significant effort with unclear payoff."` 

```
## Category 11 — System and Parsing Failures
```

```
Always force review if:
```

- `AI output parsing fails` 

- `extraction step fails` 

- `fit-analysis step fails` 

- `required output fields are missing` 

- `fallback mode is used` 

- `malformed JSON is recovered` 

- `any critical node fails and the workflow continues using safe defaults` 

## `Suggested review reasons:` 

- `"The workflow had trouble processing this opportunity reliably."` 

- `"Structured extraction failed and needs manual review."` 

## `Internal note:` 

- `raw technical errors may be logged internally` 

- `final user-facing reason should remain human-readable` 

```
## Deterministic Trigger Matrix
```

```
The workflow should force review when any of these conditions are true:
```

```
### Always trigger review
```

- `legal / contract keywords detected` 

- `parsing failure occurred` 

- `fallback mode was used` 

- `external communication draft was generated` 

- `suspicious / scam-like signals detected` 

- `eligibility ambiguity affects viability` 

```
### Usually trigger review
```

```
- compensation unclear
```

```
- deadline unclear but urgent
```

```
- location unclear
```

```
- company identity missing
```

- `fit is unclear` 

- `opportunity details contradictory` 

```
- key requirements missing
```

```
### Sometimes trigger review
```

```
- partial fit with high effort
```

```
- low-detail referral message
```

```
- weakly specified freelance brief
```

- `opportunity looks real but incomplete` 

```
## Reason Normalization Rules
```

```
Review reasons should be normalized to a small set of clean phrases.
```

```
Preferred phrases:
```

- `"Opportunity details are incomplete."` 

```
- "Deadline appears urgent but is unclear."
```

- `"Compensation details are unclear."` 

- `"Legal or contractual language is present."` 

- `"Eligibility requirements are ambiguous."` 

```
- "Location or work mode needs verification."
```

- `"External communication should be reviewed before sending."` 

- `"Opportunity contains suspicious or inconsistent signals."` 

- `"Fit is borderline and needs judgment."` 

- `"The workflow could not process this opportunity reliably."` 

```
Avoid:
```

- `duplicate reasons` 

- `raw keyword dumps` 

- `internal code messages` 

- `long semicolon chains over 2–4 reasons` 

- `emotionally loaded wording` 

```
## Reason Composition Logic
```

```
If multiple rules trigger:
```

`1. deduplicate reasons` 

`2. prefer highest-risk reasons first` 

`3. cap final displayed reasons to 3` 

`4. join with semicolons or concise sentence form` 

## `Example:` 

```
`"Compensation details are unclear; deadline appears urgent but is unclear;
eligibility requirements are ambiguous."`
```

```
## Human Review Does Not Mean Rejection
```

```
Important:
```

```
A review trigger does NOT mean the opportunity is bad.
```

```
It means:
```

- `action could have meaningful consequences` 

- `information is incomplete` 

- `the workflow should not be over-trusted` 

- `human judgment is needed before proceeding` 

```
The system should preserve nuance and avoid turning review into a negative
verdict.
```

```
## Logging Guidance
```

```
Internally, the workflow should log:
```

- `which review categories triggered` 

- `source input length and type` 

- `whether fallback mode was used` 

- `whether parsing failed` 

- `which fields were missing` 

- `which normalized review reasons were returned` 

```
This logging should support debugging and future refinement of the rules.
```

## `## Versioning` 

```
These rules should be versioned and updated over time based on:
```

```
- false positives
```

- `false negatives` 

- `user feedback` 

- `missed-risk incidents` 

- `new opportunity patterns` 

- `new workflow capabilities` 

```
Every major update should record:
```

- `what changed` 

- `why it changed` 

- `whether the workflow JSON and prompts must also be updated` 

## `## Summary` 

```
Opportunity OS uses AI for interpretation, but deterministic review rules for
control.
```

```
These rules protect users from:
```

- `acting on incomplete information` 

- `trusting risky outputs too quickly` 

- `sending external communication without review` 

- `overlooking legal, financial, eligibility, and timing risks` 

```
The goal is not maximum automation.
```

```
The goal is **safe, decision-support automation that remains useful across both
student and professional opportunity workflows.**
```

