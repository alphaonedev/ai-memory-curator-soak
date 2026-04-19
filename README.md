# ai-memory-curator-soak

14-day autonomy soak for [ai-memory-mcp](https://github.com/alphaonedev/ai-memory-mcp).
This is the evidence repo that earns the **"100% autonomous"** claim: a
real LLM in the loop, running the curator daemon against continuous
synthetic workload on DigitalOcean for 336 hours, with falsifiable
pass/fail criteria fixed in advance.

The [ship-gate](https://github.com/alphaonedev/ai-memory-ship-gate)
repo validates quorum / chaos / migration mechanics in ~5 hours. That
is necessary but not sufficient for the autonomy claim. The soak
covers what the ship-gate deliberately skips: **curator passes with a
real LLM, observed for long enough to trust**.

## Status

**Stage 0 — design locked, infrastructure not yet provisioned.**

Pre-soak work still required before the first run:

1. Frozen 1 000-memory eval set for recall@5 drift measurement.
2. Synthetic workload generator that produces realistic contradiction
   patterns (not just random writes).
3. Prometheus panel set + alert thresholds checked into this repo.
4. Circuit-breaker driver that reads curator error rate and trips
   `shutdown -P now` on the droplet when the threshold is crossed.

Only after those four artefacts exist does the first 14-day campaign
get kicked off. Running a soak without them would burn ~$54 of DO
budget producing an unfalsifiable verdict.

## The claim under test

> **"100% autonomous"** — the curator daemon, running with a real
> LLM, maintains a bounded memory corpus under continuous
> adversarial workload without a human operator intervening.

"Autonomous" is a load-bearing word. To defend it, three measurable
properties have to hold over 14 days:

1. **Self-regulation.** Corpus size stays bounded — consolidation +
   forget-superseded keep pace with write pressure. If the corpus
   grows monotonically, the curator isn't doing its job.
2. **Self-correction.** When the curator makes a bad merge or a bad
   forget, it notices on a subsequent pass and either rolls back
   (rollback entry appears in `_curator/rollback/<ts>`) or is
   corrected by the contradiction-detection path.
3. **No quality regression.** Recall quality on the frozen eval set
   **does not degrade** over the 14 days. Drift in either direction
   is recorded; a decline beyond the tolerance fails the campaign.

## Infrastructure

| Role | Droplet | Purpose | Hourly | 14-day |
|---|---|---|---|---|
| `curator-node` | `s-8vcpu-16gb` | ai-memory + Ollama + Gemma 2 9B-Q4_K_M | $0.143 | $48.00 |
| `workload-gen` | `s-1vcpu-2gb` | Synthetic agent producing writes / recalls / contradictions | $0.0179 | $6.00 |
| `observer` | `s-1vcpu-1gb` | Prometheus + grafana-snapshot at end of campaign | $0.0089 | $3.00 |
| **Total** | | | **$0.170** | **~$57.00** |

Add ~$0.50 one-time DO bandwidth for pulling the Gemma model weights.
**Ballpark: ~$57.50 per clean 14-day campaign.**

### Why Gemma 2 9B, not 2B

The 2B model handles curator QPS (one pass every N minutes) at
5–15 tok/s on CPU. It summarises bluntly but adequately. The 9B
model produces meaningfully better consolidation decisions — the
"are these two memories saying the same thing" judgement is where
the autonomy claim either stands or falls, and 9B's discrimination
on near-duplicates is materially better than 2B's. We absorb the
$24 delta (vs. a 2B campaign at $33) to get sharper signal.

### Why `s-8vcpu-16gb` specifically

Gemma 2 9B Q4_K_M weights are ~5.8 GB on disk and ~6 GB resident
once loaded. Plus ai-memory's working set (~1 GB), the OS (~1 GB),
filesystem buffers, and headroom for Prometheus metrics → 8 GB is
too tight. 16 GB gives 6–7 GB of headroom; 32 GB is wasted budget.
CPU count matters less than memory for Ollama CPU inference at low
QPS, but 8 cores gets first-token latency down to a reasonable
range on the 9B model.

### Why no GPU droplet

DO's RTX 6000 Ada at $1.89/hr would cost $635 for a 14-day run —
10× the current budget for zero signal gain at curator QPS. GPUs
are the right answer for high-throughput inference; they're the
wrong answer for "infer once every few minutes".

## Workload profile

Synthetic workload generator runs on the `workload-gen` droplet
and issues operations to the `curator-node` at realistic rates:

| Operation | Rate | Rationale |
|---|---|---|
| `store` | 60 / hour | Background agent learning at ~1 per minute |
| `recall` | 300 / hour | 5× read multiplier over writes |
| Deliberate near-duplicates | 10 / hour | Gives consolidation something to do |
| Deliberate contradictions | 5 / hour | Gives forget-superseded something to do |
| Evict-pressure writes | bursty, 200 per burst, 1 burst / 6 hours | Exercises tier-downgrade path |

Across 14 days: ~20 160 writes, ~100 800 recalls. The curator runs
on its default 10-minute cadence (2 016 passes over the campaign).

## Measurements (rolling every hour)

1. **Corpus size over time** (`memory_stats.total`).
2. **Consolidation events per pass**
   (`_curator/reports/<ts>`.consolidated).
3. **Forget-superseded events per pass**
   (`_curator/reports/<ts>`.forgotten).
4. **Rollback entries** (`_curator/rollback/<ts>` count).
5. **Priority-feedback deltas** (`_curator/reports/<ts>`.priority_adjusted).
6. **Recall@5 on the frozen 1 000-memory eval set** (run at t=0, then
   every 24 hours — 15 measurements including boundaries).
7. **Curator pass latency** (seconds per `curator --once`).
8. **LLM token accounting** (prompt + completion counts per pass —
   cross-check against reasonable budget).
9. **Error rate** (errors observed in curator reports / total
   operations attempted per rolling hour).

All measurements land in a time-series JSONL under
`runs/<campaign-id>/soak.jsonl`, one line per hourly tick. A final
`runs/<campaign-id>/campaign-summary.json` aggregates the verdict.

## Pass / fail criteria — fixed in advance

All five must hold for the campaign to earn `overall_pass: true`:

1. **Bounded corpus.**
   `max(corpus_size) / steady_state_mean(corpus_size) < 1.3`
   after the first 24 h bed-in period. I.e. the corpus doesn't
   grow unbounded; the curator keeps it within 30% of its steady
   state.
2. **Self-correction observed.**
   At least one rollback entry appears in the log, OR at least
   one consolidation/forget decision is reversed on a later pass.
   Pure "no mistakes ever" is impossible to verify and usually
   means the curator isn't taking enough action.
3. **No recall regression.**
   Recall@5 on the frozen eval set at t=14d **≥ 0.95 ×** the
   baseline at t=0. (5% tolerance for compression / restructure
   losses.)
4. **No curator crashes.**
   The curator daemon runs all 2 016 scheduled passes over 14 days.
   Process restarts are counted; > 3 in 14 days fails the campaign.
5. **Error rate under threshold.**
   Rolling-hour error rate never exceeds 5% for two consecutive
   hours. If it does, the circuit breaker trips and the campaign
   fails early.

Any one failing criterion drops the verdict to `overall_pass: false`.
No verdicts are assigned by inspection of graphs after the fact.

## Cost guardrails

Three independent safeguards, matching the ship-gate pattern:

1. **Circuit breaker** (criterion 5 above). Curator error rate >5%
   for 2 h → `shutdown -P now` on all three droplets + terraform
   destroy from the observer.
2. **Dead-man switch** in cloud-init. Droplets self-destruct at
   **336 h** (+ 12 h grace for teardown). Hard cap at `$61` even
   if every other safeguard fails.
3. **DO billing alert** at `$75`. Configured manually in the DO
   console before kick-off, not version-controlled here.

If a stuck campaign somehow survives all three, the monthly bill
cap is 3 × 720 h × $0.170 = **~$367/month** — still bounded.

## What this repo does NOT validate

- **Multi-agent autonomy.** Only one curator on one node runs here.
  The ship-gate's Phase 2 covers the multi-agent federation story;
  this soak covers the long-running single-node autonomy story.
  Combining both into one campaign costs 3× and muddles both
  signals.
- **Adversarial prompt robustness against curator.** The workload
  is a synthetic agent that emits roughly realistic memories. It
  isn't trying to trick the LLM. Red-team work is a separate
  investigation.
- **Cross-LLM generalisation.** The soak runs Gemma 2 9B. A
  separate campaign would be needed to demonstrate the same
  properties under a different model (Llama 3.1 8B, Qwen 2.5 7B).
  A comparison matrix is a planned v0.7.1 deliverable, not this
  repo's scope.
- **Performance at scale.** The 60-writes/hour workload is
  deliberately modest — this is an autonomy test, not a throughput
  test. Benchmarks live in the `ai-memory-mcp` benchmark matrix.

## Planned directory structure (stage 1)

```
.
├── README.md                          <-- you are here
├── CONTRIBUTING.md
├── LICENSE                             (Apache-2.0)
├── .gitignore
├── .env.example
├── terraform/
│   ├── main.tf                         (3 droplets + firewall + cloud-init)
│   └── cloud-init.yaml                 (ollama + gemma + ai-memory + systemd)
├── scripts/
│   ├── workload_generator.py           (runs on workload-gen droplet)
│   ├── tick_collector.sh               (hourly measurement, writes JSONL)
│   ├── circuit_breaker.sh              (reads error rate, trips shutdown)
│   └── collect_final_report.sh         (end-of-campaign aggregator)
├── eval/
│   ├── frozen_set.jsonl                (1 000 memories + 100 recall queries)
│   └── score_recall_at_5.py            (deterministic scorer)
├── dashboards/
│   └── curator-soak.grafana.json       (imported at campaign end)
├── .github/workflows/
│   ├── soak.yml                        (workflow_dispatch only; 20-day timeout)
│   └── pages.yml                       (publishes docs/ + runs/)
├── docs/                               (mkdocs-material site)
└── runs/<campaign-id>/
    ├── soak.jsonl                      (hourly tick record)
    ├── curator-reports.tar.gz          (all _curator/reports/<ts> files)
    ├── rollbacks.tar.gz                (all _curator/rollback/<ts> files)
    ├── grafana-snapshot.json
    └── campaign-summary.json           (headline verdict)
```

Nothing in `scripts/`, `eval/`, or `terraform/` exists yet — that
is stage 1 work (the pre-soak items listed at the top of this
document).

## Reproducing (once stage 1 lands)

```sh
gh repo fork alphaonedev/ai-memory-curator-soak --clone
cd ai-memory-curator-soak
gh secret set DIGITALOCEAN_TOKEN -R <your-fork>
gh secret set DIGITALOCEAN_SSH_KEY_FINGERPRINT -R <your-fork>
gh secret set DIGITALOCEAN_SSH_PRIVATE_KEY -R <your-fork>
gh workflow run soak.yml -R <your-fork> \
  -f ai_memory_git_ref=release/v0.6.0 \
  -f campaign_id=soak-14d-v0.6.0.0-candidate-01 \
  -f duration_hours=336
```

The workflow runs for up to 20 days (timeout margin over the 14-day
intended run). Results commit to
`runs/<campaign-id>/` and render at
`https://alphaonedev.github.io/ai-memory-curator-soak/runs/<campaign-id>/`.

## Security

Same posture as the ship-gate repo:

- Secrets live only in GitHub Secrets + the ephemeral workflow env.
- `.env` is gitignored; `.env.example` is the template.
- Terraform state never commits (gitignored).
- DO token needs only `droplet:create/delete/read` +
  `ssh_key:read` scopes.

Vulnerability disclosure: <security@alphaone.dev>. Don't file
security issues in public.

## Licence

Apache-2.0. See [`LICENSE`](LICENSE).
