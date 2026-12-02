# Otari Fight Night — Submission

## Team

- **Team name:** `exp3-category-constant` (the exact name in `team.yml` and on the card)
- **Model:** `qwen2.5:3b`
- **Model size:** 1.93 GB
- **Processing:** 100% local using Ollama
- **Configuration:** `team.yml` plus the 15 prompt files it references
- **Machine used:** 15 GB RAM, NVIDIA GeForce RTX 4050 Laptop GPU (6 GB)
- **Public repo:** https://github.com/coderizvi-altcloud/otari_hack
- **Model digest:** `357c53fb659c` (plain public `qwen2.5:3b` tag; no custom Modelfile, no cloud tag)

## Fight Results

Our final configuration achieved:

| Metric | Result |
|---|---:|
| Net repair | **97.5%** |
| Cells exactly right | **99.2%** |
| Clean cells broken | **1** |
| Duplicates kept | **0** |
| Junk rows kept | **0** |
| Requests served locally | **100%** |
| Total requests | 189 |
| Request seconds | 157.7 s |
| Net repair per GB | **50.5** |
| Official card validation | **PASS** |

For context, the stock team on the same file and machine scored **23.5% net repair**, **76.6% exact**, **24 broken cells**, **12 requests**, **85.6 s**, and **12.2 net repair per GB**. The delta was **+74.0 points**.

### Per-column repair

| Column | Stock | Ours |
|---|---:|---:|
| date | 75.0% | **100.0%** |
| vendor | 23.5% | **94.1%** |
| amount | 84.6% | **100.0%** |
| category | 42.9% | **100.0%** |
| note | 33.3% | **100.0%** |

### Validation across seeds

| Seed | Net Repair | Cell Accuracy | Clean Cells Broken |
|---|---:|---:|---:|
| `488969` | 95.9% | 98.4% | 0 |
| `12345` | **97.5%** | **99.2%** | 1 |

The result is not a single lucky run: the same configuration was validated on two generated datasets. The seed-488969 result is the information-theoretic ceiling for that file (explained under “Residual errors”); seed 12345 shows what the same team does when every dirty cell is recoverable.

## Approach

The main insight was that a small language model becomes unreliable when asked to rewrite entire transaction rows repeatedly. The stock team asks one model to clean whole rows and then verify whole rows; that is where rows get lost, garbled, or mixed with their neighbours.

Instead of one large general-purpose cleanup instruction, this team is a focused multi-stage pipeline:

1. **Deduplication (`dedupe`)** — a whole-file pass. The model emits only the ids to remove; the referee keeps exactly one copy of each id and refuses deletion of a real row. This catches duplicates that are 20–35 rows apart and therefore invisible to batch-local cleaning.
2. **Date normalization (`dates`)** — one row per request; all supported formats are normalized to `YYYY-MM-DD`, with the year fixed at 2026.
3. **Amount formatting (`amounts`)** — remove `$`, `USD`, spaces and thousands separators; keep exactly two decimal places and preserve the numeric value.
4. **Vendor title case (`vendor_title`)** — trim/collapse spaces and force Title Case without changing the letters.
5. **Vendor typo fix (`vendor_typo`)** — correct only one adjacent swapped-letter pair against the canonical vendor list; already-canonical names are copied unchanged.
6. **Category routing (`categories`)** — category is a deterministic lookup from the canonical vendor. The route sends each row to one of eight constant-category stages, so the model never has to guess a category from the existing (dirty) category column.
7. **Note cleanup (`notes`)** — one row per request; trim, collapse spaces, and remove wrapping quotes. Empty notes stay empty and notes are never copied from another row.

## Key Engineering Decisions

- Used a lightweight `qwen2.5:3b` model (1.93 GB) and kept all inference local through Ollama.
- Every stage changes **one column**. No final “rewrite the whole row” stage, so a model mistake cannot damage a different field.
- Deduplication is whole-file, not batch-local, because duplicate ids are shuffled and can be far apart.
- Dates and notes are processed one row per request. That is slower, but it removed the cross-row contamination that was breaking clean cells.
- Categories are routed by canonical vendor rather than inferred from the dirty category value.
- Prompts use only allowed generator knowledge: vendor list, vendor-category mapping, category synonyms, date formats, and the fixed year. No golden rows or dataset ids.
- The global `category_check` stage was **removed** after an experiment showed it added category errors. The final card contains no such stage. The full-row `clean`/`check` approach was also removed; only stages that demonstrably changed the result are in the final team.
- The previous champion configuration (95.9% on seed 488969) is preserved as `team_champion_95.9.yml` for comparison.
- Performance was validated on two seeds, not just the card seed.

## Residual Errors

The team is honest about what it does not fix.

- **Seed 12345 (97.5%):** two cells remain. One amount was rewritten as `08.90` instead of `8.90`, and one vendor was rewritten as `Corner Grocery` instead of `Corner Grocer`. Both are model rewrite quirks. Experiments that targeted them caused regressions on the other seed, so they were not shipped.
- **Seed 488969 (95.9%):** four notes were blank in the messy file (`T0019`, `T0023`, `T0026`, `T0044`) and each has only one copy. The corruption erased the original values; there is no duplicate or other row from which to recover them. The maximum possible net repair on that file is therefore 93/97 = 95.9%. The team fixed **100% of every recoverable cell** on that seed.

This is why the architecture focuses on not breaking clean cells, rather than guessing at information that no longer exists.

## Integrity and Compliance

The final configuration passed the organizers’ official card validation:

**`make check-card` — PASS**

- Referee code sha256 `f8ffb651e804`, git `fe83852` (on `main`).
- Model digest `357c53fb659c`; plain public `qwen2.5:3b` tag.
- Stock team sha256 `13571dac3037` (unchanged).
- Team sha256 `9edcb61df16b` (matches `team.yml` and every prompt it uses).
- All model processing was local; no cloud endpoints and no `-cloud` tags.
- No answer-key flags: no dataset ids and no golden rows in any prompt.
- Model weights: 1.93 GB; well within the 16 GB limit.
- The stock team, referee, and gateway configuration were not modified.

## Performance

The final run processed **189 requests in 157.7 seconds**, using one 1.93 GB model. Net repair per GB is **50.5**, versus **12.2** for the stock team on the same file.

The trade-off is deliberate: the per-row date and note stages, plus per-row constant-category routing, add requests and seconds, but they are what removed the broken cells. The priority was repairing corrupted data without damaging values that were already correct.

## Fight Card

# Fight card: Otari Fight Night

**exp3-category-constant** beat the stock team by **+74.0 points**: net repair 97.5% vs 23.5% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-02T08:16:12+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Linux 7.0.0-44-generic (x86_64)
- CPU: 13th Gen Intel(R) Core(TM) i5-13450HX
- RAM: 15 GB
- GPU: NVIDIA GeForce RTX 4050 Laptop GPU (6141 MiB)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 23.5% | **97.5%** (+74.0) |
| Problems fixed | 43 / 81 | 80 / 81 |
| Clean cells broken | 24 | 1 |
| Cells exactly right (reference) | 76.6% | 99.2% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 0 |
| Rows a model lost or garbled (kept as-is) | 12 | 1 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 34 | 45 |
| Request seconds (including failures) | 85.6 | 157.7 |
| Requests | 12 | 189 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 12.2 | 50.5 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 75.0%, vendor 23.5%, amount 84.6%, category 42.9%, note 33.3%

Repair rate per column, yours: date 100.0%, vendor 94.1%, amount 100.0%, category 100.0%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 189 |
| Errors | 0 | 0 |
| Prompt tokens | 17568 | 79270 |
| Completion tokens | 6363 | 11602 |
| Avg gateway latency (ms) | 7113 | 813 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| dedupe | qwen2.5:3b | 12 | 58 | 15.6 | 0 | 0 |
| dates | qwen2.5:3b | 50 | 50 | 24.6 | 0 | 0 |
| amounts | qwen2.5:3b | 9 | 50 | 14.5 | 0 | 0 |
| vendor_title | qwen2.5:3b | 9 | 50 | 13.2 | 1 | 0 |
| vendor_typo | qwen2.5:3b | 9 | 50 | 30.6 | 0 | 0 |
| cat_groceries | qwen2.5:3b | 8 | 8 | 6.3 | 0 | 0 |
| cat_dining | qwen2.5:3b | 6 | 6 | 4.8 | 0 | 0 |
| cat_transport | qwen2.5:3b | 7 | 7 | 5.7 | 0 | 0 |
| cat_utilities | qwen2.5:3b | 5 | 5 | 3.9 | 0 | 0 |
| cat_rent | qwen2.5:3b | 7 | 7 | 5.9 | 0 | 0 |
| cat_entertainment | qwen2.5:3b | 6 | 6 | 4.8 | 0 | 0 |
| cat_health | qwen2.5:3b | 6 | 6 | 4.8 | 0 | 0 |
| cat_office | qwen2.5:3b | 4 | 4 | 3.2 | 0 | 0 |
| cat_other | qwen2.5:3b | 1 | 1 | 0.7 | 0 | 0 |
| notes | qwen2.5:3b | 50 | 50 | 18.8 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| dedupe | 5389 | 1207 | 7.3% | 9.9% | ollama: 12 |
| dates | 27051 | 1700 | 31.6% | 15.6% | ollama: 50 |
| amounts | 5091 | 1105 | 6.8% | 9.2% | ollama: 9 |
| vendor_title | 4750 | 998 | 6.3% | 8.4% | ollama: 9 |
| vendor_typo | 5717 | 2363 | 8.9% | 19.4% | ollama: 9 |
| cat_groceries | 2892 | 466 | 3.7% | 4.0% | ollama: 8 |
| cat_dining | 1956 | 354 | 2.5% | 3.0% | ollama: 6 |
| cat_transport | 2232 | 425 | 2.9% | 3.6% | ollama: 7 |
| cat_utilities | 1618 | 294 | 2.1% | 2.5% | ollama: 5 |
| cat_rent | 2072 | 437 | 2.8% | 3.8% | ollama: 7 |
| cat_entertainment | 1952 | 356 | 2.5% | 3.0% | ollama: 6 |
| cat_health | 1941 | 359 | 2.5% | 3.1% | ollama: 6 |
| cat_office | 1591 | 239 | 2.0% | 2.1% | ollama: 4 |
| cat_other | 292 | 56 | 0.4% | 0.5% | ollama: 1 |
| notes | 14726 | 1243 | 17.6% | 11.9% | ollama: 50 |

Most request time: **vendor_typo** (19.4%). Most tokens: **dates** (31.6%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `fe83852`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 12996
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `9edcb61df16b`, stock `13571dac3037`.

## Demo Recording

**Recording:** [Insert link to your screen recording]

Suggested 3-minute outline (record with your own voice; no AI):

- 0:00–0:20 — repo, `team.yml`, the model, and the 100% local claim.
- 0:20–1:00 — `make fight` running; show the resulting card.
- 1:00–2:20 — explain the stages: whole-file dedupe, per-field isolation, vendor title/typo, category routing, per-row notes; contrast with the stock team’s full-row rewrites.
- 2:20–2:50 — show **97.5% net / 99.2% exact / 1 broken**, then the second-seed **95.9% / 0 broken**.
- 2:50–3:00 — cost: 189 requests, 157.7 s, 1.93 GB, 100% local, 50.5 net repair per GB.

## Feedback Questions

### 1. Where did setup or the fight slow you down or break?

The biggest setup break was Ollama binding. Otari runs in Docker and reaches Ollama through `host.docker.internal:11434`. After I restarted Ollama manually, it listened only on `127.0.0.1:11434`, so every request from the Otari container was refused. `make fight` failed with:

`Otari could not reach Ollama through the 'ollama' provider: Failed to connect to Ollama.`

Reproduction: start Ollama with the default host (`ollama serve`), then run `make fight`. Fix: start it with `OLLAMA_HOST=0.0.0.0:11434 ollama serve`. A preflight check that detects "Ollama is listening on loopback only; the Docker container cannot reach it" would save a lot of time.

The second slowdown was iteration cost. Every `make fight` reruns the stock team (12 requests, ~85 s) and then my team (~158 s), so one experiment is roughly four minutes. `ROWS=20` helps, but the scored configuration is `ROWS=50`. I worked around it with a team-only local harness, but a `--team-only` (or `SKIP_STOCK=1`) flag in the kit would make prompt iteration much faster.

The answer-key checker also produced a false positive. It flagged `cat_office.md` because the example `USD 124.20` coincidentally matched a golden amount. The message was:

`warning: team prompt looks like it carries the answer key: cat_office.md: 1 line(s) match a golden row of this dataset`

I replaced all concrete in-range amounts with out-of-range examples (`99999.99`). The checker worked, but it would be more useful if it named the matching value and suggested using an out-of-range example.

Finally, Ollama's default context is 4096 tokens. A 55-row batch was silently truncated: the model returned only 25 rows and later requests timed out. I had to keep batches small and prompts short. A note in the docs about context/`num_ctx` would help anyone trying larger batches.

Minor: `fight-card.md` is gitignored, while the submission requires pasting it into `SUBMISSION.md`. The template says so, but it is easy to miss; a one-line reminder in the template would help.

### 2. What did you look for in Otari (dashboard, logs, config) and not find?

Row-level failure attribution. The card's stage table shows requests, rows, seconds, unparsed counts, and refused drops, but not which row or cell a stage changed. When a stage broke a clean cell, I had to diff `runs/<run>/data/messy.csv`, `runs/<run>/data/team.clean.csv`, and `runs/<run>/data/golden.csv` myself to find it. A per-stage view of changed/fixed/broken cells (by id) would be the single biggest debugging improvement.

A cell-level diff between two runs. `fight.py compare` gives a summary; I wanted an id/cell diff: which cells changed, which improved, and which regressed between two runs. I wrote local scripts for this.

Raw model replies per request. `fight-log.jsonl` records stage, model, provider, rows in/out, seconds, tokens, and unparsed counts, but not the JSON the model actually returned. When a batch produced a `"drop"` value or a garbled row, I had to reproduce the same prompt directly against Ollama to see the reply. A `--debug` flag or a bounded "last reply" field per request would make this much easier.

A per-stage prompt/hash view. The card has overall prompt bytes and the team sha, but not "this request used `prompts/dates.md`, batch 1." The stage table and `team.yml` make it inferable, but a per-stage mapping would help when comparing experiments.

The same row-level view would also show which ids were unparsed; the card only shows the count.

### 3. Would you put Otari in front of your own local models after this? Why or why not?

Yes, with a caveat. The parts I would reuse are the single OpenAI-compatible gateway, per-key usage, local-only routing, and the card's locality/integrity checks. It made "100% local" verifiable rather than a claim, and the usage table showed exactly which provider served every request. The only setup friction was the Ollama/Docker binding, which is a one-time fix.

The caveat is observability. The card is excellent for scoring, but for debugging a data pipeline I need row/cell-level attribution and raw request logs. I would use Otari for local model routing and for keeping a verifiable usage record, and I would recommend it to someone who wants a gateway plus a local audit trail. For a larger batch job, I would first add the debugging views above and set context explicitly.

## Final Result

The final submission achieved **97.5% net repair and 99.2% cell accuracy** with a locally running 3B model, **100% local**, **1.93 GB**, **189 requests**, **157.7 seconds**, and a clean `check-card` PASS. The project shows how focused prompts, per-field pipeline design, whole-file deduplication, and validation on two seeds can make a small local model effective at structured data repair without damaging already-correct values.
