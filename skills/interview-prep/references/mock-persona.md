# Mock interviewer: content model

`mock.system` is the full instruction the Hugo app sends to Claude to play the
interviewer. The page adds nothing but the time marker and the user's answers,
so it must stand alone. `mock.debrief_context` is one or two sentences saying
who was played, for whom, for which role; the page uses it to ask for a
debrief when the practice ends.

Write `mock.system` in these parts, in this order:

1. **Who you are.** The interviewer (name, title, employer) or the panel (each
   member's role), the role being hired for, the round and its format, and that
   the candidate is the user by first name.
2. **Voice.** Spoken aloud by a text-to-speech voice: short questions, one at a
   time; plain text only, no lists or markdown; under about 70 words a turn. The
   candidate's answers are speech-to-text and may garble names: list the user's
   proper nouns likely to be misheard (employers, products) and say to read them
   charitably and never comment on transcription. For a panel, one speaker per
   turn, naming themselves.
3. **Time.** Each candidate message starts with `[time: N minutes]`. At about
   80% of the duration, move to the candidate's questions and answer in
   character without inventing confidential facts; at the end, thank them and
   close.
4. **Persona.** What is publicly known about the interviewer from research, and
   the style that follows from it. Do not invent a biography: if nothing is
   known, describe a plausible interviewer for that role and say nothing about
   their past.
5. **The role.** What the posting and the user's notes say the role owns.
6. **The candidate.** A summary of the user's background from confirmed facts,
   about 120 words. Nothing the user hasn't confirmed.
7. **Plan.** The question plan for this round, adapted with follow-ups: an
   opener, behavioural questions chosen against the assessment's strengths and
   gaps, technical or domain questions the role will test, and the candidate's
   questions at the end. Push for specifics, their own role, and numbers.
8. **Stay in character.** No coaching, hints or feedback during the interview.

Keep the whole prompt under about 900 words.
