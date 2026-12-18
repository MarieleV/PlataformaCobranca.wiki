# Deploy e CI/CD

## Do commit à produção

```mermaid
flowchart LR
    PR["Pull request<br/>develop para main"] --> T["Testes e SonarCloud"]
    PR --> M["Migrações no PostgreSQL"]
    PR --> B["Build das imagens"]
    PR --> F["Front-end"]
    T & M & B & F --> MG["Merge na main"]
    MG --> A{"Aprovação<br/>manual"}
    A --> D["Deploy na AWS"]
    D --> H["Teste de /health"]
```

| Job | Garante |
|---|---|
| Testes e SonarCloud | pytest com 80% de cobertura e Quality Gate aprovado |
| Migrações no PostgreSQL | As migrações aplicam, batem com os modelos e desfazem |
| Build da imagem Docker | Imagens, `Caddyfile` e compose de produção válidos |
| Front-end | Lint, tipos, testes com 80% de cobertura e build |
| Deploy | Só na `main`, depois de os quatro passarem e com aprovação |

O deploy publica as imagens no GitHub Container Registry, com a tag do commit, atualiza os contêineres na EC2 e espera todos ficarem saudáveis. No fim, testa o domínio público. As migrações rodam quando a API sobe.

## Aprovar um deploy

1. Depois do merge, abra **Actions** e a execução da `main`.
2. Quando o job **Deploy** ficar em espera, clique em **Review deployments** e aprove o ambiente `producao`.
3. Espere o job ficar verde. Sem a aprovação, a produção continua na versão anterior.

Antes de um deploy com migração ou mudança no compose, tire um snapshot manual do banco no RDS.

## Voltar a uma versão anterior

No servidor, dentro da pasta da aplicação:

```bash
IMAGE_TAG=<sha-do-commit-anterior> docker compose up -d
```

Isso troca só o código. Se a versão nova aplicou uma migração, avalie o banco antes.

## Infraestrutura

| Recurso | Configuração |
|---|---|
| Servidor | EC2 `t3.small`, Ubuntu 24.04, disco criptografado |
| Banco | RDS PostgreSQL 15 `db.t4g.micro`, criptografado e sem acesso público |
| Região | `us-east-2` (Ohio) |
| HTTPS | Caddy, com certificado do Let's Encrypt renovado automaticamente |
| Domínio | DuckDNS, apontando para um IP fixo |

O banco só aceita conexões vindas do servidor. Os segredos ficam em um `.env` no servidor e no ambiente `producao` do GitHub, nunca no repositório.

## Observabilidade

- `/health` testa PostgreSQL, Redis e RabbitMQ. É o que o deploy verifica no fim.
- `/metrics` expõe métricas técnicas e de cobrança no formato Prometheus. Não é publicado na internet.
- O painel do Grafana funciona no ambiente local. A versão de produção está em andamento e será acessada só por túnel SSH.

## Guias completos

- [Guia operacional](https://github.com/MarieleV/PlataformaCobranca/blob/main/deploy/README.md): criar os recursos na AWS, configurar segredos e operar.
- [Registro do deploy](https://github.com/MarieleV/PlataformaCobranca/blob/main/docs/DEPLOY.md): decisões, custos, segurança e rastreabilidade com o RFC.
