# Trilha de competências

## Sinal de mercado (consultado em dez/2026)

São análises de blogs e job boards, com amostras e métodos diferentes: leia como direção, não como
medida exata. Refaça a busca se esta data tiver mais de ~3 meses.

- Python é a constante em vagas de AI Engineer (cerca de 70–83%, conforme o estudo).
- **Avaliação (evals)** apareceu em 56% de uma amostra de 390 vagas; agentes em ~47–50%; RAG entre
  26% e 40%. Evals é onde candidatos vindos de backend costumam ter menos prática.
- Observabilidade (~40%) e CI/CD (~33%) aparecem em vagas de IA: o backend dele é vantagem.
- FDE: código em produção, comunicação com stakeholders, discovery, agentes, integrações e adoção. O
  case de **decomposição** de problema ambíguo é a etapa mais citada das entrevistas.

Fontes: [390 vagas](https://logicstack.org/blog/ai-engineer-roadmap-2026),
[198 empresas](https://aijobprep.app/ai-engineer-skills),
[KDnuggets](https://www.kdnuggets.com/the-ai-skills-that-actually-show-up-in-job-postings-right-now),
[vagas de FDE](https://interviewkickstart.com/blogs/articles/forward-deployed-engineer-skills-job-posting-analysis)

Posicionamento: o diferencial não é "sabe chamar LLM", é **backend sênior que coloca IA em produção
com confiabilidade, avaliação e custo sob controle**.

## Mapa

Meta 3 em tudo que é central; meta 4 no que sustenta a narrativa de sênior (marcado com ★).

| # | Bloco | Competências | Depende de |
|---|---|---|---|
| 1 | Python e frameworks | ★asyncio e concorrência; Django ORM; DRF; FastAPI; SQLAlchemy async e migrations; testes | – |
| 2 | Dados | ★índices e planos; ★transações e locks; modelagem; Redis; MongoDB; particionamento | – |
| 3 | System design | ★estimativa e gargalos; ★idempotência e entrega; cache; consistência; outbox e saga | 2 |
| 4 | Confiabilidade | ★timeout, retry, circuit breaker; SLO; HA e DR; ★observabilidade; incidentes | 3 |
| 5 | Fundamentos de LLM | tokens, contexto, não determinismo; prompt; structured output; custo e latência | 1 |
| 6 | Recuperação | embeddings; busca vetorial, lexical e híbrida; chunking; reranking; RAG | 2, 5 |
| 7 | Evals | ★dataset; métricas de retrieval; LLM-as-judge calibrado; regressão em CI | 6 |
| 8 | Agentes | tool use; loop e limites; context engineering; MCP; estado durável; human-in-the-loop | 5, 7 |
| 9 | IA em produção | ★gateway, fallback, rate limit; tracing; ★segurança; multi-tenant; rollout | 4, 7 |
| 10 | FDE | discovery; decomposição; integração; comunicação; adoção | transversal |

## Ordem recomendada

1. **Diagnóstico** de todos os blocos, sondando forte 1–4 (onde ele alega experiência) e de forma
   curta 5–9.
2. Blocos 5 → 6 → 7, com um gap de 1–4 por semana em paralelo. Evals vem **antes** de agentes: sem
   medir, não dá para saber se o agente melhorou.
3. Blocos 8 e 9 sobre o projeto-guia.
4. FDE e simulados a partir do meio, e não só no fim: um case curto a cada duas semanas.

RAG e o primeiro loop de agente são feitos **na mão, com o SDK do provedor**, antes de
LangChain/LangGraph/LlamaIndex. Só então ele consegue dizer o que o framework resolve.

Adapte ao diagnóstico. A ordem acima é hipótese; o gap provado manda.

## Projeto-guia

Use um projeto pessoal real dele (ver `perfil.md`). Cada entrega gera código, teste, medição e uma
explicação defensável:

1. Endpoint que gera saída estruturada e validada por LLM, com timeout, retry e registro de custo
2. Ingestão assíncrona e idempotente de documentos
3. Busca vetorial em Postgres, com baseline lexical
4. Dataset de avaliação (30–50 casos) e recall@k antes de mexer em qualquer coisa
5. Busca híbrida e reranking, mantidos só se a métrica melhorar
6. Agente com 2–3 tools, limites e autorização por tenant
7. Traces, SLO, fallback e teste de falha do provider
8. Evals no CI e postmortem de uma falha induzida

## Sessões

- **60 min:** 5 revisão, 15 conceito, 25 prática, 10 validação, 5 registro.
- **20 min:** 5 revisão, 10 de um conceito pequeno, 5 validação.
- Faltou tempo: corte escopo, não a validação.
