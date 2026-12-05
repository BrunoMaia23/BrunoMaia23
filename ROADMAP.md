[Português (Brasil)](ROADMAP.pt-br.md) · Last reviewed: 2026-12-05

# Roadmap
What I can show today, what I cannot show yet, and what I plan to build to close the gap. There are no dates here. I build with an AI pair engineer (Claude Code) and independent reviewer agents; who does what is in [how-i-work-with-ai](how-i-work-with-ai/). Back to the [profile](README.md).

## How to read
Every skill below has a proof level and a way to check it: **P** in production at work (private code) · **O** open code · **D** designed and tested without real traffic · **N** next, with nothing to check yet. A row with two levels says which part is which. P rows cannot be checked from outside; the case studies describe some of them, and I can walk through them in an interview.

## Where I am
| Layer | Skill | Level | How to check |
|---|---|---|---|
| Ingest | Python collectors for REST APIs with incremental windows and idempotent upserts; file ingestion over SFTP | P, O | P: private code; read [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform). O: the file loaders [arquivo-posicional](https://github.com/BrunoMaia23/arquivo-posicional) and [importador-ficha-tecnica](https://github.com/BrunoMaia23/importador-ficha-tecnica). |
| Orchestrate | Prefect and Airflow (P); Airflow with CeleryExecutor (O) | P, O | P: private code. O: open the DAG file in [carga-solr-airflow](https://github.com/BrunoMaia23/carga-solr-airflow). |
| Process at scale | Spark and Hadoop (P); Spark with Iceberg, CDC with Debezium and Kafka (O) | P, O | P: private code. O: [ddex-medallion-pipeline](https://github.com/BrunoMaia23/ddex-medallion-pipeline), [cdc-kafka-postgres](https://github.com/BrunoMaia23/cdc-kafka-postgres). |
| Store and model | PostgreSQL with a schema per source and layered datasets; Oracle | P | Private code; read [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform). |
| Store and model | A dbt project in public code | N | Nothing public yet. dbt models and tests come with open-data-pipeline-br. |
| Quality | Expectation suites, reconciliation, freshness checks | P | Private code; read [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform). |
| Quality | Data contracts in a standard format | N | Nothing yet. Comes with the contract milestone of open-data-pipeline-br. |
| Serve | Spreadsheets and a static dashboard (P); a BI semantic layer (N) | P, N | P: private code. N: nothing I can show yet, and no project planned. |
| Operate | Deploys, health checks, written incident notes; Grafana and Prometheus dashboards and alerts | P | Private code; the incidents are in [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform). |
| Cloud | AWS (P); infrastructure as code (N) | P, N | P: private code. N: nothing I can show yet, and no project planned. |
| Analyse | Paired bootstrap, permutation test, A/A noise | O | Bootstrap and permutation: run `python -m perflab.compare examples/soak_a examples/soak_b` in [perf-lab](https://github.com/BrunoMaia23/perf-lab) (synthetic demo data). A/A noise: read `docs/03-know-your-noise.md` there; it is a write-up whose numbers come from my own private lab notes (personal project), not included in the repository. |
| Analyse | Text classification with forward-in-time validation | P | Private code; read [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform). |
| Software fundamentals | Automated tests and CI; containers with Docker Compose | O | Tests: `python -m unittest discover -s tests -t .` in perf-lab, and the Actions tab of the repositories listed on the [profile](README.md). Containers: the compose files under `docker/` in carga-solr-airflow. |
| AI | Working with coding agents | P, O | Read [how-i-work-with-ai](how-i-work-with-ai/). The open part is perf-lab, which says it was built with an AI pair. |
| AI | LLM guardrail design: structured-output validator with an allow-list and injection tests | D | Read [franchisee-support-chatbot](https://github.com/BrunoMaia23/case-studies/tree/main/franchisee-support-chatbot): simulated channel, no model call, private code. |
| AI | A shipped LLM feature with an evaluation loop | N | No model call exists in anything I have shipped. The first evidence will be ptbr-text-triage-evals. |

## What the market asks for
- Two vendor-written samples of data-engineer postings ([6,877](https://dev.to/gnana_6392e836fd500a957dc/data-engineer-skills-companies-want-in-2026-6877-posting-analysis-44p9), [943 Glassdoor US](https://365datascience.com/career-advice/data-engineer-job-outlook-2025/)); a rough signal, not a census.
- Reported shares: SQL and Python ~70%, data quality 43%, AWS 40-44%, Spark 33-39%, Airflow 16-29%, CI/CD 16-30%, dbt 24%, Kafka 17-24%, Docker 8-14%, Terraform 7-14%, LLM ~9%.
- For LLM work I follow a [skills map](https://www.deeplearning.ai/resources/ai-engineering-skills) and [practitioner writing](https://hamel.dev/blog/posts/evals/), not posting counts; both put evals and error analysis first.
- What I take from this: the basics most postings ask for (SQL, Python, quality, CI) must be checkable in public. They now are, in part; dbt, contracts and an evaluated LLM feature are not.

## Gaps, ranked
Ranked by what I will close first: gaps 1 and 2 have a planned project below, 3 to 5 do not. They are gaps in my own public evidence.
1. **SQL-first modelling with dbt, and data contracts, in public code.** No public dbt project and no contract in a standard format.
2. **An LLM feature with an evaluation and error-analysis loop, with cost and latency measured.** No model call exists in anything I have shipped.
3. **Infrastructure as code.** Docker Compose in public; no infrastructure as code to show.
4. **ML lifecycle: tracked experiments, a model registry, retraining.** Nothing to show.
5. **Kafka in production.** CDC with Debezium and Kafka exists only as an open study repository.

## Planned public projects
Neither is started. No repository is created, announced or pinned before its first milestone is green in CI; until then the rows above stay at N.

### open-data-pipeline-br (working name, not started)
- **Scope:** one Brazilian open dataset with dated periodic files and no personal data (candidate: the civil-aviation regulator's flight-punctuality files, to be confirmed on the public page). Milestone 1: one period from immutable raw files to one mart. Later: incremental periods with late corrections, an [ODCS](https://bitol-io.github.io/open-data-contract-standard/latest/) data contract, a small bootstrap analysis. Built from public documentation; nothing comes from work code.
- **Stack:** Python 3.11, Prefect 3, DuckDB in CI and PostgreSQL in Docker Compose, dbt-core, pytest, ruff, a uv lockfile, GitHub Actions.
- **Done when a reviewer can:** run the three-command quickstart from the README on the committed sample; load the same period twice and get the same mart; break one sample row and watch the reconciliation counts fail the run; run the dbt tests and pytest locally; see the same checks green in GitHub Actions on the latest commit.
- **Rows it moves:** the public dbt project goes from N to O at milestone 1, data contracts at the contract milestone. Prefect, PostgreSQL and quality gain an O beside the P.

### ptbr-text-triage-evals (not started)
- **Scope:** classify public Portuguese-language texts three ways (a scikit-learn baseline with a forward-in-time split, an LLM behind a structured-output validator with a deterministic fallback, a hybrid) and compare them on a golden set I label by hand. Candidate data: public consumer-complaint open data, to be confirmed. The evaluation harness is the product: deterministic checks, a judge validated against my labels, injection cases, cost and latency, an error-analysis log. Built from public documentation and public data; nothing comes from work code, prompts, labels or data.
- **Stack:** Python, scikit-learn, one LLM API behind a thin adapter or a local open model, JSON Schema validation, pytest, JSONL traces, GitHub Actions for the offline checks.
- **Done when a reviewer can:** run the whole evaluation offline from cached model responses, with no API key; reproduce the three-way comparison table, with cost and latency, on the golden set; read how often the judge agrees with my labels; run the injection cases and see each one end in the deterministic fallback; match every version change to an entry in the error-analysis log.
- **Rows it moves:** an LLM feature with an evaluation loop goes from N to O, which is open code and still not production. Text classification gains an O beside the P.

## What I will not claim until it exists
- "AI engineer" or "data scientist" as a title.
- An LLM feature in production.
- A production integration with a real messaging channel.
- Infrastructure as code, or Kafka in production.

## Not planned on purpose
- Collecting certificates for their own sake. I am preparing one certification, GitHub's GH-600 (agentic AI development), because it backs the "working with coding agents" row; it is listed only once I pass.
- Tutorial clone repositories.
- Commits made to keep a streak.

## Resumo em português
- Este roadmap mostra o que consigo provar hoje, o que ainda não consigo e o que pretendo construir; não tem datas.
- Níveis: P em produção no trabalho (código privado), O código aberto, D projetado e testado sem tráfego real, N próximo passo.
- Hoje: pipelines em Python, Prefect, Airflow, Spark, PostgreSQL, Oracle, qualidade de dados, observabilidade e AWS em P; Airflow, Spark, Kafka, Docker Compose, estatística pareada, testes e CI em O.
- Lacunas, na ordem em que pretendo fechar: dbt e contratos de dados em código aberto; LLM com ciclo de avaliação; infraestrutura como código; ciclo de vida de ML; Kafka em produção.
- Projetos planejados e não iniciados: open-data-pipeline-br e ptbr-text-triage-evals; nenhum repositório aparece antes do primeiro marco verde no CI.
- Não afirmo título de "AI engineer" ou "data scientist" nem LLM em produção. Versão completa: [ROADMAP.pt-br.md](ROADMAP.pt-br.md).
