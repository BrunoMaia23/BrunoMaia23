[Português (Brasil)](README.pt-br.md)

# Bruno Maia

**Data engineer: production data pipelines, data-quality gates, measured experiments.**

Mid-level data engineer at a Brazilian music-rights organization since August 2025: Airflow, Spark and Hadoop, Oracle, Grafana and Prometheus. Since 2024 I have also worked, as an independent contractor, on the private data platform of a Brazilian restaurant-franchise company: scheduled Python pipelines that load PostgreSQL on AWS, with data-quality checks and a publish gate on the datasets that have one.

Rio de Janeiro, Brazil · [LinkedIn](https://www.linkedin.com/in/bruno-maia-931124146/)

## Open in two minutes

| What | What it shows | How to check |
|---|---|---|
| [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform) | Case study of a production data platform: architecture, decisions with their trade-offs, data-quality gates and two incidents. No code. | Text and diagrams only. |
| [franchisee-support-chatbot](https://github.com/BrunoMaia23/case-studies/tree/main/franchisee-support-chatbot) | Franchisee support bot validated on a simulated channel; no language-model call; never used by real users. | Text and diagrams only. |
| [perf-lab](https://github.com/BrunoMaia23/perf-lab) | A measurement lab: repeated-baseline (A/A) runs to size the noise, adopted after an audit corrected the first results; a paired bootstrap and a permutation test for the comparison; and a tweak that showed no measurable gain, reported as such. Built with an AI pair programmer (Claude Code). | `python -m perflab.compare examples/soak_a examples/soak_b` (synthetic demo data), then `python -m unittest discover -s tests -t .` |
| [carga-solr-airflow](https://github.com/BrunoMaia23/carga-solr-airflow) | A 2025 Airflow + Solr + Docker pipeline: a weekly DAG cleans a CSV with pandas and indexes it in Solr. The code landed in five commits on 14 and 15 July 2025, all under my git author name; later commits change only the README. | Two minutes: read the DAG and `scripts/`. Longer: run the compose commands in its README, trigger the DAG, query the collection. |
| [how-i-work-with-ai](how-i-work-with-ai/) | Who does what when I build with coding agents, and how the output gets checked. | Text and one diagram; two minutes to skim. |

## More public repositories

From-scratch versions, with made-up data, of problems I solved or helped solve at work. None holds company code or data, and each README says where the problem came from. The READMEs are in Portuguese. Each has a test workflow whose latest run on GitHub Actions was green (checked on 2026-12-05).

- [ddex-medallion-pipeline](https://github.com/BrunoMaia23/ddex-medallion-pipeline): DDEX XML in layers with Spark and Iceberg, checked cell by cell against the legacy system
- [cdc-kafka-postgres](https://github.com/BrunoMaia23/cdc-kafka-postgres): continuous replication with Debezium and Kafka; the consumer stores the offset in the target database, in the same transaction as the data
- [matching-de-obras](https://github.com/BrunoMaia23/matching-de-obras): matching a partner's musical works against the catalogue, with an explainable score and review of doubtful cases
- [fila-para-api](https://github.com/BrunoMaia23/fila-para-api): relaying a database queue to an API with no resend, and resume by step
- [recalculo-com-replica](https://github.com/BrunoMaia23/recalculo-com-replica): a daily recalculation that waits until the replica really matches before summing
- [importador-ficha-tecnica](https://github.com/BrunoMaia23/importador-ficha-tecnica): Excel sheet to database, with a JSON contract and one transaction per sheet
- [arquivo-posicional](https://github.com/BrunoMaia23/arquivo-posicional): fixed-width file to database, with a declarative layout and apply-by-difference
- [sync-pastas-s3](https://github.com/BrunoMaia23/sync-pastas-s3): folder sync with S3, driven by one YAML per document type
- [powerbi-pdf-completo](https://github.com/BrunoMaia23/powerbi-pdf-completo): the full PDF of a Power BI report, through a paginated report opened by URL
- [monitor-urls-quebradas](https://github.com/BrunoMaia23/monitor-urls-quebradas): URLs broken by a site migration, ranked by traffic, with a suggested redirect

Study projects: [vendas-supermercado-databricks](https://github.com/BrunoMaia23/vendas-supermercado-databricks), the data-engineering MVP of my postgraduate course.

## Skills map

Level: **P** in production at work (private code) · **O** open code · **D** designed and tested without real traffic · **N** next.

| Skill | Level | Evidence | How to check |
|---|---|---|---|
| SQL | P | PostgreSQL, Oracle | private code; ask me in an interview |
| Incremental, idempotent loads in Python | P, O | P: Python, pandas, PostgreSQL on AWS. O: the file loaders above | O: [arquivo-posicional](https://github.com/BrunoMaia23/arquivo-posicional), [importador-ficha-tecnica](https://github.com/BrunoMaia23/importador-ficha-tecnica) |
| Orchestration | P, O | P: Prefect, Airflow. O: Airflow (CeleryExecutor) in carga-solr-airflow. | P: private code; ask me in an interview. O: open the DAG file and `docker/docker-compose-airflow.yml`. |
| Distributed processing and streaming | P, O | P: Spark and Hadoop at my current job. O: Spark with Iceberg, Debezium with Kafka | [ddex-medallion-pipeline](https://github.com/BrunoMaia23/ddex-medallion-pipeline), [cdc-kafka-postgres](https://github.com/BrunoMaia23/cdc-kafka-postgres) |
| Data-quality checks | P | Great Expectations, reconciliation checks | read [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform) |
| Observability | P | Grafana and Prometheus dashboards and alerts for pipelines | private code; ask me in an interview |
| Backend reliability patterns: transactional outbox, bot-to-human handoff under a lock | D | [franchisee-support-chatbot](https://github.com/BrunoMaia23/case-studies/tree/main/franchisee-support-chatbot) case study | read the study; the code is private |
| Statistics for decisions: paired bootstrap, permutation test, A/A noise | O | [perf-lab](https://github.com/BrunoMaia23/perf-lab) | `perflab.compare` for the bootstrap and the permutation test; `docs/03-know-your-noise.md` in the repo for A/A |
| Automated tests and CI | O | perf-lab and the repositories above | the `unittest` command above; the Actions tab of each repository |
| Working with coding agents | P, O | Claude Code at work (P) and in perf-lab (O), where an independent agent recomputed the results | read [how-i-work-with-ai](how-i-work-with-ai/) |
| LLM application engineering | N | No model call in anything I have shipped. | [ROADMAP.md](ROADMAP.md) |
| dbt project in public, infrastructure as code | N | Not in public code yet. | [ROADMAP.md](ROADMAP.md) |

## How I work with AI

I build with an AI pair engineer (Claude Code) and independent reviewer agents, and today the assistant writes most of the code. I set the scope and the acceptance criteria, make the decisions, and ask for evidence before I accept a conclusion. Passwords, logins and messages to third parties are always mine; pushes to main and irreversible actions wait for my explicit go-ahead. The full account, with the failures on record, is in [how-i-work-with-ai](how-i-work-with-ai/).

## Ask me about

- Idempotent loads and reconciliation: how a pipeline repairs its own gaps.
- The statistically null overclock: measuring noise before believing a difference.
- How I check code written by an agent.

## Background

- Education: postgraduate (lato sensu) in Data Science and Analytics, PUC-Rio (2024–2025); bachelor's in Production Engineering, Estácio (2015–2020).
- Certification: Databricks Fundamentals (2026).
- Earlier: BI analyst (2022–2024) and supply-chain roles (2019–2022) at a multinational food company.
- English: intermediate.

[Where I am heading and what I have not done yet](ROADMAP.md)
