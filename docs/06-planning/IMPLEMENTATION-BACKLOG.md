# Implementation Backlog — MVP

**Base:** ADR-001 a ADR-006, Domain Model e contratos em `docs/04-contracts/`.
**Estimativa:** S (até 1 dia), M (2–4 dias), L (5–8 dias), XL (mais de 8 dias; decompor antes de iniciar). Estimativas são relativas e precisam ser refinadas pela equipe.

## Como ler

- Prioridade **P0** bloqueia o primeiro fluxo local ou sua segurança; **P1** completa produto/hardening; **P2** pós-MVP.
- **Paralelo** indica que pode iniciar junto com tarefas independentes quando suas dependências estiverem atendidas. “Não” indica caminho crítico ou shared contract.
- Cada tarefa lista arquivos/módulos candidatos, não uma imposição de estrutura física.
- Critérios de aceite são verificáveis. Definition of Done global aparece no final.

## E0 — Contratos e decisões de fundação

### ACC-101 — Consolidar semântica dos contratos de execução

- **Tipo:** Story + tasks; **Prioridade:** P0; **Complexidade:** L; **Paralelo:** Não, primeira tarefa crítica.
- **Descrição:** Fechar vocabulário de estado/evento, capability false, IDs de sessão, payloads mínimos, replay e limite provider/runtime.
- **Contexto técnico:** Domínio usa eventos uppercase/sequence obrigatório; contrato de provider usa nomes dotted e sequence opcional; interrupt diverge da capability.
- **Arquivos/módulos:** `docs/03-domain/DOMAIN-MODEL.md`, `docs/04-contracts/*`, `packages/agent-contracts`, OpenAPI/WebSocket schemas.
- **Dependências:** Nenhuma.
- **Subtasks:** (a) publicar mapa provider-native → evento interno; (b) definir payloads e estados; (c) definir cursor/duplicata/gap; (d) mapear impacto em adapter, API, banco, worker e UI.
- **Aceite:** Um documento canônico define todos os campos obrigatórios, transições, erros de capability indisponível e cursor persistido; nenhum consumer precisa inferir nomes/estados; revisão cruzada dos seis papéis registrada.

### ACC-102 — Fixar baseline de ferramentas e ownership de schema

- **Tipo:** Task; **Prioridade:** P0; **Complexidade:** S; **Paralelo:** Sim após ACC-101.
- **Descrição:** Registrar package manager/workspaces, Prisma como ORM MVP e comandos de validação do monorepo.
- **Contexto técnico:** Stack solicitada aponta Prisma; `docs/ARCHITECTURE.md` e `backend.toml` indicavam Drizzle; Vite+ e pnpm são mencionados.
- **Arquivos/módulos:** `docs/ARCHITECTURE.md`, `AGENTS.md`, `.codex/agents/backend.toml`, `package.json`, workspace config (quando criada).
- **Dependências:** ADR-004; ACC-101 para contrato de dados.
- **Subtasks:** (a) alinhar instruções; (b) decidir caminho de schema/migration; (c) documentar fonte canônica dos contratos.
- **Aceite:** Nenhum documento ativo manda usar Drizzle; exatamente um schema/migration owner está identificado; comandos reais de lint/typecheck/test são documentados após fundação criada.

## E1 — Fundação e domínio

### ACC-110 — Criar esqueleto do monorepo e módulos de aplicação

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** L; **Paralelo:** Não, dependência de base.
- **Descrição:** Preparar workspace pnpm/Vite+ com apps web/API e fronteiras de módulos sem feature de produto.
- **Contexto técnico:** Modular monolith; worker executa módulos do mesmo código, sem divisão prematura em microservices.
- **Arquivos/módulos:** `apps/web`, `apps/api`, `apps/worker` ou entrypoint worker, `packages/*`, workspace/config de raiz.
- **Dependências:** ACC-102.
- **Subtasks:** (a) configurar toolchain; (b) criar módulos/domínios vazios e ports; (c) health/readiness; (d) configurar lint/typecheck/test CI local.
- **Aceite:** Instalação reproduzível via lockfile; web/API/worker iniciam; checks definidos executam; módulos não importam implementação concreta de provider.

### ACC-111 — Modelar entidades e invariantes no Prisma

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** L; **Paralelo:** Sim com ACC-110 após contratos estabilizados.
- **Descrição:** Criar schema relacional para Project, Provider, Agent, Task, Dependency, Workspace, Execution, AgentEvent, Approval e outbox/lease.
- **Contexto técnico:** UUIDs, constraints de unicidade, estados, snapshots, owner/lease e sequência por execução.
- **Arquivos/módulos:** `prisma/schema.prisma`, módulo database, `docs/03-domain/DOMAIN-MODEL.md`.
- **Dependências:** ACC-101, ACC-102.
- **Subtasks:** (a) relações/índices/FKs; (b) constraints de idempotência e event sequence; (c) índices de fila/replay; (d) documentar campos sensíveis/retention.
- **Aceite:** Schema representa invariantes documentadas; migration é aplicável em DB vazio e reversão/roll-forward é descrita; consultas esperadas de listagem/cursor têm índices; nenhum segredo é coluna/snapshot genérico.

### ACC-112 — Implementar regras de estado e validação DAG

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** M; **Paralelo:** Sim com ACC-111 se isolado em domínio puro.
- **Descrição:** Implementar transições Task/Execution, ciclo DAG, dependências e retry como nova Execution.
- **Contexto técnico:** Tasks pai/subtarefas, estados terminais e dependência BLOCKS.
- **Arquivos/módulos:** `apps/api/src/modules/tasks`, `executions`, `orchestration`; pacotes de domínio compartilhado.
- **Dependências:** ACC-101.
- **Subtasks:** (a) tabela de transições; (b) validação ciclo e auto-dependência; (c) agregação pai/filhos; (d) erro de transição inválida.
- **Aceite:** Testes provam transições permitidas/proibidas, ciclo e self-link rejeitados, dependência bloqueadora impede READY e retry cria ID novo apontando para anterior.

## E2 — Projetos, providers e agents

### ACC-120 — CRUD de Projects com repositório autorizado

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** M; **Paralelo:** Sim com ACC-121.
- **Descrição:** Cadastrar, consultar, editar e arquivar projeto Git sem permitir path arbitrário via API.
- **Contexto técnico:** `localPath` só é interpretado por runtime autorizado; validação URL/allowlist e credenciais de Git ficam fora de log.
- **Arquivos/módulos:** API Projects, Prisma, REST schema, UI Projects.
- **Dependências:** ACC-110, ACC-111.
- **Subtasks:** (a) DTOs/validação; (b) regras de acesso/URL; (c) UI básica e estados vazios/erro.
- **Aceite:** CRUD valida campos e estado; path privado não é retornado/publicado; URL inválida/repositório não autorizado falha com erro sanitizado; testes API cobrem casos.

### ACC-121 — Registrar Provider e expor capabilities reais

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** M; **Paralelo:** Sim com ACC-120.
- **Descrição:** Provider registry/factory, configuração validada e referência secreta redigida.
- **Contexto técnico:** Capabilities vêm do adapter/version, não de input arbitrário do usuário; provider disabled/error impede despacho.
- **Arquivos/módulos:** Providers API/domain, secret resolver port, `packages/agent-contracts`, UI settings.
- **Dependências:** ACC-101, ACC-110, ACC-111.
- **Subtasks:** (a) interface de registry; (b) validateConfiguration; (c) secret reference/resolução; (d) tela/endpoint de capabilities.
- **Aceite:** Provider inválido/desabilitado não inicia Execution; resposta mostra capabilities e limitações sem valor secreto; logs/erros passam redaction tests; capability unsupported tem erro estável.

### ACC-122 — CRUD/versionamento de Agents

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** M; **Paralelo:** Sim depois de ACC-121.
- **Descrição:** Criar Agent global/de projeto com instruções, provider/model opcional, autonomia e concorrência.
- **Contexto técnico:** Snapshot imutável de instruções em cada Execution; modelo só selecionável se adapter declarar suporte.
- **Arquivos/módulos:** Agents API/domain, Prisma, UI Agents.
- **Dependências:** ACC-111, ACC-121.
- **Subtasks:** (a) CRUD/authorization; (b) validação de model/autonomy; (c) version/snapshot; (d) UI.
- **Aceite:** Agent de projeto não pode executar em projeto não autorizado; alteração posterior não muda snapshot existente; UI mostra capability incompatível antes do start.

## E3 — Execução local vertical

### ACC-130 — Provisionar worktree idempotente por Execution

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** L; **Paralelo:** Sim com ACC-131 após contratos/runtime port.
- **Descrição:** Criar workspace/branch exclusiva, obter diff/status e limpar com ownership/retention.
- **Contexto técnico:** Worktree usa commit base fixo; não é sandbox; lidar com checkout de origem sujo e races.
- **Arquivos/módulos:** runtime local, Workspaces, Git adapter, Prisma.
- **Dependências:** ACC-101, ACC-111, ACC-120.
- **Subtasks:** (a) canonicalizar repo/path; (b) provision idempotente/lock; (c) status/diff; (d) cleanup seguro.
- **Aceite:** Duas execuções concorrentes recebem paths/branches distintos; retry de provision retorna workspace dono; traversal/symlink/owner mismatch falha; diff mostra apenas alterações daquele workspace; cleanup nunca apaga recurso alheio.

### ACC-131 — Implementar LocalRuntime e supervisor de processo

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** L; **Paralelo:** Sim com ACC-130 após ACC-101.
- **Descrição:** Implementar execute, stream, status, timeout e terminate com limites e handles opacos.
- **Contexto técnico:** Spawn sem shell; env allowlist; limites de CPU/memória/processos/bytes de saída; estado incerto após restart.
- **Arquivos/módulos:** Runtime port/adapters, worker local, config/observability.
- **Dependências:** ACC-101, ACC-110, ACC-111.
- **Subtasks:** (a) start/ownership; (b) bounded stdout/stderr; (c) timeout/terminate idempotente; (d) orphan discovery/reconcile hook.
- **Aceite:** Processo recebe apenas env permitido; cwd não sai do workspace; timeout e output cap produzem motivo observável; terminate repetido é seguro; teste real local cobre saída e encerramento.

### ACC-132 — Implementar persistência, outbox e claim de Execution

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** XL (decompor em PRs); **Paralelo:** Não, caminho crítico.
- **Descrição:** Garantir transação de start, enqueue durável, ownership/lease, eventos persistidos e reconciliação.
- **Contexto técnico:** PG fonte de verdade, BullMQ transporte; não iniciar duas vezes após redelivery.
- **Arquivos/módulos:** Executions, Prisma repositories, outbox publisher, worker consumer, AgentEvents.
- **Dependências:** ACC-101, ACC-111, ACC-131.
- **Subtasks:** (a) create Execution + outbox atomic; (b) claim lease/idempotency; (c) persist sequence unique; (d) publisher após commit; (e) reconciliation stale state.
- **Aceite:** Falha entre commit/enqueue não perde Execution; redelivery mantém um único processo/owner; restart API preserva histórico; eventos duplicados não geram sequência duplicada; stale RUNNING vira reconciliação/estado incerto conforme ADR-005.

### ACC-133 — Adaptar primeiro provider comprovado e iniciar execução

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** L; **Paralelo:** Não, depende de runtime/persistência.
- **Descrição:** Selecionar integração provider após spike oficial e fechar fluxo start/stream/status/interrupt que for suportado.
- **Contexto técnico:** Codex é candidato Roadmap, não capability assumida. Registrar SDK/CLI/protocolo e versão pinada.
- **Arquivos/módulos:** `providers/<key>`, Provider registry, worker, conformidade de adapter.
- **Dependências:** ACC-121, ACC-122, ACC-130, ACC-131, ACC-132.
- **Subtasks:** (a) spike de compatibilidade/licença/auth; (b) evidence matrix; (c) adapter mínimo; (d) mapear falhas e limites.
- **Aceite:** Execução mínima roda no workspace autorizado; capabilities publicadas têm teste/evidência; capability ausente retorna erro; nenhum secret/raw path entra no evento persistido.

### ACC-134 — Criar Task e despachar execução local

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** M; **Paralelo:** Não, integra vertical.
- **Descrição:** API/UI cria Task pronta, valida Agent/Project/Provider e cria Execution com snapshots.
- **Contexto técnico:** Um agente, provider e runtime por execução; dependências checadas na mesma reserva transacional.
- **Arquivos/módulos:** Tasks, Orchestration, Executions API, UI task form.
- **Dependências:** ACC-112, ACC-122, ACC-132, ACC-133.
- **Subtasks:** (a) DTO e validação; (b) snapshot; (c) dispatch; (d) mostrar status inicial.
- **Aceite:** Projeto/agent inválido ou capability incompatível bloqueia start; input/instruções ficam congelados; Task e Execution têm relação e estado coerentes; request repetido idempotente conforme chave documentada.

### ACC-135 — Publicar eventos duráveis e monitorar Execution

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** L; **Paralelo:** FE e API em trilhos separados depois do envelope congelado.
- **Descrição:** Read API paginada e WebSocket para eventos; UI recupera histórico/reconecta por cursor.
- **Contexto técnico:** Persistir antes de publicar; sequence de PostgreSQL; dedupe e gap explícitos.
- **Arquivos/módulos:** AgentEvents API/gateway, frontend Execution Monitor, shared schemas.
- **Dependências:** ACC-101, ACC-132, ACC-134.
- **Subtasks:** (a) endpoint snapshot/history; (b) auth/subscription; (c) publish persisted events; (d) UI status/timeline/reconnect.
- **Aceite:** Após reload usuário vê estado e histórico; reconnect com cursor não duplica eventos; paginação ordena por sequence; gap detectável; estado terminal aparece mesmo se evento WebSocket foi perdido.

### ACC-136 — Cancelar e reconciliar execução local

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** M; **Paralelo:** Não, segue ACC-135.
- **Descrição:** Expor cancel/interrupt idempotente e resolver condição de corrida com completion/failure.
- **Contexto técnico:** Provider pode não suportar interrupt; Runtime ainda deve ter política de encerramento de processo.
- **Arquivos/módulos:** Executions API/domain, worker, adapter/runtime ports, UI controls.
- **Dependências:** ACC-131, ACC-132, ACC-133, ACC-135.
- **Subtasks:** (a) autorização; (b) cancel request/ack; (c) race resolution; (d) capability-aware UI.
- **Aceite:** Cancel repetido é idempotente; UI diferencia pedido de cancelamento de estado terminal; sem interrupt provider não há falso sucesso; após restart estado incerto é reconciliado sem relaunch.

## E4 — Orquestração, revisão e operação

### ACC-140 — Validar DAG e reservar concorrência atomicamente

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** L; **Paralelo:** Sim com ACC-141 após ACC-112.
- **Descrição:** Persistir plano DAG, despachar tarefas elegíveis e respeitar limites Agent/runtime/provider.
- **Contexto técnico:** Three-task parallel acceptance; fairness e falha parcial explícitas.
- **Arquivos/módulos:** Orchestration, Tasks, Execution claim, Prisma locking.
- **Dependências:** ACC-112, ACC-132, ACC-136.
- **Subtasks:** (a) persistir plano/policy; (b) lock/reservation; (c) release em terminal; (d) cancel/failure propagation.
- **Aceite:** Ciclo rejeitado; dependente não inicia antes do predecessor; três independentes rodam em paralelo sem limite excedido; redelivery não duplica reserva; falha parcial segue policy persistida.

### ACC-141 — Implementar revisão de diff e integração manual

- **Tipo:** Story; **Prioridade:** P0; **Complexidade:** M; **Paralelo:** Sim com ACC-140.
- **Descrição:** Exibir arquivos/diff/branch e permitir decisão manual de integrar ou descartar workspace.
- **Contexto técnico:** Não fazer merge automático implícito; proteger contra diff/path sensível.
- **Arquivos/módulos:** Workspace diff API, frontend review, Git runtime.
- **Dependências:** ACC-130, ACC-135.
- **Subtasks:** (a) diff/read API; (b) viewer acessível; (c) integração manual; (d) discard com ownership.
- **Aceite:** Usuário vê branch/base e arquivos alterados; diff não revela arquivo fora do workspace; integração é ação explícita; descarte verifica owner/estado.

### ACC-142 — Implementar aprovação exata para ações elevadas

- **Tipo:** Story; **Prioridade:** P1; **Complexidade:** L; **Paralelo:** Não, exige protocolo estável.
- **Descrição:** Aprovar/rejeitar payload versionado/hash antes de runtime executar ação protegida.
- **Contexto técnico:** Provider approval event é sinal, não autoridade; `ELEVATED` fica desabilitado até completar esta tarefa.
- **Arquivos/módulos:** Approvals, Execution worker, runtime policy, UI approvals.
- **Dependências:** ACC-101, ACC-132, ACC-136.
- **Subtasks:** (a) hash canonicalizado; (b) pause/interposition; (c) expiry/decision authorization; (d) stale payload handling.
- **Aceite:** Payload alterado invalida aprovação; decisão é autenticada, auditável e idempotente; rejeição/expiry não executa; UI mostra payload e estado; teste confirma que runtime bloqueia antes da ação.

### ACC-150 — Provisionar worker remoto autenticado

- **Tipo:** Story; **Prioridade:** P1; **Complexidade:** XL; **Paralelo:** Sim com ACC-151 após ACC-132 estável.
- **Descrição:** Registrar worker de conexão de saída, heartbeat, leases, revogação e autorização por execução.
- **Contexto técnico:** Remote Runtime posterior ao MVP local; sem exposição inbound do host local.
- **Arquivos/módulos:** runtime-worker, control plane registration, infra/docker.
- **Dependências:** ACC-131, ACC-132, ADR-002.
- **Subtasks:** (a) identidade; (b) canal; (c) heartbeat/lease; (d) revoke/reconnect; (e) offline reconciliation.
- **Aceite:** Worker não autorizado não recebe job; credencial revogada bloqueia comunicação; perda/retorno não duplica execução; health state reflete heartbeat atrasado.

### ACC-151 — Isolar execução remota e validar limites

- **Tipo:** Story; **Prioridade:** P1; **Complexidade:** L; **Paralelo:** Sim com ACC-150 com interface congelada.
- **Descrição:** Isolar workspace/processo remoto por execução, aplicar quotas e política de rede.
- **Contexto técnico:** Docker é opção, mas não aprovação de socket/host mounts; documentar limites do ambiente escolhido.
- **Arquivos/módulos:** runtime-worker, container config, runtime conformance tests.
- **Dependências:** ACC-130, ACC-131, ACC-150.
- **Subtasks:** (a) container lifecycle; (b) cpu/memory/pids/log cap; (c) network policy; (d) teardown seguro.
- **Aceite:** Processos concorrentes não leem/escrevem workspaces alheios; limites causam falha observável; container não recebe host home/socket; cleanup respeita ownership/retention.

### ACC-160 — Habilitar adapters Claude e Gemini por evidência

- **Tipo:** Epic; **Prioridade:** P1; **Complexidade:** XL (uma tarefa independente por provider).
- **Descrição:** Implementar adapters adicionais com matriz de capability por versão e conformidade.
- **Contexto técnico:** Fontes oficiais consultadas indicam superfícies distintas (Claude Agent SDK e Gemini CLI headless); não inferir capacidades equivalentes.
- **Arquivos/módulos:** `providers/claude`, `providers/gemini`, evidence matrix, conformance suite.
- **Dependências:** ACC-101, ACC-121, ACC-133, ACC-136.
- **Subtasks:** (a) ACC-160A spike/adapter Claude (M/L); (b) ACC-160B spike/adapter Gemini (M/L); (c) smoke/conformance de cada; (d) UI capability matrix.
- **Aceite:** Cada integração passa cenário mínimo/erros; documentação registra fonte oficial + versão + modo; unsupported resume/interrupt/approval permanece desabilitado; não altera domínio para simular paridade.
- **Paralelo:** ACC-160A e ACC-160B podem rodar em paralelo em pastas isoladas após ACC-101; changes no pacote compartilhado precisam de coordenação.

## Sequência recomendada

1. ACC-101 → ACC-102 → ACC-110.
2. Em paralelo: ACC-111/ACC-112 e definição de ownership/ferramentas; ACC-120/ACC-121 depois de base de dados.
3. ACC-122 → ACC-130 + ACC-131 (paralelos) → ACC-132 → ACC-133 → ACC-134.
4. ACC-135 → ACC-136; em trilho independente ACC-140 e ACC-141 quando dependências atendidas.
5. Fechar fluxo local completo antes de ACC-150/151 e ACC-160.

## Paralelismo inicial recomendado

- **Primeira onda pós-contrato:** database schema/regras (ACC-111/112), Projects (ACC-120) e Provider registry (ACC-121) em ownership de arquivos separados.
- **Segunda onda:** runtime/worktree (ACC-130/131), UI Projects/Agents (subtasks de ACC-120/122) e QA de domínio/segurança, desde que contracts estejam congelados.
- **Não paralelizar:** ACC-101 com implementação de consumers; alterações compartilhadas no schema/contrato; ACC-132 com outro dono de Execution persistence; start do provider antes de runtime e persistência.

## Definition of Done global

Uma tarefa só está concluída quando seus critérios são provados, módulo consumidor está integrado, testes relevantes de domínio/contrato/integração foram executados, nenhum secret aparece em resposta/log, documentação/telemetria foi atualizada e a alteração está pronta para revisão. Documento criado sem comportamento validado não conclui tarefa de produto. Merge, push e deploy seguem autorização/processo próprio.
