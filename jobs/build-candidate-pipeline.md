---
description: Build candidate pipeline for India tech roles
---

# Build Candidate Pipeline

This job helps you build a structured candidate pipeline for India tech roles.

## Step 1: Pick the Role Type

Open with AskUserQuestion, single select, `header: "Role Type"`, `question: "What type of role are you sourcing for?"`, offering exactly these options:

1. Backend Engineer — [backend recipe](${CLAUDE_SKILL_DIR}/jobs/build-candidate-pipeline-backend.md) — Recommended
2. Frontend Engineer — [frontend recipe](${CLAUDE_SKILL_DIR}/jobs/build-candidate-pipeline-frontend.md)
3. Full Stack Engineer — [fullstack recipe](${CLAUDE_SKILL_DIR}/jobs/build-candidate-pipeline-fullstack.md)
4. Data / ML / AI Engineer — [data-ai recipe](${CLAUDE_SKILL_DIR}/jobs/build-candidate-pipeline-data-ai.md)

If the user names Mobile or DevOps/Cloud in the free-text "Other" field, Read and follow:
- Mobile: [mobile recipe](${CLAUDE_SKILL_DIR}/jobs/build-candidate-pipeline-mobile.md)
- DevOps/Cloud: [devops recipe](${CLAUDE_SKILL_DIR}/jobs/build-candidate-pipeline-devops.md)

## Step 2: Read and Follow the Recipe

Read the chosen recipe and follow it as written: it asks the role-defining questions (experience, location, stack, salary band, work model), then generates the full sourcing plan.

## Step 3: Consult the India References

While generating the plan, Read these reference files and use their data rather than guessing:

- [Salary benchmarks by city tier and level](${CLAUDE_SKILL_DIR}/references/salary-benchmarks.md) — for realistic LPA bands
- [Boolean search strings](${CLAUDE_SKILL_DIR}/references/boolean-search-strings.md) — ready-to-paste searches for LinkedIn/Naukri/Instahyre
- [Outreach templates](${CLAUDE_SKILL_DIR}/references/outreach-templates.md) — LinkedIn, email, and WhatsApp message templates
- [India hiring quirks](${CLAUDE_SKILL_DIR}/references/india-hiring-quirks.md) — notice periods, CTC structure, buyouts, offer-drop risks

## Step 4: Deliver

Write the complete sourcing plan to `india-<role>-sourcing-plan.md` in the current working directory, then summarize in chat: target companies, search strings to run, channel priorities, outreach sequence, expected funnel metrics, and the top 3 India-specific risks (notice period, CTC gap, counter-offers).