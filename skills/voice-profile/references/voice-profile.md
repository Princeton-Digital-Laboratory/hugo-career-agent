# Voice profile: content model

Stored at `~/voice`.

| Field | Type | Holds |
|---|---|---|
| `summary` | string | Four or five plain sentences the user agreed describe them. |
| `register` | string | Formality and warmth: e.g. "warm, direct, first person, no corporate idiom". |
| `sentences` | string | Typical length and shape: e.g. "short; often starts with the action". |
| `openings` | string | How they open letters and paragraphs. |
| `closings` | string | How they close. |
| `keep` | string[] | Phrases the user uses and wants kept, verbatim, even if they look like stock phrases. |
| `never` | string[] | Words or constructions the user removed or said they never use, verbatim. |
| `evidence` | object[] | `{source: sample|correction, kind, observation, example, at}`. Short quotes only. |
| `updated_at` | ISO date | |

## Rules

- Every `keep` and `never` entry has at least one `evidence` item behind it.
- A `never` entry the user later uses in their own writing is removed.
- No observation is recorded about content (what they did) or about the person
  (personality, background): only about how they write.
- Short quotes: under fifteen words each. Never keep whole samples.
