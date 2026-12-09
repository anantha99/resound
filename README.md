# Resound

**Resound is a self-hosted way for brands to connect customer feedback to the internal teams that can act on it.** Feedback arrives in forums and social posts; Resound gives product, customer success, and engineering teams a shared queue with clear owners and a reviewable history on infrastructure the brand controls.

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

In the dashboard, use **Signals** to inspect severity and the assigned owner, **Patterns** to look for recurring themes, and **Memory** to review past routes and mark them correct or wrong. The history preserves the original routing decision and any corrections.

Brand bundles define source settings, classification context, routing rules, and owners without changing the pipeline. See [Architecture](docs/ARCHITECTURE.md) and the [product requirements](docs/PRD.md) for the design and tradeoffs.

## Self-host the demo · no API keys

Use Python 3.13, [uv](https://docs.astral.sh/uv/), Node.js 24, and [pnpm 11.9.0](https://pnpm.io/installation) (the workspace pin). This setup uses local SQLite and does not require Postgres, Temporal, or provider credentials.

**Terminal 1 — repository root:**

```sh
uv sync --locked --python 3.13
export RESOUND_DATABASE_URL=sqlite:///./data/resound-demo.db
uv run resound seed-demo-signals --organization demo
uv run resound api --host 127.0.0.1 --port 8000
```

**Terminal 2 — start from the repository root:**

```sh
cd Resound-UI/Builtiful-Interface
pnpm install --frozen-lockfile
PORT=5000 BASE_PATH=/ VITE_API_BASE_URL=http://127.0.0.1:8000 VITE_RESOUND_ORGANIZATION=demo pnpm --filter @workspace/resound dev
```

Open [the dashboard](http://localhost:5000). In **Signals**, inspect a Liquid Death billing example, then switch to Notion to see a sync issue routed to engineering. In **Memory**, compare a reviewed route with one awaiting feedback. These are **synthetic examples**, not customer posts or live model results. The demo uses the bundled routing rules and prewritten classifications; it does not call any providers or send notifications.

Re-running the seed command won't duplicate signals or overwrite reviews. To reset the examples (including their dates), choose a new SQLite filename. The separate live-population command's `--seed-only` option still creates only the organization, brands, and listening profiles.

## Deploy for your own brand

1. Copy [the Notion bundle](brands/notion) into `brands/<your-brand>/`. Set the name and contacts in `brand.yaml`, Reddit search terms and communities in `sources.yaml`, and your products and terminology in `understanding.md`. Edit `routing.yaml` to match how your teams handle issues and `people.yaml` to map the owners. Optionally override model settings in `models.yaml`.
2. Copy [`.env.example`](.env.example) to `.env`. Use a separate database from the demo; set `APIFY_API_TOKEN` and `OPENROUTER_API_KEY` for live public listening and classification. Run a bounded Reddit sync from the repository root, replacing the example slugs:

   ```sh
   uv run resound sync-public-listening --brand your-brand --organization your-team --source reddit --max-items 10
   ```

3. Run the API and point the React app at it with `VITE_API_BASE_URL` and `VITE_RESOUND_ORGANIZATION=your-team`. The commands above are for local use. For a shared deployment, follow the [production backend runbook](docs/runbooks/production-backend.md) for Postgres, migrations, and Temporal workers. Set `RESOUND_CORS_ORIGINS` to your frontend origin and restrict access to trusted users behind your own authentication; the tenant header selects a workspace and is not authentication.

### Optional: run the demo brands with live Reddit data

Copy [`.env.example`](.env.example) to `.env` and set `APIFY_API_TOKEN` and `OPENROUTER_API_KEY`. From the repository root, preview the plan before running a bounded ingest. The preview makes no writes or provider calls; the live run uses paid providers, and the number of relevant signals depends on what the search returns.

```sh
uv run resound populate-demo-brands --organization demo --source reddit --max-items 10 --dry-run
uv run resound populate-demo-brands --organization demo --source reddit --max-items 10 --strict
```

Use a separate database from the synthetic demo so example rows don't mix with live data. The legacy Streamlit dashboard is still available via `uv run resound dashboard --brand liquiddeath`; the React app is the primary interface.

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
