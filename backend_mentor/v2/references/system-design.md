# System design

Para monolito vs microsserviços, API e modelagem, leia `architecture.md`.

## Roteiro (simulado de 45 min)

1. **Requisitos (5):** funcionais, não funcionais, fora de escopo. Ele pergunta; você não entrega.
2. **Estimativa (5):** QPS médio e de pico, volume, banda. Vale só o número que muda uma decisão.
3. **API e dados (8):** contratos, entidades, padrão de acesso.
4. **Alto nível (10):** fluxo de escrita e de leitura.
5. **Aprofundar (12):** você escolhe o ponto mais fraco.
6. **Falhas e operação (5):** o que cai primeiro, como detecta, como faz rollback.

No simulado, não ajude nem reaja: um entrevistador neutro é parte do treino. No fim, avalie
requisitos, estimativa, desenho, profundidade, trade-offs e comunicação; refaça o ponto mais fraco.

## O que precisa ficar sólido

**Conta rápida.** 1 M req/dia ≈ 12/s de média; pico de 3–10x. Lei de Little: concorrência = taxa ×
latência (200 req/s × 3 s = 600 em voo).

**Entrega.** At-least-once é o normal, então consumidor idempotente: chave de negócio + constraint +
efeito na mesma transação. "Exactly-once" vale dentro de fronteiras específicas; efeito externo
(e-mail, cobrança) continua precisando de idempotency key.

**Dual write.** Gravar no banco e publicar no broker não é atômico. Outbox grava o evento na mesma
transação; um relay publica (polling ou CDC) e pode duplicar.

**Saga.** Transações locais com compensação. Compensar não é desfazer (e-mail enviado). Orquestração
facilita enxergar; coreografia desacopla e esconde o fluxo.

**Consistência.** CAP só fala de partição; no dia a dia o trade-off é latência × consistência (PACELC).
Pergunte por operação: o que acontece se ler um valor de 2 s atrás?

**Filas.** Ordem só dentro da partição/ordering key; poison message exige limite e DLQ com dono; backlog
cresce quando chegada > consumo e escalar consumidor pode derrubar o banco.

**Cache.** Definir staleness aceitável, invalidação, stampede e o que ocorre com o cache frio ou fora.

**Multi-tenancy.** Isolamento de dados e *noisy neighbor*: cota e fairness por tenant.

**Sistemas com IA.** Dependência lenta, cara, com rate limit e não determinística: assíncrono ou
streaming, orçamento de tokens por tenant, versão de prompt/modelo rastreável, caminho degradado.

## Banco de perguntas (gabarito interno)

1. *Consumidor grava no banco e cai antes do ack. O que acontece?* → reentrega; duplica sem
   idempotência; dedupe e efeito na mesma transação.
2. *Dedupe com chave no Redis e depois grava no Postgres. Onde fura?* → crash entre os dois: perde
   (marcou antes) ou duplica (marcou depois); expiração da chave.
3. *Dependência passou de 100 ms para 5 s, com 300 req/s. O que cai primeiro?* → 30 → 1500 em voo;
   pool/threads esgotam; falha em cascata; timeout, bulkhead, circuit breaker, load shedding.
4. *Autoscaling por tamanho da fila foi de 5 para 100 workers e a vazão caiu. Por quê?* → gargalo
   adiante (conexões, locks, rate limit); limitar réplicas pelo recurso escasso.
5. *Quando outbox é exagero?* → perda tolerável ou reconciliação barata; evento reconstruível.
6. *Eventos "pago" e "cancelado" chegam invertidos. Como tratar?* → chave de ordenação por entidade,
   versão, máquina de estados que rejeita transição inválida.

## Cenários para simulado

Todos hipotéticos: webhooks de pagamento; notificações multicanal com preferências; reserva de estoque
em flash sale; rate limiter distribuído; importação de 10 M de linhas; plataforma de RAG multi-tenant;
gateway de LLM com cota e fallback; atendimento por agente que executa reembolsos.
