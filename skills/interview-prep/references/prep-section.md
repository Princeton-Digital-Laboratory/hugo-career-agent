# Prep book section: content model

Stored at `~/lists/prep/<appId>`. The Hugo app renders it and prints it as one
PDF of two pages: the interview sheet, then the quantification sheet. **Each
page must fit on one page**: the page flags an overflow per page instead of
shrinking text. Write tight.

All text fields are plain text. `**double asterisks**` mark bold; nothing else
is interpreted. Never put HTML in a field.

```json
{
  "schema": 1,
  "app_id": "acme-senior-pm-20261217",
  "title": "Acme · Senior Product Manager",
  "interview": { "when": "Fri 18 Dec, 10:00 ET", "format": "Video",
                 "round": "Panel", "with": [ { "name": "", "role": "" } ] },
  "pitch": ["Paragraph 1", "Paragraph 2"],
  "strengths": [ { "title": "Hands-on.", "text": "Evidence in one sentence." } ],
  "weak": [ { "title": "Determined.", "text": "How it shows, and how it is handled." } ],
  "use_cases": [ { "title": "Zero to one: …", "text": "Why, plan, consensus, result with a number." } ],
  "questions": [ { "title": "To the hiring manager.", "text": "\"The question as asked\"" } ],
  "footer": "Habits for this call, one line.",
  "quant": {
    "measure": { "title": "How I'd measure …", "text": "The unit, two metrics, the 60-second version." },
    "numbers": [ { "group": "Employer, years", "figure": "+25% customers in a year", "say": "How to say it" } ],
    "context": ["One line about their context worth knowing"],
    "habits": ["Lead with the number, then the story."]
  },
  "mock": { "who": "Jane", "label": "Mock interview with Jane", "minutes": 45,
            "system": "…persona prompt…", "debrief_context": "…" },
  "ticks": {},
  "debriefs": [ { "at": "2026-12-16", "round": "Round 1", "text": "…" } ],
  "updated_at": "2026-12-17"
}
```

## Page 1: the interview sheet

| Field | Holds | Size |
|---|---|---|
| `pitch` | The elevator pitch, spoken in under 60 seconds: who they are, one proud project with a number, the most relevant recent work, and why this role, in the posting's terms. | 4–5 short paragraphs |
| `strengths` | Three one-word strengths, each with one sentence of evidence from a specific fact. | 3 |
| `weak` | Three weak points: one-word, then how it shows and how the user handles it. Includes the assessment's real gaps, stated from strength (rule 8). | 3 |
| `use_cases` | The stories to have ready: each with why, what they did, who they brought along, the result with a number. Chosen for what this interview will test. | 3–5 |
| `questions` | Questions to ask, each addressed to someone (a panelist's role, or "everyone"), specific to this employer. | 4–6 |
| `footer` | Habits for this call: answer length, numbers early, the user's standing closing line if they want it said. | 1 line |

## Page 2: the quantification sheet

| Field | Holds |
|---|---|
| `quant.measure` | How the user would measure success in this role: the unit of work, the two or three metrics, why, and a 60-second spoken version. Targets are labelled as proposals to set with the team. |
| `quant.numbers` | The user's number bank for this interview, grouped by employer: each confirmed figure and how they want to say it. Never a client's exact figures. |
| `quant.context` | Two or three facts about the employer's own situation that make the numbers land. |
| `quant.habits` | Three or four reminders for delivering numbers. |

`ticks` is written by the page (which points were covered in practice); leave it
as you find it. `debriefs` is append-only.
