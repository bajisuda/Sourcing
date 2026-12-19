# India Sourcing Skill

This project contains a Claude Code skill for India tech hiring sourcing.

## About

Build candidate pipelines, map Indian tech talent, write outreach messages, and shortlist resumes for India-based tech roles. The skill covers 6 major hiring hubs (Bangalore, Hyderabad, Pune, Mumbai, Delhi NCR, Chennai) and provides role-specific pipelines for Backend, Frontend, Full Stack, Mobile, DevOps/Cloud, and Data/ML/AI positions.

## Key Features

- **Interactive menus** driven by `AskUserQuestion` — no configuration needed
- **Role-specific sourcing plans** with search strings, target companies, channels, outreach sequences, and pipeline metrics
- **India-specific references**: salary benchmarks (LPA), boolean search strings, outreach templates, hiring quirks (notice periods, counter-offers, CTC structure)
- **WhatsApp outreach** — critical channel in India for candidate engagement
- **Resume shortlisting** with match score categories (Strong/Good/Consider/Reject)

## File Layout

```
.claude/skills/sourcing/
├── SKILL.md              # Entry point & menu (required by skill system)
├── README.md             # Setup & usage documentation
├── jobs/
│   ├── build-candidate-pipeline.md    # Dispatcher — routes to 6 role recipes
│   ├── build-candidate-pipeline-backend.md
│   ├── build-candidate-pipeline-frontend.md
│   ├── build-candidate-pipeline-fullstack.md
│   ├── build-candidate-pipeline-mobile.md
│   ├── build-candidate-pipeline-devops.md
│   ├── build-candidate-pipeline-data-ai.md
│   ├── write-outreach.md
│   ├── shortlist-resumes.md
│   └── map-indian-talent.md
└── references/
    ├── boolean-search-strings.md      # LinkedIn/Naukri/Instahyre search strings
    ├── india-hiring-quirks.md         # Notice periods, counter-offers, CTC structure
    ├── outreach-templates.md          # LinkedIn/email/WhatsApp templates
    └── salary-benchmarks.md           # LPA bands by experience/company/city
```

## Usage

In Claude Code, invoke:

```bash
/skill sourcing
```

Or reference directly:

```bash
# The skill auto-loads from .claude/skills/sourcing/
# Select from the 4-menu job options, then follow the chosen recipe
```

## License

MIT — see [LICENSE](LICENSE).