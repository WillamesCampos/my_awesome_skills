# Bancos de dados

PostgreSQL 19 saiu em 19/nov/2026 (`REPACK`, inclusive `CONCURRENTLY`, melhorias em autovacuum e em
checagem de FK): [release notes](https://www.postgresql.org/docs/19/release-19.html). Confira a versão
do projeto e a do serviço gerenciado antes de recomendar recurso novo.

## O que precisa ficar sólido

**Índices.** B-tree composto serve melhor igualdade primeiro, depois range/ordenação. Parcial para
subconjunto quente; `INCLUDE` para index-only scan (que depende do visibility map); GIN para
JSONB/array/full-text; BRIN para dado fisicamente ordenado. Cada índice custa escrita, espaço e pode
impedir HOT updates. Seq scan não é bug: com baixa seletividade, é a escolha certa.

**Plano.** `EXPLAIN (ANALYZE, BUFFERS)`: compare linhas estimadas e reais; estimativa ruim leva a join
ruim. Olhe `loops`, `Rows Removed by Filter` e sort em disco. Latência também pode ser lock, pool ou
rede: se o plano é rápido e o endpoint lento, saia do banco.

**MVCC e isolamento.** UPDATE cria nova versão; transação longa segura vacuum e gera bloat. Read
Committed (padrão) tira snapshot por comando; Repeatable Read, por transação, e aborta em conflito de
escrita, mas permite write skew; Serializable detecta e aborta: a aplicação precisa de retry.

**Locks.** `FOR UPDATE`, `SKIP LOCKED` para fila, advisory lock, optimistic locking com versão.
Deadlock: ordem consistente. DDL esperando lock enfileira as leituras atrás dele.

**Idempotência no banco.** Constraint única + `INSERT ... ON CONFLICT`; "SELECT e depois INSERT" tem
corrida.

**Escala, nesta ordem.** Query e índice → pool → cache → réplica de leitura (com lag) → partição →
sharding. Particionar ajuda retenção e pruning; não acelera consulta que não filtra pela chave.

**Redis/Valkey.** Comandos atômicos, estruturas, TTL, política de eviction. Cache-aside, stampede
(single-flight, jitter, stale-while-revalidate), hot key. Lock com TTL não garante exclusão se o
processo pausar: use fencing token. Pub/Sub não persiste; Streams sim.

**MongoDB.** Modelar por padrão de acesso; embed vs reference; documento crescente; ordem ESR
(equality, sort, range); read/write concern; transações existem, mas custam.

**Vetores no Postgres (pgvector).** Busca exata tem recall perfeito e escala linearmente; HNSW tem bom
trade-off recall/latência e custa memória e build; IVFFlat constrói rápido e depende de dados
representativos. O operador da query precisa casar com a operator class do índice. Filtro + ANN pode
devolver menos que k: iterative scan, índice parcial ou partição. Meça recall contra a busca exata.

## Banco de perguntas (gabarito interno)

1. *Índice em `(created_at, tenant_id)`, query filtra tenant e últimos 7 dias. O que está errado?* →
   range na frente varre 7 dias de todos os tenants; `(tenant_id, created_at)`.
2. *Dois requests leem saldo 100 e debitam 80. Read Committed impede?* → não; lost update. UPDATE
   condicional atômico, `FOR UPDATE`, versão ou isolamento maior com retry.
3. *Dois médicos saem do plantão ao mesmo tempo, cada um checando que há outro. Repeatable Read
   resolve?* → não: write skew, linhas diferentes. Serializable ou materializar o conflito.
4. *Índice criado e o planner não usa. Três causas?* → baixa seletividade, estatística velha, função ou
   cast na coluna, coluna errada na frente, tabela pequena.
5. *Cache com TTL de 5 min em uma chave de 10 mil req/s. O que ocorre ao expirar?* → stampede; single-
   flight, expiração antecipada com jitter, servir stale.
6. *Usuário salva, recarrega e vê o dado antigo. Só com réplica de leitura. Opções?* → replication lag;
   read-your-writes: primário por janela, LSN, sessão fixa; custo de cada uma.
7. *Busca vetorial com `WHERE tenant_id = X LIMIT 10` devolve 2. Por quê?* → filtro aplicado após os
   candidatos do índice aproximado.

## Exercícios

- Tabela com 5 milhões de linhas sintéticas: prever o plano, rodar, explicar a diferença.
- Fila em Postgres com `SKIP LOCKED`, retry e recuperação de worker morto.
- Curva recall@10 × latência variando `ef_search`, comparada à busca exata.
