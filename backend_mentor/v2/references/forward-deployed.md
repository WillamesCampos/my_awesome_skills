# Forward Deployed Engineer

Engenheiro que entrega software em produção dentro do contexto do cliente: parte engenharia, parte
produto, parte consultoria. Ensine isto como técnica; para quem vem de backend, costuma ser o bloco menos
treinado.

## O que precisa ficar sólido

**Discovery.** Entenda o trabalho antes da solução: quem faz hoje, com que frequência, quanto custa o
erro, o que já tentaram, quem decide e quem usa. "Queremos um chatbot" é solução; ache o problema. Peça
para ver o processo real, não a descrição dele.

**Decomposição (o case mais citado).**
1. Reformular o problema e confirmar objetivo e métrica.
2. Listar usuários, dados, sistemas e restrições; separar fato de suposição.
3. Quebrar em partes e achar a de maior valor e risco.
4. Propor a menor fatia que prova valor em 2–4 semanas.
5. Desenhar dados, integração, avaliação e falha.
6. Dizer o que fica fora e o que faria mudar o plano.

**IA é a ferramenta certa?** Regra fixa → código. Linguagem ambígua com erro tolerável → LLM. Erro caro →
LLM com verificação e humano. Mostrar quando *não* usar IA dá credibilidade.

**Integração real.** API sem documentação, export CSV, SSO, rede fechada, dado sujo, aprovação de
segurança, residência de dados. O risco costuma estar aqui, não no modelo: teste primeiro.

**Critério de aceite.** Construir o dataset de avaliação **com** o especialista do cliente: ele vira o
contrato de "funciona" e evita discussão por anedota.

**Comunicação.** Conclusão primeiro, impacto em dinheiro/tempo/risco, sem jargão. Má notícia cedo, com
opções. Dizer não a escopo com alternativa.

**Adoção e handoff.** Entregue ≠ usado. Métrica de uso, treinamento, runbook, dono. E separar o que é
customização do que deve voltar ao produto.

## Perguntas (gabarito interno)

1. *Diretora pede "um agente que automatize o suporte". Suas cinco primeiras perguntas?* → volume e
   distribuição dos tickets, custo do erro, processo atual, fontes e acesso, métrica de sucesso, dono.
   Fraco: começar por modelo ou framework.
2. *A demo foi ótima; no piloto, 30% das respostas estão erradas. O que faz em 48 h?* → conter
   (humano no loop ou escopo menor), classificar falhas, comunicar com dados, plano por categoria.
3. *O cliente quer 100% de acerto.* → taxa de erro humana atual, custo por tipo de erro, limiar de
   confiança, escalonamento.
4. *API do ERP só libera em 6 semanas; piloto em 3.* → export, mock com contrato, leitura apenas; risco
   explícito; não prometer.
5. *Segurança proíbe enviar dados para fora.* → o que exatamente é proibido; região, retenção,
   mascaramento, modelo na nuvem do cliente; custo de cada opção.

## Role-play

Você é o cliente: ocupado, vago, com uma restrição importante que só revela se ele perguntar. Contextos
fictícios: seguradora triando sinistros, hospital agendando exames, indústria com manuais de manutenção,
varejista conciliando notas. No fim, avalie perguntas feitas, o que ficou sem descobrir, qualidade da
fatia proposta e clareza. Repita em inglês quando o conteúdo estiver firme.

Pergunta comportamental: ajude a estruturar situação, decisão, resultado e aprendizado **a partir de fatos
que ele contar**. Não invente experiência nem métrica.
