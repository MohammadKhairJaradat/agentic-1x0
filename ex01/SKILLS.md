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
