---
name: aimm-career-ops
description: AIMM Career Ops — run job-search operations end to end. Use when the user asks to tailor a resume, write a cover letter, evaluate or track job applications, prep for an interview, or draft recruiter/networking outreach.
---

# AIMM Career Ops

Source of truth for the candidate's background: `resume.md` at the repo root. Read it first; never invent experience, titles, dates, or metrics.

## Workflows

### 1. Job fit evaluation
Input: a job description (pasted text or URL).
- Extract must-have and nice-to-have requirements.
- Map each to evidence in `resume.md`; mark gaps.
- Output: fit score (1–10), top 3 strengths, gaps, and a go/no-go recommendation.

### 2. Resume tailoring
- Reorder and rephrase existing bullets to mirror the JD's keywords.
- Lead bullets with impact (action verb + result + metric).
- Keep to 1–2 pages; save as `applications/<company>-<role>/resume.md`.

### 3. Cover letter
- 3 short paragraphs: why this company, proof you can do the job (2 resume-backed examples), close with a clear ask.
- Save next to the tailored resume as `cover-letter.md`.

### 4. Application tracker
Maintain `applications/tracker.md` as a table:
`| Company | Role | Date applied | Status | Next step | Link |`
Statuses: Researching, Applied, Interviewing, Offer, Rejected, Withdrawn.

### 5. Interview prep
- List likely questions (behavioral + role-specific) from the JD.
- Draft STAR answers using only real experience from `resume.md`.
- Add 5 questions for the candidate to ask the interviewer.

### 6. Outreach
- Draft concise (<120 words) LinkedIn/email messages to recruiters or hiring managers, personalized to the role.
- Never send anything; drafts only, unless the user explicitly asks.

## Rules
- Ask for missing inputs (JD, company, role) instead of guessing.
- Keep the user's personal details private; don't paste them into external services.
