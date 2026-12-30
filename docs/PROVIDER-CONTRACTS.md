> **Legado.** O contrato canônico é [`docs/04-contracts/PROVIDER-CONTRACTS.md`](./04-contracts/PROVIDER-CONTRACTS.md). Não implementar adapters com base neste resumo antigo.

export interface IAgentProvider {
readonly id: string;

getCapabilities(): ProviderCapabilities;

start(
input: AgentExecutionInput
): Promise<ProviderSession>;

stream(
sessionId: string
): AsyncIterable<AgentEvent>;

interrupt(
sessionId: string
): Promise<void>;

getStatus(
sessionId: string
): Promise<ExecutionStatus>;
}

export interface AgentExecutionInput {
prompt: string;

workingDirectory: string;

model?: string;

instructions?: string;

permissions: AgentPermissions;
}

export interface ProviderSession {
sessionId: string;

providerId: string;

status: ExecutionStatus;
}
