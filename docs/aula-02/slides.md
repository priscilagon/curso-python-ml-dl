# Aula 02 — Slides: Python para dados

> Conteúdo dos 30 slides e das notas do professor (Aula 02, 19/12/2026).

### Slide 1 — Aula 02

- Python para dados: listas, dicionários, laços, funções e pandas
- Fase 2 – Coleta e organização dos dados
- Fundamentos de IA Aplicada • Projeto integrador “Pescado Inteligente”
- Profa. Priscila Gonçalves

> **Notas do professor:** Abertura (1 min). Apresentar o tema: organizar dados em Python e carregar o CSV do projeto.

### Slide 2 — Roteiro da aula: 120 minutos

- **0h00** — Retomada — 10 min
- **0h10** — Estruturas básicas em Python — 30 min
- **0h40** — Pausa ativa — 10 min
- **0h50** — Prática guiada: pandas — 30 min
- **1h20** — Projeto – Fase 2 — 25 min
- **1h45** — Mini-desafio individual — 15 min
- Atividade avaliativa: mini-desafio individual com pandas e dicionário de dados da equipe.

> **Notas do professor:** Seis momentos que somam 120 minutos.

### Slide 3 — O que vamos aprender hoje

- **Habilidade técnica** — Organizar e percorrer dados com listas, dicionários, laços e funções e carregar um CSV em um DataFrame do pandas.
- **Objetos de conhecimento** — Listas e dicionários; for e if; funções (def); pandas: read_csv, head, info, describe, filtros e groupby simples.
- **Aspecto socioemocional** — Autonomia e persistência na resolução de erros de código.

> **Notas do professor:** Ler a habilidade técnica e o aspecto socioemocional: autonomia e persistência diante dos erros.

### Slide 4 — PARTE 1

- Retomada
- Devolutiva do quiz, revisão da calculadora e dúvidas

> **Notas do professor:** Parte 1 (10 minutos).

### Slide 5 — Retomada da Aula 1

1. **Quiz diagnóstico** — Devolutiva coletiva: onde a turma acertou e onde precisa de reforço.
2. **Calculadora de venda** — Variáveis, tipos, operadores, input() e print().
3. **Dúvidas** — Variáveis e tipos de dados.

> **Notas do professor:** Devolver o quiz diagnóstico, comentar os pontos mais difíceis e perguntar quem concluiu a calculadora de venda.

### Slide 6 — Erros comuns da Aula 1 e como corrigir

- **Texto em vez de número** — Erro — `peso = input("Peso: ")` — Correção — `peso = float(input("Peso: "))`
- **Texto sem aspas** — Erro — `especie = tambaqui` — Correção — `especie = "tambaqui"`
- **Falta de vírgula** — Erro — `print("Total:" valor)` — Correção — `print("Total:", valor)`

> **Notas do professor:** Reforçar que ler a mensagem de erro é o primeiro passo. Isso conecta com autonomia e persistência.

### Slide 7 — Onde estamos: Fase 2 do projeto

- **1** — Fase 1 — Definição do problema — Aula 1
- **2** — Fase 2 — Coleta e organização dos dados — Aulas 2 e 3
- **3** — Fase 3 — Estatística — Aulas 4 e 5
- **4** — Fase 4 — Modelagem e avaliação — Aulas 6 a 8
- **5** — Fase 5 — Deep Learning e comunicação — Aulas 9 e 10
- Hoje: Fase 2 – Coleta e organização dos dados

> **Notas do professor:** Hoje começamos a Fase 2: coletar e organizar os dados.

### Slide 8 — PARTE 2

- Estruturas básicas em Python
- Listas, dicionários, if, for e funções (30 minutos)

> **Notas do professor:** Exposição e prática: demonstrar e pedir que os estudantes reproduzam cada exemplo no Colab.

### Slide 9 — Por que organizar os dados?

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

### Slide 10 — Listas: vários valores em ordem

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

### Slide 11 — Operações úteis com listas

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

### Slide 12 — Dicionários: chave e valor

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

### Slide 13 — Lista de dicionários: o caminho até a tabela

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

### Slide 14 — Decisão com if / else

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

### Slide 15 — Laço for: percorrer e somar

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

### Slide 16 — for com if: contando peixes grandes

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

### Slide 17 — Funções: reaproveitar código com def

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

### Slide 18 — Sua vez: reproduzam e variem

1. Crie uma lista com 5 pesos e mostre o maior
2. Crie um dicionário com 3 espécies e consulte um preço
3. Escreva uma função que recebe um peso e devolve “grande” ou “pequeno”
4. **Use um for para somar os preços do dicionário** — Deu erro? Leia a mensagem, ache a linha e tente de novo.

> **Notas do professor:** Circular pelo laboratório. Estimular que os estudantes pesquisem a mensagem de erro antes de pedir ajuda.

### Slide 19 — Pausa ativa

- 10 minutos: alongamento e hidratação
- 10

> **Notas do professor:** Pausa de 10 minutos (0h40 a 0h50).

### Slide 20 — pandas e DataFrame

- **1** — pandas — Biblioteca do Python para trabalhar com dados em tabelas.
- **2** — DataFrame — Tabela com linhas (peixes) e colunas (variáveis).
- **3** — CSV — Arquivo de texto com valores separados por vírgula.
- Hoje: pescado_amazonas.csv (conjunto simulado, gerado pelo professor)

> **Notas do professor:** Analogia: DataFrame é como uma planilha dentro do Python.

### Slide 21 — Carregando o CSV com read_csv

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

### Slide 22 — Primeiro olhar nos dados

- **`df.head()`** — Mostra as primeiras linhas da tabela.
- **`df.info()`** — Lista colunas, tipos e valores não nulos.
- **`df.describe()`** — Resumo estatístico das colunas numéricas.
- Escreva em uma frase: o que esses comandos mostraram sobre o conjunto?

> **Notas do professor:** Pedir que cada estudante rode os três comandos e descreva em uma frase o que viu.

### Slide 23 — Selecionando colunas e linhas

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

### Slide 24 — Filtrando linhas por condição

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

### Slide 25 — Agrupando com groupby

```python
df.groupby("municipio")["preco_kg"].mean()

df.groupby("especie")["peso_kg"].max()
```

1. Agrupar: groupby("municipio")
2. Escolher a coluna: ["preco_kg"]
3. Resumir: mean(), max(), count()

- **Pergunta** — Qual é o preço médio por kg em cada município?

> **Notas do professor:** groupby separa por grupo e calcula um resumo de cada um.

### Slide 26 — Três perguntas para responder com o pandas

1. **Quantos registros e colunas tem o conjunto?** — Pista: df.shape
2. **Quais tambaquis pesam mais de 3 kg?** — Pista: filtro com duas condições
3. **Qual é o preço médio por kg em cada município?** — Pista: groupby + mean()

> **Notas do professor:** Prática guiada de 30 minutos: os estudantes respondem às três perguntas no notebook.

### Slide 27 — Projeto – Fase 2: dicionário de dados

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

### Slide 28 — Qual variável vamos prever?

- **`peso_kg`** — Peso do peixe — Depende da espécie e do comprimento.
- **`preco_kg`** — Preço por kg — Depende da espécie, do município e do peso.
- Escolham uma e registrem por quê.

> **Notas do professor:** A equipe decide e registra a justificativa no diário do projeto.

### Slide 29 — Mini-desafio individual

- Em um notebook, carregue o CSV com read_csv
- Responda a 3 perguntas usando filtro e groupby
- Escreva uma frase de resposta para cada uma
- Envie pelo Classroom ou pela pasta compartilhada
- **15** — minutos — Individual

> **Notas do professor:** 15 minutos. Envio pelo Classroom ou pasta compartilhada.

### Slide 30 — Fechamento e atividade avaliativa

- **Atividade avaliativa** — Formativa: mini-desafio individual com pandas e dicionário de dados da equipe.
- Leitura correta do CSV
- Filtros e agrupamentos corretos
- Dicionário de dados completo e coerente com as colunas
- **Persistência** — Erro faz parte. Leia a mensagem, ache a linha e tente de novo.
- **Próxima aula** — Exploração e visualização de dados: qualidade, faltantes e gráficos (AV1).

> **Notas do professor:** Reforçar autonomia e persistência. Próxima aula: exploração e visualização, com a AV1.
