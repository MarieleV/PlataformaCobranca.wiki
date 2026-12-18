# Como contribuir

## Fluxo de branches

```mermaid
flowchart LR
    F["feature/* ou hotfix/*"] -- "merge --no-ff" --> D["develop"]
    D -- "pull request" --> M["main"]
    M -- "aprovação manual" --> P["Produção"]
```

1. Atualize a `develop` e crie a branch a partir dela.
2. Faça commits pequenos, no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/): `feat(regua): ...`, `fix(api): ...`, `docs: ...`.
3. Rode as validações abaixo.
4. Junte na `develop` e abra o pull request para a `main`. Cite a issue com `Closes #N`.

A `main` é protegida: só recebe pull request com os quatro checks aprovados e com a `develop` atualizada em relação a ela. Todo merge na `main` inicia um deploy, que espera aprovação manual.

## Antes do pull request

| Parte | Comando | Pasta |
|---|---|---|
| Back-end | `pytest --cov=app` | `back-end`, com o ambiente virtual ativo |
| Front-end | `npm run verificar` | `front-end` |

O CI roda as mesmas verificações e exige cobertura mínima de 80%. Detalhes em [Testes e desempenho](https://github.com/MarieleV/PlataformaCobranca/wiki/Testes-e-desempenho).

## Onde mexer

| Para... | Altere |
|---|---|
| Criar uma rota | `app/api`, `app/schemas`, testes e `front-end/src/lib/tipos.ts` |
| Expor um prefixo novo de rota em produção | Também o bloco `@api` do `front-end/Caddyfile` |
| Mudar uma regra de negócio | `app/services`, o teste da regra e o RFC |
| Mudar quem pode fazer algo | `role_required` na rota e `front-end/src/auth/permissoes.ts` |
| Adicionar um provedor de envio | Um cliente em `app/clients`, com a interface de `base.py` |
| Criar uma ação de auditoria | O registro na API e o nome em `front-end/src/lib/usuarios.ts` |

### Mudanças no banco

1. Altere o modelo em `app/models/domain.py`.
2. Gere e revise a migração em `alembic/versions`.
3. Garanta que ela também desfaz. O CI aplica, compara com os modelos, desfaz e refaz em um PostgreSQL real.

## Cuidados

- **Segredos:** nunca no repositório, em issue ou em print. Eles ficam no `.env`, que não é versionado.
- **Dados pessoais:** use só dados fictícios. Não registre CPF/CNPJ nem mensagens em log.
- **Permissões:** quem decide é a API. Esconder o botão no front-end não protege nada.
- **Cores na interface:** só para indicar estado. Veja o [sistema visual](https://github.com/MarieleV/PlataformaCobranca/blob/main/front-end/README.md#sistema-visual).

Se a mudança alterar o que está descrito aqui, atualize também a Wiki.
