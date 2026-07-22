# Modelo de dados conceitual

Este documento descreve apenas entidades públicas e genéricas. Ele não representa tabelas, nomes de campos ou estruturas privadas.

```mermaid
erDiagram
    PRODUTO ||--o{ OBSERVACAO : possui
    CANAL ||--o{ OBSERVACAO : origina
    EXECUCAO ||--o{ OBSERVACAO : coleta
    PRODUTO ||--o{ INDICADOR : recebe
    EXECUCAO ||--o{ EVENTO : produz

    PRODUTO {
      string produto_id
      string descricao_ficticia
      string marca_ficticia
    }
    CANAL {
      string canal_id
      string nome_ficticio
    }
    OBSERVACAO {
      datetime coletado_em
      decimal preco
      string disponibilidade
      string status
    }
    EXECUCAO {
      string execucao_id
      datetime iniciado_em
      string resultado
    }
    INDICADOR {
      decimal menor_preco
      decimal diferenca_percentual
      string classificacao
    }
    EVENTO {
      string tipo
      datetime detectado_em
    }
```
