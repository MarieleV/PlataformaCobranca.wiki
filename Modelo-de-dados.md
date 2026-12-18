# Modelo de dados

PostgreSQL 15, com 8 tabelas e esquema versionado pelo Alembic. As migrações são aplicadas quando a API sobe.

```mermaid
erDiagram
    usuarios ||--o{ lotes : "importa"
    usuarios ||--o{ regras_cobranca : "cria"
    usuarios ||--o{ logs_auditoria : "gera"
    lotes ||--o{ erros_lote : "tem"
    lotes ||--o{ devedores : "importa"
    regras_cobranca ||--o{ jobs : "aciona"
    jobs ||--o{ comunicacoes : "origina"
    devedores ||--o{ comunicacoes : "recebe"
```

| Tabela | Guarda |
|---|---|
| `usuarios` | Contas, perfil e hash da senha |
| `lotes` | Cada planilha importada, com status e totais |
| `erros_lote` | Linha, campo e regra violada de cada erro |
| `devedores` | Dados do devedor, um registro por CPF/CNPJ |
| `regras_cobranca` | Regras da régua: canal, atraso, horário e mensagem |
| `jobs` | A execução de uma regra em um dia |
| `comunicacoes` | Cada mensagem, com resultado e número de tentativas |
| `logs_auditoria` | Ações sensíveis, com usuário, IP e data |

## Estados

| Entidade | Valores |
|---|---|
| Lote | `pendente`, `processando`, `concluido`, `erro` |
| Devedor | `ativo`, `comunicado`, `negociando`, `quitado`, `inativo` |
| Job | `agendado`, `executando`, `concluido`, `falhou` |
| Comunicação | `pendente`, `enviado`, `entregue`, `falha`, `bounce` |

`entregue` existe no esquema, mas ainda não é usado: depende dos webhooks dos provedores.

## Decisões de modelagem

- **Valor da dívida cifrado.** A coluna `valor_divida_enc` guarda o valor criptografado pela aplicação. Em troca, o banco não consegue somar valores.
- **Vencimento em claro.** O cálculo do atraso usa essa data com índice, então ela não é cifrada.
- **Restrição única em `jobs`** por regra e dia de referência. Impede disparo em duplicidade mesmo com vários workers.
- **Contadores em `lotes` e `jobs`.** Evitam recontar linhas a cada abertura de tela.

## Convenções

Nomes em português, `snake_case`, tabelas no plural, chaves UUID e datas com fuso horário.

Para criar uma migração, veja [Como contribuir](https://github.com/MarieleV/PlataformaCobranca/wiki/Como-contribuir#mudanças-no-banco). As colunas de cada tabela estão no [RFC, seção 5.2](https://github.com/MarieleV/PlataformaCobranca/blob/main/docs/RFC.md#52-modelo-de-dados).
