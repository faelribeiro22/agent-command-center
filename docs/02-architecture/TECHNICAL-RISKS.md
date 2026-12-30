# Technical Risks — Agent Command Center

**Revisão:** 2026-12-30. Probabilidade e impacto são estimativas qualitativas para o MVP.

| ID   | Risco                                                                                         | Probabilidade | Impacto | Mitigação / evidência de aceite                                                                                                                   |
| ---- | --------------------------------------------------------------------------------------------- | ------------: | ------: | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-01 | Capabilities e semântica variam por versão/provider; normalização promete recurso inexistente |          Alta |    Alto | Pin/versionar integração, matriz capability por adapter, testes de conformidade e erro explícito para suporte ausente                             |
| R-02 | Comandos ou autonomia do agente executam ação fora do escopo                                  |         Média | Crítico | Runtime único para processo, spawn sem shell, política de comandos, timeout/quotas, aprovação para ações elevadas; `ELEVATED` desabilitado no MVP |
| R-03 | Credenciais vazam por env, erro, stdout/stderr, raw event ou snapshot                         |         Média | Crítico | Resolver no worker, allowlist, redaction antes de persistir, limites, canary tests e zero secret em API/log/snapshot                              |
| R-04 | Path traversal/symlink/cwd adulterado escapa do workspace                                     |         Média | Crítico | Paths internos resolvidos pelo runtime, canonicalização a cada operação, ownership por IDs, symlink tests e nenhuma path pública                  |
| R-05 | Worktree é confundido com sandbox e processo acessa host/rede                                 |          Alta |    Alto | Documentar fronteira; runtime remoto isolado por execução, sem home/socket do host, restrição de rede e limites aplicados                         |
| R-06 | Processo órfão, start duplicado ou estado divergente após falha                               |         Média | Crítico | Outbox, idempotency key, lease/owner, supervisor persistente e reconciliação; nunca retry automático sem evidência segura                         |
| R-07 | Worker remoto perde conexão/heartbeat durante execução e resultado fica incerto               |         Média |    Alto | Lease/heartbeat, reconnect autenticado, revogação de identidade, estado INTERRUPTED/incerto e reconciliação testada                               |
| R-08 | Concorrência excede limite, disputa branch/worktree ou causa starvation                       |         Média |    Alto | Reserva atômica por Agent/runtime, chaves únicas, limite global, fairness mínima e teste de 3 execuções paralelas                                 |
| R-09 | Replay/event stream perde ou duplica eventos após reconnect                                   |          Alta |    Alto | Persistir antes de publicar, sequence do Control Plane, cursor, unicidade e teste de disconnect/replay/gap                                        |
| R-10 | Logs/eventos crescem sem limite e encarecem armazenamento/execução                            |          Alta |   Médio | Limites por stream/execução, truncation marker, retenção configurável, métricas de bytes e custo; redigir política antes do lançamento            |
| R-11 | Custo e rate limits dos providers geram fila crescente ou tentativas caras                    |         Média |    Alto | Expor rate-limit como erro retryable com backoff limitado, quotas/concurrency por provider e decisão humana sobre budget hard cap                 |
| R-12 | Divergência Prisma/Drizzle ou duplicação de contrato produz implementação incompatível        |         Média |    Alto | Prisma definido pelo ADR-004; contratos canônicos em `docs/04-contracts`; revisão coordenada e checagem de referências antigas                    |
| R-13 | Aprovação apenas visual não impede ação diferente da aprovada                                 |         Média | Crítico | Hash/version do payload, interposição no runtime, decisão vinculada ao payload exato e expiração; provider event nunca é autoridade               |
| R-14 | Retenção de prompts/diffs/eventos expõe código ou dados sensíveis                             |         Média |    Alto | Política de retenção/acesso/auditoria pendente antes de multiusuário; raw provider event off por padrão                                           |

## Decisões que precisam de responsável humano

1. Política de retenção e acesso para prompts, mensagens, diffs e eventos (R-10, R-14).
2. Budget cap e comportamento diante de rate limit/custo de provider (R-11).
3. Se o primeiro MVP utilizável exige runtime remoto; ADR-002 recomenda concluir primeiro o vertical local.
4. Limite de confiança e plataforma oficialmente suportada para runtime local (Linux/WSL/macOS/Windows).
5. Critério de aprovação humana para comandos de risco e se haverá qualquer `ELEVATED` fora do MVP.
