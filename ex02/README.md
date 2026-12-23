# Exercise 02 — First Card in Code

## First Card Template

Unlike `USER_PROMPT` in `article.py` (which hard-codes one fixed story for a single API call), `USER_PROMPT_TEMPLATE` in `profile.py` uses the `{candidate_profile}` placeholder so Python can inject each raw profile from `candidates.txt` automatically at runtime. This pattern lets one single template and system prompt process any number of candidates in a consistent, repeatable format without rewriting the prompt for each person.
