# Resound

Customer feedback arrives in public reviews, forums, and social posts, but the people who can act on it rarely have one place to see it. **Resound helps product managers, customer success teams, and engineering leads turn that scattered feedback into signals with clear owners and a reviewable history.**

Instead of asking an LLM to make every decision, Resound uses it to interpret unstructured text and uses brand-specific routing rules to assign an owner. A reviewer can correct the route or record whether it was right without erasing the original decision.

## How it works

```mermaid
flowchart LR
    A["Ingest a public post"] --> B["Filter and classify via OpenRouter"]
    B --> C["Route by brand rules"]
    C --> D["Human reviews or reroutes"]
    D --> E["Append signals, routes, and feedback to memory"]
    B --> E
    C --> E
    E --> F["React reads from FastAPI"]
```

In the dashboard, use **Signals** to inspect the summary, severity, and assigned owner; **Patterns** to look for recurring themes; and **Memory** to review past routes and mark them correct or wrong. For example, a hypothetical post about repeated checkout failures could be classified as a product issue, routed to engineering, and corrected by a reviewer if it belongs with customer success. The history preserves the decision and the correction.

Brand bundles define source settings, classification context, routing rules, and owners without changing the pipeline. See [Architecture](docs/ARCHITECTURE.md) and the [product requirements](docs/PRD.md) for the design and tradeoffs.

## Run the React dashboard locally

Use Python 3.13, [uv](https://docs.astral.sh/uv/), Node.js 24, and [pnpm 11.9.0](https://pnpm.io/installation) (the workspace pin). This setup uses local SQLite and does not require Postgres, Temporal, or provider credentials.

**Terminal 1 — repository root:**

```sh
uv sync --locked --python 3.13
uv run resound populate-demo-brands --organization demo --seed-only
uv run resound api --host 127.0.0.1 --port 8000
```

**Terminal 2 — start from the repository root:**

```sh
cd Resound-UI/Builtiful-Interface
pnpm install --frozen-lockfile
PORT=5000 BASE_PATH=/ VITE_API_BASE_URL=http://127.0.0.1:8000 VITE_RESOUND_ORGANIZATION=demo pnpm --filter @workspace/resound dev
```

Open [the dashboard](http://localhost:5000) or check [API health](http://127.0.0.1:8000/api/healthz). The two demo brands are **Liquid Death** and **Notion**. On a fresh database, `--seed-only` creates the demo organization, brand records, and listening profiles, not signals. An empty feed is expected until data is ingested.

### Optional: populate from live Reddit data

Copy [`.env.example`](.env.example) to `.env` and set `APIFY_API_TOKEN` and `OPENROUTER_API_KEY`. From the repository root, preview the plan before running a bounded ingest. The preview makes no writes or provider calls; the live run uses paid providers, and the number of relevant signals depends on what the search returns.

```sh
uv run resound populate-demo-brands --organization demo --source reddit --max-items 10 --dry-run
uv run resound populate-demo-brands --organization demo --source reddit --max-items 10 --strict
```

For Postgres, Temporal workers, and deployed ingestion, see the [production backend runbook](docs/runbooks/production-backend.md). The legacy Streamlit dashboard is still available via `uv run resound dashboard --brand liquiddeath`; the React app is the primary interface.

## How success would be measured

**PRD targets, not measured results:** route a signal in under 60 seconds, reach at least 80% classification accuracy for brand relevance and topic area on a hand-labeled set of 100 signals, and have at least 70% of reviewed routes marked “right person.” See the [PRD success metrics](docs/PRD.md#9-success-metrics) for the full set.

## Verify

From the repository root:

```sh
uv run --locked --extra dev pytest
```

From `Resound-UI/Builtiful-Interface` after installing dependencies:

```sh
pnpm --filter @workspace/api-client-react test
pnpm run typecheck
PORT=5000 BASE_PATH=/ pnpm --filter @workspace/resound build
```

## License

Proprietary.
