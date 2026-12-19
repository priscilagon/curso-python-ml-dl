# GUIA COMPLETO DE ESTUDO E RESOLUÇÃO DE ATIVIDADES — AULA 01: ABERTURA — IA, MACHINE LEARNING E DEEP LEARNING

> *Ambiente Python (Google Colab), Primeiros Programas e Projeto Integrador “Pescado Inteligente”*
>
> **Componente Curricular:** Fundamentos de IA Aplicada   \|   **Docente:** Profa. Priscila Gonçalves
>
> **Data da Aula:** 12/12/2026
>
> **Carga Horária Total:** 20h (10 encontros de 2h)   \|   **Projeto Integrador:** Pescado Inteligente (Mercado Adolpho Lisboa)

> **OBJETIVOS DE APRENDIZAGEM DA AULA 01**
>
> **Habilidade Técnica:** Compreender e diferenciar os conceitos de Inteligência Artificial (IA), Machine Learning (ML) e Deep Learning (DL), além de configurar o ambiente Google Colab para escrever e executar os primeiros programas em Python.
>
> **Objetos de Conhecimento:** Hierarquia IA × ML × DL; problemas de Classificação e Regressão; ciclo de um projeto de dados; ambiente Jupyter/Colab; variáveis, tipos primitivos (int, float, str, bool), operadores aritméticos, entrada e saída de dados com input() e print().
>
> **Aspecto Socioemocional e Ético:** Praticar o trabalho colaborativo em equipe e adotar postura ética e responsável no tratamento de dados e no uso de ferramentas de IA.

## MÓDULO 01 — Contrato Pedagógico, Trilha da Disciplina e Avaliações

*Organização estrutural do componente Fundamentos de IA Aplicada e combinados de convivência.*

O componente curricular Fundamentos de IA Aplicada foi estruturado de forma prática e incremental. Ao longo de 10 encontros presenciais de 2 horas cada (totalizando 20 horas), todos os conceitos teóricos e ferramentas de programação convergem para o desenvolvimento do Projeto Integrador “Pescado Inteligente”, ambientado na realidade comercial do tradicional Mercado Adolpho Lisboa, em Manaus (AM).

### 1.1 Roteiro Cronológico da Aula 01 (120 minutos)

| **Horário** | **Etapa da Aula** | **Duração** | **Descrição das Atividades** |
|---|---|---|---|
| **0h00 – 0h15** | Acolhida e contrato pedagógico | 15 min | Apresentação da ementa, sistema de avaliação, trilha dos 10 encontros e combinados da turma. |
| **0h15 – 0h30** | Diagnóstico inicial (Quiz) | 15 min | Aplicação individual de formulário diagnóstico (lógica, Python, estatística e IA), sem atribuição de nota. |
| **0h30 – 1h00** | Exposição dialogada: O que é IA? | 30 min | Diferenciação entre IA, ML e DL; problemas de classificação vs. regressão; atividade em equipe com cartões. |
| **1h00 – 1h10** | Pausa ativa | 10 min | Intervalo breve para alongamento, hidratação e reorganização para a etapa prática. |
| **1h10 – 1h45** | Prática guiada no Google Colab | 35 min | Introdução ao ambiente Colab, tipos de dados, operadores, calculadora de venda e desafio de 3 espécies. |
| **1h45 – 2h00** | Fechamento e Fase 1 do Projeto | 15 min | Formação das equipes (3 a 4 alunos), rascunho do problema do projeto integrador e bilhete de saída. |

### 1.2 Trilha dos 10 Encontros e Sistema de Avaliação

A jornada de aprendizagem segue exatamente as etapas de um projeto real de Ciência de Dados e Inteligência Artificial, culminando na apresentação final das equipes:

| **Encontro** | **Tema Central** | **Fase do Projeto / Avaliação Associada** |
|---|---|---|
| **Encontro 01 (Hoje)** | Abertura: IA, ML, DL e primeiros passos em Python | Avaliação Diagnóstica (Quiz sem nota) + Fase 1 (Definição do problema) |
| **Encontro 02** | Python para dados (listas, dicionários, laços, funções e pandas) | Fase 2: Dados e exploração |
| **Encontro 03** | Exploração e limpeza de dados | Fase 2: Dados e exploração  \|  AV1: Notebook de exploração (Individual) |
| **Encontro 04** | Estatística descritiva aplicada | Fase 3: Estatística |
| **Encontro 05** | Probabilidade e correlação entre variáveis | Fase 3: Estatística  \|  AV2: Relatório estatístico (Individual) |
| **Encontro 06** | Regressão Linear (previsão de valores contínuos) | Fase 4: Modelagem e avaliação |
| **Encontro 07** | Classificação (previsão de categorias) | Fase 4: Modelagem e avaliação |
| **Encontro 08** | Avaliação e métricas de desempenho de modelos | Fase 4: Modelagem e avaliação  \|  AV3: Comparação de modelos (Equipe) |
| **Encontro 09** | Deep Learning: Redes Neurais Multicamadas (MLP) | Fase 5: Deep Learning e comunicação |
| **Encontro 10** | Apresentação final dos resultados | Fase 5: Comunicação  \|  AV4: Apresentação final (Equipe) |

### 1.3 Os Quatro Pilares dos Combinados da Turma

- **1. Respeito:** Ouvir atentamente os colegas e a professora, respeitando os turnos de fala e as dúvidas de cada participante.
- **2. Colaboração:** Dividir tarefas de forma equilibrada nas atividades em grupo e auxiliar colegas que enfrentarem dificuldades técnicas no código.
- **3. Uso responsável de dados:** Sempre citar a fonte das bases utilizadas e jamais expor dados pessoais sensíveis ou privados sem autorização.
- **4. Uso responsável de IA:** Utilizar ferramentas de Inteligência Artificial como apoio ao aprendizado, buscando sempre compreender a lógica do código ou resposta gerada, sem apenas copiar.

## MÓDULO 02 — Resolução Detalhada do Quiz Diagnóstico Inicial

*Gabarito comentado e fundamentação teórica das quatro questões exemplares aplicadas no diagnóstico.*

O quiz diagnóstico tem duração de 15 minutos, é respondido individualmente sem consulta e não vale nota. Seu objetivo pedagógico é mapear o nível prévio da turma nos quatro eixos fundamentais do curso: Raciocínio Lógico, Python Básico, Estatística e Noções de IA. Abaixo está a resolução completa de cada questão apresentada em aula:

> **QUESTÃO 01 (BLOCO: RACIOCÍNIO LÓGICO) — Qual é o próximo número: 2, 4, 8, 16, ?**
>
> **Gabarito:** 32
>
> **Resolução Passo a Passo:** Observando a sequência numérica, percebemos que cada termo é obtido multiplicando-se o termo anterior por 2. Trata-se de uma Progressão Geométrica (PG) de primeiro termo a₁ = 2 e razão q = 2. Matematicamente, também corresponde às potências sucessivas de base 2: 2¹ = 2; 2² = 4; 2³ = 8; 2⁴ = 16. Portanto, o quinto termo é 16 × 2 = 32 (ou 2⁵ = 32).
>
> **Conexão com IA:** Identificar padrões numéricos em sequências é a essência dos algoritmos de Machine Learning ao analisarem séries de dados.

> **QUESTÃO 02 (BLOCO: PYTHON BÁSICO) — O que o código print(3 + 2 \* 2) mostra?**
>
> **Gabarito:** 7
>
> **Resolução Passo a Passo:** A linguagem Python segue rigorosamente as regras de precedência dos operadores aritméticos da matemática. O operador de multiplicação (\*) possui prioridade maior que o operador de adição (+). Assim, o interpretador Python executa primeiro a operação 2 \* 2, obtendo 4. Em seguida, realiza a soma 3 + 4, resultando em 7, que é exibido na tela pela função print().
>
> **Ponto de Atenção:** Caso o programador desejasse efetuar a soma antes da multiplicação, deveria utilizar parênteses explicitamente: print((3 + 2) \* 2), o que resultaria em 10.

> **QUESTÃO 03 (BLOCO: ESTATÍSTICA) — Qual é a média de 2, 4 e 6?**
>
> **Gabarito:** 4 (ou 4.0 em representação decimal)
>
> **Resolução Passo a Passo:** A média aritmética simples é calculada somando-se todos os valores do conjunto e dividindo o resultado pela quantidade total de elementos (n = 3). Cálculo: Média = (2 + 4 + 6) / 3 = 12 / 3 = 4.
>
> **Conexão com IA:** A média é uma das medidas de tendência central mais utilizadas na etapa de exploração de dados (Aula 04) e serve inclusive como linha de base (baseline) para avaliar modelos de regressão.

> **QUESTÃO 04 (BLOCO: NOÇÕES DE IA) — Um filtro de spam é um exemplo de IA? Por quê?**
>
> **Gabarito:** Sim, um filtro de spam é um exemplo clássico e prático de Inteligência Artificial (especificamente de Machine Learning).
>
> **Justificativa Detalhada:** Um filtro de spam moderno não depende apenas de uma lista fixa de palavras proibidas escrita manualmente por humanos. Em vez disso, o sistema analisa milhares de exemplos históricos de e-mails já rotulados como 'spam' ou 'não spam', aprendendo automaticamente padrões ocultos (combinações de palavras, estrutura de links, reputação do remetente, horários de envio). Com base nesse aprendizado, o modelo toma decisões autônomas ao classificar novas mensagens que chegam à caixa de entrada, simulando a capacidade humana de julgamento e filtragem.

## MÓDULO 03 — O que é Inteligência Artificial? (IA × ML × DL)

*Conceitos fundamentais, paradigmas de programação e distinção entre Classificação e Regressão.*

### 3.1 IA no Nosso Cotidiano Amazônico e Global

A Inteligência Artificial já está presente em diversas aplicações práticas que impactam nosso dia a dia, desde serviços digitais até o monitoramento ambiental e comercial na Amazônia:

- **Filtro de e-mail (Spam):** Analisa características de mensagens recebidas e decide automaticamente se são seguras ou indesejadas.
- **Previsão do nível do Rio Negro:** Séries históricas de medições fluviométricas do Rio Negro permitem que modelos preditivos estimem a cota (nível das águas) nos dias seguintes, apoiando a navegação e a defesa civil.
- **Reconhecimento de espécies por imagem:** Sistemas de visão computacional processam fotografias de pescados e identificam automaticamente a espécie (como tambaqui, pirarucu ou tucunaré).

### 3.2 A Hierarquia Conceitual: IA ⊃ ML ⊃ DL

Na Ciência da Computação, Inteligência Artificial, Machine Learning e Deep Learning não são sinônimos, mas sim conjuntos concêntricos em que cada termo representa uma especialização dentro do anterior:

| **Camada / Conceito** | **Definição Técnica** | **Como Funciona na Prática** |
|---|---|---|
| **Inteligência Artificial (IA)** | Campo mais amplo da computação dedicado a criar sistemas capazes de realizar tarefas que normalmente exigiriam inteligência humana. | Engloba desde sistemas baseados em regras lógicas fixas até algoritmos avançados de aprendizado, raciocínio, percepção visual e linguagem. |
| **Machine Learning (ML)<br>(Aprendizado de Máquina)** | Subárea da IA em que algoritmos aprendem padrões estatísticos diretamente a partir de dados, sem regras escritas manualmente para cada cenário. | Recebe dados históricos (ex.: comprimento e peso de centenas de peixes) e ajusta matematicamente um modelo capaz de fazer previsões para novos casos. |
| **Deep Learning (DL)<br>(Aprendizado Profundo)** | Subárea do Machine Learning inspirada no cérebro humano que utiliza Redes Neurais Artificiais com muitas camadas ocultas ('profundas'). | Cada neurônio recebe valores numéricos, multiplica-os por pesos sinápticos ajustáveis e transmite o sinal adiante. Ideal para imagens, áudio e texto. |

### 3.3 Programação Clássica vs. Machine Learning

A grande revolução trazida pelo Machine Learning está na inversão do paradigma tradicional de desenvolvimento de software:

- **Programação Clássica:** O programador precisa conhecer e escrever manualmente todas as regras de negócio no código. Fluxo: Dados + Regras → Programa → Respostas.
- **Machine Learning:** Fornecemos ao computador exemplos históricos contendo os dados de entrada e as respostas corretas já conhecidas. O algoritmo descobre sozinho as regras matemáticas (o modelo). Fluxo: Dados + Respostas → Algoritmo de ML → Regras (Modelo).

### 3.4 Tipos de Problemas Supervisionados: Classificação vs. Regressão

Quando treinamos um modelo de Machine Learning com exemplos rotulados (aprendizado supervisionado), a primeira pergunta que devemos responder é: o que queremos prever? A resposta define a natureza do problema:

| **Critério** | **Classificação** | **Regressão** |
|---|---|---|
| **O que o modelo prevê?** | Uma categoria, classe ou rótulo discreto. | Um valor numérico contínuo (uma quantidade ou medida). |
| **Natureza da resposta** | Qualitativa / Categórica (ex.: 'Sim' ou 'Não'; 'Tambaqui', 'Tucunaré' ou 'Pirarucu'). | Quantitativa / Numérica (ex.: 3.45 kg; R$ 28.50; 27.80 metros). |
| **Exemplos no Projeto Pescado Inteligente** | • Identificar qual é a espécie do peixe pelas medidas.<br>• Verificar se um lote está próprio para venda (Sim/Não). | • Prever o peso (em kg) de um peixe a partir do seu comprimento.<br>• Estimar o preço por kg de um pescado. |
| **Quando vamos estudar?** | Encontro 07 (Algoritmos de Classificação). | Encontro 06 (Regressão Linear). |

## MÓDULO 04 — Resolução Detalhada da Atividade em Equipe: Classificando Problemas

*Análise completa dos quatro cartões de situações-problema com justificativas técnicas para defesa.*

Na atividade prática em equipe (Slide 17), cada grupo recebeu quatro cartões descrevendo situações reais de aplicação de IA/ML e precisou decidir: (1) se o problema é de Classificação ou Regressão, (2) qual é a resposta devolvida pelo modelo e (3) como defender essa escolha diante da turma. Confira a resolução completa de todos os cartões:

| **Cartão / Situação-Problema** | **Tipo de Problema** | **Resposta Devolvida pelo Modelo** | **Justificativa Técnica e Defesa para a Turma** |
|---|---|---|---|
| **1. Recomendar um vídeo** | Classificação<br>(Binária / Multiclasse) | Uma categoria de decisão (ex.: 'Recomendar' vs. 'Não Recomendar', ou a categoria de interesse do usuário, como 'Esportes', 'Música', 'Tecnologia') acompanhada da probabilidade de clique. | Na estrutura clássica de aprendizado supervisionado, o sistema classifica cada vídeo candidato em uma categoria de relevância para o perfil do usuário (vai assistir / não vai assistir). Nota complementar: caso o sistema fosse modelado para prever o número exato de minutos assistidos, seria regressão; mas para decidir quais vídeos exibir na tela, trata-se de Classificação. |
| **2. Prever a cota do Rio Negro amanhã (em metros)** | Regressão | Um número real contínuo representando o nível do rio em metros (por exemplo: 27,48 m). | A cota fluviométrica do rio é uma grandeza física medida em escala numérica contínua (metros e centímetros). Como o resultado pode assumir infinitos valores decimais dentro de um intervalo, o problema é tipicamente de Regressão. |
| **3. Identificar boto ou tucuxi em uma foto** | Classificação<br>(Visão Computacional) | Um rótulo categórico discreto: 'Boto' (boto-cor-de-rosa) ou 'Tucuxi'. | O modelo analisa os pixels da imagem e escolhe uma entre duas classes mutuamente exclusivas previamente definidas. Não há um 'meio-termo numérico' como saída final, mas sim uma categoria (espécie), caracterizando Classificação. |
| **4. Estimar o preço do tambaqui** | Regressão | Um valor monetário numérico contínuo (por exemplo: R$ 28,50 por kg ou R$ 96,90 pela peça inteira). | Valores monetários (preços) são grandezas quantitativas contínuas. O modelo utiliza características como peso, época do ano e município de origem para calcular uma estimativa numérica de preço, o que define um problema de Regressão. |

## MÓDULO 05 — Projeto Integrador “Pescado Inteligente” e Entrega da Fase 1

*Ciclo de um projeto de dados, estrutura da base do Mercado Adolpho Lisboa e modelos de definição do problema.*

### 5.1 O Ciclo de 6 Etapas de um Projeto de Dados

Todo projeto profissional de Ciência de Dados e Inteligência Artificial segue um fluxo estruturado de seis etapas: (1) Definir o problema, (2) Coletar dados, (3) Explorar e limpar, (4) Modelar, (5) Avaliar e (6) Comunicar. Na Aula 01, executamos exatamente o Passo 1 (Fase 1 do projeto integrador).

### 5.2 Conhecendo a Base de Dados: Mercado Adolpho Lisboa

Ao longo do curso, as equipes trabalharão com um conjunto de dados simulado (valores plausíveis gerados pedagogicamente pela docente) que representa a comercialização de pescados no Mercado Adolpho Lisboa, oriundos de quatro municípios amazonenses: Manacapuru, Parintins, Tefé e Itacoatiara.

| **Nome da Coluna** | **Tipo em Python** | **Exemplo de Valor** | **Descrição e Papel no Projeto** |
|---|---|---|---|
| **especie** | str (texto) | "tambaqui" | Nome popular do pescado comercializado. Pode ser alvo (y) em problemas de classificação. |
| **comprimento_cm** | float (decimal) | 58.5 | Comprimento total do peixe em centímetros. Variável preditora (X) fundamental. |
| **altura_cm** | float (decimal) | 17.2 | Altura máxima do corpo do peixe em centímetros. Ajuda a diferenciar espécies mais arredondadas (como tambaqui) de mais alongadas. |
| **peso_kg** | float (decimal) | 3.4 | Massa do peixe em quilogramas. Pode ser alvo (y) em regressão ou entrada (X) para preço. |
| **preco_kg** | float (decimal) | 28.00 | Valor de venda por quilograma em reais (R$). Alvo (y) para modelos de precificação. |
| **municipio** | str (texto) | "Manacapuru" | Município de origem do lote (Manacapuru, Parintins, Tefé ou Itacoatiara). |

### 5.3 Como Desenvolver a Atividade da Fase 1 (Rascunho do Problema)

Na etapa final da Aula 01, cada equipe (3 a 4 estudantes) deve escolher qual pergunta o seu sistema “Pescado Inteligente” vai responder e redigir o rascunho do problema em duas frases claras e objetivas. Abaixo, apresentamos três modelos completos e prontos para servir de guia ou inspiração para a sua equipe:

> **OPÇÃO A — FOCO EM REGRESSÃO DE PESO (ESTIMATIVA DE BIOMASSA)**
>
> **Pergunta Norteadora:** Qual é o peso esperado (em kg) de um peixe a partir de suas medidas corporais (comprimento e altura) e de sua espécie?
>
> **Rascunho do Problema (2 frases):** Comerciantes e consumidores do Mercado Adolpho Lisboa frequentemente precisam estimar o peso de pescados apenas a partir de suas dimensões físicas antes da pesagem final em balança. Nosso projeto utilizará um modelo de regressão para prever o peso (kg) de cada peixe com base em seu comprimento (cm), altura (cm) e espécie.
>
> **Mapeamento Técnico:** Tipo: Regressão  \|  Entradas (X): especie, comprimento_cm, altura_cm  \|  Saída/Alvo (y): peso_kg.

> **OPÇÃO B — FOCO EM CLASSIFICAÇÃO DE ESPÉCIE (IDENTIFICAÇÃO MORFOMÉTRICA)**
>
> **Pergunta Norteadora:** Qual é a espécie de um pescado comercializado com base em suas medidas físicas e peso?
>
> **Rascunho do Problema (2 frases):** A identificação rápida e padronizada das espécies de peixes comercializadas no Mercado Adolpho Lisboa auxilia no controle de estoque e na fiscalização pesqueira. Nosso sistema aplicará algoritmos de classificação para identificar automaticamente a espécie do pescado a partir de seu comprimento (cm), altura (cm) e peso (kg).
>
> **Mapeamento Técnico:** Tipo: Classificação  \|  Entradas (X): comprimento_cm, altura_cm, peso_kg  \|  Saída/Alvo (y): especie.

> **OPÇÃO C — FOCO EM REGRESSÃO DE PREÇO (PRECIFICAÇÃO INTELIGENTE)**
>
> **Pergunta Norteadora:** Quanto custa o quilograma (preco_kg) de cada pescado considerando sua espécie, porte e município de origem?
>
> **Rascunho do Problema (2 frases):** A variação de preços do pescado entre diferentes espécies, tamanhos e municípios fornecedores dificulta a precificação justa para feirantes e compradores. Desenvolveremos um modelo de regressão capaz de estimar o preço por quilograma (R$/kg) no Mercado Adolpho Lisboa a partir da espécie, medidas biométricas e município de origem.
>
> **Mapeamento Técnico:** Tipo: Regressão  \|  Entradas (X): especie, comprimento_cm, peso_kg, municipio  \|  Saída/Alvo (y): preco_kg.

## MÓDULO 06 — Ambiente Google Colab e Fundamentos de Python

*Guia prático de operação do notebook na nuvem, variáveis, tipos de dados, operadores e I/O.*

### 6.1 Primeiros Passos no Google Colaboratory (Colab)

O Google Colab é um ambiente interativo baseado em Jupyter Notebooks que roda diretamente no navegador, na nuvem do Google, sem necessidade de instalar programas no computador:

- **Passo 1 — Acesso:** Acesse o endereço colab.research.google.com e faça login com sua conta Google.
- **Passo 2 — Criação:** Clique no botão '+ Novo notebook' (New notebook) para criar um arquivo .ipynb.
- **Passo 3 — Organização em Células:** Utilize células de Código (+ Código) para escrever instruções em Python e células de Texto (+ Texto) para organizar títulos, explicações e anotações do projeto.
- **Passo 4 — Execução:** Pressione o atalho Shift + Enter no teclado (ou clique no ícone de play ▶ à esquerda da célula) para rodar o código e visualizar a saída logo abaixo.

> **EXEMPLO INICIAL — OLÁ, AMAZÔNIA! (CÉLULA DE CÓDIGO NO COLAB)**

```python
# Linhas iniciadas com '#' são comentários e são ignoradas pelo Python
print("Olá, Amazônia!")
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
Olá, Amazônia!
```

### 6.2 Variáveis e Tipos de Dados Primitivos

Uma variável é um espaço reservado na memória do computador identificado por um nome, utilizado para armazenar um valor que pode ser consultado ou modificado durante a execução do programa. Em Python, o sinal de igual (=) significa atribuição (recebe). Para descobrir o tipo de qualquer variável, usamos a função nativa type(variavel).

| **Tipo** | **Nome Completo** | **Descrição e Regra de Escrita** | **Exemplo Prático** |
|---|---|---|---|
| **int** | Inteiro (Integer) | Números inteiros positivos, negativos ou zero, sem casas decimais. | quantidade = 3<br>type(quantidade)  # &lt;class 'int'&gt; |
| **float** | Ponto Flutuante (Real) | Números decimais. Atenção: em Python usa-se PONTO (.) e nunca vírgula. | peso_kg = 2.5<br>type(peso_kg)     # &lt;class 'float'&gt; |
| **str** | String (Texto) | Sequência de caracteres delimitada obrigatoriamente por aspas simples ('') ou duplas (""). | especie = "tambaqui"<br>type(especie)     # &lt;class 'str'&gt; |
| **bool** | Booleano (Lógico) | Representa apenas dois estados lógicos possíveis: True (Verdadeiro) ou False (Falso), sempre com inicial maiúscula. | disponivel = True<br>type(disponivel)  # &lt;class 'bool'&gt; |

### 6.3 Operadores Aritméticos e Ordem de Precedência

| **Operador** | **Operação Matemática** | **Exemplo em Python** | **Resultado** | **Observação Importante** |
|---|---|---|---|---|
| **+** | Adição | 10 + 4 | 14 | Também concatena textos se usado entre strings. |
| **-** | Subtração | 10 - 4 | 6 | Operação padrão de diferença. |
| **\*** | Multiplicação | 2.5 \* 28.0 | 70.0 | Usado para calcular valor = peso_kg \* preco_kg. |
| **/** | Divisão Real | 7 / 2 | 3.5 | Sempre retorna um número decimal (float). |
| **\*\*** | Potenciação | 2 \*\* 5 | 32 | Eleva o primeiro número à potência do segundo. |
| **//** | Divisão Inteira | 7 // 2 | 3 | Descarta a parte decimal, mantendo apenas o quociente inteiro. |
| **%** | Módulo (Resto) | 7 % 2 | 1 | Retorna apenas o resto da divisão inteira (útil para saber se um número é par ou ímpar). |
| **( )** | Parênteses | (3 + 2) \* 2 | 10 | Possui prioridade máxima; altera a ordem natural de execução. |

### 6.4 Entrada e Saída de Dados: input(), print(), Casting e f-strings

- **Função print():** Exibe mensagens e valores de variáveis na tela do usuário. Pode receber múltiplos argumentos separados por vírgula ou uma string formatada.
- **Função input():** Exibe uma mensagem na tela, aguarda o usuário digitar algo e pressionar Enter, e devolve o conteúdo digitado. REGRA DE OURO: a função input() SEMPRE devolve um dado do tipo texto (str), mesmo que o usuário digite apenas números!
- **Conversão de Tipos (Type Casting):** Como não é possível multiplicar dois textos (ex.: "2.5" \* "28" gera erro TypeError), precisamos converter explicitamente o retorno do input() usando float(...) para números decimais ou int(...) para números inteiros.
- **Formatação Moderna com f-strings:** Colocando a letra f antes das aspas de um texto (f"..."), podemos inserir variáveis diretamente dentro de chaves {variavel}. Para formatar valores financeiros com exatamente duas casas decimais, utilizamos o especificador :.2f (ex.: {valor:.2f}).

## MÓDULO 07 — Prática Guiada e Resolução Completa do Desafio de Programação

*Análise linha a linha da Calculadora de Venda e resolução passo a passo do Desafio das Três Espécies.*

### 7.1 Prática Guiada: Calculadora de Venda de Pescado (Análise Linha a Linha)

Durante a prática guiada no Google Colab (Slide 27), construímos um programa interativo que solicita ao feirante ou cliente o nome da espécie, o peso em quilogramas e o preço por quilograma, calculando automaticamente o valor total a pagar:

> **CÓDIGO DA PRÁTICA GUIADA — CALCULADORA DE VENDA DE PESCADO**

```python
especie = input("Espécie: ")
peso_kg = float(input("Peso (kg): "))
preco_kg = float(input("Preço por kg: "))
valor = peso_kg * preco_kg
print(f"{especie}: R$ {valor:.2f}")
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
Espécie: tambaqui
Peso (kg): 2.5
Preço por kg: 28
tambaqui: R$ 70.00
```

**Como o computador executa esse script?** Rastreamento detalhado (Teste de Mesa) do que ocorre em cada linha:

- **Linha 1 — especie = input("Espécie: "):** Lê o texto digitado ('tambaqui') e armazena na variável especie com o tipo str. Aqui não usamos float() porque o nome do peixe é um texto.
- **Linha 2 — peso_kg = float(input("Peso (kg): ")):** Lê o texto '2.5' e a função float() o converte imediatamente para o número decimal 2.5, guardando-o na variável peso_kg.
- **Linha 3 — preco_kg = float(input("Preço por kg: ")):** Lê o texto '28' e a função float() o converte para o número decimal 28.0, guardando-o na variável preco_kg.
- **Linha 4 — valor = peso_kg \* preco_kg:** Multiplica 2.5 \* 28.0, obtendo 70.0, e armazena esse resultado na variável valor.
- **Linha 5 — print(f"{especie}: R$ {valor:.2f}"):** A f-string substitui {especie} por 'tambaqui' e {valor:.2f} por '70.00' (garantindo duas casas decimais após o ponto), exibindo 'tambaqui: R$ 70.00'.

> **CUIDADO COM OS DOIS ERROS MAIS COMUNS DE INICIANTES!**
>
> **1. Digitar vírgula em vez de ponto no input numérico:** Se o usuário digitar 2,5 em vez de 2.5, o Python exibirá ValueError: could not convert string to float: '2,5'. Sempre utilize ponto decimal (2.5).
>
> **2. Esquecer a conversão float():** Se escrevermos peso_kg = input("Peso (kg): ") sem float(), o Python tratará peso_kg como texto (str) e falhará na multiplicação com TypeError: can't multiply sequence by non-int of type 'str'.

### 7.2 Desafio da Aula 01: Total de uma Compra com Três Espécies

No Slide 28, foi proposto o seguinte desafio prático: calcular o valor total de uma compra no Mercado Adolpho Lisboa contendo três espécies diferentes de pescado, conforme a tabela de referência abaixo:

| **Espécie** | **Peso Comprado (kg)** | **Preço por kg (R$)** | **Cálculo Matemático do Item** | **Subtotal (R$)** |
|---|---|---|---|---|
| **tambaqui** | 2.5 kg | R$ 28.00 | 2.5 × 28.00 | R$ 70.00 |
| **tucunaré** | 1.8 kg | R$ 32.00 | 1.8 × 32.00 | R$ 57.60 |
| **pirarucu** | 3.0 kg | R$ 45.00 | 3.0 × 45.00 | R$ 135.00 |
| **TOTAL GERAL** | 7.3 kg (soma pesos) | — | 70.00 + 57.60 + 135.00 | R$ 262.60 |

Abaixo apresentamos duas soluções completas para você estudar, testar no Google Colab e entregar: a Versão 1 (cumprindo os quatro passos obrigatórios com variáveis definidas no código) e a Versão 2 (cumprindo também o requisito Extra de leitura dinâmica via teclado com input()).

**Solução 1 — Versão Básica (Variáveis Definidas Diretamente no Código)**

Nesta solução, criamos variáveis individuais claras para cada espécie, calculamos o subtotal de cada item, somamos os três subtotais em uma variável total_compra e exibimos o resumo formatado com duas casas decimais:

> **SOLUÇÃO 1 (PYTHON) — COMPRA COM TRÊS ESPÉCIES (DADOS FIXOS)**

```python
# 1. Criação das variáveis de cada espécie (dados da tabela)
especie_1 = "tambaqui"
peso_1 = 2.5
preco_1 = 28.00

especie_2 = "tucunaré"
peso_2 = 1.8
preco_2 = 32.00

especie_3 = "pirarucu"
peso_3 = 3.0
preco_3 = 45.00

# 2. Cálculo do valor individual de cada item
valor_1 = peso_1 * preco_1   # 2.5 * 28.00 = 70.00
valor_2 = peso_2 * preco_2   # 1.8 * 32.00 = 57.60
valor_3 = peso_3 * preco_3   # 3.0 * 45.00 = 135.00

# 3. Soma dos três valores para obter o total da compra
total_compra = valor_1 + valor_2 + valor_3

# 4. Exibição detalhada dos resultados com print() e f-string
print("=== RESUMO DA COMPRA - MERCADO ADOLPHO LISBOA ===")
print(f"Item 1 - {especie_1}: {peso_1} kg x R$ {preco_1:.2f} = R$ {valor_1:.2f}")
print(f"Item 2 - {especie_2}: {peso_2} kg x R$ {preco_2:.2f} = R$ {valor_2:.2f}")
print(f"Item 3 - {especie_3}: {peso_3} kg x R$ {preco_3:.2f} = R$ {valor_3:.2f}")
print("-" * 52)
print(f"TOTAL A PAGAR: R$ {total_compra:.2f}")
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
=== RESUMO DA COMPRA - MERCADO ADOLPHO LISBOA ===
Item 1 - tambaqui: 2.5 kg x R$ 28.00 = R$ 70.00
Item 2 - tucunaré: 1.8 kg x R$ 32.00 = R$ 57.60
Item 3 - pirarucu: 3.0 kg x R$ 45.00 = R$ 135.00
----------------------------------------------------
TOTAL A PAGAR: R$ 262.60
```

**Solução 2 — Versão Extra (Entrada Interativa via Teclado com input())**

Atendendo ao desafio extra proposto no final do Slide 28 ('Extra: leia os dados com input()'), este programa permite que o usuário digite qualquer espécie, peso e preço diretamente no terminal do Google Colab, tornando a calculadora reutilizável para qualquer venda:

> **SOLUÇÃO 2 (PYTHON) — VERSÃO EXTRA INTERATIVA COM INPUT()**

```python
print("=== CALCULADORA DE VENDA - 3 ESPÉCIES ===")

# Leitura dos dados da 1ª espécie
especie_1 = input("Digite o nome da 1ª espécie: ")
peso_1 = float(input(f"Peso de {especie_1} (kg): "))
preco_1 = float(input(f"Preço por kg de {especie_1} (R$): "))
valor_1 = peso_1 * preco_1

# Leitura dos dados da 2ª espécie
especie_2 = input("\nDigite o nome da 2ª espécie: ")
peso_2 = float(input(f"Peso de {especie_2} (kg): "))
preco_2 = float(input(f"Preço por kg de {especie_2} (R$): "))
valor_2 = peso_2 * preco_2

# Leitura dos dados da 3ª espécie
especie_3 = input("\nDigite o nome da 3ª espécie: ")
peso_3 = float(input(f"Peso de {especie_3} (kg): "))
preco_3 = float(input(f"Preço por kg de {especie_3} (R$): "))
valor_3 = peso_3 * preco_3

# Cálculo do total geral e peso total
peso_total = peso_1 + peso_2 + peso_3
total_compra = valor_1 + valor_2 + valor_3

# Impressão do cupom final
print("\n" + "=" * 45)
print("CUPOM DE VENDA - PESCADO INTELIGENTE")
print("=" * 45)
print(f"1. {especie_1:<12} | {peso_1:>4.1f} kg | R$ {valor_1:>6.2f}")
print(f"2. {especie_2:<12} | {peso_2:>4.1f} kg | R$ {valor_2:>6.2f}")
print(f"3. {especie_3:<12} | {peso_3:>4.1f} kg | R$ {valor_3:>6.2f}")
print("-" * 45)
print(f"Peso Total: {peso_total:.2f} kg")
print(f"VALOR TOTAL: R$ {total_compra:.2f}")
print("=" * 45)
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
=== CALCULADORA DE VENDA - 3 ESPÉCIES ===
Digite o nome da 1ª espécie: tambaqui
Peso de tambaqui (kg): 2.5
Preço por kg de tambaqui (R$): 28.00

Digite o nome da 2ª espécie: tucunaré
Peso de tucunaré (kg): 1.8
Preço por kg de tucunaré (R$): 32.00

Digite o nome da 3ª espécie: pirarucu
Peso de pirarucu (kg): 3.0
Preço por kg de pirarucu (R$): 45.00

=============================================
CUPOM DE VENDA - PESCADO INTELIGENTE
=============================================
1. tambaqui     |  2.5 kg | R$  70.00
2. tucunaré     |  1.8 kg | R$  57.60
3. pirarucu     |  3.0 kg | R$ 135.00
---------------------------------------------
Peso Total: 7.30 kg
VALOR TOTAL: R$ 262.60
=============================================
```

**Dica de Ouro de Boas Práticas:** Na Solução 2, observe o uso de caracteres especiais como \\n (quebra de linha para organizar visualmente as perguntas) e alinhamentos dentro da f-string (:&lt;12 alinha o texto à esquerda em 12 espaços; :&gt;6.2f alinha o número à direita em 6 espaços com 2 casas decimais). Além disso, o operador \* aplicado a uma string ("-" \* 45) repete o traço 45 vezes para criar linhas divisórias elegantes.

## MÓDULO 08 — Checklist da Atividade Avaliativa e Guia de Revisão

*Verificação final das entregas da Aula 01 e preparação para o próximo encontro.*

Antes de encerrar seus estudos da Aula 01, utilize a tabela abaixo para conferir se todos os critérios de avaliação diagnóstica e formativa foram plenamente atendidos:

| **Item Avaliativo** | **Critério de Sucesso Esperado** | **Status** |
|---|---|---|
| **1. Quiz Diagnóstico** | Respondido individualmente no formulário online (lógica, Python, estatística e IA). | [  ] Concluído |
| **2. Script da Calculadora** | Código executado no Google Colab sem erros de sintaxe ou de tipo (TypeError/ValueError). | [  ] Concluído |
| **3. Uso de Variáveis e Tipos** | Emprego adequado de str para nomes, float para pesos/preços e operadores (\* e +). | [  ] Concluído |
| **4. Desafio das 3 Espécies** | Cálculo correto dos subtotais (R$ 70.00, R$ 57.60, R$ 135.00) e total (R$ 262.60). | [  ] Concluído |
| **5. Rascunho do Problema (Fase 1)** | Equipe de 3 a 4 alunos formada e problema do 'Pescado Inteligente' redigido em 2 frases. | [  ] Concluído |
| **6. Bilhete de Saída** | Registro sincero sobre eventuais dúvidas ('O que ainda não ficou claro?') para revisão. | [  ] Concluído |

> **AUTOAVALIAÇÃO RÁPIDA (PARA FIXAÇÃO DO CONTEÚDO)**
>
> **1. Diferenciação Conceitual:** Você consegue explicar com suas próprias palavras por que todo Deep Learning é Machine Learning, mas nem todo Machine Learning é Deep Learning?
>
> **2. Escolha de Modelagem:** Se um feirante quiser prever quantos quilos de tambaqui venderá no próximo sábado, deve usar Classificação ou Regressão? (Resposta: Regressão, pois a quantidade em kg é um número contínuo).
>
> **3. Sintaxe Python:** Por que precisamos envolver input() com float() antes de multiplicar peso por preço? (Resposta: Porque input() sempre retorna texto/str, e operações matemáticas exigem tipos numéricos).
>
> **4. Próxima Aula (Aula 02):** Revise bem variáveis e operadores hoje, pois no próximo encontro avançaremos para estruturas de dados em Python (listas e dicionários), laços de repetição, funções e a biblioteca pandas para manipular a tabela completa do Mercado Adolpho Lisboa!

**Referência Básica:**

- BRAGA, A. P.; CARVALHO, A. C. P. L. F.; LUDERMIR, T. B. Redes Neurais Artificiais: teoria e aplicações. 2. ed. São Paulo: LTC, 2016.
- BRUCE, Peter; BRUCE, Andrew; GEREN, Peter. Practical Statistics for Data Scientists. 2. ed. Sebastopol: O’Reilly, 2020.
- BUSSAB, Wilton de Oliveira; MORETTIN, Pedro Alberto. Estatística Básica. 10. ed. São Paulo: Saraiva, 2024.
- COELHO, Flávio Ulhoa; LOURENÇO, Mary Lilian. Um Curso de Álgebra Linear. 2. ed. São Paulo: EDUSP, 2018. MAGALHÃES, Marcos Nascimento; LIMA, Antonio Carlos Pedroso de. Noções de Probabilidade e Estatística. 7. ed. São Paulo: EDUSP, 2023.
- FORBELLONE, André Luiz Villar; EBERSPÄCHER, Henri Frederico. Lógica de Programação: a construção de algoritmos e estruturas de dados com aplicações em Python. 4. ed. São Paulo: Pearson, 2022.
- GÉRON, Aurélien. Mãos à Obra: Aprendizado de Máquina com Scikit-Learn, Keras & TensorFlow. 3. ed. Rio de Janeiro: Alta Books, 2025.
- GOODFELLOW, I.; BENGIO, Y.; COURVILLE, A. Deep Learning. Cambridge: MIT Press, 2016.
- JAMES, Gareth; WITTEN, Daniela; HASTIE, Trevor; TIBSHIRANI, Robert. An Introduction to Statistical Learning: with Applications in Python. Edição de 2023. [S.l.]: Springer, 2023.
- MATTHES, Eric. Python Crash Course. 3. ed. San Francisco: No Starch Press, 2023.
- MENEZES, Nilo Ney Coutinho. Introdução à Programação com Python: algoritmos e lógica de programação para iniciantes. 4. ed. São Paulo: Novatec,2024.

**Referência Complementar:**

- AGGARWAL, C. C. Neural Networks and Deep Learning: A Textbook. Springer, 2018.
- ANTON, Howard; RORRES, Chris. Álgebra Linear com Aplicações. 10. ed. Porto Alegre: Bookman, 2012.
- CHOLLET, F. Deep Learning with Python. 2. ed. Shelter Island: Manning, 2021.
- CORMEN, Thomas H.; LEISERSON, Charles E.; RIVEST, Ronald L.; STEIN, Clifford. Algoritmos: teoria e prática. 3. ed. Rio de Janeiro: Elsevier, 2012.
- GOODFELLOW, Ian; BENGIO, Yoshua; COURVILLE, Aaron. Deep Learning. Cambridge: MIT Press, 2016.
- HASTIE, Trevor; TIBSHIRANI, Robert; FRIEDMAN, Jerome. The Elements of Statistical Learning. 2. ed. New York: Springer, 2009.
- HAYKIN, S. Neural Networks and Learning Machines. 3. ed. Upper Saddle River: Pearson, 2009.
- JAMES, Gareth; WITTEN, Daniela; HASTIE, Trevor; TIBSHIRANI, Robert. An Introduction to Statistical Learning: with applications in R. 2. ed. New York: Springer, 2021.
- MOLNAR, Christoph. Interpretable Machine Learning. 3. ed. 2025. Disponível em: https://github.com/christophM/interpretable-ml-book. Acesso em: 25 fev. 2026.
- MONTGOMERY, Douglas C.; RUNGER, George C.; HUBELE, Norma Faris. Estatística Aplicada à Engenharia. 2. ed. São Paulo: LTC, 2004. STEWART, James; WATSON, Saleem; CLEGG, Daniel K. Cálculo: volume 1. 9. ed. São Paulo: Cengage, 2021.
- PYTHON SOFTWARE FOUNDATION. Python 3 Documentation. [S. l.]: Python Software Foundation, [s. d.]. Disponível em: https://docs.python.org/3/. Acesso em: 10 abril. 2026.
- SWEIGART, Al. Automatize Tarefas Maçantes com Python. 3. ed. São Paulo: Novatec, 2015.
