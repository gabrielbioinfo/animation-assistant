# Task Breakdown: Backend Chatbot IA com FastAPI e Boas Práticas

> **Status:** Draft
> **Pipeline Step:** 3 — Task Breakdown  
> **Date:** 2026-04-13  
> **Spec link:** [feature_spec.md](feature_spec.md)  

---

## Summary

O projeto construirá progressivamente a base de dados via SQLModel, abrindo as as APIs de gerência das Sessões e então integrando o sistema de inteligência usando a engine ChromaDB mais o langchain-google-genai. Por fim a camada de bloqueio JWT e infraestrutura base de auth serão implementadas. O desenvolvimento usará o fluxo "test-first", sem acoplamentos fortes de interfaces pesadas, priorizando a testabilidade entre camadas.

**Total tasks:** 7  
**Estimated complexity:** M (Média geral)  
**Estimated wall time:** 12h  

---

## Tasks

> Tasks are ordered so that each one can be completed independently.  
> Tests are always written before implementation (Steps 4–5).  
> Complexity: **S** < 2h · **M** 2–4h · **L** 4–8h · **XL** needs splitting

---

### Task 1: Setup FastAPI Base e Modelos SQLModel (User, Session, Message)

**Complexity:** M  
**Description:**  
Configurar o alicerce do projeto (app FastAPI puro) e escrever a declaração dos modelos com SQLModel conectados ao db assíncrono. Ainda não exporemos APIs de negócio, mas a base de dados deve estar mapeada.

**Tests to write first:**
- [ ] Unit: happy path — Criação na memória (sqlite local de testes) de Session funciona.
- [ ] Unit: happy path — Criação de Message associada a Session funciona.

**Acceptance criteria:**
- [ ] Modelos de banco de dados declarados no SQLAlchemy/SQLModel (async).
- [ ] FastAPI roda (ex. `uvicorn src.main:app`), expondo `/docs`.

**Files to modify:**
- `src/main.py`
- `src/domain/models.py`
- `src/infra/database.py`
- `tests/test_domain_models.py`

**Implementation log:**
| Run | Step | Notes | Tests |
|-----|------|-------|-------|
| 1 | Write Tests | | Red |
| 1 | Write Code | | |
| 1 | Fix Until Green | | Green |

---

### Task 2: Repositórios e Endpoints Simples (Users & Sessions)

**Complexity:** M  
**Description:**  
Expôr os primeiros endpoins para as ferramentas básicas e criar repositórios assíncronos. Endpoints: `GET /users`, `POST /sessions`, `GET /sessions`, `GET /sessions/{session_id}`. Autenticação mockada/omitida momentaneamente para foco em CRUD e Use Case de leitura.

**Tests to write first:**
- [ ] Unit: happy path — Repositório salva/retorna nova Session.
- [ ] Unit: edge case — GET `/sessions/{id}` inválido retorna erro esperado (404).
- [ ] Unit: happy path — POST `/sessions` retorna 201 e dados.

**Acceptance criteria:**
- [ ] A API gerencia Sessões retornando HTTP 201 e 200 apropriadamente.
- [ ] `GET /users` retorna dados limpos do repositório.

**Files to modify:**
- `src/infra/repositories.py`
- `src/application/session_usecases.py`
- `src/api/routers/users.py`
- `src/api/routers/sessions.py`
- `tests/test_api_sessions.py`

**Implementation log:**
| Run | Step | Notes | Tests |
|-----|------|-------|-------|
| 1 | Write Tests | | Red |
| 1 | Write Code | | |
| 1 | Fix Until Green | | Green |

---

### Task 3: Mecanismo RAG (ChromaDB in-memory) e Loaders Estáticos

**Complexity:** M  
**Description:**  
Implementar a rotina de startup que vai carregar os arquivos estáticos `.md`, processar embeddings usando o SDK simples do Google e colocar na engine ChromaDB in-memory.

**Tests to write first:**
- [ ] Unit: happy path — Inicializar o ChromaDB injetando coleção mockada retorna resultados corretamente de similaridade.
- [ ] Unit: edge case — Falha de leitura de arquivos falha corretamente, alertando.

**Acceptance criteria:**
- [ ] A engine ChromaDB indexa os arquivos .md configurados em tempo de subida (Lifespan do FastAPI).
- [ ] O `retrieve` devolve fragmentos coesos usando *cosine similarity*.

**Files to modify:**
- `src/infra/rag_engine.py` (ou sr/application)
- `tests/test_rag_engine.py`

**Implementation log:**
| Run | Step | Notes | Tests |
|-----|------|-------|-------|
| 1 | Write Tests | | Red |
| 1 | Write Code | | |
| 1 | Fix Until Green | | Green |

---

### Task 4: Flow de Agentes de IA (Moderador e Chat Estudante)

**Complexity:** M  
**Description:**  
Instanciar as chamadas assíncronas do Gemini Flash. Esta camada ficará nos use cases. Conterá a avaliação de Moderação, e caso seguro, passa ao Agente de Chat com a persona Estudante de Animação que usará a injeção do RAG.

**Tests to write first:**
- [ ] Unit: happy path — Agente Moderação aprova uma simples conversa comum e Agente RAG monta o layout (uso de Mocks LLM).
- [ ] Unit: edge case — Agente Moderação recusa a mensagem contendo padrão agressivo e retorna a frase estática do spec ("Por favor entre com uma nova mensagem...").

**Acceptance criteria:**
- [ ] A lógica de Moderação bloqueia adequadamente mensagens classificadas como impróprias.
- [ ] O Agente responde baseado no RAG incorporando o system prompt da persona estudiosa.

**Files to modify:**
- `src/application/agent_usecases.py`
- `tests/test_agent_usecases.py`

**Implementation log:**
| Run | Step | Notes | Tests |
|-----|------|-------|-------|
| 1 | Write Tests | | Red |
| 1 | Write Code | | |
| 1 | Fix Until Green | | Green |

---

### Task 5: Integração Endpoint de Mensagens (`POST /sessions/{id}/messages`)

**Complexity:** M  
**Description:**  
O endpoint orquestrador! Recebe um prompt, salva a *Message* (role=user), executa o use_case do LLM (Task 4), recebe a resposta completa e salva a segunda *Message* (role=assistant).

**Tests to write first:**
- [ ] Integration stub: happy path — Requisição de POST message completa (com LLM mockado) cria as 2 entidades de fato no test DB e retorna a respota de assistente 201.
- [ ] Integration stub: edge case — Falha de sessão 404 antes de mandar para o LLM.

**Acceptance criteria:**
- [ ] POST salva no banco tanto a mensagem do usuário quanto do bot.
- [ ] A moderação rodando barra fluxo sem consumir mais requisições se for falha de moderação e apenas salva a default reposta do assistant.

**Files to modify:**
- `src/api/routers/messages.py`
- `tests/test_api_messages.py`

**Implementation log:**
| Run | Step | Notes | Tests |
|-----|------|-------|-------|
| 1 | Write Tests | | Red |
| 1 | Write Code | | |
| 1 | Fix Until Green | | Green |

---

### Task 6: Restrição com Autenticação Supabase JWT

**Complexity:** S  
**Description:**  
Adicionar validação real de Bearer Token emitido pelo Supabase. Implementar a extração de `user_id` e modificar `GET /sessions`, `POST /sessions` e demais para injetar a propriedade via FastAPI Depends de forma a restringir acessos indevidos.

**Tests to write first:**
- [ ] Unit: edge case — Acesso sem header retorna 401.
- [ ] Unit: happy path — Acesso com token JWT decodificado aprova na dependência extraindo `user_id`.

**Acceptance criteria:**
- [ ] API barra requisições sem Authorization com status 401.

**Files to modify:**
- `src/api/auth.py`
- `src/api/routers/*.py` (injeção nas rotas)
- `tests/test_auth.py`

**Implementation log:**
| Run | Step | Notes | Tests |
|-----|------|-------|-------|
| 1 | Write Tests | | Red |
| 1 | Write Code | | |
| 1 | Fix Until Green | | Green |

---

### Task 7: Scripts de Data Seed & Supabase Migrations

**Complexity:** S  
**Description:**  
Construir `scripts/seed.py` para alimentar o usuário test/test via CLI/Supabase client, e consolidar o `.sql` na raiz especificando a extension de Trigger `moddatetime` e as tabelas e auth relations.

**Tests to write first:**
- N/A - são utilitários rodando separadamente.
*(Embora possua lógica, as queries SQL e a automação do seeder são mais dev-ops/setup).*

**Acceptance criteria:**
- [ ] Existência do `supabase_schema.sql` (ou equivalente) para import no dashboard documentado.
- [ ] `scripts/seed.py` funcional capaz de persistir a carga.

**Files to modify:**
- `scripts/seed.py`
- `supabase_migrations/01_init.sql` (ou equivalente)

**Implementation log:**
| Run | Step | Notes | Tests |
|-----|------|-------|-------|
| 1 | Write Code | | |

---

## Completion Checklist

- [ ] All unit tests passing
- [ ] All integration tests passing
- [ ] Code review complete (Step 7) — no MUST CHANGE items outstanding
- [ ] Spec validation complete (Step 9) — SHIP verdict received
- [ ] Budget tracker updated
