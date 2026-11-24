# 🛡️ FinTech API v1 — Wiki Oficial

Bem-vindo à documentação técnica da **FinTech API v1**, uma plataforma RESTful corporativa construída com **Laravel 11**, **PHP 8.3**, **PostgreSQL 16** e **Redis 7**, projetada para operações financeiras de alta concorrência e segurança rigorosa.

---

## 🗺️ Índice da Wiki

* **1. Arquitetura & Design**
  * [Visão Geral da Arquitetura](#1-visão-geral-da-arquitetura)
  * [Fluxo Transacional & Concorrência](#2-fluxo-transacional--concorrência)
* **2. Segurança & Conformidade**
  * [Matriz OWASP API Security Top 10](#3-matriz-owasp-api-security-top-10)
  * [Idempotência & Precisão Monetária](#4-idempotência--precisão-monetária)
* **3. Guia do Desenvolvedor**
  * [Setup Local com Docker](#5-setup-local-com-docker)
  * [Referência Rápida da API](#6-referência-rápida-da-api)
  * [Suíte de Testes](#7-suíte-de-testes)

---

## 1. Visão Geral da Arquitetura

A aplicação segue os princípios de **Clean Architecture** adaptados ao ecossistema Laravel, isolando regras de negócio da camada de transporte HTTP:

* **Controllers (`app/Http/Controllers/Api`):** Apenas recebem requisições validadas e delegam o processamento para a camada de serviço, retornando respostas padronizadas via `API Resources`.
* **Form Requests (`app/Http/Requests`):** Validação estrita de payloads e tipagem antes de atingir o domínio.
* **Policies (`app/Policies`):** Autorização granular baseada em propriedade de recursos (`AccountPolicy`).
* **Services (`app/Services`):** Concentram toda a regra de negócio transacional (ex: `TransferService`), garantindo atomicidade e controle de locks.

---

## 2. Fluxo Transacional & Concorrência

Para evitar condições de corrida (*Race Conditions*) onde duas requisições simultâneas poderiam debitar o mesmo saldo, o `TransferService` executa o seguinte ciclo:

1. **Validação de Idempotência:** Verifica no Redis se a chave `X-Idempotency-Key` já foi processada.
2. **Início da Transação ACID:** Abre um bloco `DB::transaction()`.
3. **Bloqueio Pessimista (*Pessimistic Locking*):** Executa `SELECT ... FOR UPDATE` (`lockForUpdate()`) ordenando os IDs das contas envolvidas para evitar *deadlocks* no PostgreSQL.
4. **Verificação de Saldo & Liquidação:** Valida o saldo em centavos (`bigInteger`), efetua o débito/crédito e registra o histórico imutável na tabela `transactions`.
5. **Commit & Cache:** Confirma a transação e armazena o comprovante associado à chave de idempotência.

---

## 3. Matriz OWASP API Security Top 10

| Código OWASP | Vulnerabilidade | Mitigação Implementada na FinTech API |
| :--- | :--- | :--- |
| **API1:2023** | Broken Object Level Authorization (BOLA/IDOR) | Validação obrigatória via `AccountPolicy` em todas as consultas e movimentações. |
| **API2:2023** | Broken Authentication | Laravel Sanctum com tokens revogáveis, expiração definida e hashes Argon2id/Bcrypt. |
| **API4:2023** | Unrestricted Resource Consumption | *Rate Limiting* via Redis (`10 req/min` em login; `30 req/min` em transferências). |
| **API7:2023** | Server Side Request Forgery / Misconfiguration | Middleware `SecurityHeaders` aplicando `CSP`, `HSTS`, `X-Frame-Options` e `NoSniff`. |
| **API8:2023** | Security Misconfiguration / Concurrency | Transações ACID com `lockForUpdate()` e armazenamento monetário em centavos. |

---

## 4. Idempotência & Precisão Monetária

* **Centavos (`bigInteger`):** Nenhum valor financeiro utiliza `float` ou `double`. O valor `15000` representa exatamente **R\$ 150,00**, eliminando erros de ponto flutuante (IEEE 754).
* **Cabeçalho `X-Idempotency-Key`:** Recomendado o envio de um `UUID v4` em endpoints de mutação financeira (`POST /transactions/transfer`). Em caso de timeout ou falha de rede, o cliente pode reenviar a mesma requisição com segurança sem duplicar a transferência.

---

## 5. Setup Local com Docker

```bash
# 1. Clonar o repositório
git clone https://github.com/marcio-dev-fullstack/Fintech.git
cd Fintech

# 2. Configurar ambiente
cp .env.example .env

# 3. Subir containers (PHP 8.3, PostgreSQL 16, Redis 7, Nginx)
docker compose up -d --build

# 4. Instalar dependências e preparar banco
docker compose exec app composer install
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate
```

> **Endpoint Base:** `http://localhost:8080/api/v1`

---

## 6. Referência Rápida da API

### Autenticação (`/api/v1/auth`)
* `POST /register` — Criação de conta de usuário e conta bancária inicial.
* `POST /login` — Emissão de *Bearer Token*.
* `POST /logout` — Revogação imediata do token ativo.
* `GET /me` — Perfil do usuário autenticado.

### Contas (`/api/v1/accounts`)
* `GET /` — Listagem das contas do usuário.
* `GET /{account}/balance` — Consulta de saldo atualizado.
* `GET /{account}/statement` — Extrato financeiro paginado.

### Transações (`/api/v1/transactions`)
* `POST /transfer` — Transferência atômica entre contas (`payer_account_id`, `payee_account_id`, `amount`).
* `POST /deposit` — Simulação de aporte de saldo.
* `GET /{transaction}` — Comprovante detalhado da operação.

---

## 7. Suíte de Testes

Os testes automatizados validam cenários de sucesso, bloqueios de segurança (BOLA/IDOR), saldo insuficiente e idempotência:

```bash
docker compose exec app php artisan test
```

---

### Suporte & Engenharia

Desenvolvido por **Zentix Engenharia & Tecnologia**  
* 🌐 **Website:** [zentix.eng.br](http://zentix.eng.br/)  
* 📲 **WhatsApp:** [(62) 99646-6033](https://wa.me/5562996466033)  
* 📍 **Endereço:** Av. Portugal, 1148, Quadra L29, Lote 1E, Sala C2501, Setor Marista, Goiânia - GO, CEP 74150-030