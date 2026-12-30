# ADR-004: Modular Monolith

- **Status:** Aceita para MVP
- **Data:** 2026-12-30

## Contexto

O domínio contém Projects, Providers, Agents, Tasks, Orchestration, Executions, Runtimes, Workspaces, Events e Approvals. O MVP requer evolução rápida sem operação de vários serviços.

## Problema

Há responsabilidades e fontes de persistência conflitantes: o resumo de arquitetura cita Drizzle, enquanto o stack solicitado e o backlog apontam Prisma. A orientação do agente backend também dizia Drizzle.

## Alternativas consideradas

1. Microservices separados por contexto.
2. Monólito modular NestJS com worker separado como processo/deployable do mesmo código.
3. Monólito sem fronteiras de domínio.

## Decisão

Adotar monólito modular NestJS, com módulos e interfaces explícitos. Orchestration depende de portas de Tasks/Executions/Providers/Runtimes; domínio não importa adapter concreto. Workers podem executar o mesmo código em processo separado. PostgreSQL é persistência principal e **Prisma** é o ORM/schema do MVP, escolhido para alinhar com o stack solicitado. Redis/BullMQ é transporte de jobs.

## Consequências

- Atualizar referências Drizzle (incluindo instrução do agente backend); migrar ORM depois exige ADR.
- Não criar serviços distribuídos por antecipação.
- Propriedade de tabelas e transações fica no módulo dono; contratos de fronteira são compartilhados e revisados antes de alteração.
