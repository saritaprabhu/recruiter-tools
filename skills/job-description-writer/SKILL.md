---
name: job-description-writer
description: Write professional, polished job descriptions (JDs) for open roles. Use this skill any time the user asks to write, draft, create, or improve a job description, job posting, job listing, role posting, or JD — for a specific role, department, or company. Make sure to trigger this whenever the user mentions "job description," "JD," "job posting," "hiring for," "write a role for," or wants help describing an open position, even if they don't give all the details up front. This skill always gathers the required inputs (role, company info, responsibilities, qualifications/expectations, and perks/benefits) before writing, rather than guessing or inventing company details.
---

# Job Description Writer

A skill for producing clear, professional, candidate-friendly job descriptions.

## Workflow

### Step 1: Gather the required information

Before drafting anything, Claude must collect the following five categories of information. Never invent specifics about a real company (culture claims, benefits, size, etc.) — if the user hasn't provided something and can't provide it, write a clearly marked placeholder (e.g., `[Add detail about health coverage]`) instead of fabricating it.

1. **Role** — Job title, department/team, seniority level, location/remote policy, and employment type (full-time, part-time, contract, internship).
2. **Company** — Company name, what the company does/industry, and a short description of mission or culture (if available).
3. **Roles & Responsibilities** — The core duties and day-to-day work this person will own. Ask for 4–8 bullet-worthy responsibilities if the user hasn't listed them.
4. **Expectations / Required Qualifications** — Required skills, years of experience, education, certifications, and tools/technologies. Also ask if there are "nice-to-have" qualifications to separate from "required."
5. **Perks & Benefits** — Compensation range (if they want it listed), health/retirement benefits, PTO policy, remote/flexible work perks, learning stipends, equity, or other incentives.

If the user provides a full brief up front covering most of this, do not re-ask for things already given — only ask about clear gaps. Ask concise, grouped questions (not one at a time) so the user isn't interrogated. A good pattern:

> "Got it — before I draft this, a few quick things:
> 1. What's the company and a one-line description of what it does?
> 2. What are the 4-6 main responsibilities for this role?
> 3. What's required vs. nice-to-have in terms of skills/experience?
> 4. Any perks/benefits or salary range you want listed?"

If the user says "just make something up" or "use placeholders," proceed with clearly labeled placeholder text (e.g., `[Company Name]`, `[Insert salary range]`) rather than inventing specific, presentable-as-fact claims.

### Step 2: Draft the job description

Structure the JD in this order:

1. **Job Title** (as an H1 or bold header)
2. **Company Overview** — 2-4 sentences: what the company does, and mission/culture if provided.
3. **Role Overview** — A short paragraph (2-4 sentences) summarizing the position, who it reports to (if known), and why it matters to the team.
4. **Key Responsibilities** — Bulleted list, action-verb led (e.g., "Own," "Design," "Lead," "Collaborate with..."). Keep each bullet to one line where possible.
5. **Requirements / Qualifications** — Bulleted list, split into:
   - **Required**
   - **Nice to have** (only include this subsection if the user gave nice-to-haves)
6. **Perks & Benefits** — Bulleted list.
7. **How to Apply** (optional) — Only include if the user specifies an application process or contact; otherwise omit rather than invent one.

Tone: professional, warm, and concise. Avoid corporate jargon and clichés ("rockstar," "ninja," "fast-paced environment" used as filler, "wear many hats" unless the user explicitly wants that vibe). Write in second person ("you will...") for responsibilities when it reads naturally, since this tends to engage candidates better than third person ("the candidate will...") — but match whatever voice the user asks for.

Keep the whole JD readable in under ~500 words unless the user asks for something longer or more detailed.

### Step 3: Deliver the output

- Default: write the JD directly in the chat reply as formatted Markdown (headers + bullets), since this is a short, read-once piece of writing people often want to tweak back and forth before it's final.
- If the user asks to save it, share it, or wants it as a file (Word doc, Google Doc, PDF, etc.), follow the standard file-creation rules for that format rather than this skill's own logic — e.g., use the docx skill for a Word file, or a Claude Doc if that's available and no specific format was named.
- After presenting the draft, briefly offer to adjust tone, length, or emphasis (e.g., more technical, more casual, shorter, add a DEI statement) — don't over-explain, just one short offer.

## Notes

- If the role is for an internal/fictional/example company and the user just wants to see a sample JD, it's fine to invent plausible-sounding (clearly fictional) details rather than asking the full interview — use judgment on whether this is a real hiring need or a demo/example request.
- Never include discriminatory requirements (age, gender, marital status, etc.) in qualifications — flag it to the user if they ask for one and suggest a legally safer alternative.
- If salary range is requested but not given, ask once; if the user declines, omit the compensation line rather than guessing a number.
