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

_Snapshot: 2026-12-30 · gha-doctor 0.66.0 · last 100 completed runs per repo._

| Repo | Grade | Score | Biggest deduction |
|---|---|---|---|
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | **A** | 91/100 | cache pressure (−5): 55% of cache bytes are stale or pinned to PR refs |
| [python/cpython](https://github.com/python/cpython) | **B** | 86/100 | workflow hygiene (−6.7): 13 warning(s), 10 info finding(s) across 23 file(s) |
| [apache/airflow](https://github.com/apache/airflow) | **B** | 84/100 | workflow hygiene (−5.6): 37 warning(s), 23 info finding(s) across 76 file(s) |
| [sveltejs/svelte](https://github.com/sveltejs/svelte) | **C** | 79/100 | success rate (−7.6): 88% of 33 decisive runs succeeded (skipped/cancelled not counted) |
| [grafana/grafana](https://github.com/grafana/grafana) | **C** | 78/100 | workflow hygiene (−13.3): 97 warning(s), 28 info finding(s) across 78 file(s) |
| [cli/cli](https://github.com/cli/cli) | **C** | 72/100 | workflow hygiene (−22.4): 37 warning(s), 13 info finding(s) across 18 file(s) |
| [nodejs/node](https://github.com/nodejs/node) | **C** | 71/100 | workflow hygiene (−22.9): 105 warning(s), 20 info finding(s) across 48 file(s) |
| [vercel/next.js](https://github.com/vercel/next.js) | **C** | 71/100 | workflow hygiene (−19.1): 76 warning(s), 40 info finding(s) across 45 file(s) |
| [django/django](https://github.com/django/django) | **D** | 68/100 | success rate (−10.6): 83% of 71 decisive runs succeeded (skipped/cancelled not counted) |
| [rust-lang/rust](https://github.com/rust-lang/rust) | **D** | 67/100 | workflow hygiene (−20.8): 6 warning(s), 1 info finding(s) across 3 file(s) |
| [astral-sh/uv](https://github.com/astral-sh/uv) | **D** | 66/100 | workflow hygiene (−15.6): 78 warning(s), 74 info finding(s) across 62 file(s) |
| [microsoft/vscode](https://github.com/microsoft/vscode) | **D** | 65/100 | workflow hygiene (−30): 105 warning(s), 30 info finding(s) across 31 file(s) |
| [home-assistant/core](https://github.com/home-assistant/core) | **D** | 62/100 | workflow hygiene (−27.5): 59 warning(s), 28 info finding(s) across 24 file(s) |
| [vitejs/vite](https://github.com/vitejs/vite) | **D** | 62/100 | workflow hygiene (−17.5): 23 warning(s), 6 info finding(s) across 14 file(s) |
| [angular/angular](https://github.com/angular/angular) | **D** | 60/100 | workflow hygiene (−26.7): 32 warning(s), 0 info finding(s) across 12 file(s) |
| [pola-rs/polars](https://github.com/pola-rs/polars) | **D** | 60/100 | workflow hygiene (−30): 88 warning(s), 19 info finding(s) across 28 file(s) |
| [huggingface/transformers](https://github.com/huggingface/transformers) | **F** | 57/100 | workflow hygiene (−30): 179 warning(s), 51 info finding(s) across 62 file(s) |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | **F** | 57/100 | workflow hygiene (−27.3): 39 warning(s), 19 info finding(s) across 16 file(s) |
| [vuejs/core](https://github.com/vuejs/core) | **F** | 55/100 | success rate (−18.1): 71% of 76 decisive runs succeeded (skipped/cancelled not counted) |
| [microsoft/typescript](https://github.com/microsoft/typescript) | **F** | 52/100 | workflow hygiene (−30): 49 warning(s), 3 info finding(s) across 9 file(s) |
| [prometheus/prometheus](https://github.com/prometheus/prometheus) | **F** | 52/100 | workflow hygiene (−29.8): 44 warning(s), 3 info finding(s) across 15 file(s) |
| [facebook/react](https://github.com/facebook/react) | **F** | 50/100 | workflow hygiene (−30): 115 warning(s), 57 info finding(s) across 26 file(s) |
| [denoland/deno](https://github.com/denoland/deno) | **F** | 41/100 | workflow hygiene (−30): 34 warning(s), 40 info finding(s) across 11 file(s) |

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
  the most common were D002 ×849, D003 ×267, D010 ×215 ([rule reference](rules.md)). `gha-doctor
  --fix` cleans up several of these automatically.

Want the itemized deductions behind any grade?
`gha-doctor --repo owner/repo --json | jq .score` — and see the
[badge docs](score.md#badge) to put your own repo's grade in its README.

