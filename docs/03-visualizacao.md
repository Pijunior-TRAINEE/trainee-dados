# 03. Gráficos e medidas

!!! info "Para quem é este capítulo"
    Para trainees que já carregam e preparam dados com Pandas ([capítulo 02](02-pandas.md)) e agora precisam **entender** e
    **comunicar** o que encontraram.

    **Tempo estimado:** 4 h (leitura, prática e desafio).

**Ao final, você será capaz de:**

- escolher o tipo de gráfico adequado a cada pergunta;
- construir gráficos com Matplotlib e Seaborn;
- descrever uma distribuição com média, mediana e desvio-padrão;
- comparar grupos com taxas, deixando claro o denominador e o tamanho de cada grupo;
- interpretar um resultado sem confundir associação com causa.

!!! tip "Antes de começar: preparação do ambiente"
    ```bash
    uv add pandas matplotlib seaborn
    uv add --dev ipykernel
    ```

    Os exemplos usam a base tratada do capítulo 02. Copie `vendas_tratadas.csv` para a pasta `data/` do seu módulo 03:

    ```python
    import matplotlib.pyplot as plt
    import pandas as pd
    import seaborn as sns

    df = pd.read_csv("data/vendas_tratadas.csv", parse_dates=["Data"])
    ```

    Se o notebook estiver em `src/`, o caminho é `../data/vendas_tratadas.csv`. Dúvidas com kernel ou caminhos? Veja
    [Notebooks Jupyter](https://pijunior-ufmg.github.io/pi-lib/tools/jupyter-notebook/#7-problemas-comuns).

---

## 1. Comece pela pergunta

Um dos erros mais comuns é escolher um gráfico **apenas pela aparência**. Escreva a pergunta primeiro; ela indica o gráfico.

| Tipo de gráfico | Finalidade | Exemplo empresarial |
|-----------------|------------|---------------------|
| Barras | Comparar categorias. | Faturamento por produto. |
| Linhas | Observar mudanças ao longo do tempo. | Evolução mensal das vendas. |
| Dispersão | Investigar relações entre variáveis. | Quantidade vendida e faturamento. |
| Histograma | Observar a distribuição de uma variável. | Distribuição do valor das vendas. |
| Boxplot | Comparar distribuições e identificar possíveis valores atípicos. | Distribuição de vendas por região. |
| Setores | Mostrar participação em um total. | Participação percentual das categorias. |

---

## 2. Comparar e acompanhar: barras e linhas

O **Matplotlib** controla cada elemento do gráfico. Barras comparam categorias:

```python
por_produto = df.groupby("Produto")["Faturamento"].sum().sort_values()

plt.figure(figsize=(8, 5))
plt.barh(por_produto.index, por_produto.values)
plt.title("Faturamento por produto")
plt.xlabel("Faturamento (R$)")
plt.tight_layout()
plt.show()
```

Linhas mostram a evolução no tempo:

```python
por_mes = df.groupby(df["Data"].dt.strftime("%Y-%m"))["Faturamento"].sum()

plt.figure(figsize=(10, 5))
plt.plot(por_mes.index, por_mes.values, marker="o")
plt.title("Evolução do faturamento")
plt.xlabel("Mês")
plt.ylabel("Faturamento (R$)")
plt.grid(True)
plt.show()
```

**Título, eixos e unidades** são essenciais para evitar ambiguidades. Confira também se o último mês está completo: um mês pela
metade parece uma queda.

---

## 3. Entender como os valores se espalham

Antes de resumir uma coluna em um número, veja como ela se distribui. O **Seaborn**, construído sobre o Matplotlib, facilita esses
gráficos.

```python
sns.histplot(data=df, x="Faturamento", bins=15)
plt.title("Distribuição do valor das vendas")
plt.xlabel("Valor da venda (R$)")
plt.ylabel("Quantidade de vendas")
plt.show()
```

A distribuição mostra onde os valores se concentram, o quanto se espalham e se há valores extremos. É comum a maioria das
compras ter valor baixo e poucas terem valor muito alto: a distribuição é **assimétrica**.

### Média, mediana e desvio-padrão

| Medida | O que é | Cuidado |
|---|---|---|
| **Média** | Soma dos valores dividida pela quantidade | Poucos valores extremos a deslocam |
| **Mediana** | Valor central da sequência ordenada | Não mostra o peso dos valores altos no total |
| **Desvio-padrão** | Quanto os valores se afastam da média | Também é afetado por extremos |

```python
valores = pd.Series([80, 95, 100, 110, 120, 130, 2500])

print("Média:", round(valores.mean(), 1))      # 447.9
print("Mediana:", valores.median())            # 110.0
print("Desvio-padrão:", round(valores.std(), 1))
```

!!! tip "Ticket médio pode enganar"
    Uma única venda de R$ 2.500 levou a média a R$ 448, valor que nenhum cliente típico pagou. Nesse cenário, a **mediana**
    representa melhor o comportamento comum. Apresente as duas.

---

## 4. Comparar grupos com justiça

### Taxa sobre o quê?

Uma taxa só faz sentido com o **denominador** explícito. Imagine uma campanha com 100 contatos, 20 propostas enviadas e 5
projetos fechados:

| Taxa de fechamento | Conta | O que responde |
|---|---|---|
| Sobre os contatos | 5 de 100 = 5% | Quanto rende abordar alguém? |
| Sobre as propostas | 5 de 20 = 25% | Quanto rende enviar uma proposta? |

As duas estão certas e respondem a **perguntas diferentes**. Escreva sempre sobre o que a taxa foi calculada.

### O grupo é grande o bastante?

| Canal | Contatos | Fechamentos | Taxa |
|---|---|---|---|
| Evento | 4 | 2 | 50% |
| Site | 200 | 40 | 20% |

O evento parece melhor, mas um único fechamento a menos derrubaria a taxa para 25%. **Em grupos pequenos, o acaso pesa muito.**
Mostre o tamanho de cada grupo ao lado da taxa e evite decidir com base em poucos casos.

### Quem ficou de fora?

Uma empresa quer saber a satisfação de **todos** os clientes, mas pesquisa só quem foi a um evento promocional. Esse grupo pode
ser diferente dos demais. É o **viés de seleção**, e aumentar a amostra não o corrige.

!!! info "Para aprofundar, quando um projeto pedir"
    Na Pi lib: [Amostragem](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/dados/amostragem/),
    [Intervalos de confiança](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/dados/intervalos-de-confianca/),
    [Testes de hipótese](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/dados/testes-de-hipotese/) e
    [Probabilidade](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/dados/probabilidade/). Não são necessários para esta trilha.

---

## 5. Procurar relações: dispersão

```python
sns.scatterplot(data=df, x="Quantidade", y="Faturamento")
plt.title("Quantidade e faturamento por venda")
plt.xlabel("Quantidade (unidades)")
plt.ylabel("Faturamento (R$)")
plt.show()
```

!!! warning "Associação não é causa"
    Uma associação observada **não demonstra, por si só**, que uma variável causa alterações na outra.

---

## 6. Interpretar o que o gráfico mostra

Considere um gráfico de faturamento mensal que cresce entre janeiro e junho.

!!! failure "Interpretação superficial"
    "O faturamento aumentou ao longo do período."

!!! success "Interpretação mais adequada"
    "O faturamento cresceu no período analisado, com maior valor em maio. Seria necessário investigar sazonalidade, campanhas
    comerciais e mudanças na quantidade de vendas para compreender as possíveis razões."

A segunda **diferencia o padrão observado de uma explicação ainda não comprovada**.

Antes de mostrar um gráfico a alguém, confira:

- **Clareza:** comunica uma mensagem compreensível.
- **Precisão:** escalas e proporções não distorcem o resultado.
- **Contexto:** título, unidade e período estão identificados.
- **Simplicidade:** não há enfeite desnecessário.
- **Acessibilidade:** a informação não depende só das cores.

---

## 7. Desafio: responder às suas perguntas

Volte às **três perguntas** que você escreveu no capítulo 01 e responda a elas com `vendas_tratadas.csv`.

**O que fazer:**

1. Para cada pergunta, escolha e construa o gráfico adequado.
2. Construa também um **histograma** do valor das vendas e compare média e mediana. Qual você mostraria ao cliente?
3. Compare as regiões usando o faturamento **e** a quantidade de vendas de cada uma. A conclusão muda?

Para **cada gráfico**, responda em duas a quatro frases:

- Qual pergunta ele responde?
- Qual padrão pode ser observado?
- O que **não** dá para concluir só com ele?

Por fim, escolha até **quatro indicadores** que o gestor deveria ver toda semana. Eles serão a base do painel do próximo capítulo.

!!! success "Entregável esperado"
    Um **notebook Jupyter (`.ipynb`)** que **você cria do zero**, com os gráficos, as interpretações e a lista de indicadores.

    Salve em `entregas/<seu-nome>/dados/modulo-03/src/`. Veja [como entregar](index.md#como-entregar).

---

## 8. Checklist

Marque o que você já consegue fazer:

- [ ] Escolho o tipo de gráfico a partir da pergunta, e não da aparência.
- [ ] Construo gráficos de barras, linhas, histograma e dispersão, com título e eixos identificados.
- [ ] Sei quando a mediana descreve melhor os dados do que a média.
- [ ] Digo sobre o que cada taxa foi calculada e mostro o tamanho dos grupos.
- [ ] Reconheço um viés de seleção.
- [ ] Separo o padrão observado de uma explicação causal.

---

## Referências

| Recurso | Tipo | Idioma | Para quê |
|---------|------|--------|----------|
| [Matplotlib: Tutorials](https://matplotlib.org/stable/tutorials/) | Documentação oficial | en | Construção e personalização de gráficos. Comece pelo **Pyplot tutorial**. |
| [Seaborn: User guide and tutorial](https://seaborn.pydata.org/tutorial.html) | Documentação oficial | en | Gráficos estatísticos, distribuições e relações entre variáveis. |

**Capítulo anterior:** [02. Manipulação, limpeza e filtragem de dados com Pandas](02-pandas.md)

**Próximo capítulo:** [04. Painel com Streamlit](04-painel-streamlit.md)
