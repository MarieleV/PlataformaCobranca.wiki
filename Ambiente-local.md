# Ambiente local

Do clone até o sistema aberto no navegador. Os comandos são para PowerShell.

## Pré-requisitos

- Docker Desktop, aberto
- Node.js 22 LTS
- Git
- Python 3.14, só para rodar os testes do back-end fora do Docker

## 1. Baixar e configurar

```powershell
git clone https://github.com/MarieleV/PlataformaCobranca.git
cd PlataformaCobranca\back-end
Copy-Item .env.example .env
```

Gere duas chaves e cole no `.env`, em `JWT_SECRET` e `ENCRYPTION_KEY`:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

O segundo comando precisa do pacote `cryptography` (`pip install cryptography`). Mantenha `ENVIO_SIMULADO=true`.

## 2. Subir o back-end

```powershell
docker compose up -d --build
docker exec -it cobranca_api python -m app.seed
```

O `seed` cria o administrador local. Confira se está tudo no ar em <http://localhost:8000/health>.

## 3. Subir o front-end

```powershell
cd ..\front-end
Copy-Item .env.example .env
npm install
npm run dev
```

Abra <http://localhost:8443> e entre com `admin@consulth.com.br` e `admin123`. Use sempre `localhost`: com `127.0.0.1` o navegador não envia os cookies e o login não funciona.

## 4. Ver o fluxo completo sem enviar nada

No modo simulado, o resultado depende do contato do devedor:

| Contato | Resultado |
|---|---|
| E-mail começando com `bounce` ou telefone terminando em `0000` | Contato inválido |
| E-mail começando com `falha` ou telefone terminando em `9999` | Falha temporária, com reenvio |
| Qualquer outro | Enviado |

Para testar:

1. Importe uma planilha com vencimento de 5 dias atrás.
2. Crie uma regra de 5 dias de atraso e ative.
3. Execute a regra pela tela da régua e veja o job em **Monitoramento**. Fora da janela de disparo, o envio espera o próximo dia útil.

## Endereços

| Serviço | Endereço |
|---|---|
| Aplicação | <http://localhost:8443> |
| API (Swagger) | <http://localhost:8000/docs> |
| RabbitMQ | <http://localhost:15672> |
| PostgreSQL | `localhost:5433` |
| Prometheus e Grafana (opcional) | <http://localhost:9090> e <http://localhost:3000> |

Para ligar os dois últimos, na pasta `back-end`:

```powershell
docker compose -f docker-compose.yml -f docker-compose.monitoring.yml up -d
```

Para parar tudo: `docker compose down`. Se algo não subir, veja [Problemas comuns](https://github.com/MarieleV/PlataformaCobranca/wiki/Problemas-comuns). As variáveis de ambiente estão descritas em [`back-end/DOC.md`](https://github.com/MarieleV/PlataformaCobranca/blob/main/back-end/DOC.md#como-executar).
