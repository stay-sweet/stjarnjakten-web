# Stjärnjakten repository instructions

Read the root README when present and preserve existing repository conventions and verification commands.

## Checks

While editing a page, check just that page: `python3 scripts/check.py sv/privacy` (a substring of its path). Run the full `python3 scripts/check.py` once before committing. A page filter that matches nothing fails. Add a check there when a rule is added; keep English and Swedish pages in step.

## Work records

Temporary, until floe-pm can import them: North was retired on 28 November 2026, and this project's work records (`STJ`) are files in `.floe/` in the primary repository `stay-sweet/stjarnjakten-apple` (https://github.com/stay-sweet/stjarnjakten-apple/tree/main/.floe). Record work for this repository there, starting from its `.floe/brief.md` and `.floe/work.md` (open work and ideas with stable `STJ-n` ids; agent-dev-kit's conventions, Work records section). Do not use North, its plugin or its MCP tools.

README retains repository purpose, setup, usage, structure and repeatable verification/operations; AGENTS retains durable engineering and safety rules. Keep legal notices, required tool resources and authored assets in Git. Do not create parallel planning, status or handover files outside `.floe/`. A backlog item is not authorization; keep exploratory discussion exploratory.

Preserve unrelated edits and existing Dev/TestFlight data. Distinguish automated checks, observed behavior and human acceptance; never accept work or ship releases on a person's behalf. Keep credentials, private session transcripts and absolute local paths out of `.floe/`.
