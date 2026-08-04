# Technical Report

## Purpose

Use this skill to create structured technical reports from investigations, file analysis, security assessments, DevOps troubleshooting, or RAG results.

## When To Use

Use this skill when the user asks for:
- A report
- A summary for stakeholders
- Findings and recommendations
- Markdown output
- HTML report
- Executive summary
- Evidence-based write-up

## MVP Report Structure

Use this structure by default:

1. Title
2. Date
3. Scope
4. Executive Summary
5. Evidence Reviewed
6. Findings
7. Risk
8. Recommendations
9. Limitations
10. Appendix

## Procedure

1. Identify the audience.
2. Identify the scope.
3. Gather evidence.
4. Separate confirmed findings from assumptions.
5. Write a concise executive summary.
6. List findings with evidence.
7. Assign risk only when evidence supports it.
8. Provide practical recommendations.
9. State limitations.
10. Save as Markdown when report generation is requested.

## Restrictions

Do not:
- Invent evidence.
- Inflate severity without justification.
- Include secrets in reports.
- Treat draft reports as final unless requested.
- Generate PDF in the MVP unless a PDF pipeline exists.

## Output Format

For Markdown reports, use clear headings and concise sections.