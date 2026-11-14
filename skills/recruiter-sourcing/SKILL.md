---
name: recruiter-sourcing
description: Turn a resume or job description into a ranked candidate shortlist for a recruiter, using the official recruiter products (LinkedIn Recruiter, Naukri Resdex, Indeed Resume Search) or a connected sourcing API — never by scraping. Use whenever a recruiter inputs a resume or JD and wants matching candidates, top-N profiles, a sourcing strategy, boolean/X-ray search strings, or help ranking and shortlisting candidates they have pulled. Also use to build a candidate scorecard from an ideal profile, or to dedupe and rank a list of candidates.
compatibility: Uses an official candidate-search API/MCP connector when one is connected; otherwise produces search strategies the recruiter runs in their own LinkedIn Recruiter / Naukri Resdex / Indeed Resume seat and ranks the results they bring back. Never scrapes, never handles credentials.
---

# Recruiter Sourcing Assistant

Input: a resume or a job description. Output: a ranked candidate shortlist (up to the number the recruiter wants, e.g. top 50) built through sanctioned channels.

This skill does **candidate ranking and search-strategy generation**. It does not extract profiles from any platform by automation.

## 0. What this skill will and won't do (don't lecture; just operate within it)

- **Won't** auto-login, handle passwords/OTPs, or drive a browser to harvest profiles from LinkedIn/Indeed/Naukri. Those break platform terms and risk the recruiter's seat.
- **Will** use an official candidate-search API/MCP if one is connected (check first), and otherwise generate search strings + filters the recruiter runs in their own recruiter seat, then rank what they bring back.

## 1. Check for a sanctioned data source

Before anything, check whether an official candidate-sourcing connector is available (e.g. LinkedIn Talent Solutions / Recruiter System Connect, a Naukri Resdex API, or an ATS/sourcing MCP). If a registry search tool exists, search it for "recruiting", "candidate sourcing", "ATS". 

- If one is connected and returns candidate data **with the candidates' consent flow intact** (i.e. the platform's own recruiter product), use it directly.
- If none is connected, say so in one line and proceed with the search-strategy path (Section 3). Don't fabricate a connector.

## 2. Build the Ideal Candidate Profile from the input

Parse the resume or JD into a structured profile. Confirm the key fields with the recruiter in one short round if any are ambiguous.

- **Titles**: primary + acceptable adjacent titles
- **Seniority / years**: target band
- **Must-have skills**: the non-negotiables
- **Nice-to-have skills**
- **Domain / industry**
- **Location / remote / relocation**
- **Company signals**: types of past employers that indicate fit (e.g. product companies, scale)
- **Dealbreakers**: skills, gaps, or constraints that disqualify

Save it to `/mnt/user-data/outputs/ideal-candidate-profile.md`. See `references/profile-schema.md`.

## 3. Generate search strategies (the recruiter runs these in their own seat)

Produce ready-to-paste searches tuned per platform. See `references/search-strategies.md` for the full syntax guide.

- **LinkedIn Recruiter**: boolean strings for keywords, title filters, seniority, location, "open to work" where relevant. Also a Google X-ray string for public profiles as a fallback the recruiter can run manually.
- **Naukri Resdex**: keyword + boolean, experience band, current/preferred location, notice period, CTC range, active-in-last-N-days.
- **Indeed Resume Search**: keyword boolean, title, location radius, last-active filter.

Give 2-3 variants per platform: a tight one (high precision) and a broad one (high recall), and explain the tradeoff in a line.

## 4. Rank and shortlist

When the recruiter brings back candidates (pasted list, CSV, or an export from their seat), score each against the Ideal Candidate Profile using the rubric in `references/ranking-rubric.md`.

- Dedupe across platforms (same person found twice = one row).
- Score 0-100; sort descending; return the top N requested.
- For each: name/handle as given, platform, current title/company, location, **fit score**, **1-line why**, and any **gap/flag**.
- Never invent candidates, scores, or attributes not present in what the recruiter supplied. If data is missing, mark it unknown rather than guessing.

Write the shortlist to `/mnt/user-data/outputs/candidate-shortlist.csv`:
`rank, name, platform, title, company, location, fit_score, why, flags, link`

Then give a short summary: top 5 called out, common gaps across the pool, and a suggested search tweak if the pool is thin or off-target.

## 5. Privacy and handling

- Treat every candidate's data as personal data. Keep it in the recruiter's own outputs; don't send it anywhere or compile it with outside sources.
- Don't enrich candidates by cross-referencing other sites, pulling personal contact details, or building dossiers beyond what the recruiter legitimately sourced.
- If the recruiter asks to export contact info they don't have, point them to the platform's own InMail/contact-reveal feature rather than hunting it elsewhere.

## Things this skill never does

- Scrape, bulk-export, or browser-harvest profiles from any job portal
- Log in for the user, or touch passwords, OTPs, or session tokens
- Bypass CAPTCHA, rate limits, or platform terms
- Fabricate candidates, scores, or attributes
- Assemble personal data about a candidate from sources outside the recruiter's sanctioned search
