# Agent Command Center

## Visão

Construir uma plataforma visual para gerenciamento,
orquestração e monitoramento de agentes de IA
especializados em desenvolvimento de software.

A plataforma deverá permitir trabalhar com
diferentes provedores, incluindo Codex,
Claude Code e Gemini CLI.

O sistema deverá suportar execução local
e remota.

## Problema

Atualmente, desenvolvedores utilizam diferentes
ferramentas de IA de maneira isolada.

Isso dificulta:

- Gerenciar múltiplos agentes.
- Acompanhar execuções simultâneas.
- Distribuir tarefas.
- Visualizar alterações.
- Controlar permissões.
- Integrar resultados.

## Público-alvo

- Desenvolvedores independentes.
- Tech Leads.
- Engenheiros de software.
- Equipes de desenvolvimento que utilizam IA.

## Requisitos funcionais

RF01 - O sistema deve permitir cadastrar projetos.

RF02 - O sistema deve permitir conectar provedores.

RF03 - O sistema deve permitir criar agentes.

RF04 - O sistema deve permitir personalizar
instruções de agentes.

RF05 - O sistema deve permitir solicitar features.

RF06 - O sistema deve distribuir tarefas
entre agentes.

RF07 - O sistema deve acompanhar execuções
em tempo real.

RF08 - O sistema deve permitir execução
local e remota.

## Requisitos não funcionais

RNF01 - A comunicação de eventos deve
suportar atualização em tempo real.

RNF02 - O sistema deve preservar o histórico
de execução.

RNF03 - Agentes devem executar em ambientes
isolados.

RNF04 - Credenciais devem ser armazenadas
com segurança.

RNF05 - A arquitetura deve permitir adicionar
novos provedores sem modificar o núcleo
da aplicação.

## Critérios de produto

- Conseguir cadastrar três ou mais provedores (meta do produto; não bloqueia o primeiro vertical local).
- Criar agentes especializados.
- Executar três agentes em paralelo.
- Acompanhar logs em tempo real.
- Solicitar uma feature pelo dashboard.
- Visualizar alterações realizadas.
- Aprovar ou rejeitar uma implementação.

## Recorte de MVP

O primeiro fluxo vertical comprova um provider selecionado por evidência, execução local em worktree, persistência/replay de eventos e revisão manual. Runtime remoto e providers adicionais são etapas seguintes descritas em `docs/06-planning/ROADMAP.md` e `IMPLEMENTATION-BACKLOG.md`.
