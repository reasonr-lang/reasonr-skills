# Measuring parity with the source

How far a rewrite is from the system it ports, measured, so that "done" means the source's behaviour and not the plan's rows. Each step gives a number and a list of what is missing.

## 1. Size, counted fairly

`cloc` on both sides, code lines only (no blanks, no comments); for `.rr` the lines that are not `#` or `##`. Report the parts apart, never one ratio of everything:

| Part | The source | The rewrite |
|---|---|---|
| Logic | the backend's own code | the model, the integration service |
| Migrations | the migration tool's files | none: the engine's |
| Content | prompts, templates, catalogs the code reads | ported as data, or missing |
| Vendored | third-party code in the tree | the same, if any |
| Interface | the frontend without tests | the primitives; the screens are in the model |
| Translations | the message catalogs | the `texts` files |
| Tests | apart | apart |

The ratio of logic to logic is the honest one; say beside it how much of the source the rewrite does.

## 2. The API by a checked sample

1. List every route by the AST (Python's `ast`: decorated handlers; for C#, attributes; for Java, annotations): router, method, path, name, its doc.
2. List the model's public commands and queries: `reasonr map --surface <all contexts> --format json`.
3. Do not trust an automatic match by names: tokens of a handler's name against a command's are right about 40% of the time (`run_agent` matches `SetTools`).
4. Draw a random sample of 100 routes (a fixed seed), outside the routers the plan drops, and judge each by hand against the model (`reasonr map --find`, `reasonr show`, `reasonr refs`): counterpart, in part, decided against, missing. Keep the sample with its verdicts in the repository, so the number can be checked.
5. Report the shares with their margin (about ±10 points for 100) and a picture of what kind of thing is missing.

## 3. The lists that count behaviour

Whatever the source has as a registry is a list to compare one to one: an agent's capabilities, a workflow's node kinds, the channels, the pages (its router's page files against the screens), the built-in content, the languages. Each row: in the model, in part, decided against, missing.

## 4. Write it down

A parity document in the rewrite's plan, linked from its progress: the numbers, the lists, and what closing each gap takes, in the order a person of the source would miss them.
