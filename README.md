# ArbBot Dynamic

Projeto: bot de arbitragem BRL/USDT com API para integração (pronto para deploy no Render).

## Visão geral
ArbBot Dynamic é um projeto que implementa uma estratégia básica dinâmica de arbitragem (comprar na queda, vender na alta), expondo uma API (FastAPI) que pode ser consumida por um app (ex.: Base44). O repositório contém um bot (simulado por padrão), endpoints para controle e um Dockerfile para deploy.

> Observação de segurança: este repositório contém código de demonstração. Antes de conectar chaves reais da Binance, **não habilite withdraw** nas API keys e teste em sandbox.

---

## Estrutura do repositório


---

## Endpoints principais (demo)

- `GET /api/v1/status` — retorna se o bot está rodando
- `GET /api/v1/prices` — retorna preço atual (simulado em demo)
- `GET /api/v1/trades` — lista de trades registrados
- `POST /api/v1/strategy/start` — inicia execução do bot
- `POST /api/v1/strategy/stop` — para execução do bot
- `GET /api/v1/strategy/config` — mostra config da estratégia
- `POST /api/v1/strategy/config` — atualiza config (ex: drop_pct, rise_pct, cooldown)

---

## Como testar localmente (rápido)

1. Instale Docker e docker-compose.  
2. Copie `.env.example` para `.env` e ajuste variáveis (quando usar keys reais).  
3. Execute:
```bash
docker compose up --build
