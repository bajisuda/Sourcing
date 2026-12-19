---
name: india-sourcing
description: "Sourcing skill for India hiring: build candidate pipelines, map Indian tech talent, write outreach, and shortlist resumes for India-based roles."
allowed-tools:
  - Read
  - Glob
  - Grep
  - AskUserQuestion
disallowed-tools:
  - CronCreate
  - RemoteTrigger
  - ScheduleWakeup
---

# India Sourcing Skill

This skill helps you build candidate pipelines, map Indian tech talent, write outreach messages, and shortlist resumes for India-based roles.

## Menu Options

When invoked without specific arguments, you will open with this menu. Call AskUserQuestion once, single select, `header: "Job Type"`, `question: "What would you like to do?"`, offering exactly these four options:

1. [Build Candidate Pipeline](${CLAUDE_SKILL_DIR}/jobs/build-candidate-pipeline.md) — Recommended
2. [Write Outreach Messages](${CLAUDE_SKILL_DIR}/jobs/write-outreach.md)
3. [Shortlist Resumes](${CLAUDE_SKILL_DIR}/jobs/shortlist-resumes.md)
4. [Map Indian Tech Talent](${CLAUDE_SKILL_DIR}/jobs/map-indian-talent.md)

"Build Candidate Pipeline" is the recommended pick — it carries "(Recommended)" and goes first; the other three keep this order.

Then Read the chosen job's recipe and follow it.

## India Hiring Context

India is one of the world's largest tech talent pools, with major hiring hubs in:
- **Bangalore (Bengaluru)** - Silicon Valley of India, massive startup and tech ecosystem
- **Hyderabad** - Growing IT and pharma tech hub
- **Pune** - Major auto, manufacturing, and software hub
- **Mumbai** - Financial services and media tech
- **Delhi NCR** - Government, consulting, and growing startup scene
- **Chennai** - Auto, manufacturing, and software services

Key platforms for Indian tech talent:
- Naukri.com (most popular job portal)
- LinkedIn (growing adoption)
- Referrals and employee networks
- Coding communities: Meetups, HackerRank, CodeChef
- University placement cells (IITs, NITs, IIITs)

## Candidate Personas

- **New Grad**: Recent engineering graduate (2023-2026), looking for first job, tech stack: Java, Python, JavaScript, React
- **Mid-Level**: 3-7 years experience, specialization in backend (Node.js, Java, Go) or frontend (React, Angular, Vue)
- **Senior Staff**: 8+ years, architecture, system design, leadership experience
- **Specialized**: AI/ML, Data Science, DevOps, Cloud architecture

## Common Indian Tech Skills

- **Backend**: Java, Python, Node.js, Go, .NET, PHP, Spring Boot, Django, Express
- **Frontend**: React, Angular, Vue, JavaScript, TypeScript, HTML5, CSS3
- **Mobile**: Swift, Kotlin, React Native, Flutter
- **DevOps**: AWS, Azure, GCP, Docker, Kubernetes, Jenkins, Terraform
- **Data**: SQL, NoSQL, Pandas, NumPy, Tableau, PowerBI
- **Emerging**: Python, Machine Learning, Deep Learning, Generative AI

---

## India Hiring Notes

**Interview process**: Indian companies typically have 3-5 interview rounds (technical + HR). Startups may have 2-3 rounds. Expect coding tests, system design, and behavioral questions.

**Notice periods**: Indian professionals typically have 30-90 days notice periods. Always ask about notice period during initial screening.

**Salary expectations**: Expressed in LPA (Lakhs Per Annum). 1 LPA = ₹1,00,000 per year. Freshers typically expect 6-12 LPA; senior engineers expect 35-60+ LPA.

**Counter-offers**: Very common in India. 30-40% of accepted offers get countered by current employer. 40-60% of countered offers accept the counter.

**Reluctance to relocate**: Strong in India. Even for "relocation" roles, many prefer to stay in their home city.

**CTC structure**: Often includes bonuses, stock options, performance incentives. Fixed component is typically 60-80% of total CTC.

**Work model preferences**: Post-COVID, many prefer remote or hybrid. Office return resistance is common, especially in tech hubs.

**Language**: English proficiency is high in tech roles. Hindi/regional language skills can be a bonus for certain roles.