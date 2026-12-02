---
description: Check a file or text for AI-written content with Plagiarism Checker X
argument-hint: <file path or text>
---

Check this for AI-written content with Plagiarism Checker X: $ARGUMENTS

1. If it is a file path, read the file and use its full text. Otherwise use the text as given. If nothing was given, ask the user what to check.
2. Call the `check_ai_detection` tool with the full text, and the file name as `title` when there is one.
3. Call `get_check_result` with the returned `scan_id` until the check is done, waiting as long as each answer says.
4. Give the user the AI score, the verdict, and the report link.
