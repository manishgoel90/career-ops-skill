# 🎯 AIMM Career Ops

**Your AI job-search operations team, packaged as one Claude skill.**

*Built by **AIMM Consulting LLP***

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757)](.claude/skills/aimm-career-ops/SKILL.md)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-6f42c1)](.claude/skills/aimm-career-ops/SKILL.md)
[![Website](https://img.shields.io/badge/Website-live-c4552f)](https://manishgoel90.github.io/career-ops-skill/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Stop rewriting your resume from scratch for every application. AIMM Career Ops turns Claude into a career coach, resume writer, and application manager — all grounded in *your* real experience, never invented.

---

## Why AIMM Career Ops?

Job hunting is a pipeline, not a one-off task. Most people lose hours to repetitive work: tailoring resumes, guessing at fit, writing the same cover letter ten ways, and losing track of who they applied to. AIMM Career Ops runs that pipeline for you.

- ✅ **Truthful by design** — every output is built only from your resume. No made-up titles, dates, or metrics.
- ⚡ **Fast** — paste a job description, get a fit score and a tailored resume in minutes.
- 🗂️ **Organized** — every application gets its own folder and a row in your tracker.
- 🔒 **Private** — your details stay in your project; nothing is sent anywhere without your say-so.

---

## What it does

| Workflow | What you get |
|---|---|
| 🔍 **Job Fit Evaluation** | A 1–10 fit score, your top 3 strengths, honest gaps, and a clear go / no-go call |
| 📝 **Resume Tailoring** | Your bullets reordered and rephrased to mirror the job's keywords, impact first |
| ✉️ **Cover Letters** | A tight 3-paragraph letter backed by two real examples from your experience |
| 📊 **Application Tracker** | One table for every role: status, next step, and link |
| 🎤 **Interview Prep** | Likely questions, STAR answers from your real work, and smart questions to ask back |
| 🤝 **Outreach Drafts** | Short, personalized LinkedIn and email messages to recruiters and hiring managers |

---

## Quick start

**1. Install the skill**

```bash
git clone https://github.com/manishgoel90/career-ops-skill.git
cp -r career-ops-skill/.claude/skills/aimm-career-ops ~/.claude/skills/
```

Or copy it into a single project's `.claude/skills/` folder.

**2. Add your resume**

Save your resume as `resume.md` in your project folder.

> 💡 Keep `resume.md` out of public repos if it contains your phone number or email.

**3. Ask Claude**

```
Evaluate my fit for this job: <paste JD>
Tailor my resume for Acme Corp's Account Manager role
Write a cover letter for this position
Prep me for my interview tomorrow
Draft a LinkedIn message to the hiring manager
```

---

## See it in action

A fictional candidate, a sample job description, and the fit evaluation the skill produced:

- 📄 [Sample resume](examples/sample-resume.md)
- 💼 [Sample job description](examples/sample-jd.md)
- 🔍 [Fit evaluation output: 7/10, Go](examples/fit-evaluation.md)

---

## What your workspace looks like

```
your-project/
├── resume.md                          # your master resume
└── applications/
    ├── tracker.md                     # every application in one table
    └── acme-account-manager/
        ├── resume.md                  # tailored resume
        └── cover-letter.md            # tailored cover letter
```

---

## Who it's for

- Job seekers applying to many roles who want each application to feel hand-crafted
- Career switchers who need to reframe their experience for a new field
- Anyone tired of generic AI output that invents experience they don't have

---

## Contributing

Ideas, issues, and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). If AIMM Career Ops helped you land an interview, give the repo a ⭐ so others can find it.

## License

[MIT](LICENSE) © 2026 AIMM Consulting LLP

---

## About AIMM Consulting LLP

AIMM Career Ops is created and maintained by **AIMM Consulting LLP**.

📧 Questions, custom career-ops setups, or partnerships: [info@aimmconsulting.in](mailto:info@aimmconsulting.in)
