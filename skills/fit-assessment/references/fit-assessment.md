# Fit assessment: content model

Stored as `assessment` on the application record. Other skills read it back by
these field names, so keep them.

| Field | Type | Holds |
|---|---|---|
| `summary` | string | The role in three or four sentences: what the team owns, what the hire is accountable for, the level, anything unusual (split ownership, early-stage product, regulated domain). |
| `verdict` | string | `apply`, `apply with care`, or `don't apply`, then one or two sentences of why. |
| `requirements` | object[] | One per material requirement in the posting: `{req, status, evidence}`. `status` is `met`, `met strongly`, `partial`, `gap` or `ask`. `evidence` cites stored facts, never invents. `ask` means the facts neither show nor rule it out. |
| `strong` | string[] | The three to five reasons this person fits, each anchored in a specific fact. These are what the materials lead with. |
| `gaps` | object[] | `{gap, bridge, prepare}`: the gap stated plainly; what the user does have that bears on it; what to learn or prepare before an interview. **For interview preparation only: never copied into materials.** |
| `positioning` | string[] | The order the materials should tell the story in: the opening line's angle, then each point, then the close (from the profile's closing line, if any). |
| `open_items` | string[] | Numbered questions, `Q1`, `Q2`, …, each one specific enough to answer in a sentence. Questions that could change the verdict come first. |
| `assessed_at` | ISO date | |

## Quality bar

- **Every claim in `strong` and `requirements` points at a fact the user
  confirmed.** If you find yourself writing a strength that is not in the store,
  it belongs in `open_items` as a question.
- **A gap is a gap.** Do not relabel one as a strength. Do not apologise for it.
- **Specific beats general.** "Ran vendor integrations with three ERP systems"
  beats "strong integration experience".
- **No theorising about the employer.** Describe what the posting says the role
  needs; do not design their product (rule 10).
- **Short.** The user should read it in two minutes.
