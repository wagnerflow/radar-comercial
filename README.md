<div align="center">
  <img src="assets/brand-mark.svg" width="88" alt="Símbolo fictício do Radar Comercial">
  <h1>Radar Comercial</h1>
  <p><strong>Pesquisa de preços e inteligência comercial para a rotina de compras.</strong></p>
  <p>Estudo de caso de um sistema corporativo para acompanhamento de mercado, análise histórica e priorização de divergências.</p>

  <p>
    <img alt="Status: estudo de caso" src="https://img.shields.io/badge/status-estudo%20de%20caso-1E5A96?style=flat-square">
    <img alt="Dados sintéticos" src="https://img.shields.io/badge/dados-100%25%20sint%C3%A9ticos-34D399?style=flat-square">
    <img alt="Código privado" src="https://img.shields.io/badge/c%C3%B3digo-privado-818CF8?style=flat-square">
    <img alt="Documentação em português" src="https://img.shields.io/badge/docs-pt--BR-64748B?style=flat-square">
  </p>
</div>

---

![Painel operacional fictício do Radar Comercial](assets/screenshots/overview.png)

> [!IMPORTANT]
> Este repositório demonstra o produto, não sua implementação. Marca, empresas, itens, indicadores e telas são fictícios. Código-fonte, integrações e dados operacionais permanecem privados.

## Sobre este projeto

Este projeto foi desenvolvido como um estudo de caso inspirado em desafios reais encontrados durante minha atuação profissional na área de Supply Chain e Inteligência Comercial.

A versão publicada não corresponde ao sistema utilizado em ambiente corporativo. Todo o conteúdo apresentado foi reconstruído exclusivamente para fins de portfólio, utilizando dados, produtos, fornecedores, indicadores e interfaces sintéticas.

O objetivo é demonstrar a arquitetura da solução, o processo de desenvolvimento e as decisões técnicas adotadas, preservando integralmente informações confidenciais e a propriedade intelectual do projeto original.

## Visão geral

Radar Comercial transforma pesquisas dispersas de mercado em uma visão única para compradores, analistas e gestores. O sistema combina coleta em fontes autorizadas, tratamento cadastral, histórico de preços, indicadores de competitividade e alertas para apoiar a rotina comercial com rastreabilidade.

O produto foi concebido para responder quatro perguntas essenciais:

1. **Onde estamos competitivos?**
2. **Quais itens exigem atenção agora?**
3. **Como o mercado mudou ao longo do tempo?**
4. **Qual evidência sustenta cada decisão?**

## O problema

Monitorar preços manualmente não escala. À medida que o catálogo e o número de canais crescem, planilhas isoladas e consultas pontuais passam a gerar:

- baixa frequência de atualização;
- divergências entre fontes e formatos;
- dificuldade para distinguir falha técnica de indisponibilidade;
- pouca rastreabilidade das mudanças;
- priorização baseada em percepção, não em evidência;
- alto esforço para consolidar e comunicar resultados.

## A solução

Radar Comercial organiza a jornada completa em um processamento auditável:

```mermaid
flowchart LR
    A["Catálogo autorizado"] --> B["Coleta multicanal"]
    B --> C["Validação e normalização"]
    C --> D["Histórico analítico"]
    D --> E["Motor de indicadores"]
    E --> F["Dashboard"]
    E --> G["Classificação de concorrentes"]
    E --> H["Alertas"]
```

Cada origem é tratada por um conector independente. Os dados aprovados são convertidos para um modelo comum, enriquecidos com indicadores e disponibilizados em visões executivas e operacionais.

## Demonstração do produto

<div align="center">
  <img src="assets/demos/product-tour.gif" alt="Demonstração animada fictícia do Radar Comercial" width="100%">
</div>

| Painel operacional | Pesquisa comparativa | Análise gerencial |
|---|---|---|
| KPIs, cobertura e prioridades | Preços por canal e exposição | Histórico e participação |
| [Abrir tela](assets/screenshots/overview.png) | [Abrir tela](assets/screenshots/comparison.png) | [Abrir tela](assets/screenshots/analytics.png) |

## Principais funcionalidades

| Capacidade | Entrega de produto |
|---|---|
| Pesquisa de mercado | Execução coordenada das consultas em fontes autorizadas |
| Tratamento cadastral | Padronização de produtos, preços, disponibilidade e origem |
| Comparação | Menor preço pesquisado, concorrente líder e divergência percentual |
| Histórico | Evolução de preço por produto, concorrente e período |
| Priorização | Faixas configuráveis para itens dentro, próximos ou fora da política |
| Classificação | Participação dos concorrentes no menor preço por marca e categoria |
| Consulta operacional | Pesquisa por código, referência, descrição, marca e fornecedor |
| Automação | Processamento validado por etapa e fotografia de cada execução |
| Alertas | Eventos relevantes entregues por canal configurável |
| Observabilidade | Status padronizados, métricas de cobertura e trilha de falhas |

## Arquitetura

A solução adota uma arquitetura modular, orientada a fluxo de processamento e separada em seis responsabilidades:

```mermaid
flowchart TB
    subgraph Entrada
      CAT["Catálogo de monitoramento"]
      CFG["Políticas e parâmetros"]
    end
    subgraph Aquisição
      ORQ["Orquestrador"]
      API["Conectores API"]
      WEB["Conectores web"]
    end
    subgraph Processamento
      VAL["Validação"]
      NORM["Normalização"]
      RULES["Regras analíticas"]
    end
    subgraph Dados
      SNAP["Fotografias de execução"]
      HIST["Histórico"]
    end
    subgraph Experiência
      DASH["Dashboard"]
      RANK["Classificação de mercado"]
      ALERT["Alertas"]
    end

    CAT --> ORQ
    CFG --> ORQ
    ORQ --> API
    ORQ --> WEB
    API --> VAL
    WEB --> VAL
    VAL --> NORM
    NORM --> RULES
    RULES --> SNAP
    SNAP --> HIST
    HIST --> DASH
    HIST --> RANK
    RULES --> ALERT
```

Detalhes: [Arquitetura](docs/architecture/overview.md) · [Fluxo do sistema](docs/architecture/system-flow.md) · [Modelo de dados conceitual](docs/architecture/data-model.md)

## Tecnologias

| Camada | Tecnologias | Papel |
|---|---|---|
| Aplicação | Python, Flet | Orquestração e interface corporativa |
| Dados | Pandas, NumPy | Transformação, cálculo e análise |
| Integrações | Requests, Beautiful Soup, Playwright | Conectores autorizados e automação controlada |
| Análise gerencial | Flask, Plotly | Serviços locais e visualizações analíticas |
| Interoperabilidade | OpenPyXL | Entrada e saída controlada de planilhas |
| Qualidade | Validações por etapa, logs estruturados | Confiabilidade e rastreabilidade |

## Resultados

### Impactos observados no produto

- consolidação do acompanhamento competitivo em uma única experiência;
- priorização objetiva dos itens com maior exposição;
- rastreabilidade por produto, concorrente e momento da pesquisa;
- separação clara entre integração, processamento e apresentação;
- redução de tarefas repetitivas de consolidação e conferência;
- base arquitetural preparada para novos conectores e indicadores.

### Cenário ilustrativo do portfólio

Os valores abaixo são sintéticos e existem somente para demonstrar a interface:

| Indicador | Valor demonstrativo |
|---|---:|
| Itens monitorados | 480 |
| Concorrentes pesquisados | 8 |
| Cobertura da execução | 96,4% |
| Itens em atenção | 29 |
| Período histórico simulado | 30 dias |

## Documentação

| Área | Conteúdo |
|---|---|
| [Produto](docs/product/overview.md) | Visão, problema, solução e princípios |
| [Funcionalidades](docs/product/features.md) | Capacidades e jornadas principais |
| [Arquitetura](docs/architecture/overview.md) | Componentes, limites e responsabilidades |
| [Fluxo do sistema](docs/architecture/system-flow.md) | Sequência operacional ponta a ponta |
| [Modelo conceitual](docs/architecture/data-model.md) | Entidades e contratos sem estrutura privada |
| [Tour visual](docs/product/visual-tour.md) | Leitura guiada das telas fictícias |
| [Segurança e privacidade](docs/governance/privacy.md) | Princípios de publicação e proteção de dados |
| [Decisões](docs/decisions/README.md) | Registro público de decisões arquiteturais |

Veja a [estrutura completa da documentação](docs/README.md).

## Estrutura do repositório

```text
.
├── assets/
│   ├── demos/                 # GIF demonstrativo sintético
│   └── screenshots/           # Telas fictícias do produto
├── docs/
│   ├── architecture/          # Arquitetura, fluxo e modelo conceitual
│   ├── decisions/             # Registros públicos de decisão
│   ├── governance/            # Privacidade e publicação
│   └── product/               # Produto, funcionalidades e tour visual
├── CHANGELOG.md
├── LICENSE
├── SECURITY.md
└── README.md
```

## Limites da demonstração

Este repositório não contém aplicação executável, conectores, credenciais, configurações, dados reais, regras comerciais específicas ou detalhes que permitam reconstruir a implantação privada.

## Licença

O conteúdo é disponibilizado sob uma licença de demonstração de portfólio. Consulte [LICENSE](LICENSE). Nenhuma licença sobre o código-fonte privado ou sobre a implantação original é concedida.

---

<div align="center">
  <strong>Radar Comercial</strong><br>
  <sub>Produto fictício apresentado para fins de portfólio.</sub>
</div>
