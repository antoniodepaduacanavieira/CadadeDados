# Casa de Dados — Arquitetura v0.2 (MongoDB, baixo custo, alta performance)

**Status:** Rascunho para validação · 2026-12-02 · **Substitui a seção 4.2 do spec** `2026-12-02-casa-de-dados-fontes-e-arquitetura.md` (catálogo de fontes e demais seções continuam valendo).
**Legenda:** 🧪 = hipótese de dimensionamento/desempenho a comprovar com teste de carga na Fase 0 · ⚖️ = parecer jurídico.

## 1. Diretrizes de custo e desempenho

1. **Comece enxuto, escale por gatilho.** Cada componente "pesado" só entra quando uma métrica medida o exigir (seção 7).
2. **Pré-agregar em vez de consultar o bruto.** Painéis leem coleções/tabelas já resumidas; o bruto serve à investigação.
3. **Cada banco no que faz melhor:** MongoDB para documentos e séries; PostgreSQL/PostGIS para relacional e geo; cache para leitura repetida.
4. **CPU antes de GPU.** Modelos de PT-BR destilados e quantizados rodam em CPU; GPU só para ajuste fino e lote.
5. **Sem licença por assento ou por volume** nas camadas centrais; fornecedor externo apenas para social listening.

## 2. Visão geral

```
 FONTES                 INGESTÃO              ARMAZENAMENTO                        SERVIÇO / USO
┌───────────┐        ┌────────────┐      ┌──────────────────────────┐        ┌──────────────────┐
│ OUV-DF/CSV│─batch─►│ Dagster +  │─────►│ MinIO (arquivos brutos)  │        │ API (FastAPI)    │
│ Dados abe.│        │ Python     │      │ MongoDB (bronze+gold doc)│◄──────►│  + cache Valkey  │
│ Base Dados│─extra─►│ (+Redpanda │─────►│ PostgreSQL/PostGIS       │        │ Painel executivo │
│ Imprensa  │        │  na Fase 2)│      │  (silver/gold relac.+geo)│        │ Superset (analít)│
│ Social*   │─API───►│ Redação PII│      └────────────┬─────────────┘        │ PWA / alertas    │
└───────────┘        └────────────┘                   │                      └──────────────────┘
 *via fornecedor                         NLP (ONNX/CPU) ◄── jobs Dagster ──► gold: IPS, anomalias
 ───────────── Transversal: Keycloak/SSO · Vault · catálogo (OpenMetadata) · RIPD · auditoria ─────────────
```

## 3. Papel de cada armazenamento

| Dado | Onde | Por quê |
|---|---|---|
| Arquivos brutos (CSV, PDF, HTML) | **MinIO** (S3 on-prem) | Mais barato por GB; imutável; reprocessável |
| **Bronze de documentos** (JSON de APIs, posts, notícias, respostas do social listening) | **MongoDB** | Esquema variável; escrita rápida; **índice TTL** aplica a retenção da LGPD automaticamente |
| **Espelho da Base dos Dados** (recortes do DF) | **MongoDB** (uma coleção por tabela) | Substitui o BigQuery em produção |
| **Séries temporais** (volume por órgão/RA/hora, sentimento agregado) | **MongoDB time-series collections** | Compressão e consultas por janela otimizadas 🧪 |
| **Gold para painel** (IPS, anomalias, alertas pré-calculados) | MongoDB (`$merge` incremental) **e** espelho em PostgreSQL | MongoDB atende a API/painel executivo; PostgreSQL alimenta o Superset |
| Silver relacional e **geo** (RAs, equipamentos, joins espaciais) | **PostgreSQL + PostGIS** | SQL e geometria maduros; Superset conecta nativamente |
| Busca textual e semântica | **PostgreSQL** (FTS em português + `pgvector`) | Evita cluster OpenSearch (alto consumo de RAM) na Fase 1–2 |
| Cache de leitura | **Valkey** (fork livre do Redis) | Respostas de painel em milissegundos; derruba carga nos bancos |

**Ponto de atenção honesto:** o Superset **não** consulta MongoDB bem. Por isso o gold analítico é espelhado no PostgreSQL, e o painel executivo customizado lê do MongoDB via API. Alternativa mais simples para a Fase 1: **Metabase**, que tem conector nativo ao MongoDB (consultas limitadas) — decidir na Fase 0 com um protótipo.

## 4. Stack recomendado (custo × desempenho)

| Camada | Escolha | Motivo de custo/desempenho | Alternativa |
|---|---|---|---|
| Orquestração | **Dagster** (ou Airflow) | Leve, testável, sem licença | Prefect |
| Ingestão streaming (a partir da Fase 2) | **Redpanda** (API Kafka, binário único) | Menos RAM e operação que Kafka+ZooKeeper | **NATS JetStream** (ainda mais leve) |
| Documentos | **MongoDB Community 8.x**, conjunto de réplicas, compressão **zstd** do WiredTiger | Sem sharding no início; zstd reduz disco ~ 2–3× 🧪 | FerretDB/Percona ⚖️ (licença SSPL) |
| Relacional/geo | **PostgreSQL 16 + PostGIS** + `pgvector` | Um motor para SQL, geo, FTS e vetores | — |
| Objetos | **MinIO** | S3 compatível, disco comum | Ceph (maior operação) |
| Cache | **Valkey** | Latência de sub-milissegundo | Redis OSS |
| API | **FastAPI** + Uvicorn (assíncrono) | Alta vazão com poucos recursos | — |
| NLP | **ONNX Runtime int8 em CPU**: BERTimbau/XLM-R destilado (sentimento, NER), BERTopic; **LLM open-weight 7–8B quantizado** em **1 GPU** compartilhada, só para resumo/lote | Evita frota de GPUs; custo previsível | Locação de GPU sob demanda para ajuste fino |
| Anonimização | Presidio adaptado + regras PT-BR (tarefa 2 do plano) | Roda no pipeline, custo nulo | — |
| Visualização | **Superset** (analítico) + painel executivo React com **MapLibre** | Sem licença; mapas sem custo de API | Metabase |
| Identidade | **Keycloak** + gov.br/GDF SSO | Sem licença | — |
| Observabilidade | Prometheus + Grafana + Loki | Padrão aberto | — |
| Execução | **Fase 1: VMs com Docker Compose/Swarm ou k3s**; Kubernetes completo só quando houver >1 equipe | Menos sobrecarga operacional | OpenShift/RKE2 |

## 5. Desenho de desempenho do MongoDB

- **Esquema orientado à consulta:** um documento por manifestação com `orgao`, `ra`, `aberta_em`, `assunto`, `tema`, `ips_dia` embutidos; evita `$lookup` no caminho quente.
- **Índices:** composto `{orgao:1, ra:1, aberta_em:-1}`; **parcial** em `situacao` aberta; **TTL** em `coletado_em` na bronze de OSINT (retenção 30–90 dias, a definir com o DPO).
- **Pré-agregação incremental:** job horário com `$merge` em `gold_demanda_horaria` e `gold_alertas`; painéis nunca varrem a bronze.
- **Time-series collections** para volume/sentimento (`timeField`, `metaField: {orgao, ra}`, granularidade horária).
- **Escrita:** inserção em lote (`bulkWrite`, `ordered:false`); *write concern* `majority` só nas coleções de alerta; `w:1` na bronze de alto volume 🧪.
- **Topologia inicial:** 3 membros (primário, secundário, secundário oculto para jobs analíticos/backup) em NVMe; **sem sharding** — só se a coleção quente passar de ~1 TB ou a escrita saturar 🧪.
- **Leitura de jobs pesados** no secundário oculto (`readPreference: secondary`), preservando a latência do painel.
- **Backup:** `mongodump`/snapshots para MinIO com versão imutável; teste de restauração trimestral.

## 6. Dimensionamento inicial 🧪 (a comprovar na Fase 0)

| Nó | Função | Referência |
|---|---|---|
| 3 × dados | MongoDB (réplica) | 8 vCPU, 32 GB RAM, NVMe ~1–2 TB cada |
| 1 × relacional | PostgreSQL/PostGIS + Superset metadados | 8 vCPU, 32 GB, NVMe 1 TB |
| 2 × aplicação | Dagster, API, Valkey, Keycloak, MinIO | 8 vCPU, 32 GB |
| 1 × GPU (Fase 2+) | LLM quantizado/ajuste fino | 1 GPU de 24 GB, compartilhada |

**Metas de desempenho (SLOs de partida) 🧪:** painel executivo p95 < 1 s (sobre dados pré-agregados, com cache); alerta emitido em < 5 min após o dado chegar; ingestão ≥ 2.000 documentos/s na bronze; classificação de sentimento ≥ 100 textos/s em CPU.

**Estimativa de custo (modelo, sem preços):** capex/aluguel de ~7 servidores médios + 1 GPU; **zero licenças** nas camadas centrais; variável principal = licença do social listening e energia/hospedagem. Comparativo-base a levantar na Fase 0: mesma carga em nuvem governamental vs. data center do GDF.

## 7. Gatilhos de crescimento (só se medir, só então adicionar)

| Se… | Então adicionar |
|---|---|
| Consultas analíticas ad hoc em séries > centenas de milhões de linhas deixarem o PostgreSQL lento | **ClickHouse** (colunar; muito rápido e barato por consulta) |
| Busca textual/semântica ultrapassar o PostgreSQL (milhões de documentos, relevância fina) | OpenSearch ou Qdrant |
| Escrita bronze saturar o primário MongoDB | Sharding por `{orgao, coletado_em}` |
| Mais de um fluxo contínuo de alto volume | Promover Redpanda a cluster de 3 nós |
| Várias equipes e ambientes | Migrar de Compose/k3s para Kubernetes completo |

## 8. Segurança e conformidade (resumo)

TLS e criptografia em repouso (MongoDB, PostgreSQL, MinIO); autenticação por Keycloak; RBAC por órgão (coleções/visões filtradas); segredos no Vault; auditoria ativada nos bancos; **redação de PII antes de qualquer gravação silver/gold** e pseudonimização com chave em cofre; retenção por TTL. Sem envio de dados do GDF a nuvem de terceiros; BigQuery só como origem de leitura de dados públicos (Fase 0).

## 9. Impactos no plano da Fase 0+1

- Sem mudança de código no plano atual: a Fase 1 usa CSV → PostgreSQL.
- **Adicionar à Fase 0:** teste de carga (MongoDB e PostgreSQL) para validar os SLOs 🧪; protótipo Metabase vs. Superset; parecer sobre licença SSPL ⚖️; extração piloto da Base dos Dados para o MongoDB.
- **Fase 2:** entra o MongoDB como bronze de documentos, Redpanda/NATS, Valkey e o NLP em ONNX/CPU (plano próprio).
