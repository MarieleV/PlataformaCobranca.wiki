# LGPD e controles de acesso

## Sessão e senhas

| Controle | Como funciona |
|---|---|
| Cookies | `httpOnly`, `Secure` e `SameSite=Lax`. O JavaScript não lê o token |
| Duração | Acesso de 15 minutos; refresh de 7 dias, trocado a cada uso |
| Revogação | Logout, troca de senha e desativação encerram a sessão no servidor |
| Senhas | Hash bcrypt de custo 12; de 8 a 128 caracteres, com letra e número |
| Força bruta | 5 falhas por IP e e-mail bloqueiam o login temporariamente |

## O que cada perfil pode fazer

| Ação | Operador | Gestor | Administrador |
|---|:---:|:---:|:---:|
| Importar lotes e ver relatórios | ✅ | ✅ | ✅ |
| Consultar devedores, jobs e dashboard | ✅ | ✅ | ✅ |
| Criar, editar, ativar e executar regras | | ✅ | ✅ |
| Marcar devedor como quitado | | ✅ | ✅ |
| Gerenciar operadores | | ✅ | ✅ |
| Gerenciar gestores e administradores | | | ✅ |
| Excluir usuários | | | ✅ |
| Excluir devedor (LGPD) | | | ✅ |
| Consultar a auditoria | | | ✅ |

A API verifica a permissão em cada rota. O perfil é lido do banco a cada requisição, então uma mudança vale na hora.

## Dados pessoais

| Tema | Medida |
|---|---|
| Papel na LGPD | A empresa que cobra é a controladora; a plataforma atua como operadora |
| Minimização | CPF/CNPJ mascarado nas listas; sem exportação da lista de devedores |
| Criptografia | Valor da dívida cifrado pela aplicação, além da criptografia do disco e do banco |
| Trânsito | HTTPS até o navegador e TLS até o banco |
| Exclusão (art. 18) | Apaga o devedor e o histórico, com registro na auditoria |
| Compartilhamento | Só com os provedores de envio |
| Transferência internacional (art. 33) | O servidor fica nos EUA, por custo. O ambiente do TCC usa dados fictícios; para uso real, a recomendação é a região de São Paulo |

## Proteção da produção

Com `ENVIRONMENT=production`, a API se recusa a subir sem cookie seguro, sem TLS no banco ou com a senha padrão do administrador. Só o proxy recebe tráfego da internet. O envio real de mensagens é ligado no servidor, por canal, e não há botão na tela para isso.

## O que ainda falta

- Cabeçalho `Content-Security-Policy`.
- Expurgo dos logs de auditoria após 90 dias. Hoje eles são mantidos sem prazo.

Encontrou uma vulnerabilidade? Não abra uma issue pública com os detalhes: fale com a autora pelo [perfil no GitHub](https://github.com/MarieleV).
