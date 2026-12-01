# Scripts

All scripts read from `clusters.conf` at the repo root. No cluster names are hardcoded.

Run in order, or use `setup-all.sh` for the full sequence.

| Script | What it does |
|--------|-------------|
| `extract-kubeconfigs.sh` | Pulls kubeconfigs from Hive secrets to `/tmp/<cluster>-kubeconfig.yaml` |
| `01-build-and-push.sh` | Builds the quota-scorer image and pushes to Quay |
| `02-install-addon.sh` | Helm-installs the DSF addon on the hub |
| `03-deploy-scorer.sh` | Generates ManifestWorks and deploys quota-scorer on each managed cluster |
| `04-register-scorer.sh` | Applies DynamicScorer, DynamicScoringConfig, Placement, and hub `exporter-hub.yaml` (`MODE=exporter`) |
| `05-verify.sh` | Checks pods, routes, configs, scores, and Placement decisions |
| `06-demo.sh` | Demo helpers: `start`/`stop` load-quota (40%±10 score points, opposite per cluster), `watch`/`scores`/`placement`, `fix-endpoints` |
| *(lib.sh)* `fix_scoring_endpoints` | Work around DSF rewriting `scoringEndpoint` to Thanos (`/scoring` → agent 401; [issue #34](https://github.com/open-cluster-management-io/dynamic-scoring-framework/issues/34)). Also run from `04-register-scorer.sh`, `05-verify.sh`, and `06-demo.sh start` |
| `dashboard.sh` | Polls scores and writes JSON for the HTML dashboard |
| `setup-all.sh` | Runs everything end-to-end |

## Configure clusters

Edit `clusters.conf` — one line per managed cluster:

```
# name:region
cluster1:us-east-2
cluster2:us-west-2
```

Default image: `quay.io/sfredenb/quota-scorer:latest` (override with `IMAGE=...` or script arg).
