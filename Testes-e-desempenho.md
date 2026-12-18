# Testes e desempenho

## Testes automatizados

| Parte | Ferramentas | Volume | Cobertura |
|---|---|---|---|
| Back-end | pytest, com SQLite temporário e Redis simulado | Cerca de 800 testes | ~97% |
| Front-end | Vitest e Testing Library | Cerca de 70 testes | ~91% da lógica (`lib`, `hooks`, `auth`) |

O CI exige no mínimo 80% nos dois. As telas são validadas à mão, com o [roteiro de testes](https://github.com/MarieleV/PlataformaCobranca/blob/main/front-end/ROTEIRO_TESTES.md).

Os testes do back-end não usam PostgreSQL. Por isso o CI tem um job só para as migrações, que roda em um PostgreSQL 15 real.

### O que os testes protegem

| Regra | Exemplo em `back-end/tests/test_elegiveis.py` |
|---|---|
| A regra atinge só o dia exato de atraso | `test_so_quem_tem_exatamente_o_prazo_da_regra` |
| Quem já recebeu hoje não recebe de novo no canal (RN03) | `test_quem_ja_recebeu_hoje_no_canal_sai_da_lista` |
| Uma falha não impede nova tentativa | `test_tentativa_sem_sucesso_nao_conta_e_permite_reenvio` |
| Cada canal tem o próprio limite | `test_envio_em_outro_canal_nao_bloqueia` |

### Rodar

```powershell
# back-end
cd back-end
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
pytest --cov=app

# front-end, em outro terminal, a partir da raiz
cd front-end
npm run verificar
```

## Teste de carga

Medições de 23/11/2026 com o k6, em ambiente local: notebook com Intel i3-7020U e 4 GB de RAM, rodando todos os serviços e o próprio k6.

| Cenário | P95 | Falhas | Meta (P95 < 300 ms) |
|---|---|---|:---:|
| 100 usuários, base de ~5.000 devedores | 75 e 99 ms (duas rodadas) | 0% | ✅ |
| 100 usuários, base de ~55.000 devedores | 225 ms | 0% | ✅ |
| Estresse, com cerca de 3 vezes mais requisições | 976 ms | 1,62% | Fora do critério: mostra o limite da máquina |

O lote de 50.000 registros foi processado em 115,7 s, cerca de 25.900 registros por minuto (meta: 10.000), sem rejeições.

Os números valem para essa máquina. Em produção, some a latência de rede até a região da AWS.

### O que o teste revelou

As primeiras rodadas reprovaram, com P95 de 5,4 s. As causas:

1. **Consultas demais no dashboard.** O gráfico fazia uma consulta por dia; agora faz uma só.
2. **Conexões presas.** A autenticação segurava a conexão do banco enquanto a rota esperava uma thread. Sob carga, todos esperavam por todos até o limite de 30 s. Agora a conexão volta ao pool antes de a rota rodar.
3. **Erro na medição.** Parte das falhas vinha da rede do Docker no Windows. O k6 passou a rodar na mesma rede da API.

Passo a passo, capturas e diagnóstico em [`carga/README.md`](https://github.com/MarieleV/PlataformaCobranca/blob/main/carga/README.md).
