# ADR-005: Execution Lifecycle and Event Persistence

- **Status:** Aceita para MVP
- **Data:** 2026-12-30

## Contexto

Execuções podem sobreviver a reinício da API/worker e conexões de monitor podem cair. BullMQ pode redeliver jobs; provider streams podem ser nativos e não duráveis.

## Problema

Estado da execução e evento podem divergir, duplicar ou desaparecer. O contrato atual deixa sequência opcional e não define replay, lease ou semântica de start idempotente.

## Alternativas consideradas

1. Redis como fonte de verdade e eventos efêmeros.
2. PostgreSQL como fonte de verdade e fila como transporte.
3. Event sourcing completo para todos os agregados.

## Decisão

PostgreSQL mantém estado atual, snapshots e AgentEvents append-only. Despacho usa padrão outbox (ou protocolo equivalente transacional documentado) para não perder job entre commit e enqueue. Worker reclama Execution com lease/owner e chave idempotente; redelivery não inicia processo duplicado. Eventos são sanitizados e persistidos com `sequence` monotônico atribuído pelo Control Plane sob unicidade `(executionId, sequence)`. WebSocket avisa eventos persistidos e cliente retoma por cursor sequence.

Reconciliação encontra execuções em STARTING/RUNNING sem lease/processo verificável e as marca incertas/INTERRUPTED quando não for possível confirmar. Retry cria nova Execution; terminal não volta a executar. Política de retenção e payload/raw event precisa ser explícita.

## Consequências

- Transações, outbox, leases e deduplicação são trabalho P0.
- Replay de UI funciona mesmo que provider não suporte replay.
- Pode haver estado “incerto”; não presumir sucesso após queda.
