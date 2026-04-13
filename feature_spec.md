# Feature Spec: Backend Chatbot IA com FastAPI e Boas Práticas

> **Status:** Validated
> **Pipeline Step:** 1 — Planning  
> **Date:** 2026-04-13  
> **Author:** Antigravity (Sênior Product Engineer) & User

---

## Problem Statement

Atualmente, há uma carência de projetos de referência que encapsulem boas práticas reais no desenvolvimento de APIs de Inteligência Artificial usando Python. Projetos de IA tendem a ignorar arquitetura de software, ou se tornam monolitos acoplados a frameworks específicos (como LangChain completo).
O problema que estamos resolvendo é criar uma aplicação de referência (backend/FastAPI) madura, testável e fundamentada: com rotinas "async-first", integração limpa de agentes LLM, autenticação via serviço externo e com base na arquitetura Ports & Adapters, servindo tanto como produto demonstrativo (Chatbot estudioso de Animação) quanto como base reutilizável para projetos futuros mais complexos.

---

## Proposed Solution

Construir o backend utilizando **Python 3.13**, **FastAPI modular** e **async-first**. 
Adotaremos a padronização **Ports & Adapters**, organizando o código em fluxos de: *domain → application (use cases) → infra (repositories) → api (routers)*, sem a obrigação de registrar interfaces explícitas complexas demais.

Para a lógica conversacional, implementaremos dois Agentes utilizando o modelo **Gemini Flash (via langchain-google-genai)**:
1. **Agente de Moderação**: Atua como interceptador (roda primeiro e antes do chat). Classifica a natureza da mensagem. Se for ofensiva ou inadequada, aborta a interação do chatbot e persiste no banco uma resposta padrão gentil recusando o assunto.
2. **Agente de Chat RAG (Estudante de Animação)**: Persona engajada que carrega o contexto do usuário. Faz RAG com base em documentos markdown estáticos indexados na inicialização do serviço. Sabe a fundo os princípios de animação, e evita opinar sobre softwares específicos (afirmando que está aprendendo). Tem flexibilidade para conversar livremente.

Como base de dados, utilizaremos **Supabase (Postgres)** consumido via **SQLModel / SQLAlchemy async** de forma assíncrona. A autenticação será via **Supabase Auth (JWT)** com validação local no FastAPI. 

---

## Data Models

### User (Leitura / profiles)
Tabela simples `public.profiles`, criada via migration SQL no Supabase para espelhar auth. Será lida pelo GET /users. O usuário inicial de teste será criado rodando um script manual `scripts/seed.py` uma única vez.

### Session
Sessão de conversa única entre o usuário e a persona de animação.
| Field | Type | Nullable | Default | Notes |
|-------|------|----------|---------|-------|
| id | uuid | No | gen_random_uuid() | Primary key |
| user_id | uuid | No | | FK para o modelo User no Supabase |
| title | varchar | Yes | | Título opcional da sessão |
| created_at | timestamptz | No | now() | |
| updated_at | timestamptz | No | now() | Atualizado via Trigger SQL no Supabase (moddatetime) |

### Message
Registros de interação (prompt do usuário vs resposta do assistente).
| Field | Type | Nullable | Default | Notes |
|-------|------|----------|---------|-------|
| id | uuid | No | gen_random_uuid() | Primary key |
| session_id | uuid | No | | FK para Session |
| role | varchar | No | | "user", "assistant" ou "system" |
| content | text | No | | Conteúdo da mensagem enviada ou recebida |
| created_at | timestamptz | No | now() | |

---

## API Endpoints

### `GET /users`
**Description:** Único endpoint público. Lista o(s) usuário(s) ativos no sistema para demonstração (retornará o usuário seed `test/test`).
**Request:** N/A
**Response (200):** Lista de usuários `[{ "id": "uuid", "email": "test@test.com" }]`

> **NOTA:** Todos os endpoints daqui para frente são protegidos por **Bearer Token do Supabase Auth**.

### `POST /sessions`
**Description:** Inicia uma nova gravação/sessão temporal de conversas.
**Request:** Opcionalmente vazio ou `{ "title": "Estudando 3D" }`
**Response (201):** Objeto *Session* criado.

### `GET /sessions`
**Description:** Lista as sessões do usuário logado (extraído pelo Token), incluindo histórico resumido ou IDs das sessões armazenadas.
**Request:** Vazio
**Response (200):** Lista total de sessões associadas ao usuário (sem paginação na v1).

### `GET /sessions/{session_id}`
**Description:** Resgata o histórico detalhado de mensagens de uma sessão.
**Request:** Param: `session_id`
**Response (200):** A sessão contendo uma lista aninhada ou array de objetos `Message`.

### `POST /sessions/{session_id}/messages`
**Description:** Ponto central do fluxo conversacional e da lógica inteligente. Adiciona o prompt na sessão do usuário e invoca a fila de Agentes (Moderação → Chat RAG). Adiciona ambos os registros de mensagem assíncronos no banco.
**Request:**
```json
{
  "content": "Me resuma os princípios fundamentais da animação da Disney"
}
```
**Response (201):**
```json
{
  "id": "uuid",
  "role": "assistant",
  "content": "Claro, deixe-me explicar..."
}
```

**Error cases gerais:**
| Status | Condition |
|--------|-----------|
| 401 | Missing or invalid Bearer JWT (não logado) |
| 403 | Tentativa de acesso a Session de outro usuário |
| 404 | Sessão não encontrada |
| 422 | Payload inválido do pydantic |

---

## Design Decisions

### Decision 1: Adoção do Padrão "Ports & Adapters" Simplificado
**Chosen:** Implementar as lógicas em camadas contendo domínio, aplicação (use-cases), infra e API, mas *sem* utilizar classes inteiramente voltadas a Interfaces explicitas (`Protocol` abstract do python). 
**Rationale:** Arquitetura limpa entrega testabilidade (ex. mocando o repository facilmente). Dispensar o uso de abstract interfaces puras no Python poupa sobrecarga mental pro time atual focando na implementação direta funcional e mais pythonica.

### Decision 2: Abstração LLM Local
**Chosen:** langchain-google-genai nativo, evitando wrappers maiores do LangChain framework.
**Rationale:** Permite ter pleno domínio do que o prompt faz evitando as magias obscuras de chains pesados do LangChain.

### Decision 3: Dupla Camada de Agents
**Chosen:** Moderação assíncrona ocorrendo via GenAI de baixo custo (Gemini Flash) antes de chamar o RAG. A mensagem padrão para ofensa deve manter o idioma de origem.
**Rationale:** Aumenta muito consideralvelmente a segurança sistêmica ao evitar que prompts de injeção confusa ou agressões consumam contexto de RAG longo ou poluam a persona do bot.

---

## Edge Cases

| Scenario | Expected Behavior |
|----------|------------------|
| Mensagem Imprópria detectada | Agente Moderador barra, não envia ao LLM Estudante, banco registra mensagem padrão ("Por favor, entre com uma nova mensagem e respeite esse espaço público"). |
| Pergunta sobre ferramentas (Blender/Dreams) | O RAG Chat Agente afirma que ainda está estudando o tema, como manda as regras do seu System Prompt, e não gera alucinações. |
| JWT expirado ou inválido nas chamadas de mensagens | Endpoint intercepta falha com 401 UNAUTHORIZED antes de consumir recursos de Agentes. |
| Ausência dos arquivos .md em startup | O app falha rápido (fail-fast) ou emite um erro grave nos logs afirmando impossibilidade de inicializar vetor DB interno do RAG. |

---

## Dependencies

- **Serviços Externos:** Supabase (Banco de dados relacional e gestão JWT de usuários). Conta e configuração de chaves do Gemini (Google AI Studio).
- **Indexação local (RAG):** Engine: ChromaDB in-memory (sem infra extra). Necessita dos arquivos estáticos `.md` na construção do app.
- **Python:** Python ^3.13, uv.

---

## Acceptance Criteria

1. Quando o servidor iniciar, o sistema consegue expor as rotas FastAPI no `/docs` via Swagger sem erros.
2. Quando um requisição é feita para `/users`, o endpoint retorna sem bloqueios o JSON contendo os usuários disponíveis contendo ao menos o seed user.
3. Dado um token JWT Supabase válido nos headers como *Bearer*, quando uma requisição for para `/sessions`, o sistema retorna `200` e o histórico do usuário; `401` se inválido.
4. Ao enviar "conteúdo ofensivo definido na moderação" no POST `/messages`, então o usuário não consome RAG e o retorno é imediatamente fixado em "Por favor entre com uma nova mensagem e respeite esse espaço público". 
5. Ao enviar perguntas sobre os "12 princípios", o agente retorna informações contextuais e fundamentadas com sucesso.

---

## Validation Notes

**Verdict:** PASS
**Blocking issues:**
- Resolvido: Modelo User fixado usando `public.profiles` via migration SQL.
- Resolvido: Seed de usuário será feito via script `scripts/seed.py`.
- Resolvido: Mecanismo RAG fixado como ChromaDB in-memory.

**Warnings:**
- Resolvido: Paginação removida da requisição GET /sessions.
- Resolvido: POST /sessions modificado para retornar 201 Created.
- Resolvido: Trigger SQL moddatetime definido para atualizar updated_at de Session.

---

## Out of Scope

- Todo e qualquer Frontend de interação.
- Fluxos de alteração e/ou registro de novos Usuários a partir da API.
- Streaming interativo de respostas por chunks de Tokens (SSE / Websockets).
- Dockerização, esteira de deploy e CI/CD actions.
- Roteamento de múltiplos agentes mais complexos e modelos diferenciados (Lógico do StudioCraft).
- Integração para robôs do Telegram e/ou WhatsApp.
