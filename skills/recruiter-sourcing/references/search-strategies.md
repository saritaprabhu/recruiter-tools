# Search Strategy Syntax

Generate these for the recruiter to paste into their own seat. Never run them as automated scraping.

## Boolean basics (all three platforms)
- AND is implicit between terms; use OR inside parentheses for synonyms; quotes for phrases; NOT or `-` to exclude.
- Example skill cluster: `("iOS" OR Swift OR SwiftUI) AND ("SDK" OR "framework") NOT recruiter`

## LinkedIn Recruiter
- Keywords box: boolean as above. Use Title and Seniority filters rather than cramming titles into keywords.
- Spotlights: "More likely to respond", "Open to work", "Rediscovered candidates".
- Google X-ray fallback (manual): `site:linkedin.com/in ("Senior iOS Engineer" OR "Lead iOS") (Swift OR SwiftUI) "Bengaluru"`

## Naukri Resdex
- Keyword + boolean in the search box; set Experience band, Current/Preferred location, Notice period, Annual salary range.
- Use "Active in last 15 days" for responsive candidates.
- Tag must-have skills as mandatory keywords; nice-to-haves as optional to widen recall.

## Indeed Resume Search
- Keyword boolean + job title + location with radius.
- Filter by "Last active" and "Willing to relocate" where shown.

## Precision vs recall
- Tight variant: all must-haves mandatory, exact titles, narrow location, recent activity.
- Broad variant: must-haves only, adjacent titles via OR, wider radius, longer activity window.
