# recruiter-tools

A collection of Claude skills for recruiting and job-search workflows.

## Skills

| Skill | What it does |
|---|---|
| [`hr-job-apply-sarita`](skills/hr-job-apply-sarita) | Personal job-hunting assistant: finds HR/TA openings, scores fit, drafts cover notes and screening answers, tracks applications. |
| [`candidate-shortlister`](skills/candidate-shortlister) | Matches and ranks candidate resumes against a job description, with bias-free scoring and an evidence-based shortlist. |
| [`job-description-writer`](skills/job-description-writer) | Interviews you for role, company, responsibilities, qualifications and perks, then drafts a polished job description. |
| [`recruiter-sourcing`](skills/recruiter-sourcing) | Turns a resume or JD into a ranked candidate shortlist, using boolean/X-ray search strategies for LinkedIn Recruiter, Naukri Resdex and Indeed Resume Search — never by scraping or auto-login. |

## Install

Each skill folder contains a `SKILL.md` plus any `references/`. Zip an individual skill folder and upload it in Claude (Settings → Skills), or point Claude at this repo.

## Privacy

`skills/hr-job-apply-sarita/references/profile.md` and `templates.md` have had direct contact details (phone, email, exact address) redacted since this repo is public. Keep those details in your own private notes instead.
