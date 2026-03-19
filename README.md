# dataops-skills

DataOps Skills for Claude Code — data pipeline operational knowledge codified as diagnostic trees.

Based on real CDC pipeline operational experience (20M+ trades, 50-hour Flink crash incident, Kafka cluster recovery).

## Skills (6)

| Skill | What it does |
|-------|-------------|
| **kafka-debug** | Consumer lag diagnosis with Flink crash detection pattern |
| **flink-ops** | Checkpoint management, Job recovery, restart procedures |
| **clickhouse-ops** | Partition optimization, slow query diagnosis, UTC/KST handling |
| **dbt-workflow** | run → test → failure triage → fix procedures |
| **game-analytics** | Circuit Connect user analysis, A/B test queries |
| **incident-report** | Incident timeline generation with template |

## Commands (4)

| Command | What it does |
|---------|-------------|
| `/pipeline` | Full pipeline health check (Kafka → Flink → ClickHouse) |
| `/data-quality` | dbt test + ClickHouse data quality checks |
| `/game-ops` | Circuit Connect game analytics |
| `/incident` | Start incident response workflow |

## Installation

```bash
/plugin marketplace add Aguantar/dataops-skills
/plugin install dataops-skills-plugin@dataops-skills
```

## Works best with

These MCP servers provide the tools that skills reference:

```bash
pip install clickhouse-dataops-mcp kafka-dataops-mcp
```

## License

MIT
