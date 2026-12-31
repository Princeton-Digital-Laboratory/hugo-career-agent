# Hugo: Career Agent

**Plugin identifier:** `hugo-career-agent`
**Version:** 0.2.0
**Licence:** MIT. Copyright (c) 2026 Princeton Digital Laboratory, which distributes it.
**Access:** public. Anyone can read this repository and install Hugo from it. Hugo has his own marketplace, separate from the shared PDL one, because he is not related to the other PDL agents.

Hugo is a career advisor for one person. This first iteration covers the job
application side: you paste a job description, and Hugo assesses the fit, asks
what your resume leaves out, builds a tailored resume in your own layout and a
cover letter in your own voice, and prepares you for each interview.

**Named for now after Victor Hugo**, who wrote for readers he would never meet,
and every page still sounds like him. This fact stays in every iteration of the
agent. The name itself is provisional.

## What iteration 1 does

| Skill | Produces |
|---|---|
| `onboarding` | Your Hugo app, your approved resume template, a first fact base and voice profile, and your in-flight applications on the board |
| `fit-assessment` | A fit assessment per job description, and numbered gap questions whose answers Hugo keeps |
| `application-materials` | A tailored resume and cover letter (.docx), only when you say go |
| `interview-prep` | A Prep book section per interview: a two-page interview and quantification sheet, a mock interviewer, and debriefs |
| `voice-profile` | A profile of how you write, from your samples and your edits |

**The Hugo app** is one claude.ai page with two views: the **job board** (your
application pace and weekly trend, status and fit filters, and every
application in one sortable list with posting links, status changes and notes)
and the **Prep book** (one section per interview, with practice checkboxes, a
timer, a spoken mock interview and a two-page PDF). It is styled in the
Princeton Digital Laboratory's D013-L4 Cartouche design system.

**Designed and not shipped:** a **training program** to help you reach the
professional goals you aspire to (iteration 2 or later), and a final name.

## Privacy

**Your data is readable by you alone.** Everything Hugo learns about you lives in
your own Hugo app, under your account's private area of its database. Nobody
else can read it: not another person in the same Claude Team or Enterprise
organisation, not someone you send the page link to, and not the page's owner if
that were ever someone else. Hugo never shares your app, never reads anyone
else's, and never puts your details into a web search.

## The README test

**If you find yourself editing this plugin to make it work for one person, that
fact belongs in that person's Hugo app instead.** Their resume layout, their
work authorization, their closing line, the phrases they use: all of it is data,
never method.

## What this plugin does not contain

No one's resume, facts, rules or voice. No employer names. No templates for a
person's documents: each user's resume template is rebuilt from their own resume
and stored in their app.

It does contain one page, `assets/hugo-app.html`, because a consumer has no
external storage to keep it in (see the design record, decision 4.3).

## Where things live

**Method** lives here: the fit assessment, the gap interview discipline, the
writing rules, the content models of every artifact, the voice discipline.

**Your practice** is your personal rules: corrections you made that Hugo
proposed to keep, active once you said yes. They override the defaults they
name.

**Your facts** live in your Hugo app: profile, template, voice, facts,
applications, Prep book.

## Install

Hugo runs on **claude.ai** (chat). It needs the Artifact tool with its database,
and uses Claude's voice and dictation for the mock interview where your account
has them.

For yourself: on the Plugins page, select Add marketplace and enter
`Princeton-Digital-Laboratory/hugo-career-agent`, then install
`hugo-career-agent`.

For a Team or Enterprise organisation: each member can install Hugo as above, or
an Owner can publish him to everyone by uploading this repository as a ZIP in
Organization settings > Plugins & skills. Sync from GitHub does not work with
this repository, because Claude only syncs organisation marketplaces from
private or internal repositories. Each member still gets their own private Hugo
app.

Then start a chat and say **"set up Hugo"**.

## Where it sits

Hugo is the Princeton Digital Laboratory agentic assistant program's first
consumer agent: it serves a person rather than a capability inside an
organisation. It assumes no other agent exists and declares no dependency on
another package.

The full specification is `docs/design-record.md`.
