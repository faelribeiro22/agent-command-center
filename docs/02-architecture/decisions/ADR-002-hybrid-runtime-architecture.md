# ADR-002: Hybrid Runtime Architecture

- **Status:** Aceita; runtime remoto fora do primeiro fluxo MVP
- **Data:** 2026-12-30

## Contexto

Execuções precisam acessar workspace e processo local ou remoto. O provider pode ser uma API/SDK ou CLI e necessita acesso a credenciais e contexto local autorizado.

## Problema

Os contratos não dizem onde roda o adapter, duplicam responsabilidade de invocar processo entre provider e runtime e deixam paths absolutos atravessarem a fronteira da API.

## Alternativas consideradas

1. API central executa todos os providers e comandos.
2. Adapter e Runtime rodam no worker autorizado; Control Plane agenda e persiste.
3. Cada provider vira serviço remoto independente.

## Decisão

Usar Control Plane NestJS como autoridade de domínio/persistência e workers como executores autorizados. Adapter roda junto ao worker; Runtime provisiona workspace e é o único supervisor de processo. Integrações CLI passam por Runtime `execute`; SDK/API também rodam no worker para manter credenciais fora da API central. O Control Plane só manipula IDs/handles opacos; paths ficam internos ao worker.

O primeiro fluxo vertical será local. O runtime remoto vem depois que persistência, isolamento local, streaming/replay e reconciliação estiverem demonstrados. Worker remoto deve iniciar conexão de saída autenticada e criptografada, receber autorização por execução e aplicar isolamento e quotas por execução.

## Consequências

- Contratos internos precisam separar autorização por handle do acesso a path.
- O limite de confiança é explícito, mas processo local não equivale a sandbox; permissões reais são responsabilidade do runtime.
- Suporte híbrido aumenta superfície operacional. Não bloquear arquitetura com abstrações de Kubernetes/autoscaling.
- “MVP híbrido” fica dividido: MVP inicial local, etapa posterior remota; a divergência é resolvida e registrada.
