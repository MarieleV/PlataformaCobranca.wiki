# Arquitetura

O sistema separa o que precisa responder na hora (a API) do que demora (importar planilhas e enviar mensagens). As tarefas demoradas passam por uma fila e rodam em um worker.

## Visão dos contêineres

```mermaid
flowchart LR
    U(["Navegador"]) -- "HTTPS" --> WEB["Caddy<br/>TLS e proxy"]
    WEB --> FE["Front-end<br/>React + TypeScript"]
    WEB --> API["API REST<br/>FastAPI"]
    API --> DB[("PostgreSQL 15")]
    API -- "publica lote" --> MQ[["RabbitMQ"]]
    API --> R[("Redis")]
    BEAT["Celery Beat<br/>a cada 5 min"] --> MQ
    MQ --> W["Worker Celery"]
    W --> DB
    W --> SG["SendGrid<br/>e-mail"]
    W --> TW["Twilio<br/>SMS e WhatsApp"]
```

| Componente | Responsabilidade |
|---|---|
| Caddy | Recebe o tráfego, cuida do HTTPS, entrega o front-end e encaminha as rotas da API |
| Front-end | Interface web (SPA), no mesmo domínio da API |
| API | Autentica, valida, aplica permissões e publica tarefas na fila |
| RabbitMQ | Guarda as tarefas até o worker pegar |
| Worker | Processa os lotes e envia as mensagens |
| Beat | Aciona o ciclo da régua a cada 5 minutos, em dias úteis |
| PostgreSQL | Dados permanentes |
| Redis | Dados temporários: sessões revogadas, limite de login e travas |

## Importação de um lote

```mermaid
sequenceDiagram
    actor U as Usuário
    participant F as Front-end
    participant A as API
    participant Q as RabbitMQ
    participant W as Worker
    participant DB as PostgreSQL
    U->>F: Arrasta a planilha
    F->>A: POST /lotes/upload
    A->>DB: Lote "pendente"
    A->>Q: Publica o lote
    A-->>F: 202 e id do lote
    loop até terminar
        F->>A: GET /lotes/{id}
        A-->>F: status e progresso
    end
    Q->>W: Entrega o lote
    loop blocos de 1.000 linhas
        W->>DB: Devedores válidos, erros e progresso
    end
    W->>DB: Lote "concluído"
```

## Ciclo da régua

```mermaid
flowchart TD
    B["Beat, a cada 5 min"] --> J{"Dia útil e dentro<br/>da janela?"}
    J -- não --> FIM(["Espera o próximo ciclo"])
    J -- sim --> E["Busca os elegíveis<br/>de cada regra ativa"]
    E --> JOB["Cria o job do dia<br/>um por regra"]
    JOB --> C["Envia pelo canal"]
    C --> R{"Resultado"}
    R -- sucesso --> OK["Enviado"]
    R -- "contato inválido" --> BO["Bounce, definitivo"]
    R -- "falha temporária" --> T{"Menos de 4<br/>tentativas?"}
    T -- sim --> RE["Reenvia em 30 min"]
    RE --> C
    T -- não --> FD["Falha definitiva"]
```

### Como o sistema evita mensagens duplicadas

1. O banco tem uma restrição única por regra e dia: não existem dois jobs iguais.
2. A criação do job trava a regra (`SELECT ... FOR UPDATE`).
3. Cada comunicação é reservada com `FOR UPDATE SKIP LOCKED`, então dois workers não pegam a mesma.
4. A consulta de elegíveis exclui quem já recebeu naquele canal no dia (RN03).

## Organização do código

**Back-end** (`back-end/app`)

| Pacote | Papel |
|---|---|
| `api` | Rotas HTTP e checagem de perfil |
| `services` | Regras de negócio: régua, disparo e indicadores |
| `worker` | Tarefas Celery e validação das linhas da planilha |
| `clients` | SendGrid, Twilio e cliente simulado, com a mesma interface |
| `core` | Configuração, segurança, criptografia, feriados e métricas |
| `models` e `schemas` | Tabelas (SQLAlchemy) e contratos da API (Pydantic) |

**Front-end** (`front-end/src`)

| Pasta | Papel |
|---|---|
| `pages` | Uma tela por arquivo |
| `components` | Peças compartilhadas, painéis e modais |
| `lib` | Cliente HTTP, tipos e regras de cada domínio |
| `hooks` | Busca de dados com atualização automática |
| `auth` | Sessão e permissões por perfil |

Os motivos por trás dessas escolhas estão em [Registro de ADRs](https://github.com/MarieleV/PlataformaCobranca/wiki/Registro-de-ADRs). Os níveis do modelo C4 estão no [RFC, seção 5](https://github.com/MarieleV/PlataformaCobranca/blob/main/docs/RFC.md#5-arquitetura-do-sistema).
