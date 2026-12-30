# Agent Execution Strategy

## Regras de coordenação

- Um agente executor é dono de uma tarefa e de seus arquivos/módulos listados no backlog.
- Um agente architect coordena contratos compartilhados, decide dependências e consolida divergências; não duplica implementação atribuída a outro agente.
- Não editar em paralelo `packages/agent-contracts`, schema Prisma, eventos persistidos ou API pública. Proposta de mudança inclui consumidores afetados (adapter, worker/runtime, banco, API, UI) e recebe revisão antes da implementação.
- Cada tarefa tem branch dedicada derivada da base acordada. Usar Git Worktree para checkouts de agentes; uma worktree de implementação por tarefa isolada. Worktrees de produto criadas pela aplicação não substituem worktrees de desenvolvimento.

## Responsabilidades e limites

| Papel          | Responsabilidade                                                  | Limite                                                                             |
| -------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| architect      | ADRs, domínio, contratos, dependências, resolução de divergências | Não implementa adapter/runtime sem tarefa atribuída; aprova alterações de contrato |
| backend        | API NestJS, regras, Prisma, outbox, Execution e event persistence | Não altera frontend nem contrato compartilhado unilateralmente                     |
| database       | schema, índices, constraints e migration design Prisma/PostgreSQL | Coordena com backend antes de migrations; não muda consumidores de API             |
| infrastructure | Local/Remote Runtime, worker, worktrees, processo e isolamento    | Não altera schema/event contract sem coordenação; sem deploy/limpeza destrutiva    |
| frontend       | telas, monitor, replay, estados de capability, approvals e diff   | Consome contratos publicados; não inventa payload nem altera backend               |
| qa             | testes de unidade/integração/contrato/E2E, segurança e regressão  | Não mascara falhas nem muda código produtivo sem tarefa/coordenação                |

## Fronteiras de módulo

```text
Web UI -> REST/WebSocket API -> módulos de domínio (Projects, Providers, Agents,
Tasks, Orchestration, Executions, Approvals)
                               -> ports -> provider adapters / runtime worker
Executions -> PostgreSQL (estado + eventos + outbox) -> BullMQ (entrega)
```

Orchestration coordena por interfaces; não conhece SDKs. Runtime é dono de processo/workspace. Execution é dona de lifecycle e eventos normalizados. UI não consome eventos nativos como fonte funcional.

## Dependências e paralelismo

- **Fase de contrato:** arquitetura estabiliza estados, event envelope, security boundary e schema. QA e frontend podem propor cenários/telas em paralelo, sem gravar contrato compartilhado.
- **Depois da decisão de contrato:** database prepara schema/outbox; backend implementa domínio/API; infrastructure implementa runtime/worktree; QA implementa testes de domínio/segurança. Esses trilhos podem andar em paralelo se interfaces congeladas e arquivos separados.
- **Integração vertical:** worker lifecycle só começa após persistência + runtime ports. UI monitor depende de read API/cursor. Diff depende de workspace/status APIs. Approvals dependem de payload/hash protocol.
- **Remoto e adapters adicionais:** aguardam o fluxo local, contrato de reconciliação e matriz de evidence do provider.

## Git, integração e conflitos

1. Criar branch curta e worktree por tarefa; não trabalhar/commitar em `main`.
2. Nome: `work/<ID>-<slug>`. Commits devem conter só a fatia atribuída.
3. Atualizar branch com a base de integração acordada antes do review; resolver conflitos com o dono de cada arquivo e reportar conflito sem apagar trabalho de outro agente.
4. Abrir alteração revisável com resumo, critérios de aceite, arquivos, comandos/evidência e riscos. Merge só pelo fluxo aprovado pelo usuário/repositório.
5. Uma mudança de contrato exige nota de impacto cruzado e atualização versionada da documentação antes de consumidores em paralelo.

## Revisão e conclusão

O reviewer verifica ownership, critérios de aceite, fronteiras, autorização, idempotência e compatibilidade. QA identifica mocks/doubles versus integração real. Tarefa concluída significa critérios verificáveis atendidos, testes relevantes executados quando implementação ocorrer, documentação atualizada, segredos ausentes e evidência reproduzível anexada. Trabalho apenas documentado não prova feature pronta.

Branches/worktrees, push, merge e deployment seguem as regras do repositório; esta estratégia não autoriza publicação ou merge.
