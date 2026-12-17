# 01. Do problema aos dados

!!! info "Para quem é este capítulo"
    Para trainees da Pi Júnior que estão desenvolvendo suas primeiras competências em Ciência de Dados.
    **Não é necessário conhecimento prévio de estatística ou de Python.**

    **Tempo estimado:** 1 h (leitura e exercício).

**Ao final, você será capaz de:**

- explicar o que é Ciência de Dados e qual é o seu propósito;
- diferenciar **dado**, **informação** e **conhecimento**;
- classificar dados em estruturados, não estruturados e semiestruturados;
- descrever as etapas de um projeto de Ciência de Dados;
- relacionar necessidades empresariais a entregáveis que a Pi Júnior pode desenvolver.

---

## 1. O que é Ciência de Dados?

**Possuir dados não significa possuir conhecimento sobre o negócio.** Uma planilha com milhares de registros só é útil
quando alguém a organiza, analisa e interpreta.

A Ciência de Dados pode ser compreendida como um **campo interdisciplinar** que utiliza métodos científicos,
processos computacionais e conhecimentos estatísticos para extrair informações de dados.

!!! note "Exemplo: o faturamento que caiu"
    Uma empresa percebeu que seu faturamento diminuiu nos últimos meses. Entretanto, seus gestores não sabem
    identificar se o problema está relacionado à redução da quantidade de clientes, à diminuição do ticket
    médio ou ao desempenho de determinados produtos.

    A equipe responsável pela análise precisará investigar os dados disponíveis para compreender o problema.

!!! tip "Ideia central"
    A Ciência de Dados **não começa necessariamente com programação**. Começa com a compreensão de um problema.

---

## 2. Dados, informações e conhecimento

Embora frequentemente utilizados como sinônimos, dados, informações e conhecimento representam **níveis
diferentes de interpretação**.

| Conceito | Definição | Exemplo |
|----------|-----------|---------|
| **Dado** | Registro isolado de um acontecimento ou característica. | Uma venda de R$ 500. |
| **Informação** | Dado organizado e contextualizado. | A empresa faturou R$ 50 mil em determinado mês. |
| **Conhecimento** | Interpretação das informações para compreender uma situação. | A queda do faturamento está concentrada em uma categoria de produtos. |

Essa distinção é importante porque o objetivo de um projeto de análise de dados não deve ser simplesmente
apresentar números. O verdadeiro valor está em transformar registros em informações interpretáveis e,
posteriormente, em **conhecimento útil para o negócio**.

---

## 3. Tipos de dados

Antes de iniciar uma análise, é necessário compreender quais informações estão disponíveis e como elas podem
ser representadas.

### 3.1 Dados estruturados

São organizados em formatos definidos, geralmente **tabelas com linhas e colunas**.

Exemplos:

- planilhas de vendas;
- cadastros de clientes;
- registros financeiros;
- bases de estoque.

### 3.2 Dados não estruturados

Não seguem necessariamente uma organização tabular previamente definida.

Exemplos:

- documentos textuais;
- imagens;
- áudios;
- vídeos;
- comentários de clientes.

### 3.3 Dados semiestruturados

Possuem alguma organização, mas não necessariamente seguem um modelo tabular rígido.

Exemplos:

- arquivos JSON;
- documentos XML;
- registros de APIs.

Essa classificação ajuda a determinar **quais ferramentas e métodos** podem ser utilizados durante um projeto.

---

## 4. As etapas de um projeto de Ciência de Dados

Embora diferentes projetos possam seguir processos distintos, existe uma sequência de atividades
frequentemente utilizada:

1. **Compreensão do problema:** identificar a necessidade empresarial e definir as perguntas que precisam ser respondidas.
2. **Coleta de dados:** obter informações de planilhas, bancos de dados, sistemas ou outras fontes.
3. **Preparação dos dados:** corrigir inconsistências, tratar valores ausentes e organizar as informações.
4. **Análise exploratória (EDA):** investigar padrões, distribuições, tendências e relações entre variáveis.
5. **Análise e interpretação:** aplicar métodos adequados e interpretar os resultados encontrados.
6. **Comunicação:** apresentar resultados, limitações e recomendações aos responsáveis pela decisão.

!!! warning "O processo não é linear"
    Durante uma análise, pode ser necessário **retornar** à coleta ou à preparação dos dados quando forem
    identificados problemas. Isso é normal e faz parte do trabalho.

Esta trilha percorre essas etapas na ordem: preparação no [capítulo 02](02-pandas.md), exploração no
[capítulo 03](03-visualizacao.md) e comunicação no [capítulo 04](04-painel-streamlit.md).

---

## 5. Aplicação na Pi Júnior

A Ciência de Dados pode aparecer em diferentes entregáveis da carta de serviços da empresa.

| Necessidade empresarial | Possível solução |
|-------------------------|------------------|
| Dificuldade para acompanhar vendas | Dashboard comercial. |
| Falta de organização dos dados | Limpeza e estruturação de bases. |
| Ausência de indicadores | Construção de métricas e relatórios. |
| Desconhecimento do comportamento dos clientes | Análise exploratória. |
| Necessidade de avaliar resultados de pesquisas | Análise estatística ([guias na Pi lib](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/)). |

!!! tip "Lembre-se"
    Uma solução técnica precisa estar relacionada a uma **necessidade real do cliente**.

---

## 6. Exercício de fixação

!!! question "Situação-problema"
    Uma loja de informática registra as vendas em uma planilha, mas os gestores não conseguem identificar os períodos
    de maior faturamento, os produtos que mais faturam nem as regiões com melhor desempenho.

    A planilha é [`data/vendas.csv`](https://github.com/Pijunior-TRAINEE/trainee-dados/blob/main/data/vendas.csv). Abra e
    olhe as linhas, sem programar ainda. Você vai usar esta base até o capítulo 04.

**Responda:**

1. Qual é o problema da empresa, em uma frase?
2. Quais **três perguntas** os dados deveriam responder? Para cada uma, quais colunas você usaria?
3. O que parece errado ou faltando na planilha?
4. O que seria preciso perguntar ao cliente antes de começar?
5. Que decisão cada resposta ajudaria a tomar?

!!! success "Entregável esperado"
    Uma nota curta em Markdown, `entregas/<seu-nome>/dados/modulo-01/docs/nota-m01.md`, com as respostas. Não precisa de código.

    Guarde as três perguntas: você vai respondê-las nos próximos capítulos. Veja [como entregar](index.md#como-entregar).

---

## 7. Checklist

Marque o que você já consegue fazer:

- [ ] Explico com minhas palavras o que é Ciência de Dados.
- [ ] Diferencio dado, informação e conhecimento, com um exemplo de cada.
- [ ] Classifico uma fonte de dados como estruturada, não estruturada ou semiestruturada.
- [ ] Descrevo as seis etapas de um projeto de dados e sei que o processo pode voltar atrás.
- [ ] Transformo o problema de um cliente em perguntas que os dados podem responder.
- [ ] Relaciono uma necessidade de um cliente a um possível entregável.

---

## Referências

| Recurso | Tipo | Idioma | Para quê |
|---------|------|--------|----------|
| [Harvard CS109: Data Science](https://github.com/cs109) | Curso universitário (materiais abertos) | en | Referência de organização pedagógica: coleta, preparação, amostragem e análise exploratória. |
| [pandas: User Guide](https://pandas.pydata.org/docs/user_guide/) | Documentação oficial | en | Visão geral das estruturas de dados que serão usadas no próximo capítulo. |

*Links verificados em: [06/12/2026]*

**Próximo capítulo:** [02. Manipulação, limpeza e filtragem de dados com Pandas](02-pandas.md)
