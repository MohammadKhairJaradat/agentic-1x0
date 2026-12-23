# Exercise 01 — Format as a Constraint

## Format Tests

**Format A — Labeled fields (ATS-friendly):**
System prompt used:
```text
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

Result:
```text
PROFILE: Sophie Bernard is a customer support manager with 3 years of experience and a Bachelor in Business Administration.
STRENGTHS: She brings conflict resolution, CRM tool proficiency, and fluent English to client-facing teams.
WATCH OUT: Her profile does not mention team size, specific CRM platforms, or measurable support metrics.
```

**Format B — Bullet list:**
System prompt used:
```text
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.
```

Result:
```text
- Sophie Bernard has 3 years of experience as a customer support manager.
- She holds a Bachelor in Business Administration.
- Her core skills include conflict resolution, CRM tools, and fluent English.
- The profile lacks details about the size of her team or measurable KPIs.
```

**Format C — One-line verdict:**
System prompt used:
```text
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.
```

Result:
```text
SHORTLIST: Sophie Bernard brings 3 years of customer support management experience, a relevant business degree, CRM expertise, conflict resolution skills, and fluent English.
```

**Recommendation to the hiring committee:**
I recommend Format A (labeled fields) because an ATS or automated script can reliably extract `PROFILE`, `STRENGTHS`, and `WATCH OUT` by field name every single time. It also keeps missing information clearly separated in its own line so reviewers can spot gaps faster than in a bullet list or a single compressed sentence.
