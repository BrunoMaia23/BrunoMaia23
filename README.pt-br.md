[English](README.md)

# Bruno Maia

**Engenheiro de dados: pipelines em produção, travas de qualidade de dados, experimentos medidos.**

Engenheiro de dados pleno numa entidade brasileira de direitos autorais musicais desde agosto de 2025: Airflow, Spark e Hadoop, Oracle, Grafana e Prometheus. Desde 2024 também atuo como prestador de serviço (PJ) na plataforma de dados (código privado) de uma rede brasileira de franquias de restaurantes: pipelines agendados em Python que carregam um PostgreSQL na AWS, com checagens de qualidade e uma trava de publicação nos conjuntos de dados que têm uma.

Rio de Janeiro, Brasil · [LinkedIn](https://www.linkedin.com/in/bruno-maia-931124146/)

## Para abrir em dois minutos

| O quê | O que mostra | Como conferir |
|---|---|---|
| [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform) | Estudo de caso de uma plataforma de dados em produção: arquitetura, decisões com seus custos, travas de qualidade de dados e dois incidentes. Sem código. | Só texto e diagramas. |
| [franchisee-support-chatbot](https://github.com/BrunoMaia23/case-studies/tree/main/franchisee-support-chatbot) | Bot de suporte a franqueados validado num canal simulado; nenhuma chamada a modelo de linguagem; nunca usado por usuários reais. | Só texto e diagramas. |
| [perf-lab](https://github.com/BrunoMaia23/perf-lab) | Bancada de medição: rodadas de baseline repetido (A/A) para dimensionar o ruído, adotadas depois que uma auditoria corrigiu os primeiros resultados; bootstrap pareado e teste de permutação na comparação; e um ajuste sem ganho mensurável, relatado como tal. Feito em par com uma IA (Claude Code). | `python -m perflab.compare examples/soak_a examples/soak_b` (dados sintéticos de demonstração) e depois `python -m unittest discover -s tests -t .` |
| [carga-solr-airflow](https://github.com/BrunoMaia23/carga-solr-airflow) | Pipeline de 2025 com Airflow, Solr e Docker: uma DAG semanal trata um CSV com pandas e indexa no Solr. O código entrou em cinco commits, em 14 e 15 de julho de 2025, todos com o meu nome como autor no git; os commits posteriores só mexem no README. | Dois minutos: leia a DAG e `scripts/`. Com mais tempo: rode os comandos de compose do README, dispare a DAG e consulte a coleção. |
| [how-i-work-with-ai](how-i-work-with-ai/README.pt-br.md) | Quem faz o quê quando construo com agentes de código e como a entrega é conferida. | Texto e um diagrama; dois minutos de leitura rápida. |

## Outros repositórios públicos

Versões escritas do zero, com dados inventados, de problemas que resolvi ou ajudei a resolver no trabalho. Nenhum tem código ou dado da empresa, e o README de cada um conta de onde o problema veio. Cada um tem um workflow de testes cuja última execução no GitHub Actions ficou verde (conferido em 05/12/2026).

- [ddex-medallion-pipeline](https://github.com/BrunoMaia23/ddex-medallion-pipeline): XML DDEX em camadas com Spark e Iceberg, conferido célula a célula contra o sistema antigo
- [cdc-kafka-postgres](https://github.com/BrunoMaia23/cdc-kafka-postgres): replicação contínua com Debezium e Kafka; o consumidor grava o offset no banco de destino, na mesma transação dos dados
- [matching-de-obras](https://github.com/BrunoMaia23/matching-de-obras): casamento das obras enviadas por um parceiro com o catálogo, com nota explicável e revisão dos casos duvidosos
- [fila-para-api](https://github.com/BrunoMaia23/fila-para-api): repasse de uma fila do banco para uma API, sem reenvio e com retomada por etapa
- [recalculo-com-replica](https://github.com/BrunoMaia23/recalculo-com-replica): recálculo que espera a réplica bater de verdade antes de somar
- [importador-ficha-tecnica](https://github.com/BrunoMaia23/importador-ficha-tecnica): ficha técnica em Excel para o banco, com contrato JSON e uma transação por ficha
- [arquivo-posicional](https://github.com/BrunoMaia23/arquivo-posicional): arquivo de largura fixa para o banco, com layout declarativo e aplicação por diferença
- [sync-pastas-s3](https://github.com/BrunoMaia23/sync-pastas-s3): sincronização de pastas com o S3, guiada por um YAML por tipo de documento
- [powerbi-pdf-completo](https://github.com/BrunoMaia23/powerbi-pdf-completo): o PDF completo de um relatório do Power BI, por um relatório paginado aberto por URL
- [monitor-urls-quebradas](https://github.com/BrunoMaia23/monitor-urls-quebradas): URLs que quebraram na migração de um site, ordenadas por tráfego, com sugestão de redirect

De estudo: [vendas-supermercado-databricks](https://github.com/BrunoMaia23/vendas-supermercado-databricks), o MVP de engenharia de dados da pós-graduação.

## Mapa de competências

Nível: **P** em produção no trabalho (código privado) · **O** código aberto · **D** projetado e testado sem tráfego real · **N** próximo passo.

| Competência | Nível | Evidência | Como conferir |
|---|---|---|---|
| SQL | P | PostgreSQL, Oracle | código privado; pergunte na entrevista |
| Cargas incrementais e idempotentes em Python | P, O | P: Python, pandas, PostgreSQL na AWS. O: as cargas de arquivo acima | O: [arquivo-posicional](https://github.com/BrunoMaia23/arquivo-posicional), [importador-ficha-tecnica](https://github.com/BrunoMaia23/importador-ficha-tecnica) |
| Orquestração | P, O | P: Prefect, Airflow. O: Airflow (CeleryExecutor) no carga-solr-airflow. | P: código privado; pergunte na entrevista. O: abra o arquivo da DAG e `docker/docker-compose-airflow.yml`. |
| Processamento distribuído e streaming | P, O | P: Spark e Hadoop no emprego atual. O: Spark com Iceberg, Debezium com Kafka | [ddex-medallion-pipeline](https://github.com/BrunoMaia23/ddex-medallion-pipeline), [cdc-kafka-postgres](https://github.com/BrunoMaia23/cdc-kafka-postgres) |
| Checagens de qualidade de dados | P | Great Expectations, checagens de reconciliação | leia [franchise-data-platform](https://github.com/BrunoMaia23/case-studies/tree/main/franchise-data-platform) |
| Observabilidade | P | painéis e alertas de pipelines no Grafana e Prometheus | código privado; pergunte na entrevista |
| Padrões de confiabilidade de backend: outbox transacional, passagem do bot para humano sob lock | D | estudo de caso [franchisee-support-chatbot](https://github.com/BrunoMaia23/case-studies/tree/main/franchisee-support-chatbot) | leia o estudo; o código é privado |
| Estatística para decidir: bootstrap pareado, teste de permutação, ruído A/A | O | [perf-lab](https://github.com/BrunoMaia23/perf-lab) | `perflab.compare` para o bootstrap e o teste de permutação; `docs/03-know-your-noise.md` no repositório para o A/A |
| Testes automatizados e CI | O | perf-lab e os repositórios acima | o comando `unittest` acima; a aba Actions de cada repositório |
| Trabalho com agentes de código | P, O | Claude Code no trabalho (P) e no perf-lab (O), onde um agente independente refez as contas | leia [how-i-work-with-ai](how-i-work-with-ai/README.pt-br.md) |
| Engenharia de aplicações com LLM | N | Nada do que entreguei até hoje chama um modelo. | [ROADMAP.pt-br.md](ROADMAP.pt-br.md) |
| Projeto dbt público, infraestrutura como código | N | Ainda não em código aberto. | [ROADMAP.pt-br.md](ROADMAP.pt-br.md) |

## Como trabalho com IA

Construo em par com uma IA (Claude Code) e com agentes revisores independentes, e hoje é o assistente que escreve a maior parte do código. Eu defino o escopo e o critério de aceite, tomo as decisões e peço evidência antes de aceitar uma conclusão. Senha, login e mensagem para terceiros são sempre comigo; push na main e ação irreversível só com o meu sim. O relato completo, com as falhas registradas, está em [how-i-work-with-ai](how-i-work-with-ai/README.pt-br.md).

## Pode me perguntar sobre

- Cargas idempotentes e reconciliação: como um pipeline conserta os próprios buracos.
- O overclock estatisticamente nulo: medir o ruído antes de acreditar numa diferença.
- Como eu confiro código escrito por um agente.

## Trajetória

- Formação: pós-graduação lato sensu em Ciência de Dados e Analytics, PUC-Rio (2024–2025); bacharelado em Engenharia de Produção, Estácio (2015–2020).
- Certificação: Databricks Fundamentals (2026).
- Antes: analista de BI (2022–2024) e funções de supply chain (2019–2022) numa multinacional de alimentos.
- Inglês: intermediário.

[Para onde estou indo e o que ainda não fiz](ROADMAP.pt-br.md)
