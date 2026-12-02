# Casa de Dados — Catálogo de Fontes e Arquitetura Preliminar

**Status:** Rascunho v0.1 para validação (SUTEC/Casa Civil-DF) · 2026-12-02
**Legenda de confiança:** ✅ confirmado em recon · 🔎 a validar (nome/endpoint/periodicidade/licença) · ⚖️ exige parecer jurídico/DPO

> Nota metodológica: a recon desta versão confirmou a existência de Participa DF/OUV-DF, Painel de Ouvidoria, portal de dados abertos do GDF, Base dos Dados (datalake público no BigQuery, usado só como origem; ver F1) e o novo modelo de preço pay-per-use da API do X. Demais itens vêm de conhecimento do ecossistema e **precisam de verificação de endpoint, licença e periodicidade** na fase de descoberta (Fase 0).

---

## 1. Princípios de desenho (anti-goals explícitos)

1. **Inteligência sobre o serviço público, não sobre pessoas.** A plataforma mede *temas, territórios e órgãos* — nunca perfila cidadãos nem monitora críticos individuais. "Proteger reputação" = detectar e corrigir falhas de serviço cedo, não suprimir crítica.
2. **Opinião política é dado pessoal sensível (LGPD art. 5º, II / art. 11).** Sentimento sobre o governo, ligado a um perfil identificável, pode revelar opinião política ⚖️. Mitigação: agregação na ingestão, pseudonimização, descarte do conteúdo bruto por prazo curto, sem armazenar identificadores de perfis pessoais (somente contas institucionais, imprensa, páginas públicas e influenciadores públicos de interesse noticioso, com lista aprovada).
3. **Soberania e economicidade:** dados em infraestrutura do GDF/nuvem governamental; stack majoritariamente software livre (sem lock-in), contratação por serviços.
4. **Acessibilidade e transparência:** eMAG/WCAG 2.1 AA; metodologia pública dos indicadores; RIPD publicado.

---

## 2. Catálogo de fontes

### 2.1 Internas do GDF (alto valor, maior fricção institucional)

| # | Fonte | Conteúdo / uso | Acesso | Conf. |
|---|---|---|---|---|
| I1 | **OUV-DF / Participa DF** (Ouvidoria, Central 162) | Manifestações: tipo, assunto, órgão, RA, prazo, situação. Núcleo do radar de demandas | Painel público + dados abertos (relatórios com campos como protocolo, classificação, assunto); API/exportação interna via CGDF | ✅ |
| I2 | **SIC / Transparência passiva** (Participa DF) | Pedidos LAI por tema/órgão — antecipa pauta de imprensa e controle | Painel de Transparência Passiva; extração CGDF | ✅/🔎 |
| I3 | Relatórios trimestrais/anuais de ouvidoria dos órgãos (SECOM, SECEC etc.) | Série histórica por órgão (PDF) | Scraping + OCR/parse | ✅ |
| I4 | **Portal da Transparência do DF** (despesas, contratos, convênios, servidores) | Execução orçamentária, gargalos de entrega | Portal/CSV/API 🔎 | 🔎 |
| I5 | **SIGGO / SEEC** (orçamento e finanças) | Execução por programa/ação | Interno (SEEC) | 🔎 |
| I6 | **SEI-GDF** (processos) | Tempo de tramitação, gargalos processuais (metadados apenas) | Interno; só metadados agregados ⚖️ | 🔎 |
| I7 | **Diário Oficial do DF (DODF)** | Atos, nomeações, contratos, licitações, decretos | Scraping/API 🔎 | 🔎 |
| I8 | Central 156/162, Agência Brasília, canais de atendimento (WhatsApp/Telegram oficiais, se houver) | Volume e temas de atendimento; comunicação oficial | Interno/público | 🔎 |
| I9 | **SSP-DF / PMDF / PCDF / CBMDF** | Ocorrências por RA, estatísticas de segurança, chamados 190/193 (agregados) | Estatísticas públicas + convênio de dados ⚖️ | 🔎 |
| I10 | **SES-DF** (regulação, filas de consulta/cirurgia/leitos, UPAs, InfoSaúde) | Gargalos em saúde; dengue/arboviroses | Painéis públicos + convênio | 🔎 |
| I11 | **SEEDF** (matrículas, vagas, evasão, merenda) | Educação | Público + convênio | 🔎 |
| I12 | **DFTrans / Metrô-DF / SEMOB / DER-DF / DETRAN-DF** | Mobilidade, GTFS, bilhetagem agregada, acidentes, vistorias, filas | GTFS/API 🔎 | 🔎 |
| I13 | **CAESB, Neoenergia, NOVACAP, SLU, Defesa Civil/CBMDF, Adasa, IBRAM** | Infraestrutura: falta d'água, energia, iluminação, coleta, buracos, queimadas, alagamentos | Mix público/convênio | 🔎 |
| I14 | **Procon-DF, Sedet/Agência de Fiscalização (DF Legal)** | Reclamações de consumo, fiscalização, comércio irregular | Interno | 🔎 |
| I15 | **SEGETH / Codeplan / Terracap** | Território, regularização, habitação, PDAD | Público/interno | 🔎 |
| I16 | Pesquisas de satisfação, NPS dos serviços do Na Hora/Super Fácil | Experiência do cidadão | Interno | 🔎 |

### 2.2 Dados abertos e geoespaciais — DF

| # | Fonte | Uso | Conf. |
|---|---|---|---|
| D1 | **Portal de Dados Abertos do GDF** (dados.df.gov.br) | Catálogo oficial; checar se há API CKAN | ✅ existência / 🔎 API |
| D2 | **Painel de Ouvidoria** (painel.ouv.df.gov.br) — campos DS_ASSUNTO_ATUAL, DS_UNIDADE_SUPERIOR, DT_ABERTURA etc. | Benchmark e validação do modelo de dados | ✅ |
| D3 | **Codeplan: PDAD / PDAD-C**, estudos socioeconômicos por RA | Contexto socioeconômico para normalizar demandas por território | 🔎 |
| D4 | **Geoportal DF / IDE-DF** (WMS/WFS: RAs, lotes, equipamentos públicos, hidrografia, uso do solo) | Camada geoespacial base; geocodificação por RA/bairro | 🔎 |
| D5 | **TCDF, CLDF** (proposições, sessões, relatórios de auditoria), **TJDFT, MPDFT** (dados públicos) | Riscos de controle externo e pauta legislativa | 🔎 |
| D6 | **Orçamento Aberto/Obras (SODF)** | Obras paradas/atrasadas | 🔎 |

### 2.3 Federais e repositórios abertos

| # | Fonte | Uso | Conf. |
|---|---|---|---|
| F1 | **Base dos Dados** (origem pública; diretórios `br_bd_diretorios_*`). **Decisão:** não consultar o BigQuery em produção; extrair os recortes do DF (download/exportação) e **espelhar no MongoDB do GDF** | Dados padronizados de IBGE, INEP, TSE, CGU, Anatel, INMET, DataSUS etc. para contexto e backfill, sem dependência de nuvem de terceiros | ✅ origem / 🔎 forma de exportação e licença por tabela |
| F2 | **IBGE** (SIDRA, Censo 2022, PNAD Contínua, malhas/geobr) | Demografia, renda, malhas territoriais | ✅ (API pública) |
| F3 | **DataSUS** (SIH, SIM, SINAN, CNES, SI-PNI), **InfoDengue/Fiocruz** | Saúde, arboviroses, capacidade instalada | 🔎 |
| F4 | **INEP** (Censo Escolar, IDEB, ENEM) | Educação | 🔎 |
| F5 | **Portal da Transparência federal (API, chave)**, **Compras.gov.br / PNCP** | Transferências à União para o DF; contratos e licitações (benchmark de preços Lei 14.133) | ✅ API / 🔎 |
| F6 | **Fala.BR / Painéis CGU (Resolveu?, Lei de Acesso)** | Benchmark nacional de ouvidoria | ✅ |
| F7 | **Consumidor.gov.br, Anatel, ANAC, ANTT, ANEEL, ANA** | Reclamações setoriais com recorte DF | 🔎 |
| F8 | **INMET / CPTEC / INPE** (clima, queimadas BDQueimadas) | Gatilhos de crise: chuva, seca, incêndio | 🔎 |
| F9 | **TSE** (eleitorado por zona/seção) | Contexto territorial (uso restrito, sem perfilar) ⚖️ | 🔎 |
| F10 | **CNPJ/Receita (via Base dos Dados), CAGED/RAIS** | Economia local, emprego | 🔎 |
| F11 | **IBGE/OSM/Overture Maps**, **Google Open Buildings** | Geografia complementar | 🔎 |

### 2.4 OSINT — fontes abertas e redes sociais

| # | Fonte | O que coletar | Acesso / risco | Conf. |
|---|---|---|---|---|
| O1 | **Imprensa local e nacional** (Correio Braziliense, Metrópoles, G1-DF, Agência Brasil, Agência Brasília, CNN etc.) via RSS/sitemaps, **GDELT**, Google News | Cobertura sobre órgãos/serviços; picos de menção | Baixo risco; respeitar robots/ToS e direitos autorais (guardar título/trecho/URL) | 🔎 |
| O2 | **Google Trends** (DF), buscas por "falta d'água DF", "fila UPA" etc. | Sinal precoce de problemas | Baixo | 🔎 |
| O3 | **X (Twitter) API** | Menções a órgãos/hashtags/geo | Pago por uso (leitura ≈ US$ 0,005/post conforme preços 2026 consultados — validar na doc oficial); alternativa: fornecedor licenciado | ✅ preço (fontes secundárias) |
| O4 | **Meta (Facebook/Instagram)** — Meta Content Library/CrowdTangle sucessor, páginas públicas do GDF e comentários | Comentários em páginas oficiais do GDF (somos o dono: via Graph API) | Dono da página: viável; terceiros: só programa de pesquisa/fornecedor ⚖️ | 🔎 |
| O5 | **YouTube Data API** | Comentários em canais oficiais; menções | API oficial, cota | 🔎 |
| O6 | **Reddit, Bluesky, Mastodon, Threads** | Conversas públicas sobre DF | APIs/firehose abertos (Bluesky) | 🔎 |
| O7 | **Telegram/WhatsApp (canais e grupos públicos)** | Desinformação e boatos de alto alcance | Só canais públicos de interesse; sem entrada em grupos privados ⚖️ | 🔎 |
| O8 | **Reclame Aqui, Google Maps (avaliações de equipamentos públicos), Apple/Play Store (apps do GDF)** | Reclamações de serviço por unidade | Via fornecedor/API; ToS | 🔎 |
| O9 | **Waze for Cities (CCP)**, **Google Maps/Traffic** | Incidentes viários em tempo real | Programa gratuito para entes públicos 🔎 | 🔎 |
| O10 | **Canais próprios**: comentários/DMs em perfis oficiais, chatbot, app | Fonte *first-party* — a mais segura juridicamente | Base legal clara (art. 7º III e 23) | ✅ conceito |
| O11 | Fact-checkers (Lupa, Aos Fatos, Comprova) | Cruzar boatos | Público | 🔎 |

**Regra de ouro OSINT:** priorizar O10 → O1/O2/O9 (sem dado pessoal) → O3–O8 apenas via APIs oficiais/fornecedores contratados. **Sem scraping de plataformas que violem ToS e sem contas falsas ("sock puppets").**

---

## 3. Modelo analítico (o que a plataforma entrega)

- **Radar de Demandas:** volume, tema (taxonomia hierárquica), órgão, RA, tempo de resposta, reincidência; série temporal e previsão (Prophet/LightGBM).
- **Detecção de problemas emergentes:** anomalia em séries (STL + z-score robusto/CUSUM), *burst detection* em tópicos, correlação entre canais (162 × redes × imprensa × Trends).
- **Sentimento e temas em PT-BR:** classificador fine-tuned (BERTimbau/XLM-R) + topic modeling (BERTopic) + NER de locais/órgãos; avaliação contínua com conjunto rotulado por servidores (alvo F1 ≥ 0,80 por classe) e checagem de viés.
- **Índice de Risco Reputacional (IRR) e Índice de Pressão de Serviço (IPS):** por órgão/RA, composição transparente (volume anômalo × negatividade × alcance × gravidade do tema).
- **Alertas:** gatilhos configuráveis → notificação (e-mail/Teams/app) para a Casa Civil e o titular do órgão, com playbook de resposta.
- **Detecção de desinformação (fase 2):** sinalização de narrativas virais para a SECOM — apenas triagem, nunca remoção.

---

## 4. Arquitetura tecnológica preliminar

### 4.1 Visão em camadas

```
 FONTES ──► INGESTÃO ──► LAKEHOUSE ──► PROCESSAMENTO ──► IA/NLP ──► SERVIÇOS ──► APRESENTAÇÃO
 (interno,    batch+CDC    bruto/prata/   dbt, Spark/     sentimento,  APIs,        dashboards web,
  aberto,     +streaming   ouro, geo,     DuckDB, Flink   tópicos,     alertas,     app mobile (PWA),
  OSINT)      +conectores  vetores        (opcional)      anomalias,   RAG          relatórios, API
                                                          LLM local                 aberta
 ───────────── GOVERNANÇA TRANSVERSAL: catálogo, linhagem, qualidade, LGPD, segurança, auditoria ─────────────
```

> **Atualização:** esta tabela foi **substituída pela arquitetura v0.2** em `2026-12-02-casa-de-dados-arquitetura-mongodb.md` (MongoDB, foco em baixo custo e desempenho). Em caso de divergência, vale a v0.2.

### 4.2 Stack proposto (preferência: software livre, sem licenciamento por assento)

| Camada | Componentes recomendados | Alternativas | Justificativa |
|---|---|---|---|
| **Orquestração** | Apache Airflow ou Dagster | Prefect | Padrão de mercado, comunidade grande |
| **Ingestão batch/API** | Airbyte OSS, scripts Python (httpx), Apache NiFi para fluxos legados | Meltano | Conectores prontos (CKAN, REST, CSV; MongoDB como destino) |
| **Ingestão streaming** | Redpanda/Kafka + Debezium (CDC) | RabbitMQ, NATS | Eventos de OSINT e do OUV-DF quase em tempo real |
| **Coleta web/OSINT** | Coletores próprios + Scrapy/Playwright (somente fontes permitidas), conectores de API oficiais; fornecedor licenciado de *social listening* como contingência | Apify/Firecrawl (prototipagem apenas, dados públicos não pessoais) | Controle de ToS e custo |
| **Armazenamento** | **MongoDB** (camada bronze de documentos JSON — OSINT/social listening, respostas de APIs — e espelho dos dados de referência da Base dos Dados); PostgreSQL + **PostGIS** (silver/gold, camada operacional e geo); MinIO (S3) para arquivos brutos; ClickHouse (séries/OLAP, quando o volume exigir) | FerretDB (compatível com a API do MongoDB, licença Apache 2.0, sobre PostgreSQL); Iceberg/Trino | Soberania on-prem/nuvem governamental; documentos de formato variável encaixam bem no MongoDB |
| *Nota sobre MongoDB* | Licença **SSPL** (não é open source pela OSI): ⚖️ validar com o jurídico e a Lei 14.133 (software livre vs. licença/suporte). Opção de contingência: FerretDB ou Percona. Não usar para cálculos analíticos pesados — silver/gold ficam no PostgreSQL | | |
| **Busca e texto** | OpenSearch (full-text, agregações) + pgvector/Qdrant (embeddings) | Elasticsearch | Busca semântica nas manifestações |
| **Transformação/qualidade** | dbt, Great Expectations/Soda | — | Testes e linhagem versionados |
| **IA/NLP** | Python; Hugging Face (BERTimbau, multilíngues), BERTopic, spaCy-pt; MLflow para ciclo de vida; **LLM open-weight hospedado localmente** (GPU on-prem) para resumo/classificação assistida; RAG sobre base interna | API de LLM comercial apenas para dados públicos não sensíveis | Soberania; dado do cidadão não sai do GDF |
| **Anonimização** | Microsoft Presidio (adaptado PT-BR: CPF, CNPJ, telefone, e-mail, endereços), regras próprias | — | Redação de PII na ingestão |
| **Visualização** | Apache Superset (painéis analíticos) + camada executiva customizada (React/Next.js + MapLibre/deck.gl) | Metabase, Grafana (operacional) | Superset flexível/gratuito; painel executivo precisa de UX dedicada |
| **App mobile** | **PWA** (primeira entrega) → Flutter se houver necessidade nativa (push, biometria) | React Native | Um código, acessível, custo menor |
| **Identidade e acesso** | Keycloak + **gov.br/GDF SSO** (OIDC), RBAC/ABAC por órgão, MFA | — | Segregação por órgão e perfil |
| **Segurança** | Vault (segredos), WAF, Wazuh/SIEM, criptografia em repouso/trânsito, backups imutáveis, trilha de auditoria; alinhado à PNSI/ISO 27001/27701 | — | Dados sensíveis e crise |
| **Governança** | OpenMetadata ou DataHub (catálogo/linhagem), registro de RIPD, política de retenção | — | LGPD e LAI |
| **Observabilidade/DevOps** | Kubernetes (OpenShift/RKE2), GitOps (Argo CD), Prometheus/Grafana/Loki, CI/CD GitLab | — | Operação sustentável |
| **Hospedagem** | Data center GDF / **nuvem soberana governamental** (Serpro, Dataprev, Nuvem de Governo — *a validar*); GPU dedicada; DR em segunda localidade | Nuvem comercial em região Brasil apenas p/ camadas não sensíveis, sob contrato | Soberania + economicidade |

### 4.3 Camadas de dados (medalhão)

- **Bronze:** bruto imutável (JSON/CSV/HTML), retenção curta para OSINT com conteúdo (ex.: 30–90 dias, a definir com o DPO).
- **Prata:** padronizado, deduplicado, geocodificado (RA), PII redigida; chaves pseudonimizadas.
- **Ouro:** *data marts* temáticos (Ouvidoria, Saúde, Mobilidade, Reputação…) e métricas semânticas (IRR, IPS).

### 4.4 Segurança e conformidade (checklist de partida)

- Base legal por fonte (LGPD art. 7º III/IV, art. 23 e 26 para uso compartilhado no setor público); registro das operações (art. 37); **RIPD** (art. 38) antes de iniciar OSINT; encarregado (DPO) envolvido desde a Fase 0.
- Marco Civil: guarda de logs de aplicação conforme art. 15; evitar coleta que contrarie termos de uso; **sem acesso a conteúdo privado**.
- LAI: publicar metodologia e dados agregados quando possível (dados abertos de retorno).
- Comitê de ética e governança de IA (revisão de vieses, explicabilidade, humano-no-circuito para qualquer decisão com efeito sobre pessoas).
- Acessibilidade: eMAG + WCAG 2.1 AA, testes com leitores de tela, modo alto contraste, Libras em conteúdo-chave.

### 4.5 Viabilidade de contratação (Lei 14.133/2021) — hipóteses ⚖️

1. **Núcleo em software livre** + contratação de *serviços de desenvolvimento, sustentação e nuvem* (pregão eletrônico de serviços de TI / ata de registro de preços, ou contratação direta de empresa pública de TI quando cabível — *parecer jurídico necessário*).
2. **Social listening/API** como item separado, com possibilidade de fornecedor substituível (evita lock-in).
3. Estudo Técnico Preliminar (ETP), Termo de Referência, matriz de riscos e plano de contratações anual; considerar **parcerias de cooperação** (Codeplan, UnB, IFB, CGU/CGDF) para ciência de dados sem custo de licença.
4. Aderência ao ecossistema federal: Estratégia Nacional de Governo Digital, PNSI, e reuso de soluções do Portal de Software Público.

---

## 5. Roteiro faseado (proposta)

| Fase | Prazo indicativo | Entrega |
|---|---|---|
| **0 — Descoberta** | 4–6 sem | Validar 🔎 deste catálogo (endpoints, licenças, convênios); RIPD v1; taxonomia de temas; ETP |
| **1 — MVP "Radar 162"** | 3–4 meses | Ingestão OUV-DF + dados abertos + painel executivo web; alertas por anomalia; sem OSINT social |
| **2 — OSINT e social listening** | +2–3 meses | Imprensa, Trends, canais oficiais, YouTube **e social listening licenciado (opção B)**; sentimento PT-BR; mapa por RA |
| **3 — Expansão e app** | +3–4 meses | Saúde/mobilidade/segurança, PWA, API de dados abertos de retorno |
| **4 — Maturidade** | contínuo | Previsão, LLM/RAG interno, desinformação, auditorias de viés |

## 6. Riscos principais

| Risco | Mitigação |
|---|---|
| Percepção de vigilância política | Escopo de agregação, comitê externo, relatório de transparência, lista de fontes pública |
| Dependência/custo de APIs sociais | Priorizar first-party + imprensa; teto orçamentário; fornecedor intercambiável |
| Baixa qualidade/cobertura de dados internos | Fase 0 + acordos de nível de dados (ANS) com órgãos; qualidade como produto |
| Viés/erros de sentimento (ironia, gírias, regionalismos) | Rotulagem local, revisão humana, métricas por segmento |
| Barreira de convênios (SSP, SES) | Patrocínio da Casa Civil; começar por dados já públicos |
| Falta de equipe | Plano de capacitação + cooperação com universidades |

## 7. Decisões

### Decidido pelo Subsecretário
- **OSINT (opção B):** social listening amplo, via **fornecedor licenciado**, a partir da Fase 2. Sem coleta própria por scraping de plataformas.
  - Salvaguardas mantidas (mitigam o risco político e de LGPD da opção B): agregação e pseudonimização na ingestão; sem perfilamento de pessoas físicas; RIPD aprovado **antes** da primeira coleta; lista de fontes e metodologia publicáveis; fornecedor substituível e teto orçamentário.
  - Consequência: o item "social listening licenciado" passa de Fase 3 para **Fase 2**, e o ETP/TR dessa contratação entra na Fase 0.

### Chamadas minhas (propostas; corrija se discordar)
1. **Hospedagem:** núcleo (dados do cidadão, lakehouse, IA) em infraestrutura do GDF ou nuvem governamental; nuvem comercial em região Brasil só para camadas sem dado pessoal. Motivo: soberania e LGPD.
2. **Patrocínio:** Casa Civil/SUTEC patrocina; CGDF como parceira dona dos dados de ouvidoria; SECOM consome alertas de reputação. DPO a ser indicado formalmente na Fase 0.
3. **Contratação:** serviços de TI + licença de social listening em itens separados; parecer jurídico sobre modalidade na Fase 0.

### Ainda em aberto
- Nome do DPO/encarregado e do comitê de governança de IA.
- Orçamento-teto anual para licença de social listening.
