# Exercise 03 — Three Profiles, One Format

## Format Robustness

**Which candidate broke the format and what happened:**
Candidate 3 (whose name, current role, experience, and skills are all listed as `unknown`) is the edge case that breaks a naive HR prompt. Without explicit instructions for missing data, an LLM either apologizes outside the template, skips required lines like `SKILLS:`, or invents placeholder details that look like real facts.

**How I handled the incomplete profile:**
I added an explicit missing-data rule directly into `SYSTEM_PROMPT_LABELED` telling the AI never to invent details when a field is `unknown`. It must write `Not provided` for missing fields, output `- Not provided (incomplete profile)` under `SKILLS:`, and end with `HOLD: Incomplete profile received; request a full CV before evaluation.` so every card keeps the exact same structure safely.

**How I adapted the system prompt for the prose version:**
When Legal flagged labeled fields under data-protection policy, simply deleting `CANDIDATE:`, `SKILLS:`, and `VERDICT:` would have left awkward fragments. Instead, I rewrote `SYSTEM_PROMPT_PROSE` to enforce exactly 3 short sentences in a single plain-text paragraph covering identity/role, up to three skills, and the verdict in order—explicitly forbidding labels, bullets, headings, and Markdown, while translating the same missing-data fallback into natural prose.
