# GUIA COMPLETO DE ESTUDO E RESOLUÇÃO DE ATIVIDADES — AULA 02: PYTHON PARA DADOS — LISTAS, DICIONÁRIOS, LAÇOS, FUNÇÕES E PANDAS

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

## MÓDULO 01 — Roteiro da Aula 02, Retomada e Diagnóstico de Erros

*Revisão dos fundamentos da Aula 01, correção dos principais erros de sintaxe e posicionamento na Fase 2.*

### 1.1 Roteiro Cronológico da Aula 02 (120 minutos)

| **Horário** | **Etapa da Aula** | **Duração** | **Descrição das Atividades** |
|---|---|---|---|
| **0h00 – 0h10** | Retomada da Aula 01 | 10 min | Devolutiva coletiva do quiz diagnóstico, revisão da calculadora de venda e esclarecimento de dúvidas. |
| **0h10 – 0h40** | Estruturas básicas em Python | 30 min | Estudo prático de listas, dicionários, lista de dicionários, condicionais (if/else), laços (for) e funções (def). |
| **0h40 – 0h50** | Pausa ativa | 10 min | Intervalo breve para alongamento e hidratação. |
| **0h50 – 1h20** | Prática guiada: pandas | 30 min | Leitura de CSV (pescado_amazonas.csv), inspeção inicial, seleção de linhas/colunas, filtros e groupby. |
| **1h20 – 1h45** | Projeto Integrador – Fase 2 | 25 min | Preenchimento do dicionário de dados da equipe e definição formal da variável-alvo do modelo. |
| **1h45 – 2h00** | Mini-desafio individual | 15 min | Atividade avaliativa formativa: análise de CSV com filtros e groupby no Google Colab e entrega. |

### 1.2 Os Três Erros Mais Comuns da Aula 01 (E Como Corrigi-los)

Na etapa de retomada, analisamos três falhas frequentes cometidas por quem está escrevendo os primeiros códigos em Python. Compreender a causa de cada erro desenvolve autonomia para depurar programas:

| **Tipo de Falha** | **Código com Erro** | **Por que o Python Falha?** | **Código Corrigido** |
|---|---|---|---|
| **1. Texto em vez de número** | `peso = input("Peso: ")`<br>`valor = peso * 28.0` | A função input() sempre devolve texto (str). Multiplicar texto por decimal gera TypeError. | `peso = float(input("Peso: "))`<br>`valor = peso * 28.0` |
| **2. Texto sem aspas** | `especie = tambaqui` | Sem aspas, o Python entende tambaqui como o nome de uma variável (que não existe) e gera NameError. | `especie = "tambaqui"` |
| **3. Falta de vírgula no print()** | `print("Total:" valor)` | Argumentos dentro de uma função precisam ser separados por vírgula; sem ela ocorre SyntaxError. | `print("Total:", valor)` |

**Onde estamos na trilha do projeto?** No cronograma do Projeto Integrador “Pescado Inteligente”, concluímos a Fase 1 (Definição do Problema) na Aula 01 e iniciamos hoje a Fase 2: Coleta e Organização dos Dados (que abrange as Aulas 02 e 03).

## MÓDULO 02 — Estruturas de Dados em Python: Listas e Dicionários

*Como armazenar coleções de registros do pescado de forma estruturada e preparar o caminho para tabelas.*

### 2.1 Por que usar Estruturas de Dados em vez de Variáveis Soltas?

Imagine registrar o peso de quatro peixes usando variáveis separadas: peso1 = 2.5, peso2 = 1.8, peso3 = 3.4, peso4 = 4.2. Essa abordagem torna-se inviável quando precisamos analisar 500 ou 5.000 peixes desembarcados no Mercado Adolpho Lisboa. Estruturas de dados agrupam vários valores sob um único identificador, permitindo consultas rápidas e processamento automático.

### 2.2 Listas: Coleções Ordenadas de Valores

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

### 2.3 Dicionários: Associação entre Chave e Valor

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

### 2.4 Lista de Dicionários: A Ponte Conceitual até uma Tabela (DataFrame)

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

## MÓDULO 03 — Lógica de Controle: Condicionais (if/else), Laços (for) e Funções (def)

*Automação de regras de negócio, contagem condicional e reaproveitamento de código.*

### 3.1 Tomada de Decisão com if / else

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

### 3.2 Repetição com o Laço for e Resolução do Desafio de Contagem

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

### 3.3 Criando Funções Reutilizáveis com def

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

## MÓDULO 04 — Resolução Detalhada: Atividade Prática “Sua vez: reproduzam e variem”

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

## MÓDULO 05 — Manipulação de Tabelas com pandas e DataFrame

*Carregamento de CSV, inspeção estrutural, fatiamento, filtros condicionais e agregação com groupby.*

### 5.1 Conceitos Essenciais: pandas, DataFrame e CSV

- **pandas:** Principal biblioteca do ecossistema Python para manipulação, limpeza e análise de dados tabulares.
- **DataFrame:** Estrutura de tabela bidimensional do pandas organizada em linhas (observações/peixes) e colunas (variáveis/atributos).
- **CSV:** Arquivo de texto simples (Comma-Separated Values) onde cada linha representa um registro e as colunas são separadas por vírgula. Na Aula 02, utilizamos o conjunto simulado pescado_amazonas.csv.

### 5.2 Carregando e Inspecionando o Conjunto de Dados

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

### 5.3 Seleção de Colunas, Linhas, Filtros e Agrupamentos (groupby)

| **Operação** | **Sintaxe em Python** | **Resultado Devolvido** |
|---|---|---|
| **Selecionar 1 coluna** | `df["especie"]` | Devolve uma Series (coluna única) com todas as espécies. |
| **Selecionar várias colunas** | `df[["especie", "peso_kg"]]` | Devolve um novo DataFrame apenas com as colunas listadas (note os colchetes duplos). |
| **Selecionar linha por rótulo** | `df.loc[0]` | Devolve todos os dados da linha cujo índice/rótulo é 0. |
| **Fatiar primeiras linhas** | `df.iloc[0:5]` | Devolve as 5 primeiras linhas da tabela (posições 0, 1, 2, 3 e 4). |
| **Filtrar por 1 condição** | `df[df["especie"] == "tambaqui"]` | Devolve apenas as linhas onde a espécie é exatamente "tambaqui". |
| **Agrupar e resumir** | `df.groupby("municipio")["preco_kg"].mean()` | Agrupa os registros por município, seleciona o preço/kg e calcula a média de cada grupo. |

## MÓDULO 06 — Resolução Detalhada: “Três perguntas para responder com o pandas”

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

## MÓDULO 07 — Projeto Integrador (Fase 2) e Mini-Desafio Individual Avaliativo

*Dicionário de dados completo da equipe, justificativa da variável-alvo e modelo de entrega.*

### 7.1 Projeto – Fase 2: Dicionário de Dados Completo (Slide 26)

Um dicionário de dados documenta cada coluna da base para que qualquer membro da equipe ou auditor entenda o tipo de dado, a unidade de medida e o significado de cada variável. No Slide 26, as duas primeiras linhas vieram preenchidas como exemplo e a equipe deve completar as quatro restantes. Confira a tabela completa:

| **Coluna** | **Tipo** | **Unidade** | **Significado (Documentação da Equipe)** |
|---|---|---|---|
| **especie** | str | — | Nome popular da espécie do peixe comercializado (ex.: tambaqui, tucunaré, pirarucu, matrinxã). |
| **peso_kg** | float | kg | Massa corporal total do peixe medida em quilogramas. |
| **comprimento_cm** | float | cm | Comprimento total do peixe em centímetros (medido da ponta do focinho até a extremidade da cauda). |
| **altura_cm** | float | cm | Altura máxima do corpo do peixe em centímetros (medida vertical no ponto mais alto do dorso). |
| **preco_kg** | float | R$/kg | Preço unitário de venda por quilograma do pescado praticado no Mercado Adolpho Lisboa. |
| **municipio** | str | — | Município amazonense de origem do lote de pescado (Manacapuru, Parintins, Tefé ou Itacoatiara). |

### 7.2 Escolha e Justificativa da Variável-Alvo (Slide 27)

Para avançar para as fases de estatística e modelagem, a equipe deve escolher qual variável será prevista (variável-alvo y) e registrar o motivo. Apresentamos duas justificativas prontas conforme a escolha do seu grupo:

> **MODELOS DE REGISTRO DA VARIÁVEL-ALVO DA EQUIPE**
>
> **Opção 1 — Prever peso_kg (Peso do peixe):** “Nossa equipe escolheu prever a variável peso_kg (Regressão) a partir das variáveis especie, comprimento_cm e altura_cm. Essa escolha se justifica porque, na rotina das feiras e desembarques pesqueiros, medir o comprimento e a altura do peixe é rápido e permite estimar sua biomassa sem necessidade de pesagem individual imediata.”
>
> **Opção 2 — Prever preco_kg (Preço por kg):** “Nossa equipe escolheu prever a variável preco_kg (Regressão) utilizando especie, peso_kg e municipio como variáveis explicativas. Essa abordagem apoia feirantes e compradores na formação justa de preços, capturando como a espécie, o porte do peixe e a distância/origem do município influenciam o valor final no mercado.”

### 7.3 Modelo Resolvido: Mini-Desafio Individual (Slide 28)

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

## MÓDULO 08 — Checklist Avaliativo da Aula 02 e Preparação para a Aula 03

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
