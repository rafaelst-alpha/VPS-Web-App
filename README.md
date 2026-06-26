

# VPS Fetch/Write

Aplicação web minimalista construída com **Node.js + Express** que demonstra operações de leitura (GET) e escrita (POST) em uma VPS, com suporte opcional a **PostgreSQL**. Quando nenhum banco de dados está configurado, a aplicação funciona inteiramente em memória.

---

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Configuração](#configuração)
- [Execução](#execução)
- [Endpoints da API](#endpoints-da-api)
- [Interface Web](#interface-web)
- [Observabilidade](#observabilidade)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Notas Técnicas](#notas-técnicas)

---

## Visão Geral

O objetivo desta aplicação é servir como **demo funcional** para validar que uma VPS está corretamente configurada para rodar aplicações Node.js com capacidade de:

- Servir arquivos estáticos (frontend)
- Responder a requisições REST (GET e POST)
- Persistir dados em PostgreSQL (ou em memória como fallback)
- Rastrear métricas simples (page views e writes)

---

## Arquitetura

```
┌──────────────┐       ┌──────────────────────┐       ┌────────────────┐
│   Browser    │──────▶│   Express (Node.js)   │──────▶│  PostgreSQL    │
│  index.html  │◀──────│   server.js           │◀──────│  (opcional)    │
└──────────────┘       └──────────────────────┘       └────────────────┘
                              │
                              ▼
                       In-memory fallback
                       (se DATABASE_URL não
                        estiver definida)
```

---

## Pré-requisitos

| Requisito | Versão mínima |
|-----------|---------------|
| Node.js   | 18+           |
| npm       | 9+            |
| PostgreSQL| 13+ *(opcional)* |

---

## Instalação

```bash
# Clone o repositório
git clone <url-do-repositorio>
cd vps-fetch-write

# Instale as dependências
npm install
```

---

## Configuração

A aplicação utiliza **variáveis de ambiente**:

| Variável       | Obrigatória | Padrão  | Descrição |
|----------------|-------------|---------|-----------|
| `PORT`         | Não         | `3000`  | Porta HTTP em que o servidor escuta |
| `DATABASE_URL` | Não         | *(vazio — modo in-memory)* | Connection string do PostgreSQL (ex.: `postgresql://user:pass@host:5432/db`) |

### Modo In-Memory (padrão)

Se `DATABASE_URL` não for definida, a aplicação armazena contadores em memória. Os dados são perdidos ao reiniciar o processo.

### Modo PostgreSQL

Defina `DATABASE_URL` e a aplicação criará automaticamente as tabelas necessárias na inicialização:

```bash
export DATABASE_URL="postgresql://usuario:senha@localhost:5432/demo"
```

> **SSL automático:** A aplicação detecta provedores cloud conhecidos (AWS, Render, Railway, Supabase, Azure, GCP, Neon, Timescale, Heroku) na connection string e habilita SSL automaticamente com `rejectUnauthorized: false`.

---

## Execução

```bash
# Iniciar o servidor
npm start

# Ou diretamente
node server.js
```

O servidor estará disponível em `http://localhost:3000` (ou na porta configurada).

---

## Endpoints da API

### `GET /`

Serve o frontend estático (`public/index.html`) e registra um **page view** a cada acesso.

---

### `GET /api/time`

Retorna o horário atual do servidor.

**Resposta:**
```json
{
  "ok": true,
  "time": "2026-06-26T16:20:00.000Z"
}
```

---

### `POST /api/demo-write`

Registra um evento de escrita e retorna o total acumulado.

**Resposta:**
```json
{
  "ok": true,
  "total": 42
}
```

**Erro (500):**
```json
{
  "ok": false,
  "error": "mensagem de erro"
}
```

---

### `GET /api/metrics`

Retorna as métricas atuais da aplicação.

**Resposta (com banco):**
```json
{
  "pageViews": 150,
  "writes": 42,
  "db": true
}
```

**Resposta (in-memory):**
```json
{
  "pageViews": 10,
  "writes": 3,
  "db": false
}
```

---

## Interface Web

A página `index.html` oferece uma interface simples com três seções:

| Seção | Descrição |
|-------|-----------|
| **Read: Fetch Data** | Botão que chama `GET /api/time` e exibe o horário do servidor |
| **Write: Save an Event** | Botão que chama `POST /api/demo-write` e exibe o total de escritas |
| **Metrics (Live)** | Painel que exibe as métricas em tempo real via `GET /api/metrics` |

A interface também possui integração opcional com **Umami Analytics** (comentada por padrão no HTML). Para ativar, descomente o bloco `<script>` do Umami no `index.html`.

---

## Observabilidade

- **Métricas internas:** Disponíveis em `/api/metrics` — útil para monitoramento rápido durante testes ou demonstrações.
- **Umami Analytics (opcional):** Rastreamento de eventos `fetch_data` e `write_data` no frontend, apontando para `https://analytics.grupomultilaser.tech`.
- **Logs no console:** O servidor imprime `Listening on <PORT>` ao iniciar e `DB ready` quando a conexão com PostgreSQL é estabelecida.

---

## Estrutura do Projeto

```
vps-fetch-write-demo/
├── server.js          # Servidor Express — API + lógica de persistência
├── package.json       # Metadados e dependências do projeto
└── public/
    └── index.html     # Frontend estático (SPA simples)
```

---

## Notas Técnicas

- **ESM (ES Modules):** O projeto usa `"type": "module"` no `package.json`, portanto utiliza `import`/`export` ao invés de `require`.
- **Fallback gracioso:** Se a conexão com o banco falhar durante a inicialização, a aplicação automaticamente reverte para o modo in-memory sem interromper o serviço.
- **Sem ORM:** As queries SQL são executadas diretamente via `pg.Pool` para manter a simplicidade.
- **Tabelas criadas automaticamente:** `pageviews` e `writes`, ambas com `id SERIAL` e `at TIMESTAMP DEFAULT NOW()`.

---

## Dependências

| Pacote    | Versão   | Finalidade |
|-----------|----------|------------|
| `express` | ^4.19.2  | Framework HTTP / servidor web |
| `pg`      | ^8.12.0  | Driver PostgreSQL para Node.js |
```

