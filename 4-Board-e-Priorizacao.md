# Board e Gestão de Demandas

Usamos fluxo Kanban para organizar o trabalho.

---

# Colunas

1. Backlog
2. Priorizado (Ready)
3. Em andamento (Doing)
4. Em revisão (Code Review)
5. Em teste (QA)
6. Pronto para deploy
7. Done
8. Bloqueado

---

# Regras de fluxo

## Para entrar em Ready

Card precisa ter:

- descrição clara
- critérios de aceite
- dependências mapeadas

---

## Doing

Limite WIP:

- máximo **2 cards por dev**

---

## Done

Um card só é concluído se:

- testes OK
- critérios de aceite atendidos
- documentação atualizada

# Template de Card

## Problema / Contexto

Descrever o problema.

---

## Solução esperada

Descrever comportamento esperado.

---

## Critérios de aceite

- [ ] critério 1
- [ ] critério 2
- [ ] critério 3

---

## Regras de negócio

Detalhes importantes.

---

## Dependências

Links ou sistemas envolvidos.

---

## Impacto em métricas

Qual métrica do produto pode melhorar.

---

## Links

Mockups  
ADRs  
Documentação

# Estratégia de Priorização

Método usado: **RICE**

RICE =

Reach × Impact × Confidence ÷ Effort

---

## Regras

Prioridade definida conforme fase do produto:

- MVP
- Crescimento
- Escala

---

## Exceções

Podem furar fila:

- bugs críticos
- segurança
- compliance

Sempre com justificativa documentada.