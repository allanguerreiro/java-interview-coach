# SPEC: java-interview-coach (v0.1)

## Objetivo
Preparar um desenvolvedor Java sênior para entrevistas de emprego, em 30 ou 60 minutos por dia, usando apenas um chat de IA num editor, com evolução mensurável. Termos em [CONTEXT.md](CONTEXT.md).

## Fora do escopo do MVP
Outros níveis além de sênior, preparação para fazer prova de certificação, frontend, voz, outros idiomas além de português e inglês.

## Temas
| Tema | Referência de assuntos |
|---|---|
| Linguagem e JVM | certificação Oracle Java (21 e 25) |
| Fundamentos | certificação Oracle Java |
| Spring | certificação Spring Professional, aplicada ao Spring Boot atual |
| Arquitetura e design | certificações de arquitetura em nuvem, sem depender de provedor |
| Metodologias | Scrum Guide, entrega contínua |
| Comportamentais | método STAR |

As certificações orientam os assuntos. Todas as perguntas são originais; nada é copiado de provas.

## Perfil (setup)
Idioma das explicações e idioma da entrevista (pt-BR ou en, independentes), tempo por sessão (30 ou 60, máximo 60 por dia), dias por semana, correção da simulação (no final, padrão, ou imediata), vaga (opcional).

## Skills
| Skill | Faz |
|---|---|
| `java-setup` | perfil e vaga |
| `java-plan` | prioriza temas e planeja as próximas sessões |
| `java-study` | sessão de estudo |
| `java-mock` | diagnóstico e simulação |
| `java-cards` | revisão espaçada e exportação Anki |
| `java-report` | notas, prontidão e próximos passos |

Regras e formatos de arquivo em [content/coach.md](content/coach.md).

## Banco de perguntas
Arquivos Markdown em `content/questions/`, um por tema, com 12 perguntas cada (72). Cada uma traz os pontos da resposta esperada. A IA cria os acompanhamentos. Exercício de código é um tipo de pergunta.

## Avaliação
- Cada resposta avaliada recebe de 1 a 4. A nota do tema é a média das 3 últimas.
- Contam o diagnóstico e as simulações, pela primeira resposta a cada pergunta.
- Uma pergunta do banco cuja resposta esperada o aluno já viu não gera nota. O estudo pratica com exercícios criados na hora, para preservar o banco.
- Quando um tema fica sem perguntas inéditas, a IA cria uma variação com um cenário novo sobre os mesmos pontos, e ela gera nota.
- Com menos de 3 respostas, a nota é provisória.
- **Pronto geral:** todos os temas com 3 ou mais, nenhum provisório.
- **Pronto para a vaga:** o mesmo, só nos temas que a vaga pede.

A escala é uma escolha deste projeto, avaliada por uma IA. Serve para acompanhar evolução, não para prever o resultado de uma entrevista.

## Instalação e requisitos
Clonar o repositório (`AGENTS.md`) ou instalar como plugin. Somente Markdown e o manifesto JSON. Rodar testes com JDK é opcional. Dados do aluno em `study-data/`, fora do Git.

## Critérios de aceite
Ambiente: VS Code com GitHub Copilot Free.

1. Setup, diagnóstico, estudo, simulação e relatório funcionam.
2. A simulação faz uma pergunta por vez e só dá a nota no final, no modo padrão.
3. As notas do relatório saem só de `grades.md`.
4. Uma simulação em português e outra em inglês.
5. Uso por uma semana.

## Em aberto
- O Copilot Free carrega Agent Skills?
- Revisão técnica das 72 perguntas por uma pessoa.
- Assistir aos vídeos para avaliar o conteúdo.
- Consistência da nota entre modelos diferentes.
- Conferir se as variações criadas por modelos gratuitos têm dificuldade comparável à do banco.
