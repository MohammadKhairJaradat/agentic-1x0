# SKILLS.md — HR Recruiter

## Chosen Approach

Using a dedicated system prompt separates the AI's permanent role and formatting rules from each candidate's raw data, which keeps every summary consistent. Putting everything inside one message lets the AI improvise structure and tone from run to run, making it unreliable when processing dozens of applications. For an HR team using an ATS, a fixed system prompt ensures predictable, scannable output every single time.

---

## Chosen Format

**System prompt used going forward:**
```text
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

**Why I chose it:**
I chose the labeled fields format because consistent field names make it easy for both a busy hiring committee to scan and an ATS script to parse reliably without guessing where each piece of information starts or ends.

---

## First Card Prompts

**System prompt used in profile.py:**
```text
You are an HR recruiter at a tech company that uses ATS software.
Summarize every candidate profile using this exact labeled format and nothing else:

CANDIDATE: [Full Name] - [Current or Last Role]
SKILLS:
- [Key skill 1]
- [Key skill 2]
- [Key skill 3]
VERDICT: [Exactly one sentence starting with SHORTLIST, REVIEW, or HOLD followed by a colon and the reason.]

Rules:
- List at most 3 bullet points under SKILLS.
- Never add greetings, introductions, extra headings, Markdown bold (**), or closing commentary.
- Only use facts present in the candidate profile; never invent missing details.
```

**User prompt template used in profile.py:**
```text
Here is the candidate profile to summarize:

{candidate_profile}

Write a structured summary following the format defined in your instructions.
```

**What the output would look like without the system prompt:**
Without the system prompt, the AI would write a free-form paragraph with greetings, uneven bullet counts, and extra opinions that change from candidate to candidate. The dashboard cards in `index.html` would look inconsistent, and an ATS parser could not reliably read the candidate's name, top skills, or verdict.

---

## Robustness Rules

1. **Always define a fallback for missing data.** Tell the AI explicitly what to print when fields are empty or marked `unknown`—otherwise it will either drop the section, break the format, or hallucinate fake details to fill the blanks.
2. **List what the AI must NOT do, not just what it should do.** Adding clear negative rules (no greetings, no Markdown bold, no extra commentary, no invented facts) prevents format drift across varied inputs like a junior manager versus a hospital director.
3. **Treat format changes as full rewrites, not find-and-replace.** When Legal banned labeled fields and requested plain prose, I could not just delete the labels—I had to redesign the prompt around sentence count, sentence order, and smooth transitions while keeping the same core facts and missing-data rule.
