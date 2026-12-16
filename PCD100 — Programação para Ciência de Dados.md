# PCD100 — Programação para Ciência de Dados

**Carga horária:** 24 horas  
**Instituição:** PUC Minas Virtual (Especialização em Inteligência Artificial e Aprendizado de Máquina)  
**Docente:** Prof. Rodrigo Richard Gomes

---

## Ementa e Tópicos Estudados

### Unidade 1 — Fundamentos de Python
* **Sintaxe e Tipos Primitivos:** variáveis, tipagem dinâmica, strings e operadores aritméticos, relacionais e lógicos.
* **Estruturas de Controle:** condicionais (`if`, `elif`, `else`), tabelas verdade e laços de repetição (`for`, `while`).
* **Funções e Programação Funcional:** definição de funções, funções anônimas (`lambda`) e manipulação funcional com `map()`, `filter()`, `reduce()` e `zip()`.
* **Estruturas de Dados Nativas:** listas, tuplas, conjuntos (`set`) e dicionários (`dict`).

### Unidade 2 — Vetorização e Computação Numérica com NumPy
* **Arrays Multidimensionais (`ndarray`):** criação, inicialização e verificação de propriedades (`shape`, `dtype`, `ndim`, `size`).
* **Indexação e Fatiamento:** acesso posicional, *slicing* e filtros booleanos.
* **Manipulação e Desempenho:** operações vetorizadas, *broadcasting* e comparação de performance entre listas nativas e arrays NumPy.

### Unidade 3 — Manipulação e Análise de Dados com Pandas
* **Estruturas de Dados:** criação e operação com `Series` e `DataFrame`.
* **Ingestão e Tratamento:** leitura de arquivos tabulares (`.csv` e `.xlsx`), inspeção, filtragem e limpeza básica de dados.

### Unidade 4 — Ambiente de Desenvolvimento
* **Fluxo de Trabalho:** execução de notebooks Python e gerenciamento de ambientes no Google Colab e Jupyter Notebook.

---

## Práticas e Implementações Autorais

> Espaço destinado aos notebooks e scripts desenvolvidos por mim durante a disciplina para consolidação dos conceitos.

* **Lógica e Estruturas Condicionais:**
  * [`calculo_imc.ipynb`](./praticas/calculo_imc.ipynb) — Cálculo e classificação do Índice de Massa Corporal (IMC).
  * [`classificacao_triangulos.ipynb`](./praticas/classificacao_triangulos.ipynb) — Validação geométrica e classificação de triângulos quanto aos lados.
* **Estruturas de Dados e Programação Funcional:**
  * [`manipulacao_colecoes.ipynb`](./praticas/manipulacao_colecoes.ipynb) — Exercícios práticos com listas, dicionários, *comprehensions* e funções `map`/`filter`/`reduce`.
* **Análise Numérica e Tabular:**
  * [`benchmark_numpy.ipynb`](./praticas/benchmark_numpy.ipynb) — Comparativo de tempo de execução entre operações iterativas em Python puro e operações vetorizadas no NumPy.
  * [`exploracao_dados_pandas.ipynb`](./praticas/exploracao_dados_pandas.ipynb) — Exploração, filtragem e estatísticas descritivas com Pandas utilizando bases públicas.
