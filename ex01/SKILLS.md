## Chosen Approach

The system prompt defines the AI's role, rules, and output format before the user prompt is sent. It helps produce consistent and structured candidate summaries by following the same instructions every time. This is important when processing many profiles because the results need to follow a standard format.

## Chosen Format

You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

I chose this format because its consistent labeled fields make candidate summaries easier to read and process automatically using ATS software.