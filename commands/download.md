---
description: Save the files of an Ashbird capture, extraction or evidence run into a folder in this project
argument-hint: <job_id | run_id> [folder]
allowed-tools: Bash(curl:*), Bash(mkdir:*), Bash(ls:*)
---

Save Ashbird files to disk. Argument: `$ARGUMENTS`.

1. Work out what the first argument is.
   - A number is a capture or extraction job id: call the Ashbird `get_capture` tool with it.
   - Something starting with `run_` is a research run: call the Ashbird `list_evidence` tool with that `run_id` (page through with `before` if `next_before` is not null).
   - If it is a URL, call `capture` on it first (credits are spent: say so), then use the returned job.
2. The result lists each file with a `name` and a `download_url`. The links expire after 15 minutes, so use them straight away. Calling the tool again returns fresh links for free.
3. Save into the folder in the second argument, or `ashbird-downloads/<job id or run id>/` in the project root by default. Keep the file names, including the `sections/` subfolder:
   `mkdir -p "<folder>/sections"` then `curl -sS -o "<folder>/<name>" "<download_url>"` for each file.
4. Confirm each file's size against the `bytes` in the result and report any mismatch.
5. Reply with the folder path and a one-line list of what was saved. Warn if `screenshot.png` or `page.html` is large (several MB) before downloading everything, and offer to fetch only `text.md` and the `sections/*.webp` images.

Downloads are free. Only `capture`, `extract` and `evidence` spend credits.
