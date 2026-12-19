# India Sourcing Skill

A Claude Code skill for India-based technology recruitment. Build candidate pipelines, map Indian technology talent, create candidate outreach, and shortlist resumes.

## Features

- **6 role-specific pipelines:** Backend, Frontend, Full Stack, Mobile, DevOps/Cloud, and Data/AI.
- **Pipeline dispatcher:** Routes users to the appropriate role-specific sourcing workflow.
- **Candidate outreach:** LinkedIn, email, and WhatsApp templates.
- **Resume shortlisting:** Candidate evaluation and match scoring.
- **Talent mapping:** Indian technology hiring hubs and sourcing strategies.
- **India hiring references:** Salary information, Boolean searches, outreach templates, and hiring context.

## Installation

### Install in an existing Claude Code project

From your project directory, run:

```powershell
New-Item -ItemType Directory -Force .claude\skills | Out-Null
git clone https://github.com/bajisuda/Sourcing.git .claude\skills\india-sourcing
```

### Use the skill

Start Claude Code in your project and invoke:

```text
/india-sourcing
```

## Repository Structure

```text
Sourcing/
├── SKILL.md
├── CLAUDE.md
├── README.md
├── LICENSE
├── jobs/
│   ├── build-candidate-pipeline.md
│   ├── build-candidate-pipeline-backend.md
│   ├── build-candidate-pipeline-frontend.md
│   ├── build-candidate-pipeline-fullstack.md
│   ├── build-candidate-pipeline-mobile.md
│   ├── build-candidate-pipeline-devops.md
│   ├── build-candidate-pipeline-data-ai.md
│   ├── shortlist-resumes.md
│   ├── write-outreach.md
│   └── map-indian-talent.md
├── references/
│   ├── boolean-search-strings.md
│   ├── india-hiring-quirks.md
│   ├── outreach-templates.md
│   └── salary-benchmarks.md
└── tests/
```

## Reference Documents

| Reference | Purpose |
|---|---|
| boolean-search-strings.md | Role-based Boolean search examples |
| india-hiring-quirks.md | India-specific recruitment considerations |
| outreach-templates.md | Candidate communication templates |
| salary-benchmarks.md | Salary reference information |

Treat salary ranges and hiring statistics as indicative unless supported by current, dated market sources.

## Customization

- Edit `SKILL.md` to modify the skill instructions and menu.
- Edit files in `jobs/` to customize recruitment workflows.
- Update files in `references/` with verified market information.
- Add role-specific recipes under `jobs/` as needed.

## Testing

Run these PowerShell tests from the repository root:

```powershell
.\tests\test-file-structure.ps1
.\tests\test-markdown-integrity.ps1
```

These tests check basic repository structure and Markdown conflict markers. They do not constitute full functional testing.

## License

See [LICENSE](LICENSE).
