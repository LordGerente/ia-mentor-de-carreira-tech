# IA Mentor de Carreira: Descubra Seu Futuro em Tech

Projeto do bootcamp **CI&T - Do Prompt ao Agente** (DIO), módulo de Engenharia de Prompts.

## Objetivo

Usar dois agentes de IA em sequência para transformar autoconhecimento em um plano de estudos executável:

1. **Agente 1 - Entrevistador de Carreira em Tecnologia**: faz perguntas uma a uma sobre interesses, motivações, qualidades, estilo de estudo, preferência de trabalho e objetivo; ao final, recomenda 3 carreiras com pontuação de 0 a 20, considerando afinidade e demanda de mercado.
2. **Agente 2 - Planejador de Carreiras**: recebe a carreira escolhida e gera visão do dia a dia, mapa de skills, roadmap de 90 dias, projeto de portfólio, roteiro de entrevistas e trilha DIO.

Prompts originais: https://github.com/digitalinnovationone/copilot-prompts

## Como executar

1. Abra uma ferramenta de IA conversacional gratuita (Microsoft Copilot ou ChatGPT).
2. Cole o prompt do Agente 1 e responda às perguntas com sinceridade, uma por vez.
3. Anote as 3 carreiras recomendadas e escolha uma.
4. Em um novo chat, cole o prompt do Agente 2 informando: carreira escolhida, horas/semana, experiência, objetivo, preferência (pessoas/dados/código) e interesses.
5. Refine o roadmap: ajuste prazos, peça cursos gratuitos por tópico e uma planilha de acompanhamento.

## Aplicação guiada (perfil de estudo em IA e agentes)

Respostas usadas na entrevista, com base no contexto real deste bootcamp:

- Maior afinidade: resolver problemas e construir soluções com IA.
- Experiência: iniciante em transição, estudando fundamentos de IA, LLMs e engenharia de prompt.
- Disponibilidade: sessões diárias curtas e consistentes de estudo.
- Preferência de trabalho: código e automação, com revisão humana.
- Objetivo: evoluir de prompts para agentes de IA aplicáveis a produtos e processos reais.
- Interesses: IA generativa, agentes, automação, APIs e documentação.

### Resultado do Agente 1 (ranking)

| Posição | Carreira | Pontuação | Por quê |
|---|---|---|---|
| 1 | Desenvolvedor(a) de IA aplicada / agentes | 18/20 | Afinidade direta com o bootcamp, alta demanda e portfólio demonstrável rápido |
| 2 | Desenvolvedor(a) web full stack | 16/20 | Base para entregar produtos com IA de ponta a ponta |
| 3 | Analista de automação de processos com IA | 15/20 | Impacto imediato em produtividade e menor barreira de entrada |

### Resultado do Agente 2 (roadmap de 90 dias)

**Dias 1-30 - Fundamentos**
- Lógica de programação e JavaScript/Python básico.
- Git e GitHub: repositórios, README e versionamento.
- Fundamentos de IA, LLMs, tokens, contexto e limitações (alucinação, viés, privacidade).
- Engenharia de prompt: instrução, contexto, exemplos (zero/few-shot), restrições, formato de saída e guardrails.

**Dias 31-60 - Construção**
- APIs REST com Node.js/Express: CRUD, validação e testes com Insomnia.
- Integração com APIs de IA e documentação profissional em Markdown.
- Segundo cérebro com fontes selecionadas e citações (NotebookLM).
- Projeto de portfólio 1: API de produtos documentada e testada.

**Dias 61-90 - Agentes e portfólio**
- Agentes com ferramentas, memória e supervisão humana.
- Automação de um processo real com guardrails e revisão.
- Projeto de portfólio 2: agente mentor de carreira (este projeto) evoluído com interface simples.
- Preparação para entrevistas: simulações com IA, revisão de fundamentos e apresentação dos projetos.

## Aprendizados

- Prompt bom é instrução clara + contexto + exemplos + restrições + formato de saída.
- Refinar não é errar: é parte do processo, principalmente em tarefas complexas.
- Dividir a tarefa, repetir instruções no final e usar sintaxe clara aumentam a qualidade da resposta.
- Guardrails e revisão humana são obrigatórios: a IA pode alucinar e precisa de validação.
- Dois agentes especializados em sequência produzem resultado melhor que um prompt único genérico.

## Autor

Caike Fernando (`caike_sbar` na DIO / `LordGerente` no GitHub).
