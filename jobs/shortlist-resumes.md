---
description: Shortlist resumes for India tech roles
---

# Shortlist Resumes for India Tech Roles

## Resume Review Criteria

Ask these questions in sequence:

1. **Role Type** (single select): Software Engineer - Backend, Software Engineer - Frontend, Full Stack Engineer, Mobile Engineer, DevOps / Cloud Engineer, Data Scientist / ML Engineer, AI / Generative AI Engineer, Other: [user enters]

2. **Experience Level** (single select): New Grad (0-1 years), Junior (1-3 years), Mid-Level (3-5 years), Senior (5-8 years), Staff/Principal (8+ years)

3. **Minimum Years Experience**: [user enters number, e.g., "3"]

4. **Location Preference** (multi-select): Bangalore / Bengaluru, Hyderabad, Pune, Mumbai, Delhi NCR, Chennai, Remote anywhere in India, Open to relocation

5. **Key Skills Required** (multi-select): Java / Spring Boot, Python / Django / FastAPI, Node.js / Express, Go, .NET / C#, PHP / Laravel, React / Angular / Vue, Mobile: Swift / Kotlin / React Native / Flutter, AWS / Azure / GCP, Kubernetes / Docker, SQL / NoSQL, Data Structures & Algorithms, System Design, Other: [user enters]

6. **Screening Filters**: Must have current CTC details? Notice period preference? Expected CTC range? Work authorization status? Relocation willingness?

## Shortlist Process

After collecting criteria, generate a shortlist that includes:

### Resume Parsing Checklist
- [ ] Matches years experience requirement
- [ ] Has required tech stack keywords
- [ ] Education from recognized institutions (IITs, NITs, BITS, etc.)
- [ ] Relevant project experience
- [ ] Career progression/ growth trajectory
- [ ] Skills alignment with job requirements
- [ ] Notice period feasibility
- [ ] Salary expectations alignment

### Shortlist Categories
- **Strong Match**: 80-100% alignment
- **Good Match**: 60-79% alignment
- **Consider**: 40-59% alignment
- **Below Requirements**: < 40% alignment

### Output Format
Write shortlist to: `india-resumes-shortlist.md` in current directory with:
- Candidate name
- Current company/role
- Years experience
- Key skills match
- Location fit
- Overall match score
- Recommendation (Interview / Consider / Reject)

### Pipeline Integration
- Connect shortlisted candidates to existing ATS
- Flag for recruiter outreach
- Mark as contacted or reviewed
