# Arquitetura

## Visão geral

Radar Comercial utiliza uma arquitetura modular orientada a processamento. As camadas compartilham contratos de dados, não detalhes de implementação.

| Camada | Responsabilidade |
|---|---|
| Entrada | Catálogo autorizado e parâmetros de execução |
| Orquestração | Agenda, paralelismo, isolamento e validação de etapas |
| Conectores | Comunicação com origens autorizadas |
| Normalização | Conversão para o modelo canônico |
| Inteligência comercial | Histórico, indicadores, classificações e eventos |
| Experiência | Dashboard, pesquisa, filtros e detalhamento |

## Características arquiteturais

- conectores substituíveis;
- contrato uniforme de saída;
- falhas isoladas por origem;
- regras analíticas desacopladas;
- fotografias imutáveis por execução;
- apresentação independente do formato bruto;
- modo seguro para testes sem notificações.

## Diagrama de componentes

```mermaid
flowchart LR
    UI["Experiência"] --> ANA["Serviço analítico"]
    ANA --> HIST["Histórico"]
    PIPE["Processamento"] --> HIST
    PIPE --> NORM["Normalizador"]
    NORM --> CONN["Conectores"]
    CFG["Configuração"] --> PIPE
    CAT["Catálogo"] --> PIPE
    ANA --> EVT["Eventos"]
    EVT --> NOTIF["Notificações"]
```
