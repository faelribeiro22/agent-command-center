# Runtime Contracts

**Versão:** 0.1 — contrato interno proposto.

Este é o contrato canônico de runtime. `docs/RUNTIME-CONTRACTS.md` é material legado e não deve divergir deste arquivo.

## Responsabilidade

Runtime administra ambiente, workspace e processos. Não escolhe Agent nem Provider. API/orchestrator envia plano validado e permissões.

```ts
export type RuntimeKind = "local" | "remote";
export type RuntimeStatus = "online" | "offline" | "degraded" | "disabled";

export interface RuntimeCapabilities {
  filesystem: boolean;
  git: boolean;
  docker: boolean;
  networkAccess: "none" | "allowlisted" | "unrestricted";
  platforms: string[];
}

export interface WorkspaceProvisionInput {
  projectId: string;
  repositoryUrl: string;
  baseBranch: string;
  workingBranch: string;
  executionId: string;
  requestedPath?: string;
}

export interface WorkspaceHandle {
  workspaceId: string;
  /** Campos abaixo são internos ao worker; nunca serializados na API pública. */
  absolutePath: string;
  projectPath: string;
  workingDirectory: string;
  branch: string;
  status: "ready";
}

export interface ProcessExecutionInput {
  executionId: string;
  command: string;
  args: string[];
  cwd: string;
  env: Record<string, string>;
  timeoutMs: number;
  autonomyLevel: "read_only" | "workspace_write" | "elevated";
  correlationId: string;
}

export interface RuntimeProcess {
  processId: string;
  pid?: number;
  startedAt: string;
}

export interface RuntimeProcessStatus {
  processId: string;
  status: "starting" | "running" | "exited" | "failed" | "killed";
  exitCode?: number;
  updatedAt: string;
}

export interface RuntimeOutputEvent {
  processId: string;
  /** Identificador/cursor interno do runtime; sequência persistida é do Control Plane. */
  runtimeCursor?: string;
  stream: "stdout" | "stderr";
  chunk: string;
  occurredAt: string;
}

export interface IAgentRuntime {
  readonly runtimeId: string;
  readonly kind: RuntimeKind;
  getStatus(): Promise<RuntimeStatus>;
  getCapabilities(): Promise<RuntimeCapabilities>;
  provisionWorkspace(input: WorkspaceProvisionInput): Promise<WorkspaceHandle>;
  execute(input: ProcessExecutionInput): Promise<RuntimeProcess>;
  streamProcess(processId: string): AsyncIterable<RuntimeOutputEvent>;
  getProcessStatus(processId: string): Promise<RuntimeProcessStatus>;
  terminate(processId: string, signal?: "SIGTERM" | "SIGKILL"): Promise<void>;
  destroyWorkspace(workspaceId: string): Promise<void>;
}
```

## Ownership, idempotência e segurança operacional

- O Control Plane autoriza por `workspaceId` e `executionId`; o runtime resolve paths internamente e valida ownership, projeto, canonicalização e symlinks antes de cada operação. Paths absolutos nunca são aceitos de clientes.
- Provisionar workspace e iniciar processo recebem chave idempotente ligada à Execution. Branch/path exclusivos são determinísticos ou gerados pelo runtime; colisões não reutilizam workspace alheio.
- O runtime é o único executor de processos. Provider adapter descreve/invoca integração; para CLI, o worker inicia o CLI por `execute(command,args)` sem shell. Não há segundo caminho de execução que contorne timeout, quotas ou auditoria.
- `env` é produzido por allowlist no worker; credenciais são resolvidas no worker e não persistidas em snapshots/eventos. `requestedPath` é ignorado ou rejeitado se escapar das raízes autorizadas.
- `READ_ONLY` precisa de mecanismo de filesystem efetivo, não apenas instrução ao modelo. `WORKSPACE_WRITE` limita escrita ao workspace. `ELEVATED` fica indisponível no MVP.
- Limites obrigatórios configuráveis: timeout, CPU, memória, processos e bytes de stdout/stderr; saída truncada recebe marcador e motivo de término observável. Política de rede é aplicada no runtime remoto.
- Processos e workspaces carregam ownership e lease; `terminate`/destroy são idempotentes. Após restart, o reconciliador busca processo pelo identificador do runtime ou marca estado incerto, sem start duplicado automático.
- Worktree não é barreira de segurança. Runtime remoto deverá usar isolamento de execução (container ou sandbox equivalente), sem Docker socket/host home e com identidade revogável por worker.

## Segurança

- Validar `cwd` dentro do workspace autorizado.
- Preferir spawn com `command` + `args`, sem shell.
- Aplicar timeout, CPU/memória/processos e limite de saída.
- Construir allowlist de variáveis de ambiente.
- Não montar diretórios pessoais, Docker socket ou credenciais do host sem aprovação.
- Worker remoto usa conexão de saída autenticada e criptografada.
- `terminate` idempotente; limpeza verifica ownership, estado e retenção.
- Logs nunca contêm secrets.

## Local e Remote

**LocalRuntime:** executa no host/WSL configurado, acessando somente repositórios autorizados. Não presumir equivalência de paths Windows/WSL.

**RemoteRuntime:** worker Linux isolado, idealmente container por execução; heartbeat, autenticação, limites de recursos e reconciliação após desconexão.

## Testes de conformidade

Provisionamento e branch; path traversal; stdout/stderr; encerramento; timeout; isolamento concorrente; perda de rede/reconexão; limpeza segura.
