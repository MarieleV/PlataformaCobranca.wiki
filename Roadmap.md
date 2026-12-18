# Roadmap

Situação em dezembro de 2026. O andamento de cada item fica nas [issues](https://github.com/MarieleV/PlataformaCobranca/issues).

## Em andamento

- **Prometheus e Grafana em produção.** Código pronto; falta o deploy.

## Próximas melhorias

| Item | Por que importa |
|---|---|
| `Content-Security-Policy` | Mais uma barreira contra scripts injetados |
| Expurgo da auditoria após 90 dias | Previsto no RFC; reduz a guarda de dados pessoais |
| Dividir o bundle do front-end por página | O arquivo principal tem cerca de 700 kB |
| Aviso de que `{valor}` já inclui `R$` | Evita o símbolo duplicado nas mensagens |

## Para uso real

| Item | Depende de |
|---|---|
| SMS e WhatsApp reais | Conta na Twilio |
| Mensagens de WhatsApp iniciadas pela empresa | Templates aprovados pela Meta |
| Confirmação de entrega | Webhooks dos provedores |
| Região de São Paulo e mais de uma zona | Orçamento de produção |
| Infraestrutura como código | Recriar o ambiente com Terraform ou similar |
| Domínio próprio | Registro do domínio |

## Concluído

| Quando | Entrega |
|---|---|
| Agosto de 2026 | Protótipo das telas, base do back-end e pipeline de CI |
| Outubro de 2026 | Validação de CPF/CNPJ e primeiros testes automatizados |
| Novembro de 2026 | Importação, régua, disparos, dashboard, usuários e auditoria |
| 17/11/2026 | Primeiro deploy na AWS |
| 23/11/2026 | Filtro por canal e teste de carga |
| 24/11/2026 | E-mail real validado em produção |
| 30/11/2026 | Demonstração da régua com envio real de e-mail |
