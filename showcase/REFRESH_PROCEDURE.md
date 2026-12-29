# Global refresh — procedure v1

A second pass over all 237 country records, requested by Brian on 2026-12-28, to catch what
has happened since each record was first coded in October 2026. Refresh runs follow this file
and `SPEC.md`; they never edit either. This file relaxes SPEC §1 rule 1 (add-only files) and
nothing else.

## What a run does

1. Take the first **7** codes in `refresh-queue.json` `pending`. If it is empty, change nothing.
2. For each country, read its record and its rows in `data/*.json`. Then search for what is
   **new since the record's `coded_at` date** (or its last `corrections` date, if that added
   findings), most important first:
   - reversals: bans, cancellations, pauses, licence denials, withdrawn finance;
   - contracts, financing, construction or launches in the SPEC §2 layers;
   - existing findings that new reporting shows have ended, advanced or been cancelled;
   - the record's own `research_gaps`, where a quick search could close one.
3. Budget: at most **13 web calls per country and 95 per run** (searches and page reads
   together). Small territories usually need 3 or 4. No sub-agents.
4. SPEC §1 rules 3-5 apply: no invented values, no Chinese-hosted sites, own words.
   Aggregators and blogs are leads only; log them in `research_gaps`.

## What a run may change

In a country record:
- **append** new findings with the next free id, coded to `SPEC.md` §3;
- on an existing finding: set `still_current`, append sources, or append text to
  `analyst_inference` starting `Refresh YYYY-MM-DD:`. Every other field stays as it is. If an
  old finding looks wrong, say so in RUNLOG for the audit; do not rewrite it;
- `research_gaps`, `layers_searched` and `searches_run`;
- **always** append one `corrections` entry:
  `{"date", "audit": "REFRESH_PROCEDURE.md", "ids": [added or changed ids], "note"}`.
  If nothing new was found, `ids` is `[]` and the note says so. That is a normal result.

`review_status` becomes `"unreviewed"` if any finding was added or changed, otherwise it
stays as it was. Records Brian marked `"reviewed"` are never changed: log leads instead.

A cancelled or banned item is a **new** finding with `reversal: true`. If the project it
reverses was never coded, say so in `analyst_inference`.

Elsewhere: move finished codes from `pending` to `done` in `refresh-queue.json`, and append
one RUNLOG entry. News that belongs in a global layer (bloc membership, cloud regions,
PRC-model limits, chip-export rules) goes in the RUNLOG entry under **Layer leads**, with its
URL. Runs never edit `data/`.

## Finish

Run `python3 showcase/tools/check_country.py` on each changed record and fix the record,
never the checker. One commit, `showcase: refresh <codes>`, then
`bash showcase/tools/safe_push.sh refresh`. If the guard refuses because of the run's own
mistake, fix it; otherwise stop and report. Never work around it.
