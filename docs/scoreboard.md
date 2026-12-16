# CI health scoreboard

How do the workflows of some of the most-starred repos on GitHub grade
under [`gha-doctor`](https://github.com/linnea-bakshi/gha-doctor)? A
point-in-time snapshot, regenerated weekly by
[`scoreboard.yml`](https://github.com/linnea-bakshi/gha-doctor/blob/main/.github/workflows/scoreboard.yml)
running
[`scripts/scoreboard.sh`](https://github.com/linnea-bakshi/gha-doctor/blob/main/scripts/scoreboard.sh)
— every number is reproducible with one command against public data, no
clone needed:

```console
$ gha-doctor --repo facebook/react
```

_Snapshot: 2026-12-16 · gha-doctor 0.66.0 · last 100 completed runs per repo._

| Repo | Grade | Score | Biggest deduction |
|---|---|---|---|
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | **A** | 90/100 | cache pressure (−5): 90% of cache bytes are stale or pinned to PR refs |
| [apache/airflow](https://github.com/apache/airflow) | **B** | 85/100 | workflow hygiene (−5.2): 34 warning(s), 21 info finding(s) across 75 file(s) |
| [sveltejs/svelte](https://github.com/sveltejs/svelte) | **B** | 85/100 | workflow hygiene (−7): 3 warning(s), 2 info finding(s) across 5 file(s) |
| [grafana/grafana](https://github.com/grafana/grafana) | **C** | 75/100 | workflow hygiene (−15.1): 111 warning(s), 28 info finding(s) across 78 file(s) |
| [vuejs/core](https://github.com/vuejs/core) | **C** | 72/100 | workflow hygiene (−17.8): 15 warning(s), 4 info finding(s) across 9 file(s) |
| [nodejs/node](https://github.com/nodejs/node) | **C** | 71/100 | workflow hygiene (−23.1): 108 warning(s), 20 info finding(s) across 49 file(s) |
| [cli/cli](https://github.com/cli/cli) | **C** | 70/100 | workflow hygiene (−22.5): 33 warning(s), 12 info finding(s) across 16 file(s) |
| [angular/angular](https://github.com/angular/angular) | **D** | 68/100 | workflow hygiene (−26.7): 32 warning(s), 0 info finding(s) across 12 file(s) |
| [python/cpython](https://github.com/python/cpython) | **D** | 68/100 | success rate (−10.2): 84% of 92 decisive runs succeeded (skipped/cancelled not counted) |
| [astral-sh/uv](https://github.com/astral-sh/uv) | **D** | 67/100 | workflow hygiene (−15.8): 78 warning(s), 74 info finding(s) across 61 file(s) |
| [vercel/next.js](https://github.com/vercel/next.js) | **D** | 67/100 | workflow hygiene (−21.1): 79 warning(s), 38 info finding(s) across 42 file(s) |
| [pola-rs/polars](https://github.com/pola-rs/polars) | **D** | 64/100 | workflow hygiene (−30): 79 warning(s), 16 info finding(s) across 26 file(s) |
| [rust-lang/rust](https://github.com/rust-lang/rust) | **D** | 64/100 | workflow hygiene (−20.8): 6 warning(s), 1 info finding(s) across 3 file(s) |
| [microsoft/vscode](https://github.com/microsoft/vscode) | **D** | 63/100 | workflow hygiene (−30): 104 warning(s), 30 info finding(s) across 31 file(s) |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | **D** | 62/100 | workflow hygiene (−27.3): 39 warning(s), 19 info finding(s) across 16 file(s) |
| [vitejs/vite](https://github.com/vitejs/vite) | **D** | 60/100 | workflow hygiene (−17.5): 23 warning(s), 6 info finding(s) across 14 file(s) |
| [prometheus/prometheus](https://github.com/prometheus/prometheus) | **F** | 59/100 | workflow hygiene (−29.8): 44 warning(s), 3 info finding(s) across 15 file(s) |
| [huggingface/transformers](https://github.com/huggingface/transformers) | **F** | 58/100 | workflow hygiene (−30): 179 warning(s), 51 info finding(s) across 62 file(s) |
| [django/django](https://github.com/django/django) | **F** | 57/100 | success rate (−14): 78% of 49 decisive runs succeeded (skipped/cancelled not counted) |
| [home-assistant/core](https://github.com/home-assistant/core) | **F** | 54/100 | workflow hygiene (−29.1): 60 warning(s), 28 info finding(s) across 23 file(s) |
| [microsoft/typescript](https://github.com/microsoft/typescript) | **F** | 39/100 | workflow hygiene (−30): 49 warning(s), 3 info finding(s) across 9 file(s) |
| [denoland/deno](https://github.com/denoland/deno) | **F** | 37/100 | workflow hygiene (−30): 34 warning(s), 40 info finding(s) across 11 file(s) |
| [facebook/react](https://github.com/facebook/react) | **F** | 36/100 | workflow hygiene (−30): 114 warning(s), 57 info finding(s) across 26 file(s) |

**This is not a quality ranking of these projects.** It grades one narrow
thing: how their GitHub Actions setup scores on hygiene, reliability, and
efficiency signals, [formula here](score.md). A few honest caveats:

- **A snapshot, not a trend.** Success/flakiness/waste come from the last
  100 completed runs at generation time; a bad day moves the grade.
- **Skipped and cancelled runs are not failures.** Concurrency
  auto-cancels are good practice (rule D001 recommends them) and carry no
  verdict, so they're excluded from the success rate.
- **Hygiene is density-normalized** (per workflow file), so a
  40-workflow monorepo isn't penalized for sheer volume.
- Several famous repos are *absent* because their real CI isn't GitHub
  Actions: `golang/go` (LUCI), `kubernetes/kubernetes` (Prow),
  `ansible/ansible` (Azure Pipelines). Grading their incidental Actions
  runs would be misleading.
- Most findings here are the boring, fixable kind — across these repos
  the most common were D002 ×851, D003 ×270, D010 ×213 ([rule reference](rules.md)). `gha-doctor
  --fix` cleans up several of these automatically.

Want the itemized deductions behind any grade?
`gha-doctor --repo owner/repo --json | jq .score` — and see the
[badge docs](score.md#badge) to put your own repo's grade in its README.

