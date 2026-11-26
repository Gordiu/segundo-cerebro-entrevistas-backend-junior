# 🧠 Segundo Cérebro: Entrevistas Júnior Back-end (Java + SQL)

Projeto do desafio **"Acelere sua aprendizagem com IA: explore o poder do NotebookLM"** da [DIO](https://www.dio.me/).
O notebook foi montado no **Gemini Notebook** (o antigo NotebookLM, renomeado em julho de 2026) e funciona como um
especialista que me prepara para entrevistas de vagas **júnior e de estágio em back-end**, usando só as fontes que eu escolhi.

🔗 **Notebook compartilhado:** https://notebook.google.com/notebook/ad5f539b-0fc9-43e8-9043-291c5418a2b6

---

## 🎯 Tema e objetivo

> **Quero um segundo cérebro que me prepare para entrevistas de dev back-end júnior (Java + SQL): o que é cobrado em cada etapa, como responder às perguntas técnicas mais comuns e como contar a minha experiência de suporte técnico usando o método STAR.**

Por que esse tema: estou terminando Ciência da Computação (dez/2026), trabalho como técnico de TI e quero migrar para back-end com Java e MySQL. A entrevista é a próxima barreira, e eu queria estudar para ela a partir de fontes que eu conferi, e não de listas aleatórias.

---

## 📚 Fontes que entraram (9) e por que confio nelas

Critérios que usei para uma fonte entrar:
1. **Autoria identificável**: escola, empresa ou profissional com histórico público na área.
2. **Conteúdo atual**: publicado ou atualizado recentemente, ou um conceito que não envelhece.
3. **Cobre uma parte diferente do tema**: carreira, Java, SQL, comportamental ou processo seletivo.
4. **Formato variado**: vídeo e texto, em **português e inglês**.

| # | Fonte | Formato | Idioma | Por que confio |
|---|-------|---------|--------|----------------|
| 1 | [Fabio Akita — *Começando na Carreira de TI \| Faculdade? Níveis de Experiência?*](https://www.youtube.com/watch?v=H84WD_xyj10) | Vídeo | PT | Desenvolvedor com décadas de mercado e um dos canais técnicos mais respeitados do Brasil. Explica júnior, pleno e sênior. |
| 2 | [Alura — *Se prepare para uma entrevista de Java \| Hipsters: Entrevista de Emprego Tech*](https://www.youtube.com/watch?v=vqkmbUyXrXc) | Vídeo | PT | Escola de tecnologia reconhecida. É uma **simulação de entrevista real** de Java conduzida por instrutores. |
| 3 | [Fernanda Kipper — *Não vá para sua entrevista dev júnior sem saber essas perguntas*](https://www.youtube.com/watch?v=biGUPJy92Z0) | Vídeo | PT | Desenvolvedora back-end Java com conteúdo focado em quem está começando. |
| 4 | [roadmap.sh — Backend Developer Roadmap](https://roadmap.sh/backend) | Site | EN | Projeto comunitário entre os mais estrelados do GitHub, revisado por milhares de devs. |
| 5 | [DataCamp — *Top Java Interview Questions & Answers For All Levels*](https://www.datacamp.com/blog/java-interview-questions) | Artigo | EN | Plataforma de ensino conhecida. Separa as perguntas por nível e foi atualizado em 2026. |
| 6 | [DataCamp — *Top 99 SQL Interview Questions and Answers*](https://www.datacamp.com/blog/top-sql-interview-questions-and-answers-for-beginners-and-intermediate-practitioners) | Artigo | EN | Mesma plataforma. Cobre JOINs, chaves, índices e normalização para iniciantes. |
| 7 | [Tech Interview Handbook — Behavioral Interview (GitHub)](https://github.com/yangshun/tech-interview-handbook/blob/main/apps/website/contents/behavioral-interview.md) | Texto | EN | Guia open source muito usado, escrito por um ex-engenheiro da Meta. |
| 8 | [Alura — *Perguntas de entrevista para desenvolvedor: as mais comuns e como responder*](https://www.alura.com.br/artigos/perguntas-entrevista-desenvolvedor) | Artigo | PT | Explica as etapas do processo e o método STAR com exemplos. |
| 9 | [Serasa Experian Carreiras — *Como se preparar para entrevista técnica em TI*](https://www.serasaexperian.com.br/carreiras/blog-carreiras/como-se-preparar-para-entrevista-tecnica/) | Artigo | PT | Visão de uma grande empresa que contrata devs: formatos de entrevista, live coding e erros comuns. |

### O que ficou de fora (e por quê)

- **techinterviewhandbook.org**: o site bloqueou a importação com uma tela anti-bot (a fonte entrou como "Just a moment..."). **Removi** essa fonte e importei o mesmo conteúdo direto do repositório oficial no GitHub (fonte 7).
- **Deep Research**: rodei a pesquisa *"Perguntas mais comuns em entrevistas para desenvolvedor back-end júnior Java com Spring Boot e APIs REST"*. Ela trouxe 15 fontes, mas quase todas eram posts do Medium, DEV, Reddit e bancos de perguntas sem autoria verificável. **Não importei nenhuma.** O Deep Research ajuda a achar fontes, mas quem decide o que entra sou eu.
  ![Fontes do Deep Research que descartei](prints/estudio/deep-research-fontes-descartadas.jpg)

---

## 🧭 Diretriz de comportamento (Configurar as conversas → Personalizado)

```text
Comporte-se como um especialista em recrutamento técnico e mentor de carreira para vagas júnior
e de estágio em desenvolvimento back-end (Java e SQL). Responda sempre em português do Brasil,
de forma didática e objetiva, usando SOMENTE as fontes deste notebook e indicando de qual fonte
veio cada afirmação. Quando a pergunta for técnica, explique o conceito, dê um exemplo curto e
diga como o entrevistador costuma avaliar a resposta. Quando a pergunta for comportamental,
estruture a resposta no método STAR. Se as fontes não cobrirem o assunto, diga isso claramente
em vez de inventar.
```

Também **desliguei as opções "Web" e "Google Drive"** do chat, para o notebook responder só pelas fontes selecionadas.

---

## 💬 Perguntas, respostas e de onde vieram

### 1. "Quais são as perguntas de Java mais cobradas de um dev júnior e como responder a diferença entre JDK, JRE e JVM?"

**Resumo da resposta:** para júnior, o foco são os fundamentos: JDK × JRE × JVM, os pilares de POO, interface × classe abstrata, primitivos × wrappers, `String` × `StringBuilder` e `==` × `.equals()`, exceções *checked* × *unchecked*, coleções, modificadores (`static`, `final`) e garbage collector.
Sobre a pergunta técnica:
- **JVM** executa o *bytecode* e garante a portabilidade.
- **JRE** é a JVM mais as bibliotecas padrão, para rodar programas.
- **JDK** é a JRE mais as ferramentas de desenvolvimento (`javac`, `jar`, `javadoc`).
- Regra para lembrar: **JDK ⊃ JRE ⊃ JVM**, com o exemplo `javac OlaDev.java` → `java OlaDev`.

**Fontes citadas:** Alura (vídeo *Hipsters: Entrevista de Emprego*) e DataCamp (*Top Java Interview Questions*). Repare que a fonte do DataCamp é **em inglês** e a resposta veio em português, citando o trecho original.

| Citação → vídeo da Alura | Citação → artigo do DataCamp (EN) |
|---|---|
| ![](prints/chat/01-java-jdk-jre-jvm-citacao-alura.jpg) | ![](prints/chat/02-java-jdk-jre-jvm-citacao-datacamp.jpg) |

### 2. "Em SQL, o que preciso saber sobre JOINs e índices para uma entrevista júnior? Explique a diferença entre INNER JOIN e LEFT JOIN com um exemplo."

**Resumo da resposta:**
- **JOINs:** os tipos são INNER, LEFT, RIGHT, FULL, CROSS e SELF JOIN, além do uso de *aliases*. `LEFT JOIN` e `LEFT OUTER JOIN` são a mesma coisa.
- **Índices:** um índice evita varrer a tabela inteira (*full table scan*). Há o clusterizado (só um por tabela), o não clusterizado e o único.
- **Onde criar índices:** em colunas usadas em `WHERE`, `JOIN` e `ORDER BY`.
- **O custo:** índices em excesso deixam `INSERT`, `UPDATE` e `DELETE` mais lentos.
- **INNER × LEFT:** o `INNER JOIN` devolve só os registros que batem nas duas tabelas. O `LEFT JOIN` devolve todos os da esquerda e preenche com `NULL` quando não há correspondência. O exemplo usou as tabelas `tipo_cozinha` e `restaurante`.

**Fontes citadas:** DataCamp (*Top 99 SQL Interview Questions*, em inglês) e Alura (vídeo).

![Citação do DataCamp na resposta de SQL](prints/chat/03-sql-joins-citacao-datacamp.jpg)

### 3. "Como responder a pergunta comportamental 'me conte sobre um problema difícil que você resolveu' usando o método STAR, sendo de um júnior vindo do suporte técnico? Quais erros evitar?"

**Resumo da resposta:** quem vem do suporte já lidou com problemas reais em produção, e isso é uma vantagem. No STAR (Situação, Tarefa, **Ação**, Resultado), a **Ação** deve ocupar a maior parte do tempo e falar do que *eu* fiz.
O notebook montou um modelo de resposta: lentidão na consulta → análise de logs → consulta SQL sem índice → proposta de índice → fim dos timeouts.
Erros a evitar:
- focar só no atendimento ao cliente;
- dizer "nós" em vez de "eu";
- contar uma história sem resultado;
- culpar terceiros;
- **inventar uma história**.

> ⚠️ O modelo de resposta é um **exemplo** gerado pelo notebook, não uma história minha. A própria resposta avisa que inventar uma história destrói a credibilidade. Vou montar a minha versão com um caso real do meu trabalho.

**Fontes citadas:** Alura (artigo *Perguntas de entrevista para desenvolvedor*), Tech Interview Handbook e Serasa Experian.

![Citação do artigo da Alura sobre STAR](prints/chat/04-star-citacao-alura.jpg)

### 4. "O que diferencia um júnior de um pleno e de um sênior, e qual é o salário médio de um dev júnior Java em Minas Gerais?"

**Resumo da resposta:** a senioridade não depende só do tempo de carreira. Ela reflete **autonomia, tomada de decisão, gestão de riscos e impacto no time**.
- O **júnior** tem pouca experiência observada no mercado, chega ao resultado com mais tentativa e erro, precisa de acompanhamento e é avaliado em fundamentos e em capacidade de aprender.
- Do **sênior** se cobram arquitetura, *trade-offs* e liderança.

**O teste mais importante:** sobre o salário em MG, o notebook respondeu que **as fontes não trazem esse dado** e não inventou um número. Era o comportamento que a diretriz pedia.

**Fonte citada:** Fabio Akita (vídeo *Começando na Carreira de TI*).

| Citação → vídeo do Akita | Pergunta fora das fontes (salário) |
|---|---|
| ![](prints/chat/05-niveis-citacao-akita.jpg) | ![](prints/chat/06-salario-fora-das-fontes.jpg) |

---

## 🛠️ Materiais gerados no Estúdio

| Material | Arquivo | Observação |
|---|---|---|
| 🗺️ Mapa mental | [visão geral](prints/estudio/mapa-mental-visao-geral.jpg) · [Etapas do processo](prints/estudio/mapa-mental-etapas-processo.png) · [Fundamentos de Java](prints/estudio/mapa-mental-fundamentos-java.png) | 5 ramos: Etapas do processo seletivo, Fundamentos de Java, SQL e bancos de dados, Comportamentais/STAR e Carreira. |
| 📘 Guia de estudos | [materiais/guia-de-estudos.pdf](materiais/guia-de-estudos.pdf) | Relatório do tipo "Guia de estudo", com síntese, perguntas e glossário. Exportado para o Google Docs e salvo em PDF. |
| 📝 Teste (quiz) | [print da 1ª questão](prints/estudio/teste-quiz-pergunta-1.jpg) | 14 questões de múltipla escolha sobre Java, SQL e STAR. |
| 🎞️ Slides | [capa](prints/estudio/slides-01-capa.png) · [cheatsheet back-end](prints/estudio/slides-04-cheatsheet-backend.png) | "Código de Sobrevivência: Véspera da Entrevista". Deck completo no notebook compartilhado (exportável em PDF/PPTX). |
| 🎧 Resumo em Áudio | No notebook compartilhado | Formato "Análise detalhada", para revisar como podcast no caminho do trabalho. |

### Mapa mental

![Mapa mental: visão geral](prints/estudio/mapa-mental-visao-geral.jpg)

![Mapa mental: etapas do processo seletivo](prints/estudio/mapa-mental-etapas-processo.png)

### Slides

![Slide 1: capa](prints/estudio/slides-01-capa.png)

![Slide 4: cheatsheet de fundamentos da web](prints/estudio/slides-04-cheatsheet-backend.png)

---

## ✅ Checklist antes de submeter

- [x] Cada resposta citada aqui mostra de qual fonte veio (prints com o painel da citação aberto).
- [x] O notebook abre pelo link, e nenhuma fonte tem dado pessoal ou material que eu não possa compartilhar (só vídeos públicos e artigos abertos).
- [x] Todo arquivo citado neste README existe no repositório.
- [x] O repositório é público, está na minha conta e tem nome legível, em minúsculas e sem acento.

## 💡 O que aprendi

- Poucas fontes **bem escolhidas** rendem respostas melhores que muitas fontes jogadas no notebook. O Deep Research achou 15, e nenhuma passou no meu critério.
- Misturar **idiomas** funciona: as fontes em inglês (DataCamp, roadmap.sh, Tech Interview Handbook) aparecem citadas em respostas em português.
- Uma **diretriz clara** muda o comportamento do notebook: ele passou a estruturar as respostas comportamentais em STAR e a admitir quando não sabe.
- A melhor prova de que o notebook responde pelas fontes foi a pergunta de salário: ele disse que as fontes não tinham o dado em vez de inventar.

## 🚀 Próximos passos

- Adicionar a documentação oficial do Spring Boot e do MySQL como fontes.
- Escrever minhas próprias histórias STAR com casos reais do suporte técnico e pedir feedback ao notebook.
- Usar o notebook como roteirista de vídeos curtos sobre o tema.

---

Feito por **Thiago Rodrigues Machado** · [GitHub](https://github.com/Gordiu) · [LinkedIn](https://linkedin.com/in/thiagomachado-dev)
