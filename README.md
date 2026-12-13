<img width="1600" style="height:auto; border-radius: 12px;" alt="banner" src="image/banner.png" />

# 📊 Anatomia dos Repositórios Populares do GitHub

> Pipeline de dados em Python que coleta os **1.000 repositórios mais estrelados do GitHub** via API GraphQL, persiste em PostgreSQL e responde a 8 questões de pesquisa sobre maturidade, contribuição externa, releases, atualização, linguagens e qualidade de issues.

**Curso:** Engenharia de Software
**Disciplina:** Laboratório de Experimentação de Software
**Professor:** Danilo Maia
**Turno / Período:** Noite — 6º período
**Laboratório:** Lab01 — Características de Repositórios Populares + Setup do Kanban
**Grupo:** Arthur Luiz Alves Soares · Guilherme de Almeida Rocha Vieira · Marcos Alberto Ferreira Pinto

![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![GraphQL](https://img.shields.io/badge/GitHub-GraphQL_API-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Fila_de_jobs-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Dashboard-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Análise-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/Licença-MIT-green?style=for-the-badge)

---

## Sumário

- [Visão geral](#-visão-geral)
- [Questões de pesquisa](#-questões-de-pesquisa)
- [Principais resultados](#-principais-resultados)
- [Arquitetura](#️-arquitetura)
- [Decisões técnicas](#-decisões-técnicas)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Como executar](#-como-executar)
- [Visualizações e dashboard](#-visualizações-e-dashboard)
- [Processo: Sprints e Kanban](#-processo-sprints-e-kanban)
- [Documentação](#-documentação)
- [Equipe](#-equipe)
- [Referências](#-referências)

---

## 🎯 Visão geral

O laboratório investiga **o que caracteriza um repositório popular no GitHub**. A popularidade é operacionalizada pelo número de estrelas, e a amostra é formada pelos **1.000 repositórios com mais estrelas** na plataforma (coleta de agosto de 2026).

O projeto entrega:

1. **Coleta** resiliente via GraphQL, com fila de rate limit, retomada de coleta e redução automática do tamanho de página.
2. **Persistência** em Postgres compartilhado (Supabase), com estado de paginação salvo para retomar de onde parou.
3. **Análise estatística** por questão de pesquisa: descritiva, ausentes, outliers e confronto com a hipótese informal.
4. **Validação cruzada** de amostras contra a API REST do GitHub.
5. **Visualizações** em HTML interativo (Plotly) e um **dashboard** único com todas as RQs.
6. **Setup do Kanban** (GitHub Projects v2) com snapshots exportados ao fim de cada sprint.

---

## 🔬 Questões de Pesquisa

| # | Pergunta | Métrica |
|---|----------|---------|
| RQ01 | Sistemas populares são maduros/antigos? | Idade do repositório (data de criação até a coleta) |
| RQ02 | Sistemas populares recebem muita contribuição externa? | Total de pull requests aceitas (*merged*) |
| RQ03 | Sistemas populares lançam releases com frequência? | Total de releases |
| RQ04 | Sistemas populares são atualizados com frequência? | Dias desde o último push |
| RQ05 | Sistemas populares são escritos nas linguagens mais populares? | Linguagem primária, comparada ao TIOBE Index |
| RQ06 | Sistemas populares possuem alto percentual de issues fechadas? | Issues fechadas ÷ total de issues |
| RQ07 | Linguagens populares recebem mais contribuição, releases e atualizações? | RQ02, RQ03 e RQ04 segmentados por linguagem |
| RQ08 ⭐ | Estrelas refletem engajamento real (forks) ou popularidade passiva? | `fork_count / stargazer_count` *(bônus, proposta do grupo)* |

A referência para "linguagens mais populares" é o **TIOBE Index de agosto de 2026**, mantida em todo o laboratório. O modelo **Goal-Question-Metric** que amarra objetivo, questões e métricas está em [`docs/relatorio.md`](docs/relatorio.md#21-estrutura-gqm).

---

## 📈 Principais resultados

Sobre os 1.000 repositórios coletados:

| RQ | Métrica | Resultado | Hipótese |
|----|---------|-----------|:--------:|
| RQ01 | Mediana de idade | **7,70 anos** (cauda < 1,5 ano: 2,1%) | ✅ |
| RQ02 | Mediana de PRs aceitas | **768** (média 4.212, 123 outliers altos) | ✅ |
| RQ03 | Mediana de releases | **39,5** (28% sem releases formais) | ✅ |
| RQ04 | Mediana de dias desde o último push | **3,11 dias** | ⚠️ parcial |
| RQ05 | Linguagem líder | **Python (22,9%)**; TypeScript em 2º (17,4%), fora do top 20 do TIOBE | ✅ |
| RQ06 | Mediana de issues fechadas | **0,8763** | ✅ |
| RQ07 | Spearman (popularidade da linguagem × métrica) | ρ = 0,52 (PRs) · 0,39 (releases) · 0,39 (atualização), **sem significância** (n = 10) | ✅ |
| RQ08 | Mediana `fork_star_ratio` | **0,1144**; grupo suspeito de star-farming: 0,1190 | ❌ |

**Em uma frase:** repositórios populares são maduros, ativos e bem mantidos; contribuição externa, releases e atualização caminham juntas (ρ = 0,61), mas o **tipo de projeto pesa mais do que a linguagem**. A razão forks/estrelas, sozinha, não distingue star-farming.

Análises completas, tabelas e gráficos em [`docs/relatorio.md`](docs/relatorio.md) (seção 4).

---

## 🏗️ Arquitetura

```
GitHub GraphQL API
        │
        ▼
   [Coleta]  ←── client HTTP próprio (urllib) com fila de rate limit
        │         e redução automática do tamanho de página
        │
        │    ┌──────────────────────────────────────────┐
        │    │ RabbitMQ (opcional): producer → consumer │
        │    │ cada job = 1 página; o consumer persiste │
        │    │ e enfileira o próximo job                │
        │    └──────────────────────────────────────────┘
        ▼
   [Banco]   ←── PostgreSQL compartilhado (Supabase)
        │         tabelas: repositories, collection_state
        │
        ├──▶ [Análise]    ←── Python + pandas
        │         │              um módulo por grupo de RQs
        │         ▼
        │    docs/analises/*.md   +   docs/visualizacoes/*.html|png
        │
        └──▶ [Dashboard]  ←── Plotly → dashboard.html (abas, KPIs e tabela pesquisável)
```

---

## 🧠 Decisões técnicas

<details>
<summary><b>Por que Postgres/Supabase e não só CSV ou SQLite?</b></summary>

1. **Coleta incremental:** se o script falhar no meio dos 1.000 repositórios, retoma do último cursor salvo sem reprocessar.
2. **Análise com SQL:** as agregações por linguagem (RQ07) são mais expressivas com `GROUP BY`.
3. **Dados compartilhados:** o projeto começou com SQLite local, mas cada integrante tinha o próprio `repos.db`. Com um Postgres único, todo o time lê e escreve no mesmo banco, sem sincronizar arquivos.

O CSV (`app/data/repos.csv`) continua sendo gerado como exportação para o entregável da S02.
</details>

<details>
<summary><b>Por que o pooler do Supabase e não a conexão direta?</b></summary>

O host de conexão direta (`db.<ref>.supabase.co`) só resolve IPv6, o que falha em redes sem suporte (comum em redes domésticas e 4G). Use o host do **Connection Pooling** (`aws-0-<region>.pooler.supabase.com`, modo *Transaction*, porta `6543`). Veja `app/.env.example`.
</details>

<details>
<summary><b>Por que <code>urllib</code> e não <code>requests</code>?</b></summary>

O enunciado proíbe bibliotecas de terceiros que consultem a API do GitHub. O `urllib.request` é nativo e cobre o necessário, sem ambiguidade na regra. O `psycopg2` é de terceiros, mas fala com o banco, não com a API do GitHub.
</details>

<details>
<summary><b>Rate limit</b></summary>

A API GraphQL limita a 5.000 pontos/hora. Cada resposta traz `rateLimit.remaining` e `rateLimit.resetAt`. O client monitora esse saldo e dorme até o reset quando ele cai abaixo do threshold. O **rate limit secundário** (HTTP 403 com `Retry-After`) é tratado como erro retentável: o client espera o tempo indicado e tenta de novo.
</details>

<details>
<summary><b>Por que lotes de 25 e não 100 repositórios por requisição?</b></summary>

Em testes de 2026-08-08, a `REPOSITORY_SEARCH_QUERY` passou a responder **HTTP 502** de forma consistente a partir de `perPage=40`. A hipótese é o custo de computar `totalCount` de PRs, releases e issues para muitos repositórios na mesma resposta. Por isso `DEFAULT_BATCH_SIZE = 25`.

**Atualização (2026-08-11):** o limiar não é um teto confiável. Um lote de 25 também retornou 502 numa página específica, porque o custo depende de *quais* repositórios caem na página. Agora `collect_total` (em `collector.py`) **reduz o `perPage` pela metade** (piso `MIN_BATCH_SIZE=5`) quando uma página falha após esgotar as tentativas, e repete a mesma página com o lote menor. O cursor só avança em páginas bem-sucedidas, então nenhum progresso é perdido.
</details>

<details>
<summary><b>Por que RabbitMQ?</b></summary>

Em vez de um script sequencial com `time.sleep`, a coleta pode rodar como **fila de jobs**: o producer publica o job inicial, cada consumer processa uma página, persiste os dados e enfileira o próximo. Isso desacopla paginação de persistência e torna a coleta retomável após falhas ou rate limits.
</details>

---

## 📁 Estrutura do repositório

```
.
├── app/
│   ├── src/              # coleta: client GraphQL/REST, collector, storage, fila RabbitMQ, validações
│   │   └── queue/        # publisher, consumer, dispatcher e handlers de paginação
│   ├── analysis/         # análises (analyze_*) e relatórios HTML (report_*) por RQ
│   ├── kanban/           # exportador de snapshots do GitHub Projects v2
│   │   └── snapshots/    # CSVs de cada sprint
│   ├── data/repos.csv    # export dos 1.000 repositórios
│   └── tests/            # suíte pytest
├── docker/rabbitmq/      # Dockerfile do RabbitMQ
├── docker-compose.yml
├── docs/
│   ├── relatorio.md      # relatório final (GQM, metodologia, resultados, conclusão)
│   ├── metodologia.md    # decisões metodológicas
│   ├── analises/         # análise estatística por RQ
│   ├── validacoes/       # validação cruzada GraphQL × REST
│   ├── visualizacoes/    # relatórios HTML, dashboard e imagens
│   ├── dados/            # matrizes de correlação (CSV)
│   └── enunciado/        # enunciado do laboratório
└── image/                # banner do README
```

---

## 🚀 Como executar

> Todos os comandos rodam a partir de `app/`.

### 1. Configuração (uma vez por pessoa)

```bash
cd app
cp .env.example .env
```

Preencha o `.env`:

| Variável | Descrição |
|----------|-----------|
| `GITHUB_TOKEN` | Token com escopo `public_repo` |
| `SUPABASE_HOST` / `PORT` / `DB_NAME` / `USER` / `PASSWORD` | Credenciais do projeto Supabase do grupo (host do **pooler**, porta `6543`) |
| `RABBITMQ_HOST` / `PORT` / `USER` / `PASS` | Apenas se usar a coleta via fila (padrão: `localhost:5672`, `guest`) |

### 2. Dependências

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
```

### 3. Testes

```bash
pytest
```

Os testes que tocam o banco usam tabelas isoladas (`test_repositories` e `test_collection_state`) e são **pulados** se o `.env` não tiver as variáveis do Supabase.

### 4. Coleta

```bash
python -m src.collector                              # 1 lote de 25 repositórios
python -m src.collector --per-page 25 --total 100    # S01: 100 repositórios
python -m src.collector --per-page 25 --total 1000   # S02: 1.000 repositórios
```

A coleta é **retomável**: o cursor fica em `collection_state`, então qualquer integrante continua de onde a última execução parou. Com `--total`, o coletor valida no fim `total_rows == meta` e `distinct_ids == meta`.

**Alternativa com fila (RabbitMQ):**

```bash
docker compose up -d rabbitmq        # painel em http://localhost:15672
python -m src.produce --total 1000   # publica o job inicial
python -m src.consume                # processa páginas até concluir
```

### 5. Validação cruzada com a API REST

```bash
python -m src.validate_rq01_rq02 --sample-size 8   # → docs/validacoes/validacao-rq01-rq02.md
python -m src.validate_rq03_rq04 --sample-size 8
python -m src.validate_rq05_rq06 --sample-size 8
python -m src.validate_rq08      --sample-size 8
```

### 6. Export para CSV

```bash
python -m src.export                 # → data/repos.csv
```

### 7. Análises e relatórios

Rode sempre como módulo (`python -m ...`) a partir de `app/`. Rodar `python analysis/analyze_rq07.py` direto falha com `ModuleNotFoundError: No module named 'src'`.

| Comando | Saída |
|---------|-------|
| `python -m analysis.analyze_rq01_rq02` | `docs/analises/analise-exploratoria-rq01-rq02.md` |
| `python -m analysis.analyze_rq03_rq04` | `docs/analises/analise-rq03-rq04.md` |
| `python -m analysis.analyze_rq05_rq06` | `docs/analises/analise-exploratoria-rq05-rq06.md` |
| `python -m analysis.analyze_rq07` | `docs/analises/analise-rq07.md` |
| `python -m analysis.analyze_rq08` | `docs/analises/analise-rq08.md` |
| `python -m analysis.report_rq01_rq02` | `docs/visualizacoes/report-rq01-rq02.html` |
| `python -m analysis.report_rq03_rq04` | `docs/visualizacoes/report-rq03-rq04.html` |
| `python -m analysis.report_rq05_rq06_rq07` | `docs/visualizacoes/report-rq05-rq06-rq07.html` |
| `python -m analysis.report_rq08` | `docs/visualizacoes/report-rq08.html` |
| `python -m analysis.report_correlation` | Matriz de correlação (Spearman e Pearson): Markdown, HTML e CSV |
| `python -m analysis.report_dashboard` | `docs/visualizacoes/dashboard.html` |

### 8. Snapshot do Kanban

```bash
python -m kanban.snapshot                                   # → kanban/snapshots/kanban-snapshot-YYYY-MM-DD.csv
python -m kanban.snapshot --org Laboratorio-Medicao --project 1
```

Requer `GITHUB_TOKEN` com acesso à organização `Laboratorio-Medicao`. Tokens *fine-grained* com prazo maior que 366 dias são bloqueados pela organização: gere um token com prazo menor ou use um token clássico.

---

## 📊 Visualizações e dashboard

Os relatórios são HTML interativo (Plotly) em [`docs/visualizacoes/`](docs/visualizacoes/). O `dashboard.html` reúne KPIs, gráficos de todas as RQs e uma tabela pesquisável dos 1.000 repositórios, organizados em abas.

| RQ01 e RQ02 | RQ03 e RQ04 |
|:--:|:--:|
| ![RQ01 e RQ02](docs/visualizacoes/img-rq01-rq02.png) | ![RQ03 e RQ04](docs/visualizacoes/img-rq03-rq04.png) |

| RQ05, RQ06 e RQ07 | RQ08 |
|:--:|:--:|
| ![RQ05, RQ06 e RQ07](docs/visualizacoes/img-rq05-rq06-rq07.png) | ![RQ08](docs/visualizacoes/img-rq08.png) |

**Matriz de correlação global (Spearman, N ≈ 1.000):**

![Correlação](docs/visualizacoes/img-correlacao.png)

---

## 🗂️ Processo: Sprints e Kanban

| Sprint | Entrega | Pontos |
|--------|---------|:------:|
| **S01** | Query GraphQL + coleta de 100 repositórios + GitHub Projects configurado | 4 |
| **S02** | Paginação para 1.000 repositórios + CSV + hipóteses informais + snapshot Kanban | 4 |
| **S03** | Análise estatística + visualizações + dashboard interativo | 4 |
| **Relatório** | Documento final com resultados, discussão e configuração do processo | 3 |

O grupo usa um **GitHub Projects v2** com cinco colunas:

| Coluna | Descrição |
|--------|-----------|
| **Backlog** | Tarefas identificadas, ainda não priorizadas |
| **To Do** | Tarefas priorizadas para a sprint atual |
| **Doing** | Tarefas em andamento, sujeitas ao limite de WIP |
| **Review** | Tarefas concluídas aguardando revisão do grupo |
| **Done** | Tarefas concluídas e validadas |

**Limite de WIP: 6 itens em *Doing*.** O grupo tem 3 integrantes, então são 2 por pessoa. Isso permite iniciar uma segunda tarefa quando a primeira está bloqueada aguardando revisão, sem sobrecarregar ninguém e mantendo visibilidade do trabalho em andamento.

![Kanban ao final da S03](docs/visualizacoes/kanban-board-s03.png)

O board será mantido e usado como objeto de estudo nos Labs 04 e 05. Os snapshots em `app/kanban/snapshots/` formam a série histórica para esses laboratórios.

---

## 📚 Documentação

| Documento | Conteúdo |
|-----------|----------|
| [`docs/relatorio.md`](docs/relatorio.md) | Relatório final: GQM, hipóteses, metodologia, resultados, conclusão |
| [`docs/metodologia.md`](docs/metodologia.md) | Decisões metodológicas (filtros, operacionalização das métricas) |
| [`docs/analises/`](docs/analises/) | Análise estatística de cada RQ |
| [`docs/validacoes/`](docs/validacoes/) | Validação cruzada GraphQL × REST |
| [`docs/enunciado/`](docs/enunciado/) | Enunciado original do laboratório |

**Links:**
- [Repositório da organização](https://github.com/Laboratorio-Medicao/Lab01)
- [GitHub Projects (Kanban)](https://github.com/orgs/Laboratorio-Medicao/projects/1)

---

## 👥 Equipe

| Integrante | RQs | Responsabilidade principal |
|------------|-----|----------------------------|
| Marcos Alberto Ferreira Pinto | RQ01, RQ02, RQ08 | Client GraphQL + análise de idade e PRs |
| Arthur Luiz Alves Soares | RQ03, RQ04 | Paginação + análise de releases e atualização |
| Guilherme de Almeida Rocha Vieira | RQ05, RQ06, RQ07 | Linguagens + issues + bônus + export Kanban |

---

## 📖 Referências

BASILI, V. R.; CALDIERA, G.; ROMBACH, H. D. **The Goal Question Metric Approach**. Encyclopedia of Software Engineering, 1994.

GITHUB. **GitHub GraphQL API Documentation**. Disponível em: https://docs.github.com/en/graphql.

GITHUB. **Rate limits for the GraphQL API**. Disponível em: https://docs.github.com/en/graphql/overview/rate-limits-and-node-limits-for-the-graphql-api.

TIOBE. **TIOBE Index**, agosto de 2026. Disponível em: https://www.tiobe.com/tiobe-index/.

---

---

<div align="center">
  <img width="70%" alt="pucminas" src="image/banner-institucional.svg"/>
</div>
<p align="center">Fonte do banner: <a href="https://github.com/joaopauloaramuni">João Paulo Carneiro Aramuni</a></p>

---
