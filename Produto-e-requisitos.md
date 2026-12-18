# Produto e requisitos

## O problema

Muitas empresas cobram a própria carteira de inadimplentes com planilhas e e-mails enviados um a um. Nas entrevistas com 20 profissionais da empresa parceira (5 da área financeira e 15 da cobrança):

- 100% disseram que o envio das cobranças é manual;
- 100% têm dificuldade de manter uma régua padronizada entre analistas;
- 80% não conseguem rastrear quem recebeu qual mensagem.

## A solução

Uma régua de cobrança é um conjunto de regras do tipo "com 5 dias de atraso, a partir das 9h, mande este SMS". O gestor define as regras, o operador importa a planilha e o sistema decide, todos os dias úteis, quem deve ser contatado e por qual canal.

## Quem usa

| Perfil | O que faz |
|---|---|
| Operador | Importa lotes, consulta devedores e acompanha os disparos |
| Gestor | Tudo do operador, mais configurar a régua, marcar dívidas como quitadas e gerenciar operadores |
| Administrador | Tudo do gestor, mais gerenciar todos os usuários, consultar a auditoria e excluir devedores |

## Requisitos funcionais

| ID | Requisito | Situação |
|---|---|:---:|
| RF01 | Enviar planilhas CSV, XLSX e XLS | ✅ |
| RF02 | Processar em segundo plano, mostrando o progresso | ✅ |
| RF03 | Validar cada linha e gerar relatório de erros, com download em CSV | ✅ |
| RF04 | Configurar a régua: canal, atraso, horário e mensagem | ✅ |
| RF05 | Listar devedores com filtros por status, prazo e canal | ✅ |
| RF06 | Disparar automaticamente conforme a régua ativa | ✅ |
| RF07 | Registrar o resultado de cada tentativa | ✅ |
| RF08 | Mostrar disparos, taxa de entrega e conversão | ✅ |
| RF09 | Autenticar usuários com perfis | ✅ |
| RF10 | Gerenciar usuários conforme o escopo de cada perfil | ✅ |
| RF11 | Consultar o log de auditoria | ✅ |
| RF12 | Excluir todos os dados de um devedor (LGPD, art. 18) | ✅ |

## Requisitos não funcionais

| ID | Requisito | Resultado |
|---|---|---|
| RNF01 | 100 usuários simultâneos sem degradação | 0% de falhas no teste de carga |
| RNF02 | Respostas da API abaixo de 300 ms no P95 | 75 a 99 ms |
| RNF03 | Arquivos de até 50.000 registros | 115,7 s, nenhum rejeitado |
| RNF04 | JWT de curta duração com refresh token | 15 minutos e 7 dias |
| RNF05 | Dados sensíveis criptografados em repouso | Valor da dívida cifrado pela aplicação, além do disco e do banco |
| RNF06 | Cobertura mínima de 80% no back-end | Cerca de 97% |
| RNF07 | Pipeline bloqueia o deploy se testes ou Quality Gate falharem | Quatro checks obrigatórios |
| RNF08 | Métricas no formato Prometheus | Disponíveis em `/metrics` |
| RNF09 | Serviços em contêineres com Docker Compose | Sim; em produção, o banco é gerenciado (RDS) |

Os números de desempenho foram medidos em ambiente local. Veja como em [Testes e desempenho](https://github.com/MarieleV/PlataformaCobranca/wiki/Testes-e-desempenho).

## Regras de negócio

| ID | Regra |
|---|---|
| RN01 | Só usuários autenticados importam lotes |
| RN02 | A régua só funciona com ao menos uma regra válida |
| RN03 | No máximo uma comunicação bem-sucedida por devedor, canal e dia. Falhas não contam |
| RN04 | Linha com CPF ou CNPJ inválido é rejeitada |
| RN05 | Disparos só em dias úteis, das 8h às 20h (Brasília), fora de feriados |
| RN06 | Cada perfil tem um escopo; o gestor só gerencia operadores |
| RN07 | Até 4 tentativas por comunicação, com 30 minutos entre elas |
| RN08 | Contato inválido (*bounce*) é falha definitiva, sem reenvio |

## Fora do escopo

Pagamentos e boletos, portal para o devedor, negociação e parcelamento, integração direta com ERPs, ligações automáticas e aplicativo para celular.

Personas, casos de uso e análise de concorrentes estão no [RFC](https://github.com/MarieleV/PlataformaCobranca/blob/main/docs/RFC.md).
