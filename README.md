# chronos-skill

An agent skill that gives any MCP-compatible AI agent the ability to investigate data quality incidents autonomously using [CHRONOS](https://github.com/guglxni/chronos) — a root cause analysis engine for data pipelines.

## Installation

```bash
npx skills add guglxni/chronos-skill
```

Installs globally across all supported agents (Claude Code, OpenClaw, Cursor, Hermes, AutoGen, LangChain, Zed, and 30+ more).

## What This Skill Does

Drops a `/chronos` command into your agent session. When a data quality test fails, the agent can trigger a full investigation and get back a structured incident report — root cause, confidence score, evidence chain, and recommended actions — without any human involvement.

Use when:
- A data pipeline test has failed and you need to know why
- You want to understand which downstream assets are affected by a broken table
- You need to walk upstream lineage to find the origin of a data failure
- You want to pull a list of current open incidents from your data catalog

## Commands

```
/chronos investigate <entity_fqn>                          # Full 10-step RCA investigation
/chronos investigate <entity_fqn> --test <test_name>       # Scope to a specific test
/chronos investigate <entity_fqn> --message "row count 0"  # Include the failure message
/chronos get <incident_id>                                 # Fetch a completed report
/chronos list                                              # List recent incidents
/chronos list --status open                                # Filter by status
/chronos lineage <entity_fqn>                              # Walk upstream lineage
/chronos lineage <entity_fqn> --direction downstream       # Blast radius (downstream)
/chronos lineage <entity_fqn> --depth 5                    # Custom hop depth
/chronos failures                                          # Poll for current test failures
```

## How It Works

CHRONOS runs a ten-step investigation pipeline for each incident:

1. Resolves the entity in OpenMetadata (schema, owner, tier, tags)
2. Retrieves test failure history
3. Queries a temporal knowledge graph for recent changes
4. Detects schema diffs (column additions, removals, type changes)
5. Walks dbt DAG upstream for source-level failures
6. Searches codebase for recent commits touching the entity
7. Enumerates downstream assets at risk
8. Pulls OpenMetadata audit log for recent mutations
9. Synthesizes all evidence through an LLM for root cause reasoning
10. Generates W3C PROV-O provenance artifacts for audit trails

The investigation returns immediately with an `incident_id`. The agent polls until complete, then renders the report.

## Environment Variables

The skill defaults to the hosted CHRONOS API. For a local or private deployment, set:

| Variable | Description |
|----------|-------------|
| `CHRONOS_API_URL` | Override the base URL (default: hosted Heroku instance) |
| `OPENMETADATA_HOST` | OpenMetadata API base URL |
| `OPENMETADATA_JWT` | OpenMetadata JWT token |
| `LITELLM_PROXY_URL` | LiteLLM proxy for LLM routing |

## MCP Integration

CHRONOS also runs a native MCP server for agents that prefer direct tool calling over the `/chronos` skill interface:

```bash
# stdio (Claude Desktop)
chronos-mcp

# SSE (remote agents — OpenClaw, Hermes, AutoGen)
chronos-mcp --transport sse --host 0.0.0.0 --port 8101

# With 24/7 autonomous monitoring
chronos-mcp --transport sse --port 8101 --monitor --poll-interval 60
```

Available tools: `trigger_investigation`, `get_incident`, `list_incidents`, `query_lineage`, `search_entity`, `get_graph_context`, `poll_failures`

Agent discovery card: [`/.well-known/agent-card.json`](https://chronos-api-0e8635fe890d.herokuapp.com/.well-known/agent-card.json)

## Skill Structure

```
chronos-skill/
├── SKILL.md        # Skill definition loaded by the skills CLI
└── README.md       # This file
```

## License

MIT
