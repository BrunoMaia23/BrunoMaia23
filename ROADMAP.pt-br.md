[English](ROADMAP.md) · Última revisão: 05/12/2026

# Roadmap
O que consigo mostrar hoje, o que ainda não consigo e o que pretendo construir para fechar a diferença. Não há datas aqui. Construo em par com uma IA (Claude Code) e com agentes revisores independentes; quem faz o quê está em [how-i-work-with-ai](how-i-work-with-ai/README.pt-br.md). Voltar ao [perfil](README.pt-br.md).

## Como ler
Cada competência abaixo tem um nível de prova e um jeito de conferir: **P** em produção no trabalho (código privado) · **O** código aberto · **D** projetado e testado sem tráfego real · **N** próximo passo, ainda sem nada para conferir. Linha com dois níveis diz qual parte é qual. Linhas P não dão para conferir de fora; os estudos de caso descrevem parte delas, e posso explicá-las numa entrevista.

## Onde estou
| Camada | Competência | Nível | Como conferir |
|---|---|---|---|
| Ingestão | Coletores Python para APIs REST com janelas incrementais e upserts idempotentes; ingestão de arquivos por SFTP | P, O | P: código privado; leia [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform). O: as cargas de arquivo [arquivo-posicional](https://github.com/BrunoMaia23/arquivo-posicional) e [importador-ficha-tecnica](https://github.com/BrunoMaia23/importador-ficha-tecnica). |
| Orquestração | Prefect e Airflow (P); Airflow com CeleryExecutor (O) | P, O | P: código privado. O: abra o arquivo da DAG no [carga-solr-airflow](https://github.com/BrunoMaia23/carga-solr-airflow). |
| Processamento em escala | Spark e Hadoop (P); Spark com Iceberg, CDC com Debezium e Kafka (O) | P, O | P: código privado. O: [ddex-medallion-pipeline](https://github.com/BrunoMaia23/ddex-medallion-pipeline), [cdc-kafka-postgres](https://github.com/BrunoMaia23/cdc-kafka-postgres). |
| Armazenamento e modelagem | PostgreSQL com um schema por fonte e conjuntos em camadas; Oracle | P | Código privado; leia [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform). |
| Armazenamento e modelagem | Projeto dbt em código aberto | N | Nada público ainda. Modelos e testes dbt vêm com o open-data-pipeline-br. |
| Qualidade | Suítes de expectativas, reconciliação, sentinelas de atualização | P | Código privado; leia [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform). |
| Qualidade | Contratos de dados num formato padrão | N | Nada ainda. Vem com o marco de contratos do open-data-pipeline-br. |
| Entrega | Planilhas e um painel estático (P); camada semântica de BI (N) | P, N | P: código privado. N: nada para mostrar ainda, e nenhum projeto planejado. |
| Operação | Deploys, checagens de saúde, notas de incidente escritas; painéis e alertas no Grafana e Prometheus | P | Código privado; os incidentes estão em [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform). |
| Nuvem | AWS (P); infraestrutura como código (N) | P, N | P: código privado. N: nada para mostrar ainda, e nenhum projeto planejado. |
| Análise | Bootstrap pareado, teste de permutação, ruído A/A | O | Bootstrap e permutação: rode `python -m perflab.compare examples/soak_a examples/soak_b` no [perf-lab](https://github.com/BrunoMaia23/perf-lab) (dados sintéticos de demonstração). Ruído A/A: leia `docs/03-know-your-noise.md` lá; é um relato cujos números vêm das minhas notas de laboratório privadas (projeto pessoal), fora do repositório. |
| Análise | Classificação de texto com validação para a frente no tempo | P | Código privado; leia [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform). |
| Fundamentos de software | Testes automatizados e CI; contêineres com Docker Compose | O | Testes: `python -m unittest discover -s tests -t .` no perf-lab e a aba Actions dos repositórios listados no [perfil](README.pt-br.md). Contêineres: os arquivos compose em `docker/` no carga-solr-airflow. |
| IA | Trabalho com agentes de código | P, O | Leia [how-i-work-with-ai](how-i-work-with-ai/README.pt-br.md). A parte aberta é o perf-lab, que diz ter sido feito em par com uma IA. |
| IA | Desenho de guardrails para LLM: validador de saída estruturada com lista permitida e testes de injeção | D | Leia [franchisee-support-chatbot](https://github.com/BrunoMaia23/case-studies/tree/main/franchisee-support-chatbot): canal simulado, nenhuma chamada a modelo, código privado. |
| IA | Funcionalidade com LLM entregue, com ciclo de avaliação | N | Nada do que entreguei chama um modelo. A primeira evidência será o ptbr-text-triage-evals. |

## O que o mercado pede
- Duas amostras de vagas de engenheiro de dados, escritas por fornecedores ([6.877](https://dev.to/gnana_6392e836fd500a957dc/data-engineer-skills-companies-want-in-2026-6877-posting-analysis-44p9), [943 do Glassdoor EUA](https://365datascience.com/career-advice/data-engineer-job-outlook-2025/)); um sinal aproximado, não um censo.
- Participações relatadas: SQL e Python ~70%, qualidade de dados 43%, AWS 40-44%, Spark 33-39%, Airflow 16-29%, CI/CD 16-30%, dbt 24%, Kafka 17-24%, Docker 8-14%, Terraform 7-14%, LLM ~9%.
- Para LLM sigo um [mapa de habilidades](https://www.deeplearning.ai/resources/ai-engineering-skills) e [textos de quem pratica](https://hamel.dev/blog/posts/evals/), não contagem de vagas; os dois põem avaliação e análise de erros em primeiro lugar.
- O que tiro disso: o básico que a maioria das vagas pede (SQL, Python, qualidade, CI) tem de ser conferível em público. Em parte já é; dbt, contratos e uma funcionalidade de LLM avaliada ainda não.

## Lacunas, em ordem
Na ordem em que pretendo fechar: as lacunas 1 e 2 têm projeto planejado abaixo, as 3 a 5 não. São lacunas da minha evidência pública.
1. **Modelagem SQL com dbt e contratos de dados, em código aberto.** Nenhum projeto dbt público e nenhum contrato num formato padrão.
2. **Funcionalidade com LLM com ciclo de avaliação e análise de erros, com custo e latência medidos.** Nada do que entreguei chama um modelo.
3. **Infraestrutura como código.** Docker Compose em público; nada de infraestrutura como código para mostrar.
4. **Ciclo de vida de ML: experimentos registrados, registro de modelos, retreino.** Nada para mostrar.
5. **Kafka em produção.** CDC com Debezium e Kafka existe só num repositório de estudo aberto.

## Projetos públicos planejados
Nenhum começou. Nenhum repositório é criado, anunciado ou fixado antes de o primeiro marco ficar verde no CI; até lá, as linhas acima continuam em N.

### open-data-pipeline-br (nome provisório, não iniciado)
- **Escopo:** um conjunto de dados aberto brasileiro com arquivos periódicos datados e sem dados pessoais (candidato: os arquivos de pontualidade de voos do regulador da aviação civil, a confirmar na página pública). Marco 1: um período, dos arquivos brutos imutáveis até um mart. Depois: períodos incrementais com correções tardias, um contrato de dados [ODCS](https://bitol-io.github.io/open-data-contract-standard/latest/), uma pequena análise com bootstrap. Feito a partir de documentação pública; nada vem de código do trabalho.
- **Stack:** Python 3.11, Prefect 3, DuckDB no CI e PostgreSQL no Docker Compose, dbt-core, pytest, ruff, lockfile do uv, GitHub Actions.
- **Pronto quando quem revisa conseguir:** rodar o quickstart de três comandos do README sobre a amostra versionada; carregar o mesmo período duas vezes e obter o mesmo mart; estragar uma linha da amostra e ver as contagens de reconciliação derrubarem a execução; rodar os testes dbt e o pytest localmente; ver as mesmas checagens verdes no GitHub Actions no último commit.
- **Linhas que move:** o projeto dbt público vai de N para O no marco 1, contratos de dados no marco de contratos. Prefect, PostgreSQL e qualidade ganham um O ao lado do P.

### ptbr-text-triage-evals (não iniciado)
- **Escopo:** classificar textos públicos em português de três jeitos (uma base com scikit-learn e divisão para a frente no tempo, um LLM atrás de um validador de saída estruturada com alternativa determinística, um híbrido) e comparar os três num conjunto-ouro que eu rotulo à mão. Dados candidatos: dados abertos de reclamações de consumidores, a confirmar. A bancada de avaliação é o produto: checagens determinísticas, um juiz validado contra os meus rótulos, casos de injeção, custo e latência, um registro de análise de erros. Feito a partir de documentação e dados públicos; nada vem de código, prompts, rótulos ou dados do trabalho.
- **Stack:** Python, scikit-learn, uma API de LLM atrás de um adaptador fino ou um modelo aberto local, validação com JSON Schema, pytest, rastros em JSONL, GitHub Actions para as checagens offline.
- **Pronto quando quem revisa conseguir:** rodar a avaliação inteira offline a partir de respostas do modelo em cache, sem chave de API; reproduzir a tabela comparativa dos três, com custo e latência, no conjunto-ouro; ler com que frequência o juiz concorda com os meus rótulos; rodar os casos de injeção e ver cada um terminar na alternativa determinística; associar cada mudança de versão a uma entrada do registro de análise de erros.
- **Linhas que move:** funcionalidade com LLM com ciclo de avaliação vai de N para O, que é código aberto e ainda não produção. Classificação de texto ganha um O ao lado do P.

## O que não vou afirmar até existir
- "AI engineer" ou "data scientist" como cargo.
- Funcionalidade com LLM em produção.
- Integração em produção com um canal de mensagens real.
- Infraestrutura como código, ou Kafka em produção.

## Fora do plano de propósito
- Colecionar certificados por colecionar. Estou me preparando para uma certificação, a GH-600 do GitHub (desenvolvimento com IA agêntica), porque ela sustenta a linha "trabalho com agentes de código"; ela só entra na lista depois que eu passar.
- Repositórios que copiam tutoriais.
- Commits feitos só para manter sequência.
