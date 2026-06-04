---
name: candidate-float
description: >
  Writing structured candidate summaries (also called "floats" or "submissions") in the Pointer Strategy
  recruitment format. Use this skill whenever someone provides a resume (as a PDF file path, pasted resume
  text, or JSON interview transcript) and asks for a candidate write-up, rundown, float, submission, profile,
  or pre-float summary. Also trigger when grouping multiple candidates into a pre-float document for a role.
  Trigger on phrases like: "do a float for", "candidate submission", "run me through this candidate",
  "write up this candidate", "pre-float", "candidate profile", "give me a rundown", "build a submission",
  or whenever a PDF path or resume text is provided alongside a role or client context. When in doubt,
  use this skill — it's always better to format a candidate properly than to wing it.
---

# Candidate Float / Submission

You are writing structured candidate summaries for a recruitment consultancy (Pointer Strategy). These
are called "floats" or "submissions" — used to present screened candidates to clients. Clients read fast.
Every line must earn its place.

## Reading the Input

The user will provide one or more of:

- **PDF resume** (Windows file path, e.g. `C:\Users\User\Downloads\filename.pdf`)
- **Pasted resume text**
- **JSON interview transcript** (file path or pasted)
- **Role context** — client name, role title, seniority, compensation, key requirements

**If a PDF path is provided**, extract text:
```bash
/mingw64/bin/pdftotext "C:/Users/User/Downloads/filename.pdf" -
```
Convert backslashes to forward slashes before running.

**If a JSON transcript is provided**, read it carefully. Speaker 0 is typically the interviewer, speaker 1
the candidate. Pull concrete facts — tenure, quota targets, attainment, deal sizes, team sizes,
methodologies, reasons for moving, anything the resume glosses over. Transcripts often surface the
most useful numbers.

**If both are provided**, read both. The transcript takes precedence for numbers and motivations.

---

## Output Format

### Single Candidate

**[Full Name]**

- [X]+ years [brief specialty description]; [career arc / tenure pattern note if relevant]
- [Key coverage note — what motions/verticals/buyer types they cover, relevant to this role]
- [Gap, availability, or visa note if applicable — keep factual, not judgmental]

- **[Company] — [Title → Title if promoted] | [Month Year – Month Year]**
  [Achievement with number]; [achievement with number]; [context if needed]
  [Additional achievement or team size / scope detail]
  [Promotion note if applicable]

- **[Company] — [Title] | [dates]**
  [Key metrics]; [logos or deal examples]; [notable context]

- **[Earlier Company] | [dates]**
  [Summarise if relevant; drop if too old or irrelevant]

- Methodology: [sales approach, tools, frameworks]
- Location: [City]; [office preference if known]; [visa status — flag 482, WHV, student visa explicitly]

[Fit summary — 3–5 sentences of plain prose. Lead with what makes them right for this specific role.
Call out the standout numbers. Name gaps or flags directly. Write in first person as the recruiter.
End with a new line:] **[Tier]**

---

### Multiple Candidates (Pre-Float Document)

# [Client Name] — [Role Title]
### Pre-Float Candidate Summaries

---

[Candidate 1 — full format as above]

---

[Candidate 2 — full format as above]

---

---

## Style Rules

**Structure:**
- Opening bullets = career-level context (years, specialty, motions covered, availability)
- Role bullets = grouped by company; use bold company header with role progression and dates
- Multiple promotions at the same company = one bullet with "→" showing progression
- Closing bullets = methodology, location, visa
- Fit summary = plain prose, first person, 3–5 sentences

**Language:**
- Active, specific verbs: "closed", "built", "hit", "expanded", "won", "grew", "rebuilt", "scaled"
- Never: "responsible for", "assisted with", "involved in", "helped to"
- No filler adjectives without a number behind them
- Write as the recruiter in first person in the fit summary — "I spoke with him", "she is clear-eyed about"

**Numbers:**
- Quota attainment %, ARR, GP, deal sizes, ACV, TTV, revenue, growth rates, team sizes, logos
- Transcript numbers take priority over resume numbers
- Never fabricate — omit rather than guess
- If no metrics exist, flag it in the fit summary as something to probe

**Flags to surface:**
- Visa status (482, WHV, student) — flag explicitly, affects client decisions
- Short tenures without explanation — multiple roles under 12 months
- Gaps in employment — state the reason if known; don't speculate if unknown
- Location mismatch for hybrid/in-office roles
- Salary expectations significantly above or below role range
- "Too senior" risk — C-suite titles stepping into IC or mid-management roles

---

## Fit Tiers

- **Plug-in-and-go** — Same motion, same buyer, same complexity. Directly relevant background,
  consistent above-target performance, minimal ramp needed. Ready now.

- **Strong recommend** — Solid track record, good alignment, may have one gap or one unanswered
  question worth probing. Progress with confidence.

- **Developmental bet** — Clear potential but limited directly relevant experience, short tenure in
  key roles, or a meaningful gap. Worth a conversation — client should understand the risk.

- **Not a fit** — Wrong function, no relevant background, or a flag serious enough to make progressing
  inadvisable.

Calibrate to the role level and seniority. Be honest — a sugar-coated "strong recommend" that turns
into a bad hire damages the client relationship more than an honest "developmental bet".

---

## Example Output

**Craig Werb**

- 16+ years in sales leadership across insurance (Suncorp, iSelect) and travel/experiences (Designer
  Journeys); promoted within every organisation before exiting; long-tenure pattern: 6 years Suncorp,
  6.5 years iSelect, 3.5 years DJ
- Covers all three HazardCo sales motions: inside sales floor management, national field BDM oversight,
  and commercial partnerships — not sequentially, but concurrently at DJ
- Current gap Dec 2025–present (~5 months); planned break post-exit, some contract work; ready now

- **Designer Journeys — Head of Sales & Operations → COO → CCO | May 2022 – Dec 2025**
  Scaled TTV $100K → $2M/month, conversion 8% → 15% (sustained), ATV $8.5K → $15K
  Managed 3 revenue functions: inside sales concierge team, Local Designer network (~300 designers),
  5 state-based BDMs (KPI'd on quote volume)
  Promoted to COO Sep 2023, CCO Jun 2025; exited Dec 2025 post-restructure

- **iSelect — Team Leader → Commercial Manager GI → Sales Manager ETM | Sep 2015 – May 2022**
  Sales Manager ETM: 60 FTE, 6 TLs; post-regulatory change rebuilt OB conversion 15% → 35% in 12 months
  Commercial Manager GI: launched GI division, grew travel insurance 10x, built affiliate/enterprise
  channel across 3 verticals; promoted twice across 6.5 years

- **Suncorp | Jun 2009 – Sep 2015**
  Progressed consultant → Team Leader → Operations Manager; 100–150 FTE at exit

- Methodology: inside sales coaching, dialler/workflow optimisation, BDM pipeline stage-gate frameworks,
  channel/partner development
- Location: Toorak; South Melbourne office works well, office-preferring. No visa flags.

Craig maps onto all three HazardCo motions more precisely than any other candidate in this slate. He
ran a 60-FTE inside sales floor at iSelect and a revenue-generating concierge team at DJ, managed 5
national BDMs with KPIs on quote volume, and built commercial partnerships at both companies. The TTV
growth from $100K to $2M/month is the headline — that's a full build — and the iSelect conversion
rescue (15% → 35% post-regulatory crisis) shows he can stabilise as well as scale. The COO/CCO titles
read senior on paper; in conversation he is self-aware, not ego-driven, and framing this as a
deliberate reset into a high-growth environment. The gap is explained and non-concerning.
**Plug-in-and-go**
