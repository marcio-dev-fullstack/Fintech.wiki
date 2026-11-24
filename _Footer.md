# 🛡️ FinTech API v1 — Documentação Oficial

Bem-vindo à documentação técnica completa da **FinTech API v1**, uma plataforma RESTful corporativa construída com **Laravel 11**, **PHP 8.3**, **PostgreSQL 16** e **Redis 7**, projetada para operações financeiras de alta concorrência, rastreabilidade e segurança rigorosa.

---

## 📋 Índice Rápido

* [⚡ 1. Quick Start & Instalação](#-1-quick-start--instalação)
* [🏗️ 2. Arquitetura & Segurança](#️-2-arquitetura--segurança)
  * [Clean Architecture no Laravel](#21-clean-architecture-no-laravel)
  * [Fluxo Transacional & Concorrência](#22-fluxo-transacional--concorrência)
  * [Matriz OWASP API Security Top 10](#23-matriz-owasp-api-security-top-10)
  * [Precisão Monetária (Zero Float)](#24-precisão-monetária-zero-float)
* [📡 3. Referência da API (v1)](#-3-referência-da-api-v1)
  * [Autenticação (`/api/v1/auth`)](#31-autenticação-apiv1auth)
  * [Contas Bancárias (`/api/v1/accounts`)](#32-contas-bancárias-apiv1accounts)
  * [Transações Financeiras (`/api/v1/transactions`)](#33-transações-financeiras-apiv1transactions)
  * [Tratamento de Erros & Status HTTP](#34-tratamento-de-erros--status-http)
* [🧪 4. Testes Automatizados](#-4-testes-automatizados)
* [📞 5. Suporte & Engenharia](#-5-suporte--engenharia)

---

## ⚡ 1. Quick Start & Instalação

Suba toda a infraestrutura isolada (**PHP 8.3**, **PostgreSQL 16**, **Redis 7** e **Nginx**) em poucos passos utilizando Docker:

```bash
# 1. Clonar o repositório
git clone https://github.com/marcio-dev-fullstack/Fintech.git
cd Fintech

# 2. Configurar variáveis de ambiente
cp .env.example .env

# 3. Subir os containers em background
docker compose up -d --build

# 4. Instalar dependências, gerar chave e rodar migrations
docker compose exec app composer install
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate
```

> **🌐 URL Base da API:** `http://localhost:8080/api/v1`

---

## 🏗️ 2. Arquitetura & Segurança

### 2.1 Clean Architecture no Laravel

A base de código separa rigorosamente a camada de transporte HTTP das regras de domínio financeiro:

* **`app/Http/Controllers/Api`:** Controladores enxutos responsáveis apenas por receber requisições e retornar `API Resources`.
* **`app/Http/Requests`:** Validação declarativa de entrada, tipos e regras de formato antes da execução da lógica.
* **`app/Policies`:** Controle de autorização granular (`AccountPolicy`) garantindo isolamento entre contas de diferentes usuários.
* **`app/Services`:** Camada central de negócios (`TransferService`), encapsulando transações ACID e regras financeiras.
* **`app/Exceptions`:** Exceções de domínio tipadas (`InsufficientBalanceException`, `InvalidTransactionException`) tratadas globalmente.

### 2.2 Fluxo Transacional & Concorrência

Em sistemas financeiros, requisições simultâneas podem causar *Race Conditions* (gasto duplo). O `TransferService` resolve isso através do seguinte fluxo determinístico:

1. **Verificação de Idempotência:** Consulta o Redis pelo cabeçalho `X-Idempotency-Key`. Se a chave já existir, retorna imediatamente o recibo original sem reprocessar.
2. **Transação Atômica (`DB::transaction`):** Garante que o débito no pagador, o crédito no recebedor e o registro no extrato ocorram como uma única unidade indivisível.
3. **Pessimistic Locking (`lockForUpdate`):** Executa `SELECT ... FOR UPDATE` nos registros das contas envolvidas. Os IDs das contas são ordenados antes do bloqueio para prevenir *deadlocks* no PostgreSQL.
4. **Liquidação em Centavos:** Valida se `balance >= amount` utilizando inteiros (`bigInteger`) e atualiza os saldos.
5. **Persistência & Cache:** Registra a transação imutável na tabela `transactions` e salva a resposta no Redis vinculada à chave de idempotência.

### 2.3 Matriz OWASP API Security Top 10

| Código | Risco de Segurança | Implementação Técnica |
| :--- | :--- | :--- |
| **API1:2023** | Broken Object Level Authorization (BOLA/IDOR) | `AccountPolicy` valida a propriedade da conta em todos os endpoints de saldo, extrato e transferência. |
| **API2:2023** | Broken Authentication | Tokens revogáveis via Laravel Sanctum com expiração configurada e senhas em **Bcrypt / Argon2id**. |
| **API4:2023** | Unrestricted Resource Consumption | *Rate Limiting* via Redis: **10 req/min** no login e **30 req/min** em transferências. |
| **API7:2023** | Security Misconfiguration / Headers | Middleware global `SecurityHeaders` injetando `CSP`, `HSTS`, `X-Frame-Options` e `X-Content-Type-Options`. |
| **API8:2023** | Concurrency & Data Integrity | Locks pessimistas (`lockForUpdate`), transações ACID e precisão monetária em centavos (`bigInteger`). |

### 2.4 Precisão Monetária (Zero Float)

Nenhum campo financeiro utiliza tipos de ponto flutuante (`float` ou `double`). Todos os valores são trafegados e armazenados como números inteiros representando **centavos**:

* `100` = **R$ 1,00**
* `15000` = **R$ 150,00**
* `250050` = **R$ 2.500,50**

---

## 📡 3. Referência da API (v1)

Todos os endpoints da API utilizam o prefixo `/api/v1` e esperam/retornam payloads no formato `application/json`.

### 3.1 Autenticação (`/api/v1/auth`)

#### `POST /register`
Cria um novo usuário e gera automaticamente sua conta bancária inicial.

* **Autenticação:** Pública
* **Body JSON:**
```json
{
  "name": "João Silva",
  "email": "joao@exemplo.com",
  "password": "SenhaForte@2026",
  "password_confirmation": "SenhaForte@2026"
}
```

#### `POST /login`
Autentica as credenciais e emite um *Bearer Token* (limite de 10 requisições/minuto).

* **Autenticação:** Pública
* **Body JSON:**
```json
{
  "email": "joao@exemplo.com",
  "password": "SenhaForte@2026"
}
```

#### `POST /logout`
Revoga imediatamente o token de acesso utilizado na requisição.
* **Autenticação:** `Authorization: Bearer <token>`

#### `GET /me`
Retorna os dados cadastrais do usuário autenticado.
* **Autenticação:** `Authorization: Bearer <token>`

---

### 3.2 Contas Bancárias (`/api/v1/accounts`)

> Todos os endpoints abaixo exigem `Authorization: Bearer <token>` e validam propriedade via `AccountPolicy`.

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/v1/accounts` | Lista todas as contas pertencentes ao usuário autenticado. |
| `GET` | `/api/v1/accounts/{account}/balance` | Consulta o saldo atual da conta em centavos. |
| `GET` | `/api/v1/accounts/{account}/statement` | Retorna o histórico paginado de entradas e saídas. |

---

### 3.3 Transações Financeiras (`/api/v1/transactions`)

#### `POST /transfer`
Executa uma transferência atômica entre duas contas utilizando *Pessimistic Locking*.

* **Headers:**
  * `Authorization: Bearer <token>` (Obrigatório)
  * `X-Idempotency-Key: <uuid-v4>` (Recomendado para evitar duplicidade em retentativas)
* **Body JSON:**
```json
{
  "payer_account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "payee_account_id": "9b1deb4d-4c8e-5cfe-0cee-3c1e8c4edc7e",
  "amount": 15000
}
```
* **Resposta (`201 Created`):**
```json
{
  "data": {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "payer_account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "payee_account_id": "9b1deb4d-4c8e-5cfe-0cee-3c1e8c4edc7e",
    "amount": 15000,
    "status": "completed",
    "created_at": "2026-11-24T14:30:00Z"
  }
}
```

#### `POST /deposit`
Simula um aporte financeiro na conta especificada.

* **Headers:** `Authorization: Bearer <token>`
* **Body JSON:**
```json
{
  "account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "amount": 50000
}
```

#### `GET /{transaction}`
Consulta o comprovante detalhado de uma transação específica.

* **Headers:** `Authorization: Bearer <token>`

---

### 3.4 Tratamento de Erros & Status HTTP

| Status HTTP | Significado | Causa Comum |
| :--- | :--- | :--- |
| `200 / 201` | Sucesso | Operação concluída ou recurso criado. |
| `401` | Unauthorized | Token ausente, inválido ou expirado. |
| `403` | Forbidden | Tentativa de acessar ou debitar conta de outro usuário (Bloqueio BOLA/IDOR). |
| `422` | Unprocessable Entity | Erro de validação de payload ou **saldo insuficiente** (`InsufficientBalanceException`). |
| `429` | Too Many Requests | Limite de requisições por minuto excedido (*Rate Limiting*). |

---

## 🧪 4. Testes Automatizados

A aplicação conta com testes de integração que validam regras financeiras, bloqueios de concorrência, idempotência e políticas de acesso:

```bash
docker compose exec app php artisan test
```

---

## 📞 5. Suporte & Engenharia

Desenvolvido por **Zentix Engenharia & Tecnologia**

* 📲 **WhatsApp:** <a href="https://wa.me/5562996466033" target="_blank" rel="noopener noreferrer">(62) 99646-6033</a>
* 📍 **Endereço:** Av. Portugal, 1148, Quadra L29, Lote 1E, Sala C2501, Setor Marista, Goiânia - GO, CEP 74150-030
* 🌐 **Website:** <a href="http://zentix.eng.br/" target="_blank" rel="noopener noreferrer">zentix.eng.br</a>

---

<p align="center">
  <strong>Zentix Engenharia & Tecnologia</strong><br>
  © 2022–2026. Todos os direitos reservados.<br>
  Desenvolvido por: <a href="http://zentix.eng.br/" target="_blank" rel="noopener noreferrer"><strong>ZENTIX</strong></a>
</p>