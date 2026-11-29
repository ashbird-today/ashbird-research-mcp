---
name: ashbird-research
description: Use for questions that need current, sourced web research, quick web lookups, saving a copy of a public page, pulling structured data from a page, or watching a page for changes. Uses the Ashbird MCP tools and keeps spend low.
---

Ashbird tools cost credits (shown in each result). Prefer the cheapest tool that answers the question and tell the user when a call is expensive or slow.

## Research and lookups
- `search(query, tier)`: a quick lookup, not a research run. `fast` is a single lookup, `smart` is fuller. Start here. The result carries a `search_id`: for the next hour, `ask(run_id=<search_id>, question)` answers follow-ups from that search's own sources for 1 credit, far cheaper than searching again. Use it instead of re-searching.
- `research(query, tier)`: sourced research. `lite` takes 1-3 minutes, `deep` 3-10 minutes with a counter-case. Keep the short summary it returns. Tell the user a deep run will take a while. Only one run can be in progress at a time: read its result before starting another.
- `get_result(run_id)`: the full document, only when the summary is not enough. If the run is still going, call it again.
- `ask(run_id, question)`: follow-ups on a finished run, or on a search (pass its `search_id` as `run_id`, within an hour). Use this instead of starting a new run or search. Cite answers by their [n] and `cited_sources`, and consider its `next_step`. A search that has expired or is not yours returns an error: run it again.
- `list_runs(search)`: find earlier runs before researching the same thing again.

## Evidence (keep proof of what a source said)
- `evidence(run_id)`: stores captures of a finished deep run's cited pages. Costs per stored page, so ask first on large runs.
- `list_evidence(run_id)`: shows what is stored and what each page cost.

## Capture and extraction (any public page)
- `capture(url)`: stores a copy of a public page, with the first 20 screenshot sections. For a long page add `sections: N` (up to 200): 1 extra credit per 20 sections past the first 20, rounded up (107 sections cost 5 extra). Say so before asking for more than about 60.
- `extract(url, schema)`: returns structured data from a page, shaped by the schema you give it. Dearer than a capture.
- `get_capture(job_id)`: reads a capture or extraction that was still running. Free.
- Seeing a page: pass `include_images: N` (0-4) to `capture` or `get_capture` to get the first N page-section images inline, top of the page first. It costs 1 credit per 2 images returned (rounded up), so it suits a quick look at the top of a page: ask for 2-4. To see further down add `include_images_from: N` (0 = top); `images_range.next_from` says where to continue and is null at the end. To read a whole page or many sections, do not page through images: use `/ashbird-today:download` (free) and read `text.md` and the section files from disk.
- Saving files: use the `/ashbird-today:download` command. Download links are free, expire after 15 minutes, and a fresh `get_capture` or `list_evidence` call returns new ones.

## Monitoring (a page checked on a schedule)
- `watch_create(url, every, schema)`: check a page every `1h`, `4h` or `24h`. Each check is charged like a capture or extraction, so prefer `24h` unless the user needs faster, and say so before creating one.
- `watch_list()`: active watches.
- `changes()`: what was detected.
- `watch_delete(watch_id)`: stops a watch. Offer to delete any watch you created for a one-off test, since watches keep spending until stopped.

## Rules
- Paid calls return the cost and the balance left. If `low_balance` is present, tell the user.
- Calls are paid from the user's Ashbird Code credits.
- Never start a deep run, evidence capture or a watch without the user's go-ahead on cost.
