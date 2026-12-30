# Roadmap — Agent Command Center

**Versão:** 0.2 | **Estratégia:** fluxo local vertical primeiro; arquitetura preparada para runtime híbrido.

## Objetivo do MVP

Conectar projeto Git, configurar agents/providers, solicitar feature, executar tarefas paralelas em workspaces isolados e revisar alterações. O runtime remoto é uma fase posterior ao fluxo local comprovado, conforme ADR-002.

## Fora do escopo inicial

Marketplace, billing, Kubernetes, autoscaling, scheduler sofisticado, colaboração multiusuário avançada e merge automático sem revisão.

## F0 — Especificação e decisões

- Aprovar Domain Model e contratos.
- ADRs: provider-agnostic, runtime híbrido, workspace por execução, persistência de eventos.
- Threat model inicial.
  **Aceite:** responsabilidades, estados, capabilities e limites definidos.

## F1 — Fundação

- Monorepo pnpm + vite+; React/Vite; NestJS modular.
- PostgreSQL/Prisma; Redis/BullMQ. Prisma é a escolha do MVP, alinhada ao stack solicitado; `backend.toml` foi divergente e deve seguir essa decisão.
- Configuração, logging, health checks, migrations, seed.
- CRUD de Projects.
  **Aceite:** migrations limpas, CRUD funcional, lint/typecheck/testes no CI.

## F2 — Providers e Agents

- Provider registry/factory e capabilities.
- CRUD de Agents, instruções, provider/modelo.
- Secret references.
- Primeiro adapter: um provider selecionado após spike de compatibilidade com versão/mode registrados; Codex é candidato, não pressuposto de capability.
- Testes de conformidade.
  **Aceite:** cadastrar Agent, validar provider, exibir capabilities e não retornar secrets.

## F3 — Local Execution Engine

- LocalRuntime e Git worktree por execução.
- Worker de processos; start/stream/status/interrupt.
- Persistir Execution e AgentEvent.
- Timeout, limite de logs e recuperação.
- Execution Monitor na UI.
  **Aceite:** executar tarefa local, acompanhar eventos, interromper e manter histórico após reinício.

## F4 — Orquestração multiagente

- Plano, subtarefas e DAG de dependências.
- Delegação, limite de concorrência e execução paralela.
- Consolidação e retry explícito.
  **Aceite:** pelo menos três subtarefas paralelas, dependências respeitadas e ciclos bloqueados.

## F5 — Review e aprovação

- Diff por workspace, arquivos alterados e resultados de testes.
- Aprovação/rejeição e políticas de ações elevadas.
- Integração manual de branches.
  **Aceite:** usuário revisa alterações; aprovação vinculada ao payload exato; sem merge automático implícito.

## F6 — Remote Runtime

- Worker Linux e isolamento por execução (Docker é opção inicial a validar).
- Registro, heartbeat e canal autenticado.
- Seleção manual local/remoto.
- Limites, isolamento, reconexão e reconciliação.
  **Aceite:** mesma tarefa executável remotamente; worker offline detectado; workspaces isolados.

## F7 — Providers adicionais e hardening

- Adapters Claude e Gemini.
- Matriz de capabilities verificada.
- Observabilidade, tracing, threat-model review e documentação.
  **Aceite:** novos providers adicionados sem alterar o domínio central; limitações visíveis na UI.

## Backlog resumido

| ID      | História                            | Prioridade |
| ------- | ----------------------------------- | ---------- |
| ACC-001 | Cadastrar projeto Git               | P0         |
| ACC-002 | Cadastrar provider/secret reference | P0         |
| ACC-003 | Criar e editar Agent                | P0         |
| ACC-004 | Provisionar worktree por execução   | P0         |
| ACC-005 | Iniciar execução local              | P0         |
| ACC-006 | Transmitir eventos em tempo real    | P0         |
| ACC-007 | Interromper execução                | P0         |
| ACC-008 | Criar Task e subtarefas             | P0         |
| ACC-009 | Executar três agentes em paralelo   | P0         |
| ACC-010 | Exibir diff e aprovar integração    | P0         |
| ACC-011 | Provisionar worker remoto           | P1         |
| ACC-012 | Adapter Claude                      | P1         |
| ACC-013 | Adapter Gemini                      | P1         |
| ACC-014 | Workflow visual React Flow          | P2         |
| ACC-015 | Métricas de custo/tokens            | P2         |

## Primeiro fluxo vertical

`Project → Agent → Task → Workspace → Codex Provider → Execution Events → Diff → Human Review`.

Estabilize esse fluxo local antes de expandir providers e runtime remoto.

# Definition of Done

Uma tarefa somente pode ser considerada
concluída quando:

1. Todos os critérios de aceite forem atendidos.
2. O código respeitar a arquitetura definida.
3. O TypeScript não apresentar erros.
4. Os testes relevantes passarem.
5. Não existirem credenciais expostas.
6. A documentação necessária estiver atualizada.
7. As alterações estiverem disponíveis
   para revisão.

O backlog técnico executável, com decomposição, dependências e critérios verificáveis, está em [IMPLEMENTATION-BACKLOG.md](./IMPLEMENTATION-BACKLOG.md). Estratégia de colaboração está em [AGENT-EXECUTION-STRATEGY.md](./AGENT-EXECUTION-STRATEGY.md). Riscos estão em [TECHNICAL-RISKS.md](../02-architecture/TECHNICAL-RISKS.md).
