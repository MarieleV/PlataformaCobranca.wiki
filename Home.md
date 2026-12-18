# Plataforma de Cobrança Automatizada

A plataforma importa planilhas de devedores, aplica uma régua de cobrança configurável e dispara mensagens por e-mail, SMS e WhatsApp. Reenvia o que falhou, registra cada ação na auditoria e trata os dados conforme a LGPD.

É o Trabalho de Conclusão de Curso de Mariele Vieira da Silva (Engenharia de Software, Católica SC), em parceria com a Consulth Soluções Empresariais. Está em produção em <https://cobranca-tcc.duckdns.org>.

![Dashboard com indicadores de disparos, taxa de entrega e volume por dia](https://raw.githubusercontent.com/MarieleV/PlataformaCobranca/main/docs/imagens/dashboard.png)

## Por onde começar

| Você quer... | Leia |
|---|---|
| Entender o problema e o que o sistema faz | [Produto e requisitos](https://github.com/MarieleV/PlataformaCobranca/wiki/Produto-e-requisitos) |
| Usar o sistema no dia a dia | [Guia de uso](https://github.com/MarieleV/PlataformaCobranca/wiki/Guia-de-uso) |
| Entender como ele foi construído | [Arquitetura](https://github.com/MarieleV/PlataformaCobranca/wiki/Arquitetura) e [Modelo de dados](https://github.com/MarieleV/PlataformaCobranca/wiki/Modelo-de-dados) |
| Saber por que cada escolha foi feita | [Registro de ADRs](https://github.com/MarieleV/PlataformaCobranca/wiki/Registro-de-ADRs) |
| Rodar na sua máquina | [Ambiente local](https://github.com/MarieleV/PlataformaCobranca/wiki/Ambiente-local) |
| Integrar com a API | [API REST](https://github.com/MarieleV/PlataformaCobranca/wiki/API-REST) |
| Contribuir com código | [Como contribuir](https://github.com/MarieleV/PlataformaCobranca/wiki/Como-contribuir) |
| Publicar ou operar a produção | [Deploy e CI/CD](https://github.com/MarieleV/PlataformaCobranca/wiki/Deploy-e-CI-CD) |
| Resolver um erro | [Problemas comuns](https://github.com/MarieleV/PlataformaCobranca/wiki/Problemas-comuns) |

## O ciclo em uma figura

```mermaid
flowchart LR
    A["Importar lote<br/>CSV, XLSX ou XLS"] --> B["Validar<br/>linha a linha"]
    B --> C["Aplicar a régua<br/>atraso, canal e horário"]
    C --> D["Disparar<br/>e-mail, SMS, WhatsApp"]
    D --> E["Acompanhar<br/>entrega e conversão"]
```

## Situação atual

| Parte | Situação |
|---|---|
| Importação, régua, disparos, dashboard, usuários e auditoria | Em produção |
| E-mail real (SendGrid) | Validado em produção; ligado só em demonstrações |
| SMS e WhatsApp reais (Twilio) | Cliente implementado, conta não configurada; funcionam no modo simulado |
| Prometheus e Grafana | Prontos para o ambiente local; a ida para a produção está em andamento |

O que falta está em [Roadmap](https://github.com/MarieleV/PlataformaCobranca/wiki/Roadmap).

## Wiki e repositório

A Wiki explica e orienta. A especificação detalhada fica no repositório, versionada junto com o código: [RFC](https://github.com/MarieleV/PlataformaCobranca/blob/main/docs/RFC.md), [registro do deploy](https://github.com/MarieleV/PlataformaCobranca/blob/main/docs/DEPLOY.md), [back-end](https://github.com/MarieleV/PlataformaCobranca/blob/main/back-end/DOC.md), [front-end](https://github.com/MarieleV/PlataformaCobranca/blob/main/front-end/README.md), [guia da AWS](https://github.com/MarieleV/PlataformaCobranca/blob/main/deploy/README.md) e [teste de carga](https://github.com/MarieleV/PlataformaCobranca/blob/main/carga/README.md). Se os dois divergirem, vale o repositório.
