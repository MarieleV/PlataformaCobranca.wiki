# Guia de uso

Para quem vai operar o sistema pelo navegador. Cada seção indica o perfil necessário.

## Entrar no sistema

Use o e-mail e a senha que o administrador criou. Depois de 5 tentativas erradas, o acesso fica bloqueado por um tempo. Se esqueceu a senha, peça ao administrador para redefinir. Para trocar a sua, abra *Minha conta*.

## Importar um lote

*Qualquer perfil.*

1. Abra **Importar lote** e, na primeira vez, baixe a planilha modelo.
2. Preencha uma linha por devedor e salve como CSV, XLSX ou XLS (até 50.000 registros e 20 MB).
3. Arraste o arquivo para a tela e acompanhe o progresso.
4. Ao terminar, abra o **Relatório de validação**.

| Coluna | Obrigatória | Formato |
|---|:---:|---|
| `cpf_cnpj` | Sim | CPF ou CNPJ, com ou sem pontuação |
| `nome` | Sim | Até 255 caracteres |
| `email` | Sim | E-mail válido |
| `valor_divida` | Sim | Positivo, com ponto decimal: `1500.00` |
| `data_vencimento` | Sim | `DD/MM/AAAA` ou `AAAA-MM-DD` |
| `telefone` | Não | DDD + número, para SMS |
| `whatsapp` | Não | DDD + número, para WhatsApp |

Uma linha com qualquer erro é rejeitada, e as outras entram normalmente. Baixe os erros em CSV, corrija a planilha e importe de novo: quem já existe é atualizado, não duplicado. Devedores quitados não são alterados.

![Relatório de validação com os totais e os erros por linha](https://raw.githubusercontent.com/MarieleV/PlataformaCobranca/main/docs/imagens/relatorio.png)

## Consultar devedores

*Qualquer perfil. Marcar como quitado: gestor ou administrador. Excluir: administrador.*

Busque por nome ou CPF/CNPJ e filtre por status, atraso ou canal. O filtro de canal mostra quem **tem aquele contato cadastrado**. Clique em um devedor para ver os dados e o histórico de mensagens.

| Status | Significado | Recebe cobrança? |
|---|---|:---:|
| Ativo | Importado, ainda sem contato | Sim |
| Comunicado | Já recebeu ao menos uma mensagem | Sim |
| Negociando | Em conversa com a empresa | Não |
| Quitado | Pagou. Não pode ser reaberto | Não |
| Inativo | Fora da cobrança | Não |

A exclusão apaga o devedor e todo o histórico dele, sem volta. Ela existe para atender ao pedido do titular (LGPD).

## Configurar a régua

*Consulta: qualquer perfil. Alteração: gestor ou administrador.*

1. Em **Régua de cobrança**, clique em **Nova regra**.
2. Escolha o canal, os dias de atraso e o horário (das 8h às 20h).
3. Escreva a mensagem com as variáveis e confira a pré-visualização.
4. Salve. A regra nasce **inativa**: confira os elegíveis do dia e só então ative.

| Variável | Vira |
|---|---|
| `{nome}` | Nome completo |
| `{primeiro_nome}` | Primeiro nome |
| `{valor}` | Valor da dívida, já com `R$` |
| `{data_vencimento}` | Data de vencimento |
| `{dias_atraso}` | Dias de atraso |

Não escreva `R$ {valor}`: o símbolo sairia duas vezes. Limites de tamanho: 480 caracteres no SMS, 1.024 no WhatsApp e 5.000 no e-mail.

A regra atinge quem está **exatamente** naquele dia de atraso. Uma regra de 5 dias não alcança quem já tem 6. Só pode haver uma regra ativa por canal e dia de atraso.

![Régua de cobrança com a linha do tempo por canal](https://raw.githubusercontent.com/MarieleV/PlataformaCobranca/main/docs/imagens/regua.png)

## Acompanhar os disparos

*Qualquer perfil.*

O **Monitoramento** mostra a saúde dos serviços, se a janela de disparo está aberta e cada job (a execução de uma regra em um dia). Abra um job para ver o resultado por devedor.

| Resultado | Significado |
|---|---|
| Pendente | Aguardando envio ou reenvio |
| Enviado | Aceito pelo provedor. Não confirma a leitura nem a entrega |
| Falha | As 4 tentativas falharam |
| Bounce | Contato inválido; não haverá nova tentativa |

No **Dashboard**, a taxa de entrega é a parcela de comunicações bem-sucedidas no período (meta de 95%), e a conversão é a parcela dos devedores alcançados que hoje estão quitados. Não há totais em reais, porque o valor da dívida fica criptografado no banco.

## Gerenciar usuários e auditoria

*Usuários: gestor (só operadores) ou administrador. Auditoria: só administrador.*

Desativar um usuário ou redefinir a senha dele encerra as sessões abertas. Quem já importou lotes ou criou regras não pode ser excluído, só desativado. A **Auditoria** mostra quem fez o quê, quando e de qual IP.
