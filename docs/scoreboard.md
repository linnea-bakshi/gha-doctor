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

_Snapshot: 2026-12-09 · gha-doctor 0.66.0 · last 100 completed runs per repo._

| Repo | Grade | Score | Biggest deduction |
|---|---|---|---|
| [python/cpython](https://github.com/python/cpython) | **B** | 82/100 | workflow hygiene (−8.6): 18 warning(s), 11 info finding(s) across 24 file(s) |
| [sveltejs/svelte](https://github.com/sveltejs/svelte) | **B** | 80/100 | success rate (−7.4): 88% of 34 decisive runs succeeded (skipped/cancelled not counted) |
| [apache/airflow](https://github.com/apache/airflow) | **C** | 77/100 | workflow hygiene (−5.2): 34 warning(s), 21 info finding(s) across 75 file(s) |
| [django/django](https://github.com/django/django) | **C** | 77/100 | success rate (−7.1): 89% of 53 decisive runs succeeded (skipped/cancelled not counted) |
| [vuejs/core](https://github.com/vuejs/core) | **C** | 77/100 | workflow hygiene (−17.8): 15 warning(s), 4 info finding(s) across 9 file(s) |
| [rust-lang/rust](https://github.com/rust-lang/rust) | **C** | 71/100 | workflow hygiene (−20.8): 6 warning(s), 1 info finding(s) across 3 file(s) |
| [grafana/grafana](https://github.com/grafana/grafana) | **D** | 68/100 | workflow hygiene (−15.1): 109 warning(s), 28 info finding(s) across 77 file(s) |
| [microsoft/typescript](https://github.com/microsoft/typescript) | **D** | 61/100 | workflow hygiene (−30): 50 warning(s), 4 info finding(s) across 10 file(s) |
| [microsoft/vscode](https://github.com/microsoft/vscode) | **D** | 61/100 | workflow hygiene (−30): 102 warning(s), 30 info finding(s) across 30 file(s) |
| [home-assistant/core](https://github.com/home-assistant/core) | **D** | 60/100 | workflow hygiene (−30): 60 warning(s), 28 info finding(s) across 22 file(s) |
| [facebook/react](https://github.com/facebook/react) | **F** | 59/100 | workflow hygiene (−30): 114 warning(s), 57 info finding(s) across 26 file(s) |
| [cli/cli](https://github.com/cli/cli) | **F** | 58/100 | workflow hygiene (−22.5): 33 warning(s), 12 info finding(s) across 16 file(s) |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | **F** | 57/100 | workflow hygiene (−27.3): 39 warning(s), 19 info finding(s) across 16 file(s) |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | **F** | 57/100 | success rate (−22.6): 64% of 36 decisive runs succeeded (skipped/cancelled not counted) |
| [vercel/next.js](https://github.com/vercel/next.js) | **F** | 55/100 | workflow hygiene (−21.3): 78 warning(s), 37 info finding(s) across 41 file(s) |
| [vitejs/vite](https://github.com/vitejs/vite) | **F** | 55/100 | workflow hygiene (−17.5): 23 warning(s), 6 info finding(s) across 14 file(s) |
| [huggingface/transformers](https://github.com/huggingface/transformers) | **F** | 54/100 | workflow hygiene (−30): 179 warning(s), 51 info finding(s) across 62 file(s) |
| [nodejs/node](https://github.com/nodejs/node) | **F** | 54/100 | workflow hygiene (−22.8): 109 warning(s), 20 info finding(s) across 50 file(s) |
| [angular/angular](https://github.com/angular/angular) | **F** | 53/100 | workflow hygiene (−26.7): 32 warning(s), 0 info finding(s) across 12 file(s) |
| [pola-rs/polars](https://github.com/pola-rs/polars) | **F** | 51/100 | workflow hygiene (−30): 75 warning(s), 16 info finding(s) across 25 file(s) |
| [denoland/deno](https://github.com/denoland/deno) | **F** | 47/100 | workflow hygiene (−30): 34 warning(s), 40 info finding(s) across 11 file(s) |
| [prometheus/prometheus](https://github.com/prometheus/prometheus) | **F** | 44/100 | workflow hygiene (−28.6): 45 warning(s), 3 info finding(s) across 16 file(s) |
| [astral-sh/uv](https://github.com/astral-sh/uv) | **F** | 41/100 | workflow hygiene (−18.7): 77 warning(s), 73 info finding(s) across 51 file(s) |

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
  the most common were D002 ×843, D003 ×273, D010 ×214 ([rule reference](rules.md)). `gha-doctor
  --fix` cleans up several of these automatically.

Want the itemized deductions behind any grade?
`gha-doctor --repo owner/repo --json | jq .score` — and see the
[badge docs](score.md#badge) to put your own repo's grade in its README.

