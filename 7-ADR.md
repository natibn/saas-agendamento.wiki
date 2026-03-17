# Architecture Decision Records (ADR)

ADRs registram decisões técnicas importantes.

---

## Quando criar um ADR?

- escolha de banco
- estratégia de autenticação
- arquitetura multi-tenant
- mensageria
- integrações críticas

---

# Template ADR
# ADR-0001 — Título da decisão

Data: YYYY-MM-DD  
Status: Proposto | Aceito | Depreciado

---

## Contexto

Qual problema estamos resolvendo?

---

## Decisão

Qual solução foi escolhida?

---

## Alternativas consideradas

- opção A
- opção B

---

## Consequências

Trade-offs da decisão.

---

## Plano de adoção

Como será implementado.

---

## Links

PRs  
Issues  
Diagramas

---

**ADR-0001 — Usar fila + worker para notificações e integrações**

* **Data:** 2026-03-16
* **Status:** Aceito

## Contexto

A Plataforma SaaS de Agendamento precisa executar ações que dependem de sistemas externos e que podem falhar ou ficar lentas, como:

* envio de confirmações/lembretes via **WhatsApp**,
* sincronização de eventos com **Google Calendar**.

Essas ações não devem degradar a experiência do usuário (ex.: travar a criação de um agendamento) e precisam de:

* **retries** (re-tentativas) com controle,
* **resiliência** a instabilidade de APIs externas,
* possibilidade de **processamento assíncrono** e **escala independente**.

## Decisão

Adotar uma arquitetura com **fila (message queue)** + **worker (processador assíncrono)** para executar notificações e integrações.

* O **Backend API** realiza o fluxo crítico (ex.: criar agendamento) e **publica um job** na fila para tarefas externas.
* O **Worker** consome jobs e executa:

  * envio WhatsApp,
  * sync Google Calendar,
  * tarefas futuras (ex.: lembretes programados),
  * webhooks/rotinas de billing (fase 3).

## Alternativas consideradas

### Alternativa A — Processar tudo de forma síncrona no Backend API

**Prós**

* Menor complexidade inicial
* Menos componentes para operar

**Contras**

* Alto risco de lentidão no fluxo principal (criar/alterar agendamento)
* Falhas de APIs externas impactam diretamente o usuário
* Retries e timeouts complexos dentro do request
* Dificuldade de escalar separadamente integrações

### Alternativa B — Cron/scheduler sem fila (tarefas em batch)

**Prós**

* Simples para rotinas periódicas
* Bom para lembretes em horários fixos

**Contras**

* Pior para eventos imediatos (confirmação instantânea)
* Sem controle refinado de retries por tarefa
* Menos rastreabilidade e observabilidade por job
* Pode gerar atrasos e duplicidade

## Consequências

### Impactos positivos

* Fluxo principal fica **rápido e confiável** (UX melhor).
* Integrações ganham **resiliência** (retries, backoff, tolerância a falhas).
* Possibilidade de **escala independente** (aumentar workers sem mexer na API).
* Melhor **observabilidade** (logs por job, taxas de falha, fila acumulando).

### Impactos negativos / riscos

* Aumenta a complexidade operacional (fila, worker, monitoramento).
* Necessidade de tratar **idempotência** (evitar duplicar mensagens/eventos).
* Exige desenho de **DLQ (dead-letter queue)** ou mecanismo equivalente para falhas recorrentes.
* Possível atraso em tarefas (fila cheia) se não houver monitoramento.

## Métricas de sucesso

* **Tempo de resposta** do “criar agendamento” (p95) reduzido/estável
* **Taxa de falhas** de integrações < X%
* **Tempo médio** de processamento de jobs dentro do SLA (ex.: confirmação em até 1 min)
* Backlog de fila sob controle (não cresce continuamente)
