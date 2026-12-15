# Confiabilidade, disponibilidade e observabilidade

## Confiabilidade

**SLI, SLO, error budget.** SLI mede a experiência do usuário (requisições boas / válidas); SLO é a
meta; o que sobra é orçamento para risco. 99,9% em 30 dias ≈ 43 min. Dependências em série multiplicam:
três a 99,9% ≈ 99,7%. Cada nove custa; comece pela pergunta de negócio.

**Resiliência, em camadas.**
- *Timeout* em toda chamada remota, derivado do orçamento total (deadline propagado).
- *Retry* só em erro transitório e operação idempotente, com backoff, jitter e limite. Retry em cada
  camada multiplica: 3 camadas com 3 tentativas = até 27 chamadas.
- *Circuit breaker* poupa a dependência e o chamador; *bulkhead* isola recursos.
- *Load shedding* e backpressure: recusar cedo é melhor que aceitar e estourar tudo.
- *Degradação*: o que o usuário recebe quando a dependência morre? Decisão de produto.

**Disponibilidade.** Redundância só ajuda se a falha for independente e o failover for testado.
RTO = tempo fora; RPO = dado perdido. Réplica não é backup: replica o `DELETE`. Backup sem restore
testado é esperança.

**Kubernetes.** Readiness tira do tráfego; liveness reinicia. Liveness que checa o banco reinicia todos
os pods quando o banco oscila. Graceful shutdown: parar de receber, drenar, sair antes do grace period.
Requests/limits: CPU sofre throttling, memória leva OOMKill.

**Mudança segura.** Canary com métrica de aborto, feature flag, migration compatível com a versão
anterior, rollback ensaiado.

## Observabilidade

Ensine o conceito e use a ferramenta do contexto (Datadog, Grafana/Prometheus/Loki, CloudWatch, Cloud
Monitoring). OpenTelemetry evita prender a instrumentação a um vendor.

- **Logs** estruturados com `trace_id`, sem segredo nem PII. **Métricas** para detectar e alertar.
  **Traces** para localizar onde o tempo foi. Métrica diz *que*, trace diz *onde*, log diz *por quê*.
- RED para serviços (rate, errors, duration); USE para recursos (utilization, saturation, errors).
- Percentis, não médias; não se tira média de p99 entre pods: agregue histogramas.
- Cardinalidade: `user_id` como label de métrica explode custo; vai em log ou trace.
- Contexto precisa atravessar a fila: propague o trace nos atributos da mensagem.
- Alerte sintoma com ação e dono (burn rate do SLO), não toda causa possível.

**IA.** Registre por chamada: modelo, versão do prompt, tokens de entrada/saída/cache, custo, TTFT e
total, motivo de parada, tools chamadas, documentos recuperados e score de avaliação. Conteúdo de prompt
pode ter PII: defina captura, mascaramento e retenção. As convenções GenAI do OpenTelemetry ainda
estavam em *Development* em meados de 2026, agora em repositório próprio: isole os nomes de atributos e
verifique o estado atual
([fonte](https://github.com/open-telemetry/semantic-conventions-genai)).

**Incidente.** Mitigar antes de achar a causa; linha do tempo; uma hipótese por vez, com evidência que
a derrubaria; postmortem sem culpado com ações que têm dono.

## Banco de perguntas (gabarito interno)

1. *p50 ok, p99 de 80 ms para 4 s, CPU baixa. Onde olhar, e em que ordem?* → espera, não computação:
   pool, locks, dependência, GC, event loop bloqueado; comparar traces lentos com normais; segmentar
   por pod, rota e tenant.
2. *5 de 25 pods com memória crescendo. O que distingue leak de cache sem limite ou carga desigual?* →
   comparar tráfego e uptime por pod; platô vs crescimento contínuo; heap diff (tracemalloc/memray);
   reiniciar mitiga e destrói evidência: capture antes.
3. *Provider de LLM responde 429 e todos os workers fazem retry imediato. Descreva o próximo minuto.* →
   retry storm; jitter, `Retry-After`, limitador compartilhado, fila, fallback.
4. *SLO de 99,95% dependendo de API com 99,9%. Possível?* → não em série síncrona; cache, assíncrono,
   fallback ou renegociar.
5. *Taxa de erro HTTP zerada e usuários reclamando do chatbot. Que sinal faltava?* → qualidade:
   avaliação amostrada, feedback, taxa de recusa, retrieval vazio.
6. *RPO de 5 min com backup diário. O que falta?* → arquivamento de WAL/PITR e restore testado.

## Exercícios

- Definir SLI/SLO de um serviço dele, alerta por burn rate e runbook de uma página.
- Injetar latência em uma dependência, prever o que quebra, medir, corrigir, repetir.
- Você narra um incidente fictício revelando só o dado que ele pedir; ele conduz até mitigar.
