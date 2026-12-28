# System Prompt Experiment

## System Prompt Observations

### Test A — Without System Prompt

Candidate Summary: Alice Martin

Alice Martin is a marketing professional with 5 years of experience.
- Skills: SEO, copywriting, and project management.
- Experience: 5 years in marketing.
- Profile: Combines digital marketing knowledge, content creation, and project coordination skills.
Overall Assessment: Alice appears to have a versatile marketing background, with skills relevant to digital marketing, content strategy, and managing marketing projects.

Candidate Summary – Alice Martin

Alice Martin is a marketing professional with 5 years of experience.

    Experience: 5 years in marketing.

    Key Skills: SEO, copywriting, and project management.

    Professional Profile: Has experience in digital marketing, content creation, and coordinating projects.

Overall Assessment: Alice demonstrates a versatile marketing skill set suitable for digital marketing and content-related roles.

Candidate Summary – Alice Martin

Alice Martin is a marketing professional with 5 years of experience.
- Experience: 5 years in marketing.
- Skills: SEO, copywriting, and project management.
- Profile: Experienced in digital marketing, content creation, and project coordination.
Overall Assessment: Alice has a well-rounded marketing skill set that could make her a suitable candidate for digital marketing, content marketing, or marketing project management positions.

### Test B — With System Prompt

Alice Martin is a marketing professional with 5 years of experience. Skilled in SEO, copywriting, and project management.

Alice Martin is a marketing professional with 5 years of experience, specializing in SEO, copywriting, and project management.

Alice Martin is a marketing professional with 5 years of experience. Her key skills include SEO, copywriting, and project management.


# Format Tests

## Format A — Labeled Fields (ATS-friendly)

### System Prompt
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

### Result
PROFILE: Sophie Bernard is a customer support manager with 3 years of experience and a Bachelor's degree in Business Administration.

STRENGTHS: Strong conflict resolution skills, CRM tools proficiency, and fluent English.

WATCH OUT: No information provided about team leadership experience, performance metrics, or specific CRM platforms.

## Format B — Bullet List

### System Prompt

You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

### Result
- Sophie Bernard has 3 years of experience as a customer support manager.
- Strengths include conflict resolution, CRM proficiency, fluent English, and a Bachelor's degree in Business Administration.

## Format C — One-line Verdict

### System Prompt
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

### Result
SHORTLIST: Sophie Bernard has three years of customer support management experience, strong conflict-resolution and CRM skills, fluent English, and a relevant business degree.


## Recommendation

I recommend Format A because its fixed labels make candidate information easy to identify and extract automatically. It is the most suitable format for ATS software because it provides consistent and structured fields for every candidate.



The USER_PROMPT_TEMPLATE uses a `{candidate_profile}` placeholder that is automatically replaced with each candidate's information, unlike the USER_PROMPT in article.py, which contains a specific request for one article.

This allows the same instructions to be reused for multiple candidates, ensuring consistent and structured summaries without writing a new prompt for every candidate.

## Format Robustness

### Which Candidate Challenged the Format?

The third candidate, whose information was incomplete, was the biggest challenge because the profile contained no name, role, experience, or skills. Without clear system prompt instructions, the AI could invent information or produce an inconsistent summary.

### Handling the Incomplete Profile

I updated both system prompts to instruct the AI to identify missing information clearly and never invent candidate details. This ensures that incomplete profiles are handled professionally and honestly.

### Adapting the Prose Version

I adapted the prose system prompt to provide the same information as the labeled version but using exactly three plain sentences. I removed field labels, bullet points, and headings while keeping the output consistent and professional.