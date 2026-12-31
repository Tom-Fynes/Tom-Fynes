<div align="center">
<a href="https://fynesforge.dev/">
<img src="https://raw.githubusercontent.com/Tom-Fynes/Tom-Fynes/master/forge-banner.svg" width="100%" alt="Tom Fynes — Fynes Forge" />
</a>
</div>

<p align="center">
<a href="https://fynesforge.dev/"><img src="https://img.shields.io/badge/SITE-fynesforge.dev-1C2329?style=for-the-badge&labelColor=2A343F&color=ECDA90" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/thomas-f-b00607163/"><img src="https://img.shields.io/badge/IN-Thomas_Fynes-1C2329?style=for-the-badge&labelColor=2A343F&color=63C5EA" alt="LinkedIn" /></a>
<a href="https://x.com/_tom_codes"><img src="https://img.shields.io/badge/X-@__tom__codes-1C2329?style=for-the-badge&labelColor=2A343F&color=DD7596" alt="X" /></a>
<a href="https://stackoverflow.com/users/7031452/tom"><img src="https://img.shields.io/badge/SO-7031452-1C2329?style=for-the-badge&labelColor=2A343F&color=9F7EBE" alt="Stack Overflow" /></a>
<a href="mailto:tf.dev@icloud.com"><img src="https://img.shields.io/badge/MAIL-tf.dev-1C2329?style=for-the-badge&labelColor=2A343F&color=83AFDF" alt="Email" /></a>
</p>

> [!NOTE]
> **Current Dispatch:** Senior Data Engineer at Enlivio Health & Founder of Fynes Forge (UK). Turning messy pipelines, SQL, and agentic AI workflows into boringly reliable systems.

### What I'm Actually Obsessed With

- **Agentic data ops:** LLM-assisted transformations without losing lineage, tests, or cost control.
- **Zero-drama ingestion:** Python, SQL, Trino/Spark-scale thinking, and Airflow/cloud orchestration that don't wake people up at 3am.
- **Teaching the craft:** Making data engineering approachable before folks drown in buzzwords.

### Fynes Forge

[Fynes Forge](https://github.com/fynes-forge) is my open-source home: tools that make engineers' lives easier, plus free learning resources.

| Project | What it does |
| --- | --- |
| [forge-mock](https://github.com/fynes-forge/forge-mock) | Python CLI that creates realistic synthetic data from SQL DDL files |
| [ollama-usage](https://github.com/fynes-forge/ollama-usage) | Token usage logging, context warnings and a dashboard for local Ollama models |
| [devpulse](https://github.com/fynes-forge/devpulse) | Your GitHub activity dashboard in the terminal |
| [forge-themes](https://github.com/fynes-forge/forge-themes) | VS Code colour themes built from the Forge palette |
| [phonics-journey](https://github.com/fynes-forge/phonics-journey) | Privacy-first, offline-only phonics app |

### Free Courses

| Course | Practice repo |
| --- | --- |
| [SQL 101](https://fynesforge.dev/docs/intro) | [sql-101](https://github.com/fynes-forge/sql-101) |
| [Python 101](https://fynesforge.dev/python_101/intro) | [python-101](https://github.com/fynes-forge/python-101) |
| [Git 101](https://fynesforge.dev/git_101/intro) | [git-101](https://github.com/fynes-forge/git-101) |
| [Agents 101](https://fynesforge.dev/agents_101/intro) | — |

More writing on the [blog](https://fynesforge.dev/blog).

<details>
<summary><b>Inspect the Blueprint (Stack &amp; Topology)</b></summary>
<br />

| Layer | Tools |
| --- | --- |
| Languages | Python, SQL, JavaScript, C# |
| Data | Trino, Starburst, Snowflake, Spark, SQLMesh, Airflow |
| Cloud | Azure, AWS, GCP (a bit) |
| Tooling | Git, Docker, CI/CD, Jupyter |

Explore the [interactive versions](https://fynesforge.dev/pipelines) on my site.

#### [Lakehouse](https://fynesforge.dev/pipelines/lakehouse)

Iceberg on S3, orchestrated by Airflow.

```mermaid
flowchart LR
    A[Sources] --> B[Debezium] --> C[(Bronze)] -->|SQLMesh| D[(Silver)] -->|SQLMesh| E[(Gold)] --> F[Trino]
```

#### [GCP Native](https://fynesforge.dev/pipelines/gcp)

Modelled with dbt, orchestrated by Composer.

```mermaid
flowchart LR
    A[Events] --> B[Pub/Sub] --> C[Dataflow] --> D[(BigQuery)] --> E[Analytics]
```

#### [Streaming](https://fynesforge.dev/pipelines/streaming)

Stateful aggregations, CEP and stream-to-table writes.

```mermaid
flowchart LR
    A[Events] --> B[Kafka] --> C[Flink]
    C --> D[(Iceberg)]
    C --> E[(Redis)]
    C --> F[(Elasticsearch)]
```

#### [ELT](https://fynesforge.dev/pipelines/elt)

Managed ingestion with tested, modular transformations.

```mermaid
flowchart LR
    A[SaaS sources] --> B[Fivetran] --> C[(Snowflake)] --> D[dbt]
    D --> E[Census]
    D --> F[Tableau]
```

</details>
