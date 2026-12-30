# Architecture

Este resumo é mantido como índice. Decisões normativas estão em `docs/02-architecture/decisions/`; contratos canônicos em `docs/04-contracts/`; modelo em `docs/03-domain/DOMAIN-MODEL.md`.

## Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- React Flow

## Backend

- NestJS
- TypeScript
- Prisma (decisão MVP; ver ADR-004)
- PostgreSQL
- Redis
- BullMQ
- Docker

## Communication

- REST API
- Socket.IO

## Monorepo

- Vite+ toolchain
- pnpm

## Backend boundaries

- Modular monolith NestJS; módulos por domínio com dependências apontando para contratos internos.
- API/Control Plane persiste estado no PostgreSQL e agenda trabalho via outbox/worker. Redis/BullMQ é transporte, não fonte de verdade.
- Workers executam providers e runtimes autorizados; providers não provisionam workspace. Runtime é o único supervisor de processos.
- Runtime local é o primeiro alvo do fluxo vertical. Runtime remoto usa worker de conexão de saída e isolamento por execução quando entrar na fase posterior.
- REST serve comandos e snapshots; WebSocket publica eventos persistidos com cursor sequence e replay via API.

## Canonical documentation

- Provider: `docs/04-contracts/PROVIDER-CONTRACTS.md`
- Runtime: `docs/04-contracts/RUNTIME-CONTRACTS.md`
- Backlog: `docs/06-planning/IMPLEMENTATION-BACKLOG.md`
