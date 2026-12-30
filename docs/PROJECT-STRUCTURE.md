# Project Structure Rules

agent-command-center/
│
├── apps/
│ ├── web/
│ │ ├── src/
│ │ │ ├── app/
│ │ │ ├── components/
│ │ │ ├── features/
│ │ │ ├── hooks/
│ │ │ ├── services/
│ │ │ └── stores/
│ │ └── package.json
│ │
│ ├── api/
│ │ ├── src/
│ │ │ ├── modules/
│ │ │ ├── infrastructure/
│ │ │ └── shared/
│ │ └── package.json
│ │
│ └── runtime-worker/
│ ├── src/
│ └── package.json
│
├── packages/
│ ├── agent-contracts/
│ ├── shared-types/
│ ├── ui/
│ └── config/
│
├── providers/
│ ├── codex/
│ ├── claude/
│ └── gemini/
│
├── infrastructure/
│ ├── docker/
│ └── database/
│
├── docs/
├── AGENTS.md
├── package.json
└── pnpm-workspace.yaml

## Frontend

- Utilizar arquitetura orientada a features.
- Componentes compartilhados ficam em components.
- Não acessar APIs diretamente dentro dos componentes.
- Utilizar services para comunicação HTTP.
- Manter contratos compartilhados em packages.

## Backend

- Utilizar módulos NestJS por domínio.
- Controllers devem ser responsáveis por HTTP.
- Regras de negócio ficam nos services.
- Providers externos devem ser acessados
  através de adapters.
- Não importar diretamente implementações
  de provedores em módulos de domínio.

## Shared Packages

- Não devem depender de apps.
- Devem ser reutilizáveis.
- Não podem conter regras específicas de interface.
