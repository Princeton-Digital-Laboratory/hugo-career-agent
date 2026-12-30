# Hugo: Career Agent · design record

| Field | Value |
|---|---|
| Level | Project |
| Programme | Princeton Digital Laboratory agentic assistant program |
| Capability | Career advice for one person. Iteration 1: the job application side, from job description to interview |
| Status | published |
| Date | 2026-12-17 |
| Built against | Agentic assistant architecture (MPF), Lambert 2026, as applied in vulcan-ai-engineering-agent 1.0.2; knowledge contract and pattern propagation process *not versioned*; design record template: Vulcan's content model, markdown rendering |

Source: `Hugo_Vulcan_Brief_2026-12-17.md` (Career assistant project), plus the decisions of 2026-12-17 recorded in section 4.

## 1. What this agent is

Hugo is a career advisor for one person. Iteration 1 covers the job application side: Hugo helps them run their own job search. They paste a job description; Hugo assesses the fit against what it knows of them, interviews them to close the gaps, builds a tailored resume and cover letter in their voice, and prepares them for each interview with a two-page interview sheet and a mock interview. Everything Hugo learns about the person stays with them and makes the next application better.

**Naming.** Hugo, for now: easy to pronounce and remember in any language, and a nod to Victor Hugo, a voice recognisable on any page, which is what the voice profile is for. The persisting fact: *Victor Hugo wrote for readers he would never meet, and every page still sounds like him.* **This name is provisional** (open question 2): the other agents' names are role models for the behaviour expected of them, and Hugo departs from that.

**Human capability served.** The job seeker themselves. What stays with them: which jobs to pursue, every claim made about their experience, every word sent to an employer, and every decision at interview. Hugo never states a fact about the person they have not confirmed, and never sends anything.

**Distribution.** Claude plugin, `hugo-career-agent`, MIT licence, distributed by Princeton Digital Laboratory from its own private repository and marketplace (access restricted during the first iteration).

## 2. Scope and skills

Hugo's scope is one person's career. Capability areas:

- **Job applications** (iteration 1): from the first job description to the interview debrief.
- **Training program** (iteration 2 or later): a plan for the user to reach the professional goals they aspire to, built from the same fact base and the gaps their applications reveal.

Not covered in any iteration: finding jobs, negotiating offers.

| Skill | Trigger | Output | Out of scope |
|---|---|---|---|
| `onboarding` | First use; "set up Hugo", "get started", "how does Hugo work" | The Hugo app (job board + Prep book) created and the store seeded: profile, approved resume template, first fact base, first voice profile, imported applications | Does not assess any job: that is `fit-assessment` |
| `fit-assessment` | A pasted or linked job description; "should I apply", "assess this role" | Fit assessment saved to the application record; numbered gap questions; answers written back as facts | Does not write materials: that is `application-materials` |
| `application-materials` | "Build the resume", "write the cover letter", "go" after an assessment | Tailored resume and cover letter (.docx) from the approved template | Does not decide what to claim: every new claim is confirmed by the user first |
| `interview-prep` | Status moves to interview; "prep me for", "I have an interview"; a debrief after one | Prep book section: interview sheet, quantification sheet, mock interviewer persona; debrief appended | Does not plan the user's development beyond this interview: that is the training program (iteration 2) |
| `voice-profile` | Writing samples handed over; the user rewrites Hugo's wording; "make it sound like me" | Voice profile updated with evidence | Does not impose a house style; never builds a profile from the model's idea of good writing |

Agent-level out of scope: job discovery and alerts (the user brings the job descriptions); salary and offer negotiation; submitting applications or contacting employers; corporate or multi-user deployment; Claude Code (artifacts are claude.ai only).

## 3. Placement, references and memory

**Practice reference.** Anchored on the practice developed in the Career assistant project (2026): fit assessment before materials, gaps stated from strength and kept out of materials, discovery through numbered questions, materials only on the user's go-ahead. There is no deployment practice reference: a consumer has no organisation. The method in the package is the practice reference, and the user's approved personal rules are the deviations.

**Placement table.**

| Item | Container | Why |
|---|---|---|
| Fit assessment content model | Skill reference (`fit-assessment`) | Professional practice, one consumer |
| Gap interview discipline (numbered, ≤3 per turn, corrections taken at face value) | Skill reference (`fit-assessment`) | Professional practice |
| Writing defaults: no conceded gaps, no gaps in materials, no hedged consulting register, name clients not figures | Package reference `method-rules.md` | Read by three skills |
| Data store schema and access procedure | Package reference `data-store.md` | Read by every skill |
| Resume and cover letter content models | Skill reference (`application-materials`) | One consumer |
| Interview sheet and quant sheet content models; mock persona model | Skill reference (`interview-prep`) | One consumer |
| Voice profile content model | Skill reference (`voice-profile`) | One consumer |
| Explainer script | Skill reference (`onboarding`) | One consumer |
| Hugo app page (board + Prep book) | Package asset `assets/hugo-app.html` | **Deviation**: a template inside the package (see 4.3) |
| The user's resume template spec | User store `profile/template` | The user's form, not the agent's |
| Work authorization, location, closing line, cutoff year, role wording | User store `profile/main`, `rules` | Personal facts and rules, captured when first raised |
| Facts about the user's experience | User store `facts` | Facts layer |
| Applications, assessments, status, prep, debriefs | User store `applications`, `prep` | Facts layer |

**Shared memory table.**

| Artifact | Scope | Produced or consumed |
|---|---|---|
| Profile, template spec, voice profile | User | Produced by `onboarding`, `voice-profile`; consumed by all |
| Fact base | User | Produced by `onboarding`, `fit-assessment`, `interview-prep`; consumed by all |
| Personal rules (proposed / active) | User | Produced by every skill on correction; consumed by all |
| Application record (assessment, status) | Application | Produced by `fit-assessment`, the board; consumed by `application-materials`, `interview-prep` |
| Prep book section, debriefs | Application | Produced by `interview-prep`; consumed by the Prep book page and the next prep |
| Resume and cover letter files | Application | Produced by `application-materials`; consumed by the user |

**Domain contract.** Replaced by the user store: one claude.ai artifact per user, "Hugo · ‹name›", whose database holds every fact under that user's private path (4.11). Found by its title; created by `onboarding`. No project files, no external storage, no organisation configuration page.

**Improvement ledgers and approver.** For the user's own practice: proposed rules are the pending ledger, active rules the approved ledger, and the user is the approver. For the method in the package: the approver is the PDL maintainer of this repository; no named individual yet (open question 3).

## 4. Decisions

**4.1 The artifact database is the record of truth** (2026-12-17). Rejected: an MD file generated at onboarding (decided earlier the same day). Why: a claude.ai user with no project has nowhere an MD file survives across chats; the artifact's database persists, is reachable from any chat through the Artifact tool, and lets status changes made on the board need no sync. The user can still ask for an MD export.

**4.2 One artifact with two views, not two artifacts.** Rejected: separate job board and Prep book artifacts. Why: two artifacts have two databases, which would bring back the sync problem 4.1 removed.

**4.3 The app page ships inside the package.** Rejected: placing it in external storage, as C9 requires. Why: a consumer has no external storage, and the page is the agent's interface rather than an organisation's rendering of its documents. Kind: right for this agent, and a signal that C9 needs a consumer clause. The user's own form (resume template) stays outside the package, in their store.

**4.4 No domain-contract or ledger files in the package.** Rejected: the standard folders. Why: nothing for a consumer to copy; the store plays both roles (3).

**4.5 The resume template is the user's resume, rebuilt and approved.** Rejected: asking for a Word file; offering stock templates. Why: whatever the user uploads, Hugo rebuilds it and the approved rebuild becomes the template, so a PDF becomes reproducible.

**4.6 Onboarding is short; discovery happens per application.** Rejected: an exhaustive onboarding interview; asking salary or target roles. Why: drop-off; the job description brings the target; standing basics are captured the first time they matter.

**4.7 Voice comes from samples and corrections only.** Rejected: a questionnaire; a shipped AI-tell suppression list. Why: people cannot describe their voice, and a model-authored list stripped phrases a real user used.

**4.8 Mock interview in v1, through Claude's speech.** Rejected: browser speech APIs; deferring voice. Why: browser support varies; Claude's tts and dictation do not. Typed answers are the fallback.

**4.9 Interview sheet print: one PDF, two pages, built in the page.** Rejected: server-side render; shrinking text to fit. Why: no render step in the plugin; overflow is flagged per page.

**4.11 Privacy: each person's data is readable by that person only** (2026-12-17). Every record lives under the database's per-user private path (`data/users/<id>/…`), which the platform keeps private from everyone else, the artifact's owner and the organisation's admins included. Each user creates their own Hugo app; Hugo only ever reads or writes an app the user owns, and never a shared one. Rejected: shared documents with owner-only rules. Why: two people in the same Claude Team must never see each other's data, even if one shares their page link or someone opens the other's app; with per-user paths a second viewer sees an empty app, not the owner's data. Cost: nothing can be shared deliberately either (a coach reviewing a résumé would need an export).

**4.10 claude.ai only.** Rejected: a Claude Code fallback. Why: the target user is a consumer on claude.ai.

**4.12 The app page wears the PDL D013-L4 Cartouche design system (0.2.0).** Light-first, IBM Plex, amber cartouches with an orange accent, replacing the original white-and-teal look. The job board follows the layout proven on the founder's own board: application pace (applied today, daily average and total over 90 days, applications per week over 13 weeks, counted from each application's first move to `applied`), status tiles that filter (Pending = assessed; Applied; In progress = interview and offer; Rejected = rejected, withdrawn and closed; Pending alone selected by default), fit filters built from the verdicts present, one sortable list (last update, note) with the posting link on the title or a web search when no link is saved, a chat button that opens a new chat (or `chat_url`) and copies a pick-up prompt for Hugo, and a two-click Discard that marks the application withdrawn. Why: a house style shared across PDL agents, and a board the founder already used daily. Kind: practice, overridable per user only by editing their own page.

**Iteration scope.** Iteration 1 ships all five skills and the app. Deferred to iteration 2 or later: the **training program** toward the user's professional goals (its own skill and a third view in the app; the gaps recorded in assessments and debriefs are its first input); MD export of the store as a skill of its own (iteration 1 does it on request inside any skill); a final name.

**Costs.** *Package grows with the page* (4.3): held off by keeping the page dependency-free except jsPDF. *Store schema drift*: the page and the skills share `data-store.md`; a schema change is a version bump of both. *Personal rules accumulate*: proposed rules need the user's yes, so noise stays out. *Fact base sprawl*: facts carry a source and date, and `fit-assessment` reuses before it asks.

## 5. Position in the programme

**Independence.** Hugo assumes no other agent exists and declares no dependency on another package. It is the programme's first consumer agent: it serves a person, not a capability inside an organisation.

| Input | Source | When absent |
|---|---|---|
| Resume | User, at onboarding | Onboarding cannot finish; Hugo says so and stops there |
| Writing samples | User | First cover letter drafted in plain register; profile built from the user's edits |
| Hugo app (store) | claude.ai artifact | Created by `onboarding`; any other skill offers onboarding first |
| Artifact database, tts, dictation, sample capabilities | claude.ai | Store unavailable: work in the chat and say nothing was saved. Speech unavailable: typed mock interview |

## 6. Open questions

1. **Training program design.** What it produces, how goals are captured, how progress is tracked. Blocks iteration 2.
2. **Final name.** Blocks nothing in iteration 1; blocks the public release.
3. **Upgrade path for the app page.** How an installed user's page is republished when the package version changes (currently: `onboarding` republishes on request). Blocks iteration 2.
4. **Named method approver.** Blocks the first review of a proposed method change.
5. **Moving out of restricted access** (public marketplace listing). Blocks distribution beyond invited users.

## Change log

| Date | Version | Change | Framework version | Triggered by |
|---|---|---|---|---|
| 2026-12-17 | 0.1.0 | Record created | MPF (Lambert 2026), not versioned | change request |
| 2026-12-30 | 0.2.0 | App page restyled in the D013-L4 Cartouche design system; job board rebuilt as pace stats, status and fit filters and one sortable list (decision 4.12); optional `chat_url` added to the profile | MPF (Lambert 2026), not versioned | change request |
