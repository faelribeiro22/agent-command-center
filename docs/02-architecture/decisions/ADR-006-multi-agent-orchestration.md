# ADR-006: Multi-Agent Orchestration

- **Status:** Aceita para MVP com plano explícito
- **Data:** 2026-12-30

## Contexto

Uma solicitação pode ser dividida em subtarefas com dependências e execuções concorrentes em workspaces isolados.

## Problema

DAG, limite `maxConcurrency`, falha parcial, cancelamento e consolidação estão apenas descritos em alto nível. Não há protocolo para evitar despacho duplicado ou sobrecarga.

## Alternativas consideradas

1. Um único agente sequencial.
2. DAG explícito com despacho por dependências e concorrência limitada.
3. Scheduler dinâmico/autônomo com planejamento e replanejamento completos.

## Decisão

MVP usa plano DAG persistido e explícito, validado sem ciclos. Só Tasks READY com dependências concluídas podem ser despachadas. Reserva de capacidade ocorre atomicamente para limites de Agent e runtime. Cada subtarefa cria Execution e workspace próprios. Política de falha parcial e cancelamento de irmãos é armazenada no plano; retry é explícito e cria Execution nova. Consolidação e merge permanecem sob revisão humana.

## Consequências

- Começar com plano definido pelo usuário/orchestrator, sem scheduler sofisticado.
- Três execuções paralelas são critério de aceite, não promessa de throughput irrestrito.
- Limites globais/provider/runtime e fairness precisam de defaults configuráveis antes da concorrência.
