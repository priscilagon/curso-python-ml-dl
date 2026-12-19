# Curso de Python, Machine Learning e Deep Learning — Edição Completa

Fundamentos de IA Aplicada: Python, Estatística, Machine Learning e Deep Learning. Carga horária de 20 horas em 10 encontros de 2 horas, com o projeto integrador “Pescado Inteligente”.

Este arquivo reúne todo o material do curso em um único documento.

## Sumário

- [Parte 1 — Procedimentos didáticos (plano das 10 aulas)](#parte-1--procedimentos-didáticos-plano-das-10-aulas)
- [Parte 2 — Aula 01: IA, Machine Learning e Deep Learning](#parte-2--aula-01-ia-machine-learning-e-deep-learning)
  - Slides · Guia de estudo
- [Parte 3 — Aula 02: Python para dados](#parte-3--aula-02-python-para-dados)
  - Slides · Guia de estudo

---

## Parte 1 — Procedimentos didáticos (plano das 10 aulas)

> Componente Curricular: Fundamentos de IA Aplicada – Python, Estatística, Machine Learning e Deep Learning
>
> *Carga horária: 20 horas • 10 encontros de 2 horas*

## 1. Identificação

| **Componente curricular** | Fundamentos de IA Aplicada: Python, Estatística, Machine Learning e Deep Learning (título provisório, ajustar ao PPC) |
|---|---|
| **Curso / Turma** | Cursos técnicos da área de Informática e Inteligência Artificial (CETAM) |
| **Carga horária** | 20 horas, distribuídas em 10 encontros (dias) de 2 horas (120 minutos) cada |
| **Competência técnica e socioemocional** | Programar em Python, analisar dados com estatística descritiva, treinar e avaliar modelos de Machine Learning e compreender redes neurais (Deep Learning), com ética, pensamento crítico, colaboração, comunicação e responsabilidade no uso de dados e de resultados. |
| **Práticas profissionais sugeridas** | Projeto integrador “Pescado Inteligente” (dados do Mercado Adolpho Lisboa, Manaus)<br>Laboratório de Avaliação e Comparação de Modelos<br>Mini-rede neural (MLP) aplicada ao projeto |

## 2. Organização didática geral

Todas as aulas seguem a aprendizagem baseada em projetos. Em equipes de 3 a 4 estudantes, a turma desenvolve ao longo dos 10 encontros o projeto “Pescado Inteligente”: com dados do comércio de pescado de Manaus (tambaqui, pirarucu, matrinxã, tucunaré e jaraqui, vindos de Manacapuru, Parintins, Tefé e Itacoatiara), as equipes preveem o peso e o preço dos peixes e classificam a espécie. Cada aula informa a fase do projeto, o detalhamento dos 120 minutos, as habilidades e a atividade avaliativa.

Estrutura-padrão de uma aula de 2 horas (os tempos variam conforme o conteúdo, mas sempre somam 120 minutos):

- Retomada (10 a 15 min): revisão da aula anterior, devolutiva e dúvidas.
- Exposição dialogada (25 a 30 min): problematização com exemplos regionais e sistematização dos conceitos, muitas vezes com atividade desplugada.
- Prática guiada (25 a 40 min): o professor demonstra no Python/Colab e os estudantes reproduzem simultaneamente.
- Pausa ativa (10 min).
- Projeto (15 a 25 min): aplicação do conteúdo ao projeto da equipe, com mediação do professor.
- Atividade avaliativa / fechamento (15 a 55 min): produção, entrega ou socialização que gera evidência de aprendizagem.

Metodologias: aprendizagem baseada em projetos, estudo de caso, aprendizagem entre pares, atividades desplugadas, prática guiada em laboratório e revisão cruzada.

Recursos gerais: laboratório de informática; Python 3 no Google Colab (pandas, NumPy, matplotlib/seaborn, scikit-learn e TensorFlow/Keras); projetor; quadro; arquivo pescado_amazonas.csv. O conjunto de dados é simulado: o professor o gera em Python com valores plausíveis, inserindo alguns valores faltantes e outliers de propósito. Se houver dados reais de feiras ou do INPA, eles podem substituí-lo.

## 3. Fases do projeto integrador

| **Fase** | **Descrição** | **Aulas** |
|---|---|---|
| **Abertura / Fase 1** | Apresentação do projeto, formação das equipes e definição do problema | 1 |
| **Fase 2** | Coleta, organização e exploração dos dados (Python, pandas e gráficos) | 2 e 3 |
| **Fase 3** | Análise estatística: medidas descritivas, outliers, probabilidade, normal e correlação | 4 e 5 |
| **Fase 4** | Modelagem: regressão linear, regressão logística, k-NN e árvore de decisão | 6 e 7 |
| **Fase 4/5** | Avaliação, validação cruzada e seleção do modelo | 8 |
| **Fase 5** | Deep Learning: MLP com Keras e comparação com o modelo clássico | 9 |
| **Fase 6** | Comunicação, ética e apresentação final | 10 |

## 4. Quadro-resumo das 10 aulas

| **Aula** | **Tema** | **Fase do projeto** | **Atividade avaliativa** |
|---|---|---|---|
| **1** | Abertura: IA, Machine Learning e Deep Learning, ambiente Python e primeiros programas | Abertura / Fase 1 – Definição do problema | Diagnóstica e formativa: quiz diagnóstico + script da calculadora de venda de pescado. |
| **2** | Python para dados: listas, dicionários, laços, funções e introdução ao pandas | Fase 2 – Coleta e organização dos dados | Formativa: mini-desafio individual com pandas e dicionário de dados da equipe. |
| **3** | Exploração e visualização de dados: qualidade, faltantes e gráficos | Fase 2 – Exploração inicial (EDA) | AV1 – Notebook de exploração de dados (prática individual em laboratório).: |
| **4** | Estatística descritiva: medidas de tendência central, dispersão e outliers | Fase 3 – Análise estatística (descritiva) | Formativa: exercício “Média ou mediana?” (individual) + quadro-resumo estatístico da equipe. |
| **5** | Probabilidade, distribuição normal, amostragem e correlação | Fase 3 – Análise estatística (relações) | AV2 – Relatório estatístico no notebook (prática individual).: |
| **6** | Fundamentos de Machine Learning: preparação dos dados e regressão linear | Fase 4 – Modelagem: regressão linear | Formativa: ficha do modelo-base de regressão e tabela de experimentos da equipe. |
| **7** | Classificação: regressão logística, k-NN e árvore de decisão | Fase 4 – Modelagem: classificação | Formativa: quiz de classificação (individual) + tabela de experimentos da equipe. |
| **8** | Avaliação e comparação de modelos: métricas, validação cruzada e overfitting | Fase 4/5 – Avaliação e seleção do modelo | AV3 – Relatório do laboratório de comparação de modelos (produção em equipe).: |
| **9** | Introdução ao Deep Learning: neurônio artificial e rede MLP com Keras | Fase 5 – Deep Learning (MLP) | Formativa: tabela comparativa ML clássico × MLP e curva de aprendizado da equipe. |
| **10** | Comunicação dos resultados, ética em IA e apresentação final do projeto | Fase 6 – Comunicação e apresentação final | AV4 – Apresentação final e notebook do projeto integrador (equipe), com avaliação entre pares.: |

## 5. Avaliação

O componente tem 4 atividades avaliativas (AV1 a AV4), além da avaliação diagnóstica e das atividades formativas de cada aula. A forma de atribuir conceitos ou notas segue o PPC e as normas da instituição.

| **Avaliação** | **Aula** | **Instrumento** |
|---|---|---|
| **Diagnóstica** | 1 | Quiz diagnóstico (sem nota) |
| **AV1** | 3 | Notebook de exploração de dados (individual) |
| **AV2** | 5 | Relatório estatístico no notebook (individual) |
| **AV3** | 8 | Laboratório de Avaliação e Comparação de Modelos (equipe) |
| **AV4** | 10 | Apresentação final e notebook do projeto (equipe + avaliação entre pares) |

## 6. Procedimentos didáticos por aula

*Legenda de cores na coluna “Tempo”: linhas em cinza são pausas; linhas em verde correspondem a momentos de avaliação ou de entrega de evidência de aprendizagem.*

### Aula 1 – Abertura: IA, Machine Learning e Deep Learning, ambiente Python e primeiros programas

| **Duração** | 2 horas (120 minutos) |
|---|---|
| **Fase do projeto** | Abertura do projeto integrador – apresentação do projeto “Pescado Inteligente” e do ciclo de um projeto de dados (Fase 1 – Definição do problema) |
| **Habilidade técnica** | Diferenciar IA, Machine Learning e Deep Learning e escrever os primeiros programas em Python (variáveis, tipos de dados, operadores, entrada e saída) no Google Colab. |
| **Objetos de conhecimento** | IA × ML × DL; tipos de problemas (classificação, regressão); ambiente Jupyter/Colab; variáveis, tipos (int, float, str, bool), operadores, print() e input(). |
| **Aspecto socioemocional** | Colaboração e ética no uso de dados e de ferramentas de IA (contrato pedagógico). |
| **Recursos** | Laboratório de informática; Google Colab; projetor; quadro; cartões impressos com situações-problema. |

**Procedimentos didáticos**

| **Tempo** | **Momento** | **Descrição das ações** |
|---|---|---|
| **0h00 – 0h15**<br>15 min | **Acolhida e contrato pedagógico** | Apresentação da ementa, dos 10 encontros de 2h, do projeto integrador e dos critérios de avaliação. Construção coletiva dos combinados (respeito, colaboração, uso responsável de dados e de IA). |
| **0h15 – 0h30**<br>15 min | **Diagnóstico inicial** | Quiz diagnóstico em formulário online (lógica, Python básico, estatística e noções de IA). Não vale nota; serve para calibrar o ritmo e identificar quem precisa de reforço. |
| **0h30 – 1h00**<br>30 min | **Exposição dialogada: o que é IA?** | Partir de exemplos próximos (filtro de spam, previsão do nível do Rio Negro, reconhecimento de espécies por foto). Sistematizar IA ⊃ ML ⊃ DL e os tipos de problema. Apresentar o projeto “Pescado Inteligente”: usar dados do Mercado Adolpho Lisboa (conjunto simulado) para prever peso e preço e classificar espécies, passando por 5 fases. |
| **1h00 – 1h10**<br>10 min | **Pausa** | Pausa ativa (alongamento e hidratação). |
| **1h10 – 1h45**<br>35 min | **Prática guiada: primeiro notebook** | No Colab, criar variáveis (espécie, peso_kg, preco_kg), calcular o valor da venda (peso × preço), formatar a saída com print() e receber dados com input(). Desafio: calcular o total de uma compra com três espécies. |
| **1h45 – 2h00**<br>15 min | **Fechamento e Fase 1** | Formação das equipes (3 a 4 estudantes) e primeiro rascunho do problema da equipe: “Que pergunta o Pescado Inteligente vai responder?”. Bilhete de saída: o que ainda não ficou claro? |

**Atividade avaliativa**

| **Instrumento** | Diagnóstica e formativa: quiz diagnóstico + script da calculadora de venda de pescado. |
|---|---|
| **Critérios de avaliação** | Participação; script executa sem erro; uso correto de variáveis, tipos e operadores; clareza do rascunho do problema. |

### Aula 2 – Python para dados: listas, dicionários, laços, funções e introdução ao pandas

| **Duração** | 2 horas (120 minutos) |
|---|---|
| **Fase do projeto** | Fase 2 – Coleta e organização dos dados |
| **Habilidade técnica** | Organizar e percorrer dados com listas, dicionários, laços e funções e carregar um arquivo CSV em um DataFrame do pandas, selecionando colunas e linhas. |
| **Objetos de conhecimento** | Estruturas de dados (listas, dicionários); estruturas de repetição (for) e decisão (if); funções (def); pandas: read_csv, head, info, describe, filtros e groupby simples. |
| **Aspecto socioemocional** | Autonomia e persistência na resolução de erros de código. |
| **Recursos** | Laboratório de informática; Colab; arquivo pescado_amazonas.csv (conjunto simulado, gerado pelo professor); projetor. |

**Procedimentos didáticos**

| **Tempo** | **Momento** | **Descrição das ações** |
|---|---|---|
| **0h00 – 0h10**<br>10 min | **Retomada** | Devolutiva do quiz diagnóstico, revisão da calculadora da aula 1 e dúvidas sobre variáveis e tipos. |
| **0h10 – 0h40**<br>30 min | **Exposição e prática: estruturas básicas** | Demonstrar listas de pesos e dicionários de espécies (espécie → preço médio), if/else para classificar o peixe como “grande” ou “pequeno”, for para somar valores e uma função def calcula_total(). Os estudantes reproduzem cada exemplo em seguida. |
| **0h40 – 0h50**<br>10 min | **Pausa** | Pausa ativa. |
| **0h50 – 1h20**<br>30 min | **Prática guiada: pandas** | Carregar o CSV com read_csv; usar head(), info() e describe(); selecionar colunas; filtrar espécies (ex.: tambaqui com mais de 3 kg); agrupar por município com groupby; responder a 3 perguntas propostas. |
| **1h20 – 1h45**<br>25 min | **Projeto – Fase 2** | Cada equipe cria o dicionário de dados do conjunto (nome, tipo, unidade e significado de cada coluna) e define a variável de interesse (peso ou preço). |
| **1h45 – 2h00**<br>15 min | **Mini-desafio individual** | Em um notebook, o estudante carrega o CSV e responde a 3 perguntas usando filtro e groupby. Envio pelo Classroom ou pasta compartilhada. |

**Atividade avaliativa**

| **Instrumento** | Formativa: mini-desafio individual com pandas e dicionário de dados da equipe. |
|---|---|
| **Critérios de avaliação** | Leitura correta do CSV; filtros e agrupamentos corretos; dicionário de dados completo e coerente com as colunas. |

### Aula 3 – Exploração e visualização de dados: qualidade, faltantes e gráficos

| **Duração** | 2 horas (120 minutos) |
|---|---|
| **Fase do projeto** | Fase 2 – Exploração inicial dos dados (EDA) |
| **Habilidade técnica** | Diagnosticar a qualidade de um conjunto de dados (faltantes, duplicados, tipos) e construir gráficos que respondam a perguntas do projeto. |
| **Objetos de conhecimento** | Qualidade de dados; valores faltantes e duplicados (isna, dropna, fillna, drop_duplicates); gráficos de barras, histograma e dispersão com matplotlib/seaborn. |
| **Aspecto socioemocional** | Responsabilidade e honestidade na apresentação de dados. |
| **Recursos** | Laboratório de informática; Colab (pandas, matplotlib, seaborn); projetor. |

**Procedimentos didáticos**

| **Tempo** | **Momento** | **Descrição das ações** |
|---|---|---|
| **0h00 – 0h10**<br>10 min | **Retomada** | Revisão rápida do pandas e correção coletiva do mini-desafio da aula 2. |
| **0h10 – 0h35**<br>25 min | **Exposição dialogada** | Por que dados “sujos” levam a modelos ruins? Tipos de problema: faltantes, duplicados, tipos errados, valores impossíveis (peso negativo). Escolha do gráfico conforme a pergunta (barras, histograma, dispersão) e como evitar gráficos enganosos. |
| **0h35 – 1h00**<br>25 min | **Prática guiada** | Diagnosticar o CSV com isna().sum() e duplicated(); tratar faltantes com mediana ou remoção justificada; gerar barras de preço médio por espécie, histograma de pesos e dispersão comprimento × peso, com título e rótulos. |
| **1h00 – 1h10**<br>10 min | **Pausa** | Pausa ativa. |
| **1h10 – 1h45**<br>35 min | **AV1 – Notebook de exploração (individual)** | Cada estudante entrega um notebook com: diagnóstico de qualidade, tratamento justificado dos faltantes, 3 gráficos e uma frase de interpretação para cada um. |
| **1h45 – 2h00**<br>15 min | **Projeto – Fase 2** | As equipes registram no diário do projeto os problemas de qualidade encontrados e as decisões de tratamento. Bilhete de saída. |

**Atividade avaliativa**

| **Instrumento** | AV1 – Notebook de exploração de dados (prática individual em laboratório). |
|---|---|
| **Critérios de avaliação** | Diagnóstico correto (30%); tratamento justificado (25%); gráficos adequados e legíveis (25%); interpretação coerente (20%). |

### Aula 4 – Estatística descritiva: medidas de tendência central, dispersão e outliers

| **Duração** | 2 horas (120 minutos) |
|---|---|
| **Fase do projeto** | Fase 3 – Análise estatística (descritiva) |
| **Habilidade técnica** | Calcular e interpretar média, mediana, moda, variância, desvio padrão e quartis, e identificar valores atípicos (outliers) em dados reais do projeto. |
| **Objetos de conhecimento** | Média, mediana, moda; amplitude, variância e desvio padrão; quartis e intervalo interquartil; boxplot e histograma; critério de outlier (1,5 × IQR). |
| **Aspecto socioemocional** | Pensamento crítico: perguntar “o que esse número esconde?”. |
| **Recursos** | Laboratório de informática; Colab; calculadora; quadro; folha com 10 preços de tambaqui em feiras de Manaus (valores fictícios). |

**Procedimentos didáticos**

| **Tempo** | **Momento** | **Descrição das ações** |
|---|---|---|
| **0h00 – 0h10**<br>10 min | **Retomada** | Devolutiva da AV1 com os erros mais comuns e um exemplo de bom gráfico. |
| **0h10 – 0h40**<br>30 min | **Exposição desplugada** | Com 10 preços de tambaqui no quadro, calcular à mão média, mediana, moda, amplitude e desvio padrão. Inserir um preço de R$ 90,00 e discutir o efeito do outlier em cada medida. Quando usar média e quando usar mediana? |
| **0h40 – 0h50**<br>10 min | **Pausa** | Pausa ativa. |
| **0h50 – 1h20**<br>30 min | **Prática guiada: estatística no pandas** | Usar mean(), median(), std(), quantile() e describe(); construir boxplot por espécie; aplicar a regra 1,5 × IQR para marcar outliers e comparar o resultado com o cálculo manual. |
| **1h20 – 1h45**<br>25 min | **Projeto – Fase 3** | As equipes calculam as estatísticas de peso e preço por espécie e por município, listam os outliers encontrados e decidem se os mantêm ou não, com justificativa. |
| **1h45 – 2h00**<br>15 min | **Quadro-resumo estatístico** | Exercício “Média ou mediana?”: cada estudante escolhe a medida mais adequada para 3 situações e justifica por escrito. A equipe entrega o quadro-resumo do projeto. |

**Atividade avaliativa**

| **Instrumento** | Formativa: exercício “Média ou mediana?” (individual) + quadro-resumo estatístico da equipe. |
|---|---|
| **Critérios de avaliação** | Cálculo correto das medidas; escolha justificada da medida; outliers identificados com critério explícito. |

### Aula 5 – Probabilidade, distribuição normal, amostragem e correlação

| **Duração** | 2 horas (120 minutos) |
|---|---|
| **Fase do projeto** | Fase 3 – Análise estatística (relações entre variáveis) |
| **Habilidade técnica** | Interpretar probabilidades simples, a distribuição normal e o coeficiente de correlação, distinguindo correlação de causalidade, para formular hipóteses sobre os dados. |
| **Objetos de conhecimento** | Probabilidade como frequência relativa; população × amostra; distribuição normal e regra 68-95-99,7; correlação de Pearson; mapa de calor; correlação × causalidade. |
| **Aspecto socioemocional** | Comunicação: explicar resultados estatísticos com linguagem acessível. |
| **Recursos** | Laboratório de informática; Colab (pandas, seaborn); projetor; cartões com exemplos de correlações enganosas. |

**Procedimentos didáticos**

| **Tempo** | **Momento** | **Descrição das ações** |
|---|---|---|
| **0h00 – 0h10**<br>10 min | **Retomada** | Revisão das medidas de dispersão e discussão do quadro-resumo da aula 4. |
| **0h10 – 0h35**<br>25 min | **Exposição dialogada** | Probabilidade como frequência relativa (qual a chance de um peixe da amostra ser tambaqui?). Amostra e população. Curva normal e regra 68-95-99,7 aplicada ao peso. Correlação de Pearson (−1 a +1) e exemplos de correlações sem causalidade. |
| **0h35 – 0h45**<br>10 min | **Pausa** | Pausa ativa. |
| **0h45 – 1h05**<br>20 min | **Prática guiada** | Calcular probabilidades com value_counts(normalize=True); verificar se o peso de uma espécie segue aproximadamente a normal (histograma); usar df.corr() e um mapa de calor; gerar dispersão comprimento × peso. |
| **1h05 – 1h20**<br>15 min | **Projeto – Fase 3** | Cada equipe escreve 2 hipóteses testáveis (ex.: “peixes mais compridos têm preço por kg menor”) e escolhe a variável-alvo do modelo. |
| **1h20 – 2h00**<br>40 min | **AV2 – Relatório estatístico (individual)** | Prática em laboratório: a partir do conjunto do projeto, o estudante calcula medidas descritivas, uma probabilidade e uma correlação, e escreve uma interpretação de até 10 linhas, apontando uma limitação. |

**Atividade avaliativa**

| **Instrumento** | AV2 – Relatório estatístico no notebook (prática individual). |
|---|---|
| **Critérios de avaliação** | Cálculos corretos (35%); interpretação coerente (35%); distinção entre correlação e causalidade (15%); clareza da escrita (15%). |

### Aula 6 – Fundamentos de Machine Learning: preparação dos dados e regressão linear

| **Duração** | 2 horas (120 minutos) |
|---|---|
| **Fase do projeto** | Fase 4 – Modelagem (pré-processamento e regressão linear como modelo-base) |
| **Habilidade técnica** | Preparar dados para modelagem (divisão treino/teste, escala e codificação) e treinar e avaliar um modelo de regressão linear com scikit-learn. |
| **Objetos de conhecimento** | Aprendizado supervisionado; features e target; divisão treino/teste; padronização; codificação de variáveis categóricas; regressão linear; MAE, RMSE e R². |
| **Aspecto socioemocional** | Responsabilidade científica: não “vazar” dados de teste para o treino. |
| **Recursos** | Laboratório de informática; Colab (scikit-learn, pandas); projetor; quadro. |

**Procedimentos didáticos**

| **Tempo** | **Momento** | **Descrição das ações** |
|---|---|---|
| **0h00 – 0h10**<br>10 min | **Retomada** | Retomar as hipóteses da aula 5 e relacionar a correlação comprimento × peso com a ideia de “prever” o peso. |
| **0h10 – 0h35**<br>25 min | **Exposição dialogada** | Aprendizado supervisionado: features e target. Por que separar treino e teste (analogia: prova com questões inéditas). A reta como modelo e o erro de previsão. Métricas MAE, RMSE e R². Padronização e codificação de variáveis categóricas. |
| **0h35 – 0h45**<br>10 min | **Pausa** | Pausa ativa. |
| **0h45 – 1h20**<br>35 min | **Prática guiada** | Aplicar train_test_split com random_state; codificar espécie com get_dummies; padronizar com StandardScaler (ajustado só no treino); treinar LinearRegression para prever peso_kg; calcular MAE, RMSE e R² no teste. |
| **1h20 – 1h45**<br>25 min | **Projeto – Fase 4** | As equipes definem o problema de regressão (peso ou preço), treinam o modelo-base e registram na tabela de experimentos as métricas obtidas. |
| **1h45 – 2h00**<br>15 min | **Ficha do modelo-base** | Cada equipe preenche a ficha: variável-alvo, features, divisão dos dados, métricas e uma frase sobre o que o erro significa na prática (ex.: erro médio de 0,4 kg). |

**Atividade avaliativa**

| **Instrumento** | Formativa: ficha do modelo-base de regressão e tabela de experimentos da equipe. |
|---|---|
| **Critérios de avaliação** | Divisão treino/teste correta e sem vazamento; métricas calculadas e interpretadas; registro organizado dos experimentos. |

### Aula 7 – Classificação: regressão logística, k-NN e árvore de decisão

| **Duração** | 2 horas (120 minutos) |
|---|---|
| **Fase do projeto** | Fase 4 – Modelagem (classificação da espécie) |
| **Habilidade técnica** | Treinar modelos de classificação (regressão logística, k-NN e árvore de decisão) e ler a matriz de confusão para entender os erros do modelo. |
| **Objetos de conhecimento** | Classificação binária e multiclasse; regressão logística; k-vizinhos mais próximos; árvore de decisão; matriz de confusão e acurácia. |
| **Aspecto socioemocional** | Colaboração: divisão de tarefas na equipe (cada integrante testa um modelo). |
| **Recursos** | Laboratório de informática; Colab (scikit-learn); projetor; cartões “vizinhos” para atividade desplugada. |

**Procedimentos didáticos**

| **Tempo** | **Momento** | **Descrição das ações** |
|---|---|---|
| **0h00 – 0h10**<br>10 min | **Retomada** | Devolutiva das fichas da aula 6 e revisão de treino/teste. |
| **0h10 – 0h35**<br>25 min | **Exposição com atividade desplugada** | “k-NN humano”: com cartões de peixes com comprimento e peso, a turma classifica um peixe novo pelos k vizinhos. Em seguida, sistematizar a lógica da regressão logística (probabilidade), da árvore (perguntas sim/não) e a matriz de confusão. |
| **0h35 – 0h45**<br>10 min | **Pausa** | Pausa ativa. |
| **0h45 – 1h20**<br>35 min | **Prática guiada** | Predizer a espécie a partir de comprimento, altura e peso: treinar LogisticRegression, KNeighborsClassifier (variando k) e DecisionTreeClassifier (variando max_depth); gerar confusion_matrix e acurácia; visualizar a árvore com plot_tree. |
| **1h20 – 1h45**<br>25 min | **Projeto – Fase 4** | Cada integrante da equipe treina um modelo diferente e registra os resultados na tabela de experimentos; a equipe identifica quais espécies o modelo mais confunde. |
| **1h45 – 2h00**<br>15 min | **Ficha do modelo e quiz formativo** | Quiz de 5 questões (formulário online) sobre classificação e matriz de confusão + ficha do melhor modelo da equipe. |

**Atividade avaliativa**

| **Instrumento** | Formativa: quiz de classificação (individual) + tabela de experimentos da equipe. |
|---|---|
| **Critérios de avaliação** | Treinamento correto dos três modelos; leitura correta da matriz de confusão; registro dos experimentos; participação no trabalho em equipe. |

### Aula 8 – Avaliação e comparação de modelos: métricas, validação cruzada e overfitting

| **Duração** | 2 horas (120 minutos) |
|---|---|
| **Fase do projeto** | Fase 4/5 – Avaliação e seleção do modelo |
| **Habilidade técnica** | Avaliar modelos com métricas adequadas e validação cruzada, identificar overfitting e underfitting e justificar a escolha do melhor modelo. |
| **Objetos de conhecimento** | Precisão, recall e F1; validação cruzada; overfitting e underfitting; comparação de modelos; escolha da métrica conforme o problema. |
| **Aspecto socioemocional** | Pensamento crítico e ética: decidir qual erro é mais grave em cada contexto. |
| **Recursos** | Laboratório de informática; Colab (scikit-learn); projetor; modelo de relatório comparativo. |

**Procedimentos didáticos**

| **Tempo** | **Momento** | **Descrição das ações** |
|---|---|---|
| **0h00 – 0h10**<br>10 min | **Retomada** | Discutir as matrizes de confusão da aula 7: onde o modelo errou e por quê? |
| **0h10 – 0h35**<br>25 min | **Exposição dialogada** | Acurácia não basta: precisão, recall e F1 com exemplo (classificar pescado como “próprio para consumo” – que erro é pior?). Validação cruzada. Overfitting e underfitting pelas curvas de treino e teste. |
| **0h35 – 0h45**<br>10 min | **Pausa** | Pausa ativa. |
| **0h45 – 1h10**<br>25 min | **Prática guiada** | Usar classification_report e cross_val_score (cv=5); comparar acurácia de treino e de teste de uma árvore com max_depth crescente para evidenciar overfitting; montar a tabela comparativa dos modelos. |
| **1h10 – 1h45**<br>35 min | **AV3 – Laboratório de Avaliação e Comparação de Modelos (equipe)** | Cada equipe compara ao menos três modelos nas mesmas condições (mesma divisão e validação cruzada), apresenta a tabela de métricas e justifica por escrito a escolha do modelo final, indicando uma limitação. |
| **1h45 – 2h00**<br>15 min | **Socialização** | Cada equipe apresenta em 2 minutos o modelo escolhido e o motivo. Turma e professor fazem uma pergunta por equipe. |

**Atividade avaliativa**

| **Instrumento** | AV3 – Relatório do laboratório de comparação de modelos (produção em equipe). |
|---|---|
| **Critérios de avaliação** | Comparação em condições justas (30%); métricas adequadas ao problema (25%); justificativa da escolha (25%); identificação de limitações (10%); trabalho em equipe (10%). |

### Aula 9 – Introdução ao Deep Learning: neurônio artificial e rede MLP com Keras

| **Duração** | 2 horas (120 minutos) |
|---|---|
| **Fase do projeto** | Fase 5 – Deep Learning (MLP no problema do projeto) |
| **Habilidade técnica** | Explicar o funcionamento de um neurônio artificial e de uma rede MLP e treinar uma rede simples com Keras, comparando seu desempenho com o do melhor modelo clássico. |
| **Objetos de conhecimento** | Neurônio artificial, pesos, função de ativação; camadas; função de perda; épocas; retropropagação (noção); MLP com Keras; noção de CNN e RNN. |
| **Aspecto socioemocional** | Curiosidade científica e abertura ao erro: redes neurais exigem testar e ajustar. |
| **Recursos** | Laboratório de informática; Colab com TensorFlow/Keras; projetor; fichas de papel para a atividade “rede humana”. |

**Procedimentos didáticos**

| **Tempo** | **Momento** | **Descrição das ações** |
|---|---|---|
| **0h00 – 0h10**<br>10 min | **Retomada** | Relembrar o melhor modelo da aula 8 e as métricas obtidas, que servirão de referência. |
| **0h10 – 0h35**<br>25 min | **Exposição com atividade desplugada** | “Rede humana”: três grupos simulam camada de entrada, camada escondida e saída, passando valores multiplicados por pesos. Sistematizar neurônio, ativação (ReLU, softmax), perda, épocas e a ideia de ajuste de pesos por retropropagação. |
| **0h35 – 0h45**<br>10 min | **Pausa** | Pausa ativa. |
| **0h45 – 1h25**<br>40 min | **Prática guiada: MLP com Keras** | Montar Sequential com duas camadas Dense; compilar com perda e otimizador adequados; treinar por 50 épocas com validation_split; plotar a curva de perda de treino e validação; avaliar no conjunto de teste; testar a variação do número de neurônios. |
| **1h25 – 1h45**<br>20 min | **Projeto – Fase 5** | As equipes treinam a MLP com os dados do projeto e preenchem a tabela comparativa: melhor modelo clássico × MLP (métricas, tempo de treino e facilidade de explicação). |
| **1h45 – 2h00**<br>15 min | **Fechamento e registro** | Conversa sobre quando Deep Learning vale a pena (imagens de peixes, áudio de botos, séries de nível dos rios) e quando um modelo clássico basta. Bilhete de saída com um argumento a favor e um contra a MLP neste projeto. |

**Atividade avaliativa**

| **Instrumento** | Formativa: tabela comparativa ML clássico × MLP e curva de aprendizado da equipe. |
|---|---|
| **Critérios de avaliação** | Rede treinada e avaliada corretamente; leitura da curva de perda; comparação justa com o modelo clássico; argumento coerente no bilhete de saída. |

### Aula 10 – Comunicação dos resultados, ética em IA e apresentação final do projeto

| **Duração** | 2 horas (120 minutos) |
|---|---|
| **Fase do projeto** | Fase 6 – Comunicação e apresentação final |
| **Habilidade técnica** | Comunicar de forma clara e responsável os resultados do projeto, explicando problema, dados, método, métricas, limitações e riscos éticos. |
| **Objetos de conhecimento** | Narrativa com dados (storytelling); estrutura de apresentação técnica; limitações e vieses; privacidade e uso responsável de dados e IA; documentação do notebook. |
| **Aspecto socioemocional** | Comunicação, responsabilidade e empatia ao dar e receber feedback. |
| **Recursos** | Laboratório de informática; projetor; roteiro de apresentação; ficha de avaliação entre pares. |

**Procedimentos didáticos**

| **Tempo** | **Momento** | **Descrição das ações** |
|---|---|---|
| **0h00 – 0h10**<br>10 min | **Acolhida e ajustes finais** | Últimos ajustes nos notebooks e nos slides; sorteio da ordem de apresentação. |
| **0h10 – 0h25**<br>15 min | **Orientações sobre comunicação e ética** | Estrutura em 5 partes: problema, dados, método, resultados, limitações. Discussão rápida: dados simulados × reais, viés de amostragem (ex.: só um município), uso responsável de IA e proteção de dados pessoais. |
| **0h25 – 0h35**<br>10 min | **Pausa** | Pausa ativa. |
| **0h35 – 1h30**<br>55 min | **AV4 – Apresentação final do projeto “Pescado Inteligente”** | Cada equipe apresenta em até 8 minutos, com demonstração do notebook, seguida de 2 minutos de perguntas. As demais equipes preenchem a ficha de avaliação entre pares; o professor usa a rubrica. |
| **1h30 – 1h45**<br>15 min | **Devolutiva coletiva** | Professor e turma destacam acertos, pontos de melhoria e como o projeto poderia usar dados reais de feiras e do INPA. |
| **1h45 – 2h00**<br>15 min | **Encerramento** | Autoavaliação individual, avaliação do componente e orientações sobre continuidade (aprofundar em ML, estatística e Deep Learning). |

**Atividade avaliativa**

| **Instrumento** | AV4 – Apresentação final e notebook do projeto integrador (equipe), com avaliação entre pares. |
|---|---|
| **Critérios de avaliação** | Clareza e organização (25%); correção técnica (30%); análise de limitações e ética (20%); qualidade do notebook (15%); trabalho em equipe e avaliação entre pares (10%). |

## 7. Observações para ajuste

Este plano foi elaborado a partir da estrutura dos planos de referência (Python, Matemática e Estatística aplicada à IA, Machine Learning Aplicado e Redes Neurais e Deep Learning). Habilidades, objetos de conhecimento, título do componente e curso devem ser conferidos com o PPC oficial do componente de 20 horas e ajustados, se necessário. A distribuição das fases e das avaliações (AV1 a AV4) também pode ser reorganizada.

---

## Parte 2 — Aula 01: IA, Machine Learning e Deep Learning

### Slides da Aula 01

#### Slide 1 — Aula 01 • 12/12/2026

- Abertura: IA, Machine Learning e Deep Learning
- Ambiente Python e primeiros programas
- Fundamentos de IA Aplicada • Projeto integrador “Pescado Inteligente”
- Profa. Priscila Gonçalves

> **Notas do professor:** Abertura (1 min). Apresentar o tema da aula e o projeto integrador.

#### Slide 2 — Roteiro da aula: 120 minutos

- **0h00** — Acolhida e contrato pedagógico — 15 min
- **0h15** — Diagnóstico inicial — 15 min
- **0h30** — Exposição: o que é IA? — 30 min
- **1h00** — Pausa ativa — 10 min
- **1h10** — Prática guiada no Colab — 35 min
- **1h45** — Fechamento e Fase 1 — 15 min
- Atividade avaliativa: quiz diagnóstico + script da calculadora de venda de pescado.

> **Notas do professor:** Mostrar a sequência dos seis momentos e os tempos. Os tempos somam 120 minutos.

#### Slide 3 — O que vamos aprender hoje

- **Habilidade técnica** — Diferenciar IA, Machine Learning e Deep Learning e escrever os primeiros programas em Python no Google Colab.
- **Objetos de conhecimento** — IA × ML × DL; classificação e regressão; Jupyter/Colab; variáveis, tipos (int, float, str, bool), operadores, print() e input().
- **Aspecto socioemocional** — Colaboração e ética no uso de dados e de ferramentas de IA, a partir do contrato pedagógico.

> **Notas do professor:** Ler a habilidade técnica e o aspecto socioemocional. Dizer que ao final todos terão escrito os primeiros programas em Python.

#### Slide 4 — PARTE 1

- Acolhida e diagnóstico
- Contrato pedagógico, combinados da turma e quiz inicial

> **Notas do professor:** Início da parte 1 (30 minutos no total).

#### Slide 5 — Contrato pedagógico: como será o componente

- **10** — encontros de 2 horas
- **20h** — de carga horária
- **4** — avaliações (AV1 a AV4)
- **1** — projeto integrador
- Ementa: Python, estatística, Machine Learning e Deep Learning aplicados ao projeto “Pescado Inteligente”, com dados do Mercado Adolpho Lisboa.

> **Notas do professor:** Apresentar a ementa: Python, estatística, ML e DL aplicados ao projeto Pescado Inteligente.

#### Slide 6 — Trilha dos 10 encontros

- **1** — Abertura e Python
- **2** — Python para dados
- **3** — Exploração de dados
- **4** — Estatística descritiva
- **5** — Probabilidade e correlação
- **6** — Regressão linear
- **7** — Classificação
- **8** — Avaliação de modelos
- **9** — Deep Learning (MLP)
- **10** — Apresentação final
- Hoje: encontro 1

> **Notas do professor:** Mostrar o caminho completo. Hoje estamos no encontro 1.

#### Slide 7 — Como seremos avaliados

- **Diagnóstica** — Aula 1 — Quiz inicial, sem nota
- **AV1** — Aula 3 — Notebook de exploração (individual)
- **AV2** — Aula 5 — Relatório estatístico (individual)
- **AV3** — Aula 8 — Comparação de modelos (equipe)
- **AV4** — Aula 10 — Apresentação final (equipe)

> **Notas do professor:** Diagnóstica não vale nota. AV1 a AV4 seguem as regras do PPC e da instituição.

#### Slide 8 — Combinados da turma (construção coletiva)

1. **Respeito** — Ouvir os colegas e pedir a palavra.
2. **Colaboração** — Dividir tarefas e ajudar quem travou.
3. **Uso responsável de dados** — Citar a fonte e não expor dados pessoais.
4. **Uso responsável de IA** — Usar para aprender e entender o que ela entrega.

- O que mais a turma quer combinar?

> **Notas do professor:** Pedir sugestões à turma e registrar no quadro. Esses combinados valem para todo o componente.

#### Slide 9 — Diagnóstico inicial: quiz

- Formulário online, no celular ou no computador
- Quatro blocos: lógica, Python básico, estatística e noções de IA
- Responda sozinho(a), sem consulta
- Serve para calibrar o ritmo e identificar quem precisa de reforço
- **15** — minutos — Não vale nota

> **Notas do professor:** Enviar o link do formulário. 15 minutos. Não vale nota.

#### Slide 10 — Exemplos de questões do quiz

- **Lógica** — Qual é o próximo número: 2, 4, 8, 16, ?
- **Python básico** — O que o código print(3 + 2 \* 2) mostra?
- **Estatística** — Qual é a média de 2, 4 e 6?
- **Noções de IA** — Um filtro de spam é um exemplo de IA? Por quê?

> **Notas do professor:** Não resolver agora. São apenas exemplos do tipo de pergunta.

#### Slide 11 — PARTE 2

- O que é IA?
- Exposição dialogada e o projeto Pescado Inteligente

> **Notas do professor:** Início da exposição (30 minutos).

#### Slide 12 — IA perto de nós

- **1** — Filtro de spam — O e-mail chega e o sistema decide se é spam ou não.
- **2** — Nível do Rio Negro — Dados de medições passadas ajudam a estimar a cota nos próximos dias.
- **3** — Espécie por foto — Um programa reconhece o peixe em uma imagem.
- Onde você já usou IA hoje?

> **Notas do professor:** Partir de exemplos próximos e perguntar à turma onde já usou IA hoje.

#### Slide 13 — IA ⊃ ML ⊃ DL

- IA
- ML
- DL
- **Inteligência Artificial** — Sistemas que fazem tarefas que parecem exigir inteligência humana. — Machine Learning — Aprende padrões a partir de dados, sem regras escritas à mão. — Deep Learning — ML com redes neurais de muitas camadas.

> **Notas do professor:** Três círculos encaixados: o Deep Learning está dentro do Machine Learning, que está dentro da IA.

#### Slide 14 — Machine Learning aprende com exemplos

- **Programação clássica** — Dados + Regras
- Programa
- Respostas
- →
- **→** — Machine Learning
- Dados + Respostas
- Algoritmo de ML
- Regras (modelo)
- →
- →
- Exemplo: medimos e pesamos muitos peixes; o modelo aprende a relação entre comprimento e peso.

> **Notas do professor:** Contrastar programação clássica e ML. O exemplo do pescado volta no projeto.

#### Slide 15 — Deep Learning: redes neurais em camadas

- Entrada
- Camadas escondidas
- Saída
- Cada neurônio recebe números, multiplica por pesos e passa adiante
- Muitas camadas: por isso “profundo”
- Aprende ajustando os pesos com exemplos
- Vamos construir uma na aula 9

> **Notas do professor:** Apresentar a ideia sem matemática. A rede será construída na aula 9.

#### Slide 16 — Dois tipos de problema: classificação e regressão

- **Classificação** — Prevê uma categoria
- Qual é a espécie do peixe?
- O lote está próprio para venda? Sim ou não
- **Regressão** — Prevê um número
- Qual é o peso (kg) do peixe?
- Qual é o preço por kg?
- A resposta é uma categoria ou um número?

> **Notas do professor:** Pergunta-chave: a resposta é uma categoria ou um número?

#### Slide 17 — Atividade em equipe: classificando problemas

- Cada equipe recebe os cartões com situações-problema
- Decidam: classificação ou regressão?
- Qual seria a resposta que o modelo devolve?
- Defendam duas respostas para a turma

1. Recomendar um vídeo
2. Prever a cota do Rio Negro amanhã (em metros)
3. Identificar boto ou tucuxi em uma foto
4. Estimar o preço do tambaqui

> **Notas do professor:** Distribuir os cartões impressos. Cada equipe defende duas respostas para a turma.

#### Slide 18 — Ciclo de um projeto de dados

- **1** — Definir o problema
- **2** — Coletar dados
- **3** — Explorar e limpar
- **4** — Modelar
- **5** — Avaliar
- **6** — Comunicar
- **Hoje: passo 1, definir o problema** — Cada passo vira uma ou mais aulas do componente.

> **Notas do professor:** Hoje estamos no passo 1. O ciclo organiza todas as aulas.

#### Slide 19 — Projeto integrador: Pescado Inteligente

- **Usar dados do Mercado Adolpho Lisboa (conjunto simulado) para prever peso e preço e classificar espécies.** — Equipes de 3 a 4 estudantes, em 5 fases ao longo dos 10 encontros.

1. Prever o peso (kg) a partir do comprimento
2. Prever o preço por kg
3. Classificar a espécie pelas medidas

> **Notas do professor:** Apresentar o projeto: dados do Mercado Adolpho Lisboa em conjunto simulado.

#### Slide 20 — Os dados: Mercado Adolpho Lisboa

| Coluna | Tipo | Exemplo |
|---|---|---|
| especie | str | tambaqui |
| comprimento_cm | float | 58.5 |
| altura_cm | float | 17.2 |
| peso_kg | float | 3.4 |
| preco_kg | float | 28.00 |
| municipio | str | Manacapuru |

- **Conjunto simulado** — Valores plausíveis gerados pelo professor, não são medições reais. Municípios de origem: Manacapuru, Parintins, Tefé e Itacoatiara.

> **Notas do professor:** Deixar claro que o conjunto é simulado, com valores plausíveis, e não medições reais.

#### Slide 21 — As 5 fases do projeto

- **1** — Fase 1 — Definição do problema — Aula 1
- **2** — Fase 2 — Dados e exploração — Aulas 2 e 3
- **3** — Fase 3 — Estatística — Aulas 4 e 5
- **4** — Fase 4 — Modelagem e avaliação — Aulas 6 a 8
- **5** — Fase 5 — Deep Learning e comunicação — Aulas 9 e 10
- Hoje: Fase 1

> **Notas do professor:** Hoje começamos a Fase 1.

#### Slide 22 — Pausa ativa

- 10 minutos: alongamento e hidratação
- 10

> **Notas do professor:** Pausa de 10 minutos (1h00 a 1h10).

#### Slide 23 — Nosso ambiente: Jupyter e Google Colab

1. Acesse colab.research.google.com e entre com a conta Google
2. Clique em “Novo notebook”
3. Escreva o código em uma célula
4. Execute com Shift + Enter (ou no botão ▶)

```python
# célula de código
print("Olá, Amazônia!")

# saída:
Olá, Amazônia!
```

- Células de texto servem para anotações.

> **Notas do professor:** Cada estudante abre um notebook novo. Ajudar quem não tem conta Google.

#### Slide 24 — Variáveis e tipos de dados

- int
- **números inteiros** — `quantidade = 3`
- float
- **números decimais (com ponto)** — `peso_kg = 2.5`
- str
- **texto entre aspas** — `especie = "tambaqui"`
- bool
- **verdadeiro ou falso** — `disponivel = True`
- Dica: type(variavel) mostra o tipo.

> **Notas do professor:** Escrever cada exemplo no Colab junto com a turma. Mostrar type() para conferir o tipo.

#### Slide 25 — Operadores aritméticos

- **`+`** — soma
- **`-`** — subtração
- **`*`** — multiplicação
- **`/`** — divisão
- **`**`** — potência
- **`//`** — divisão inteira
- **`%`** — resto
- **`( )`** — muda a ordem
- `valor = peso_kg * preco_kg`

> **Notas do professor:** Lembrar a ordem das operações e o uso de parênteses.

#### Slide 26 — Entrada e saída: print() e input()

```python
nome = input("Seu nome: ")
print("Olá,", nome)

peso = float(input("Peso (kg): "))
print(f"Peso: {peso} kg")
```

- print() mostra na tela
- input() lê o que foi digitado
- input() devolve texto (str): use float() ou int()
- f-string coloca variáveis dentro do texto

> **Notas do professor:** input() sempre devolve texto. Converter com float() ou int() antes de calcular.

#### Slide 27 — Prática guiada: calculadora de venda

```python
especie = input("Espécie: ")
peso_kg = float(input("Peso (kg): "))
preco_kg = float(input("Preço por kg: "))
valor = peso_kg * preco_kg
print(f"{especie}: R$ {valor:.2f}")
```

- Ao executar

```python
Espécie: tambaqui
Peso (kg): 2.5
Preço por kg: 28
tambaqui: R$ 70.00
```

- {valor:.2f} mostra o valor com duas casas decimais.

> **Notas do professor:** Os estudantes digitam o código em seguida a você. Circular pelo laboratório. Tempo total da prática: 35 minutos.

#### Slide 28 — Desafio: total de uma compra com três espécies

| Espécie | Peso (kg) | Preço/kg (R$) |
|---|---|---|
| tambaqui | 2.5 | 28.00 |
| tucunaré | 1.8 | 32.00 |
| pirarucu | 3.0 | 45.00 |

- Preços fictícios.
- Crie as variáveis de cada espécie
- Calcule o valor de cada item
- Some os três valores
- Mostre o total com print()
- Extra: leia os dados com input()

> **Notas do professor:** Resultado esperado: 70,00 + 57,60 + 135,00 = R$ 262,60. Preços fictícios.

#### Slide 29 — Fase 1: formando as equipes e o problema

1. **Equipes** — Formem grupos de 3 a 4 estudantes
2. **Pergunta** — Que pergunta o Pescado Inteligente vai responder?
3. **Rascunho** — Escrevam o problema em duas frases

- Ideias de pergunta
- Qual o peso esperado de um tambaqui de 60 cm?
- Qual espécie é esta, pelas medidas?
- Quanto custa o kg de cada espécie?

> **Notas do professor:** Formar equipes de 3 a 4. Cada equipe escreve um primeiro rascunho da pergunta do projeto.

#### Slide 30 — Fechamento e atividade avaliativa

- **Atividade avaliativa** — Diagnóstica e formativa: quiz diagnóstico + script da calculadora de venda de pescado.
- Participação
- Script executa sem erro
- Uso correto de variáveis, tipos e operadores
- Clareza do rascunho do problema
- **Bilhete de saída** — O que ainda não ficou claro?
- **Próxima aula** — Python para dados: listas, dicionários, laços, funções e pandas.

> **Notas do professor:** Aplicar o bilhete de saída e entregar o script. Próxima aula: Python para dados.

### Guia de estudo da Aula 01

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

#### MÓDULO 01 — Contrato Pedagógico, Trilha da Disciplina e Avaliações

*Organização estrutural do componente Fundamentos de IA Aplicada e combinados de convivência.*

O componente curricular Fundamentos de IA Aplicada foi estruturado de forma prática e incremental. Ao longo de 10 encontros presenciais de 2 horas cada (totalizando 20 horas), todos os conceitos teóricos e ferramentas de programação convergem para o desenvolvimento do Projeto Integrador “Pescado Inteligente”, ambientado na realidade comercial do tradicional Mercado Adolpho Lisboa, em Manaus (AM).

##### 1.1 Roteiro Cronológico da Aula 01 (120 minutos)

| **Horário** | **Etapa da Aula** | **Duração** | **Descrição das Atividades** |
|---|---|---|---|
| **0h00 – 0h15** | Acolhida e contrato pedagógico | 15 min | Apresentação da ementa, sistema de avaliação, trilha dos 10 encontros e combinados da turma. |
| **0h15 – 0h30** | Diagnóstico inicial (Quiz) | 15 min | Aplicação individual de formulário diagnóstico (lógica, Python, estatística e IA), sem atribuição de nota. |
| **0h30 – 1h00** | Exposição dialogada: O que é IA? | 30 min | Diferenciação entre IA, ML e DL; problemas de classificação vs. regressão; atividade em equipe com cartões. |
| **1h00 – 1h10** | Pausa ativa | 10 min | Intervalo breve para alongamento, hidratação e reorganização para a etapa prática. |
| **1h10 – 1h45** | Prática guiada no Google Colab | 35 min | Introdução ao ambiente Colab, tipos de dados, operadores, calculadora de venda e desafio de 3 espécies. |
| **1h45 – 2h00** | Fechamento e Fase 1 do Projeto | 15 min | Formação das equipes (3 a 4 alunos), rascunho do problema do projeto integrador e bilhete de saída. |

##### 1.2 Trilha dos 10 Encontros e Sistema de Avaliação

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

##### 1.3 Os Quatro Pilares dos Combinados da Turma

- **1. Respeito:** Ouvir atentamente os colegas e a professora, respeitando os turnos de fala e as dúvidas de cada participante.
- **2. Colaboração:** Dividir tarefas de forma equilibrada nas atividades em grupo e auxiliar colegas que enfrentarem dificuldades técnicas no código.
- **3. Uso responsável de dados:** Sempre citar a fonte das bases utilizadas e jamais expor dados pessoais sensíveis ou privados sem autorização.
- **4. Uso responsável de IA:** Utilizar ferramentas de Inteligência Artificial como apoio ao aprendizado, buscando sempre compreender a lógica do código ou resposta gerada, sem apenas copiar.

#### MÓDULO 02 — Resolução Detalhada do Quiz Diagnóstico Inicial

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

#### MÓDULO 03 — O que é Inteligência Artificial? (IA × ML × DL)

*Conceitos fundamentais, paradigmas de programação e distinção entre Classificação e Regressão.*

##### 3.1 IA no Nosso Cotidiano Amazônico e Global

A Inteligência Artificial já está presente em diversas aplicações práticas que impactam nosso dia a dia, desde serviços digitais até o monitoramento ambiental e comercial na Amazônia:

- **Filtro de e-mail (Spam):** Analisa características de mensagens recebidas e decide automaticamente se são seguras ou indesejadas.
- **Previsão do nível do Rio Negro:** Séries históricas de medições fluviométricas do Rio Negro permitem que modelos preditivos estimem a cota (nível das águas) nos dias seguintes, apoiando a navegação e a defesa civil.
- **Reconhecimento de espécies por imagem:** Sistemas de visão computacional processam fotografias de pescados e identificam automaticamente a espécie (como tambaqui, pirarucu ou tucunaré).

##### 3.2 A Hierarquia Conceitual: IA ⊃ ML ⊃ DL

Na Ciência da Computação, Inteligência Artificial, Machine Learning e Deep Learning não são sinônimos, mas sim conjuntos concêntricos em que cada termo representa uma especialização dentro do anterior:

| **Camada / Conceito** | **Definição Técnica** | **Como Funciona na Prática** |
|---|---|---|
| **Inteligência Artificial (IA)** | Campo mais amplo da computação dedicado a criar sistemas capazes de realizar tarefas que normalmente exigiriam inteligência humana. | Engloba desde sistemas baseados em regras lógicas fixas até algoritmos avançados de aprendizado, raciocínio, percepção visual e linguagem. |
| **Machine Learning (ML)<br>(Aprendizado de Máquina)** | Subárea da IA em que algoritmos aprendem padrões estatísticos diretamente a partir de dados, sem regras escritas manualmente para cada cenário. | Recebe dados históricos (ex.: comprimento e peso de centenas de peixes) e ajusta matematicamente um modelo capaz de fazer previsões para novos casos. |
| **Deep Learning (DL)<br>(Aprendizado Profundo)** | Subárea do Machine Learning inspirada no cérebro humano que utiliza Redes Neurais Artificiais com muitas camadas ocultas ('profundas'). | Cada neurônio recebe valores numéricos, multiplica-os por pesos sinápticos ajustáveis e transmite o sinal adiante. Ideal para imagens, áudio e texto. |

##### 3.3 Programação Clássica vs. Machine Learning

A grande revolução trazida pelo Machine Learning está na inversão do paradigma tradicional de desenvolvimento de software:

- **Programação Clássica:** O programador precisa conhecer e escrever manualmente todas as regras de negócio no código. Fluxo: Dados + Regras → Programa → Respostas.
- **Machine Learning:** Fornecemos ao computador exemplos históricos contendo os dados de entrada e as respostas corretas já conhecidas. O algoritmo descobre sozinho as regras matemáticas (o modelo). Fluxo: Dados + Respostas → Algoritmo de ML → Regras (Modelo).

##### 3.4 Tipos de Problemas Supervisionados: Classificação vs. Regressão

Quando treinamos um modelo de Machine Learning com exemplos rotulados (aprendizado supervisionado), a primeira pergunta que devemos responder é: o que queremos prever? A resposta define a natureza do problema:

| **Critério** | **Classificação** | **Regressão** |
|---|---|---|
| **O que o modelo prevê?** | Uma categoria, classe ou rótulo discreto. | Um valor numérico contínuo (uma quantidade ou medida). |
| **Natureza da resposta** | Qualitativa / Categórica (ex.: 'Sim' ou 'Não'; 'Tambaqui', 'Tucunaré' ou 'Pirarucu'). | Quantitativa / Numérica (ex.: 3.45 kg; R$ 28.50; 27.80 metros). |
| **Exemplos no Projeto Pescado Inteligente** | • Identificar qual é a espécie do peixe pelas medidas.<br>• Verificar se um lote está próprio para venda (Sim/Não). | • Prever o peso (em kg) de um peixe a partir do seu comprimento.<br>• Estimar o preço por kg de um pescado. |
| **Quando vamos estudar?** | Encontro 07 (Algoritmos de Classificação). | Encontro 06 (Regressão Linear). |

#### MÓDULO 04 — Resolução Detalhada da Atividade em Equipe: Classificando Problemas

*Análise completa dos quatro cartões de situações-problema com justificativas técnicas para defesa.*

Na atividade prática em equipe (Slide 17), cada grupo recebeu quatro cartões descrevendo situações reais de aplicação de IA/ML e precisou decidir: (1) se o problema é de Classificação ou Regressão, (2) qual é a resposta devolvida pelo modelo e (3) como defender essa escolha diante da turma. Confira a resolução completa de todos os cartões:

| **Cartão / Situação-Problema** | **Tipo de Problema** | **Resposta Devolvida pelo Modelo** | **Justificativa Técnica e Defesa para a Turma** |
|---|---|---|---|
| **1. Recomendar um vídeo** | Classificação<br>(Binária / Multiclasse) | Uma categoria de decisão (ex.: 'Recomendar' vs. 'Não Recomendar', ou a categoria de interesse do usuário, como 'Esportes', 'Música', 'Tecnologia') acompanhada da probabilidade de clique. | Na estrutura clássica de aprendizado supervisionado, o sistema classifica cada vídeo candidato em uma categoria de relevância para o perfil do usuário (vai assistir / não vai assistir). Nota complementar: caso o sistema fosse modelado para prever o número exato de minutos assistidos, seria regressão; mas para decidir quais vídeos exibir na tela, trata-se de Classificação. |
| **2. Prever a cota do Rio Negro amanhã (em metros)** | Regressão | Um número real contínuo representando o nível do rio em metros (por exemplo: 27,48 m). | A cota fluviométrica do rio é uma grandeza física medida em escala numérica contínua (metros e centímetros). Como o resultado pode assumir infinitos valores decimais dentro de um intervalo, o problema é tipicamente de Regressão. |
| **3. Identificar boto ou tucuxi em uma foto** | Classificação<br>(Visão Computacional) | Um rótulo categórico discreto: 'Boto' (boto-cor-de-rosa) ou 'Tucuxi'. | O modelo analisa os pixels da imagem e escolhe uma entre duas classes mutuamente exclusivas previamente definidas. Não há um 'meio-termo numérico' como saída final, mas sim uma categoria (espécie), caracterizando Classificação. |
| **4. Estimar o preço do tambaqui** | Regressão | Um valor monetário numérico contínuo (por exemplo: R$ 28,50 por kg ou R$ 96,90 pela peça inteira). | Valores monetários (preços) são grandezas quantitativas contínuas. O modelo utiliza características como peso, época do ano e município de origem para calcular uma estimativa numérica de preço, o que define um problema de Regressão. |

#### MÓDULO 05 — Projeto Integrador “Pescado Inteligente” e Entrega da Fase 1

*Ciclo de um projeto de dados, estrutura da base do Mercado Adolpho Lisboa e modelos de definição do problema.*

##### 5.1 O Ciclo de 6 Etapas de um Projeto de Dados

Todo projeto profissional de Ciência de Dados e Inteligência Artificial segue um fluxo estruturado de seis etapas: (1) Definir o problema, (2) Coletar dados, (3) Explorar e limpar, (4) Modelar, (5) Avaliar e (6) Comunicar. Na Aula 01, executamos exatamente o Passo 1 (Fase 1 do projeto integrador).

##### 5.2 Conhecendo a Base de Dados: Mercado Adolpho Lisboa

Ao longo do curso, as equipes trabalharão com um conjunto de dados simulado (valores plausíveis gerados pedagogicamente pela docente) que representa a comercialização de pescados no Mercado Adolpho Lisboa, oriundos de quatro municípios amazonenses: Manacapuru, Parintins, Tefé e Itacoatiara.

| **Nome da Coluna** | **Tipo em Python** | **Exemplo de Valor** | **Descrição e Papel no Projeto** |
|---|---|---|---|
| **especie** | str (texto) | "tambaqui" | Nome popular do pescado comercializado. Pode ser alvo (y) em problemas de classificação. |
| **comprimento_cm** | float (decimal) | 58.5 | Comprimento total do peixe em centímetros. Variável preditora (X) fundamental. |
| **altura_cm** | float (decimal) | 17.2 | Altura máxima do corpo do peixe em centímetros. Ajuda a diferenciar espécies mais arredondadas (como tambaqui) de mais alongadas. |
| **peso_kg** | float (decimal) | 3.4 | Massa do peixe em quilogramas. Pode ser alvo (y) em regressão ou entrada (X) para preço. |
| **preco_kg** | float (decimal) | 28.00 | Valor de venda por quilograma em reais (R$). Alvo (y) para modelos de precificação. |
| **municipio** | str (texto) | "Manacapuru" | Município de origem do lote (Manacapuru, Parintins, Tefé ou Itacoatiara). |

##### 5.3 Como Desenvolver a Atividade da Fase 1 (Rascunho do Problema)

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

#### MÓDULO 06 — Ambiente Google Colab e Fundamentos de Python

*Guia prático de operação do notebook na nuvem, variáveis, tipos de dados, operadores e I/O.*

##### 6.1 Primeiros Passos no Google Colaboratory (Colab)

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

##### 6.2 Variáveis e Tipos de Dados Primitivos

Uma variável é um espaço reservado na memória do computador identificado por um nome, utilizado para armazenar um valor que pode ser consultado ou modificado durante a execução do programa. Em Python, o sinal de igual (=) significa atribuição (recebe). Para descobrir o tipo de qualquer variável, usamos a função nativa type(variavel).

| **Tipo** | **Nome Completo** | **Descrição e Regra de Escrita** | **Exemplo Prático** |
|---|---|---|---|
| **int** | Inteiro (Integer) | Números inteiros positivos, negativos ou zero, sem casas decimais. | quantidade = 3<br>type(quantidade)  # &lt;class 'int'&gt; |
| **float** | Ponto Flutuante (Real) | Números decimais. Atenção: em Python usa-se PONTO (.) e nunca vírgula. | peso_kg = 2.5<br>type(peso_kg)     # &lt;class 'float'&gt; |
| **str** | String (Texto) | Sequência de caracteres delimitada obrigatoriamente por aspas simples ('') ou duplas (""). | especie = "tambaqui"<br>type(especie)     # &lt;class 'str'&gt; |
| **bool** | Booleano (Lógico) | Representa apenas dois estados lógicos possíveis: True (Verdadeiro) ou False (Falso), sempre com inicial maiúscula. | disponivel = True<br>type(disponivel)  # &lt;class 'bool'&gt; |

##### 6.3 Operadores Aritméticos e Ordem de Precedência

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

##### 6.4 Entrada e Saída de Dados: input(), print(), Casting e f-strings

- **Função print():** Exibe mensagens e valores de variáveis na tela do usuário. Pode receber múltiplos argumentos separados por vírgula ou uma string formatada.
- **Função input():** Exibe uma mensagem na tela, aguarda o usuário digitar algo e pressionar Enter, e devolve o conteúdo digitado. REGRA DE OURO: a função input() SEMPRE devolve um dado do tipo texto (str), mesmo que o usuário digite apenas números!
- **Conversão de Tipos (Type Casting):** Como não é possível multiplicar dois textos (ex.: "2.5" \* "28" gera erro TypeError), precisamos converter explicitamente o retorno do input() usando float(...) para números decimais ou int(...) para números inteiros.
- **Formatação Moderna com f-strings:** Colocando a letra f antes das aspas de um texto (f"..."), podemos inserir variáveis diretamente dentro de chaves {variavel}. Para formatar valores financeiros com exatamente duas casas decimais, utilizamos o especificador :.2f (ex.: {valor:.2f}).

#### MÓDULO 07 — Prática Guiada e Resolução Completa do Desafio de Programação

*Análise linha a linha da Calculadora de Venda e resolução passo a passo do Desafio das Três Espécies.*

##### 7.1 Prática Guiada: Calculadora de Venda de Pescado (Análise Linha a Linha)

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

##### 7.2 Desafio da Aula 01: Total de uma Compra com Três Espécies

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

#### MÓDULO 08 — Checklist da Atividade Avaliativa e Guia de Revisão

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

---

## Parte 3 — Aula 02: Python para dados

### Slides da Aula 02

#### Slide 1 — Aula 02

- Python para dados: listas, dicionários, laços, funções e pandas
- Fase 2 – Coleta e organização dos dados
- Fundamentos de IA Aplicada • Projeto integrador “Pescado Inteligente”
- Profa. Priscila Gonçalves

> **Notas do professor:** Abertura (1 min). Apresentar o tema: organizar dados em Python e carregar o CSV do projeto.

#### Slide 2 — Roteiro da aula: 120 minutos

- **0h00** — Retomada — 10 min
- **0h10** — Estruturas básicas em Python — 30 min
- **0h40** — Pausa ativa — 10 min
- **0h50** — Prática guiada: pandas — 30 min
- **1h20** — Projeto – Fase 2 — 25 min
- **1h45** — Mini-desafio individual — 15 min
- Atividade avaliativa: mini-desafio individual com pandas e dicionário de dados da equipe.

> **Notas do professor:** Seis momentos que somam 120 minutos.

#### Slide 3 — O que vamos aprender hoje

- **Habilidade técnica** — Organizar e percorrer dados com listas, dicionários, laços e funções e carregar um CSV em um DataFrame do pandas.
- **Objetos de conhecimento** — Listas e dicionários; for e if; funções (def); pandas: read_csv, head, info, describe, filtros e groupby simples.
- **Aspecto socioemocional** — Autonomia e persistência na resolução de erros de código.

> **Notas do professor:** Ler a habilidade técnica e o aspecto socioemocional: autonomia e persistência diante dos erros.

#### Slide 4 — PARTE 1

- Retomada
- Devolutiva do quiz, revisão da calculadora e dúvidas

> **Notas do professor:** Parte 1 (10 minutos).

#### Slide 5 — Retomada da Aula 1

1. **Quiz diagnóstico** — Devolutiva coletiva: onde a turma acertou e onde precisa de reforço.
2. **Calculadora de venda** — Variáveis, tipos, operadores, input() e print().
3. **Dúvidas** — Variáveis e tipos de dados.

> **Notas do professor:** Devolver o quiz diagnóstico, comentar os pontos mais difíceis e perguntar quem concluiu a calculadora de venda.

#### Slide 6 — Erros comuns da Aula 1 e como corrigir

- **Texto em vez de número** — Erro — `peso = input("Peso: ")` — Correção — `peso = float(input("Peso: "))`
- **Texto sem aspas** — Erro — `especie = tambaqui` — Correção — `especie = "tambaqui"`
- **Falta de vírgula** — Erro — `print("Total:" valor)` — Correção — `print("Total:", valor)`

> **Notas do professor:** Reforçar que ler a mensagem de erro é o primeiro passo. Isso conecta com autonomia e persistência.

#### Slide 7 — Onde estamos: Fase 2 do projeto

- **1** — Fase 1 — Definição do problema — Aula 1
- **2** — Fase 2 — Coleta e organização dos dados — Aulas 2 e 3
- **3** — Fase 3 — Estatística — Aulas 4 e 5
- **4** — Fase 4 — Modelagem e avaliação — Aulas 6 a 8
- **5** — Fase 5 — Deep Learning e comunicação — Aulas 9 e 10
- Hoje: Fase 2 – Coleta e organização dos dados

> **Notas do professor:** Hoje começamos a Fase 2: coletar e organizar os dados.

#### Slide 8 — PARTE 2

- Estruturas básicas em Python
- Listas, dicionários, if, for e funções (30 minutos)

> **Notas do professor:** Exposição e prática: demonstrar e pedir que os estudantes reproduzam cada exemplo no Colab.

#### Slide 9 — Por que organizar os dados?

- Variáveis soltas

```python
peso1 = 2.5
peso2 = 1.8
peso3 = 3.4
peso4 = 4.2
# e se forem 500 peixes?
```

- →
- Uma lista

```python
pesos = [2.5, 1.8, 3.4, 4.2]

# um nome, vários valores
```

- Estruturas de dados guardam muitos valores juntos e permitem percorrê-los.

> **Notas do professor:** Mostrar que variáveis soltas não escalam para centenas de peixes.

#### Slide 10 — Listas: vários valores em ordem

```python
pesos = [2.5, 1.8, 3.4, 4.2]
print(pesos[0])    # 2.5
print(pesos[-1])   # 4.2
pesos.append(3.6)
print(len(pesos))  # 5
```

- Entre colchetes, separados por vírgula
- A posição começa em 0
- -1 é o último item
- append() adiciona no fim

> **Notas do professor:** Lembrar que a contagem começa em zero e que -1 pega o último.

#### Slide 11 — Operações úteis com listas

| Operação | Resultado |
|---|---|
| pesos[0] | 2.5 (primeiro) |
| pesos[-1] | 4.2 (último) |
| len(pesos) | 4 (quantidade) |
| sum(pesos) | 11.9 (soma) |
| max(pesos) | 4.2 (maior valor) |
| pesos.append(3.6) | adiciona no fim |

- **Teste no Colab** — Troque os valores e veja os resultados mudarem.

> **Notas do professor:** Usar pesos = [2.5, 1.8, 3.4, 4.2] como base para os resultados.

#### Slide 12 — Dicionários: chave e valor

```python
precos = {"tambaqui": 28.0,
          "tucunaré": 32.0,
          "pirarucu": 45.0}
print(precos["tambaqui"])  # 28.0
precos["matrinxã"] = 24.0
print(len(precos))         # 4
```

- Entre chaves { }
- Cada item: chave : valor
- Consulta pela chave, não pela posição
- Adicionar: dicionario[chave] = valor

> **Notas do professor:** Espécie é a chave e o preço médio é o valor.

#### Slide 13 — Lista de dicionários: o caminho até a tabela

```python
peixes = [
  {"especie": "tambaqui", "peso_kg": 3.4},
  {"especie": "tucunaré", "peso_kg": 1.8},
]
print(peixes[0]["peso_kg"])  # 3.4
```

- **Cada dicionário é uma linha. Cada chave é uma coluna.** — Isso é um DataFrame, que veremos já já.
- Um peixe = um dicionário. Muitos peixes = uma lista de dicionários.

> **Notas do professor:** Cada peixe é um dicionário. A lista junta todos. O pandas faz isso por nós, em formato de tabela.

#### Slide 14 — Decisão com if / else

```python
peso_kg = 3.4
if peso_kg > 3:
    tamanho = "grande"
else:
    tamanho = "pequeno"
print(tamanho)   # grande
```

- if testa uma condição
- Dois pontos ( : ) no fim da linha
- Recuo de 4 espaços marca o bloco
- else vale quando a condição é falsa

> **Notas do professor:** Classificar o peixe como grande ou pequeno usando o limite de 3 kg. Chamar atenção para os dois pontos e o recuo.

#### Slide 15 — Laço for: percorrer e somar

```python
pesos = [2.5, 1.8, 3.4, 4.2]
total = 0
for p in pesos:
    total = total + p
print(round(total, 1))   # 11.9
```

- for repete o bloco para cada item
- p assume um peso por vez
- total acumula a soma
- round(x, 1) arredonda para 1 casa

> **Notas do professor:** Mostrar o resultado arredondado. A soma de decimais pode ter pequenos erros de precisão.

#### Slide 16 — for com if: contando peixes grandes

```python
grandes = 0
for p in pesos:
    if p > 3:
        grandes += 1
print(grandes)   # 2
```

- **Como funciona** — O laço visita cada peso. O if decide se conta. grandes += 1 soma 1 ao contador.
- Desafio: e se o limite for 4 kg? Quanto dá?

> **Notas do professor:** Resultado: 2 peixes grandes (3.4 e 4.2).

#### Slide 17 — Funções: reaproveitar código com def

```python
def calcula_total(pesos, preco_kg):
    total = 0
    for p in pesos:
        total += p * preco_kg
    return total

valor = calcula_total(pesos, 28.0)
print(f"R$ {valor:.2f}")  # R$ 333.20
```

- def cria a função
- Parâmetros: o que ela recebe
- return: o que ela devolve
- Chamar a função usa o nome com ( )

> **Notas do professor:** calcula_total recebe os pesos e o preço por kg e devolve o valor total. Resultado: R$ 333,20.

#### Slide 18 — Sua vez: reproduzam e variem

1. Crie uma lista com 5 pesos e mostre o maior
2. Crie um dicionário com 3 espécies e consulte um preço
3. Escreva uma função que recebe um peso e devolve “grande” ou “pequeno”
4. **Use um for para somar os preços do dicionário** — Deu erro? Leia a mensagem, ache a linha e tente de novo.

> **Notas do professor:** Circular pelo laboratório. Estimular que os estudantes pesquisem a mensagem de erro antes de pedir ajuda.

#### Slide 19 — Pausa ativa

- 10 minutos: alongamento e hidratação
- 10

> **Notas do professor:** Pausa de 10 minutos (0h40 a 0h50).

#### Slide 20 — pandas e DataFrame

- **1** — pandas — Biblioteca do Python para trabalhar com dados em tabelas.
- **2** — DataFrame — Tabela com linhas (peixes) e colunas (variáveis).
- **3** — CSV — Arquivo de texto com valores separados por vírgula.
- Hoje: pescado_amazonas.csv (conjunto simulado, gerado pelo professor)

> **Notas do professor:** Analogia: DataFrame é como uma planilha dentro do Python.

#### Slide 21 — Carregando o CSV com read_csv

```python
import pandas as pd

df = pd.read_csv("pescado_amazonas.csv")
print(df.shape)
```

- Suba o arquivo no painel Arquivos do Colab
- import pandas as pd
- read_csv devolve um DataFrame
- df.shape mostra (linhas, colunas)
- Erro de arquivo não encontrado? Confira o nome e o local do upload.

> **Notas do professor:** Enviar o arquivo pelo painel Arquivos do Colab antes de rodar. Conferir o caminho.

#### Slide 22 — Primeiro olhar nos dados

- **`df.head()`** — Mostra as primeiras linhas da tabela.
- **`df.info()`** — Lista colunas, tipos e valores não nulos.
- **`df.describe()`** — Resumo estatístico das colunas numéricas.
- Escreva em uma frase: o que esses comandos mostraram sobre o conjunto?

> **Notas do professor:** Pedir que cada estudante rode os três comandos e descreva em uma frase o que viu.

#### Slide 23 — Selecionando colunas e linhas

```python
df["especie"]
df[["especie", "peso_kg"]]
df.loc[0]
df.iloc[0:5]
```

| Comando | O que devolve |
|---|---|
| df["especie"] | uma coluna |
| df[[...]] | várias colunas |
| df.loc[0] | a linha de rótulo 0 |
| df.iloc[0:5] | as 5 primeiras linhas |

> **Notas do professor:** Mostrar a diferença entre uma coluna (Series) e várias colunas (DataFrame).

#### Slide 24 — Filtrando linhas por condição

```python
tamb = df[df["especie"] == "tambaqui"]
tamb3 = tamb[tamb["peso_kg"] > 3]
print(tamb3.head())
```

- O filtro devolve só as linhas verdadeiras
- == compara; = guarda um valor
- Dois passos: espécie e depois peso
- Pergunta: quais tambaquis pesam mais de 3 kg?

> **Notas do professor:** Ler cada filtro como uma pergunta: quais linhas atendem à condição?

#### Slide 25 — Agrupando com groupby

```python
df.groupby("municipio")["preco_kg"].mean()

df.groupby("especie")["peso_kg"].max()
```

1. Agrupar: groupby("municipio")
2. Escolher a coluna: ["preco_kg"]
3. Resumir: mean(), max(), count()

- **Pergunta** — Qual é o preço médio por kg em cada município?

> **Notas do professor:** groupby separa por grupo e calcula um resumo de cada um.

#### Slide 26 — Três perguntas para responder com o pandas

1. **Quantos registros e colunas tem o conjunto?** — Pista: df.shape
2. **Quais tambaquis pesam mais de 3 kg?** — Pista: filtro com duas condições
3. **Qual é o preço médio por kg em cada município?** — Pista: groupby + mean()

> **Notas do professor:** Prática guiada de 30 minutos: os estudantes respondem às três perguntas no notebook.

#### Slide 27 — Projeto – Fase 2: dicionário de dados

| Coluna | Tipo | Unidade | Significado |
|---|---|---|---|
| especie | str | — | nome da espécie do peixe |
| peso_kg | float | kg | massa do peixe |
| comprimento_cm | (equipe) | (equipe) | (equipe) |
| altura_cm | (equipe) | (equipe) | (equipe) |
| preco_kg | (equipe) | (equipe) | (equipe) |
| municipio | (equipe) | (equipe) | (equipe) |

- Exemplo preenchido nas duas primeiras linhas. A equipe completa o restante.

> **Notas do professor:** Cada equipe completa a tabela com nome, tipo, unidade e significado de cada coluna. 25 minutos para o dicionário e a variável de interesse.

#### Slide 28 — Qual variável vamos prever?

- **`peso_kg`** — Peso do peixe — Depende da espécie e do comprimento.
- **`preco_kg`** — Preço por kg — Depende da espécie, do município e do peso.
- Escolham uma e registrem por quê.

> **Notas do professor:** A equipe decide e registra a justificativa no diário do projeto.

#### Slide 29 — Mini-desafio individual

- Em um notebook, carregue o CSV com read_csv
- Responda a 3 perguntas usando filtro e groupby
- Escreva uma frase de resposta para cada uma
- Envie pelo Classroom ou pela pasta compartilhada
- **15** — minutos — Individual

> **Notas do professor:** 15 minutos. Envio pelo Classroom ou pasta compartilhada.

#### Slide 30 — Fechamento e atividade avaliativa

- **Atividade avaliativa** — Formativa: mini-desafio individual com pandas e dicionário de dados da equipe.
- Leitura correta do CSV
- Filtros e agrupamentos corretos
- Dicionário de dados completo e coerente com as colunas
- **Persistência** — Erro faz parte. Leia a mensagem, ache a linha e tente de novo.
- **Próxima aula** — Exploração e visualização de dados: qualidade, faltantes e gráficos (AV1).

> **Notas do professor:** Reforçar autonomia e persistência. Próxima aula: exploração e visualização, com a AV1.

### Guia de estudo da Aula 02

> *Fase 2 – Coleta e Organização dos Dados  •  Projeto Integrador “Pescado Inteligente”*
>
> **Componente Curricular:** Fundamentos de IA Aplicada   \|   **Docente:** Profa. Priscila Gonçalves
>
> **Data da Aula:** 19/12/2026
>
> **Entrega Avaliativa:** Mini-desafio individual com pandas + Dicionário de Dados da equipe (Fase 2)

> **OBJETIVOS DE APRENDIZAGEM DA AULA 02**
>
> **Habilidade Técnica:** Organizar e percorrer coleções de dados utilizando listas, dicionários, estruturas condicionais, laços de repetição e funções em Python, além de carregar e consultar arquivos CSV em um DataFrame da biblioteca pandas.
>
> **Objetos de Conhecimento:** Listas e dicionários; estruturas if/else e laço for; criação de funções com def; manipulação de tabelas com pandas (read_csv, head, info, describe, filtros condicionais e agrupamentos simples com groupby).
>
> **Aspecto Socioemocional:** Desenvolver autonomia e persistência na leitura, interpretação e correção de mensagens de erro durante a programação.

#### MÓDULO 01 — Roteiro da Aula 02, Retomada e Diagnóstico de Erros

*Revisão dos fundamentos da Aula 01, correção dos principais erros de sintaxe e posicionamento na Fase 2.*

##### 1.1 Roteiro Cronológico da Aula 02 (120 minutos)

| **Horário** | **Etapa da Aula** | **Duração** | **Descrição das Atividades** |
|---|---|---|---|
| **0h00 – 0h10** | Retomada da Aula 01 | 10 min | Devolutiva coletiva do quiz diagnóstico, revisão da calculadora de venda e esclarecimento de dúvidas. |
| **0h10 – 0h40** | Estruturas básicas em Python | 30 min | Estudo prático de listas, dicionários, lista de dicionários, condicionais (if/else), laços (for) e funções (def). |
| **0h40 – 0h50** | Pausa ativa | 10 min | Intervalo breve para alongamento e hidratação. |
| **0h50 – 1h20** | Prática guiada: pandas | 30 min | Leitura de CSV (pescado_amazonas.csv), inspeção inicial, seleção de linhas/colunas, filtros e groupby. |
| **1h20 – 1h45** | Projeto Integrador – Fase 2 | 25 min | Preenchimento do dicionário de dados da equipe e definição formal da variável-alvo do modelo. |
| **1h45 – 2h00** | Mini-desafio individual | 15 min | Atividade avaliativa formativa: análise de CSV com filtros e groupby no Google Colab e entrega. |

##### 1.2 Os Três Erros Mais Comuns da Aula 01 (E Como Corrigi-los)

Na etapa de retomada, analisamos três falhas frequentes cometidas por quem está escrevendo os primeiros códigos em Python. Compreender a causa de cada erro desenvolve autonomia para depurar programas:

| **Tipo de Falha** | **Código com Erro** | **Por que o Python Falha?** | **Código Corrigido** |
|---|---|---|---|
| **1. Texto em vez de número** | `peso = input("Peso: ")`<br>`valor = peso * 28.0` | A função input() sempre devolve texto (str). Multiplicar texto por decimal gera TypeError. | `peso = float(input("Peso: "))`<br>`valor = peso * 28.0` |
| **2. Texto sem aspas** | `especie = tambaqui` | Sem aspas, o Python entende tambaqui como o nome de uma variável (que não existe) e gera NameError. | `especie = "tambaqui"` |
| **3. Falta de vírgula no print()** | `print("Total:" valor)` | Argumentos dentro de uma função precisam ser separados por vírgula; sem ela ocorre SyntaxError. | `print("Total:", valor)` |

**Onde estamos na trilha do projeto?** No cronograma do Projeto Integrador “Pescado Inteligente”, concluímos a Fase 1 (Definição do Problema) na Aula 01 e iniciamos hoje a Fase 2: Coleta e Organização dos Dados (que abrange as Aulas 02 e 03).

#### MÓDULO 02 — Estruturas de Dados em Python: Listas e Dicionários

*Como armazenar coleções de registros do pescado de forma estruturada e preparar o caminho para tabelas.*

##### 2.1 Por que usar Estruturas de Dados em vez de Variáveis Soltas?

Imagine registrar o peso de quatro peixes usando variáveis separadas: peso1 = 2.5, peso2 = 1.8, peso3 = 3.4, peso4 = 4.2. Essa abordagem torna-se inviável quando precisamos analisar 500 ou 5.000 peixes desembarcados no Mercado Adolpho Lisboa. Estruturas de dados agrupam vários valores sob um único identificador, permitindo consultas rápidas e processamento automático.

##### 2.2 Listas: Coleções Ordenadas de Valores

Uma lista (list) armazena vários elementos em sequência, delimitados por colchetes [ ] e separados por vírgula. Em Python, a contagem das posições (índices) começa sempre no zero (0).

| **Operação / Função** | **Código Exemplo** | **Resultado** | **Explicação Técnica** |
|---|---|---|---|
| **Criação da lista** | `pesos = [2.5, 1.8, 3.4, 4.2]` | [2.5, 1.8, 3.4, 4.2] | Armazena 4 valores decimais (float) em ordem. |
| **Primeiro elemento** | `pesos[0]` | 2.5 | O índice 0 acessa o primeiro item da lista. |
| **Último elemento** | `pesos[-1]` | 4.2 | Índices negativos contam de trás para frente (-1 é o último). |
| **Tamanho da lista** | `len(pesos)` | 4 | Retorna a quantidade total de itens na lista. |
| **Soma dos valores** | `sum(pesos)` | 11.9 | Soma todos os elementos numéricos da lista. |
| **Maior valor** | `max(pesos)` | 4.2 | Retorna o maior número armazenado na lista. |
| **Adicionar ao final** | `pesos.append(3.6)` | len(pesos) vira 5 | O método .append() insere um novo elemento no fim da lista. |

##### 2.3 Dicionários: Associação entre Chave e Valor

Um dicionário (dict) armazena pares no formato chave : valor entre chaves { }. Diferente das listas (onde buscamos pela posição numérica), nos dicionários consultamos diretamente pelo nome da chave.

> **EXEMPLO PRÁTICO — DICIONÁRIO DE PREÇOS POR ESPÉCIE**

```python
precos = {
    "tambaqui": 28.0,
    "tucunaré": 32.0,
    "pirarucu": 45.0
}

# Consultando um valor pela chave
print("Preço do tambaqui:", precos["tambaqui"])

# Adicionando uma nova espécie ao dicionário
precos["matrinxã"] = 24.0
print("Total de espécies cadastradas:", len(precos))
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
Preço do tambaqui: 28.0
Total de espécies cadastradas: 4
```

##### 2.4 Lista de Dicionários: A Ponte Conceitual até uma Tabela (DataFrame)

Quando combinamos as duas estruturas — criando uma lista onde cada elemento é um dicionário — obtemos exatamente a estrutura lógica de uma tabela de banco de dados ou planilha: cada dicionário representa uma linha (um registro de peixe) e cada chave representa uma coluna (uma variável).

> **EXEMPLO PRÁTICO — LISTA DE DICIONÁRIOS**

```python
peixes = [
    {"especie": "tambaqui", "peso_kg": 3.4},
    {"especie": "tucunaré", "peso_kg": 1.8},
]

# Acessa o primeiro dicionário (índice 0) e a chave "peso_kg"
print(peixes[0]["peso_kg"])
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
3.4
```

#### MÓDULO 03 — Lógica de Controle: Condicionais (if/else), Laços (for) e Funções (def)

*Automação de regras de negócio, contagem condicional e reaproveitamento de código.*

##### 3.1 Tomada de Decisão com if / else

A estrutura if / else permite que o programa tome decisões com base em testes lógicos. Atenção à sintaxe obrigatória do Python: dois pontos (:) ao final da linha da condição e recuo (indentação) de 4 espaços para delimitar os comandos pertencentes ao bloco.

> **EXEMPLO — CLASSIFICAÇÃO DE PORTE DO PESCADO COM IF / ELSE**

```python
peso_kg = 3.4

if peso_kg > 3:
    tamanho = "grande"
else:
    tamanho = "pequeno"

print(tamanho)
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
grande
```

##### 3.2 Repetição com o Laço for e Resolução do Desafio de Contagem

O laço for percorre automaticamente cada item de uma lista, executando um bloco de código para cada elemento sem precisar repetir instruções manualmente.

> **EXEMPLO — SOMANDO PESOS E CONTANDO PEIXES GRANDES COM FOR + IF**

```python
pesos = [2.5, 1.8, 3.4, 4.2]

# 1. Somando todos os pesos com acumulador
total = 0
for p in pesos:
    total = total + p
print("Soma total:", round(total, 1))

# 2. Contando quantos peixes pesam mais de 3 kg
grandes = 0
for p in pesos:
    if p > 3:
        grandes += 1   # equivalente a: grandes = grandes + 1
print("Peixes > 3 kg:", grandes)
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
Soma total: 11.9
Peixes > 3 kg: 2
```

> **RESOLUÇÃO DO DESAFIO DO SLIDE 15 — “E se o limite for 4 kg? Quanto dá?”**
>
> **Pergunta:** Na lista pesos = [2.5, 1.8, 3.4, 4.2], se alterarmos a condição de p &gt; 3 para p &gt; 4, qual será o resultado impresso pela variável grandes?
>
> **Resposta:** O resultado será 1.
>
> **Análise Passo a Passo:** O laço visita cada um dos quatro elementos e testa a condição p &gt; 4: (1) 2.5 &gt; 4 é Falso; (2) 1.8 &gt; 4 é Falso; (3) 3.4 &gt; 4 é Falso; (4) 4.2 &gt; 4 é Verdadeiro (incrementa grandes para 1). Portanto, apenas um peixe ultrapassa 4 kg.

##### 3.3 Criando Funções Reutilizáveis com def

Uma função empacota um trecho de lógica sob um nome próprio para que possa ser reutilizado sempre que necessário. Usamos a palavra-chave def, definimos os parâmetros de entrada entre parênteses e devolvemos o resultado com return.

> **EXEMPLO — FUNÇÃO PARA CALCULAR O VALOR TOTAL DE UM LOTE**

```python
def calcula_total(pesos, preco_kg):
    total = 0
    for p in pesos:
        total += p * preco_kg
    return total

pesos = [2.5, 1.8, 3.4, 4.2]
valor = calcula_total(pesos, 28.0)
print(f"R$ {valor:.2f}")
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
R$ 333.20
```

#### MÓDULO 04 — Resolução Detalhada: Atividade Prática “Sua vez: reproduzam e variem”

*Solução comentada de cada um dos quatro exercícios de fixação de Python (Slide 17).*

No Slide 17, foram propostos quatro exercícios práticos para consolidar listas, dicionários, funções e laços de repetição. Abaixo apresentamos a resolução detalhada de cada questão:

**Questão 1 — Crie uma lista com 5 pesos e mostre o maior**

Resolução: Definimos uma lista chamada pesos_lote contendo cinco valores decimais (float) e utilizamos a função nativa max(pesos_lote) para identificar automaticamente o maior peso da coleção.

> **RESOLUÇÃO QUESTÃO 1 (PYTHON)**

```python
pesos_lote = [2.1, 3.8, 1.5, 4.9, 3.2]
maior_peso = max(pesos_lote)
print(f"Lista de pesos: {pesos_lote}")
print(f"O maior peso encontrado é: {maior_peso} kg")
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
Lista de pesos: [2.1, 3.8, 1.5, 4.9, 3.2]
O maior peso encontrado é: 4.9 kg
```

**Questão 2 — Crie um dicionário com 3 espécies e consulte um preço**

Resolução: Criamos o dicionário tabela_precos mapeando três espécies amazônicas aos seus respectivos preços por kg, e acessamos o preço do pirarucu utilizando a chave entre colchetes.

> **RESOLUÇÃO QUESTÃO 2 (PYTHON)**

```python
tabela_precos = {
    "tambaqui": 28.00,
    "tucunaré": 32.00,
    "pirarucu": 45.00
}

especie_buscada = "pirarucu"
preco_encontrado = tabela_precos[especie_buscada]
print(f"O preço do kg do {especie_buscada} é R$ {preco_encontrado:.2f}")
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
O preço do kg do pirarucu é R$ 45.00
```

**Questão 3 — Escreva uma função que recebe um peso e devolve “grande” ou “pequeno”**

Resolução: Definimos a função classificar_porte(peso_kg) utilizando def. Dentro dela, um teste condicional if peso_kg &gt; 3: retorna "grande", caso contrário retorna "pequeno".

> **RESOLUÇÃO QUESTÃO 3 (PYTHON)**

```python
def classificar_porte(peso_kg):
    if peso_kg > 3:
        return "grande"
    else:
        return "pequeno"

# Testando a função com dois exemplos diferentes
print("Peixe de 4.2 kg:", classificar_porte(4.2))
print("Peixe de 1.8 kg:", classificar_porte(1.8))
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
Peixe de 4.2 kg: grande
Peixe de 1.8 kg: pequeno
```

**Questão 4 — Use um for para somar os preços do dicionário**

Resolução: Quando percorremos um dicionário diretamente com for chave in dicionario:, a variável do laço assume cada chave (o nome da espécie). Para somar os preços, acessamos dicionario[chave] (ou percorremos diretamente dicionario.values()).

> **RESOLUÇÃO QUESTÃO 4 (PYTHON)**

```python
tabela_precos = {
    "tambaqui": 28.00,
    "tucunaré": 32.00,
    "pirarucu": 45.00
}

soma_precos = 0
for especie in tabela_precos:
    soma_precos += tabela_precos[especie]

print(f"Soma dos preços por kg das 3 espécies: R$ {soma_precos:.2f}")
```

> **SAÍDA NO CONSOLE (GOOGLE COLAB):**

```text
Soma dos preços por kg das 3 espécies: R$ 105.00
```

#### MÓDULO 05 — Manipulação de Tabelas com pandas e DataFrame

*Carregamento de CSV, inspeção estrutural, fatiamento, filtros condicionais e agregação com groupby.*

##### 5.1 Conceitos Essenciais: pandas, DataFrame e CSV

- **pandas:** Principal biblioteca do ecossistema Python para manipulação, limpeza e análise de dados tabulares.
- **DataFrame:** Estrutura de tabela bidimensional do pandas organizada em linhas (observações/peixes) e colunas (variáveis/atributos).
- **CSV:** Arquivo de texto simples (Comma-Separated Values) onde cada linha representa um registro e as colunas são separadas por vírgula. Na Aula 02, utilizamos o conjunto simulado pescado_amazonas.csv.

##### 5.2 Carregando e Inspecionando o Conjunto de Dados

Após enviar o arquivo pescado_amazonas.csv para o painel Arquivos (ícone de pasta à esquerda) no Google Colab, utilizamos os comandos fundamentais de leitura e diagnóstico inicial:

| **Comando pandas** | **O que Faz na Prática** | **Observação / Uso** |
|---|---|---|
| `import pandas as pd` | Importa a biblioteca pandas usando o apelido padrão pd. | Sempre a primeira linha do notebook de dados. |
| `df = pd.read_csv("pescado_amazonas.csv")` | Lê o arquivo CSV e armazena a tabela no DataFrame df. | Se der FileNotFoundError, confira o nome e o upload. |
| `df.shape` | Retorna uma tupla (linhas, colunas) com as dimensões da tabela. | Não leva parênteses no final (é um atributo). |
| `df.head()` | Exibe as 5 primeiras linhas do DataFrame. | Útil para visualizar os nomes das colunas e exemplos reais. |
| `df.info()` | Lista colunas, tipos de dados (object, float64) e contagem de valores não nulos. | Essencial para detectar dados faltantes e tipos incorretos. |
| `df.describe()` | Calcula estatísticas descritivas (contagem, média, desvio padrão, mínimo, quartis e máximo). | Aplica-se automaticamente às colunas numéricas. |

> **RESOLUÇÃO DA PERGUNTA DO SLIDE 21 — “Escreva em uma frase: o que esses comandos mostraram sobre o conjunto?”**
>
> **Resposta Modelo:** Os comandos head(), info() e describe() mostraram a estrutura inicial da base do Mercado Adolpho Lisboa, revelando os nomes e tipos das variáveis (categóricas e numéricas), a quantidade de registros preenchidos sem valores ausentes e o resumo estatístico (média, mínimo e máximo) das medidas biométricas e preços dos pescados.

##### 5.3 Seleção de Colunas, Linhas, Filtros e Agrupamentos (groupby)

| **Operação** | **Sintaxe em Python** | **Resultado Devolvido** |
|---|---|---|
| **Selecionar 1 coluna** | `df["especie"]` | Devolve uma Series (coluna única) com todas as espécies. |
| **Selecionar várias colunas** | `df[["especie", "peso_kg"]]` | Devolve um novo DataFrame apenas com as colunas listadas (note os colchetes duplos). |
| **Selecionar linha por rótulo** | `df.loc[0]` | Devolve todos os dados da linha cujo índice/rótulo é 0. |
| **Fatiar primeiras linhas** | `df.iloc[0:5]` | Devolve as 5 primeiras linhas da tabela (posições 0, 1, 2, 3 e 4). |
| **Filtrar por 1 condição** | `df[df["especie"] == "tambaqui"]` | Devolve apenas as linhas onde a espécie é exatamente "tambaqui". |
| **Agrupar e resumir** | `df.groupby("municipio")["preco_kg"].mean()` | Agrupa os registros por município, seleciona o preço/kg e calcula a média de cada grupo. |

#### MÓDULO 06 — Resolução Detalhada: “Três perguntas para responder com o pandas”

*Código completo, explicação técnica e interpretação dos resultados para as perguntas do Slide 25.*

No Slide 25, foram propostas três perguntas investigativas sobre o arquivo pescado_amazonas.csv. Abaixo está o script completo que resolve todas elas, seguido da interpretação detalhada de cada questão:

> **CÓDIGO COMPLETO — RESPONDENDO ÀS 3 PERGUNTAS COM PANDAS**

```python
import pandas as pd

# Carregamento da base de dados
df = pd.read_csv("pescado_amazonas.csv")

# PERGUNTA 1: Quantos registros e colunas tem o conjunto?
linhas, colunas = df.shape
print(f"1. O conjunto possui {linhas} registros (linhas) e {colunas} colunas.")

# PERGUNTA 2: Quais tambaquis pesam mais de 3 kg?
# Forma A (em dois passos, conforme Slide 23):
tamb = df[df["especie"] == "tambaqui"]
tamb3 = tamb[tamb["peso_kg"] > 3]

# Forma B (filtro combinado em uma única linha com &):
tambaquis_grandes = df[(df["especie"] == "tambaqui") & (df["peso_kg"] > 3)]
print(f"\n2. Foram encontrados {len(tambaquis_grandes)} tambaquis com mais de 3 kg:")
print(tambaquis_grandes.head())

# PERGUNTA 3: Qual é o preço médio por kg em cada município?
preco_medio_municipio = df.groupby("municipio")["preco_kg"].mean().round(2)
print("\n3. Preço médio por kg (R$) em cada município:")
print(preco_medio_municipio)
```

| **Pergunta Investigativa** | **Lógica da Solução em pandas** | **Como Redigir a Resposta Interpretativa** |
|---|---|---|
| **1. Quantos registros e colunas tem o conjunto?** | Utilizamos o atributo df.shape, que retorna uma tupla no formato (número_de_linhas, número_de_colunas). | “O conjunto de dados pescado_amazonas.csv possui N registros (linhas correspondentes aos lotes de peixes) e 6 colunas (especie, comprimento_cm, altura_cm, peso_kg, preco_kg e municipio).” |
| **2. Quais tambaquis pesam mais de 3 kg?** | Aplicamos dois filtros lógicos: primeiro selecionamos df["especie"] == "tambaqui" (usando == para comparação) e, sobre esse subconjunto, filtramos peso_kg &gt; 3. | “Foram identificados X registros de tambaqui com peso superior a 3,0 kg, destacando-se exemplares de maior porte comercial provenientes principalmente de Manacapuru e Itacoatiara.” |
| **3. Qual é o preço médio por kg em cada município?** | Usamos df.groupby("municipio")["preco_kg"].mean() para dividir a tabela por cidade de origem e calcular a média aritmética do preço/kg em cada grupo. | “A análise agrupada por município mostra a média do preço por quilograma praticada para cada origem, permitindo comparar quais municípios apresentam maior ou menor valor médio de venda.” |

#### MÓDULO 07 — Projeto Integrador (Fase 2) e Mini-Desafio Individual Avaliativo

*Dicionário de dados completo da equipe, justificativa da variável-alvo e modelo de entrega.*

##### 7.1 Projeto – Fase 2: Dicionário de Dados Completo (Slide 26)

Um dicionário de dados documenta cada coluna da base para que qualquer membro da equipe ou auditor entenda o tipo de dado, a unidade de medida e o significado de cada variável. No Slide 26, as duas primeiras linhas vieram preenchidas como exemplo e a equipe deve completar as quatro restantes. Confira a tabela completa:

| **Coluna** | **Tipo** | **Unidade** | **Significado (Documentação da Equipe)** |
|---|---|---|---|
| **especie** | str | — | Nome popular da espécie do peixe comercializado (ex.: tambaqui, tucunaré, pirarucu, matrinxã). |
| **peso_kg** | float | kg | Massa corporal total do peixe medida em quilogramas. |
| **comprimento_cm** | float | cm | Comprimento total do peixe em centímetros (medido da ponta do focinho até a extremidade da cauda). |
| **altura_cm** | float | cm | Altura máxima do corpo do peixe em centímetros (medida vertical no ponto mais alto do dorso). |
| **preco_kg** | float | R$/kg | Preço unitário de venda por quilograma do pescado praticado no Mercado Adolpho Lisboa. |
| **municipio** | str | — | Município amazonense de origem do lote de pescado (Manacapuru, Parintins, Tefé ou Itacoatiara). |

##### 7.2 Escolha e Justificativa da Variável-Alvo (Slide 27)

Para avançar para as fases de estatística e modelagem, a equipe deve escolher qual variável será prevista (variável-alvo y) e registrar o motivo. Apresentamos duas justificativas prontas conforme a escolha do seu grupo:

> **MODELOS DE REGISTRO DA VARIÁVEL-ALVO DA EQUIPE**
>
> **Opção 1 — Prever peso_kg (Peso do peixe):** “Nossa equipe escolheu prever a variável peso_kg (Regressão) a partir das variáveis especie, comprimento_cm e altura_cm. Essa escolha se justifica porque, na rotina das feiras e desembarques pesqueiros, medir o comprimento e a altura do peixe é rápido e permite estimar sua biomassa sem necessidade de pesagem individual imediata.”
>
> **Opção 2 — Prever preco_kg (Preço por kg):** “Nossa equipe escolheu prever a variável preco_kg (Regressão) utilizando especie, peso_kg e municipio como variáveis explicativas. Essa abordagem apoia feirantes e compradores na formação justa de preços, capturando como a espécie, o porte do peixe e a distância/origem do município influenciam o valor final no mercado.”

##### 7.3 Modelo Resolvido: Mini-Desafio Individual (Slide 28)

Nos 15 minutos finais da aula, cada estudante deve criar um notebook no Google Colab, carregar o CSV com read_csv, responder a 3 perguntas usando filtro e groupby, escrever uma frase de resposta para cada uma e enviar pelo Google Classroom. Abaixo está um modelo completo e autocontido para você estudar e adaptar:

> **MODELO COMPLETO — MINI-DESAFIO INDIVIDUAL NO GOOGLE COLAB**

```python
import pandas as pd

# Carregamento da base oficial da aula
df = pd.read_csv("pescado_amazonas.csv")

# PERGUNTA 1 (Filtro): Quantos registros são da espécie "pirarucu"?
pirarucus = df[df["especie"] == "pirarucu"]
print(f"Q1 - Total de registros de pirarucu: {len(pirarucus)}")

# PERGUNTA 2 (Groupby): Qual é o peso máximo (kg) registrado para cada espécie?
peso_max_especie = df.groupby("especie")["peso_kg"].max()
print("\nQ2 - Peso máximo (kg) por espécie:")
print(peso_max_especie)

# PERGUNTA 3 (Filtro + Groupby): Qual o preço médio por kg em cada município
# considerando apenas peixes com peso acima de 2.5 kg?
peixes_maiores = df[df["peso_kg"] > 2.5]
preco_medios_maiores = peixes_maiores.groupby("municipio")["preco_kg"].mean().round(2)
print("\nQ3 - Preço médio/kg por município (peixes > 2.5 kg):")
print(preco_medios_maiores)
```

**Como redigir as 3 frases de resposta exigidas:** Exemplos de frases de resposta para incluir em células de texto no seu notebook:

- **Frase de Resposta 1:** O filtro df[df["especie"] == "pirarucu"] identificou o total de lotes de pirarucu registrados na base, permitindo verificar a representatividade dessa espécie no mercado.
- **Frase de Resposta 2:** O agrupamento df.groupby("especie")["peso_kg"].max() demonstrou qual é o maior peso atingido por cada espécie, evidenciando as diferenças naturais de porte entre os pescados.
- **Frase de Resposta 3:** Combinando o filtro de peso (peso_kg &gt; 2.5) com o agrupamento por município, observamos o preço médio por quilograma dos exemplares de maior porte em cada cidade fornecedora.

#### MÓDULO 08 — Checklist Avaliativo da Aula 02 e Preparação para a Aula 03

*Conferência dos critérios de avaliação formativa antes do envio no Google Classroom.*

| **Critério Avaliativo (Slide 29)** | **O que será verificado pela Docente** | **Status** |
|---|---|---|
| **1. Leitura correta do CSV** | Uso correto de import pandas as pd e pd.read_csv("pescado_amazonas.csv") sem erros. | [  ] Concluído |
| **2. Filtros condicionais corretos** | Uso adequado de colchetes e operador == para filtrar linhas específicas do DataFrame. | [  ] Concluído |
| **3. Agrupamentos com groupby** | Sintaxe correta df.groupby("coluna_grupo")["coluna_valor"].funcao() com frases explicativas. | [  ] Concluído |
| **4. Dicionário de dados da equipe** | Todas as 6 colunas documentadas com tipo, unidade e significado coerentes (Fase 2). | [  ] Concluído |
| **5. Justificativa da variável-alvo** | Registro claro da escolha entre peso_kg ou preco_kg e os motivos técnicos da equipe. | [  ] Concluído |
| **6. Persistência e depuração** | Leitura atenta das mensagens de erro do Python, identificação da linha e correção autônoma. | [  ] Concluído |

> **PREPARAÇÃO PARA A PRÓXIMA AULA (AULA 03 — AVALIAÇÃO AV1)**
>
> **Tema da Aula 03:** Exploração e visualização de dados: qualidade da base, tratamento de valores faltantes e criação de gráficos.
>
> **Atenção à Avaliação AV1:** Na Aula 03 será realizado o Notebook de Exploração (Individual — AV1). Pratique bastante os comandos df.head(), df.info(), df.describe(), filtros e groupby desta aula para chegar preparado!
