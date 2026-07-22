# Fluxo do sistema

## Sequência principal

```mermaid
sequenceDiagram
    participant S as Agendador
    participant O as Orquestrador
    participant C as Conectores
    participant V as Validador
    participant H as Histórico
    participant A as Inteligência comercial
    participant U as Usuário

    S->>O: Inicia execução
    O->>O: Valida catálogo e parâmetros
    O->>C: Distribui consultas autorizadas
    C-->>O: Retorna observações e status
    O->>V: Normaliza e valida resultados
    V-->>O: Entrega registros aprovados
    O->>H: Registra fotografia da execução
    H->>A: Atualiza indicadores
    A-->>U: Exibe painel, ranking e alertas
```

## Estados de uma execução

```mermaid
stateDiagram-v2
    [*] --> Preparando
    Preparando --> Coletando
    Coletando --> Validando
    Validando --> Consolidando
    Consolidando --> Publicando
    Publicando --> Concluída
    Preparando --> Falhou
    Coletando --> Parcial
    Validando --> Parcial
    Parcial --> Consolidando
    Falhou --> [*]
    Concluída --> [*]
```

## Tratamento de falhas

Uma falha de conector gera um status explícito e não invalida automaticamente resultados independentes. A consolidação verifica presença, formato e volume mínimo antes de atualizar as visões analíticas.
