# 02. Manipulação, limpeza e filtragem de dados com Pandas

!!! info "Para quem é este capítulo"
    Para trainees que já conhecem o básico de Python (variáveis, listas, dicionários e funções) e vão
    trabalhar pela primeira vez com bases de dados tabulares.

    **Tempo estimado:** 4 h (leitura, prática e desafio).

**Ao final, você será capaz de:**

- carregar arquivos tabulares, como CSV, em um `DataFrame` e inspecioná-los;
- identificar valores ausentes e registros duplicados;
- escolher e justificar uma estratégia de tratamento para cada problema;
- filtrar, selecionar, ordenar e agrupar dados;
- criar novas colunas a partir das existentes;
- aplicar boas práticas de rastreabilidade ao tratar uma base.

!!! tip "Antes de começar: preparação do ambiente"
    Prepare o ambiente com o `uv` (veja [Ambientes virtuais Python e uv](https://pijunior-ufmg.github.io/pi-lib/tools/python-uv/)), dentro da pasta do seu módulo:

    ```bash
    uv add pandas
    uv add --dev ipykernel
    ```

    Faça os exemplos em um **notebook Jupyter**, no VS Code. Nunca usou, ou só conhece o Colab? Siga o guia
    [Notebooks Jupyter: do Colab ao VS Code](https://pijunior-ufmg.github.io/pi-lib/tools/jupyter-notebook/).

    No trainee trabalhamos com **CSV**; se precisar ler planilhas `.xlsx`, instale também o `openpyxl` (`uv add
    openpyxl`) e use a mesma lógica de `read_*`.

---

## 1. Apresentação

A qualidade de uma análise depende diretamente da **qualidade dos dados** utilizados.

Em projetos empresariais, é comum receber bases que apresentam informações duplicadas, campos vazios,
formatos inconsistentes, erros de digitação ou registros que não correspondem ao período analisado.
Esses problemas podem comprometer indicadores, gráficos e conclusões. Por isso, antes de realizar qualquer
análise, é necessário compreender como **inspecionar, organizar e preparar** os dados.

Neste capítulo, será apresentada a biblioteca **Pandas**, uma das principais ferramentas para manipulação de
dados em Python. A documentação oficial apresenta recursos para leitura, seleção, filtragem, agrupamento,
transformação e tratamento de dados tabulares.

---

## 2. Conhecendo o Pandas

Pandas é uma biblioteca Python desenvolvida para facilitar a manipulação e a análise de dados estruturados.
Sua utilização é especialmente comum quando trabalhamos com:

- arquivos CSV;
- planilhas (`.xlsx`, com a biblioteca `openpyxl`);
- tabelas de bancos de dados;
- arquivos JSON;
- conjuntos de dados organizados em linhas e colunas.

Para utilizar a biblioteca, precisamos importá-la:

```python
import pandas as pd
```

A expressão `pd` é um apelido convencional, utilizado para facilitar a escrita dos comandos.

### 2.1 Series

Uma `Series` representa uma sequência **unidimensional** de dados, semelhante a uma coluna de uma tabela.

```python
import pandas as pd

vendas = pd.Series([1500, 2200, 1800, 3000])
print(vendas)
```

### 2.2 DataFrame

Um `DataFrame` representa uma estrutura **bidimensional**, composta por linhas e colunas.

```python
dados = {
    "Produto": ["Notebook", "Mouse", "Teclado"],
    "Vendas": [15, 80, 45],
    "Faturamento": [45000, 4000, 6750],
}

df = pd.DataFrame(dados)
df
```

O `DataFrame` será a estrutura mais utilizada durante os laboratórios deste módulo.

---

## 3. Importação de dados

Uma das primeiras atividades de um projeto é carregar os dados para o ambiente de análise.

Para arquivos CSV:

```python
df = pd.read_csv("data/vendas.csv")
```

No trainee usamos **CSV** como formato padrão. Se o cliente enviar uma planilha `.xlsx`, o processo é o
mesmo: a biblioteca `openpyxl` habilita a leitura, mas o foco é a **lógica de trabalhar com dados** (inspeção,
limpeza e transformação), não o formato do arquivo.

É importante verificar se o arquivo foi carregado corretamente:

```python
df.head()
```

O método `head()` apresenta as **primeiras cinco linhas** por padrão. Outros comandos úteis:

```python
df.tail()       # Últimas cinco linhas
df.shape        # Quantidade de linhas e colunas
df.columns      # Nomes das colunas
df.dtypes       # Tipos de dados
df.info()       # Informações gerais
df.describe()   # Estatísticas descritivas
```

Esses comandos permitem realizar uma **primeira inspeção** da base antes de iniciar qualquer transformação.

---

## 4. Identificação de problemas na base

Imagine que uma empresa disponibilizou os seguintes registros:

```python
dados = {
    "Cliente": ["Ana", "Carlos", "Mariana", "Ana", "Pedro"],
    "Produto": ["Notebook", "Mouse", "Teclado", "Notebook", "Monitor"],
    "Quantidade": [1, 3, 2, 1, None],
    "Valor": [3500, 150, 250, 3500, 1200],
    "Regiao": ["Sul", "Sudeste", "Norte", "Sul", None],
}

df = pd.DataFrame(dados)
```

A base contém informações comerciais, mas apresenta alguns problemas:

- um **registro duplicado** (a venda de Ana aparece duas vezes);
- um **valor ausente** na quantidade;
- uma **região não informada**;
- informações que precisam ser verificadas antes de uma análise.

Uma primeira inspeção pode ser realizada com:

```python
df.info()
df.isnull().sum()
```

O segundo comando contabiliza os valores ausentes de **cada coluna**. Essa etapa é fundamental porque
permite identificar quais variáveis precisam de atenção.

---

## 5. Tratamento de valores ausentes

Valores ausentes podem surgir por falhas de preenchimento, problemas de integração entre sistemas ou
ausência de informações no momento da coleta. No Pandas, podemos identificá-los e contabilizá-los:

```python
df.isnull()         # True onde o valor está ausente
df.isnull().sum()   # Quantidade de ausentes por coluna
```

Existem diferentes estratégias de tratamento.

### 5.1 Remoção de registros

```python
df_sem_nulos = df.dropna()
```

Remove as linhas que apresentam valores ausentes. Entretanto, a remoção indiscriminada pode **eliminar
informações importantes e introduzir distorções**.

### 5.2 Substituição por um valor definido

```python
df["Quantidade"] = df["Quantidade"].fillna(0)
```

Nesse exemplo, os valores ausentes são substituídos por zero. Essa escolha só é adequada quando **zero
representa corretamente a situação observada**. Se a quantidade não foi informada, por exemplo, assumir que
ela é zero pode gerar uma interpretação equivocada.

### 5.3 Substituição pela média ou mediana

```python
mediana = df["Quantidade"].median()
df["Quantidade"] = df["Quantidade"].fillna(mediana)
```

Essa estratégia pode ser utilizada em determinadas situações, mas precisa considerar a distribuição dos
dados e a origem dos valores ausentes.

!!! tip "Não existe solução universal"
    O trainee deve compreender que o tratamento depende **do significado da variável e do contexto
    empresarial**. Sempre registre qual estratégia foi usada e por quê.

---

## 6. Identificação e remoção de duplicatas

Registros duplicados podem causar problemas em indicadores e análises. Imagine que uma venda foi registrada
duas vezes: se ambos os registros forem contabilizados, o faturamento será **superestimado**.

```python
df.duplicated()                    # Marca cada linha (True se repetir uma anterior)
df.duplicated().sum()              # Conta as duplicatas
df = df.drop_duplicates()          # Remove as duplicatas
```

Também é possível verificar duplicatas considerando apenas determinadas colunas:

```python
df.duplicated(subset=["Cliente", "Produto"])
```

!!! warning "Cuidado ao remover"
    Dois registros com o mesmo cliente e produto **não são necessariamente duplicados**: podem representar
    compras distintas. Antes da remoção, compreenda **o que identifica unicamente cada registro**
    (por exemplo, um número de pedido).

---

## 7. Filtragem de dados

Em uma análise empresarial, frequentemente não precisamos trabalhar com todos os registros disponíveis.
Podemos selecionar apenas informações relevantes para responder a determinada pergunta.

Vendas superiores a R$ 1.000:

```python
vendas_altas = df[df["Valor"] > 1000]
```

Registros de determinada região:

```python
vendas_sul = df[df["Regiao"] == "Sul"]
```

Combinando condições:

```python
filtro = df[
    (df["Valor"] > 1000) &
    (df["Regiao"] == "Sul")
]
```

Os principais operadores são:

| Operador | Significado |
|----------|-------------|
| `==` | Igualdade |
| `!=` | Diferença |
| `>` | Maior que |
| `<` | Menor que |
| `>=` | Maior ou igual |
| `<=` | Menor ou igual |
| `&` | E lógico |
| \| | Ou lógico |

!!! warning "Use parênteses"
    Ao combinar condições, coloque **cada condição entre parênteses**. Sem eles, o Pandas devolve um erro.

---

## 8. Seleção de colunas e ordenação

Podemos selecionar apenas as colunas necessárias:

```python
df[["Cliente", "Produto", "Valor"]]
```

Também podemos ordenar os registros:

```python
df.sort_values(
    by="Valor",
    ascending=False,
)
```

Esse comando apresenta as vendas em **ordem decrescente de valor**. A ordenação pode facilitar a
identificação de maiores vendas, menores resultados e possíveis comportamentos atípicos.

---

## 9. Agrupamento de informações

Uma operação particularmente importante em projetos empresariais é o **agrupamento**. O método `groupby()`
permite organizar registros por categorias e calcular estatísticas para cada grupo.

```python
vendas_por_regiao = (
    df.groupby("Regiao")["Valor"]
      .sum()
)

vendas_por_regiao
```

O resultado apresenta o faturamento total de cada região. Também podemos calcular médias:

```python
media_por_regiao = (
    df.groupby("Regiao")["Valor"]
      .mean()
)
```

Ou realizar múltiplas agregações:

```python
resumo = (
    df.groupby("Regiao")["Valor"]
      .agg(["sum", "mean", "count"])
)
```

Esse recurso é especialmente útil para **construir indicadores** e preparar informações para dashboards.

!!! note "Registros sem região"
    Por padrão, o `groupby()` **descarta** as linhas em que a coluna de agrupamento está ausente. Se você
    precisar contar esses registros, use `groupby("Regiao", dropna=False)`.

---

## 10. Criação de novas variáveis

Durante uma análise, pode ser necessário criar novas colunas a partir das informações existentes.
Imagine que temos quantidade e preço unitário:

```python
df["Faturamento"] = (
    df["Quantidade"] * df["Valor"]
)
```

Podemos também criar categorias:

```python
df["Classificacao"] = df["Faturamento"].apply(
    lambda x: "Alto" if x >= 1000 else "Baixo"
)
```

A criação de novas variáveis permite **adaptar a base às perguntas** que precisam ser respondidas.

---

## 11. Boas práticas na manipulação de dados

Durante um projeto da Pi Júnior, algumas práticas devem ser observadas:

1. Nunca modificar a base original sem preservar uma cópia.
2. Verificar os tipos de dados antes de realizar cálculos.
3. Documentar as transformações realizadas.
4. Justificar a remoção ou substituição de registros.
5. Conferir se as operações produziram os resultados esperados.
6. Evitar excluir informações apenas porque parecem inconsistentes.
7. Preservar a rastreabilidade do processo de tratamento.

Um exemplo de preservação da base original:

```python
df_original = df.copy()
df_tratado = df.copy()
```

Essa separação facilita a comparação entre os dados recebidos e os dados preparados.

---

## 12. Aplicação empresarial

Considere que uma empresa contratou a Pi Júnior para desenvolver um **dashboard comercial**. Antes da
construção do dashboard, será necessário verificar:

- se os registros estão completos;
- se existem vendas duplicadas;
- se os valores monetários estão corretos;
- se as datas possuem formatos consistentes;
- se os produtos estão classificados adequadamente;
- se os indicadores podem ser calculados sem distorções.

A etapa de tratamento é essencial porque **erros na base são reproduzidos em todas as visualizações e
relatórios posteriores**.

---

## 13. Desafio: preparação de uma base comercial

Uma empresa disponibilizou um arquivo contendo registros de vendas, mas a base apresenta inconsistências.
A base de trabalho é a mesma do capítulo 01,
[`data/vendas.csv`](https://github.com/Pijunior-TRAINEE/trainee-dados/blob/main/data/vendas.csv). A base tratada que você
gerar aqui será usada nos capítulos 03 e 04.

**O trainee deverá:**

1. Importar o arquivo utilizando Pandas.
2. Apresentar as primeiras linhas.
3. Verificar os tipos de dados.
4. Identificar valores ausentes.
5. Verificar registros duplicados.
6. Justificar o tratamento aplicado aos valores ausentes.
7. Realizar a limpeza necessária.
8. Criar uma coluna de faturamento.
9. Agrupar os resultados por região.
10. Exportar a base tratada como `entregaveis/vendas_tratadas.csv`.

Exemplo de exportação:

```python
df_tratado.to_csv(
    "entregaveis/vendas_tratadas.csv",
    index=False,
)
```

??? tip "Pista: a coluna `Valor` não vira número"
    Há valores como `R$ 3500` e `150,00`, guardados como texto. Padronize antes de converter:

    ```python
    df["Valor"] = (
        df["Valor"].astype(str)
        .str.replace("R$", "", regex=False)
        .str.replace(",", ".", regex=False)
        .str.strip()
        .astype(float)
    )
    ```

??? tip "Pista: a mesma venda aparece duas vezes?"
    Nem toda linha parecida é duplicata. Compare **todas** as colunas, inclusive a data, antes de remover.

!!! success "Entregável esperado"
    Um **notebook Jupyter (`.ipynb`)** que **você cria do zero** — não há notebook pronto para baixar. Ele deve
    conter os códigos utilizados, as justificativas das transformações e uma breve explicação sobre como a
    qualidade dos dados influencia a confiabilidade de um dashboard empresarial.

    Salve em `entregas/<seu-nome>/dados/modulo-02/src/` e a base tratada em `entregaveis/`. Veja
    [como entregar](index.md#como-entregar).

---

## 14. Checklist

Marque o que você já consegue fazer:

- [ ] Importo um arquivo tabular (CSV) e confiro se foi carregado corretamente (`head`, `shape`, `dtypes`, `info`).
- [ ] Identifico valores ausentes com `isnull().sum()`.
- [ ] Escolho uma estratégia para os ausentes e **justifico** a escolha.
- [ ] Identifico duplicatas sabendo o que identifica unicamente cada registro.
- [ ] Filtro dados combinando condições com `&` e `|` entre parênteses.
- [ ] Agrupo dados com `groupby()` e calculo soma, média e contagem.
- [ ] Crio novas colunas a partir das existentes.
- [ ] Preservo a base original e documento as transformações.

---

## Referências

| Recurso | Tipo | Idioma | Para quê |
|---------|------|--------|----------|
| [pandas: User Guide](https://pandas.pydata.org/docs/user_guide/) | Documentação oficial | en | Estruturas de dados, leitura de arquivos, seleção, valores ausentes, duplicatas e agrupamentos. Comece pelo guia **10 minutes to pandas**. |
| [Harvard CS109: Data Science](https://github.com/cs109) | Curso universitário (materiais abertos) | en | Organização do fluxo de preparação de dados em projetos de Ciência de Dados. |

*Links verificados em: [06/12/2026]*

**Capítulo anterior:** [01. Do problema aos dados](01-introducao.md)
**Próximo capítulo:** [03. Gráficos e medidas](03-visualizacao.md)
