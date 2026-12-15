# Python e frameworks

Versões vistas em dez/2026 (confirme antes de ensinar): Python 3.15 (out/2026: lazy imports, profiler
de amostragem com visão de tasks asyncio), Django 6.1 (ago/2026: *fetch modes* de campos, `on_delete`
no nível do banco). Fontes: [Python 3.15](https://docs.python.org/3/whatsnew/3.15.html),
[Django 6.1](https://docs.djangoproject.com/en/6.1/releases/6.1/).

## O que precisa ficar sólido

**Concorrência.** I/O-bound: asyncio ou threads. CPU-bound: processos (ou build free-threaded, com
ressalvas de compatibilidade de extensões). Asyncio é cooperativo: só troca de task em um `await` que
realmente suspende. Uma chamada síncrona de 200 ms congela todas as requisições daquele processo.

**Concorrência limitada.** `gather` em 50 mil itens cria 50 mil tasks; `Semaphore` limita a execução,
mas não a criação nem a memória. Para volume, use lotes ou fila limitada com N workers (backpressure).
`TaskGroup` cancela as irmãs na falha; `gather` sem `return_exceptions` propaga a primeira exceção e
deixa as outras rodando.

**Cancelamento.** `CancelledError` herda de `BaseException`: capturou para limpar, relance.

**Django ORM.** QuerySet lazy; N+1; `select_related` (JOIN, FK/OneToOne) vs `prefetch_related` (query
extra, join em Python); `F()` para update atômico; `select_for_update` dentro de `atomic`;
`transaction.on_commit` para enfileirar; `iterator()` para volume; `bulk_*` não chama `save()` nem
signals.

**DRF.** Serializer valida e representa, não é camada de negócio; `get_queryset` filtrando por dono
evita IDOR; permissão de objeto só roda via `get_object()` (não em listagem); cursor pagination;
throttling nativo não é defesa contra DDoS e não é exato sob concorrência.

**FastAPI.** `def` vai para um threadpool limitado; `async def` roda no event loop. `BackgroundTasks`
vive no processo: morreu o pod, perdeu o trabalho. Recursos compartilhados (pool, HTTP client) no
`lifespan`, não por request.

**SQLAlchemy async.** Uma `AsyncSession` não é segura entre tasks concorrentes; lazy loading implícito
falha em async (use `selectinload`); `expire_on_commit=False` é comum; pool total = processos ×
(`pool_size` + `max_overflow`).

**Migrations sem downtime.** Expand → backfill em lotes → contract. Em Postgres: índice
`CONCURRENTLY`, `lock_timeout`, constraint `NOT VALID` e depois `VALIDATE`.

**Testes.** Banco real para query e transação; mock na fronteira externa; testes de concorrência
precisam de transações reais (`TransactionTestCase`, não `TestCase`).

## Banco de perguntas (gabarito interno)

1. *Endpoint `async def` chama `requests.get` (300 ms). Com 50 requisições simultâneas em um worker, o
   que acontece com a latência?* → bloqueia o loop; serializa; a última espera ~15 s; health check
   também falha. Corrigir: client async, `def`, ou `to_thread`. Detectar: event loop lag.
2. *Trocar para `def` resolve tudo?* → vai para threadpool, concorrência limitada ao tamanho dele;
   satura com dependência lenta; timeout continua necessário.
3. *Job lê `status='pending'` com OFFSET/LIMIT e muda o status de cada lote. Por que sobram linhas?* →
   o conjunto encolhe enquanto o offset avança, pulando linhas. Keyset por id, ou sempre a primeira
   página; com vários workers, `FOR UPDATE SKIP LOCKED`.
4. *`task.delay(order.id)` dentro de `atomic()`: qual bug intermitente?* → worker roda antes do commit
   (DoesNotExist) ou a transação faz rollback e a task já saiu. `on_commit` resolve isso, mas não o
   crash entre commit e enqueue → outbox.
5. *`prefetch_related('items')` e depois `order.items.filter(...)` no loop. Por que o N+1 voltou?* →
   `filter` gera nova query e ignora o cache; usar `Prefetch(queryset=..., to_attr=...)`.
6. *8 pods × 4 workers × pool 10+10. Postgres com `max_connections=200`. O que ocorre no deploy?* → até
   640 conexões; rolling update soma pods novos; PgBouncer ou pool menor; modo transaction afeta
   estado de sessão.
7. *Celery com `acks_late=True`: o que muda?* → reentrega se o worker cair; exige idempotência; no
   Redis, `visibility_timeout` menor que a task causa execução duplicada.

## Exercícios

- Crawler com 10 mil URLs, memória constante, limite por host, timeout total e cancelamento limpo.
- Endpoint DRF com N+1 plantado: provar com contagem de queries no teste, corrigir, travar regressão.
- Duas transações disputando o mesmo saldo: reproduzir o lost update e corrigir de duas formas.
