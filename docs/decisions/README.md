# Decisões arquiteturais publicáveis

## ADR-001 — Conectores independentes

**Decisão:** cada origem implementa um contrato comum e pode falhar isoladamente.

**Motivo:** reduzir acoplamento e permitir evolução incremental.

## ADR-002 — Modelo canônico

**Decisão:** respostas externas são normalizadas antes das regras analíticas.

**Motivo:** impedir que particularidades de uma origem se propaguem à interface.

## ADR-003 — Histórico por fotografia de execução

**Decisão:** cada execução aprovada produz uma fotografia temporal identificável.

**Motivo:** melhorar rastreabilidade, comparação e investigação.

## ADR-004 — Portfólio sem implementação

**Decisão:** a demonstração pública contém apenas documentação e imagens sintéticas.

**Motivo:** preservar propriedade intelectual, dados e integrações privadas.
