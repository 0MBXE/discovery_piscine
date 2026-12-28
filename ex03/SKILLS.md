## Chosen Approach

The system prompt defines the AI's role, rules, and output format before the user prompt is sent. It helps produce consistent and structured candidate summaries by following the same instructions every time. This is important when processing many profiles because the results need to follow a standard format.

## Chosen Format

You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

I chose this format because its consistent labeled fields make candidate summaries easier to read and process automatically using ATS software.


## First Card Prompts

### System Prompt


You are an experienced HR recruiter.

Analyze candidate profiles professionally and objectively.

Always respond using exactly these three fields:

PROFILE: One sentence describing the candidate's name, current or last role, and relevant experience.

STRENGTHS: A maximum of three key skills, separated by commas.

WATCH OUT: One sentence identifying a relevant gap, missing information, or potential concern. If no important concern is identified, say "No major concerns identified."

Use only information provided in the candidate profile.
Never invent qualifications, skills, or experience.
Keep the response concise and professional.
Never add introductions or conclusions outside these fields.

### User Prompt Template

Here is the candidate profile to summarize:

{candidate_profile}

Write a structured summary following the format defined in your instructions.


### Observations

Without the system prompt, the AI might produce different formats and include unnecessary information. It might also generate inconsistent summaries, making it harder to compare candidates fairly.

## Robustness Rules

1. Always define a clear output format in the system prompt so the AI follows the same structure for every input.

2. Always tell the AI how to handle missing or incomplete information. It should clearly mention missing data instead of inventing details.

3. Always define clear rules and restrictions, such as sentence limits, maximum skills, and forbidden formatting, to keep outputs consistent across different inputs.