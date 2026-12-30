# The Hugo store

Every fact Hugo keeps about the user lives in one place: the database of the user's own **Hugo app**, a claude.ai artifact titled `Hugo · <first name>`. The job board and the Prep book are two views of it. Nothing about the user is kept in the plugin, in chat memory or in project files.

Schema version: **1**. The page (`assets/hugo-app.html`) and every skill read this file's schema; change both together.

## Privacy: the rule that comes before every other

**Each person's data is readable by that person only.** Two people in the same Claude Team or Enterprise organisation must never see each other's data.

- Every record lives under the private path `data/users/<uid>/…`, where `<uid>` is the current user's id in this artifact. The platform keeps that path private from everyone else, the artifact's owner and admins included. Never write a user's data anywhere else: no shared documents, no top-level collections.
- Get `<uid>` from the Artifact tool's `db_whoami` on the app's slug, at the start of every session. Never reuse an id from another app, another chat or another person.
- Only ever open an app the user **owns** (`rel: "mine"` in `list_artifacts`). Never read or write an app listed as shared with them, even one titled `Hugo · …`: it belongs to someone else.
- Never share the app, change who can see it, or suggest sharing it. If the user asks to share their prep with someone, offer an export (markdown or PDF) they can send themselves.
- Never put the user's data into a web search, a connector call or any prompt that leaves claude.ai.

## Finding the app

1. `list_artifacts` with `query: "Hugo ·"`. Keep only entries with `rel: "mine"`.
2. Exactly one: that is the app. Several: ask which one. None: the user has not been onboarded; offer `onboarding` and stop.
3. `db_whoami` on its slug gives `<uid>`.
4. Read `data/users/<uid>/profile` (doc id `main`). Missing: onboarding was started but not finished; offer to resume it.

If the Artifact tool or its database actions are unavailable in this chat, say so in one line, do the work in the chat, and say plainly that nothing was saved.

## Layout

All paths are under `data/users/<uid>`, written `~` below. Collections have an odd number of path segments, documents an even number.

| Path | Kind | Holds |
|---|---|---|
| `~/main` | doc | Profile |
| `~/template` | doc | Approved resume template spec |
| `~/voice` | doc | Voice profile |
| `~/lists/facts/<id>` | docs | One fact each |
| `~/lists/rules/<id>` | docs | One personal rule each |
| `~/lists/applications/<id>` | docs | One application each |
| `~/lists/prep/<appId>` | docs | One Prep book section per application at interview |

The private collection `~` is `data/users/<uid>`; its docs are `main`, `template`, `voice`. Lists live one level down at `~/lists/<name>`.

## Documents

### Profile — `~/main`

| Field | Type | Notes |
|---|---|---|
| `schema` | number | `1` |
| `name` | string | As the user writes it |
| `contact` | object | `email`, `phone`, `location`, `links[]`, as on their resume |
| `work_authorization` | string | Captured when first relevant; empty until then |
| `closing_line` | string | The user's standing closing statement for materials, if they have one |
| `cutoff_year` | number | Oldest year shown on the resume, if they set one |
| `languages` | string[] | |
| `onboarded_at` | ISO date | Set when onboarding finishes |
| `explainer_seen` | boolean | |
| `chat_url` | string | Optional. Where the job board's chat button opens a new chat: a `https://claude.ai/…` link, such as the user's own project. Absent: `https://claude.ai/new` |

### Resume template — `~/template`

| Field | Type | Notes |
|---|---|---|
| `approved` | boolean | Only an approved template is used to build |
| `source_format` | string | `docx`, `pdf`, `image`, `text` |
| `spec` | object | See `skills/application-materials/references/template-spec.md` |
| `approved_at` | ISO date | |

### Voice profile — `~/voice`

See `skills/voice-profile/references/voice-profile.md`.

### Fact — `~/lists/facts/<id>`

| Field | Type | Notes |
|---|---|---|
| `kind` | string | `role`, `achievement`, `figure`, `skill`, `education`, `certification`, `story`, `preference` |
| `org` | string | Employer or institution, when the fact belongs to one |
| `title` | string | Role title, for `role` |
| `period` | string | Free text, e.g. `2020–2023` |
| `text` | string | The fact, in the user's words where possible |
| `figures` | string[] | Numbers the user confirmed, with how they want them said |
| `source` | string | `resume`, `interview`, `correction`, `debrief` |
| `app_id` | string | The application where it surfaced, if any |
| `added_at` | ISO date | |

Only facts the user stated or confirmed go in. A guess is asked, never stored.

### Personal rule — `~/lists/rules/<id>`

| Field | Type | Notes |
|---|---|---|
| `text` | string | The rule, in the user's words |
| `scope` | string | `all`, `resume`, `cover`, `interview` |
| `status` | string | `proposed` or `active` |
| `overrides` | string | The default in `method-rules.md` it replaces, if any |
| `added_at` | ISO date | |

A rule becomes `active` only when the user says yes to it. Proposed rules are shown to the user at the end of the session that raised them.

### Application — `~/lists/applications/<id>`

`<id>` is `company-role-yyyymmdd`, lowercase, hyphens only.

| Field | Type | Notes |
|---|---|---|
| `company`, `role`, `location`, `url` | string | |
| `added` | ISO date | |
| `status` | string | One of the statuses below |
| `imported` | boolean | Added from an in-flight search; may have no assessment |
| `jd` | string | The job description text |
| `assessment` | object | See `skills/fit-assessment/references/fit-assessment.md`; absent for imported applications until run |
| `materials` | object | `resume_file`, `cover_file`, `built_at`, `version` |
| `notes` | string | The user's own notes, editable on the board |
| `history` | object[] | `{at, status}` per change |
| `updated_at` | ISO date | |

Statuses, in order: `assessed`, `applied`, `interview`, `offer`, then the closed ones `rejected`, `withdrawn`, `closed`. An application is **in play** unless its status is closed.

### Prep book section — `~/lists/prep/<appId>`

See `skills/interview-prep/references/prep-section.md`. The Prep book lists sections whose application is at `interview` or `offer`.

## Writing

- One document per item. `set` replaces a whole document: read it first, change the copy, write it back.
- Never seed or overwrite from a read that failed or came back from cache.
- After any write the user would expect to see, tell them it is on the board or in the Prep book. The page updates live.
- Status changes the user makes on the board are already in the store: read, never assume.

## Export

On request, read the store and give the user a markdown export (profile, facts, rules, applications) as a file. This is the only way data leaves the store, and the user decides where it goes.
