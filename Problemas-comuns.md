# Problemas comuns

## No ambiente local

**`dependency rabbitmq failed to start`**
Em máquinas com pouca memória, o RabbitMQ demora a ficar pronto. Rode `docker compose up -d` de novo, sem `--build`.

**O login funciona, mas a tela volta para o login**
Você provavelmente abriu `127.0.0.1`. Use `http://localhost:8443`.

**O lote fica em "pendente"**
O worker não está rodando. Confira com `docker compose ps` e veja `docker compose logs worker`.

**Todos os testes do front-end falham com "Vitest failed to find the current suite"**
No Windows, isso acontece quando a letra do drive está em minúsculo. Entre de novo na pasta com `cd C:\...\front-end`, com `C` maiúsculo.

## Na importação

**O lote terminou com erro e nada entrou**
O arquivo está ilegível ou falta uma coluna obrigatória. O motivo aparece no relatório. Compare o cabeçalho com a planilha modelo.

**"Valor" rejeitado**
Use ponto decimal, sem `R$`: `1500.00`.

**Importei 50 pessoas, mas o total de novos é menor**
Quem já existia foi atualizado. Veja o total de atualizados no relatório.

## Nos disparos

**A regra está ativa e ninguém recebeu**
Confira, nesta ordem:

1. É dia útil, entre 8h e 20h, e não é feriado?
2. O horário da regra já passou?
3. Há elegíveis hoje? O atraso precisa ser **exatamente** o da regra.
4. O devedor está `ativo` ou `comunicado` e tem o contato daquele canal?
5. Ele já recebeu hoje por esse canal?

**O sistema ficou fora do ar e o disparo do dia não saiu**
Execute a regra manualmente. Dá para escolher um dia de até 7 dias atrás.

**A mensagem saiu com "R$ R$"**
A variável `{valor}` já traz o símbolo. Remova o `R$` do texto.

## Em produção

**O site não abre**
Siga, na ordem, o "Diagnóstico: o site não abre" do [guia operacional](https://github.com/MarieleV/PlataformaCobranca/blob/main/deploy/README.md#operação): servidor ligado, domínio, contêineres, certificado e API.

**Fiz o merge, mas a produção não mudou**
Veja em **Actions** se o job Deploy está esperando aprovação.

**`POST /auth/refresh 401` nos logs**
Normal: alguém abriu o site sem sessão.

Não encontrou? Abra uma [issue](https://github.com/MarieleV/PlataformaCobranca/issues) com o que fez, o que esperava e a mensagem de erro, sem senhas nem dados pessoais.
