# Domain Model — Agent Command Center

**Versão:** 0.1 | **Status:** proposta para MVP

## Princípios

- Agent é configuração reutilizável; Execution é uma tentativa concreta.
- Provider é o motor de IA; Runtime é o ambiente de execução.
- Task representa trabalho solicitado; pode gerar subtarefas e várias execuções.
- Cada execução que altera código usa workspace isolado.
- Eventos são append-only, ordenados e sanitizados.
- Capabilities variam por provider; não presumir paridade.
- Operações de risco exigem aprovação explícita.

## Contextos

| Contexto      | Responsabilidade                                   |
| ------------- | -------------------------------------------------- |
| Projects      | Repositórios e configurações                       |
| Providers     | Adapters, capabilities e referências a credenciais |
| Agents        | Papéis, instruções, provider/modelo padrão         |
| Tasks         | Solicitações, subtarefas, critérios e dependências |
| Orchestration | Plano, delegação, paralelismo                      |
| Executions    | Ciclo de vida das sessões                          |
| Runtimes      | Ambientes local/remoto                             |
| Workspaces    | Worktrees e isolamento                             |
| Events        | Histórico de eventos                               |
| Approvals     | Aprovação humana                                   |

## Entidades

### Project

`id: UUID`, `name`, `description?`, `repositoryUrl`, `defaultBranch`, `localPath?`, `status: ACTIVE|ARCHIVED`, `settings: JSON`, `createdAt`, `updatedAt`.
Possui Tasks, Workspaces e Agents associados. `localPath` só é interpretado pelo runtime local autorizado.

### Provider

`id`, `key` (único: `codex`, `claude`, `gemini`), `displayName`, `adapterVersion`, `status: ENABLED|DISABLED|ERROR`, `capabilities: JSON`, `config: JSON`, `secretRef?`, timestamps.
Capabilities iniciais: `streaming`, `interrupt`, `resumeSession`, `toolEvents`, `structuredOutput`, `nativeSubagents`, `modelSelection`. Cada adapter declara suporte real e limitações.

### Runtime

`id`, `key` (único), `kind: LOCAL|REMOTE`, `displayName`, `status: ONLINE|OFFLINE|DEGRADED|DISABLED`, `endpoint?`, `capabilities: JSON`, `config: JSON`, `lastHeartbeatAt?`, timestamps.
Runtime remoto deve autenticar-se por conexão de saída com o Control Plane.

### Agent

`id`, `projectId?` (null = global), `name`, `key`, `description`, `role`, `instructions`, `providerId`, `model?`, `enabled`, `autonomyLevel: READ_ONLY|WORKSPACE_WRITE|ELEVATED`, `maxConcurrency`, `metadata: JSON`, timestamps.
Mudanças de instrução devem gerar versão/snapshot imutável associado à Execution.

### Task

`id`, `projectId`, `parentTaskId?`, `title`, `description`, `acceptanceCriteria`, `status: DRAFT|READY|BLOCKED|IN_PROGRESS|REVIEW|DONE|FAILED|CANCELLED`, `priority: LOW|NORMAL|HIGH|URGENT`, `createdBy: USER|ORCHESTRATOR`, `assignedAgentId?`, timestamps.
Dependências formam um DAG; ciclos são inválidos. Uma tarefa pai só termina quando suas subtarefas obrigatórias terminarem ou forem dispensadas explicitamente.

### TaskDependency

`id`, `taskId`, `dependsOnTaskId`, `dependencyType: BLOCKS`. Unique (`taskId`, `dependsOnTaskId`); proibir autorreferência e ciclos.

### Workspace

`id`, `projectId`, `runtimeId`, `taskId`, `executionId?`, `path`, `gitWorktreePath?`, `baseBranch`, `workingBranch`, `status: CREATING|READY|DIRTY|MERGED|DISCARDED|ERROR`, timestamps.
Cada Execution de escrita recebe workspace exclusivo. Paths remotos são opacos para a API.

### Execution

`id`, `taskId`, `agentId`, `providerId`, `runtimeId`, `workspaceId?`, `status: QUEUED|STARTING|RUNNING|WAITING_APPROVAL|COMPLETED|FAILED|CANCELLED|INTERRUPTED`, `providerSessionId?`, `inputSnapshot`, `agentInstructionSnapshot`, `startedAt?`, `finishedAt?`, `errorCode?`, `errorMessage?`, `retryOfExecutionId?`, timestamps.
Uma execução usa exatamente um Agent, Provider e Runtime. Execução terminal não volta a RUNNING; retry cria nova Execution.

### AgentEvent

`id`, `executionId`, `sequence`, `type`, `occurredAt`, `payload: JSON`, `rawEvent?: JSON`, `correlationId?`.
Unique (`executionId`, `sequence`). Nunca persistir secrets, tokens ou conteúdo sensível.
Tipos: `EXECUTION_STARTED`, `STATUS_CHANGED`, `MESSAGE`, `TOOL_STARTED`, `TOOL_COMPLETED`, `FILE_CHANGED`, `COMMAND_STARTED`, `COMMAND_COMPLETED`, `APPROVAL_REQUIRED`, `EXECUTION_COMPLETED`, `EXECUTION_FAILED`, `EXECUTION_INTERRUPTED`.

### Approval

`id`, `executionId`, `actionType`, `description`, `requestedPayload`, `status: PENDING|APPROVED|REJECTED|EXPIRED`, `requestedAt`, `decidedAt?`, `decidedBy?`, `decisionNote?`.
A aprovação vincula-se ao payload exato; alteração relevante invalida a decisão anterior.

## Relacionamentos

- Project 1:N Task, Workspace e Agent (Agent pode ser global).
- Provider 1:N Agent e Execution.
- Runtime 1:N Workspace e Execution.
- Agent 1:N Execution.
- Task 1:N Execution e 1:N subtarefas.
- Task N:N Task via TaskDependency.
- Execution 1:N AgentEvent e Approval.

## Estados e transições

Execution:

```text
QUEUED -> STARTING -> RUNNING
STARTING -> FAILED | CANCELLED
RUNNING -> WAITING_APPROVAL | COMPLETED | FAILED | CANCELLED | INTERRUPTED
WAITING_APPROVAL -> RUNNING | FAILED | CANCELLED
```

`INTERRUPTED` indica perda/interrupção externa sem confirmação de cancelamento. Reconciliador consulta provider/runtime para resolver estados incertos.

Task:

```text
DRAFT -> READY -> IN_PROGRESS -> REVIEW -> DONE
READY -> BLOCKED -> READY
IN_PROGRESS -> FAILED | CANCELLED
FAILED -> READY (retry explícito)
```

## Invariantes

1. Provider e Runtime disponíveis antes do start.
2. Agent habilitado e autorizado para o Project.
3. Capabilities exigidas pela Task devem ser suportadas.
4. Workspace de escrita isolado por Execution.
5. Dependências bloqueadoras concluídas antes do despacho.
6. DAG sem ciclos.
7. Sequência de eventos monotônica por Execution.
8. Execução terminal imutável; retry cria nova execução.
9. Aprovação só autoriza ação/payload aprovado.
10. Secrets são referenciados, nunca copiados para snapshots/eventos.

## Decisões MVP

PostgreSQL como fonte de verdade; Redis/BullMQ para fila; monólito modular NestJS + worker; seleção manual de runtime; plano explícito em DAG; sem scheduler sofisticado.

### Esclarecimentos arquiteturais para implementação

- A fonte canônica deste modelo é este arquivo; tipos de SDK/provider são convertidos para os tipos internos por adapters.
- O Control Plane não recebe paths absolutos do runtime. Paths são referências internas do worker e não aparecem em REST, WebSocket ou logs.
- Uma Execution congela provider, versão do adapter, runtime, modelo, capabilities observadas e snapshots de entrada/instruções. Provider nativo não é obrigado a oferecer sessão retomável.
- PostgreSQL é a fonte de verdade para estado e eventos. Redis/BullMQ apenas entrega trabalho; despacho e consumo precisam ser idempotentes e reconciliáveis.
- `AgentEvent.sequence` é atribuído pelo serviço de persistência, monotônico por Execution. Cursor de replay da UI é esse sequence, não um cursor do provider.
- Um Workspace de escrita tem ownership de uma única Execution, provisionamento idempotente e base commit imutável. Worktrees isolam arquivos/branches, não são sandbox de processo.
- Orchestration coordena Tasks/Executions por interfaces; não importa adapters concretos. Um processo worker separado pode executar módulos do mesmo monólito modular.
- MVP vertical usa runtime local e um provider comprovado. Runtime remoto fica após o fluxo local estável; a fronteira híbrida permanece parte da arquitetura desde o início.

### Transições e invariantes adicionais

- `Execution` só pode ser reclamada por um worker com lease vigente; redelivery não inicia um segundo processo para a mesma Execution.
- `CANCELLED` só é final após confirmação do supervisor ou reconciliação; perda de conexão vira estado incerto/`INTERRUPTED`, nunca sucesso presumido.
- `Task` passa a `BLOCKED` quando uma dependência obrigatória não está concluída; só fica `READY` após validação transacional do DAG e das dependências.
- Falha de subtarefa não conclui a tarefa pai. A política de continuar, cancelar irmãos ou liberar retry é explícita no plano.
- `READ_ONLY` restringe escrita no runtime; `WORKSPACE_WRITE` confina escrita ao workspace; `ELEVATED` é desabilitado no MVP até haver política e aprovação implementadas.
