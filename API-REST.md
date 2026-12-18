# API REST

No ambiente local, a documentação interativa fica em <http://localhost:8000/docs> e o esquema OpenAPI em <http://localhost:8000/openapi.json>. O esquema é a referência exata dos formatos. Em produção, os dois não são publicados.

## Autenticação

O login grava dois cookies `httpOnly`: acesso (15 minutos) e refresh (7 dias). O cliente não recebe o token no corpo da resposta; ele só precisa reenviar os cookies.

```bash
# entra e guarda os cookies
curl -c cookies.txt -H "Content-Type: application/json" \
  -d '{"email":"admin@consulth.com.br","password":"admin123"}' \
  http://localhost:8000/auth/login

# usa a sessão
curl -b cookies.txt "http://localhost:8000/devedores/?status=ativo&limit=10"
```

Essas credenciais são do ambiente local. No navegador, use `fetch` com `credentials: "include"`. Ao receber 401, chame `POST /auth/refresh` uma vez e repita a requisição.

## Rotas

| Recurso | Rotas | Quem acessa |
|---|---|---|
| Sessão | `POST /auth/login`, `POST /auth/refresh`, `DELETE /auth/logout`, `GET /auth/me`, `PUT /auth/senha` | Todos |
| Lotes | `POST /lotes/upload`, `GET /lotes/`, `GET /lotes/{id}`, `GET /lotes/{id}/erros`, `GET /lotes/{id}/erros/csv` | Todos |
| Devedores | `GET /devedores/`, `GET /devedores/{id}`, `GET /devedores/{id}/comunicacoes`, `PATCH /devedores/{id}/status`, `DELETE /devedores/{id}` | Leitura e status: todos. `quitado`: gestor e administrador. Exclusão: administrador |
| Régua (consulta) | `GET /regras/`, `GET /regras/{id}`, `GET /regras/status`, `GET /regras/variaveis` | Todos |
| Régua (alteração) | `POST /regras/`, `PATCH /regras/{id}`, `DELETE /regras/{id}`, `POST /regras/{id}/ativar`, `POST /regras/{id}/desativar`, `POST /regras/{id}/executar` | Gestor e administrador |
| Jobs | `GET /jobs/`, `GET /jobs/{id}`, `GET /jobs/{id}/comunicacoes` | Todos |
| Dashboard | `GET /dashboard/?dias=7` (de 1 a 30) | Todos |
| Usuários | `GET` e `POST /usuarios/`, `GET`, `PATCH` e `DELETE /usuarios/{id}`, `POST /usuarios/{id}/ativar`, `/desativar` e `/redefinir-senha` | Gestor (só operadores) e administrador. Exclusão: administrador |
| Auditoria | `GET /auditoria/` | Administrador |
| Infraestrutura | `GET /health`, `GET /metrics` | Sem login. `/metrics` pode exigir token e não é público em produção |

Há também `POST /regras/preview` (pré-visualiza a mensagem) e `GET /regras/{id}/elegiveis` (quem receberia hoje).

### Filtros de `GET /devedores/`

| Parâmetro | Uso |
|---|---|
| `status` | Um dos estados do devedor |
| `atraso_minimo` | Dias de atraso, no mínimo |
| `canal` | `email`, `sms` ou `whatsapp`: quem tem aquele contato |
| `busca` | Nome ou CPF/CNPJ, a partir de 2 caracteres |
| `skip`, `limit` | Paginação, até 200 por página |

## Códigos de erro

| Código | Quando |
|---|---|
| 401 | Sem sessão ou sessão expirada |
| 403 | O perfil não tem permissão |
| 404 | Registro não encontrado |
| 409 | Conflito: regra ativa repetida, job do dia já criado, devedor quitado |
| 413 | Arquivo grande demais |
| 422 | Dados inválidos, formato de arquivo recusado ou arquivo vazio |
| 429 | Muitas tentativas de login |
| 503 | Fila ou serviço de sessão indisponível |

Implementação em [`back-end/app/api`](https://github.com/MarieleV/PlataformaCobranca/tree/main/back-end/app/api).
