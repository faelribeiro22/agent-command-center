# ADR-003: Git Worktree Isolation

- **Status:** Aceita para execução de escrita
- **Data:** 2026-12-30

## Contexto

Agentes paralelos precisam trabalhar no mesmo repositório sem sobrescrever arquivos ou branches de outros agentes.

## Problema

O requisito “um workspace por Execution” não detalha base commit, ownership, colisão, concorrência ou limpeza. Worktree Git não limita comandos nem acesso ao host.

## Alternativas consideradas

1. Compartilhar checkout e coordenar por convenção.
2. Worktree isolado por Execution, com branch exclusiva.
3. Clone completo por Execution.

## Decisão

Cada Execution de escrita recebe um git worktree exclusivo criado de um commit base imutável e branch exclusiva. Provisionamento é idempotente, ownership é validado por runtime, concorrência de branch/path é serializada e falha parcial limpa apenas recursos pertencentes àquela execução. Repositório sujo no checkout de origem não deve ser incorporado implicitamente.

Worktree é isolamento de alterações Git; confinamento de processo, filesystem e rede depende do runtime. A revisão/diff precede integração manual.

## Consequências

- Persistir commit base, branch, owner e estado de limpeza para auditoria/reconciliação.
- Implementar diff/cleanup e política de retenção.
- Evitar merge automático no MVP.
