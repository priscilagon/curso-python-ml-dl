# Aula 01 — Slides: Abertura, IA, Machine Learning e Deep Learning

> Conteúdo dos 30 slides e das notas do professor (Aula 01, 12/12/2026).

### Slide 1 — Aula 01 • 12/12/2026

- Abertura: IA, Machine Learning e Deep Learning
- Ambiente Python e primeiros programas
- Fundamentos de IA Aplicada • Projeto integrador “Pescado Inteligente”
- Profa. Priscila Gonçalves

> **Notas do professor:** Abertura (1 min). Apresentar o tema da aula e o projeto integrador.

### Slide 2 — Roteiro da aula: 120 minutos

- **0h00** — Acolhida e contrato pedagógico — 15 min
- **0h15** — Diagnóstico inicial — 15 min
- **0h30** — Exposição: o que é IA? — 30 min
- **1h00** — Pausa ativa — 10 min
- **1h10** — Prática guiada no Colab — 35 min
- **1h45** — Fechamento e Fase 1 — 15 min
- Atividade avaliativa: quiz diagnóstico + script da calculadora de venda de pescado.

> **Notas do professor:** Mostrar a sequência dos seis momentos e os tempos. Os tempos somam 120 minutos.

### Slide 3 — O que vamos aprender hoje

- **Habilidade técnica** — Diferenciar IA, Machine Learning e Deep Learning e escrever os primeiros programas em Python no Google Colab.
- **Objetos de conhecimento** — IA × ML × DL; classificação e regressão; Jupyter/Colab; variáveis, tipos (int, float, str, bool), operadores, print() e input().
- **Aspecto socioemocional** — Colaboração e ética no uso de dados e de ferramentas de IA, a partir do contrato pedagógico.

> **Notas do professor:** Ler a habilidade técnica e o aspecto socioemocional. Dizer que ao final todos terão escrito os primeiros programas em Python.

### Slide 4 — PARTE 1

- Acolhida e diagnóstico
- Contrato pedagógico, combinados da turma e quiz inicial

> **Notas do professor:** Início da parte 1 (30 minutos no total).

### Slide 5 — Contrato pedagógico: como será o componente

- **10** — encontros de 2 horas
- **20h** — de carga horária
- **4** — avaliações (AV1 a AV4)
- **1** — projeto integrador
- Ementa: Python, estatística, Machine Learning e Deep Learning aplicados ao projeto “Pescado Inteligente”, com dados do Mercado Adolpho Lisboa.

> **Notas do professor:** Apresentar a ementa: Python, estatística, ML e DL aplicados ao projeto Pescado Inteligente.

### Slide 6 — Trilha dos 10 encontros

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

### Slide 7 — Como seremos avaliados

- **Diagnóstica** — Aula 1 — Quiz inicial, sem nota
- **AV1** — Aula 3 — Notebook de exploração (individual)
- **AV2** — Aula 5 — Relatório estatístico (individual)
- **AV3** — Aula 8 — Comparação de modelos (equipe)
- **AV4** — Aula 10 — Apresentação final (equipe)

> **Notas do professor:** Diagnóstica não vale nota. AV1 a AV4 seguem as regras do PPC e da instituição.

### Slide 8 — Combinados da turma (construção coletiva)

1. **Respeito** — Ouvir os colegas e pedir a palavra.
2. **Colaboração** — Dividir tarefas e ajudar quem travou.
3. **Uso responsável de dados** — Citar a fonte e não expor dados pessoais.
4. **Uso responsável de IA** — Usar para aprender e entender o que ela entrega.

- O que mais a turma quer combinar?

> **Notas do professor:** Pedir sugestões à turma e registrar no quadro. Esses combinados valem para todo o componente.

### Slide 9 — Diagnóstico inicial: quiz

- Formulário online, no celular ou no computador
- Quatro blocos: lógica, Python básico, estatística e noções de IA
- Responda sozinho(a), sem consulta
- Serve para calibrar o ritmo e identificar quem precisa de reforço
- **15** — minutos — Não vale nota

> **Notas do professor:** Enviar o link do formulário. 15 minutos. Não vale nota.

### Slide 10 — Exemplos de questões do quiz

- **Lógica** — Qual é o próximo número: 2, 4, 8, 16, ?
- **Python básico** — O que o código print(3 + 2 \* 2) mostra?
- **Estatística** — Qual é a média de 2, 4 e 6?
- **Noções de IA** — Um filtro de spam é um exemplo de IA? Por quê?

> **Notas do professor:** Não resolver agora. São apenas exemplos do tipo de pergunta.

### Slide 11 — PARTE 2

- O que é IA?
- Exposição dialogada e o projeto Pescado Inteligente

> **Notas do professor:** Início da exposição (30 minutos).

### Slide 12 — IA perto de nós

- **1** — Filtro de spam — O e-mail chega e o sistema decide se é spam ou não.
- **2** — Nível do Rio Negro — Dados de medições passadas ajudam a estimar a cota nos próximos dias.
- **3** — Espécie por foto — Um programa reconhece o peixe em uma imagem.
- Onde você já usou IA hoje?

> **Notas do professor:** Partir de exemplos próximos e perguntar à turma onde já usou IA hoje.

### Slide 13 — IA ⊃ ML ⊃ DL

- IA
- ML
- DL
- **Inteligência Artificial** — Sistemas que fazem tarefas que parecem exigir inteligência humana. — Machine Learning — Aprende padrões a partir de dados, sem regras escritas à mão. — Deep Learning — ML com redes neurais de muitas camadas.

> **Notas do professor:** Três círculos encaixados: o Deep Learning está dentro do Machine Learning, que está dentro da IA.

### Slide 14 — Machine Learning aprende com exemplos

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

### Slide 15 — Deep Learning: redes neurais em camadas

- Entrada
- Camadas escondidas
- Saída
- Cada neurônio recebe números, multiplica por pesos e passa adiante
- Muitas camadas: por isso “profundo”
- Aprende ajustando os pesos com exemplos
- Vamos construir uma na aula 9

> **Notas do professor:** Apresentar a ideia sem matemática. A rede será construída na aula 9.

### Slide 16 — Dois tipos de problema: classificação e regressão

- **Classificação** — Prevê uma categoria
- Qual é a espécie do peixe?
- O lote está próprio para venda? Sim ou não
- **Regressão** — Prevê um número
- Qual é o peso (kg) do peixe?
- Qual é o preço por kg?
- A resposta é uma categoria ou um número?

> **Notas do professor:** Pergunta-chave: a resposta é uma categoria ou um número?

### Slide 17 — Atividade em equipe: classificando problemas

- Cada equipe recebe os cartões com situações-problema
- Decidam: classificação ou regressão?
- Qual seria a resposta que o modelo devolve?
- Defendam duas respostas para a turma

1. Recomendar um vídeo
2. Prever a cota do Rio Negro amanhã (em metros)
3. Identificar boto ou tucuxi em uma foto
4. Estimar o preço do tambaqui

> **Notas do professor:** Distribuir os cartões impressos. Cada equipe defende duas respostas para a turma.

### Slide 18 — Ciclo de um projeto de dados

- **1** — Definir o problema
- **2** — Coletar dados
- **3** — Explorar e limpar
- **4** — Modelar
- **5** — Avaliar
- **6** — Comunicar
- **Hoje: passo 1, definir o problema** — Cada passo vira uma ou mais aulas do componente.

> **Notas do professor:** Hoje estamos no passo 1. O ciclo organiza todas as aulas.

### Slide 19 — Projeto integrador: Pescado Inteligente

- **Usar dados do Mercado Adolpho Lisboa (conjunto simulado) para prever peso e preço e classificar espécies.** — Equipes de 3 a 4 estudantes, em 5 fases ao longo dos 10 encontros.

1. Prever o peso (kg) a partir do comprimento
2. Prever o preço por kg
3. Classificar a espécie pelas medidas

> **Notas do professor:** Apresentar o projeto: dados do Mercado Adolpho Lisboa em conjunto simulado.

### Slide 20 — Os dados: Mercado Adolpho Lisboa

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

### Slide 21 — As 5 fases do projeto

- **1** — Fase 1 — Definição do problema — Aula 1
- **2** — Fase 2 — Dados e exploração — Aulas 2 e 3
- **3** — Fase 3 — Estatística — Aulas 4 e 5
- **4** — Fase 4 — Modelagem e avaliação — Aulas 6 a 8
- **5** — Fase 5 — Deep Learning e comunicação — Aulas 9 e 10
- Hoje: Fase 1

> **Notas do professor:** Hoje começamos a Fase 1.

### Slide 22 — Pausa ativa

- 10 minutos: alongamento e hidratação
- 10

> **Notas do professor:** Pausa de 10 minutos (1h00 a 1h10).

### Slide 23 — Nosso ambiente: Jupyter e Google Colab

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

### Slide 24 — Variáveis e tipos de dados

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

### Slide 25 — Operadores aritméticos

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

### Slide 26 — Entrada e saída: print() e input()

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

### Slide 27 — Prática guiada: calculadora de venda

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

### Slide 28 — Desafio: total de uma compra com três espécies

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

### Slide 29 — Fase 1: formando as equipes e o problema

1. **Equipes** — Formem grupos de 3 a 4 estudantes
2. **Pergunta** — Que pergunta o Pescado Inteligente vai responder?
3. **Rascunho** — Escrevam o problema em duas frases

- Ideias de pergunta
- Qual o peso esperado de um tambaqui de 60 cm?
- Qual espécie é esta, pelas medidas?
- Quanto custa o kg de cada espécie?

> **Notas do professor:** Formar equipes de 3 a 4. Cada equipe escreve um primeiro rascunho da pergunta do projeto.

### Slide 30 — Fechamento e atividade avaliativa

- **Atividade avaliativa** — Diagnóstica e formativa: quiz diagnóstico + script da calculadora de venda de pescado.
- Participação
- Script executa sem erro
- Uso correto de variáveis, tipos e operadores
- Clareza do rascunho do problema
- **Bilhete de saída** — O que ainda não ficou claro?
- **Próxima aula** — Python para dados: listas, dicionários, laços, funções e pandas.

> **Notas do professor:** Aplicar o bilhete de saída e entregar o script. Próxima aula: Python para dados.
