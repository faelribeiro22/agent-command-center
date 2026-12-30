# Provider Contracts

**Versão:** 0.1 — contrato interno proposto.

Este é o contrato canônico de provider. Os contratos antigos em `docs/PROVIDER-CONTRACTS.md` são material legado; não devem ser usados para implementar adapters.

## Princípios

Provider adapter não provisiona Runtime. Não vazar tipos do SDK para o domínio. Declarar capabilities reais. Sanitizar eventos e erros. Operação não suportada retorna erro explícito, nunca sucesso simulado.

```ts
export type ProviderKey = "codex" | "claude" | "gemini";
export type ExecutionStatus =
  | "queued"
  | "starting"
  | "running"
  | "waiting_approval"
  | "completed"
  | "failed"
  | "cancelled"
  | "interrupted";

export interface ProviderCapabilities {
  streaming: boolean;
  interrupt: boolean;
  resumeSession: boolean;
  toolEvents: boolean;
  structuredOutput: boolean;
  nativeSubagents: boolean;
  modelSelection: boolean;
  supportedAutonomyModes: Array<"read_only" | "workspace_write" | "elevated">;
  limitations: string[];
}

export interface ProviderDescriptor {
  key: ProviderKey | string;
  displayName: string;
  adapterVersion: string;
  capabilities: ProviderCapabilities;
}

export interface RuntimeExecutionContext {
  executionId: string;
  workspacePath: string;
  projectPath: string;
  workingDirectory: string;
  environment: Record<string, string>;
  autonomyLevel: "read_only" | "workspace_write" | "elevated";
  timeoutMs: number;
  correlationId: string;
}

export interface AgentExecutionInput {
  prompt: string;
  systemInstructions: string;
  model?: string;
  contextFiles?: string[];
  metadata?: Record<string, unknown>;
  runtime: RuntimeExecutionContext;
}

export interface ProviderSession {
  providerSessionId: string;
  providerKey: string;
  startedAt: string;
  metadata?: Record<string, unknown>;
}

export type AgentEventType =
  | "execution.started"
  | "execution.status"
  | "message"
  | "tool.started"
  | "tool.completed"
  | "file.changed"
  | "command.started"
  | "command.completed"
  | "approval.required"
  | "execution.completed"
  | "execution.failed"
  | "execution.interrupted"
  | "provider.raw";

export interface AgentEvent<T = unknown> {
  eventId: string;
  executionId: string;
  /** Cursor nativo opcional para diagnóstico; não é a sequência persistida. */
  providerCursor?: string;
  type: AgentEventType;
  occurredAt: string;
  payload: T;
  rawEvent?: unknown; // Sanitizado.
}

export interface ProviderStatus {
  status: "starting" | "running" | "completed" | "failed" | "unknown";
  providerSessionId?: string;
  message?: string;
  updatedAt: string;
}

export interface InterruptResult {
  accepted: boolean;
  finalStatus?: ExecutionStatus;
  message?: string;
}

export interface IAgentProvider {
  readonly descriptor: ProviderDescriptor;
  validateConfiguration(): Promise<{ valid: boolean; issues: string[] }>;
  start(input: AgentExecutionInput): Promise<ProviderSession>;
  stream(
    providerSessionId: string,
    options?: { signal?: AbortSignal; afterSequence?: number },
  ): AsyncIterable<AgentEvent>;
  getStatus(providerSessionId: string): Promise<ProviderStatus>;
  interrupt?(providerSessionId: string): Promise<InterruptResult>;
  resume?(
    providerSessionId: string,
    input?: Partial<AgentExecutionInput>,
  ): Promise<ProviderSession>;
}
```

## Semântica do contrato

- `IAgentProvider` é implementado no worker junto ao runtime autorizado. `start()` prepara a invocação e usa a interface interna de processos do runtime quando o provider é CLI; providers API/SDK também executam no worker para manter credenciais fora do Control Plane. Runtime continua responsável por provisionar/confinar workspace e supervisionar processos.
- `stream()` entrega eventos nativos traduzíveis e pode terminar sem um evento terminal. O serviço de Execution normaliza, sanitiza, persiste e atribui `sequence`; replay durável é servido pelo Control Plane a partir do PostgreSQL.
- Estado nativo do provider é distinto do estado da plataforma. `unknown` ou sessão inexistente aciona reconciliação; não se mapeia automaticamente para `FAILED` ou `COMPLETED`.
- Operação opcional ou capability falsa resulta em erro normalizado `CAPABILITY_UNSUPPORTED`; nunca em sucesso simulado. Interrupt é best-effort e sua disponibilidade vem da capability, não da presença estrutural do método.
- `resumeSession` significa retomar sessão nativa. Não reabre Execution terminal. Sem suporte, retry cria outra Execution com `retryOfExecutionId`.
- `runtime.environment`, paths e credenciais nunca são enviados ao provider hospedado como conteúdo de API; o adapter só recebe referências de ambiente necessárias ao processo autorizado no worker. Env é allowlist explícita.
- `provider.raw` não é requisito para UI nem persistência. Só é retido com redaction, limite de tamanho e política de retenção definida.

## Evidência de integração

Antes de habilitar um adapter, registre versão instalada/pinada, modo (SDK/API/CLI), fonte oficial, capabilities observadas e testes de conformidade. Esta revisão encontrou superfícies oficiais diferentes: [OpenAI Codex platform guide](https://developers.openai.com/blog/codex-as-a-platform), [Anthropic Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-typescript) e [Gemini CLI headless mode](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/headless.md). Isso não prova paridade entre eles; detalhes devem ser confirmados na versão escolhida antes da implementação.

## Erros normalizados

```ts
export class ProviderError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly retryable: boolean,
    public readonly providerKey: string,
    options?: ErrorOptions,
  ) {
    super(message, options);
  }
}
```

Criar subclasses/mapeamentos para autenticação, rate limit, timeout, sessão inexistente e capability não suportada. Remover segredos das mensagens e causas serializadas.

## Adapter registry

```ts
export interface SecretResolver {
  resolve(reference: string): Promise<string>;
}
export interface ProviderAdapterConfig {
  providerKey: string;
  config: Record<string, unknown>;
  secretResolver: SecretResolver;
}
export interface ProviderFactory {
  create(config: ProviderAdapterConfig): IAgentProvider;
}
```

## Eventos normalizados

Mapear somente eventos efetivamente disponíveis: início, mensagem, ferramenta, arquivo, aprovação, conclusão e falha. Eventos específicos sem mapeamento podem ser enviados como `provider.raw`, sempre sanitizados.

## Testes de conformidade

- validar configuração;
- iniciar sessão mínima;
- consumir stream e encerrar;
- mapear sucesso e falha;
- interromper quando suportado;
- respeitar timeout/AbortSignal;
- sanitizar logs;
- declarar capabilities verdadeiras;
- tratar sessão inexistente.

**Nota:** validar o contrato contra a versão real do SDK/protocolo oficial antes de implementar cada adapter. Codex, Claude Code e Gemini CLI diferem em sessão, aprovação, streaming, subagentes e cancelamento.
