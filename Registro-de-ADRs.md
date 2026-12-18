# Registro de ADRs

ADR (*Architecture Decision Record*) é o registro curto de uma decisão técnica: o contexto, a escolha e o preço dela. Estes foram escritos em dezembro de 2026, a partir das decisões já documentadas no RFC, no README e no registro do deploy.

| # | Decisão | Situação |
|---|---|---|
| [1](#adr-1-fila-e-worker-para-tarefas-demoradas) | Fila e worker para tarefas demoradas | Em vigor |
| [2](#adr-2-sessão-em-cookies-httponly) | Sessão em cookies httpOnly | Em vigor |
| [3](#adr-3-front-end-e-api-no-mesmo-domínio-sem-prefixo) | Front-end e API no mesmo domínio, sem prefixo | Em vigor |
| [4](#adr-4-unicidade-do-disparo-garantida-no-banco) | Unicidade do disparo garantida no banco | Em vigor |
| [5](#adr-5-valor-da-dívida-cifrado-pela-aplicação) | Valor da dívida cifrado pela aplicação | Em vigor |
| [6](#adr-6-banco-gerenciado-fila-e-cache-em-contêiner) | Banco gerenciado, fila e cache em contêiner | Em vigor |
| [7](#adr-7-região-us-east-2-ohio) | Região us-east-2 (Ohio) | Em vigor no TCC; rever para uso real |
| [8](#adr-8-caddy-no-lugar-do-nginx) | Caddy no lugar do Nginx | Em vigor |
| [9](#adr-9-envio-simulado-por-padrão-e-real-por-canal) | Envio simulado por padrão e real por canal | Em vigor |

## ADR 1: Fila e worker para tarefas demoradas

**Contexto.** Um lote de 50.000 linhas leva cerca de 2 minutos. Uma requisição HTTP não pode esperar tanto.

**Decisão.** A API publica a tarefa no RabbitMQ e responde na hora. Um worker Celery processa. A mensagem só sai da fila quando a tarefa termina.

**Consequências.** Se o worker cair, a tarefa volta para a fila. Por isso, toda tarefa precisa poder rodar de novo sem duplicar o resultado. São mais serviços para operar.

## ADR 2: Sessão em cookies httpOnly

**Contexto.** Um token em `localStorage` pode ser lido por qualquer script injetado na página.

**Decisão.** Os tokens ficam em cookies `httpOnly`, e o Redis guarda os revogados.

**Consequências.** O logout e a troca de senha valem na hora, o que um JWT sozinho não permite. Em troca, a autenticação depende do Redis: sem ele, a API responde 503.

## ADR 3: Front-end e API no mesmo domínio, sem prefixo

**Contexto.** O cookie de refresh só é enviado para caminhos que começam com `/auth`.

**Decisão.** O Caddy encaminha `/auth`, `/lotes`, `/devedores` e as outras rotas direto para a API, sem um `/api` na frente.

**Consequências.** Não há requisições entre origens em produção e `SameSite=Lax` basta. Cada prefixo novo de rota precisa ser acrescentado ao `Caddyfile`.

## ADR 4: Unicidade do disparo garantida no banco

**Contexto.** O agendador roda a cada 5 minutos e pode haver vários workers. A mesma cobrança não pode sair duas vezes.

**Decisão.** Restrição única por regra e dia, trava na criação do job e reserva de cada comunicação com `FOR UPDATE SKIP LOCKED`.

**Consequências.** A garantia não depende só do código. Ela usa recursos do PostgreSQL que o SQLite dos testes não reproduz por inteiro.

## ADR 5: Valor da dívida cifrado pela aplicação

**Contexto.** A criptografia do disco não protege contra quem acessa o banco ou um backup.

**Decisão.** O valor é cifrado com Fernet antes de ser gravado.

**Consequências.** O banco não soma valores, e o dashboard mostra contagens e taxas, não totais em reais. Perder a chave é perder os valores.

## ADR 6: Banco gerenciado, fila e cache em contêiner

**Contexto.** O orçamento é limitado, e só o banco guarda dados que não podem ser perdidos.

**Decisão.** PostgreSQL no RDS; RabbitMQ e Redis em contêineres na EC2.

**Consequências.** Backup e criptografia do banco ficam com a AWS. Se a EC2 cair, a aplicação para até ela voltar.

## ADR 7: Região us-east-2 (Ohio)

**Contexto.** São Paulo é mais próxima, mas bem mais cara, e os créditos são limitados.

**Decisão.** Hospedar em Ohio durante o TCC, só com dados fictícios.

**Consequências.** A latência estimada é de 120 a 150 ms por requisição. Para uso real, a recomendação é recriar em `sa-east-1`. O código não depende da região.

## ADR 8: Caddy no lugar do Nginx

**Contexto.** O RFC previa Nginx para o HTTPS.

**Decisão.** Usar o Caddy, que emite e renova o certificado sozinho.

**Consequências.** A configuração é menor e não há rotina de renovação para manter.

## ADR 9: Envio simulado por padrão e real por canal

**Contexto.** Um disparo acidental com a base de teste mandaria cobranças indevidas e poderia suspender a conta do provedor.

**Decisão.** O envio é simulado por padrão. O real é ligado no servidor, canal por canal, pela variável `ENVIO_REAL_CANAIS`.

**Consequências.** Dá para usar e-mail real com SMS e WhatsApp simulados. Mudar o modo exige acesso ao servidor, de propósito.

## Como registrar uma nova decisão

Copie o formato acima e use o próximo número. Se a decisão mudar, não apague a antiga: marque como "Substituída pelo ADR N".
