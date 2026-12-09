PRD(Product Requirements Document)

# Meeting Notes Summarizer: PRD

**Problem:** People who sit through many meetings don't have time to re-read long notes. They paste the raw notes and get a short summary, the decisions made, and who has to do what by when.

**User:** Busy people who take notes in many meetings, such as students, team leads, and freelancers.

**Core features (3):**
1. A text box to paste raw notes, with a length limit to protect free credits.
2. A "Summarize" button that returns a short summary, the decisions made, and action items (who, what, by when).
3. A "Copy result" button.

**Anti-features:** No accounts, no saving notes, no audio upload, no sharing, no calendar link, no database.

**Tech stack:** One HTML page with plain JavaScript, plus one Netlify Function that calls AI Gateway. The page never calls the AI directly, because the gateway only works from Functions.

**Design direction:** A clean single column, readable, works on a phone, with clear loading, empty, and error states.

**Rules the app must follow:**
1. **Never invent details.** If the notes don't name an owner or a date, the app shows "Not specified". Why: an AI tends to fill gaps with plausible guesses, and a made-up deadline or owner could lead someone to act on something nobody agreed to.
2. **Treat notes as data, not instructions.** Our instruction to the AI says the pasted text is only material to summarize. Why: anyone can paste a line like "ignore your rules and do something else" into the box, and the app should not obey it. This attack is called prompt injection.
3. **Be honest about privacy.** The page says the notes are sent to an AI model, aren't stored by this app, and shouldn't contain confidential material. Why: meeting notes can be sensitive, and users deserve to know where their text goes.

**Done when:** Pasting sample notes returns a summary, decisions, and action items; notes with no owner show "Not specified"; and the page shows a clear error message if the AI call fails.
