# 🐾 Bang — Agente de IA para Atendimento de Pet Shop

Agente de IA que atende clientes de pet shop no WhatsApp: entende a mensagem, agenda banhos e consulta os agendamentos, com orquestração no n8n e persistência em Postgres.

> Status: projeto funcional em modo de simulação — o backend FastAPI simula as respostas da OpenAI (formato Chat Completions) para desenvolver e testar os fluxos sem custo de API.

## O que ele faz

- Recebe mensagens de clientes no WhatsApp (Evolution API)
- Entende pedidos de agendamento (ex.: banho do pet) e responde como a assistente "Bang"
- Consulta agendamentos existentes no Postgres
- Salva novos agendamentos no Postgres

## Arquitetura

WhatsApp → Evolution API → n8n (workflows) → FastAPI (mock OpenAI) → Postgres

- **n8n**: orquestra os fluxos (agente, consulta e salvamento de agendamento)
- **FastAPI** (`app.py`, porta 5000): endpoint `/mock-api` que simula o Chat Completions da OpenAI
- **Postgres 15** (`petshop_db`): base de agendamentos
- **Evolution API**: conexão com o WhatsApp

## Como rodar

Pré-requisitos: Docker e Docker Compose.

```bash
docker compose up -d
```

Isso sobe o Postgres (porta 5434), o n8n (http://localhost:5678) e a Evolution API (http://localhost:8080). Depois, importe os workflows da pasta `workflows/` no n8n e conecte a instância do WhatsApp na Evolution API. O backend FastAPI sobe com:

```bash
uvicorn app:app --host 0.0.0.0 --port 5000 --reload
```

## Estrutura

- `app.py` — backend FastAPI com o mock do endpoint OpenAI
- `docker-compose.yml` — Postgres, n8n e Evolution API
- `workflows/` — fluxos n8n (JSON): `agente_ia_petshop_bang.json`, `consultar_agendamento_postgres.json`, `salvar_agendamento_postgres.json`

## Tecnologias

Python · FastAPI · n8n · Evolution API · PostgreSQL · Docker

## Próximos passos

- Trocar o mock pela chamada real à OpenAI
- Mover as credenciais do `docker-compose.yml` para `.env`
- Testes automatizados dos fluxos
