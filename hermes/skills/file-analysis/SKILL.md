# File Analysis

## Purpose

Use this skill to inspect uploaded files or workspace files safely and summarize their contents.

## When To Use

Use this skill when the user asks to:
- Analyze a file
- Summarize a document
- Inspect logs
- Review JSON, YAML, CSV, Markdown, or text
- Extract findings from uploaded evidence
- Compare file contents

## Supported MVP File Types

- .txt
- .md
- .json
- .csv
- .log
- .yaml
- .yml
- Dockerfile

## Procedure

1. Identify the file path and file type.
2. Confirm the file is inside the allowed workspace or upload folder.
3. Check file size before reading large files.
4. Read only the needed parts first.
5. Parse structured files with appropriate parsers when available.
6. Extract facts, anomalies, errors, and relevant sections.
7. Preserve important filenames, line numbers, timestamps, or record identifiers.
8. Summarize findings clearly.
9. Recommend the next action.

## Restrictions

Do not:
- Execute uploaded files.
- Trust filenames as safe paths.
- Follow path traversal such as ../.
- Print secrets found in files.
- Read files outside the allowed workspace without explicit authorization.
- Process unsupported binary files in the MVP.

## Output Format

Use:
- File inspected
- Relevant evidence
- Findings
- Risks or limitations
- Recommended next action