<<<<<<< HEAD
# India Sourcing Skill

A Claude Code skill for India tech hiring sourcing — build candidate pipelines, map Indian tech talent, write outreach messages, and shortlist resumes.

## Overview

This skill provides interactive menu-driven sourcing support for India-based tech roles, with:

- **6 role pipelines**: Backend, Frontend, Full Stack, Mobile, DevOps/Cloud, Data/ML/AI
- **Outreach templates**: LinkedIn, email, and WhatsApp with India-specific best practices
- **Resume screening**: Match scoring and shortlist categories
- **Talent mapping**: Hub profiles (Bangalore, Hyderabad, Pune, Mumbai, Delhi NCR, Chennai) and sourcing strategies
- **India hiring context**: Salary benchmarks (LPA), notice periods, counter-offer awareness, CTC structure, relocation guidance

## Quick Start

```bash
# Add this skill to your Claude Code project
mkdir -p .claude/skills
cp -r /path/to/india-sourcing .claude/skills/

# Or install via the skill system
# The skill auto-loads when placed in .claude/skills/<name>/
```

## Menu Options

When invoked without arguments, presents this menu:

1. **Build Candidate Pipeline** (Recommended) → Select role type → generates full sourcing plan
2. **Write Outreach Messages** → Input candidate profile → creates LinkedIn/email/WhatsApp templates
3. **Shortlist Resumes** → Input screening criteria → generates shortlist with match scores
4. **Map Indian Tech Talent** → Input scope → generates talent map with hub profiles

## India Hiring Notes

Included reference files cover:

- **Salary benchmarks** by experience level, company type (product/GCC/FAANG/service), and city (LPA bands)
- **Boolean search strings** for LinkedIn/Naukri/Instahyre by role category
- **Outreach templates** with Indian context (timing, LPA format, notice period asks, festival avoidance)
- **Hiring quirks**: notice periods (30-90 days), counter-offer rates (30-40%), CTC structure (60-80% fixed), relocation, BGV, bonds

## Directory Structure

```
.claude/skills/sourcing/
├── SKILL.md                # Main skill entry point (required)
├── jobs/
│   ├── build-candidate-pipeline.md    # Dispatcher with 6 role routes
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
    ├── boolean-search-strings.md
    ├── india-hiring-quirks.md
    ├── outreach-templates.md
    └── salary-benchmarks.md
```

## Usage

```bash
# Via Claude Code skill system
/skill sourcing

# Or reference directly in a session
# The skill will present the interactive menu
```

## Customization

- Modify `SKILL.md` to adjust menu options or allowed/disallowed tools
- Update reference files with your company-specific benchmarks
- Add new job recipes under `jobs/` for additional role types
- Adjust `references/` with your preferred search engines or platforms
=======
# Sourcing
9 role-specific pipeline/outreach/shortlist/talent-map recipes - References: Salary benchmarks (LPA bands), Boolean search strings for LinkedIn/Naukri, Outreach templates (LinkedIn/email/WhatsApp), India hiring quirks (notice periods, CTC structurer, offer drops, relocation, bonds, English proficiency, moon-lighting, BGV realities)
>>>>>>> 4a0a7cf2269bf5c21ca799e44e4bf943697f261e
