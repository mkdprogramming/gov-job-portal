# mkd-gov-portal — static site

Static version of the **mkd-gov-portal** (9th-grade Bangladesh government job portal).
Live on Vercel (free Hobby, no server).

## What is here

- `index.html` — single-page app: Dashboard / Gov Jobs / NTRCA / Bank / Exam Prep / Apply Agent / Profile Vault
- `jobs.json` — Grade 9 circulars only (18 rows, deduplicated; dismissed duplicates removed). Main target: NSI Assistant Director, 158 posts, deadline 23 Dec 2026, fee Tk 223.
- `mcq.json` — 853 MCQ questions in 56 sets: fixed bank of 40 sets × 20 = 800 (32 NTRCA common-topic sets first, then 8 Gov sets) + 53 base questions. Scoring +1 / −0.25 (NTRCA) / −0.5 (Gov).
- `tasks.json` — 108 study tasks: 40-day Gov plan (40) + NTRCA plan (20) + Bank Track B (10) + NTRCA ICT Written 452 plan (38).

## Privacy

**No personal data is in this repo.** The Profile Vault stores data only in the
visitor's own browser (`localStorage`) — nothing is sent to any server.
NID, birth registration, passport, photo, signature and CAPTCHA are always
manual: the Apply Agent never fills them.

## Rules the site itself states

- Gov, NTRCA and Bank are fully separate (Bank is optional, collapsed in its own tab).
- Always confirm eligibility, fee and deadline in the official circular PDF before applying.
- No agent can solve a CAPTCHA or pay the Teletalk SMS fee — the user does those.

## Deploy

Static site — no build step. Vercel: import this repo, framework preset "Other",
output directory `.` (root). `vercel.json` sets clean URLs and caching for the JSON data.
