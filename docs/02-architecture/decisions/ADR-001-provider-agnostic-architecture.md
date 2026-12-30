# ADR-001: Provider-Agnostic Architecture

- **Status:** Aceita para MVP
- **Data:** 2026-12-30

## Contexto

O produto coordena providers distintos, com integrações, sessões, eventos e controles diferentes. O domínio precisa evitar dependência de SDKs sem prometer capacidades iguais.

## Problema

O contrato atual exige operações que podem não existir em todos os providers (`interrupt`, retomada), usa estado de plataforma como estado nativo e não define evidência de capability.

## Alternativas consideradas

1. Um contrato comum com paridade obrigatória de funcionalidades.
2. Adapters internos com capabilities explícitas e operações opcionais/erro explícito.
3. Implementar cada provider diretamente nos módulos de domínio.

## Decisão

Adotar adapters internos e normalizar somente semânticas que a integração realmente expõe. Capabilities são declaradas por adapter/version e verificadas em conformidade. Operações indisponíveis retornam `CAPABILITY_UNSUPPORTED`. Provider-native state/session e estado/cursor persistido da plataforma ficam separados. A UI consome eventos normalizados, não SDK types nem `provider.raw`.

Cada adapter precisa registrar integração (SDK/API/CLI), versão, links de fonte oficial, capabilities testadas e limitações antes de ser habilitado.

## Consequências

- Provider novo não altera domínio central; sua evidência não implica paridade com outros.
- Contratos compartilhados exigem coordenação entre backend, runtime, persistência e UI.
- Existe custo de manutenção por versão e testes de conformidade.
- As superfícies oficiais verificadas nesta revisão são Codex platform guide, Claude Agent SDK e Gemini CLI headless; detalhes/versionamento ficam para spike de cada adapter.

## Fontes

- [OpenAI Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform)
- [Anthropic Claude Agent SDK for TypeScript](https://github.com/anthropics/claude-agent-sdk-typescript)
- [Gemini CLI headless mode](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/headless.md)
