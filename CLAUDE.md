# CLAUDE.md

## Asking the user questions (user rule, 2026-10-23)

Whenever you need an answer or a decision from the user, ask simple multiple-choice questions with the AskUserQuestion tool:
- One short question per decision, 2–4 options each, with the recommended option first and marked "(Recommended)".
- Use multiSelect when more than one answer can apply.
- Never end a reply with open-ended questions in plain text.
- If no question tool is available (another agent, Claude Desktop), write numbered questions with lettered options (A/B/C) the user can answer in one line.

## App Review notes: Apple's six 2.1 items, every app (user rule, 2026-11-18)

App Review held our apps five times for "2.1 Information Needed" (TheRiseTrack, PawChart, ScoreDeck,
Refugio…), so treat it as likely for every app. Every App Store app's listing sheet
(`documentation/AppStoreConnect_Listing.md` › `## App Review`) answers the six items before its first
submission: `### Notes` under the headings 1. SCREEN RECORDING, 2. PURPOSE AND AUDIENCE, 3. HOW TO USE
IT, 4. EXTERNAL SERVICES, 5. REGIONS, 6. REGULATED INDUSTRY AND THIRD-PARTY MATERIAL (up to 4,000
bytes), and `### Attachment: the screen recording` with the shot list. Every submission, new app or
update, uploads the recording under Attachment. When a flow on the shot list changes, change the notes
and the shot list with it. What each item says and how to record: Aguach1leLabs
`APP_REVIEW_2_1_INFORMATION.md`; check with `python3 <Aguach1leLabs>/scripts/listing_check.py <app folder>`.
