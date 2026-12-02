# Casa de Dados — Fase 0 + Fase 1 (MVP "Radar 162") Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Entregar o pipeline mínimo que ingere manifestações do OUV-DF e dados abertos do DF, protege dados pessoais, detecta anomalias, calcula o Índice de Pressão de Serviço (IPS) por órgão/RA e emite alertas, alimentando um painel executivo.

**Architecture:** Pacote Python `casadedados` com funções puras e testáveis (privacidade, normalização, anomalias, indicadores, alertas), orquestradas por Dagster e gravando em PostgreSQL 16 + PostGIS (camadas `bronze`/`silver`/`gold`). O painel é Apache Superset sobre views `gold`. Sem OSINT social nesta fase.

**Tech Stack:** Python 3.12, pandas, SQLAlchemy 2 + psycopg 3, Dagster, pytest, ruff, PostgreSQL 16/PostGIS, Docker Compose, Apache Superset.

**Spec:** `docs/superpowers/specs/2026-12-02-casa-de-dados-fontes-e-arquitetura.md` (seções 2, 3, 4 e 5 — Fases 0 e 1).

## Global Constraints

- Python 3.12; PostgreSQL 16 com PostGIS; todo SQL versionado em `sql/`.
- **Nenhum texto livre chega à camada `silver` sem passar por `redact_pii`.** Nenhum dado pessoal em logs.
- Escopo agregado: sem perfilamento de pessoas físicas; chaves pseudonimizadas (HMAC-SHA256 com segredo em variável de ambiente `CDD_PSEUDO_KEY`).
- MongoDB (spec §4.2) entra para o bronze de documentos JSON e o espelho da Base dos Dados; **na Fase 1 a fonte é tabular (CSV), então o bronze permanece no schema `bronze` do PostgreSQL**. Sem consultas ao BigQuery em nenhuma tarefa.
- Idioma de domínio e mensagens: pt-BR. Datas no fuso `America/Sao_Paulo`.
- Painéis conforme eMAG/WCAG 2.1 AA (contraste, rótulos, tabela alternativa aos gráficos).
- Todo endpoint/formato de fonte marcado 🔎 no spec é tratado como **hipótese**: configurável em `config/sources.yaml`, nunca fixo no código.

## Review Focus

1. **CSV real do OUV-DF** vem em `latin-1`, separador `;`, datas `dd/mm/aaaa` e campos vazios — o loader não pode quebrar nem trocar o dia pelo mês.
2. **Texto livre com CPF/CNPJ/telefone** em formatos variados (com e sem pontuação) — redigir; número de protocolo de 11 dígitos que **não** é CPF válido não pode ser redigido.
3. **Recarga do mesmo arquivo** (reprocessamento) — não duplica protocolos (idempotência por `protocolo`).
4. **Série curta ou constante** (menos pontos que a janela; MAD = 0) — sem divisão por zero e sem falso alerta.
5. **Nomes de RA** com acento/caixa/abreviação divergentes ("Ceilândia", "CEILANDIA", "Ceilandia - Sol Nascente") — mapeamento estável ou `NULL` explícito, nunca RA errada.

---

## File Structure

| Caminho | Responsabilidade |
|---|---|
| `pyproject.toml`, `Makefile`, `.github/workflows/ci.yml` | Ferramentas, lint, testes |
| `docker-compose.yml` | PostGIS + Superset locais |
| `config/sources.yaml` | Catálogo legível por máquina (do spec §2) |
| `config/indicators.yaml` | Pesos do IPS e limiares de alerta |
| `src/casadedados/privacy/redact.py` | `redact_pii`, `pseudonymize` |
| `src/casadedados/sources/probe.py` | Sondagem de endpoints (Fase 0) |
| `src/casadedados/sources/ouvidoria.py` | Leitura/normalização do CSV OUV-DF |
| `src/casadedados/sources/ckan.py` | Conector do portal de dados abertos |
| `src/casadedados/geo/ra.py` | Mapeamento texto → RA |
| `src/casadedados/analytics/anomaly.py` | Detecção robusta de anomalias |
| `src/casadedados/analytics/ips.py` | Índice de Pressão de Serviço |
| `src/casadedados/alerts/rules.py` | Regras e geração de alertas |
| `src/casadedados/storage/repo.py` | Upsert idempotente no Postgres |
| `src/casadedados/pipeline/defs.py` | Assets/jobs Dagster |
| `sql/` | DDL e views `gold` |
| `docs/fase0/` | RIPD v1, taxonomia, relatório de validação das fontes |
| `tests/` | Espelha `src/`; fixtures em `tests/fixtures/` |

---

### Task 1: Scaffold, CI e stack local

**Files:**
- Create: `pyproject.toml`, `Makefile`, `.github/workflows/ci.yml`, `docker-compose.yml`, `src/casadedados/__init__.py`, `tests/test_smoke.py`

**Interfaces:**
- Produces: `casadedados.__version__: str`; alvos `make lint`, `make test`, `make up`.

- [ ] **Step 1: Teste** — `tests/test_smoke.py::test_version` afirma `casadedados.__version__ == "0.1.0"`.
- [ ] **Step 2:** Rode `pytest tests/test_smoke.py -v`. Esperado: FAIL (módulo inexistente).
- [ ] **Step 3:** Criar pacote (layout `src/`), `pyproject.toml` com dependências do Tech Stack, `ruff` configurado, `docker-compose.yml` com serviços `db` (imagem `postgis/postgis:16-3.4`) e `superset`; CI executa `make lint test`.
- [ ] **Step 4:** Rode `make lint test`. Esperado: PASS.
- [ ] **Step 5:** Commit `chore: scaffold do projeto Casa de Dados`.

### Task 2: Privacidade — redação de PII e pseudonimização

**Files:**
- Create: `src/casadedados/privacy/redact.py`, `tests/privacy/test_redact.py`

**Interfaces:**
- Produces: `redact_pii(text: str | None) -> str` (None → `""`); `pseudonymize(value: str, key: bytes) -> str` (hex HMAC-SHA256, determinístico).

- [ ] **Step 1: Testes** em `test_redact.py`:
  - `redact_pii("Meu CPF 123.456.789-09")` == `"Meu CPF [CPF]"`; `"12345678909"` → `"[CPF]"`.
  - CPF inválido `"12345678900"` permanece intacto (protege protocolos).
  - `redact_pii("CNPJ 11.222.333/0001-81")` == `"CNPJ [CNPJ]"`.
  - `redact_pii("ligue (61) 99999-8888")` == `"ligue [TELEFONE]"`; `redact_pii("a.b@dominio.gov.br")` == `"[EMAIL]"`.
  - `redact_pii(None) == ""`.
  - `pseudonymize("x", b"k1") == pseudonymize("x", b"k1") != pseudonymize("x", b"k2")`.
- [ ] **Step 2:** `pytest tests/privacy -v` → FAIL.
- [ ] **Step 3:** Implementar com regex + validação de dígitos verificadores de CPF e CNPJ (só redige se válidos).
- [ ] **Step 4:** `pytest tests/privacy -v` → PASS.
- [ ] **Step 5:** Commit `feat(privacy): redação de PII e pseudonimização`.

### Task 3: Catálogo de fontes e sondagem (Fase 0)

**Files:**
- Create: `config/sources.yaml`, `src/casadedados/sources/probe.py`, `tests/sources/test_probe.py`, `docs/fase0/validacao-fontes.md` (gerado)

**Interfaces:**
- Produces: `@dataclass ProbeResult(source_id: str, ok: bool, status: int | None, content_type: str | None, error: str | None)`; `probe_source(entry: dict, client: httpx.Client) -> ProbeResult`; CLI `python -m casadedados.sources.probe --out docs/fase0/validacao-fontes.md`.

- [ ] **Step 1: Testes** com `httpx.MockTransport`: 200 → `ok=True`; 404 → `ok=False, status=404`; exceção de rede → `ok=False, error` preenchido (nunca propaga).
- [ ] **Step 2:** Rodar → FAIL.
- [ ] **Step 3:** Transcrever as fontes ✅/🔎 do spec §2 (id, nome, grupo, `url`, `confianca`, `base_legal`) em `sources.yaml`; implementar `probe_source` com timeout de 10 s e `User-Agent` genérico (sem dados do usuário).
- [ ] **Step 4:** Rodar → PASS. Executar a CLI e commitar o relatório gerado (valida os itens 🔎).
- [ ] **Step 5:** Commit `feat(fase0): catálogo legível por máquina e sondagem de fontes`.

### Task 4: Normalização do CSV do OUV-DF

**Files:**
- Create: `src/casadedados/sources/ouvidoria.py`, `tests/sources/test_ouvidoria.py`, `tests/fixtures/ouvidoria_amostra.csv`

**Interfaces:**
- Consumes: `redact_pii`, `pseudonymize` (Task 2).
- Produces: `load_ouvidoria_csv(path: Path, *, encoding: str = "latin-1", sep: str = ";") -> pd.DataFrame` com colunas `protocolo:str, aberta_em:date, assunto:str, orgao:str, tipo:str, situacao:str, relato:str (redigido), ra_texto:str | None`.

- [ ] **Step 1: Testes** (fixture com 5 linhas incluindo acento, campo vazio e CPF no relato): `aberta_em` de `"03/02/2025"` == `date(2025, 2, 3)`; relato sem CPF; `assunto` vazio vira `"NÃO INFORMADO"`; protocolos duplicados no arquivo são removidos mantendo o último; colunas de origem `DS_ASSUNTO_ATUAL`, `DS_UNIDADE_SUPERIOR`, `DT_ABERTURA` mapeadas (mapeamento em `config/sources.yaml`, validar com amostra real na Task 3).
- [ ] **Step 2:** Rodar → FAIL.
- [ ] **Step 3:** Implementar `load_ouvidoria_csv` com mapeamento de colunas vindo da configuração.
- [ ] **Step 4:** Rodar → PASS.
- [ ] **Step 5:** Commit `feat(ouvidoria): leitura e normalização do CSV OUV-DF`.

### Task 5: Conector CKAN do portal de dados abertos

**Files:**
- Create: `src/casadedados/sources/ckan.py`, `tests/sources/test_ckan.py`, `tests/fixtures/ckan_package_show.json`

**Interfaces:**
- Produces: `list_resources(base_url: str, dataset_id: str, client: httpx.Client) -> list[Resource]`; `@dataclass Resource(id: str, name: str, format: str, url: str)`; `download_resource(r: Resource, dest: Path, client: httpx.Client) -> Path`.

- [ ] **Step 1: Testes** com `MockTransport` e fixture de `package_show`: lista recursos com `format` em maiúsculas; resposta `success: false` levanta `SourceError`; `download_resource` grava o conteúdo recebido.
- [ ] **Step 2:** Rodar → FAIL.
- [ ] **Step 3:** Implementar sobre a API CKAN `/api/3/action/package_show` (confirmar na Task 3 que o portal a expõe; se não, registrar no relatório e adaptar).
- [ ] **Step 4:** Rodar → PASS.
- [ ] **Step 5:** Commit `feat(sources): conector CKAN`.

### Task 6: Mapeamento para Região Administrativa

**Files:**
- Create: `src/casadedados/geo/ra.py`, `tests/geo/test_ra.py`, `tests/fixtures/ras.csv`

**Interfaces:**
- Produces: `normalize_name(s: str) -> str` (sem acento, caixa alta, espaços colapsados); `RAIndex.from_csv(path: Path) -> RAIndex`; `RAIndex.lookup(text: str | None) -> str | None` (código da RA ou `None`).

- [ ] **Step 1: Testes:** `lookup("CEILANDIA") == lookup("Ceilândia")`; texto sem correspondência → `None`; `None` → `None`; correspondência ambígua (dois candidatos) → `None`.
- [ ] **Step 2:** Rodar → FAIL.
- [ ] **Step 3:** Implementar índice por nome normalizado + sinônimos do CSV de referência (lista oficial de RAs do Geoportal/Codeplan, validada na Task 3).
- [ ] **Step 4:** Rodar → PASS.
- [ ] **Step 5:** Commit `feat(geo): mapeamento texto→RA`.

### Task 7: Detecção de anomalias e IPS

**Files:**
- Create: `src/casadedados/analytics/anomaly.py`, `src/casadedados/analytics/ips.py`, `config/indicators.yaml`, `tests/analytics/test_anomaly.py`, `tests/analytics/test_ips.py`

**Interfaces:**
- Produces:
  - `robust_z(series: pd.Series, window: int = 28) -> pd.Series` — z robusto `(x − mediana)/(1,4826·MAD)` sobre a janela **anterior** ao ponto; primeiros `window` pontos = `NaN`; MAD = 0 → escala 1,0.
  - `detect_anomalies(series: pd.Series, window: int = 28, threshold: float = 3.5) -> pd.Series` (bool; `NaN` → `False`).
  - `compute_ips(volume_z: float, overdue_ratio: float, repeat_ratio: float, weights: Weights) -> float`, com `volume_score = clip(volume_z / 10, 0, 1)` e pesos padrão 0,5 / 0,3 / 0,2 (em `indicators.yaml`).

- [ ] **Step 1: Testes:**
  - 30 pontos alternando 10 e 12, depois 60 → último ponto `True`, demais `False`.
  - 28 pontos constantes em 10 e depois 30 → `True`; depois 11 → `False` (MAD = 0, sem erro).
  - Série com menos de `window` pontos → tudo `False`.
  - `compute_ips(10, 0.5, 0.0, default)` == `0.65`; `compute_ips(-3, 0, 0, default) == 0.0`; resultado sempre em [0, 1].
- [ ] **Step 2:** Rodar → FAIL.
- [ ] **Step 3:** Implementar conforme as fórmulas acima (pandas rolling, sem laços).
- [ ] **Step 4:** Rodar → PASS.
- [ ] **Step 5:** Commit `feat(analytics): anomalias robustas e IPS`.

### Task 8: Alertas

**Files:**
- Create: `src/casadedados/alerts/rules.py`, `tests/alerts/test_rules.py`

**Interfaces:**
- Consumes: `detect_anomalies`, `compute_ips` (Task 7).
- Produces: `@dataclass Alert(orgao: str, ra: str | None, dia: date, ips: float, severidade: Literal["media","alta"], motivo: str)`; `build_alerts(daily: pd.DataFrame) -> list[Alert]`, onde `daily` tem colunas `orgao, ra, dia, volume, ips, anomalia`.

- [ ] **Step 1: Testes:** `anomalia=True` e `ips=0.55` → 1 alerta `media`; `ips=0.85` → `alta`; `anomalia=True` e `ips=0.3` → nenhum; `anomalia=False` e `ips=0.9` → nenhum; `motivo` nunca contém texto de relato.
- [ ] **Step 2:** Rodar → FAIL.
- [ ] **Step 3:** Implementar regra: alerta se `anomalia and ips ≥ 0.5`; `alta` se `ips ≥ 0.8` (limiares em `indicators.yaml`).
- [ ] **Step 4:** Rodar → PASS.
- [ ] **Step 5:** Commit `feat(alerts): regras de alerta`.

### Task 9: Persistência idempotente e pipeline Dagster

**Files:**
- Create: `sql/001_schemas.sql`, `sql/002_gold_views.sql`, `src/casadedados/storage/repo.py`, `src/casadedados/pipeline/defs.py`, `tests/storage/test_repo.py`, `tests/pipeline/test_defs.py`

**Interfaces:**
- Consumes: Tasks 4, 6, 7, 8.
- Produces: `upsert_manifestacoes(engine: Engine, df: pd.DataFrame) -> int` (nº de linhas novas/atualizadas; chave `protocolo`); views `gold.demanda_diaria(orgao, ra, dia, volume, ips, anomalia)` e `gold.alertas`; job Dagster `radar_162` com agenda diária.

- [ ] **Step 1: Testes** (marcados `integration`, usam o PostGIS do compose): carregar a fixture duas vezes → contagem de linhas igual à da primeira carga (idempotência); view `gold.demanda_diaria` retorna uma linha por órgão/RA/dia; `materialize([...])` do job com a fixture termina com sucesso.
- [ ] **Step 2:** `make up && pytest -m integration -v` → FAIL.
- [ ] **Step 3:** Implementar DDL, `upsert_manifestacoes` (`INSERT … ON CONFLICT (protocolo) DO UPDATE`), assets: `ouvidoria_raw → ouvidoria_silver → demanda_diaria → alertas`.
- [ ] **Step 4:** Rodar → PASS.
- [ ] **Step 5:** Commit `feat(pipeline): persistência idempotente e job radar_162`.

### Task 10: Painel Superset e documentos de governança (Fase 0)

**Files:**
- Create: `superset/dashboards/radar_162.zip` (export), `superset/README.md`, `docs/fase0/ripd-v1.md`, `docs/fase0/taxonomia-temas.md`

**Interfaces:**
- Consumes: views `gold.*` (Task 9).

- [ ] **Step 1:** Painel "Radar 162" com: volume diário por órgão, mapa por RA, tabela de alertas e **tabela alternativa** a cada gráfico (acessibilidade); documentar importação em `superset/README.md`.
- [ ] **Step 2:** Verificação: importar o export num Superset limpo (`make up`) e abrir cada gráfico sem erro de consulta. Esperado: 4 componentes renderizados.
- [ ] **Step 3:** `ripd-v1.md`: operações de tratamento, base legal (LGPD art. 7º III e 23), fluxo de dados, riscos e mitigações extraídos do spec §1 e §4.4, com pendências para o DPO. `taxonomia-temas.md`: taxonomia hierárquica inicial derivada dos `assunto` da amostra.
- [ ] **Step 4:** Commit `docs(fase0): RIPD v1, taxonomia e painel Radar 162`.

---

## Self-Review

- **Cobertura do spec:** §2 (catálogo → T3/T5), §3 radar e anomalias (T7–T8), §4.3 camadas (T9), §4.4 LGPD/acessibilidade (T2, T10), §5 Fases 0–1 (T1–T10). Fora deste plano, por decisão: OSINT/social listening (Fase 2), app PWA, LLM/RAG, desinformação — terão planos próprios.
- **Consistência de tipos:** `redact_pii`, `robust_z`, `detect_anomalies`, `compute_ips`, `Alert` usados com a mesma assinatura em todas as tasks.
- **Review Focus:** itens 1–2 → T4/T2; 3 → T9; 4 → T7; 5 → T6.
- **Proporção:** plano contém assinaturas, testes e valores; corpos de função ficam com o implementador.
